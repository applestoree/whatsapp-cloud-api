# REQUIREMENT — WHATSAPP CLOUD API BASIC INTERACTIVE MESSAGING

**Document Version:** 1.0  
**Status:** Draft for Agent 02 analysis and approval  
**Repository:** `applestoree/whatsapp-cloud-api`  
**Target Branch:** `main`  
**Backend:** Supabase Database (PostgreSQL) + Supabase Edge Functions  
**External API:** Official Meta WhatsApp Cloud API

---

## 1. Project Objective

Build a minimal WhatsApp Cloud API backend that can:

1. Receive incoming WhatsApp messages and webhook notifications.
2. Send five specified interactive message types.
3. Receive and persist customer interactions/replies, including interactive selections, product cart/order messages, and Flow responses when delivered through the WhatsApp webhook.
4. Store basic contacts, messages, and webhook event records in Supabase.

The implementation must remain basic and focused on the five message types listed in this document. Do not add unrelated features.

## 2. Naming Conventions

### 2.1 Database tables

Every table created for this scope must use the prefix:

`whatsapp_`

Required tables:

- `whatsapp_contacts`
- `whatsapp_messages`
- `whatsapp_webhook_events`

Do not create additional tables unless Agent 02 identifies a necessary requirement gap and receives explicit authorization for scope expansion.

### 2.2 Supabase Edge Functions

Every Edge Function created for this scope must use the prefix:

`whatsapp-`

Required functions:

- `whatsapp-webhook`
- `whatsapp-send-message`

Do not create additional Edge Functions unless explicitly approved.

## 3. Functional Requirements

### FR-01 — WhatsApp Webhook

The `whatsapp-webhook` Edge Function must:

1. Support Meta webhook subscription verification using the GET verification challenge.
2. Validate the webhook verification token against the configured secret.
3. Receive POST webhook notifications from Meta.
4. Validate the `X-Hub-Signature-256` signature using the Meta App Secret before processing POST payloads.
5. Parse incoming message notifications and message status updates.
6. Process supported incoming message content, including:
   - Text messages.
   - Interactive list replies.
   - Interactive reply-button selections.
   - Product/cart order messages returned by customers.
   - WhatsApp Flow completion/reply payloads when provided through the webhook.
7. Create or update the corresponding contact in `whatsapp_contacts`.
8. Store inbound messages and relevant message status updates in `whatsapp_messages`.
9. Record received webhook events in `whatsapp_webhook_events`.
10. Handle duplicate webhook deliveries idempotently; duplicate events must not create duplicate message records or apply the same status update repeatedly.
11. Return an appropriate successful HTTP response after a valid webhook event is accepted for processing.
12. Return appropriate HTTP error responses for invalid verification, invalid signatures, or malformed requests.

The webhook must not assume that every webhook notification is an incoming customer message. It must distinguish message notifications from status notifications.

### FR-02 — Send Interactive Messages

The `whatsapp-send-message` Edge Function must provide one basic sending interface that validates the requested message type, builds the corresponding official Meta request payload, and sends it through the WhatsApp Cloud API Messages endpoint.

Supported message types are exactly:

#### 1. List Message

Meta interactive type: `list`

Requirements:

- Send a body text.
- Support optional text header and footer.
- Support the action button and one or more list sections.
- Each row must contain a stable row ID and title; description is optional.
- Validate Meta's current limits before sending.
- Support customer selection replies received by `whatsapp-webhook`.

#### 2. Reply Buttons

Meta interactive type: `button`

Requirements:

- Send a body text.
- Support optional header and footer.
- Support reply buttons with unique IDs and titles.
- Enforce Meta's maximum of three reply buttons.
- Support customer button selections received by `whatsapp-webhook`.

#### 3. Single Product

Meta interactive type: `product`

Requirements:

- Send one product from the business's Meta commerce catalog.
- Require `catalog_id`.
- Require `product_retailer_id`.
- Support optional body and footer when permitted by Meta.
- Do not create or maintain a local product catalog in this project.
- Support incoming customer cart/order messages through the webhook.

#### 4. Multi Product

Meta interactive type: `product_list`

Requirements:

- Send multiple products from the business's Meta commerce catalog.
- Require `catalog_id`.
- Require at least one section.
- Each product item must use its Meta `product_retailer_id`.
- Enforce Meta's current maximum of 30 products per multi-product message.
- Support section titles where required by the selected payload structure.
- Support incoming customer cart/order messages through the webhook.

