# Consult Platform Integration

`STABLE` · _Last updated: April 17, 2026_

---

## Overview

Telehealth consults on `telehealth.yourmd.online` produce prescriptions through the same YourmdRx engine that handles DTC subscriptions. This is intentional — one prescribing platform, one source of truth for the patient's prescription history.

Consults differ from DTC subscriptions in a few ways:

- **Synchronous.** A provider is actively engaged with the patient during the encounter.
- **Broader scope.** Consults can cover any clinical issue, not a single pre-selected DTC product.
- **Variable Rx pattern.** A consult may produce no Rx, one Rx, or multiple unrelated Rxs.
- **One-time or subscription.** A consult Rx may be a one-off or may convert the patient into a subscription.

YourmdRx handles all of these cases through the same canonical Rx object and routing engine.

---

## The consult lifecycle

```
Patient books consult → pays for visit → joins video call with provider
    │
    ▼
Provider conducts encounter in doctor portal
  (SOAP note, chief complaint, assessment, plan)
    │
    ▼
Provider opens the "Prescribe" panel in the consult workspace
    │
    ▼
Provider types drug name in YourmdRx catalog dropdown
  (autocomplete, pre-populates titration, directions, quantity)
    │
    ▼
Provider adjusts quantity, directions, refills as needed
    │
    ▼
Provider clicks "Preview"
    │
    ▼
YourmdRx runs routing engine:
  - Patient's residential state
  - Prescriber's active state license (validated against yourmd_prescriber_states)
  - Product availability at partner pharmacies
  - Lowest-landed-cost pharmacy wins
    │
    ▼
Provider sees preview: pharmacy, cost, shipping, ETA
    │
    ▼
Provider clicks "Send"
    │
    ▼
YourmdRx dispatches to pharmacy via adapter
    │
    ▼
Pharmacy processes, ships, sends webhooks
    │
    ▼
Patient sees updates in patient portal + email notifications
    │
    ▼
Provider's consult note auto-links to the Rx
    │
    ▼
Provider closes the encounter → consult complete
```

---

## Consult-specific YourmdRx features

### Inline prescribing panel

During a consult, the provider does not leave the encounter workspace to prescribe. The YourmdRx prescribing panel is embedded directly in the consult UI as a collapsible side panel or modal. The provider:

1. Types drug name in the autocomplete
2. Reviews auto-populated sig, quantity, supply
3. Clicks Preview → sees routing decision inline
4. Clicks Send → Rx dispatched
5. The Rx appears in the consult note automatically, linked to the encounter

This is a faster workflow than navigating to a separate prescribing screen. It also ensures the Rx is linked to the encounter in the chart — not floating as a standalone prescription with no documented visit.

### Multi-Rx from one encounter

A consult may produce multiple unrelated Rxs (e.g., a weight-loss Rx plus a sexual-wellness Rx plus a separate skincare cream). Each Rx goes through YourmdRx independently:

- Each Rx gets its own order ID, its own routing decision, its own pharmacy
- Shipping consolidation still applies: if two items route to the same pharmacy, they ship in one package
- Routing may split Rxs across pharmacies if different products have different best-pharmacy matches

The consult note lists all Rxs from the encounter. The patient portal shows each as a separate order with its own tracking.

### "New Rx" vs "Refill" in consults

During a consult, a provider may:

- Write a **new Rx** for a drug the patient has never received
- Write a **refill Rx** for an existing subscription product (common when the patient needs to discuss titration or side effects)
- Write a **change Rx** (different strength, different directions, different quantity from the existing subscription)

All three are handled through the same YourmdRx flow. The `documentType` field on the canonical Rx object distinguishes them. Pharmacy adapters map this to the pharmacy-specific document type enum.

### Consult-originated subscriptions

When a consult Rx is intended as the start of an ongoing subscription, the provider can check a "Start subscription" option. This:

1. Sends the initial Rx through YourmdRx
2. Creates a row in `yourmd_subscriptions` tied to this patient and product
3. Schedules the next refill date based on supply days
4. Enters the patient into the automated refill flow from that point forward

A consult-originated subscription is indistinguishable from a DTC-originated subscription from YourmdRx's perspective. The refill flow is identical.

---

## State licensing in consults

The provider's active state license is determined per-Rx, not per-encounter. A provider licensed in NV, WA, OR, and WI can conduct a consult with a WA patient and write an Rx under their WA license, then in the same consult write an Rx for a visitor from OR under their OR license — though this is an edge case.

More common: a provider conducts a consult with a patient who resides in WA. All Rxs in that consult use the WA license. The license state is automatically set from the patient's residential state and validated against `yourmd_prescriber_states`.

If the provider is not licensed in the patient's state, the prescribing panel shows an error and the provider cannot write Rxs in that consult. The consult can still proceed for evaluation and referral, but no Rxs will issue. This enforcement is at the routing engine level, not trust-based on the UI — even an override attempt fails at the gate.

See [[State Licensing Rules]] for full detail.

---

## Clinical documentation

Every Rx is linked to an encounter. YourmdRx stores:

- `yourmd_rx_orders.encounter_id` — FK to the consult's encounter record
- `yourmd_rx_orders.prescribing_context` — `'dtc_intake' | 'consult' | 'subscription_refill'`

This lets us answer questions like "what percentage of our Rxs come from consults vs subscriptions?" and "what is the clinical documentation for this prescription?" — both valuable for clinical quality and regulatory audits.

For a consult Rx, the encounter note includes:

- The chief complaint and history
- The SOAP note
- The assessment and plan
- The list of Rxs issued during the encounter (with links to each order in YourmdRx)
- The provider's rationale if the Rx deviates from standard clinical pathways

---

## Prescribing without an encounter

In some cases, a provider needs to write an Rx outside a formal consult — for example, a quick refill request from an established patient via secure message.

These Rxs still go through YourmdRx, but the `encounter_id` is null and the `prescribing_context` is `'async'`. The Rx is linked to the patient's chart and the secure message thread, not to a billable encounter. This is a smaller volume use case and tightly controlled:

- Only allowed for established patients (prior encounter within N months)
- Only for subscription refill products the patient is already on
- Always requires provider to acknowledge "No new encounter — continuing established care" before sending

This pattern is useful for cases like a patient emailing "I moved to a new state, can you update my shipping address on next refill?" where a full consult is overkill and a documented async Rx is appropriate.

---

## Metrics specific to consult prescribing

In addition to the general YourmdRx metrics, consult prescribing has its own signals:

- **Rxs per consult.** A useful quality metric. Consistently zero suggests providers aren't using YourmdRx; consistently high may suggest over-prescribing.
- **Time from consult start to first Rx sent.** Measures how smoothly the prescribing panel integrates into the consult flow.
- **Percentage of consults producing subscription-starting Rxs.** Business conversion metric.
- **Pharmacy routing outcomes for consult Rxs vs DTC Rxs.** If routing produces systematically different outcomes for the two origins, that's a pricing-policy signal.

---

## See also

- [[DTC Platform Integration]]
- [[Provider Workflow]]
- [[State Licensing Rules]]
- [[Routing Engine]]
- [[Canonical Rx Object]]