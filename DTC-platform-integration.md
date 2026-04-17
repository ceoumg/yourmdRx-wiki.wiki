<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DTC Platform Integration</h1>
<p><code>STABLE</code> · <em>Last updated: April 17, 2026</em></p>
<hr>
<h2>Overview</h2>
<p>The DTC storefront at <code>telehealth.yourmd.online</code> is the primary entry point for patients who want to start a subscription treatment without a scheduled consult. Patients browse treatment categories, select a product, complete a structured intake, and (if eligible) become subscribers.</p>
<p>YourmdRx owns the prescribing side of that flow. The DTC side owns the discovery, intake, payment, and account creation side. The handoff between them is a well-defined integration contract.</p>
<hr>
<h2>The end-to-end flow</h2>
<pre><code>Patient lands on telehealth.yourmd.online
    │
    ▼
Browses /interface/info/treatments.php
    │
    ▼
Selects a treatment (e.g., GLP-1 weight loss)
    │
    ▼
Starts smart intake at /interface/intake/quiz.php?product=weight_loss
    │
    ▼
Completes conditional-branching intake:
  - Eligibility screens (BMI, medical history)
  - Safety screens (contraindications: MTC, pregnancy, etc.)
  - Hard blocks if ineligible → refer out
  - Physician consult flagged if borderline
    │
    ▼
Eligible path: account creation + payment
    │
    ▼
Intake + payment saved to database
    │
    ▼
Intake enters physician review queue
    │
    ▼
Physician reviews intake in doctor portal
    │
    ▼
  ┌─────────────────────┐      ┌──────────────────────┐
  │  Physician approves │      │  Physician declines  │
  │  → writes Rx in     │      │  → patient notified  │
  │    YourmdRx         │      │    with reason       │
  └──────────┬──────────┘      └──────────────────────┘
             │
             ▼
    YourmdRx preview + send flow
             │
             ▼
    Pharmacy receives Rx, compounds, ships
             │
             ▼
    Patient receives medication
             │
             ▼
    Subscription active: month 2, month 3, etc.
             │
             ▼
    Each month: YourmdRx auto-generates refill
             │
             (Physician review for titration steps;
              automatic for maintenance refills within parameters)
             │
             ▼
    Routing engine re-runs every month
    (pricing / availability may have changed)
</code></pre>
<hr>
<h2>Intake → YourmdRx integration contract</h2>
<p>When a patient completes intake and payment, the intake system produces a structured handoff to YourmdRx.</p>
<h3>Handoff payload</h3>
<pre><code class="language-php">final class IntakeHandoff
{
    public function __construct(
        public readonly string $intakeSessionId,
        public readonly string $treatmentCategory,        // 'weight_loss', 'ed', 'hair', etc.
        public readonly string $preferredProductId,       // Suggested by intake engine
        public readonly int $patientId,
        public readonly Patient $patient,                 // Already validated
        public readonly ClinicalContext $clinical,        // From intake answers
        public readonly array $intakeAnswers,             // Full answer set for provider review
        /** @var IntakeFlag[] */
        public readonly array $flags,                     // Safety flags raised during intake
        public readonly bool $requiresConsult,            // True if borderline eligibility
        public readonly ?string $proposedTitrationStep,  // 'starter' | 'month_2' | etc.
        public readonly \DateTimeImmutable $completedAt,
    ) {}
}
</code></pre>
<h3>Where the handoff lands</h3>
<p>The intake produces a row in <code>yourmd_intake_sessions</code> marked <code>status = 'pending_provider_review'</code>. It appears in the physician's review queue in the doctor portal.</p>
<p>The physician opens the intake, sees:</p>
<ul>
<li>The full intake answers</li>
<li>The proposed product and titration step</li>
<li>Any safety flags raised during intake</li>
<li>The patient's clinical context</li>
<li>A one-click "Write Rx" button that pre-populates YourmdRx with the intake's proposed Rx</li>
</ul>
<p>If the physician approves, clicking "Write Rx" constructs a <code>CanonicalRxOrder</code> from the intake handoff and enters the YourmdRx preview → send flow. The physician reviews the routing decision, sees the target pharmacy and cost, and confirms.</p>
<p>If the physician declines, the intake is marked declined, the patient receives a notification, and no Rx is created.</p>
<hr>
<h2>Subscription refill automation</h2>
<p>After the first Rx ships, the patient is a subscription patient. Each subscription cycle (typically 30 days) produces a refill.</p>
<h3>Refill generation</h3>
<p>A scheduled job runs daily, scanning <code>yourmd_subscriptions</code> for subscriptions due for refill in the next 7 days. For each one:</p>
<ol>
<li>Fetch the last shipped Rx for this patient/product</li>
<li>Determine if the next Rx is the same product (maintenance dose) or a titration step (month 1→2, month 2→3)</li>
<li>Construct a <code>CanonicalRxOrder</code> for the refill</li>
<li>Run the preview → send flow automatically if:
<ul>
<li>The patient is on a maintenance dose (no titration change)</li>
<li>No clinical flags require provider review</li>
<li>The patient has not requested a pause</li>
</ul>
</li>
<li>Otherwise, place in the physician review queue</li>
</ol>
<p>This is the most important volume-producing feature of YourmdRx. Once a subscription is established, most months do not require physician interaction — the system handles it.</p>
<h3>Titration step progression</h3>
<p>The product catalog defines titration sequences. For GLP-1 weight management:</p>
<ul>
<li>Starter (month 1) → Titration 1 (month 2) → Titration 2 (month 3) → Titration 3 (month 4) → Maintenance (month 5+)</li>
</ul>
<p>The subscription system tracks which step the patient is on. At refill time, it advances to the next step automatically unless the patient has requested to hold at the current dose (e.g., due to side effects).</p>
<p>A patient holding at a dose requires provider review before the next refill, regardless of automation. The system never auto-escalates a patient who has raised a concern.</p>
<h3>Subscription pauses and cancellations</h3>
<p>Patients can pause or cancel through the patient portal at any time. A paused subscription does not generate refills but keeps the patient's clinical record. A cancelled subscription stops all future refills; restarting requires a new intake or consult.</p>
<hr>
<h2>Data flow and table responsibilities</h2>

