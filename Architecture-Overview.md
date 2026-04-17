# Architecture Overview

`STABLE` · _Last updated: April 17, 2026_

---

## What YourmdRx is architecturally

YourmdRx is an e-prescribing subsystem embedded in the YourMD Telehealth EHR. It is not a standalone service, not a microservice, and not a third-party integration. It is a set of PHP modules inside the main EHR monolith that own the lifecycle of a prescription from authoring to delivery.

The principles that shape the architecture:

1. **Pharmacy-agnostic core.** The engine has no knowledge of any specific pharmacy. All pharmacy-specific logic lives in adapter classes that implement a common interface.
2. **Canonical internal model.** There is exactly one internal representation of a prescription (the canonical Rx object). Adapters translate from this model to the target pharmacy's API format.
3. **Decision-then-dispatch.** Every Rx goes through a routing decision (which pharmacy?) before dispatch. The decision is auditable, reversible within a TTL, and preview-able before commit.
4. **Five-layer compliance enforcement.** Patient safety and regulatory compliance checks are enforced at the database, search, validator, adapter, and pharmacy-account layers. No single bug can bypass policy.
5. **Tamper-evident audit.** Every routing decision, send, webhook, and status change is logged to an HMAC-chained audit table. Entries cannot be silently modified without detection.
6. **Configuration over code.** Pharmacies, routing rules, pricing, state licenses, and safety rules live in database tables with admin UIs — not in source code. Price changes do not require deploys.

---

## System context

YourmdRx sits in the middle of a handful of adjacent systems:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    telehealth.yourmd.online                         │
│                                                                     │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐          │
│  │  DTC Intake   │  │  Telehealth   │  │   Patient     │          │
│  │  (Smart       │  │   Consult     │  │   Portal      │          │
│  │   Intake)     │  │   Platform    │  │               │          │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘          │
│          │                  │                  │                    │
│          └──────────────────┼──────────────────┘                   │
│                             ▼                                       │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │                   Doctor Portal / EHR                        │ │
│  │                                                              │ │
│  │  ┌────────────────────────────────────────────────────────┐ │ │
│  │  │                     YourmdRx                           │ │ │
│  │  │                                                        │ │ │
│  │  │    Canonical Rx → Validator → Router → Adapter         │ │ │
│  │  │                                     │                  │ │ │
│  │  │    Webhook Ingress ◄────────────────┘                  │ │ │
│  │  └────────────────────────────────────────────────────────┘ │ │
│  └──────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                │ HTTPS, HMAC-signed
                                ▼
                    ┌───────────────────────┐
                    │   Pharmacy Partner    │
                    │     (adapter per      │
                    │       pharmacy)       │
                    └───────────────────────┘
