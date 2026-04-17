<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Provider Workflow</h1>
<p><code>STABLE</code> · <em>Last updated: April 17, 2026</em></p>
<hr>
<h2>Audience</h2>
<p>This page is for YourMD Telehealth providers — the physicians, nurse practitioners, and physician assistants who will prescribe through YourmdRx. Engineers building the prescribing UI should also read this page to understand the intended experience.</p>
<hr>
<h2>Writing a new prescription</h2>
<h3>From a consult</h3>
<ol>
<li>
<p><strong>Open the consult workspace.</strong> When you join a consult, the prescribing panel is available on the right side of the encounter view.</p>
</li>
<li>
<p><strong>Start typing the drug name</strong> in the search box. Autocomplete shows matching entries from the approved formulary. Every entry includes the full strength, form, and default titration step.</p>
</li>
<li>
<p><strong>Select the entry you want.</strong> The form auto-populates with the standard sig, quantity, supply days, and refills. You can edit any field.</p>
</li>
<li>
<p><strong>Review the preview.</strong> Click "Preview." The system runs state licensing checks, product availability checks, and cost routing, and shows you:</p>
<ul>
<li>Which pharmacy will fill the Rx</li>
<li>The landed cost to YourMD</li>
<li>The shipping method (standard or cold-chain)</li>
<li>Estimated delivery window</li>
</ul>
</li>
<li>
<p><strong>Send the Rx.</strong> Click "Send." The system dispatches the Rx to the selected pharmacy and returns confirmation with a pharmacy order ID.</p>
</li>
<li>
<p><strong>Close the consult.</strong> The Rx appears in the encounter note automatically, linked to the order.</p>
</li>
</ol>
<h3>From a patient chart (outside a consult)</h3>
<p>Prescribing outside a consult is limited to refills for established patients. Use cases:</p>
<ul>
<li>A patient messages requesting a refill renewal before their scheduled subscription date</li>
<li>A patient reports a side effect and you want to change their titration step</li>
<li>An intake review that you approve without a consult</li>
</ul>
<p>From the patient chart, click "Write Rx" → the same prescribing form opens. The system prompts you to acknowledge "No new encounter — continuing established care" before the send.</p>
<hr>
<h2>ez-eRx — the one-click refill</h2>
<p>For subscription patients on a stable regimen, refilling their prescription should take one click.</p>
<p>On the patient chart, the most recent Rx has a "Refill" button. Clicking it:</p>
<ol>
<li>Opens a modal pre-populated with the exact Rx from last time</li>
<li>Shows the same routing decision (may be updated if pricing changed)</li>
<li>Lets you modify anything you want, or change nothing</li>
<li>Sends with one click</li>
</ol>
<p>The system still runs full validation — state licensing, contraindications, product availability. You cannot accidentally refill to a state where the pharmacy can't ship. But you don't re-type the sig every month.</p>
<p>See [[ez-eRx Quick Refill]] for the full workflow spec.</p>
<hr>
<h2>What the preview screen shows</h2>
<pre><code>┌──────────────────────────────────────────────────────────────┐
│  Prescription Preview                                        │
│                                                              │
│  Patient:    Jane Doe, F, DOB 1978-05-14                    │
│  State:      Washington                                      │
│  License:    Dr. Surapaneni, WA license #12345 ✓            │
│                                                              │
│  Rx:         Semaglutide 2.5 mg/mL, 1 mL vial                │
│              Inject 0.10 mL SQ once weekly for 4 weeks...    │
│              Qty 1 • 30-day supply • 0 refills               │
│                                                              │
│  Safety:     ✓ No allergies flagged                          │
│              ✓ No MTC/MEN2 history                           │
│              ✓ Not pregnant (confirmed in intake)            │
│                                                              │
│  Pharmacy:   [Partner pharmacy selected by routing]          │
│  Cost:       $68.01 landed (drug + cold-chain shipping)      │
│  Ship:       Cold-chain, est. 3-5 days                       │
│                                                              │
│  [Back]                                    [Confirm &amp; Send]  │
└──────────────────────────────────────────────────────────────┘
</code></pre>
<p><strong>What to check on the preview:</strong></p>
<ul>
<li>Is the patient correct?</li>
<li>Is the right state showing for your license?</li>
<li>Are the directions clinically appropriate for this patient?</li>
<li>Does the cost seem reasonable for what the patient is paying?</li>
<li>Is cold-chain correct for this product?</li>
</ul>
<p>If anything looks wrong, click Back. Never send an Rx you haven't reviewed.</p>
<hr>
<h2>What to do when routing fails</h2>
<p>Sometimes the routing engine cannot find a pharmacy for an Rx. This appears as an error on the preview screen:</p>
<p><strong>"No pharmacy available"</strong> — No partner pharmacy is licensed to ship to the patient's state AND carries this product. You cannot send this Rx. Options:</p>
<ul>
<li>Confirm the patient's residential state is correct in their profile</li>
<li>Check if an alternate product (different strength, different form) would route successfully</li>
<li>If the patient needs this specific product, refer them to a provider in a state where we can fulfill, or advise them of the limitation</li>
</ul>
<p><strong>"Prescriber not licensed in this state"</strong> — The state license you have active does not include the patient's state. Options:</p>
<ul>
<li>If you hold an active license in the patient's state but the system doesn't show it, contact engineering to update your <code>yourmd_prescriber_states</code> record</li>
<li>If you do not hold a license in that state, do not write the Rx — this is a legal boundary, not a technical one</li>
<li>The patient should be referred to a provider licensed in their state</li>
</ul>
<p><strong>"All partner pharmacies temporarily unavailable"</strong> — A rare case where all eligible pharmacies have tripped circuit breakers (usually transient). Options:</p>
<ul>
<li>Wait 5-10 minutes and retry</li>
<li>If the issue persists &gt;30 minutes, engineering has been paged and is investigating</li>
<li>Place the Rx in the manual review queue and a clinical operations team member will follow up once routing is restored</li>
</ul>
<hr>
<h2>The prescribing footer</h2>
<p>Every prescribing page includes a persistent footer reminding you of the policy:</p>
<p><strong>YourMD Non-Controlled Prescribing Policy</strong> — This platform prescribes non-controlled medications only. No DEA Schedule I-V substances. EPCS workflows are disabled.</p>
<p><strong>EPCS Compliance Note</strong> — Electronic Prescriptions for Controlled Substances under 21 CFR § 1311 are not supported by policy. You do not need EPCS credentials to use this platform.</p>
<p>If a patient requests a controlled substance, use the standard decline-and-refer response. See [[EPCS and Controlled Substances]].</p>
<hr>
<h2>Order status — what happens after you send</h2>
<p>Your Rx moves through these states:</p>

