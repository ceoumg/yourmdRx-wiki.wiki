# Canonical Rx Object

`STABLE` · _Last updated: April 17, 2026_

---

## Purpose

The canonical Rx object is the single internal representation of a prescription inside YourmdRx. It is the contract between the prescribing UI, the routing engine, the validator, the adapters, and the persistence layer. Every component speaks this language.

**Why a canonical object matters:** when we add a new pharmacy, we write one adapter that translates from our canonical object to their API. We never rewrite the routing engine, the UI, or the validator. When a pharmacy changes their API, we update one adapter and nothing else breaks.

This is the most important architectural decision in YourmdRx. Do not let pharmacy-specific field names leak into any layer above the adapter.

---

## Structure

The canonical Rx object is a PHP value class. It is immutable after construction; mutations happen by returning a new instance with `with*()` methods.

```php
<?php
declare(strict_types=1);

namespace YourMD\YourmdRx\Rx;

final class CanonicalRxOrder
{
    public function __construct(
        public readonly string            $orderId,              // "YMRX-20260417-00001"
        public readonly \DateTimeImmutable $createdAt,
        public readonly string            $idempotencyKey,       // Usually = orderId
        public readonly OrderStatus       $status,               // Enum
        public readonly DocumentType      $documentType,         // new_rx | refill | change | cancel
        public readonly PayorType         $payorType,            // wholesale | patient_pay
        public readonly ShippingMethod    $shippingMethod,       // standard | cold_chain | overnight
        public readonly ShippingRecipientType $shippingRecipientType, // patient | prescriber | clinic
        public readonly PharmacyRef       $pharmacy,             // Target pharmacy
        public readonly Prescriber        $prescriber,
        public readonly Patient           $patient,
        public readonly ShippingAddress   $shippingAddress,
        /** @var RxLineItem[] */
        public readonly array             $lineItems,
        public readonly ClinicalContext   $clinical,
        public readonly ?string           $providerNotes = null,
    ) {}
}
```

All sub-objects are similarly immutable value classes.

---

## Sub-objects

### Prescriber

```php
final class Prescriber
{
    public function __construct(
        public readonly string $npi,               // 10-digit
        public readonly string $firstName,
        public readonly string $lastName,
        public readonly ?string $middleName,
        public readonly string $licenseState,      // 2-letter, the state this Rx is issued under
        public readonly string $licenseNumber,
        public readonly ?string $dea = null,       // Always null for YourMD (non-controlled)
        public readonly Address $practiceAddress,
        public readonly string $phone,
        public readonly string $email,
    ) {}
}
```

The `licenseState` is critical — it is the state under which this specific Rx is being issued. A provider licensed in NV, WA, OR, and WI may be prescribing for a WA patient; `licenseState` is "WA" for that Rx. This field is checked against [[State Licensing Rules]].

### Patient

```php
final class Patient
{
    public function __construct(
        public readonly string $patientId,         // Our internal ID
        public readonly string $firstName,
        public readonly ?string $middleName,
        public readonly string $lastName,
        public readonly \DateTimeImmutable $dateOfBirth,
        public readonly Gender $gender,            // Enum: female | male | unknown
        public readonly Address $address,          // Residence
        public readonly ?string $phoneHome,
        public readonly string $phoneMobile,
        public readonly string $email,
        public readonly ?float $weightKg,
        public readonly ?float $heightCm,
    ) {}
}
```

### Address

```php
final class Address
{
    public function __construct(
        public readonly string $line1,
        public readonly ?string $line2,
        public readonly string $city,
        public readonly string $state,            // 2-letter
        public readonly string $zip,
        public readonly string $country = 'US',
    ) {}
}
```

### ShippingAddress

```php
final class ShippingAddress
{
    public function __construct(
        public readonly Address $address,
        public readonly bool $sameAsPatient,       // Hint for adapters
        public readonly ?string $recipientName = null,  // Override if not patient
    ) {}
}
```

### RxLineItem

```php
final class RxLineItem
{
    public function __construct(
        public readonly string $rxUuid,            // UUIDv4, one per line
        public readonly string $productId,         // Our internal catalog ID
        public readonly float $quantity,
        public readonly string $quantityUnits,     // 'vial' | 'tablet' | 'gram' | 'mL'
        public readonly int $supplyDays,
        public readonly string $directions,        // Full sig text
        public readonly int $refills,              // 0 for most compounded products
        public readonly \DateTimeImmutable $dateWritten,
        public readonly ?float $capturedUnitCost = null,  // From routing decision
    ) {}
}
```

### ClinicalContext

```php
final class ClinicalContext
{
    public function __construct(
        /** @var Allergy[] */
        public readonly array $allergies,
        /** @var Condition[] */
        public readonly array $conditions,
        /** @var CurrentMedication[] */
        public readonly array $currentMedications,
        /** @var RecentLab[] */
        public readonly array $recentLabs,
    ) {}

    public function hasNKDA(): bool
    {
        foreach ($this->allergies as $allergy) {
            if ($allergy->code === 'NKDA') return true;
        }
        return empty($this->allergies);
    }
}
```

Allergies, conditions, medications, and labs are modeled as separate value classes with their own fields (code, description, onset date, source, etc.).

### PharmacyRef

