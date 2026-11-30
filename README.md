# WhatsApp Cloud API Backend

Backend dasar untuk integrasi **Meta WhatsApp Cloud API** menggunakan **Supabase PostgreSQL** dan **Supabase Edge Functions**.

Repository ini berfokus pada penerimaan webhook WhatsApp, penyimpanan pesan dan event, serta pengiriman lima jenis pesan interaktif. Implementasi wajib mengikuti dokumentasi resmi Meta dan Supabase.

> **Project status:** Documentation and requirements stage. Backend implementation has not started. The requirements document is a draft pending Agent 01 audit and Agent 02 analysis/approval.

## Project Goals

- Receive incoming WhatsApp messages and Meta webhook status notifications.
- Store contacts, messages, and webhook events in Supabase.
- Send the five interactive message types listed below.
- Receive and persist interactive replies, product/cart order messages, and WhatsApp Flow responses delivered through webhooks.
- Keep the backend minimal and avoid features outside the approved requirements.

## Supported Interactive Messages

| Message | Meta interactive type | Purpose |
|---|---|---|
| List Message | `list` | Present selectable rows grouped into sections. |
| Reply Buttons | `button` | Present up to three quick-reply buttons. |
| Single Product | `product` | Share one product from a connected Meta catalog. |
| Multi Product | `product_list` | Share multiple catalog products in sections. |
| Flow Message | `flow` | Open an existing published WhatsApp Flow. |

Product messages require a valid Meta commerce catalog and product retailer IDs. Flow messages require an existing published Flow. This project does not include catalog management, Flow authoring, or publishing tools.

## Planned Backend Structure

### Supabase Database

All tables created for this project use the `whatsapp_` prefix.

| Table | Purpose |
|---|---|
| `whatsapp_contacts` | Basic WhatsApp contact identity and profile name. |
| `whatsapp_messages` | Inbound/outbound messages, interactive responses, and message status. |
| `whatsapp_webhook_events` | Webhook event records and duplicate-delivery handling. |

### Supabase Edge Functions

All Edge Functions created for this project use the `whatsapp-` prefix.

| Function | HTTP methods | Responsibility |
|---|---|---|
| `whatsapp-webhook` | GET, POST | Meta webhook verification, signature validation, inbound messages, and status notifications. |
| `whatsapp-send-message` | POST | Validate and send the five supported interactive message types through Meta Cloud API. |

These are the planned names from the current requirements. They are not yet implemented.

## Public Access Decision

The user has explicitly confirmed that both Edge Functions are intended to be **publicly callable**, without additional application-level caller authentication.

- No user login, user JWT authentication, PIN, custom API-key gate, IP allowlist, or additional caller-authentication layer.
- Configure Supabase Edge Function JWT verification as disabled (`verify_jwt = false`) for these endpoints where required for public invocation.
- The user understands and accepts the risks of public invocation, including unauthorized calls to the send endpoint and potential Meta API usage or messaging costs.
- The Meta access token and App Secret must remain server-side in Supabase Edge Function secrets and must never be returned to clients.
- **Important:** Public access does not disable Meta webhook authenticity verification. The `whatsapp-webhook` POST handler must validate `X-Hub-Signature-256` using the Meta App Secret. This verifies the origin/integrity of Meta webhook requests; it is not user login or caller authentication.

Public invocation is an intentional project requirement, not a claim that the endpoints are protected from abuse.

## Required Configuration

Configure the following as Supabase Edge Function secrets/environment variables:

| Secret | Purpose |
|---|---|
| `WHATSAPP_ACCESS_TOKEN` | Meta WhatsApp Cloud API access token. |
| `WHATSAPP_PHONE_NUMBER_ID` | Meta WhatsApp Business phone number ID. |
| `WHATSAPP_VERIFY_TOKEN` | Token used for Meta webhook subscription verification. |
| `WHATSAPP_APP_SECRET` | Meta App Secret used to validate webhook signatures. |
| `WHATSAPP_API_VERSION` | Supported Graph API version used by the implementation. |

Never commit real credentials to this repository, frontend code, SQL migrations, or ordinary database records. Do not include secret values in logs or API responses.

## Repository Documents

| Document | Description |
|---|---|
| [`requirement.md`](./requirement.md) | Functional, database, Edge Function, security, and acceptance requirements. |
| [`AGENT-01-AUDIT-SPECIALIST.md`](./AGENT-01-AUDIT-SPECIALIST.md) | Read-only repository and requirement audit instructions. |
| [`AGENT-02-ANALYSIS-APPROVAL-SPECIALIST.md`](./AGENT-02-ANALYSIS-APPROVAL-SPECIALIST.md) | GAP analysis, technical recommendations, and approval gate. |
| [`AGENT-03-IMPLEMENTATION-TESTING-COMMIT-SPECIALIST.md`](./AGENT-03-IMPLEMENTATION-TESTING-COMMIT-SPECIALIST.md) | Approved-scope implementation, testing, verification, and commit instructions. |

