# EPCS and Controlled Substances

`STABLE` · _Last updated: April 17, 2026_

---

## Policy

**YourMD Telehealth does not prescribe controlled substances. Under any circumstance. Through any channel. By any provider. For any patient.**

This applies to all DEA schedules:

- Schedule I (heroin, LSD, cannabis federally, etc.)
- Schedule II (oxycodone, fentanyl, amphetamines including Adderall and Vyvanse, etc.)
- Schedule III (testosterone, ketamine, buprenorphine, anabolic steroids, etc.)
- Schedule IV (phentermine, alprazolam and other benzodiazepines, tramadol, modafinil, zolpidem, etc.)
- Schedule V (pregabalin, cough syrups with codeine, etc.)

EPCS (Electronic Prescriptions for Controlled Substances) as defined under 21 CFR § 1311 is not supported by YourmdRx as a matter of policy, not capability. Providers using this platform are not required to maintain DEA EPCS credentials.

Policy reference: `YMD-POL-002` (Prescribing Policy, Section 2).

---

## Why

This policy is stricter than what any law requires. Our reasoning:

### Regulatory simplicity

A non-controlled platform has a dramatically simpler regulatory surface area. We do not need to:

- Register with the DEA for EPCS workflows
- Complete DEA EPCS identity-proofing for every provider
- Maintain EPCS two-factor token infrastructure
- File DEA 222 forms or maintain controlled-substance inventory records (not applicable since we hold no inventory, but this still matters for partner pharmacy selection)
- Track CSOS (Controlled Substance Ordering System) requirements
- Comply with state-level controlled-substance prescription monitoring programs (PMPs) in every state we operate in

### Malpractice insurance posture

Malpractice carriers rate telehealth practices that prescribe controlled substances at a premium tier. Non-controlled telehealth is in the lowest premium tier across all carriers we've evaluated, including CFC Underwriting's eHealth product.

### Pharmacy partner flexibility

Our 503A pharmacy partners compound non-controlled medications. Committing to non-controlled prescribing keeps our pharmacy partner selection open. If we added controlled substances, we would need partners with DEA registration for controlled-substance compounding (a narrower field), different state licensing, and different DEA reporting requirements.

### Post-Ryan-Haight clarity

Telemedicine prescribing of controlled substances has evolved rapidly through COVID flexibilities, DEA proposed rules, and ongoing telemedicine-specific rulemaking. Staying out of the category means we are unaffected by any future regulatory reversal or state-specific restriction.

### Clinical scope clarity

YourMD's clinical focus is specialty prescribing (compounded GLP-1s, sexual wellness, hair restoration, dermatology, peptides, wellness injectables, longevity). Patients who need controlled substances for pain management, ADHD, anxiety, or other conditions are best served by providers equipped for that — with a primary care relationship, a pain contract where appropriate, PMP queries, and the continuity of care that controlled prescribing demands. We refer out.

---

## Enforcement — five layers

A single-layer policy enforcement fails the moment someone ships a bug or adds a product carelessly. Our enforcement is at five distinct layers so no single failure produces a policy violation.

### Layer 1 — Database constraint

Every row in `yourmd_products` has a `dea_schedule` column. A CHECK constraint at the database level prevents any row from being inserted or updated with a controlled schedule value.

```sql
ALTER TABLE yourmd_products
  ADD COLUMN dea_schedule ENUM('none','I','II','III','IV','V') NOT NULL DEFAULT 'none',
  ADD COLUMN is_controlled BOOLEAN GENERATED ALWAYS AS (dea_schedule != 'none') STORED,
  ADD INDEX idx_controlled (is_controlled),
  ADD CONSTRAINT chk_no_controlled CHECK (dea_schedule = 'none');
```

Even a bug in application code cannot add a controlled product — the database rejects the insert.

### Layer 2 — Catalog search filter

Every query to the product catalog includes `is_controlled = 0` as an immutable filter. The application code does not allow this filter to be omitted or inverted.

```php
// Every product search is defensively filtered
$sql = "SELECT * FROM yourmd_products
        WHERE is_active = 1
        AND is_controlled = 0
        AND display_name LIKE ?";
```

Even if layer 1 somehow let a controlled product through, the catalog search would hide it.

### Layer 3 — Validator class

Before any Rx reaches a pharmacy adapter, it passes through `RxValidator`. The validator checks every line item against the product catalog and throws a `ControlledSubstanceBlockedException` if any item has a non-zero DEA schedule.

```php
public function validate(CanonicalRxOrder $order): ValidationResult {
    foreach ($order->lineItems as $item) {
        $product = $this->productCatalog->find($item->productId);
        if ($product->isControlled()) {
            throw new ControlledSubstanceBlockedException(
                "Product {$product->productId} is DEA Schedule {$product->deaSchedule}. " .
                "YourMD Telehealth policy prohibits prescribing controlled substances."
            );
        }
    }
}
```

