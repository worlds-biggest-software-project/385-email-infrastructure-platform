# Standards & API Reference

> Project: Email Infrastructure Platform · Generated: 2026-05-06

## Industry Standards & Specifications

### IETF / RFC — Core Email Protocols

- **RFC 5321 — Simple Mail Transfer Protocol (SMTP)**
  URL: https://datatracker.ietf.org/doc/html/rfc5321
  The foundational standard governing how email is transmitted between mail servers. Any email infrastructure platform must conform to this specification for message routing, command syntax, and error codes. A revised draft (`draft-ietf-emailcore-rfc5321bis`) supersedes some earlier RFCs and is in active standardisation.

- **RFC 5322 — Internet Message Format**
  URL: https://datatracker.ietf.org/doc/html/rfc5322
  Defines the syntax and semantics of email message headers and body. Specifies how From, To, Subject, Date, and other headers must be structured. Essential for correct message construction and parsing.

- **RFC 2045–2049 — MIME (Multipurpose Internet Mail Extensions)**
  URL: https://datatracker.ietf.org/doc/html/rfc2045
  A family of five RFCs that extend RFC 5322 to support multipart messages, HTML bodies, file attachments, and non-ASCII character sets. Required for sending rich HTML emails with embedded assets or attachments.

- **RFC 3501 / RFC 9051 — IMAP4 (Internet Message Access Protocol)**
  URL: https://datatracker.ietf.org/doc/html/rfc9051
  Governs how mail clients retrieve and synchronise messages from mail servers. RFC 9051 (IMAP4rev2) is the current standard, though RFC 3501 (IMAP4rev1) remains the most widely deployed. Relevant for platforms that also provide inbound email access.

- **RFC 1939 — POP3 (Post Office Protocol v3)**
  URL: https://datatracker.ietf.org/doc/html/rfc1939
  An older retrieval protocol still used where IMAP is unavailable. Relevant for platforms supporting legacy inbound email clients.

- **RFC 8620 — JMAP (JSON Meta Application Protocol)**
  URL: https://datatracker.ietf.org/doc/html/rfc8620
  A modern, JSON-based protocol designed to replace IMAP/POP3 for efficient email synchronisation. Supports batched API calls, push notifications, and delta updates. RFC 8621 extends JMAP specifically for mail.

- **RFC 8621 — JMAP for Mail**
  URL: https://datatracker.ietf.org/doc/html/rfc8621
  Defines the email-specific data types (Mailbox, Thread, Email, EmailSubmission) built on the JMAP core. An emerging alternative to IMAP for modern email infrastructure.

### IETF / RFC — Email Authentication

- **RFC 7208 — SPF (Sender Policy Framework)**
  URL: https://datatracker.ietf.org/doc/html/rfc7208
  Specifies how domain owners publish DNS records listing authorised sending IP addresses. Receiving servers check these records to validate the envelope-from domain. Fundamental anti-spoofing layer that all email platforms must configure for customer domains.

- **RFC 6376 — DKIM (DomainKeys Identified Mail)**
  URL: https://datatracker.ietf.org/doc/html/rfc6376
  Defines a cryptographic signing mechanism where the sending server adds a signature to outbound messages, verifiable via a public key in DNS. Prevents message tampering and confirms domain ownership. Required by Google and Yahoo for bulk senders since 2024.

- **RFC 7489 — DMARC (Domain-based Message Authentication, Reporting and Conformance)**
  URL: https://datatracker.ietf.org/doc/html/rfc7489
  Builds on SPF and DKIM by enabling domain owners to publish a policy (none / quarantine / reject) for how receivers should handle authentication failures, and to receive aggregate and forensic reports. Central to deliverability management at scale.

- **RFC 8617 — ARC (Authenticated Received Chain)**
  URL: https://datatracker.ietf.org/doc/html/rfc8617
  Addresses the DMARC forwarding problem: when messages pass through mailing lists or forwarders, SPF and DKIM may break. ARC allows each intermediary to preserve and pass along the original authentication results, enabling downstream receivers to make informed trust decisions.

- **RFC 8461 — MTA-STS (SMTP MTA Strict Transport Security)**
  URL: https://datatracker.ietf.org/doc/html/rfc8461
  Allows domain owners to publish a policy requiring inbound SMTP connections to use TLS with a valid certificate, effectively applying HSTS-style enforcement to email transport. Companion standard RFC 8460 (TLS-RPT) provides reporting for TLS negotiation failures.