#### 5. Flow Message

Meta interactive type: `flow`

Requirements:

- Send a message that opens an existing, valid, published WhatsApp Flow.
- Require the Flow identifier (`flow_id` or supported `flow_name`) and the required CTA/message-version parameters according to the current Meta API documentation.
- Support optional Flow token and supported action parameters where required by the selected Flow configuration.
- Receive and store Flow completion/reply data delivered through the WhatsApp webhook.
- Do not build a Flow designer or Flow JSON editor.
- Do not create, edit, publish, or manage Flows in this project.
- A separate encrypted Flow data endpoint is outside this basic scope unless the selected Flow explicitly requires one and the user approves that expansion.

### FR-03 — Outbound Message Persistence

After a send request:

1. Validate the destination and interactive payload.
2. Submit the request to Meta.
3. On Meta acceptance, store the outbound message and returned Meta message ID in `whatsapp_messages`.
4. Store the message type and relevant request/response metadata without exposing credentials.
5. Update the outbound message status when later status webhooks are received.
6. If Meta rejects the request, return a safe, useful error response and do not mark the message as sent.

A successful HTTP/API acceptance is not proof that the recipient received or read the message. Delivery/read state must come from webhook status notifications.

### FR-04 — Basic Contact and Message Records

The backend must associate incoming and outgoing messages with a WhatsApp contact using the WhatsApp user ID (`wa_id`) where available.

The backend must preserve the original Meta message ID for traceability and duplicate detection.

## 4. Database Requirements

### 4.1 `whatsapp_contacts`

Purpose: Store the minimum contact identity required to associate messages.

Required fields:

| Field | Type | Requirement |
|---|---|---|
| `id` | uuid | Primary key |
| `wa_id` | text | Required, unique WhatsApp user ID |
| `profile_name` | text | Nullable profile name from webhook |
| `created_at` | timestamptz | Creation timestamp |
| `updated_at` | timestamptz | Last update timestamp |

### 4.2 `whatsapp_messages`

Purpose: Store inbound messages, outbound messages, interactive replies, Flow replies, product/cart order payloads, and message status.

Required fields:

| Field | Type | Requirement |
|---|---|---|
| `id` | uuid | Primary key |
| `contact_id` | uuid | Foreign key to `whatsapp_contacts.id` |
| `wa_message_id` | text | Meta message ID; unique when present |
| `direction` | text | `inbound` or `outbound` |
| `message_type` | text | Meta message type, including supported interactive types |
| `status` | text | Current known message state |
| `content` | jsonb | Message content or normalized interactive response |
| `context_message_id` | text | Nullable related/context message ID |
| `error_details` | jsonb | Nullable safe error metadata |
| `message_timestamp` | timestamptz | Nullable Meta event/message timestamp |
| `created_at` | timestamptz | Database creation timestamp |
| `updated_at` | timestamptz | Last update timestamp |

Requirements:

- Add appropriate foreign-key and uniqueness constraints.
- Add indexes for contact lookup, Meta message ID, direction/status, and chronological message retrieval where justified.
- Do not store access tokens or other secrets in this table.
- Preserve enough payload information to interpret customer selections and Flow/order replies.

### 4.3 `whatsapp_webhook_events`

Purpose: Record webhook deliveries to support traceability and idempotent processing.

Required fields:

| Field | Type | Requirement |
|---|---|---|
| `id` | uuid | Primary key |
| `event_key` | text | Required deterministic deduplication key |
| `event_type` | text | Event category |
| `payload` | jsonb | Webhook payload, subject to safe data handling |
| `processing_status` | text | Processing state |
| `received_at` | timestamptz | Received timestamp |
| `processed_at` | timestamptz | Nullable processing completion timestamp |
| `error_details` | jsonb | Nullable safe processing error |

Requirements:

- `event_key` must be unique.
- Duplicate deliveries must be recognized without creating duplicate message records.
- Avoid logging secrets or authorization headers.
- Keep webhook payload access restricted because payloads may contain personal data.

## 5. Edge Function Requirements

### 5.1 `whatsapp-webhook`

Methods:

- GET: Meta webhook verification.
- POST: Receive and process Meta webhook notifications.

Responsibilities:

