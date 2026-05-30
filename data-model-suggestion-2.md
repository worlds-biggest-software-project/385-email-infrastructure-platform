# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Email Infrastructure Platform · Created: 2026-05-26

## Philosophy

This model consolidates the email infrastructure domain into fewer tables by embedding variable-structure data — domain DNS records, IP warm-up schedules, template versions, delivery events, and suppression lists — into JSONB columns on their parent entities. The relational backbone handles the high-volume message log and the lookups that matter most (suppression checks, message search), while JSONB handles the configuration surfaces that vary by domain setup, stream type, and template engine.

This mirrors Resend's API model where a domain object contains all its DNS records and verification status as a single JSON response rather than separate resources. It also reflects how SendGrid's Configuration Sets bundle IP pool, event destinations, and tracking settings as a single object.

The hybrid approach is well-suited for email infrastructure because domain authentication configuration varies by provider and standard version, template structures differ by engine (HTML, React Email, MJML), and delivery event timelines are naturally ordered sequences best stored as arrays rather than separate rows.

**Best for:** Rapid development of an email platform where domain configuration, template management, and per-message delivery timelines need single-document reads, and where the team values development velocity over granular per-event querying.

**Trade-offs:**
- (+) 6 tables instead of 14 — dramatically simpler schema and faster development
- (+) Domain health check is a single-row read with all DNS/authentication state
- (+) Per-message delivery timeline is a JSONB array — no JOIN for the detail view
- (+) Template versioning embedded on the stream — no separate template table
- (-) Delivery event analytics require JSONB array unpacking
- (-) Suppression lookups in JSONB arrays are slower than indexed relational columns
- (-) Per-event webhook fan-out requires application-layer event detection from JSONB diffs
- (-) Template search across all streams requires cross-row JSONB queries

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RFC 5321 (SMTP) | `messages.envelope_json` stores SMTP envelope data |
| RFC 7208 (SPF) / RFC 6376 (DKIM) / RFC 7489 (DMARC) | `tenants.domains_json` embeds full authentication status per domain |
| RFC 8617 (ARC) | ARC chain status stored in `messages.delivery_json` |
| RFC 8461 (MTA-STS) / RFC 8460 (TLS-RPT) | MTA-STS and TLS-RPT config embedded in domain records |
| BIMI | `domains_json[].bimi` stores logo URL, certificate type, and status |
| RFC 8058 (One-Click Unsubscribe) | `messages.headers_json` includes List-Unsubscribe-Post for bulk senders |
| CAN-SPAM / CASL / GDPR | Suppression entries in `message_streams.suppressions_json` track legal source |
| HMAC-SHA256 | Webhook config with signing secrets in `tenants.webhooks_json` |

---

## Tables

### tenants

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'starter', 'pro', 'enterprise', 'self_hosted')),

    users_json      JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- users_json example:
    -- [{"id": "uuid", "email": "dev@co.com", "name": "Developer",
    --   "role": "admin", "api_key_prefix": "re_",
    --   "smtp_username": "re_abc123"},
    --  {"id": "uuid", "email": "service@co.com", "name": "API Service",
    --   "role": "service_account", "api_key_prefix": "re_svc_",
    --   "scopes": ["send", "templates"]}]

    domains_json    JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- domains_json example:
    -- [{"id": "uuid", "domain": "mail.example.com", "status": "verified",
    --   "spf": {"status": "pass", "record": "v=spf1 include:... -all"},
    --   "dkim": {"status": "pass", "selector": "default",
    --     "public_key": "v=DKIM1; k=rsa; p=..."},
    --   "dmarc": {"status": "pass", "policy": "reject",
    --     "rua": "mailto:dmarc@example.com"},
    --   "mta_sts": {"mode": "enforce"},
    --   "tls_rpt": {"email": "tlsrpt@example.com"},
    --   "bimi": {"status": "active", "logo_url": "https://...",
    --     "certificate_type": "vmc"},
    --   "return_path": "bounces.example.com",
    --   "dns_records": [
    --     {"type": "TXT", "name": "_dmarc.example.com", "value": "..."}],
    --   "last_verified_at": "2026-05-20T..."}]

    ip_pools_json   JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- ip_pools_json example:
    -- [{"id": "uuid", "name": "shared", "type": "shared", "is_default": true,
    --   "addresses": [
    --     {"ip": "198.51.100.1", "warmup_status": "hot",
    --      "reputation_score": 95.2, "daily_volume": 45000}]},
    --  {"id": "uuid", "name": "dedicated-transactional", "type": "dedicated",
    --   "addresses": [
    --     {"ip": "203.0.113.10", "warmup_status": "warming",
    --      "warmup_started_at": "2026-05-15T...",
    --      "warmup_target_volume": 50000,
    --      "current_daily_volume": 12000,
    --      "reputation_score": 88.5}]}]

    webhooks_json   JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- webhooks_json example:
    -- [{"id": "uuid", "url": "https://app.example.com/webhooks/email",
    --   "secret_hash": "sha256...",
    --   "event_types": ["delivered", "bounced", "complained", "opened"],
    --   "stream": "transactional", "is_active": true,
    --   "failure_count": 0}]

    config_json     JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- config_json example:
    -- {"daily_send_limit": 50000, "monthly_send_limit": 1000000,
    --  "rate_limit_per_second": 50, "retention_days": 45,
    --  "tracking": {"open_tracking": true, "click_tracking": true,
    --    "unsubscribe_tracking": true},
    --  "signing_algorithm": "hmac_sha256"}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tenants_slug ON tenants (slug);
