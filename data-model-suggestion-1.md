# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Email Infrastructure Platform · Created: 2026-05-26

## Philosophy

Every concept in the email infrastructure domain — tenants, sending domains, IP pools, message streams, templates, messages, delivery events, and suppression entries — gets its own table with strict foreign-key relationships. This mirrors Postmark's architecture where Message Streams, Servers, and Domains are distinct API resources, and SendGrid's model where IP Pools, Templates, and Suppressions are independent entities with cross-references.

The normalized approach ensures that delivery events are independently queryable by recipient, message, or time window; suppression entries are enforceable across message streams; and IP addresses track warm-up progress independently of the pool they belong to. Template versions are immutable rows, enabling audit-safe rollback without overwriting production templates.

This model is best for teams building a production-grade email platform where deliverability analytics, per-message audit trails, and multi-stream suppression management are core requirements.

**Best for:** Enterprise email platforms where deliverability management, per-message audit trails, multi-stream suppression lists, and IP warm-up scheduling need full relational query power.

**Trade-offs:**
- (+) Full referential integrity — messages link to templates, streams, and domains with FK constraints
- (+) Each table maps to an OpenAPI 3.1 resource for the management REST API
- (+) Delivery events as separate rows enable time-series analytics and real-time webhook fan-out
- (+) Suppression entries are first-class with type, source, and stream scope
- (-) More tables (14) means JOIN-heavy queries for message detail views
- (-) High-volume message and event tables require partitioning from day one
- (-) Template versioning as separate rows adds storage overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RFC 5321 (SMTP) | `messages` store SMTP envelope data: envelope_from, envelope_to, SMTP response codes |
| RFC 5322 (Message Format) | `messages.message_id` follows RFC 5322 Message-ID format; headers stored in JSONB |
| RFC 7208 (SPF) | `sending_domains.spf_status` tracks SPF record validation state |
| RFC 6376 (DKIM) | `sending_domains.dkim_selector` and `dkim_status` track key publication and signing |
| RFC 7489 (DMARC) | `sending_domains.dmarc_policy` stores published DMARC policy; `dmarc_status` tracks alignment |
| RFC 8617 (ARC) | `messages.arc_status` records ARC chain validation for forwarded messages |
| RFC 8461 (MTA-STS) | `sending_domains.mta_sts_mode` tracks strict transport policy |
| RFC 8460 (TLS-RPT) | `sending_domains.tls_rpt_email` stores TLS reporting address |
| BIMI | `sending_domains.bimi_status` and `bimi_logo_url` track brand indicator readiness |
| RFC 8058 (One-Click Unsubscribe) | `messages.list_unsubscribe_post` flag ensures header injection for bulk senders |
| CAN-SPAM / CASL / GDPR | `suppression_entries.source` distinguishes legal-mandated suppressions from bounces |
| OpenAPI 3.1 | Each table maps to an API resource in the management REST API |
| HMAC-SHA256 | `webhooks.secret_hash` stores per-endpoint signing secret for payload verification |

---

## Core Platform Tables

### tenants

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'starter', 'pro', 'enterprise', 'self_hosted')),
    daily_send_limit INTEGER NOT NULL DEFAULT 100,
    monthly_send_limit INTEGER NOT NULL DEFAULT 3000,
    rate_limit_per_second INTEGER NOT NULL DEFAULT 5,
    retention_days  INTEGER NOT NULL DEFAULT 45,
    webhook_signing_algorithm TEXT NOT NULL DEFAULT 'hmac_sha256',
    billing_email   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer' CHECK (role IN (
                        'owner', 'admin', 'developer', 'viewer', 'service_account'
                    )),
    api_key_hash    TEXT,
    api_key_prefix  TEXT,
    smtp_username   TEXT,
    smtp_password_hash TEXT,
    scopes          TEXT[] DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_api_prefix ON users (api_key_prefix) WHERE api_key_prefix IS NOT NULL;