- Verify challenge/token.
- Verify POST signature.
- Parse incoming messages and status notifications.
- Persist contacts, messages, and webhook events.
- Process duplicate deliveries safely.
- Return HTTP responses expected by Meta.

### 5.2 `whatsapp-send-message`

Method:

- POST: Send one supported interactive message.

Responsibilities:

- Validate request body and message type.
- Validate type-specific required fields and Meta limits.
- Build the official Cloud API payload.
- Call the Meta Messages endpoint using the configured API version.
- Persist accepted outbound messages.
- Return Meta message ID and a safe result to the caller.
- Return safe validation/API errors.

This function must not expose the Meta access token to the client.

## 6. Configuration and Secrets

Use Supabase Edge Function secrets/environment configuration. Never hardcode credentials in source code or store them in ordinary database rows.

Required configuration:

- `WHATSAPP_ACCESS_TOKEN`
- `WHATSAPP_PHONE_NUMBER_ID`
- `WHATSAPP_VERIFY_TOKEN`
- `WHATSAPP_APP_SECRET`
- `WHATSAPP_API_VERSION`

The implementation must validate that required configuration exists and return a safe configuration error without exposing secret values.

### 6.1 Public Access Decision (User Confirmed)

- `whatsapp-webhook` and `whatsapp-send-message` are intentionally accessible publicly.
- No user login, user JWT authentication, PIN, custom API-key gate, IP allowlist, rate-limiting layer, or other additional application-level caller-authentication mechanism may be added.
- Configure Supabase Edge Function JWT verification as disabled (`verify_jwt = false`) for these endpoints where required for public invocation.
- The user has explicitly confirmed understanding and acceptance of the risks associated with public access, including the possibility of unauthorized parties invoking the send endpoint and causing Meta API usage or message-sending costs.
- This public-access decision does not waive Meta's webhook authenticity check: `whatsapp-webhook` POST requests must still validate `X-Hub-Signature-256` using `WHATSAPP_APP_SECRET`. This is protocol-level source verification, not user authentication.
- Keep `WHATSAPP_ACCESS_TOKEN` and `WHATSAPP_APP_SECRET` exclusively in Supabase Edge Function secrets. Never expose them in client responses or source code.

Both Edge Functions must be publicly accessible without user authentication or additional application-level access controls. Configure Supabase Edge Function JWT verification as disabled for these endpoints (`verify_jwt = false`) where required to allow unauthenticated invocation. Do not add login, user JWT validation, PIN, API-key gate, IP allowlist, or other custom caller-authentication layer. The Meta access token must remain server-side in Supabase secrets and must never be returned to clients. The user explicitly understands and accepts the risks of making the send endpoint publicly callable.

## 7. Meta Platform Constraints

Implementation must follow current official Meta WhatsApp Cloud API documentation.

Important constraints:

- Interactive messages are sent through the WhatsApp Cloud API Messages endpoint using the appropriate interactive payload type.
- List and reply-button messages have Meta-defined component and length limits. Validate them before sending.
- Reply-button messages support no more than three buttons.
- Product messages depend on a commerce catalog connected to the WhatsApp Business Account and valid product retailer IDs.
- Multi-product messages support up to 30 products.
- Product messages are not notification messages; they are sent within an existing chat thread.
- Flow messages require a valid Flow configuration and the current documented sending parameters.
- Webhook processing must distinguish inbound messages from message status updates.
- Respect Meta's customer service window, template requirements, account eligibility, and current platform policies. Do not bypass these rules.

Do not hardcode an outdated Graph API version. Use the configured supported version and verify compatibility against current Meta documentation during implementation.

## 8. Security and Reliability Requirements

1. Verify webhook POST signatures using the Meta App Secret.
2. Keep Meta access tokens and App Secret in Supabase secrets.
3. Do not expose secrets in API responses, logs, or database records.
4. Validate all caller input and type-specific message fields.
5. Both Edge Functions are intentionally public and do not require user login, JWT, PIN, API-key gate, IP allowlist, or custom caller authentication. This is an explicit user-approved requirement and accepted risk. Keep Meta credentials server-side; public access must never expose the Meta access token.
6. Use idempotent webhook processing.
7. Handle Meta API errors without falsely recording messages as sent.
8. Avoid logging unnecessary personal message content.
9. Use database constraints and indexes to preserve data integrity.
10. Do not disable security controls to simplify testing.