Status | What it means | Typical duration
-- | -- | --
sent | Dispatched to pharmacy, awaiting acknowledgment | <5 minutes
accepted | Pharmacy received and accepted | immediate
compounding | Pharmacy is preparing | 24-48 hours
shipped | Out for delivery with tracking number | 2-5 days after send
delivered | Patient has received | —


<p>You can track any Rx from your Order Status page in the doctor portal. Status updates also appear in the patient's portal — they see "Shipped" when you see "Shipped."</p>
<p>If an order gets stuck (no movement for 48+ hours at compounding, or shipped but not delivered after 7 days), the system flags it in the admin dashboard for follow-up.</p>
<hr>
<h2>Secure messaging with the pharmacy</h2>
<p>Every order has a message thread. Pharmacies may send notes about an Rx (stock issue, clarification needed, BUD extension question). You may send notes to the pharmacy (corrections, special instructions). Messages are attached to the order, visible in your order detail page.</p>
<p>This avoids phone tag. Keep the thread for audit — don't use email or texts to resolve order questions when you can use the messaging thread.</p>
<p>See [[Pharmacy Secure Messaging]].</p>
<hr>
<h2>Voiding and amending Rxs</h2>
<p>If you discover a problem with an Rx after you sent it:</p>
<p><strong>If the pharmacy has not yet started compounding:</strong> you can void the Rx and write a new one. From the order detail page, click "Void" and enter a reason. The pharmacy is notified and the order is cancelled.</p>
<p><strong>If the pharmacy has started compounding:</strong> voiding may not be possible. Contact the pharmacy directly via the message thread. The pharmacy makes the final call based on where the order is in their process.</p>
<p><strong>If the Rx shipped already:</strong> you cannot void it. If the Rx should not be taken, contact the patient immediately and document the communication in the chart.</p>
<p>Every void is a CRITICAL-severity audit event. Use them only for real errors.</p>
<hr>
<h2>Common mistakes and how to avoid them</h2>
<p><strong>Mistake: Forgetting to check the patient's state on the preview.</strong>
Fix: Always glance at the "State" line on the preview. The system blocks wrong-state Rxs, but confirm the state matches your expectation.</p>
<p><strong>Mistake: Overriding the directions without updating the quantity.</strong>
Fix: If you change "inject 0.10 mL" to "inject 0.20 mL," the patient will use twice as much per injection and run out in 15 days instead of 30. Adjust quantity and supply days accordingly.</p>
<p><strong>Mistake: Writing a refill before confirming the patient is still at the same address.</strong>
Fix: ez-eRx uses the patient's current address, but for any patient who has moved recently, check the address is correct before sending.</p>
<p><strong>Mistake: Sending a cold-chain product without a cold-chain shipping flag.</strong>
Fix: The system auto-selects cold-chain for products flagged as requiring it. If you override shipping method, confirm the product tolerates the method you selected. When in doubt, cold-chain is the safer default for injectables.</p>
<hr>
<h2>Training and orientation</h2>
<p>Every provider completes a YourmdRx orientation before their first live Rx:</p>
<ol>
<li>Read this page and the [[Prescribing Policy]]</li>
<li>Complete the training quiz (covers state licensing, controlled-substance policy, and the preview/send flow)</li>
<li>Write 3 test Rxs in the sandbox environment with a clinical lead observing</li>
<li>Shadow a live prescribing session with an experienced provider</li>
<li>Write your first live Rx with the clinical lead available for questions</li>
</ol>
<p>Orientation typically takes 2-3 hours. Completion is logged in the provider record.</p>
<hr>
<h2>See also</h2>
<ul>
<li>[[ez-eRx Quick Refill]]</li>
<li>[[Order Status Tracking]]</li>
<li>[[Pharmacy Secure Messaging]]</li>
<li>[[Prescribing Policy]]</li>
<li>[[EPCS and Controlled Substances]]</li>
<li>[[State Licensing Rules]]</li>
<li>[[Manual Review Queue]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>