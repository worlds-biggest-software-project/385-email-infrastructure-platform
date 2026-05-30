# Email Infrastructure Platform — Phased Development Plan

> Project: 385-email-infrastructure-platform · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesizes `research.md`, `features.md`, `standards.md`, `README.md`, and the three data-model suggestions into a concrete, phased build. The schema is based primarily on **Data Model Suggestion 1 (Entity-Centric Normalized Relational)** — the best fit for production-grade deliverability analytics, per-message audit trails, and multi-stream suppression. Selected event-stream concepts from Suggestion 3 (the immutable `message_events` log) are retained, but full event sourcing is not adopted to keep the MVP tractable.

---

## Core Requirements (synthesized)

**What it does**: A managed, open transactional-email platform. Applications send mail via REST API or SMTP relay; the platform handles SPF/DKIM/DMARC authentication, IP pool and warm-up management, bounce/complaint processing with automatic suppression, delivery event tracking, templating, and a deliverability dashboard. AI augments deliverability (pre-send spam analysis), content (subject/copy suggestions), and operations (bounce/complaint anomaly detection).

**Primary users**: Application and platform engineering teams responsible for user-facing communications (password resets, receipts, alerts). Secondary: operations/compliance teams concerned with deliverability and CAN-SPAM/GDPR adherence.

**Key differentiators**: (1) Open-source, self-hostable core in a category that is 100% proprietary SaaS; (2) strict transactional/marketing IP-pool isolation (Postmark model) with per-stream suppression lists; (3) React-Email-style component templates (Resend model); (4) AI-native deliverability assistant and anomaly detection.

**Deployment model**: Hybrid. Self-hostable core (Docker Compose) plus a managed-SaaS posture (multi-tenant from day one). API-first with an optional dashboard.

**Integration surface**: Outbound — REST API, SMTP relay (submission), webhooks (HMAC-SHA256 signed), DNS resolvers, real MTA / SES sending backend, LLM provider. Inbound — SMTP receiving, inbound webhooks, ISP feedback loops (ARF).

