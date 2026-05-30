# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Email Infrastructure Platform · Created: 2026-05-26

## Philosophy

Every state change in the email platform — domain verification, template publication, message send, delivery confirmation, bounce receipt, suppression addition, IP warm-up progression — is recorded as an immutable event in a single append-only store. The current state of any domain, template, message, or suppression list is derived by replaying its event stream. Read-optimised materialised views serve the hot paths: suppression checks, message search, and deliverability dashboards.

This architecture is a natural fit for email infrastructure because message delivery is inherently a sequence of state transitions (queued → sent → delivered → opened → clicked), deliverability auditing requires complete provenance of every configuration change, and the ability to replay historical delivery patterns enables what-if analysis ("would tighter DKIM alignment have prevented those bounces?").

The event-sourced model also enables powerful observability: bounce and complaint trends are detectable from the event stream in real time, IP reputation changes are traceable to specific sending events, and AI anomaly detection subscribes to the delivery event stream rather than polling the database.

**Best for:** Platforms where complete delivery audit trails, configuration change provenance, real-time anomaly detection, and ISP-grade deliverability monitoring are core requirements.

**Trade-offs:**
- (+) Complete delivery audit trail by construction — every message state transition is an event
- (+) Configuration changes (domain, template, IP) fully traceable with actor and timestamp
- (+) Real-time anomaly detection as a stream consumer — catches bounce spikes before ISPs act
- (+) Replay analysis: re-evaluate delivery patterns against modified authentication policies
- (-) Suppression checks require a read model — cannot query the event store at send time
- (-) High event volume proportional to message volume — partitioning and retention critical
- (-) Eventual consistency between delivery events and dashboard metrics
- (-) Event schema evolution requires careful versioning for long-lived streams

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Every event follows CloudEvents envelope: `ce_source`, `ce_type`, `ce_specversion`, `ce_time` |
| RFC 5321 (SMTP) | Message lifecycle events record SMTP response codes and envelope data |
| RFC 7208 (SPF) / RFC 6376 (DKIM) / RFC 7489 (DMARC) | Domain authentication events create auditable verification trail |
| RFC 8617 (ARC) | ARC validation results recorded as delivery events |
| RFC 8461 (MTA-STS) / RFC 8460 (TLS-RPT) | Transport security events capture TLS negotiation successes/failures |
| BIMI | Brand indicator configuration events with certificate lifecycle |
| RFC 8058 (One-Click Unsubscribe) | Unsubscribe events via List-Unsubscribe-Post recorded in message stream |
| RFC 5965 (ARF) | ISP feedback loop complaints processed as `message.complained` events |
| CAN-SPAM / CASL / GDPR | Suppression events record legal basis and source for compliance audit |
| ISO/IEC 27001 | Immutable event store satisfies ISMS evidence requirements |
| M3AAWG Best Practices | IP warm-up events follow M3AAWG volume ramp recommendations |

---

## Infrastructure Tables

### event_store

```sql
CREATE TABLE event_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN (
                        'tenant', 'user', 'domain', 'ip_pool', 'ip_address',
                        'stream', 'template', 'message', 'suppression',
                        'inbound', 'webhook', 'ai', 'config'
                    )),
    stream_id       UUID NOT NULL,
    sequence_number BIGINT NOT NULL,
    event_type      TEXT NOT NULL,
    event_data      JSONB NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN (
                        'user', 'service_account', 'system', 'ai', 'smtp_relay',
                        'mta', 'isp_feedback', 'dns_checker', 'warmup_scheduler',
                        'webhook_processor', 'bounce_processor'
                    )),
    tenant_id       UUID NOT NULL,
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    schema_version  TEXT NOT NULL DEFAULT '1.0',
    correlation_id  UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_number)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store (stream_type, stream_id, sequence_number);
CREATE INDEX idx_events_tenant_time ON event_store (tenant_id, created_at DESC);
CREATE INDEX idx_events_type ON event_store (event_type, created_at DESC);
CREATE INDEX idx_events_correlation ON event_store (correlation_id) WHERE correlation_id IS NOT NULL;
```

### stream_snapshots