CREATE INDEX idx_tenants_domains ON tenants USING GIN (domains_json);
```

### message_streams

```sql
CREATE TABLE message_streams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    stream_type     TEXT NOT NULL DEFAULT 'transactional' CHECK (stream_type IN (
                        'transactional', 'broadcast', 'inbound'
                    )),
    domain_name     TEXT,
    ip_pool_name    TEXT,
    is_default      BOOLEAN NOT NULL DEFAULT false,

    templates_json  JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- templates_json example:
    -- [{"alias": "welcome", "name": "Welcome Email", "current_version": 3,
    --   "type": "react_email",
    --   "versions": [
    --     {"version": 3, "subject": "Welcome to {{company}}!",
    --      "html_body": "...", "text_body": "...",
    --      "variables": [{"name": "company", "required": true},
    --        {"name": "first_name", "required": true}],
    --      "is_active": true, "created_at": "2026-05-20T...",
    --      "created_by": "uuid"},
    --     {"version": 2, "subject": "Welcome!", "html_body": "...",
    --      "is_active": false, "created_at": "2026-05-10T..."}
    --   ]},
    --  {"alias": "password-reset", "name": "Password Reset",
    --   "current_version": 1, "type": "standard", "versions": [...]}]

    suppressions_json JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- suppressions_json stores suppression list for this stream
    -- (for high-volume, move to separate table; for MVP this works)
    -- [{"email": "bounced@example.com", "type": "hard_bounce",
    --   "reason": "550 User unknown", "created_at": "2026-05-01T..."},
    --  {"email": "complained@example.com", "type": "spam_complaint",
    --   "source_message_id": "uuid", "created_at": "2026-05-15T..."}]

    stats_json      JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- stats_json example (rolling metrics):
    -- {"today": {"sent": 12450, "delivered": 12300, "bounced": 45,
    --   "complained": 2, "opened": 6100, "clicked": 890},
    --  "delivery_rate_7d": 99.2, "bounce_rate_7d": 0.36,
    --  "complaint_rate_7d": 0.01, "open_rate_7d": 49.6}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_streams_tenant ON message_streams (tenant_id);
CREATE INDEX idx_streams_suppressions ON message_streams USING GIN (suppressions_json);
```

### messages

```sql
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL REFERENCES message_streams(id),
    message_id      TEXT NOT NULL,
    idempotency_key TEXT,
    status          TEXT NOT NULL DEFAULT 'queued' CHECK (status IN (
                        'queued', 'sending', 'sent', 'delivered', 'bounced',
                        'complained', 'deferred', 'failed'
                    )),
    from_address    TEXT NOT NULL,
    from_name       TEXT,
    to_addresses    TEXT[] NOT NULL,
    subject         TEXT NOT NULL,
    template_alias  TEXT,
    tags            TEXT[] DEFAULT '{}',

    envelope_json   JSONB,
    -- envelope_json example:
    -- {"from": "noreply@example.com", "to": ["user@gmail.com"],
    --  "cc": [], "bcc": [], "reply_to": "support@example.com",
    --  "return_path": "bounces@mail.example.com"}

    content_json    JSONB,
    -- content_json example:
    -- {"template_alias": "welcome", "template_version": 3,
    --  "variables": {"first_name": "Alice", "company": "Acme"},
    --  "has_attachments": true, "attachment_count": 1,
    --  "total_size_bytes": 24500,
    --  "list_unsubscribe_post": true}

    delivery_json   JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- delivery_json example (timeline of events):
    -- [{"event": "queued", "at": "2026-05-26T10:00:00.000Z"},
    --  {"event": "sent", "at": "2026-05-26T10:00:00.450Z",
    --   "ip": "198.51.100.1", "smtp_response": "250 OK"},
    --  {"event": "delivered", "at": "2026-05-26T10:00:01.200Z",
    --   "smtp_response": "250 2.0.0 OK"},
    --  {"event": "opened", "at": "2026-05-26T10:15:30.000Z",
    --   "user_agent": "Mozilla/5.0...", "ip": "72.14.x.x",
    --   "geo_country": "US"},
    --  {"event": "clicked", "at": "2026-05-26T10:16:05.000Z",
    --   "url": "https://example.com/activate", "geo_country": "US"}]

    headers_json    JSONB,
    metadata        JSONB DEFAULT '{}'::jsonb,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_messages_tenant_status ON messages (tenant_id, status, created_at DESC);