- **RFC 8460 — SMTP TLS Reporting (TLS-RPT)**
  URL: https://datatracker.ietf.org/doc/html/rfc8460
  Enables receiving domains to publish a DNS record requesting JSON reports from sending MTAs about TLS connection successes and failures. Complements MTA-STS for monitoring transit encryption health.

- **BIMI (Brand Indicators for Message Identification)**
  URL: https://bimigroup.org/ · IETF Draft: https://datatracker.ietf.org/doc/draft-brand-indicators-for-message-identification/
  An emerging standard allowing domain owners to display a verified brand logo in email client avatar slots, contingent on a passing DMARC enforcement policy (p=quarantine or p=reject). Requires either a Verified Mark Certificate (VMC) or, as of 2025, a Common Mark Certificate (CMC). Supported by Gmail, Apple Mail, and Yahoo.

### IETF / RFC — SMTP Authentication & Security

- **RFC 4954 — SMTP Service Extension for Authentication**
  URL: https://datatracker.ietf.org/doc/html/rfc4954
  Defines how SMTP clients authenticate to SMTP servers using the SASL (Simple Authentication and Security Layer) framework. Governs the AUTH command used in SMTP relay connections.

- **RFC 4616 — SASL PLAIN Mechanism**
  URL: https://datatracker.ietf.org/doc/html/rfc4616
  Defines the PLAIN authentication mechanism used for SMTP AUTH. Should only ever be used over TLS-encrypted connections.

- **OAuth 2.0 / XOAUTH2 for SMTP and IMAP**
  URL: https://developers.google.com/workspace/gmail/imap/xoauth2-protocol
  Google's XOAUTH2 SASL mechanism allows SMTP and IMAP clients to authenticate using OAuth 2.0 tokens instead of passwords. Increasingly required by major providers (Google Workspace, Microsoft 365) as they phase out basic authentication.

- **RFC 3207 — STARTTLS for SMTP**
  URL: https://datatracker.ietf.org/doc/html/rfc3207
  Specifies the STARTTLS command allowing SMTP connections to upgrade from plaintext to TLS encryption in-band. Standard practice for opportunistic encryption on port 587 (submission) and port 25 (relay).

### Data Model & API Specifications

- **OpenAPI Specification (OAS) 3.1.0**
  URL: https://spec.openapis.org/oas/v3.1.0
  The primary standard for documenting REST APIs. Major email providers including Mailgun (documented with OAS 3.1.0) expose machine-readable API descriptions enabling SDK auto-generation, interactive documentation, and integration testing.

- **JSON Schema**
  URL: https://json-schema.org/
  Used for validating webhook payloads, API request/response bodies, and template data structures. Integral to robust API contract definition for email platforms.

- **Webhook Payload Standards (HMAC-SHA256 signing)**
  URL: https://en.wikipedia.org/wiki/HMAC
  De-facto standard for webhook security. Providers sign webhook POST payloads with HMAC-SHA256 using a per-endpoint secret; consumers verify the signature before processing. Used by Mailtrap, SendGrid, Mailgun, and others.

### Security & Compliance Standards

- **OWASP Top 10 — Web Application Security**
  URL: https://owasp.org/www-project-top-ten/
  Relevant for the API and dashboard surfaces of an email platform, covering injection attacks, broken authentication, insecure deserialization, and exposure of sensitive data such as API keys and email content.

- **CAN-SPAM Act (United States, 2003)**
  URL: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
  US federal law governing commercial email. Requires honest subject lines, physical address disclosure, and a working opt-out mechanism. Penalties up to $53,088 per non-compliant email. Opt-out model (recipients can unsubscribe rather than requiring prior consent).

- **CASL — Canada's Anti-Spam Legislation (2014)**
  URL: https://crtc.gc.ca/eng/internet/anti.htm
  Stricter than CAN-SPAM; requires express or implied consent before sending commercial electronic messages to Canadian recipients. Corporate fines up to CA$10 million per violation.

- **GDPR — General Data Protection Regulation (EU, 2018)**
  URL: https://gdpr.eu/
  Governs processing of personal data for EU residents, including email addresses and behavioural tracking data (opens, clicks). Requires opt-in consent or documented legitimate interest. Maximum fine of €20 million or 4% of global annual turnover.

- **NIST Technical Note 1945 — Email Authentication Mechanisms**
  URL: https://nvlpubs.nist.gov/nistpubs/TechnicalNotes/NIST.TN.1945.pdf
  NIST guidance document covering DMARC, SPF, and DKIM. Relevant for government and enterprise customers with NIST compliance requirements.