```sql
CREATE TABLE stream_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    sequence_number BIGINT NOT NULL,
    snapshot_data   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_snapshots_stream ON stream_snapshots (stream_type, stream_id, sequence_number DESC);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Types by Stream

### tenant stream
- `tenant.created` — name, slug, plan
- `tenant.plan_changed` — old_plan, new_plan, new_limits
- `tenant.config_updated` — changed fields (tracking, retention, rate limits)
- `tenant.webhook_configured` — url, events, secret_hash
- `tenant.webhook_removed` — url, reason

### user stream
- `user.created` — email, name, role
- `user.role_changed` — old_role, new_role
- `user.api_key_created` — key_prefix, scopes
- `user.api_key_revoked` — key_prefix, reason
- `user.smtp_credentials_issued` — username
- `user.deactivated` — reason

### domain stream
- `domain.added` — domain, return_path
- `domain.spf_checked` — status (pass/fail/missing), record
- `domain.dkim_configured` — selector, public_key
- `domain.dkim_checked` — status (pass/fail/missing)
- `domain.dmarc_checked` — status, policy (none/quarantine/reject), rua
- `domain.mta_sts_configured` — mode (testing/enforce)
- `domain.tls_rpt_configured` — reporting_email
- `domain.bimi_configured` — logo_url, certificate_type (vmc/cmc)
- `domain.bimi_verified` — verification_result
- `domain.verified` — all_checks_passed
- `domain.verification_failed` — failed_checks
- `domain.suspended` — reason

### ip_pool stream
- `ip_pool.created` — name, pool_type (shared/dedicated)
- `ip_pool.ip_added` — ip_address
- `ip_pool.ip_removed` — ip_address, reason

### ip_address stream
- `ip.warmup_started` — target_volume, schedule
- `ip.warmup_progressed` — current_volume, target_volume, day_number
- `ip.warmup_completed` — total_days, final_volume
- `ip.reputation_checked` — score, blocklists_checked
- `ip.blocklisted` — blocklist_name, listed_at
- `ip.delisted` — blocklist_name, removal_method

### stream (message_stream) stream
- `stream.created` — name, stream_type, domain, ip_pool
- `stream.config_updated` — changed fields
- `stream.archived` — reason

### template stream
- `template.created` — alias, name, type (standard/react_email/mjml), stream_id
- `template.version_published` — version, subject, html_body, text_body, variables, published_by
- `template.version_activated` — version, previous_version
- `template.version_deactivated` — version, reason
- `template.archived` — reason

### message stream
- `message.queued` — message_id, from, to, subject, template_alias, stream_id, idempotency_key, metadata
- `message.suppression_checked` — result (clear/suppressed), suppression_type
- `message.sending` — ip_address, connection_id
- `message.sent` — smtp_response, ip_address, dkim_signed, arc_sealed
- `message.deferred` — smtp_response, retry_count, next_retry_at
- `message.delivered` — smtp_response, delivery_time_ms
- `message.bounced` — bounce_type (hard/soft/transient), bounce_code, description, recipient
- `message.complained` — feedback_type, isp, arf_report_id
- `message.opened` — recipient, user_agent, ip_address, geo_country
- `message.clicked` — recipient, url, user_agent, ip_address, geo_country
- `message.unsubscribed` — recipient, method (list_unsubscribe_post/link/manual)
- `message.failed` — reason, error_class

### suppression stream
- `suppression.added` — email, type (hard_bounce/complaint/manual/unsubscribe/compliance), stream_id, source_message_id, reason
- `suppression.removed` — email, stream_id, removed_by, reason
- `suppression.bulk_imported` — count, type, source_file
- `suppression.expired` — email, stream_id, original_type

### inbound stream
- `inbound.received` — from, to, subject, message_id, in_reply_to, size_bytes
- `inbound.authenticated` — spf_result, dkim_result, dmarc_result, arc_result, spam_score
- `inbound.webhook_delivered` — webhook_url, response_code, latency_ms
- `inbound.webhook_failed` — webhook_url, error, retry_count

### ai stream
- `ai.deliverability_analyzed` — message_id, spam_triggers, authentication_gaps, score
- `ai.subject_suggested` — template_alias, original_subject, suggested_subjects, reasoning
- `ai.content_optimized` — template_alias, changes, predicted_improvement
- `ai.bounce_anomaly_detected` — stream_id, current_rate, baseline_rate, severity
- `ai.complaint_anomaly_detected` — stream_id, current_rate, baseline_rate, severity
- `ai.ip_warmup_recommended` — ip_address, current_volume, recommended_volume, reasoning
- `ai.domain_config_fix_suggested` — domain, issue, fix, confidence
- `ai.suggestion_accepted` — suggestion_event_id, accepted_by
- `ai.suggestion_rejected` — suggestion_event_id, rejected_by, reason

### config stream
- `config.retention_policy_set` — message_days, event_days
- `config.tracking_defaults_set` — open_tracking, click_tracking
- `config.blocklist_monitor_configured` — checkers, frequency

---

## Read Models

### rm_message_status

Materialised view powering message search and per-message detail views.

```sql
CREATE TABLE rm_message_status (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL,
    stream_name     TEXT NOT NULL,
    message_id      TEXT NOT NULL,
    from_address    TEXT NOT NULL,
    to_addresses    TEXT[] NOT NULL,
    subject         TEXT NOT NULL,
    status          TEXT NOT NULL,
    template_alias  TEXT,
    tags            TEXT[] DEFAULT '{}',
    ip_address      INET,
    domain          TEXT,
    delivery_timeline JSONB NOT NULL DEFAULT '[]'::jsonb,
    bounce_info     JSONB,
    complaint_info  JSONB,
    open_count      INTEGER NOT NULL DEFAULT 0,
    click_count     INTEGER NOT NULL DEFAULT 0,
    metadata        JSONB,
    queued_at       TIMESTAMPTZ NOT NULL,
    sent_at         TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    first_opened_at TIMESTAMPTZ,
    first_clicked_at TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_msg_status_tenant ON rm_message_status (tenant_id, status, queued_at DESC);
CREATE INDEX idx_msg_status_recipient ON rm_message_status USING GIN (to_addresses);
CREATE INDEX idx_msg_status_message_id ON rm_message_status (message_id);
CREATE INDEX idx_msg_status_stream ON rm_message_status (stream_id, queued_at DESC);
CREATE INDEX idx_msg_status_tags ON rm_message_status USING GIN (tags);
```

### rm_deliverability_dashboard

Materialised view of time-bucketed deliverability metrics for the operations dashboard.

```sql
CREATE TABLE rm_deliverability_dashboard (
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL,
    stream_name     TEXT NOT NULL,
    time_bucket     TIMESTAMPTZ NOT NULL,
    bucket_size     TEXT NOT NULL DEFAULT '1h' CHECK (bucket_size IN ('1h', '6h', '1d', '7d')),
    sent            BIGINT NOT NULL DEFAULT 0,
    delivered       BIGINT NOT NULL DEFAULT 0,
    bounced_hard    BIGINT NOT NULL DEFAULT 0,
    bounced_soft    BIGINT NOT NULL DEFAULT 0,
    complained      BIGINT NOT NULL DEFAULT 0,
    opened          BIGINT NOT NULL DEFAULT 0,
    clicked         BIGINT NOT NULL DEFAULT 0,
    unsubscribed    BIGINT NOT NULL DEFAULT 0,
    failed          BIGINT NOT NULL DEFAULT 0,
    delivery_rate   NUMERIC(5,2),
    bounce_rate     NUMERIC(5,4),
    complaint_rate  NUMERIC(5,4),
    open_rate       NUMERIC(5,2),
    click_rate      NUMERIC(5,2),
    avg_delivery_ms INTEGER,
    per_domain      JSONB,
    -- per_domain example:
    -- {"gmail.com": {"sent": 5000, "delivered": 4990, "bounced": 5, "complained": 1},
    --  "outlook.com": {"sent": 3000, "delivered": 2985, "bounced": 10}}
    PRIMARY KEY (tenant_id, stream_id, time_bucket, bucket_size)
);

CREATE INDEX idx_deliverability_time ON rm_deliverability_dashboard (tenant_id, time_bucket DESC);
```

### rm_suppression_list

Materialised view of active suppressions for pre-send enforcement.

```sql
CREATE TABLE rm_suppression_list (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    email           TEXT NOT NULL,
    suppression_type TEXT NOT NULL,
    stream_id       UUID,
    reason          TEXT,
    source_message_id UUID,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL,
    source_event_id UUID NOT NULL
);

CREATE UNIQUE INDEX idx_suppression_lookup ON rm_suppression_list (tenant_id, email, stream_id)
    WHERE is_active = true;
CREATE INDEX idx_suppression_tenant ON rm_suppression_list (tenant_id, suppression_type);
```

### rm_domain_health

Materialised view of domain authentication status for the DNS configuration assistant.

```sql
CREATE TABLE rm_domain_health (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    domain          TEXT NOT NULL,
    status          TEXT NOT NULL,
    spf             JSONB NOT NULL,
    dkim            JSONB NOT NULL,
    dmarc           JSONB NOT NULL,
    mta_sts         JSONB,
    tls_rpt         JSONB,
    bimi            JSONB,
    dns_records     JSONB NOT NULL DEFAULT '[]'::jsonb,
    overall_score   NUMERIC(5,2),
    issues          JSONB NOT NULL DEFAULT '[]'::jsonb,
    -- issues example:
    -- [{"severity": "critical", "check": "dmarc", "message": "DMARC policy is 'none'"},
    --  {"severity": "warning", "check": "bimi", "message": "BIMI not configured"}]
    last_verified_at TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE UNIQUE INDEX idx_domain_health_tenant ON rm_domain_health (tenant_id, domain);
```

### rm_ip_reputation

Materialised view of IP address warm-up and reputation status.

```sql
CREATE TABLE rm_ip_reputation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    pool_name       TEXT NOT NULL,
    pool_type       TEXT NOT NULL,
    ip_address      INET NOT NULL,
    warmup_status   TEXT NOT NULL,
    warmup_day      INTEGER,
    current_daily_volume INTEGER NOT NULL DEFAULT 0,
    target_daily_volume INTEGER,
    reputation_score NUMERIC(5,2),
    blocklists      TEXT[] DEFAULT '{}',
    sent_today      BIGINT NOT NULL DEFAULT 0,
    bounced_today   BIGINT NOT NULL DEFAULT 0,
    complained_today BIGINT NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_ip_rep_tenant ON rm_ip_reputation (tenant_id);
CREATE UNIQUE INDEX idx_ip_rep_address ON rm_ip_reputation (ip_address);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_message_status, rm_deliverability_dashboard, rm_suppression_list, rm_domain_health, rm_ip_reputation |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Message lifecycle as an event stream** — each message is a stream with events from `message.queued` through `message.delivered`/`message.bounced` to `message.opened`/`message.clicked`. The `rm_message_status` read model provides the searchable view with the full delivery timeline embedded.

2. **Suppression list as a read model** — `rm_suppression_list` is projected from `suppression.added`/`suppression.removed` events and used for pre-send enforcement. The event store provides the audit trail of why each suppression exists.

3. **Domain authentication as events** — each SPF/DKIM/DMARC check is an event, creating a verifiable history of domain health. The `rm_domain_health` read model provides the current state with an issues list for the DNS configuration assistant.

4. **IP warm-up as event stream** — `ip.warmup_started` → `ip.warmup_progressed` → `ip.warmup_completed` events enable deterministic reconstruction of warm-up history and the `rm_ip_reputation` dashboard.

5. **Bounce and complaint events drive suppression** — `message.bounced` (hard) and `message.complained` events automatically produce `suppression.added` events via a projection, ensuring ISP feedback is enforced without manual intervention.

6. **ISP feedback loops as actor type** — `isp_feedback` is a first-class actor type, distinguishing ISP-originated complaints from user-initiated unsubscribes in the audit trail, matching RFC 5965 ARF processing.

7. **Per-receiving-domain deliverability** — `rm_deliverability_dashboard.per_domain` breaks down delivery metrics by receiving domain (gmail.com, outlook.com), enabling ISP-specific reputation monitoring.

8. **Template versioning as events** — `template.version_published` → `template.version_activated` events create an auditable template change history, enabling rollback to any previous version by replaying events up to a timestamp.

9. **Anomaly detection as stream consumer** — AI bounce and complaint anomaly detectors subscribe to `message.bounced` and `message.complained` events in real time, emitting `ai.bounce_anomaly_detected` events before ISPs downgrade sender reputation.

10. **Delivery time tracking** — `message.sent` and `message.delivered` events both carry timestamps, enabling computation of API-to-inbox delivery time (Postmark's signature metric: average 1.2 seconds).