**Standards the software must implement**: RFC 5321/5322 (SMTP & message format), RFC 2045–2049 (MIME), RFC 7208 (SPF), RFC 6376 (DKIM), RFC 7489 (DMARC), RFC 8617 (ARC, inbound), RFC 8461/8460 (MTA-STS/TLS-RPT, tracking), RFC 8058 (one-click unsubscribe), RFC 4954/3207 (SMTP AUTH/STARTTLS), RFC 5965 (ARF), OpenAPI 3.1, JSON Schema, HMAC-SHA256 webhook signing, OWASP Top 10, CAN-SPAM/CASL/GDPR data handling.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | The platform is LLM-heavy (deliverability assistant, anomaly detection) and email-protocol-heavy; Python has the strongest mature email tooling (`aiosmtpd`, `dkimpy`, `dnspython`, `email` stdlib, `authheaders`) plus first-class LLM SDKs. |
| API framework | **FastAPI** | Async (needed for webhook fan-out and SMTP relay), generates **OpenAPI 3.1** natively (matching Mailgun's documented approach), Pydantic v2 request/response validation aligns with the JSON Schema requirement. |
| ASGI server | **Uvicorn** behind **Gunicorn** | Standard production async deployment for FastAPI. |
| Database | **PostgreSQL 16** | Data Model 1 requires FK integrity, JSONB, `INET`, GIN indexes, and native `PARTITION BY RANGE` for the high-volume `messages`/`message_events` tables. SQLite cannot satisfy partitioning, `INET`, or array/GIN needs. |
| Migrations | **Alembic** | Standard for SQLAlchemy; supports the partitioned-table DDL via raw `op.execute`. |
| ORM / query layer | **SQLAlchemy 2.0 (async)** | Async engine matches FastAPI; hand-written SQL via `text()` for partition management and analytics aggregations. |
| Task queue | **Celery + Redis** (broker + result backend) | Sending, webhook delivery (with retry/backoff), DNS verification polling, IP warm-up scheduling, and AI analysis are all async workloads. Redis also serves rate-limiting and idempotency-key caching. |
| Scheduler | **Celery Beat** | Periodic jobs: DNS re-verification, warm-up daily volume bumps, blocklist checks, dashboard rollups, retention pruning. |
| SMTP relay (inbound to platform) | **aiosmtpd** | Pure-Python asyncio SMTP server for the submission relay (port 587) and inbound receiving (port 25); integrates with `RFC 4954` AUTH and `RFC 3207` STARTTLS. |
| Outbound sending backend | **Pluggable `SendingBackend` interface** | Default `SmtpRelayBackend` (direct MTA via `aiosmtplib`); `SesBackend` (Amazon SES, the market cost leader); `NullBackend`/`FileBackend` for tests and local dev. |
| DKIM signing | **dkimpy** | Mature RFC 6376 implementation for signing outbound and verifying inbound. |
| DNS lookups | **dnspython (async)** | SPF/DKIM/DMARC/MTA-STS/BIMI record retrieval and validation. |
| Auth result parsing | **authheaders** | Computes/parses SPF, DKIM, DMARC, ARC results for inbound messages (RFC 8617). |
| Templating | **Jinja2** (standard/MJML) + **React Email via Node sidecar** | Jinja2 handles `standard` and compiled-`mjml` templates with variable substitution; a small Node service renders `react_email` templates to HTML. `mjml` compiled via the `mjml` npm package in the same sidecar. |
| LLM provider | **Anthropic SDK** (pluggable `LLMClient`) | Powers deliverability analysis, subject suggestions, anomaly summaries. Pluggable so SES-style self-hosters can swap providers; all calls use prompt caching. |
| Frontend | **Next.js 15 (App Router) + shadcn/ui** | Dashboard: send logs, delivery timeline, domain DNS assistant, deliverability charts, template editor/preview. Server Components for log queries; consumes the same REST API. Deferred to later phases — API/CLI ship first. |
| CLI | **Typer** | `eipctl` for domain setup, send, log search, suppression management — gives a usable product before the dashboard exists. |
| Containerisation | **Docker + docker-compose** | Self-hostable core: API, worker, beat, Postgres, Redis, SMTP relay, Node template sidecar, (optional) dashboard. |
| Testing | **pytest + pytest-asyncio** | Standard; `testcontainers` for real Postgres/Redis integration tests; `respx`/`responses` for HTTP mocking; `aiosmtpd` test fixtures for SMTP. |
| Code quality | **ruff** (lint+format), **mypy** (strict) | Fast, standard Python toolchain. |
| Package manager | **uv** | Fast, reproducible Python dependency resolution and locking. |
| Secrets / key storage | **Env-injected master key + Fernet** (`cryptography`) | DKIM private keys, SMTP passwords, webhook secrets, API keys stored encrypted-at-rest; pluggable to KMS for SaaS. |

### Project Structure

```
email-infrastructure-platform/
├── pyproject.toml
├── uv.lock
├── README.md
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── .env.example
├── openapi/
│   └── openapi.json                # exported OAS 3.1 spec (CI artifact)
├── migrations/                     # Alembic
│   ├── env.py
│   └── versions/
├── src/
│   └── eip/
│       ├── __init__.py
│       ├── main.py                 # FastAPI app factory
│       ├── config.py               # Pydantic Settings
│       ├── db/
│       │   ├── engine.py           # async engine/session
│       │   ├── models/             # SQLAlchemy ORM models (one file per domain group)
│       │   └── partitions.py       # partition creation helpers
│       ├── schemas/                # Pydantic request/response models
│       ├── api/
│       │   ├── deps.py             # auth, tenant resolution, rate-limit deps
│       │   ├── errors.py           # RFC 7807 problem responses
│       │   └── routers/            # send, messages, domains, streams, templates,
│       │                           #   suppressions, webhooks, ip_pools, inbound, ai
│       ├── core/
│       │   ├── security.py         # API key hashing, Fernet crypto, HMAC signing
│       │   ├── ratelimit.py        # Redis token bucket
│       │   └── idempotency.py      # idempotency-key store
│       ├── sending/
│       │   ├── backend.py          # SendingBackend protocol + implementations
│       │   ├── builder.py          # RFC 5322/MIME message assembly
│       │   ├── dkim.py             # DKIM signing
│       │   └── pipeline.py         # suppression check → render → sign → send
│       ├── smtp/
│       │   ├── relay.py            # aiosmtpd submission server (587)
│       │   └── inbound.py          # aiosmtpd inbound receiver (25)
│       ├── auth_dns/
│       │   ├── spf.py  dkim.py  dmarc.py  mta_sts.py  bimi.py
│       │   └── verifier.py         # orchestrates domain verification
│       ├── templating/
│       │   ├── renderer.py         # Jinja2 + sidecar dispatch
│       │   └── sidecar_client.py   # HTTP client to Node template renderer
│       ├── events/
│       │   ├── ingest.py           # record message_events
│       │   ├── suppression.py      # auto-suppress on hard bounce/complaint
│       │   └── dashboard.py        # rollup aggregations
│       ├── webhooks/
│       │   ├── dispatcher.py       # signed delivery with retry/backoff
│       │   └── signing.py
│       ├── warmup/
│       │   └── scheduler.py        # IP warm-up volume ramp
│       ├── ai/
│       │   ├── client.py           # LLMClient protocol + Anthropic impl
│       │   ├── deliverability.py   # pre-send analysis
│       │   ├── content.py          # subject/copy suggestions
│       │   └── anomaly.py          # bounce/complaint anomaly detection
│       ├── tasks/                  # Celery tasks + beat schedule
│       └── cli/                    # Typer `eipctl`
├── template-sidecar/               # Node service: react-email + mjml → HTML
│   ├── package.json
│   └── server.mjs
├── dashboard/                      # Next.js app (later phases)
└── tests/
    ├── unit/
    ├── integration/
    ├── e2e/
    └── fixtures/                   # sample MIME, ARF reports, DNS responses
```

The structure is grouped by concern (sending, auth_dns, events, webhooks, ai) so each phase adds modules without restructuring.

---

## Phase 1: Foundation — Project Skeleton, Config, Multi-Tenant Data Core

### Purpose
Establish the runnable application skeleton, configuration, database connectivity, the core multi-tenant tables, and authentication primitives. After this phase the API boots, migrations run against Postgres, and a tenant + API key can be created and authenticated — the substrate every later phase builds on.

### Tasks

#### 1.1 — Project scaffolding & tooling

**What**: Initialize the Python project, dependency management, linting, typing, and Docker compose for Postgres + Redis.

**Design**:
- `pyproject.toml` with `uv`, dependencies: `fastapi`, `uvicorn[standard]`, `gunicorn`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `pydantic-settings`, `celery[redis]`, `cryptography`, `dnspython`, `dkimpy`, `authheaders`, `aiosmtpd`, `aiosmtplib`, `jinja2`, `httpx`, `anthropic`, `typer`. Dev: `pytest`, `pytest-asyncio`, `ruff`, `mypy`, `testcontainers`, `respx`.
- `src/eip/config.py` — `Settings(BaseSettings)`:
```python
class Settings(BaseSettings):
    database_url: str
    redis_url: str = "redis://localhost:6379/0"
    master_encryption_key: str          # base64 32-byte Fernet key
    api_key_prefix: str = "eip_"
    default_rate_limit_per_second: int = 5
    sending_backend: Literal["smtp", "ses", "file", "null"] = "null"
    template_sidecar_url: str = "http://localhost:4000"
    llm_provider: Literal["anthropic", "none"] = "none"
    anthropic_api_key: str | None = None
    environment: Literal["dev", "test", "prod"] = "dev"
    model_config = SettingsConfigDict(env_prefix="EIP_", env_file=".env")
```
- `src/eip/main.py` — `create_app() -> FastAPI`, mounts routers, exception handlers, `/healthz` (DB + Redis ping) and `/openapi.json`.
- `docker-compose.yml` — services: `postgres:16`, `redis:7`, `api`, `worker`, `beat` (worker/beat added in later phases but defined now).

**Testing**:
- `Unit: Settings loads from env vars → correct typed values, defaults applied`
- `Unit: Settings missing master_encryption_key → ValidationError`
- `Integration: GET /healthz with DB+Redis up → 200 {"db":"ok","redis":"ok"}`
- `Integration: GET /healthz with DB down → 503`
- `CI: ruff check + mypy --strict pass on empty skeleton`

#### 1.2 — Database engine, migrations, partition helpers

**What**: Async SQLAlchemy engine/session, Alembic configured, and helpers to create monthly partitions for time-partitioned tables.

**Design**:
- `db/engine.py` — `create_async_engine(settings.database_url, pool_pre_ping=True)`; `async_session` factory; FastAPI dependency `get_session()`.
- `db/partitions.py`:
```python
async def ensure_partition(session, table: str, month: date) -> None:
    """CREATE TABLE IF NOT EXISTS <table>_YYYY_MM PARTITION OF <table>
       FOR VALUES FROM (month_start) TO (next_month_start)."""
```
- Alembic `env.py` wired to async engine; initial migration creates `tenants` and `users` (from 1.3) plus the `messages`/`message_events`/`inbound_messages`/`audit_log` parent partitioned tables (definitions land in later phases but the partition scaffolding is created here).

**Testing**:
- `Integration (testcontainers PG): run all migrations up then down → schema clean, no errors`
- `Unit: ensure_partition generates correct FROM/TO bounds for a given month`
- `Integration: ensure_partition twice for same month → idempotent (IF NOT EXISTS), no error`

#### 1.3 — Tenants, users, API keys, encryption & auth dependency

**What**: Implement `tenants` and `users` tables (Data Model 1), API-key issuance/verification, Fernet encryption, and the FastAPI auth dependency that resolves a tenant from a request.

**Design**:
- ORM models for `tenants` and `users` exactly per Data Model 1 DDL (plan, limits, `api_key_hash`, `api_key_prefix`, `smtp_username`, `smtp_password_hash`, `scopes`, role enum).
- `core/security.py`:
```python
def generate_api_key(prefix: str) -> tuple[str, str, str]:
    """Returns (full_key, prefix_token, sha256_hash). full_key shown once."""
def verify_api_key(presented: str, stored_hash: str) -> bool: ...
def fernet() -> Fernet: ...                  # from settings.master_encryption_key
def encrypt(plaintext: str) -> str / decrypt(token: str) -> str: ...
def sign_hmac_sha256(secret: bytes, body: bytes) -> str: ...
```
- `api/deps.py`:
```python
async def current_tenant(authorization: str = Header(...), session=Depends(get_session)) -> TenantContext:
    # parse "Bearer eip_<prefix>_<secret>", look up user by api_key_prefix,
    # constant-time verify hash, return TenantContext(tenant, user, scopes)
```
- Errors follow **RFC 7807** problem+json (`api/errors.py`): `401 unauthorized`, `403 insufficient_scope`.
- `cli/`: `eipctl tenant create --name --slug` and `eipctl apikey create --tenant --role` for bootstrapping.

**Testing**:
- `Unit: generate_api_key → verify_api_key(full, hash) True; tampered key False`
- `Unit: encrypt/decrypt round-trips; decrypt with wrong key raises`
- `Unit: sign_hmac_sha256 matches a known test vector`
- `Integration: request with valid Bearer key → current_tenant returns correct tenant; wrong key → 401 problem+json`
- `Integration: request with key lacking required scope → 403`
- `E2E (CLI): eipctl tenant create then apikey create → key printed once, usable for an authenticated request`

---

## Phase 2: Message Construction & Sending Backends (the engine core)

### Purpose
Build the heart of the product: assembling RFC-compliant MIME messages, signing them with DKIM, and dispatching through a pluggable sending backend. This phase delivers the ability to actually send an email (to a file/null backend in tests, real SMTP/SES in prod) — the core value proposition.

### Tasks

#### 2.1 — Domain, IP pool, IP address, and message-stream tables

**What**: Implement `sending_domains`, `ip_pools`, `ip_addresses`, and `message_streams` per Data Model 1.

**Design**: ORM models and Alembic migration matching the Data Model 1 DDL verbatim, including:
- `sending_domains` full auth stack columns (spf/dkim/dmarc/mta_sts/tls_rpt/bimi statuses, `dkim_private_key_ref` storing a Fernet token, `dns_records` JSONB).
- `ip_addresses.warmup_status` state set: `cold → warming → warm → hot`.
- `message_streams.stream_type`: `transactional | broadcast | inbound`, with FK to domain and pool.
- Seed a default `shared` IP pool and a default `transactional` stream on tenant creation.

**Testing**:
- `Integration: insert domain with duplicate (tenant_id, domain) → UNIQUE violation`
- `Integration: create tenant → default shared pool + default transactional stream auto-created`
- `Unit: dkim_private_key_ref stored as Fernet token, decryptable to the PEM key`

#### 2.2 — MIME message builder (RFC 5321/5322 + MIME 2045–2049)

**What**: Assemble a standards-compliant email from structured input.

**Design**:
- `sending/builder.py`:
```python
@dataclass
class OutboundMessage:
    from_address: str; from_name: str | None
    to: list[str]; cc: list[str]; bcc: list[str]; reply_to: str | None
    subject: str
    html_body: str | None; text_body: str | None
    headers: dict[str, str]
    attachments: list[Attachment]
    tags: list[str]; metadata: dict
    list_unsubscribe_post: bool          # RFC 8058

def build_mime(msg: OutboundMessage, *, message_id: str, sending_domain: str) -> EmailMessage:
    # - RFC 5322 headers (From, To, Cc, Reply-To, Subject, Date, Message-ID)
    # - multipart/alternative for text+html; multipart/mixed when attachments present
    # - inject List-Unsubscribe + List-Unsubscribe-Post: List-Unsubscribe=One-Click
    #   when list_unsubscribe_post (RFC 8058)
    # - sanitize headers, enforce UTF-8 (RFC 6532 / MIME encoded-words)
```
- Message-ID format: `<{uuid}@{sending_domain}>` (RFC 5322).
- Validation: at least one of html/text required; recipient count limit; total size limit (default 25 MB) from settings.

**Testing**:
- `Unit: text+html input → multipart/alternative with both parts, correct headers`
- `Unit: with attachment → multipart/mixed, base64 part, correct Content-Disposition`
- `Unit: list_unsubscribe_post=True → both List-Unsubscribe and List-Unsubscribe-Post headers present`
- `Unit: non-ASCII subject → RFC 2047 encoded-word header, decodes back correctly`
- `Unit: no body parts → ValidationError`
- `Fixture: built message parses cleanly with stdlib email.parser`

#### 2.3 — DKIM signing (RFC 6376)

**What**: Sign outbound MIME with the domain's DKIM key.

**Design**:
- `sending/dkim.py`:
```python
def sign(raw_message: bytes, *, domain: str, selector: str, private_key_pem: bytes,
         headers: list[bytes] = [b"from", b"to", b"subject", b"date"]) -> bytes:
    # returns DKIM-Signature header bytes, prepended to message
def generate_keypair(bits: int = 2048) -> tuple[str, str]:
    # returns (private_pem, dns_public_record "v=DKIM1; k=rsa; p=...")
```
- Uses `dkimpy`. Keypair generated at domain creation; private PEM encrypted via Fernet into `sending_domains.dkim_private_key_ref`; public record surfaced in `dns_records`.

**Testing**:
- `Unit: generate_keypair → valid RSA keypair, public record parseable`
- `Unit: sign() output verifies with dkim.verify() given the public key`
- `Unit: tampering with body after signing → verify() fails`

#### 2.4 — Pluggable sending backends

**What**: Define the `SendingBackend` protocol and implement `null`, `file`, `smtp`, and `ses` backends.

**Design**:
- `sending/backend.py`:
```python
class SendResult(TypedDict):
    accepted: bool; smtp_code: int | None; smtp_response: str; provider_message_id: str | None

class SendingBackend(Protocol):
    async def send(self, raw_message: bytes, *, envelope_from: str,
                   recipients: list[str], ip_address: str | None) -> SendResult: ...

class NullBackend:   # always accepts, records nothing
class FileBackend:   # writes .eml to a maildir for local dev
class SmtpRelayBackend:  # aiosmtplib → recipient MX with STARTTLS (RFC 3207)
class SesBackend:    # boto3 SendRawEmail; maps SES messageId/errors to SendResult
```
- Backend selected by `settings.sending_backend`; factory in `sending/backend.py`.

**Testing**:
- `Unit: NullBackend.send → accepted=True`
- `Integration: FileBackend.send → .eml written, parseable`
- `Integration (aiosmtpd fixture): SmtpRelayBackend delivers to a local catcher → SendResult accepted, 250 captured`
- `Integration (mocked boto3): SesBackend maps SES response → provider_message_id set; SES error → accepted=False with code`

---

## Phase 3: Send API, Idempotency, Suppression & the Event Log

### Purpose
Expose the sending engine over the REST API with idempotency, pre-send suppression enforcement, and the immutable delivery event log. After this phase a developer can POST a send request and retrieve its delivery timeline — the platform is minimally usable end-to-end via API.

### Tasks

#### 3.1 — Messages, message_events, suppression_entries tables

**What**: Implement the three high-volume tables per Data Model 1, partitioned by time.

**Design**:
- `messages` (PARTITION BY RANGE created_at), `message_events` (PARTITION BY RANGE timestamp), `suppression_entries` exactly per Data Model 1 DDL, including all indexes (GIN on `to_addresses`/`tags`, partial idempotency index, partial bounce/complaint event indexes).
- Message status state machine: `queued → sending → sent → delivered`; terminal failure branches `bounced | complained | deferred | failed`. Enumerated and enforced in the service layer.
- `events/ingest.py`:
```python
async def record_event(session, *, message_id, tenant_id, event_type, recipient,
                       **fields) -> None:
    # append message_events row; advance messages.status per transition table;
    # set messages.delivered_at/opened_at/clicked_at convenience columns
```

**Testing**:
- `Integration: insert message into current month → lands in correct partition`
- `Unit: transition table — sent→delivered allowed; delivered→queued rejected`
- `Integration: record_event('delivered') → message.status='delivered', delivered_at set`

#### 3.2 — Idempotency & rate limiting

**What**: Idempotency-key dedup (Resend-style) and per-tenant token-bucket rate limiting.

**Design**:
- `core/idempotency.py`: on send, if `Idempotency-Key` header present, check Redis `idem:{tenant}:{key}` (TTL 24h). On miss, reserve; on hit, return the stored prior response (200 with original message id). Also enforced by the partial unique index `idx_messages_idempotency` as a backstop.
- `core/ratelimit.py`: Redis token bucket keyed `rl:{tenant}` at `tenant.rate_limit_per_second`; also enforce daily/monthly counters against `daily_send_limit`/`monthly_send_limit`. On exceed → `429` with `Retry-After` and `X-RateLimit-*` headers.

**Testing**:
- `Integration: two sends with same Idempotency-Key → one message created, identical response`
- `Integration: burst above rate_limit_per_second → 429 with Retry-After`
- `Integration: send beyond daily_send_limit → 429 daily_limit_exceeded`

#### 3.3 — Suppression enforcement & auto-suppression

**What**: Block sends to suppressed recipients and auto-add suppressions on hard bounce / complaint (stream-scoped, per Postmark model).

**Design**:
- `events/suppression.py`:
```python
async def is_suppressed(session, tenant_id, stream_id, email) -> SuppressionEntry | None
async def suppress(session, *, tenant_id, stream_id, email, type, source_message_id, reason)
async def on_terminal_event(session, event):
    # message.bounced(hard) → suppress(type='hard_bounce')
    # message.complained     → suppress(type='spam_complaint')
    # honors list_unsubscribe → suppress(type='list_unsubscribe')
```
- Stream-scoped lookup: a suppression with `stream_id=NULL` is account-wide; with a `stream_id` it is stream-specific. Send checks both.
- Compliance suppressions (`type='compliance'`) are account-wide and never auto-expire.

**Testing**:
- `Unit: hard bounce event → suppression_entries row, type=hard_bounce, scoped to stream`
- `Integration: send to suppressed recipient → 422 recipient_suppressed, no message created`
- `Integration: bounce on transactional stream does not suppress same address on broadcast stream`
- `Unit: complaint → spam_complaint suppression created`

#### 3.4 — Send pipeline & POST /v1/email

**What**: Wire the pipeline (resolve stream/domain → suppression check → render → DKIM sign → enqueue → backend send → record events) behind the public send endpoint.

**Design**:
- `sending/pipeline.py` orchestrates: validate request → resolve `message_stream` (default if unspecified) and `sending_domain` → suppression check per recipient → build MIME → DKIM sign → persist `messages` row (`queued`) → enqueue Celery `send_message` task → task calls backend, records `sent`/`deferred`/`bounced` events.
- API (`api/routers/send.py`), OpenAPI 3.1:
```
POST /v1/email
  Headers: Authorization: Bearer, Idempotency-Key (optional)
  Body: { "from": "...", "to": [...], "cc": [...], "bcc": [...],
          "reply_to": "...", "subject": "...", "html": "...", "text": "...",
          "stream": "transactional", "template_alias": null, "variables": {},
          "tags": [...], "headers": {}, "attachments": [...], "metadata": {} }
  201 → { "message_id": "<uuid@domain>", "id": uuid, "status": "queued" }
  207 → partial: per-recipient accept/suppressed breakdown for multi-recipient
  422 → validation / recipient_suppressed problem+json
POST /v1/email/batch  → array, up to 500 messages
```
- `from` domain must match a verified `sending_domain`, else `422 unverified_sending_domain`.

**Testing**:
- `Integration (null backend): POST /v1/email valid → 201 queued; worker runs → status=sent, message_events has sent`
- `Integration: from-domain not verified → 422 unverified_sending_domain`
- `Integration: one suppressed + one clear recipient → 207 with per-recipient breakdown`
- `Integration: batch of 600 → 422 batch_too_large`
- `E2E: send → GET timeline shows queued+sent events`

#### 3.5 — Message log & timeline API

**What**: Searchable delivery log and per-message timeline.

**Design**:
```
GET /v1/messages?recipient=&status=&stream=&tag=&from=&to=&cursor=&limit=
   → cursor-paginated list (keyset on created_at, id)
GET /v1/messages/{id}        → message detail
GET /v1/messages/{id}/events → ordered message_events (the delivery timeline)
```
- Recipient search uses the GIN index on `to_addresses`. Cursor pagination, not OFFSET, for scale.

**Testing**:
- `Integration: search by recipient → only matching messages`
- `Integration: filter status=delivered → only delivered`
- `Integration: timeline endpoint → events in timestamp order`
- `Integration: keyset pagination → no duplicates/gaps across pages`

---

## Phase 4: Domain Authentication & DNS Configuration Assistant

### Purpose
Implement the SPF/DKIM/DMARC (and MTA-STS/TLS-RPT/BIMI) configuration assistant that lets customers verify a custom sending domain. This unblocks real sending (the send API requires a verified domain) and delivers a headline differentiator: guided, validated DNS setup.

### Tasks

#### 4.1 — DNS record generation & domain onboarding API

**What**: On adding a domain, generate the required DNS records and persist them; expose CRUD.

**Design**:
- `auth_dns/verifier.py` generates `dns_records` JSONB: SPF (`v=spf1 include:<platform> -all`), DKIM (`<selector>._domainkey` from generated keypair), DMARC (`_dmarc` with platform `rua`), MTA-STS CNAME/policy, TLS-RPT, optional BIMI.
- API:
```
POST /v1/domains { "domain": "mail.example.com" }
   → 201 { id, status:"pending", dns_records:[{type,name,value,purpose}] }
GET  /v1/domains/{id}            → full auth status
POST /v1/domains/{id}/verify     → trigger immediate re-check
DELETE /v1/domains/{id}
```

**Testing**:
- `Unit: generate records for domain → SPF/DKIM/DMARC entries with correct names/values`
- `Integration: POST /v1/domains → dns_records persisted, DKIM keypair generated & encrypted`

#### 4.2 — SPF / DKIM / DMARC / MTA-STS / BIMI validators

**What**: Query live DNS and validate each authentication mechanism.

**Design**:
- `auth_dns/spf.py` `check_spf(domain) -> {status, record}` (RFC 7208 — confirm include present, `-all`/`~all`).
- `auth_dns/dkim.py` `check_dkim(domain, selector, expected_pubkey) -> {status}` (RFC 6376 — published key matches).
- `auth_dns/dmarc.py` `check_dmarc(domain) -> {status, policy, rua}` (RFC 7489 — parse `p=`, warn on `p=none`).
- `auth_dns/mta_sts.py`, `bimi.py` similarly. All async via `dnspython`, with resolver injectable for tests.
- `verify_domain(session, domain_id)` runs all checks, updates per-mechanism status columns and overall `status`, sets `last_verified_at`. Scheduled re-verify via Celery Beat for `pending` domains every 5 min, verified domains daily.

**Testing**:
- `Unit (mock resolver): SPF with include + -all → pass; missing include → fail`
- `Unit: DMARC p=none → status pass but issue flagged "policy is none"`
- `Unit: DKIM published key mismatch → fail`
- `Integration: verify_domain all-pass → domain.status=verified, last_verified_at set`
- `Integration: partial pass (DKIM fail) → status=pending, dkim_status=fail`

#### 4.3 — Domain health view & issues list

**What**: A single domain-health response with an actionable issues list (feeds the assistant and later the AI fix suggestions).

**Design**: `GET /v1/domains/{id}/health` returns overall score plus `issues: [{severity, check, message, fix}]` (e.g. `critical/dmarc/"DMARC policy is none; set p=quarantine"`). Severity from NIST TN-1945 guidance.

**Testing**:
- `Unit: domain with p=none + no BIMI → issues list contains dmarc warning + bimi info`
- `Integration: fully configured domain → score 100, empty issues`

---

## Phase 5: Webhooks & Bounce/Complaint Ingestion

### Purpose
Close the deliverability loop: ingest delivery results (bounces, complaints, opens, clicks) from the sending backend and ISP feedback, and fan them out to customer webhooks with HMAC-SHA256 signatures. This makes suppression automatic and gives customers real-time event streams.

### Tasks

#### 5.1 — Webhooks table & management API

**What**: Implement `webhooks` table and CRUD with per-endpoint signing secret.

**Design**: `webhooks` table per Data Model 1. On create, generate a secret, return it once, store `secret_hash` (Fernet-encrypted actual secret needed for signing — store encrypted secret, not just a hash, since we must re-sign). Subscriptable `event_types`, optional `stream_id` scoping.
```
POST /v1/webhooks { url, event_types:[...], stream? } → 201 { id, secret (once) }
GET/PATCH/DELETE /v1/webhooks/{id}
```

**Testing**:
- `Integration: create webhook → secret returned once; subsequent GET omits secret`
- `Unit: event_types validated against known set`

#### 5.2 — Signed webhook dispatcher with retry

**What**: Deliver events to subscribed endpoints with signature and exponential backoff.

**Design**:
- `webhooks/dispatcher.py` Celery task: build canonical JSON payload `{ "type", "message_id", "recipient", "timestamp", "data" }`, sign `HMAC-SHA256(secret, timestamp + "." + body)` → headers `X-EIP-Signature`, `X-EIP-Timestamp`. Retry schedule `[1m, 5m, 30m, 2h, 6h]`; after final failure increment `failure_count`, set `last_failure_at`; auto-disable after N consecutive failures.
- Fan-out: when `record_event` writes an event whose type is subscribed, enqueue dispatch to all matching active webhooks (account-wide or stream-scoped).

**Testing**:
- `Integration (respx): event recorded → POST to webhook with valid signature, 200 → last_success_at set`
- `Unit: signature verifiable by recomputing HMAC over timestamp.body`
- `Integration: endpoint returns 500 → retried per backoff; after max → disabled`
- `Integration: stream-scoped webhook only receives its stream's events`

#### 5.3 — Bounce/complaint ingestion (provider callbacks + ARF)

**What**: Ingest delivery results from the sending backend and ISP feedback loops, normalize to `message_events`, trigger suppression.

**Design**:
- `api/routers/inbound_events.py`:
  - `POST /internal/ses-notifications` — parse SNS bounce/complaint/delivery JSON → map to event types and `bounce_type` (hard/soft).
  - `POST /internal/arf` — parse RFC 5965 ARF complaint reports → `complained` events with `complaint_feedback_type`.
  - SMTP relay backend reports sync `250/4xx/5xx` → `delivered`/`deferred`/`bounced` directly.
- Each ingested event calls `record_event` then `on_terminal_event` (auto-suppress) then webhook fan-out.

**Testing**:
- `Unit (fixture SNS hard bounce): → bounced event, bounce_type=hard, suppression added`
- `Unit (fixture ARF report): → complained event, feedback_type parsed`
- `Integration: soft bounce → deferred, no suppression`
- `Integration: bounce event → matching webhook fired`

---

## Phase 6: Templates & Rendering (Jinja2, MJML, React Email)

### Purpose
Add stored, versioned templates with variable substitution and multi-engine rendering, including the React-Email component workflow that is a key differentiator. After this phase developers can send by `template_alias` instead of inlining HTML.

### Tasks

#### 6.1 — Templates table & versioning API

**What**: Implement `templates` (versioned, immutable rows) per Data Model 1 and CRUD.

**Design**: `templates` table; active version = `MAX(version)` per `(tenant_id, alias)`. `template_type ∈ {standard, react_email, mjml}`. `variables` JSONB declares name/required/default.
```
POST /v1/templates { alias, name, subject, html, text, type, variables } → creates v1
PUT  /v1/templates/{alias}  → publishes a new version (immutable)
GET  /v1/templates/{alias}?version=  → version (default latest)
POST /v1/templates/{alias}/activate { version }  → set active version
```

**Testing**:
- `Integration: PUT existing alias → new version row, old retained`
- `Integration: activate older version → that version resolved on send`
- `Unit: missing required variable declared but no default → flagged`

#### 6.2 — Template renderer & Node sidecar

**What**: Render a template + variables to final HTML/text across engines.

**Design**:
- `templating/renderer.py`: `standard` → Jinja2; `mjml`/`react_email` → POST to Node sidecar `template-sidecar/server.mjs` (`/render/mjml`, `/render/react`) which compiles to HTML; result re-substituted via Jinja2 for variables. Variable validation against declared schema before render; missing-required → `422`.
- Sidecar: tiny Express service using `mjml` and `@react-email/render` npm packages, run as its own compose service.

**Testing**:
- `Unit: Jinja2 standard template + vars → expected HTML; missing required var → error`
- `Integration (sidecar up): MJML template → valid responsive HTML`
- `Integration: react_email template → rendered HTML contains expected content`
- `Integration: send with template_alias → rendered body used; variables interpolated`

#### 6.3 — Preview endpoint

**What**: Render without sending, for dashboard/CLI preview.

**Design**: `POST /v1/templates/{alias}/preview { variables, version? } → { subject, html, text }`. No message persisted.

**Testing**:
- `Integration: preview → rendered output, no messages row created`

---

## Phase 7: IP Warm-up, Reputation Monitoring & Deliverability Dashboard Data

### Purpose
Operationalize deliverability: schedule IP warm-up volume ramps for dedicated IPs, monitor blocklists and reputation, and produce the rolled-up metrics that power the deliverability dashboard. This is the operations-team value and the data foundation for AI anomaly detection.

### Tasks

#### 7.1 — IP warm-up scheduler

**What**: Ramp daily send volume for `warming` IPs per an M3AAWG-style schedule.

**Design**:
- `warmup/scheduler.py`: `warmup_target_for(day:int, target:int) -> int` returns an allowed daily cap following a standard ramp (e.g. 50, 100, 500, 1000, ... doubling toward target). Celery Beat daily job advances `warmup_started_at`-based day count, updates `ip_addresses.current_daily_volume` cap, transitions `warming→warm→hot` when target sustained. Send pipeline respects the per-IP cap when assigning an IP from a dedicated pool.

**Testing**:
- `Unit: warmup_target_for(day=1) < day=7 < day=30; caps at target`
- `Integration: warming IP at cap → pipeline routes overflow to shared pool / defers`
- `Integration: sustained target volume → status transitions warming→warm`

#### 7.2 — Reputation & blocklist monitoring

**What**: Periodically check IPs against DNSBLs and record reputation/blocklist state.

**Design**: Celery Beat job queries configured DNSBLs (e.g. Spamhaus zen) per IP via `dnspython`; sets `ip_addresses.is_blocklisted`, `blocklist_names`, `last_checked_at`. On new listing, create an `ai_suggestion`/alert and fire a webhook (`ip.blocklisted`).

**Testing**:
- `Unit (mock resolver): listed IP → is_blocklisted=True, name recorded`
- `Integration: new listing → alert/webhook emitted once (not repeatedly)`

#### 7.3 — Deliverability rollups

**What**: Time-bucketed delivery metrics per stream and per receiving domain.

**Design**:
- `events/dashboard.py` Celery Beat job aggregates `message_events` into a `deliverability_rollups` table (hourly/daily buckets): sent, delivered, hard/soft bounced, complained, opened, clicked, rates, `per_domain` JSONB (adapted from Suggestion 3's `rm_deliverability_dashboard`).
```
GET /v1/analytics/deliverability?stream=&from=&to=&bucket=1h|1d
   → time series of {bucket, sent, delivered, bounce_rate, complaint_rate, open_rate}
```

**Testing**:
- `Integration: seed events → rollup job → correct counts & rates per bucket`
- `Unit: bounce_rate = bounced/sent; zero sent → rate null not divide-by-zero`
- `Integration: analytics endpoint returns series filtered by stream and window`

---

## Phase 8: SMTP Relay & Inbound Email

### Purpose
Add the SMTP submission relay (so any legacy/library client can send without the REST API) and inbound email receiving with parsing and authentication results — covering the "should-have" inbound feature and broadening integration surface.

### Tasks

#### 8.1 — SMTP submission relay (port 587)

**What**: Accept authenticated SMTP submissions and route them through the same send pipeline.

**Design**:
- `smtp/relay.py` using `aiosmtpd`: STARTTLS (RFC 3207) on 587; AUTH PLAIN/LOGIN (RFC 4954) against `users.smtp_username`/`smtp_password_hash`; on `DATA`, parse the MIME, resolve tenant from the authenticated user, feed into `sending/pipeline.py` (suppression, sign, send, event recording). SMTP error codes mapped from pipeline results (e.g. suppressed → `550`).

**Testing**:
- `Integration (smtplib client): AUTH + send via 587 → message created, status sent`
- `Integration: bad credentials → 535 auth failed`
- `Integration: plaintext without STARTTLS where required → 530`
- `Integration: send to suppressed recipient → 550`

#### 8.2 — Inbound receiving & parsing (port 25)

**What**: Receive inbound mail for inbound-type streams, parse, compute auth results, persist, and webhook.

**Design**:
- `inbound_messages` table per Data Model 1. `smtp/inbound.py` (aiosmtpd) accepts mail for configured inbound domains, parses MIME (text/html/stripped/attachments), computes SPF/DKIM/DMARC/ARC via `authheaders` (RFC 8617), spam score heuristic, persists, then POSTs the structured payload to the stream's webhook (`inbound.received`), signed.

**Testing**:
- `Integration (fixture .eml): inbound message → parsed fields correct, auth results recorded`
- `Unit: DKIM-signed inbound → dkim_result=pass`
- `Integration: inbound stored → signed inbound webhook fired`

---

## Phase 9: AI-Native Features

### Purpose
Deliver the AI differentiators: pre-send deliverability analysis, subject/copy suggestions, and bounce/complaint anomaly detection. These build on the event log (Phase 3/5), rollups (Phase 7), and domain health (Phase 4).

### Tasks

#### 9.1 — LLM client & ai_suggestions table

**What**: Pluggable LLM client (with prompt caching) and the `ai_suggestions` store per Data Model 1.

**Design**:
- `ai/client.py`: `LLMClient` protocol; `AnthropicClient` using the Anthropic SDK with **prompt caching** on the static system prompt; `NoneClient` (AI disabled). Structured output via JSON-schema-constrained responses.
- `ai_suggestions` table per Data Model 1 (suggestion_type, entity_type/id, suggestion JSONB, confidence, status, accepted_by).

**Testing**:
- `Unit (mock LLM): client returns parsed structured suggestion`
- `Integration: suggestion persisted with type/entity/confidence`
- `Unit: llm_provider=none → AI endpoints return 501 not_enabled`

#### 9.2 — Pre-send deliverability assistant

**What**: Analyze a draft (subject + html/text + sending domain health) and flag spam triggers, auth gaps, and image-to-text ratio issues.

**Design**:
- `ai/deliverability.py`: combines deterministic checks (spam-trigger wordlist, image:text ratio, link count, missing text part, domain auth status from Phase 4) with an LLM pass for nuanced phrasing. System prompt template enumerates the rubric; returns `{score, issues:[{severity, category, message, fix}]}`.
```
POST /v1/ai/deliverability/analyze { subject, html, text, stream }
   → { score, issues:[...] }
```

**Testing**:
- `Unit: spam-trigger words present → flagged regardless of LLM`
- `Unit: html with no text part → image_to_text issue`
- `Integration (mock LLM): analyze → score + merged deterministic+LLM issues`

#### 9.3 — Subject/copy suggestions

**What**: Suggest subject lines/preheaders and personalized transactional copy variants.

**Design**: `ai/content.py`, `POST /v1/ai/content/suggest { template_alias?, subject?, context }` → ranked `suggested_subjects` / `body_variants` with reasoning; persisted as `ai_suggestions` for accept/reject tracking.

**Testing**:
- `Integration (mock LLM): returns N ranked suggestions, persisted with status=pending`
- `Integration: accept suggestion → status=accepted, accepted_by set`

#### 9.4 — Bounce/complaint anomaly detection

**What**: Detect abnormal bounce/complaint rate spikes from rollups and emit alerts before ISPs react.

**Design**:
- `ai/anomaly.py` Celery Beat job: compute rolling baseline (e.g. 7-day mean/stddev) from `deliverability_rollups`; flag when current bucket exceeds baseline by a z-score threshold; LLM summarizes likely cause from recent events. Emits `ai_suggestion` (`bounce_anomaly`/`complaint_anomaly`) and a webhook alert.

**Testing**:
- `Unit: synthetic spike series → anomaly flagged with severity`
- `Unit: steady series → no anomaly`
- `Integration: anomaly → ai_suggestion row + webhook fired once per incident`

---

## Phase 10: CLI, Dashboard & Audit Log

### Purpose
Deliver the user-facing surfaces — a complete `eipctl` CLI and the Next.js dashboard — plus the audit log for compliance. This makes the platform usable by humans, not just programmatic clients.

### Tasks

#### 10.1 — audit_log & coverage

**What**: Implement `audit_log` (partitioned) per Data Model 1 and emit entries for all mutating actions.

**Design**: `audit_log` table; an `audit(action, entity_type, entity_id, diff, actor)` helper invoked from service layer on create/update/delete of domains, templates, webhooks, suppressions, keys, streams. `actor_type ∈ {user, service_account, system, ai, smtp_relay, webhook}`.

**Testing**:
- `Integration: create domain → audit_log row with diff and actor`
- `Integration: GET /v1/audit?entity_type=domain → entries`

#### 10.2 — eipctl CLI completion

**What**: Full Typer CLI over the REST API.

**Design**: Commands: `domains add|verify|health`, `email send|search|show`, `templates push|preview|activate`, `suppressions list|add|remove`, `webhooks add|list`, `analytics deliverability`, `ai analyze`. Reads API key from `EIP_API_KEY`/`~/.eip/config`.

**Testing**:
- `E2E: eipctl domains add → verify → email send → email show full flow against test server`
- `Unit: CLI arg parsing & output formatting (table/json)`

#### 10.3 — Dashboard (Next.js)

**What**: Web dashboard for logs, timeline, domain assistant, deliverability charts, template editor/preview.

**Design**: Next.js 15 App Router + shadcn/ui; pages: Send Logs (search + detail timeline), Domains (DNS records + live verification status + health issues), Deliverability (charts from `/v1/analytics`), Templates (editor + preview + version history), Suppressions, Webhooks, Settings/API keys. Auth via session-exchanged API key. Consumes only the public REST API.

**Testing**:
- `E2E (Playwright): add domain → DNS records shown → verify reflects status`
- `E2E: search a message → open timeline → events render`
- `E2E: edit template → preview renders`
- `Component: deliverability chart renders from mocked analytics payload`

---

## Phase 11: Hardening, Security, Compliance & Release

### Purpose
Production-readiness: OWASP hardening, compliance features (CAN-SPAM/GDPR), retention enforcement, observability, OpenAPI export, and packaged Docker release.

### Tasks

#### 11.1 — Security hardening (OWASP Top 10)

**What**: Audit and close OWASP categories across API/dashboard.

**Design**: Enforce HTTPS-only; API keys hashed (never stored plain); webhook secrets encrypted; input validation via Pydantic (injection); per-tenant authorization checks on every resource (broken-access-control); rate limits and request size caps; security headers on dashboard; dependency audit in CI (`pip-audit`). RFC 7807 error bodies leak no internals.

**Testing**:
- `Integration: tenant A cannot read tenant B's message by id → 404/403`
- `Integration: oversized payload → 413`
- `Security test: SQL-injection-style inputs in search → parameterized, no leak`
- `CI: pip-audit gate`

#### 11.2 — Compliance: retention, unsubscribe, data export/erasure

**What**: CAN-SPAM/GDPR features.

**Design**: Celery Beat retention pruner drops partitions older than `tenant.retention_days`. One-click unsubscribe endpoint handling `List-Unsubscribe-Post` (RFC 8058) → creates `list_unsubscribe` suppression. GDPR: `POST /v1/compliance/export` (recipient data) and `POST /v1/compliance/erase` (recipient erasure across messages/events/suppressions).

**Testing**:
- `Integration: retention job → partitions older than N days dropped`
- `Integration: POST unsubscribe (one-click) → suppression created`
- `Integration: erase request → recipient PII removed/redacted, audit entry written`

#### 11.3 — Observability, OpenAPI export & Docker release

**What**: Metrics/logging, exported spec, and the shippable artifact.

**Design**: Structured JSON logging with correlation IDs; Prometheus `/metrics` (send rate, queue depth, webhook failures, delivery latency); export `openapi/openapi.json` in CI and validate it is OAS 3.1; multi-stage `Dockerfile`; `docker-compose.yml` brings up the full self-hostable stack; `.env.example` documents all settings; README quickstart.

**Testing**:
- `Integration: /metrics exposes expected counters`
- `CI: exported openapi.json validates against OAS 3.1 schema`
- `E2E: docker-compose up → healthz green → send via API succeeds (file backend)`
- `Smoke: fresh clone → documented quickstart → first email sent`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (tenants, auth, db)        ─── required by everything
    │
Phase 2: Message build + sending backends      ─── requires 1
    │
Phase 3: Send API + events + suppression       ─── requires 2   (core value ships here)
    │
    ├── Phase 4: Domain auth / DNS assistant    ─── requires 3 (send needs verified domain)
    │
    ├── Phase 5: Webhooks + bounce ingestion    ─── requires 3
    │
    ├── Phase 6: Templates + rendering          ─── requires 3   ┐ can parallel
    │                                                            │ with 4 & 5
    Phase 7: Warm-up + reputation + rollups     ─── requires 3,5
         │
         ├── Phase 8: SMTP relay + inbound      ─── requires 3,5 (parallel with 7,9)
         │
         └── Phase 9: AI features               ─── requires 4,5,7
              │
         Phase 10: CLI + dashboard + audit      ─── requires 3-9 (surfaces everything)
              │
         Phase 11: Hardening + compliance + release ─── requires all
```

**Parallelism opportunities:**
- After Phase 3: Phases 4, 5, and 6 can be developed concurrently (independent modules).
- After Phase 5: Phase 7 (rollups/warm-up) and Phase 8 (SMTP/inbound) can proceed in parallel.
- Phase 9 (AI) depends on 4/5/7 but can overlap with Phase 8.
- The Node template sidecar (Phase 6) and the Next.js dashboard (Phase 10) can be built by a frontend-focused track in parallel with backend phases once their API contracts exist.

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests for the phase pass (`pytest`); new code has tests.
3. `ruff check` and `ruff format --check` pass.
4. `mypy --strict` passes for changed modules.
5. Alembic migration created and reversible (`upgrade`/`downgrade` tested against a real Postgres via testcontainers); new partitioned tables have working partition creation.
6. The phase's feature works end-to-end (demonstrated by an E2E or integration test exercising the public API/CLI).
7. New configuration options added to `Settings` and documented in `.env.example`.
8. New API endpoints appear in the auto-generated `/openapi.json` and validate as OAS 3.1.
9. New webhook event types (if any) documented and covered by a signature-verification test.
10. `docker-compose up` still brings the stack to a green `/healthz`.
11. Relevant standards referenced in code comments where they constrain behavior (e.g. `# RFC 8058 one-click unsubscribe`).
```