---

## Similar Products — Developer Documentation & APIs

### SendGrid (Twilio)

- **Description:** One of the largest transactional and marketing email platforms; acquired by Twilio. Supports API and SMTP relay; known for deliverability, templates, and analytics at scale.
- **API Documentation:** https://www.twilio.com/docs/sendgrid/api-reference
- **SDKs/Libraries:** Official libraries for Python, Node.js, Ruby, PHP, Java, Go, and C#. Available via the SendGrid GitHub organisation.
- **Developer Guide:** https://docs.sendgrid.com/for-developers/sending-email/api-getting-started
- **Standards:** REST/JSON, OpenAPI 3.0, SMTP relay (port 587/465), Event Webhooks (HMAC-SHA256 signed)
- **Authentication:** API Key (Bearer token), SMTP credentials

### Mailgun

- **Description:** Developer-focused email API platform with strong inbound routing, suppression management, and log retention. Popular with engineering teams for its straightforward REST API and powerful rule-based email routing.
- **API Documentation:** https://documentation.mailgun.com/docs/mailgun/api-reference/
- **SDKs/Libraries:** Official SDKs for Python, PHP, Node.js, Java, Go, Ruby; documented on the Mailgun GitHub organisation.
- **Developer Guide:** https://documentation.mailgun.com/docs/mailgun/api-reference/intro/
- **Standards:** REST/JSON (OAS 3.1.0), SMTP relay, Event Webhooks (HMAC-SHA256 signed)
- **Authentication:** HTTP Basic Auth with API key, SMTP credentials

### Postmark

- **Description:** Exclusively transactional email platform known for industry-leading inbox placement speed. Strict policy against marketing email to protect shared IP reputation; separates transactional and bulk streams.
- **API Documentation:** https://postmarkapp.com/developer/api/overview
- **SDKs/Libraries:** Official libraries for Ruby, Python, PHP, Node.js, .NET, Java; community libraries for Go and others.
- **Developer Guide:** https://postmarkapp.com/developer/user-guide/send-email-with-api
- **Standards:** REST/JSON, SMTP relay, Webhooks with HMAC verification
- **Authentication:** Server API Token (X-Postmark-Server-Token header), SMTP credentials

### Amazon SES (Simple Email Service)

- **Description:** AWS-native email sending service offering the lowest per-message cost at volume. Requires more manual configuration (IP warm-up, suppression lists, feedback loops) than fully managed platforms. Mail Manager adds email gateway and compliance features.
- **API Documentation:** https://docs.aws.amazon.com/ses/latest/APIReference-V2/Welcome.html
- **SDKs/Libraries:** Supported by all AWS SDKs (JavaScript, Python, Java, Go, .NET, Ruby, PHP, Rust).
- **Developer Guide:** https://docs.aws.amazon.com/ses/latest/dg/send-email-api.html
- **Standards:** REST/JSON (AWS Signature V4), SMTP relay, SNS-based event notifications, OpenAPI-compatible
- **Authentication:** AWS IAM (Signature V4), SMTP credentials (derived from IAM credentials)

### Resend

- **Description:** A newer, developer-first email API built for simplicity. Uses React Email for template authoring and provides Node.js, Python, Go, and other SDKs. Gained traction among Next.js / React ecosystems.
- **API Documentation:** https://resend.com/docs/api-reference/introduction
- **SDKs/Libraries:** Official SDKs for Node.js, Python, Ruby, PHP, Go, Java, Elixir; MCP server available.
- **Developer Guide:** https://resend.com/docs
- **Standards:** REST/JSON, HTTPS enforced (no HTTP), Webhooks
- **Authentication:** Bearer API key (Authorization header), rate-limited at 5 req/s per team

### Brevo (formerly Sendinblue)

- **Description:** Multi-channel platform combining transactional email, marketing email, SMS, WhatsApp, and CRM. REST API v3 with a unified contact and event model. SDKs available for eight languages.
- **API Documentation:** https://developers.brevo.com/
- **SDKs/Libraries:** Official SDKs for Python, Node.js, PHP, Ruby, Java, TypeScript, Go, C#.
- **Developer Guide:** https://developers.brevo.com/docs/quickstart-reference
- **Standards:** REST/JSON (API v3), SMTP relay, Webhooks (delivered, bounced, opened, clicked, unsubscribed)
- **Authentication:** API key (api-key header)

### Mailchimp (Transactional / Mandrill)