## Multi-Agent Workflow

Work must follow this sequence:

```text
Agent 01 — Audit
       |
       v
Audit Report
       |
       v
Agent 02 — Analysis + GAP + Recommendation
       |
       v
Approval Decision
       |
       +---- BLOCKED ----------------> Stop and report blocker
       |
       v
Approved Implementation Plan
       |
       v
Agent 03 — Implementation
       |
       v
Testing + Verification
       |
       +---- Failure / scope conflict -> Stop; do not commit
       |
       v
Commit directly to main
       |
       v
Verified Changes + Commit Report
```

### Agent responsibilities

1. **Agent 01 — AI Audit Specialist**
   - Read-only audit of repository `main` and the requirements.
   - Use evidence from source files and official documentation.
   - Do not modify files or implement changes.

2. **Agent 02 — AI Analysis & Approval Specialist**
   - Validate Agent 01's findings.
   - Perform GAP analysis and recommend the smallest suitable solution.
   - Issue `APPROVED`, `APPROVED_WITH_LIMITATIONS`, or `BLOCKED` according to the approval criteria.
   - Do not modify files or implement changes.

3. **Agent 03 — AI Implementation, Testing & Commit Specialist**
   - Start only after a valid Agent 02 approval and an explicit implementation plan.
   - Implement only the approved scope on `main`.
   - Run required tests and verify the final diff.
   - Commit directly to `main` only when all mandatory checks pass.
   - Do not create a feature branch, pull request, or merge as part of this workflow.

**No implementation is authorized by this README alone.** The current `requirement.md` must pass the audit and approval gates before Agent 03 starts.

## Implementation Scope

Included in the current draft requirements:

- Three `whatsapp_` database tables.
- Two `whatsapp-` Supabase Edge Functions.
- Meta webhook verification and POST signature validation.
- Inbound message and status processing with idempotent event handling.
- Outbound List, Reply Buttons, Single Product, Multi Product, and Flow messages.
- Persistence of outbound Meta message IDs and subsequent delivery statuses.

Explicitly outside the current scope:

- Frontend, dashboard, or chat UI.
- User authentication or additional caller-authentication controls for the public Edge Functions.
- Product catalog synchronization or management.
- Cart checkout, payments, and fulfillment.
- WhatsApp Flow creation, editing, or publishing.
- AI chatbot, campaigns, bulk messaging, and scheduling.
- Media upload/download management and analytics.

Refer to [`requirement.md`](./requirement.md) for the complete scope and acceptance criteria. Any scope change must go through the agreed review and approval process.

## Official Documentation — Source of Truth

### Meta WhatsApp Business Platform

- [WhatsApp Business Platform documentation](https://developers.facebook.com/docs/whatsapp/)
- [Interactive Messages](https://developers.facebook.com/docs/whatsapp/guides/interactive-messages)
- [Share Products With Customers](https://developers.facebook.com/docs/whatsapp/guides/commerce-guides/share-products-with-customers/)
- [WhatsApp Flows](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/)
- [Sending a Flow](https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/sending-a-flow/)
- [Webhooks](https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks/)
- [Official Meta WhatsApp Business Platform Postman workspace](https://www.postman.com/meta/whatsapp-business-platform/overview)

### Supabase

- [Supabase Documentation](https://supabase.com/docs)
- [Database](https://supabase.com/docs/guides/database)
- [Edge Functions](https://supabase.com/docs/guides/functions)
- [Edge Function Secrets](https://supabase.com/docs/guides/functions/secrets)

For WhatsApp payloads, API behavior, webhook requirements, and platform limits, Meta's current official documentation takes precedence. For database and Edge Function behavior, Supabase's official documentation takes precedence.

## Current Status

- [x] Repository created and public.
- [x] Three AI Agent instruction documents added.
- [x] Initial `requirement.md` created.
- [x] Public Edge Function access decision confirmed and documented.
- [ ] Agent 01 audit completed.
- [ ] Agent 02 analysis and approval completed.
- [ ] SQL migrations implemented and verified.
- [ ] Supabase Edge Functions implemented and verified.
- [ ] Meta webhook and message integration tests completed.

The checklist reflects project progress; unchecked items must not be treated as completed.

---

**Repository:** [applestoree/whatsapp-cloud-api](https://github.com/applestoree/whatsapp-cloud-api)  
**Default branch:** `main`  
**Current phase:** Requirements and audit preparation