## 9. Acceptance Criteria

The requirement is satisfied when all of the following are verified:

- [ ] The three required database tables exist with the `whatsapp_` prefix.
- [ ] The two required Edge Functions exist with the `whatsapp-` prefix.
- [ ] Meta webhook GET verification succeeds with the configured verify token.
- [ ] Invalid webhook signatures are rejected.
- [ ] Valid inbound message webhooks are processed and persisted.
- [ ] Message status webhooks update the corresponding outbound message.
- [ ] Duplicate webhook deliveries do not create duplicate records.
- [ ] A List Message can be sent with valid input.
- [ ] A Reply Buttons message can be sent with one to three valid buttons.
- [ ] A Single Product message can be sent using a valid connected catalog and product retailer ID.
- [ ] A Multi Product message can be sent using a valid connected catalog and up to 30 valid product retailer IDs.
- [ ] A Flow Message can be sent using an existing published Flow and valid parameters.
- [ ] Interactive selections, product/cart order messages, and Flow responses received through webhooks are stored and associated with the correct contact.
- [ ] Outbound Meta message IDs and subsequent delivery statuses are persisted.
- [ ] Meta credentials are not exposed to clients or stored in ordinary application records.
- [ ] Build, type checks, and relevant automated tests pass.

A test requiring real Meta credentials or a configured Meta catalog/Flow must be marked as an integration test and must not be reported as passed unless it was actually executed.

## 10. Explicitly Out of Scope

The following are not part of this requirement:

- Frontend, dashboard, or chat UI.
- User authentication, authorization, login, PIN, JWT validation, API-key gate, IP allowlist, rate-limiting layer, or other additional application-level access-control mechanisms for the two public Edge Functions. The user explicitly accepts the risks of public access.
- Contact management UI.
- Product catalog creation, synchronization, or inventory management.
- Shopping cart, checkout, payment, and order fulfillment workflows.
- Message templates creation/management.
- WhatsApp Flow creation, editing, publishing, or Flow JSON builder.
- A custom encrypted Flow data endpoint.
- Bulk messaging, campaigns, broadcast, and scheduling.
- AI chatbot or automated conversation engine.
- Media upload/download management.
- Analytics and reporting dashboard.
- Additional message types not listed in this document.
- Additional database tables or Edge Functions without approval.

## 11. Implementation Workflow

Follow the repository's agreed Multi-Agent workflow:

1. **Agent 01 — AI Audit Specialist:** Audit the current repository `main` branch and this requirement. Produce an evidence-based Audit Report. Do not modify code.
2. **Agent 02 — AI Analysis & Approval Specialist:** Validate the audit, perform GAP Analysis, check official Meta/Supabase documentation, and produce an Approved Implementation Plan. Automatically approve only when all approval criteria are satisfied. Otherwise mark BLOCKED.
3. **Agent 03 — AI Implementation, Testing & Commit Specialist:** Implement only the approved scope directly on `main`, run tests, verify changes, and commit only if all mandatory checks pass.

No implementation may begin without Agent 02 approval. No commit may be made if required tests or verification fail.

## 12. Official Documentation — Source of Truth

### Meta WhatsApp Cloud API

- Interactive Messages: https://developers.facebook.com/docs/whatsapp/guides/interactive-messages
- Share Products With Customers: https://developers.facebook.com/docs/whatsapp/guides/commerce-guides/share-products-with-customers/
- WhatsApp Flows: https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/
- Sending a Flow: https://developers.facebook.com/documentation/business-messaging/whatsapp/flows/guides/sending-a-flow/
- Webhooks: https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks/

### Supabase

- Supabase Documentation: https://supabase.com/docs
- Database: https://supabase.com/docs/guides/database
- Edge Functions: https://supabase.com/docs/guides/functions
- Edge Function Secrets: https://supabase.com/docs/guides/functions/secrets

Official Meta documentation takes precedence for WhatsApp API payloads, requirements, limitations, and behavior. Official Supabase documentation takes precedence for Supabase database and Edge Function implementation details.

---

## 13. Requirement Status

**Current status:** DRAFT — Ready for Agent 01 audit and Agent 02 analysis.

This document defines the requested basic backend scope. It does not itself authorize implementation. Agent 02 must validate technical completeness, identify any unresolved GAP, and issue the required approval decision before Agent 03 starts.