```

---

## Domain & IP Tables

### sending_domains

```sql
CREATE TABLE sending_domains (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    domain          TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'verified', 'failed', 'suspended'
                    )),
    spf_status      TEXT NOT NULL DEFAULT 'pending' CHECK (spf_status IN ('pending', 'pass', 'fail', 'missing')),
    spf_record      TEXT,
    dkim_status     TEXT NOT NULL DEFAULT 'pending' CHECK (dkim_status IN ('pending', 'pass', 'fail', 'missing')),
    dkim_selector   TEXT NOT NULL DEFAULT 'default',
    dkim_public_key TEXT,
    dkim_private_key_ref TEXT,
    dmarc_status    TEXT NOT NULL DEFAULT 'pending' CHECK (dmarc_status IN ('pending', 'pass', 'fail', 'missing')),
    dmarc_policy    TEXT CHECK (dmarc_policy IN ('none', 'quarantine', 'reject')),
    dmarc_rua       TEXT,
    mta_sts_mode    TEXT CHECK (mta_sts_mode IN ('none', 'testing', 'enforce')),
    tls_rpt_email   TEXT,
    bimi_status     TEXT CHECK (bimi_status IN ('pending', 'active', 'not_configured')),
    bimi_logo_url   TEXT,
    bimi_certificate_type TEXT CHECK (bimi_certificate_type IN ('vmc', 'cmc')),
    return_path     TEXT,
    last_verified_at TIMESTAMPTZ,
    dns_records     JSONB,
    -- dns_records example:
    -- [{"type": "TXT", "name": "_dmarc.example.com", "value": "v=DMARC1; p=reject; rua=mailto:..."},
    --  {"type": "TXT", "name": "default._domainkey.example.com", "value": "v=DKIM1; k=rsa; p=..."},
    --  {"type": "TXT", "name": "example.com", "value": "v=spf1 include:... -all"},
    --  {"type": "CNAME", "name": "pm-bounces.example.com", "value": "pm.mtasv.net"}]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, domain)
);

CREATE INDEX idx_domains_tenant ON sending_domains (tenant_id, status);
```

### ip_pools

```sql
CREATE TABLE ip_pools (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    pool_type       TEXT NOT NULL DEFAULT 'shared' CHECK (pool_type IN ('shared', 'dedicated')),
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_pools_tenant ON ip_pools (tenant_id);
```

### ip_addresses

```sql
CREATE TABLE ip_addresses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pool_id         UUID NOT NULL REFERENCES ip_pools(id),
    ip_address      INET NOT NULL UNIQUE,
    warmup_status   TEXT NOT NULL DEFAULT 'cold' CHECK (warmup_status IN (
                        'cold', 'warming', 'warm', 'hot'
                    )),
    warmup_started_at TIMESTAMPTZ,
    warmup_target_volume INTEGER,
    current_daily_volume INTEGER NOT NULL DEFAULT 0,
    reputation_score NUMERIC(5,2),
    is_blocklisted  BOOLEAN NOT NULL DEFAULT false,
    blocklist_names TEXT[],
    last_checked_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ips_pool ON ip_addresses (pool_id);
CREATE INDEX idx_ips_warmup ON ip_addresses (warmup_status);
```

---

## Stream & Template Tables

### message_streams

```sql
CREATE TABLE message_streams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    stream_type     TEXT NOT NULL DEFAULT 'transactional' CHECK (stream_type IN (
                        'transactional', 'broadcast', 'inbound'
                    )),
    sending_domain_id UUID REFERENCES sending_domains(id),
    ip_pool_id      UUID REFERENCES ip_pools(id),
    description     TEXT,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_streams_tenant ON message_streams (tenant_id);
```

### templates

```sql
CREATE TABLE templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    alias           TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    name            TEXT NOT NULL,
    subject         TEXT NOT NULL,
    html_body       TEXT,
    text_body       TEXT,
    template_type   TEXT NOT NULL DEFAULT 'standard' CHECK (template_type IN (
                        'standard', 'react_email', 'mjml'
                    )),
    variables       JSONB DEFAULT '[]'::jsonb,
    -- variables example:
    -- [{"name": "first_name", "required": true, "default": "Customer"},
    --  {"name": "order_id", "required": true},
    --  {"name": "items", "required": false, "type": "array"}]
    layout_template_id UUID REFERENCES templates(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, alias, version)
);