CREATE INDEX idx_messages_recipient ON messages USING GIN (to_addresses);
CREATE INDEX idx_messages_message_id ON messages (message_id);
CREATE INDEX idx_messages_idempotency ON messages (tenant_id, idempotency_key)
    WHERE idempotency_key IS NOT NULL;
CREATE INDEX idx_messages_stream ON messages (stream_id, created_at DESC);
CREATE INDEX idx_messages_tags ON messages USING GIN (tags);
CREATE INDEX idx_messages_delivery ON messages USING GIN (delivery_json);
```

### inbound_messages

```sql
CREATE TABLE inbound_messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL REFERENCES message_streams(id),
    from_address    TEXT NOT NULL,
    to_addresses    TEXT[] NOT NULL,
    subject         TEXT,
    message_id      TEXT,
    in_reply_to     TEXT,

    content_json    JSONB NOT NULL,
    -- content_json example:
    -- {"text_body": "Thanks for the update...", "html_body": "<p>Thanks...</p>",
    --  "stripped_text": "Thanks for the update...",
    --  "has_attachments": false, "attachment_count": 0}

    auth_json       JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- auth_json example:
    -- {"spf": "pass", "dkim": "pass", "dmarc": "pass",
    --  "spam_score": 1.2, "arc": "none"}

    headers_json    JSONB,
    raw_size_bytes  INTEGER,
    webhook_delivered BOOLEAN NOT NULL DEFAULT false,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (received_at);

CREATE INDEX idx_inbound_tenant ON inbound_messages (tenant_id, received_at DESC);
CREATE INDEX idx_inbound_from ON inbound_messages (tenant_id, from_address);
```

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
    entity_type     TEXT NOT NULL CHECK (entity_type IN ('message', 'template', 'domain', 'stream', 'tenant')),
    entity_id       UUID NOT NULL,
    suggestion      JSONB NOT NULL,
    confidence      NUMERIC(5,4),
    model_version   TEXT,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                        'pending', 'accepted', 'rejected', 'expired'
                    )),
    accepted_by     UUID,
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

## Example Queries

### Per-message delivery timeline (no JOINs)

```sql
SELECT message_id, from_address, to_addresses, subject, status,
       delivery_json, content_json
FROM messages
WHERE id = $1;
```

### Suppression check before send

```sql
SELECT id FROM message_streams
WHERE id = $1
  AND suppressions_json @> $2::jsonb;
-- $2 = '[{"email": "user@example.com"}]'
```

### Domain health dashboard (single row)

```sql
SELECT domains_json
FROM tenants
WHERE id = $1;
```

### Bounce rate by stream (last 7 days)

```sql
SELECT stream_id, stats_json->'delivery_rate_7d' AS delivery_rate,
       stats_json->'bounce_rate_7d' AS bounce_rate,
       stats_json->'complaint_rate_7d' AS complaint_rate
FROM message_streams
WHERE tenant_id = $1;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 1 | tenants (embeds users, domains, IP pools, webhooks, config) |
| Streams | 1 | message_streams (embeds templates, suppressions, stats) |
| Messages | 2 | messages (embeds delivery timeline), inbound_messages |
| AI & Audit | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **6** | |

---

## Key Design Decisions

1. **Delivery timeline embedded on message** — `messages.delivery_json` stores the full event timeline (queued → sent → delivered → opened → clicked) as a JSONB array. The per-message detail view is a single-row read with no JOINs, matching Postmark's delivery timeline UI.

2. **Domain authentication stack embedded on tenant** — `tenants.domains_json` stores SPF, DKIM, DMARC, MTA-STS, TLS-RPT, and BIMI status for each domain as nested JSONB. The DNS configuration assistant reads a single column.

3. **Templates embedded on message streams** — `message_streams.templates_json` stores versioned templates per stream. This keeps templates close to their sending context and enables single-document reads for the template editor.

4. **Suppressions embedded on streams** — `message_streams.suppressions_json` provides stream-scoped suppression lists matching Postmark's isolation model. For high-volume accounts, this could be promoted to a separate table.

5. **IP warm-up tracking in pool JSON** — each IP address in `tenants.ip_pools_json` tracks warm-up status, current volume, and reputation independently within the pool object.

6. **Messages stay relational for search** — despite JSONB elsewhere, `messages` uses relational columns for the fields most commonly searched (status, recipient, message_id, stream_id, tags), with JSONB for variable-structure data (delivery timeline, headers, content metadata).

7. **Stream stats as rolling JSONB** — `message_streams.stats_json` stores pre-computed delivery metrics, updated periodically. Dashboard reads are single-column fetches without scanning the full message table.

8. **Inbound authentication results in JSONB** — `inbound_messages.auth_json` stores SPF, DKIM, DMARC, and spam score as a flexible object, accommodating future authentication methods without schema changes.