Table | Owner | Purpose
-- | -- | --
yourmd_intake_sessions | Intake system | One row per intake attempt
yourmd_intake_answers | Intake system | Answer data per session
yourmd_intake_flags | Intake system | Safety flags raised during intake
yourmd_intake_patient_link | Intake system | Links intake to patient record
yourmd_subscriptions | Subscription system | Active subscriptions and schedule
yourmd_rx_orders | YourmdRx | Prescription orders
yourmd_rx_line_items | YourmdRx | Line items per order


<p>Patient-facing language deliberately avoids clinical jargon. Patients never see "compounding," "503A," "PHI," ICD-10 codes, NPI numbers, or internal order IDs. Language mapping is maintained in the patient portal code, not in YourmdRx.</p>
<hr>
<h2>Payment integration</h2>
<p>YourMD Telehealth charges patients upfront for a subscription month. Payment processing happens before YourmdRx ever sees the Rx. If payment fails, no Rx is generated. If payment succeeds, the Rx is generated as part of the intake completion flow.</p>
<p>For subscription refills, payment is attempted a few days before the refill date. If payment succeeds, the refill proceeds; if it fails, the patient is notified, the subscription enters "payment_failed" status, and no Rx is sent until payment is resolved.</p>
<p>YourmdRx itself has no payment logic. It assumes payment is resolved before an Rx enters the system.</p>
<hr>
<h2>Edge cases and how we handle them</h2>
<p><strong>Patient changes state mid-subscription.</strong> On the next refill, the routing engine runs with the new state and may pick a different pharmacy (if the previous one isn't licensed there) or may fail to find an eligible pharmacy (if no partner is licensed in the new state). In the latter case, the patient is notified and the subscription is paused pending partner expansion or a patient decision to move back.</p>
<p><strong>Pharmacy rejects an Rx.</strong> The rejection webhook marks the order <code>error</code> and places it in manual review. The physician is notified, reviews the rejection reason, and either re-sends to an alternate pharmacy (manual override) or declines and refunds the patient.</p>
<p><strong>Pricing changes between preview and dispatch.</strong> If the routing decision is stale (&gt;15 minutes old), the dispatcher re-runs routing and logs the change. If the new decision routes to a different pharmacy or a significantly different cost, the system flags the Rx for a quick provider re-confirmation before dispatch.</p>
<p><strong>Patient moves between DTC and consult.</strong> A patient can start as a DTC subscriber and later book a consult. Both flows produce Rxs through the same YourmdRx engine, share the same patient record, and appear in the same order history. The provider sees the full prescribing history regardless of which surface originated each Rx.</p>
<hr>
<h2>See also</h2>
<ul>
<li>[[Consult Platform Integration]]</li>
<li>[[Provider Workflow]]</li>
<li>[[ez-eRx Quick Refill]]</li>
<li>[[Manual Review Queue]]</li>
<li>[[Routing Engine]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>