- **Description:** Mailchimp's transactional API (formerly Mandrill) offers templating, A/B testing, and analytics tightly integrated with Mailchimp's marketing platform. REST API follows standard conventions.
- **API Documentation:** https://mailchimp.com/developer/marketing/docs/fundamentals/
- **SDKs/Libraries:** Official client libraries for PHP, Python, Node.js, Ruby. Mandrill has its own SDK set.
- **Developer Guide:** https://mailchimp.com/developer/
- **Standards:** REST/JSON, SMTP relay, Webhooks
- **Authentication:** API key, OAuth 2.0 (for Mailchimp Marketing API)

### Klaviyo

- **Description:** Email and SMS platform focused on e-commerce personalisation and segmentation. REST API supports profile management, event tracking, campaign scheduling, and flow triggers. Strongly opinionated toward consent-based marketing.
- **API Documentation:** https://developers.klaviyo.com/en/reference/api_overview
- **SDKs/Libraries:** Official SDKs for Python, Ruby, PHP, Node.js, Java, Go.
- **Developer Guide:** https://help.klaviyo.com/hc/en-us/articles/360045726811
- **Standards:** REST/JSON, JSON:API specification (some endpoints), OpenAPI 3.0, Webhooks
- **Authentication:** Private API key (revision-header required), OAuth 2.0 for third-party integrations

### SparkPost (Bird)

- **Description:** High-volume email delivery platform (now part of Bird, formerly MessageBird). Offers a Transmissions API for sending, Event Webhooks for real-time event streaming, and Relay Webhooks for inbound parsing.
- **API Documentation:** https://developers.sparkpost.com/api/
- **SDKs/Libraries:** Official SDKs for Python, PHP, Node.js, Java, Go, C#.
- **Developer Guide:** https://support.sparkpost.com/docs/getting-started/getting-started-sparkpost
- **Standards:** REST/JSON, SMTP relay, Event Webhooks (POST JSON batches), Relay Webhooks
- **Authentication:** API key (Authorization header)

### MailerSend

- **Description:** Developer-friendly transactional email service with a clean REST API. Targets teams wanting simplicity and transparent pricing. Offers email verification, inbound routing, and SMTP relay alongside the API.
- **API Documentation:** https://developers.mailersend.com/
- **SDKs/Libraries:** Official SDKs for PHP, Node.js, Go, Python, Ruby, Java, Laravel.
- **Developer Guide:** https://developers.mailersend.com/api/v1/email
- **Standards:** REST/JSON, SMTP relay, Webhooks (HMAC-SHA256 signed)
- **Authentication:** Bearer API token (Authorization header)

---

## Notes

### Emerging and Evolving Standards

- **JMAP adoption is accelerating** but has not yet displaced IMAP in major providers (Google and Microsoft). A new email infrastructure platform building inbound capabilities should monitor JMAP adoption and consider offering a JMAP endpoint alongside IMAP.

- **BIMI with CMC** (Common Mark Certificate, announced by Google in 2025) lowers the barrier to brand logo display. Platforms helping customers configure and maintain BIMI records represent a concrete deliverability value-add.

- **One-click unsubscribe (RFC 8058)**: Google and Yahoo mandated support for List-Unsubscribe-Post (one-click unsubscribe) for senders exceeding 5,000 messages/day beginning in 2024. Any email infrastructure platform must inject or support this header automatically.
  URL: https://datatracker.ietf.org/doc/html/rfc8058

- **Feedback Loop (FBL) standards** vary by ISP and are not uniformly standardised. Platforms must join ISP feedback loop programmes (Yahoo FBL, Comcast, etc.) individually to receive complaint reports, typically in ARF format (RFC 5965).
  URL: https://datatracker.ietf.org/doc/html/rfc5965

- **IP warm-up and reputation** have no formal standard; best practices are documented by the Email Sender Policy Framework group, M3AAWG (Messaging, Malware and Mobile Anti-Abuse Working Group), and Validity.
  M3AAWG: https://www.m3aawg.org/

### API Design Patterns Common Across Providers

All major providers have converged on the following patterns:
- REST/JSON over HTTPS (no HTTP)
- Bearer token authentication via Authorization header
- HMAC-SHA256 signed webhook payloads for event delivery
- Suppression list management endpoints for bounces, spam complaints, and unsubscribes
- Event types: delivered, bounced (hard/soft), opened, clicked, spam complaint, unsubscribed
- Rate limiting communicated via X-RateLimit-* response headers