```php
final class PharmacyRef
{
    public function __construct(
        public readonly string $pharmacyId,        // e.g. 'partner_a', 'partner_b'
        public readonly string $displayName,
        public readonly string $adapterClass,      // FQCN of adapter
    ) {}
}
```

---

## Enums

All finite-state fields are PHP enums. Never strings.

```php
enum OrderStatus: string
{
    case Draft             = 'draft';
    case Preview           = 'preview';
    case DraftAtPharmacy   = 'draft_at_pharmacy';
    case PendingSend       = 'pending_send';
    case Sent              = 'sent';
    case Accepted          = 'accepted';
    case Compounding       = 'compounding';
    case Shipped           = 'shipped';
    case Delivered         = 'delivered';
    case PartiallyShipped  = 'partially_shipped';
    case Voided            = 'voided';
    case Error             = 'error';
    case ManualReview      = 'manual_review';
}

enum DocumentType: string
{
    case NewRx  = 'new_rx';
    case Refill = 'refill';
    case Change = 'change';
    case Cancel = 'cancel';
}

enum PayorType: string
{
    case Wholesale  = 'wholesale';
    case PatientPay = 'patient_pay';
}

enum ShippingMethod: string
{
    case Standard  = 'standard';
    case ColdChain = 'cold_chain';
    case Overnight = 'overnight';
}

enum ShippingRecipientType: string
{
    case Patient    = 'patient';
    case Prescriber = 'prescriber';
    case Clinic     = 'clinic';
}

enum Gender: string
{
    case Female  = 'female';
    case Male    = 'male';
    case Unknown = 'unknown';
}
```

---

## Construction

Canonical Rx objects are built by the `CanonicalRxOrderBuilder` fluent builder. The builder populates defaults, generates UUIDs, stamps timestamps, and enforces invariants. Direct construction is possible but discouraged outside tests.

```php
$order = (new CanonicalRxOrderBuilder())
    ->forPatient($patient)
    ->fromPrescriber($prescriber)
    ->inState('WA')                              // Rx issued under WA license
    ->addLineItem($semaglutideStarterProduct, quantity: 1, supplyDays: 30)
    ->withDirections('Inject 0.10 mL SQ once weekly...')
    ->shippingTo($patient->address)
    ->shippingMethod(ShippingMethod::ColdChain)   // Auto-derived if omitted
    ->payorType(PayorType::Wholesale)
    ->providerNotes('First-time GLP-1 patient, BMI 32')
    ->build();
```

The builder calls `RxValidator::validate()` automatically and throws `InvalidRxOrderException` if the order violates any invariant.

---

## Invariants

The following are enforced by the builder and/or validator. Violations throw exceptions — orders never reach an adapter in an invalid state.

1. **Order ID uniqueness.** Generated from a sequence; collision-free.
2. **Idempotency key uniqueness.** Defaults to orderId; override only for testing.
3. **Prescriber state licensing.** The prescriber must hold an active license in `licenseState`.
4. **Patient state eligibility.** Pharmacy must ship to `patient.address.state`.
5. **Non-controlled products only.** Every `lineItem.productId` must resolve to a product with `dea_schedule = 'none'`.
6. **Cold-chain correctness.** If any line item `requires_cold_chain`, `shippingMethod` must be `ColdChain` or `Overnight`.
7. **Supply days reasonable.** 1 ≤ supplyDays ≤ 365.
8. **Refills reasonable.** 0 ≤ refills ≤ 11.
9. **Contraindications cleared.** Clinical context must not contain any hard-block contraindication for any line item.
10. **Directions non-empty.** Sig text is required on every line item.

---

## Adapter boundary — where translation happens

Adapters are the **only** layer where pharmacy-specific vocabulary appears. An adapter's `sendOrder()` method receives a `CanonicalRxOrder` and produces a pharmacy-specific HTTP request.

Translation responsibilities:

- Unit conversions (imperial patient data → metric if pharmacy expects kg/cm)
- Field name mapping (our `rxUuid` → their `prescriptionId`, etc.)
- Enum value mapping (our `ShippingMethod::ColdChain` → their `"FEDEX_PRIORITY_COLD"`)
- Product ID lookup (our internal `semaglutide-2_5mgml-1ml` → their SKU)
- Pharmacy tenant identification (for pharmacies that host multiple tenants on one API)
- Authentication headers (BasicAuth, Bearer, API Key, whatever the pharmacy uses)
- Idempotency header passthrough

See [[Pharmacy Adapter Pattern]] for the adapter contract.

---

## Serialization

Canonical Rx objects serialize to JSON for:

1. Storage in the `yourmd_rx_orders` table (as a structured record + JSON column for less-frequently-queried fields)
2. Audit log entries
3. Internal API responses
4. Event log payloads

We use PHP's `json_encode()` with `JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`. Round-trip testing ensures any serialized object can be deserialized to an equivalent canonical object.

---

## Versioning

The canonical Rx object structure will evolve. We version it in audit logs via a `canonical_schema_version` field. Breaking changes are rare but when they occur:

1. Introduce the new version alongside the old
2. Dual-write to both schemas during the transition period
3. Migrate historical records via a background job
4. Drop the old version after all code paths migrate

We do not plan any breaking changes before launch.

---

## See also

- [[Pharmacy Adapter Pattern]]
- [[Routing Engine]]
- [[Database Schema]]
- [[Prescribing Policy]]