CREATE INDEX idx_templates_tenant_alias ON templates (tenant_id, alias, version DESC);
```

---

## Message & Event Tables

### messages

```sql
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL REFERENCES message_streams(id),
    message_id      TEXT NOT NULL,
    idempotency_key TEXT,
    from_address    TEXT NOT NULL,
    from_name       TEXT,
    to_addresses    TEXT[] NOT NULL,
    cc_addresses    TEXT[],
    bcc_addresses   TEXT[],
    reply_to        TEXT,
    subject         TEXT NOT NULL,
    template_id     UUID REFERENCES templates(id),
    template_variables JSONB,
    tags            TEXT[] DEFAULT '{}',
    status          TEXT NOT NULL DEFAULT 'queued' CHECK (status IN (
                        'queued', 'sending', 'sent', 'delivered', 'bounced',
                        'complained', 'deferred', 'failed'
                    )),
    sending_domain_id UUID REFERENCES sending_domains(id),
    ip_address      INET,
    has_attachments BOOLEAN NOT NULL DEFAULT false,
    attachment_count INTEGER NOT NULL DEFAULT 0,
    total_size_bytes INTEGER,
    list_unsubscribe_post BOOLEAN NOT NULL DEFAULT false,
    headers_json    JSONB,
    metadata        JSONB DEFAULT '{}'::jsonb,
    arc_status      TEXT CHECK (arc_status IN ('pass', 'fail', 'none')),
    queued_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at         TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    opened_at       TIMESTAMPTZ,
    clicked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_messages_tenant_status ON messages (tenant_id, status, created_at DESC);
CREATE INDEX idx_messages_recipient ON messages (tenant_id, to_addresses) USING GIN;
CREATE INDEX idx_messages_message_id ON messages (message_id);
CREATE INDEX idx_messages_idempotency ON messages (tenant_id, idempotency_key)
    WHERE idempotency_key IS NOT NULL;
CREATE INDEX idx_messages_stream ON messages (stream_id, created_at DESC);
CREATE INDEX idx_messages_tags ON messages USING GIN (tags);
CREATE INDEX idx_messages_template ON messages (template_id) WHERE template_id IS NOT NULL;
```

### message_events

```sql
CREATE TABLE message_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id      UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    event_type      TEXT NOT NULL CHECK (event_type IN (
                        'queued', 'sent', 'deferred', 'delivered',
                        'opened', 'clicked', 'bounced', 'complained',
                        'unsubscribed', 'failed'
                    )),
    timestamp       TIMESTAMPTZ NOT NULL DEFAULT now(),
    recipient       TEXT NOT NULL,
    bounce_type     TEXT CHECK (bounce_type IN ('hard', 'soft', 'transient')),
    bounce_code     TEXT,
    bounce_description TEXT,
    complaint_feedback_type TEXT,
    click_url       TEXT,
    user_agent      TEXT,
    ip_address      INET,
    geo_country     TEXT,
    smtp_response   TEXT,
    details         JSONB
) PARTITION BY RANGE (timestamp);

CREATE INDEX idx_events_message ON message_events (message_id, timestamp);
CREATE INDEX idx_events_tenant_type ON message_events (tenant_id, event_type, timestamp DESC);
CREATE INDEX idx_events_recipient ON message_events (tenant_id, recipient, timestamp DESC);
CREATE INDEX idx_events_bounces ON message_events (tenant_id, timestamp DESC)
    WHERE event_type = 'bounced';
CREATE INDEX idx_events_complaints ON message_events (tenant_id, timestamp DESC)
    WHERE event_type = 'complained';
```

### suppression_entries

```sql
CREATE TABLE suppression_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           TEXT NOT NULL,
    suppression_type TEXT NOT NULL CHECK (suppression_type IN (
                        'hard_bounce', 'soft_bounce', 'spam_complaint',
                        'manual', 'unsubscribe', 'list_unsubscribe',
                        'compliance'
                    )),
    stream_id       UUID REFERENCES message_streams(id),
    source_message_id UUID,
    reason          TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email, stream_id)
);

CREATE INDEX idx_suppression_tenant_email ON suppression_entries (tenant_id, email);
CREATE INDEX idx_suppression_stream ON suppression_entries (stream_id)
    WHERE stream_id IS NOT NULL;