```

**Intake systems feed YourmdRx with pre-validated treatment requests.** The DTC smart intake on `telehealth.yourmd.online` collects structured patient data, runs clinical safety checks (contraindication screens, state eligibility, medical history), and produces a candidate Rx. That candidate is presented to a provider for review inside the doctor portal.

**Telehealth consults feed YourmdRx through the visit workflow.** A provider conducts a video consult, uses the same prescribing UI inside the consult note, and issues the Rx when appropriate.

**YourmdRx routes, dispatches, and tracks** every Rx regardless of origin.

**The patient portal subscribes to webhooks** and displays order status to the patient — they see the same lifecycle events the provider sees.

---

## Layered architecture

YourmdRx is organized in clear horizontal layers. Each layer has a single responsibility and depends only on layers below it.

### Layer 1 — Presentation

- Server-rendered PHP pages for provider-facing UI
- Bootstrap 5.3 + vanilla JavaScript for client interactions
- No SPA framework, no React — keeps the surface area small and the page-load fast
- Session-based auth with CSRF tokens on every mutating endpoint

### Layer 2 — API

- PHP REST endpoints under `/interface/doctor/api/`
- JSON in, JSON out
- Authorization via session + role gates (`doctor`, `admin`, `support`)
- Every endpoint has a documented contract in the wiki

### Layer 3 — Application services

- `RxValidator` — pre-send validation (state licensing, contraindications, interactions)
- `RoutingEngine` — picks the best pharmacy for a given Rx
- `PharmacyRouter` — dispatches to the selected adapter with retry/idempotency
- `WebhookHandler` — ingests inbound status updates
- `AuditWriter` — persists to the HMAC chain

### Layer 4 — Pharmacy adapters

- Each pharmacy has an adapter class implementing `AdapterInterface`
- Adapters translate the canonical Rx object to the pharmacy-specific API format
- Adapters also translate webhook payloads back to canonical events
- Multiple pharmacies can share an adapter class if they use the same underlying API (different configs per tenant)

### Layer 5 — Persistence

- MySQL 8 on Azure Flexible Server
- Tables prefixed `yourmd_` to isolate from any existing EHR schema
- Encryption at rest for credentials and webhook secrets (AES)
- Read replicas for analytics (future)

### Layer 6 — Cross-cutting

- Logging (structured JSON to app insights)
- Metrics (Prometheus-compatible counters for routing decisions, adapter latency, breaker state)
- Tracing (OpenTelemetry — optional, ramp up post-launch)

---

## Request lifecycle — writing a new Rx

```
 1. Provider opens patient chart, clicks "Write Rx"
 2. Provider types drug name, autocomplete queries yourmd_products
 3. Provider selects a product, form pre-populates sig/qty/supply
 4. Provider clicks "Preview"
      → POST /interface/doctor/api/rx/preview
      → Builds CanonicalRxOrder
      → RxValidator.validate() runs state + clinical checks
      → RoutingEngine.route() picks best pharmacy
      → Returns routing decision with cost, pharmacy, shipping method
 5. Provider sees preview: "This will go to [Pharmacy X], ship cold-chain, $landed_cost, ETA 3-5 days"
 6. Provider clicks "Send"
      → POST /interface/doctor/api/rx/send
      → Re-validates routing decision (re-route if >15 min stale)
      → PharmacyRouter.dispatch() selects adapter
      → Adapter.sendOrder(canonicalRx) with Idempotency-Key header
      → On 2xx: order recorded, status = sent, audit entry written
      → On 5xx or timeout: retry with same idempotency key, max 3x
      → On all retries failed: circuit breaker increments, order → manual_review
 7. Pharmacy processes Rx asynchronously
 8. Pharmacy sends webhook(s) for status transitions
      → POST /interface/webhooks/pharmacy.php?pharmacy=<id>
      → HMAC signature verified
      → IP allowlist checked
      → Adapter.parseWebhook(payload) → CanonicalRxEvent
      → Order status updated
      → Patient notification dispatched (email/SMS)
      → Audit entry written
 9. Patient sees live status in patient portal
10. Order reaches "delivered" → final audit, close-out
```

---

## Why PHP 8.2 + MySQL + Azure

**PHP 8.2** was chosen for continuity with the broader YourMD Telehealth codebase and for ecosystem fit. Modern PHP with strict types, enums, readonly properties, and first-class Composer tooling is a productive environment for line-of-business web applications. The language has deep healthcare ecosystem support, and finding PHP engineers with HIPAA experience is easier than finding them for niche stacks.

**MySQL 8** provides ACID transactions, JSON column support for flexible event payloads, CHECK constraints for policy enforcement, generated columns, and mature operational tooling on Azure. We are not at a scale where a distributed database is warranted.

**Azure App Service** gives us managed PHP-FPM + Nginx with zero-downtime deploys, blue-green slot swaps, integrated Application Insights, private networking for the database, Key Vault for secrets, and compliance certifications relevant to healthcare. We are a BAA-signed Azure customer.

The stack is deliberately boring. Boring is correct for a platform that ships prescriptions.

---

## What is explicitly not in scope

- **Controlled substance prescribing.** EPCS is disabled by policy across all layers. See [[EPCS and Controlled Substances]].
- **Insurance claims submission.** YourMD Telehealth is cash-pay / subscription. We do not file insurance claims.
- **NCPDP SCRIPT messaging.** We do not transmit via SureScripts or any NCPDP-standardized e-prescribing network. All pharmacy integrations are direct API calls to the pharmacy's own system.
- **Mail-order pharmacy fulfillment by us.** We never hold inventory. Every prescription is fulfilled by a licensed partner pharmacy.
- **Primary-use EHR features for non-YourMD practices.** YourmdRx is currently internal-only. An externalized API is on the roadmap (see [[Future API for External Practices]]) but is not a near-term deliverable.

---

## See also

- [[Tech Stack]]
- [[Repository Layout]]
- [[Canonical Rx Object]]
- [[Pharmacy Adapter Pattern]]
- [[Routing Engine]]