The validator runs unconditionally on every Rx — no override flag can bypass it.

### Layer 4 — Adapter payload hardcode

Every pharmacy adapter includes `epcs => false` and `controlled_substance => false` as hardcoded values in its outbound payload. These are not variables pulled from the canonical Rx; they are constants written into the adapter source. A bug in validation cannot produce a payload with these fields set to true because the adapter never reads a variable for these fields.

```php
private function buildPayload(CanonicalRxOrder $order): array {
    return [
        // ... other fields ...
        'epcs' => false,                 // Hardcoded. Not a variable.
        'controlled_substance' => false, // Hardcoded. Not a variable.
    ];
}
```

### Layer 5 — Pharmacy account configuration

Each of our pharmacy partner accounts is configured on the pharmacy's side as "non-controlled only." Even if layers 1-4 somehow failed, the pharmacy's own account configuration would reject any controlled prescription we attempted to submit.

Onboarding every new pharmacy includes the step of confirming this configuration with the pharmacy's account management team.

---

## Audit logging

Any attempt — from a bug, from a misconfigured intake, or from any other source — to prescribe a controlled substance is logged as a **CRITICAL-severity compliance event**. The audit entry captures:

- The product that was attempted
- The prescriber's NPI
- The patient ID
- The source action (intake, consult, refill, manual override)
- The layer that blocked the attempt
- A timestamp
- An immediate alert to compliance and engineering leadership

A pattern of such events — even if all are blocked — triggers an engineering review and a formal investigation. We don't treat "the system blocked it" as sufficient; we want to understand why the attempt occurred at all.

---

## Patient-facing disclosure

Every DTC treatment intake displays a clear disclosure to patients:

> **About our prescribing practice**
>
> YourMD Telehealth is a non-controlled-substance telehealth practice. Our physicians prescribe only non-controlled medications, including compounded treatments dispensed through licensed pharmacy partners.
>
> We do not prescribe, dispense, or facilitate the delivery of any controlled substance, including but not limited to: Schedule II-V medications such as opioids, stimulants (Adderall, Vyvanse, phentermine), benzodiazepines, testosterone, ketamine, or cannabis-derived prescription products.
>
> If your treatment requires a controlled substance, we will refer you to a provider equipped to prescribe it safely and legally in your state.

This disclosure appears before the patient completes intake and again on the checkout screen. It is also linked from the doctor portal's prescribing footer.

---

## Provider-facing footer

Every prescribing UI in YourmdRx carries a persistent footer reinforcing the policy. See [[Provider Workflow]] for the footer specification.

The footer is never collapsed, never behind a click, and never dismissed. It is part of the standard prescribing page template.

---

## What to do if a patient asks for a controlled substance

Standard provider response template:

> "YourMD Telehealth is a specialty telehealth practice focused on non-controlled compounded medications. We are not set up to prescribe controlled substances like [whatever the patient asked for]. For that, I'd recommend finding a primary care provider or specialist in your state who can evaluate you in person or through a telemedicine platform that handles controlled substance prescribing. I'd be glad to continue supporting you for [the non-controlled aspects of their care] if that's helpful."

Providers are trained on this response during orientation. The goal is to decline clearly, without judgment, and with a constructive referral suggestion.

---

## What to do if a pharmacy partner tries to fulfill a controlled substance Rx in our name

This should not happen — our account with every pharmacy is configured to reject controlled Rxs — but if it does:

1. Immediately notify compliance leadership
2. Contact the pharmacy account manager to confirm the account configuration
3. Review audit logs to determine how a controlled Rx was attempted
4. File an incident report in the pharmacy partner file
5. Consider pharmacy partner review if the incident indicates configuration drift on their side

---

## What about off-label use of non-controlled drugs?

Off-label prescribing of non-controlled drugs is permitted when clinically appropriate and documented in the encounter note. This is a standard physician prerogative, distinct from controlled-substance policy.

Examples:

- Metformin for longevity (off-label from its diabetes indication) — permitted with documentation
- Low-dose naltrexone for immune modulation (off-label from opioid use disorder) — permitted; naltrexone itself is non-controlled
- Rapamycin for longevity (off-label from transplant rejection) — permitted

Off-label does not mean out-of-policy. Controlled means out-of-policy.

---

## Review and update cycle

This policy is reviewed annually or more frequently if:

- Federal or state regulations change (DEA rulemaking, telemedicine laws)
- A pharmacy partner's controlled-substance handling changes
- An adverse event or audit finding indicates a gap
- A material product category change is proposed (e.g., the business considers adding a controlled drug — this review would be required before any such consideration proceeds)

Annual review is tracked in the Prescribing Policy (`YMD-POL-002`) revision log.

---

## See also

- [[Prescribing Policy]]
- [[Canonical Rx Object]]
- [[Database Schema]]
- [[Provider Workflow]]
- [[Audit and Event Log]]