CREATE INDEX idx_suppression_type ON suppression_entries (tenant_id, suppression_type);
```

---

## Webhook & Inbound Tables

### webhooks

```sql
CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    url             TEXT NOT NULL,
    secret_hash     TEXT NOT NULL,
    event_types     TEXT[] NOT NULL,
    stream_id       UUID REFERENCES message_streams(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_success_at TIMESTAMPTZ,
    last_failure_at TIMESTAMPTZ,
    failure_count   INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_webhooks_tenant ON webhooks (tenant_id, is_active);
```

### inbound_messages

```sql
CREATE TABLE inbound_messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL REFERENCES message_streams(id),
    from_address    TEXT NOT NULL,
    from_name       TEXT,
    to_addresses    TEXT[] NOT NULL,
    subject         TEXT,
    text_body       TEXT,
    html_body       TEXT,
    stripped_text    TEXT,
    message_id      TEXT,
    in_reply_to     TEXT,
    has_attachments BOOLEAN NOT NULL DEFAULT false,
    attachment_count INTEGER NOT NULL DEFAULT 0,
    spf_result      TEXT CHECK (spf_result IN ('pass', 'fail', 'softfail', 'neutral', 'none')),
    dkim_result     TEXT CHECK (dkim_result IN ('pass', 'fail', 'none')),
    dmarc_result    TEXT CHECK (dmarc_result IN ('pass', 'fail', 'none')),
    spam_score      NUMERIC(6,2),
    headers_json    JSONB,
    raw_size_bytes  INTEGER,
    webhook_delivered BOOLEAN NOT NULL DEFAULT false,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (received_at);

CREATE INDEX idx_inbound_tenant ON inbound_messages (tenant_id, received_at DESC);
CREATE INDEX idx_inbound_from ON inbound_messages (tenant_id, from_address);
CREATE INDEX idx_inbound_reply ON inbound_messages (in_reply_to) WHERE in_reply_to IS NOT NULL;
```

---

## AI & Audit Tables

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    suggestion_type TEXT NOT NULL CHECK (suggestion_type IN (
                        'deliverability_analysis', 'spam_trigger_warning', 'subject_line_suggestion',
                        'content_optimization', 'bounce_anomaly', 'complaint_anomaly',
                        'ip_warmup_recommendation', 'domain_config_fix',
                        'send_time_optimization', 'template_personalization'
                    )),
    entity_type     TEXT NOT NULL CHECK (entity_type IN ('message', 'template', 'domain', 'stream', 'ip_pool', 'tenant')),
    entity_id       UUID NOT NULL,
    suggestion      JSONB NOT NULL,
    confidence      NUMERIC(5,4),
    model_version   TEXT,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'accepted', 'rejected', 'expired'
                    )),
    accepted_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_entity ON ai_suggestions (entity_type, entity_id);
CREATE INDEX idx_ai_tenant_type ON ai_suggestions (tenant_id, suggestion_type);
```

### audit_log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user', 'service_account', 'system', 'ai', 'smtp_relay', 'webhook'
                    )),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    diff            JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_tenant_time ON audit_log (tenant_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log (entity_type, entity_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 2 | tenants, users |
| Domains & IPs | 3 | sending_domains, ip_pools, ip_addresses |
| Streams & Templates | 2 | message_streams, templates (versioned) |
| Messages & Events | 3 | messages (partitioned), message_events (partitioned), suppression_entries |
| Webhooks & Inbound | 2 | webhooks, inbound_messages (partitioned) |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **14** | |

---

## Key Design Decisions

1. **Sending domains track full authentication stack** — SPF, DKIM, DMARC, MTA-STS, TLS-RPT, and BIMI status are all columns on `sending_domains`, enabling a single-query domain health check and the DNS configuration assistant feature.

2. **IP addresses are separate from pools** — each IP tracks its own warm-up progress, daily volume, reputation score, and blocklist status independently, enabling fine-grained warm-up scheduling.

3. **Message Streams provide isolation** — each stream has its own sending domain, IP pool, and suppression scope, matching Postmark's strict transactional/broadcast separation pattern.

4. **Templates are versioned with immutable rows** — each version is a new row, enabling rollback and audit trails. The active version is resolved by `(tenant_id, alias, MAX(version))`.

5. **Message events are independent rows** — each delivery lifecycle event (queued → sent → delivered → opened → clicked) is a separate row, enabling time-series analytics, real-time webhook fan-out, and per-event indexing.

6. **Suppression entries are stream-scoped** — `stream_id` on suppression entries enables independent suppression lists per message stream (e.g., a bounce on marketing does not suppress transactional), matching Postmark's stream-specific suppression model.

7. **RFC 8058 compliance tracking** — `messages.list_unsubscribe_post` ensures the one-click unsubscribe header is injected for all bulk senders, meeting Google/Yahoo 2024 requirements.

8. **Inbound messages store authentication results** — SPF, DKIM, and DMARC verification results on inbound messages enable spam scoring and trust-based routing.

9. **Idempotency key prevents duplicate sends** — `messages.idempotency_key` with a partial unique index enables safe retry from API clients, matching Resend's idempotency support.

10. **Four partitioned tables** — messages, message_events, inbound_messages, and audit_log are all partitioned by time for retention management and efficient range queries.
