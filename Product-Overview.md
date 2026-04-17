<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Product Overview</h1>
<p><code>STABLE</code> · <em>Last updated: April 17, 2026</em></p>
<hr>
<h2>What YourmdRx is for</h2>
<p>YourmdRx is the prescribing engine that powers every prescription written through YourMD Telehealth. It is an internal platform — a building block, not a product we sell — but it enables everything we sell.</p>
<p>Without YourmdRx, we could not run a DTC telehealth business at acceptable margins. It is what turns "a doctor writes a prescription" into "a compounded medication is compounded at the cheapest-legal pharmacy for that patient's state and ships cold-chain to their door within 3-5 days, tracked end-to-end."</p>
<hr>
<h2>What YourmdRx enables</h2>
<h3>1. DTC treatment subscriptions at <code>telehealth.yourmd.online</code></h3>
<p>The largest current use case. A patient visits the DTC site, completes a smart intake for a treatment (weight management, sexual wellness, hair restoration, dermatology, peptides, longevity, wellness injectables), receives a physician review, and if eligible, becomes a subscription patient receiving monthly medication shipments.</p>
<p>Every subscription month, YourmdRx is responsible for:</p>
<ul>
<li>Regenerating the prescription (refill or new titration step)</li>
<li>Running the smart pharmacy router to pick the lowest-cost eligible pharmacy</li>
<li>Dispatching to the pharmacy via the adapter</li>
<li>Tracking order status through compounding, shipping, delivery</li>
<li>Notifying the patient at each lifecycle event</li>
<li>Reconciling pharmacy invoices at month end</li>
</ul>
<p>Without YourmdRx, we would do this manually — and the business would not scale past the first 50 patients.</p>
<h3>2. Telehealth consults</h3>
<p>Providers conduct video consults on <code>telehealth.yourmd.online</code> and prescribe as part of the visit. The same YourmdRx engine handles those prescriptions identically. A consult Rx goes through the same validation, routing, and tracking as a DTC subscription Rx.</p>
<p>This matters because it means <strong>we have one prescribing platform, not two</strong>. A patient who starts as a consult patient and becomes a subscription patient stays in the same system. A provider who writes an Rx in a consult does not learn a second system to write a subscription Rx.</p>
<h3>3. Future: external API for primary care practices</h3>
<p>Independent primary care practices face a difficult choice: build a prescribing system themselves (expensive, compliance-heavy, not their core competency), use a legacy e-prescribing network (expensive, EPCS-focused, poor compounding support), or give up on compounded medications entirely.</p>
<p>A future version of YourmdRx will be exposed as an API for external practices. They authenticate, post a prescription in our canonical format, and we handle routing, pharmacy dispatch, and delivery tracking. We handle the compliance overhead. They pay a per-Rx fee. They focus on their patients.</p>
<p>This is explicitly a <strong>future roadmap item</strong>, not a near-term deliverable. Current focus is the DTC and consult use cases for United Medical Group's own practice. See [[Future API for External Practices]] for the long-term plan.</p>
<hr>
<h2>How YourmdRx fits into the broader YourMD product</h2>
<p>YourMD Telehealth runs three primary patient-facing surfaces, all served from the same backend:</p>

Surface | Purpose | YourmdRx role
-- | -- | --
DTC storefront (telehealth.yourmd.online) | Patients discover treatments, complete intake, subscribe | Fulfills every prescription
Doctor portal | Physicians review intake, conduct consults, write prescriptions | Primary interface for provider-initiated Rxs
Patient portal | Patients view orders, messages, upcoming shipments, appointments | Displays YourmdRx status events
Therapy portal | Mental health patients access therapy-specific workflows | No Rx currently; separate from prescribing


<p>In addition, the commercial marketing site <code>www.yourmd.online</code> hosts our public presence and the <strong>AskUnitedMedical AI</strong> tools — our proprietary AI clinical assistants. That site is a separate codebase in the <code>yourmd.online</code> repo and does not integrate directly with YourmdRx.</p>
<p>The boundary between repos is deliberate:</p>
<ul>
<li><code>yourmdRx</code> repo = patient data, prescribing, EHR — behind authentication, strict compliance posture</li>
<li><code>yourmd.online</code> repo = marketing, public content, AI tools — no PHI, separate compliance scope</li>
</ul>
<hr>
<h2>Product principles</h2>
<h3>Pharmacy-agnostic</h3>
<p>We do not marry any single pharmacy partner. We route every Rx to the pharmacy that delivers the best outcome — legal to fulfill, in-stock, lowest landed cost — using a configurable routing table. When a pharmacy's pricing changes or a new partner offers better terms, we update the routing table. The clinical workflow never changes.</p>
<h3>Provider-optimized</h3>
<p>Providers write prescriptions dozens of times a day. The UI is optimized for speed: autocomplete dropdowns with preset titration steps, one-click refills for established patients (ez-eRx), saved favorites for frequently-used products, and intelligent defaults so the provider types as little as possible.</p>
<h3>Patient-transparent</h3>
<p>Patients see every order status event in their portal. They know when the pharmacy accepted the Rx, when compounding begins, when it ships, and when it's delivered. They have a messaging thread with their provider for each order.</p>
<h3>Compliance-embedded</h3>
<p>Regulatory compliance is built into the architecture, not layered on top. State licensing, contraindication screens, non-controlled-only prescribing, HIPAA-compliant audit trails, and BAA enforcement with pharmacy partners are all enforced at multiple layers of the system so a single bug cannot produce a compliance violation.</p>
<h3>Cost-visible</h3>
<p>Every Rx has a known landed cost at the moment it ships. Our blended gross margin is visible in near real-time in the admin dashboard. Pricing decisions (retail changes, pharmacy negotiations) are data-driven, not guesswork.</p>
<hr>
<h2>What YourmdRx is NOT</h2>
<ul>
<li><strong>Not an EHR.</strong> It is embedded inside an EHR. The EHR owns patient charts, encounters, SOAP notes. YourmdRx owns prescriptions specifically.</li>
<li><strong>Not a consumer product.</strong> Patients never see the YourmdRx name. They see "YourMD" in their patient portal.</li>
<li><strong>Not a pharmacy.</strong> We do not hold inventory, do not compound, do not ship. We prescribe; partners fulfill.</li>
<li><strong>Not an insurance-connected system.</strong> We do not file claims, we do not run formulary checks, we do not submit to PBMs. YourMD is cash-pay/subscription.</li>
<li><strong>Not a controlled-substance platform.</strong> EPCS is disabled by policy across every layer. We do not prescribe Schedule I-V substances. See [[EPCS and Controlled Substances]].</li>
</ul>
<hr>
<h2>Metrics we care about</h2>
<p>These are the numbers we track and optimize for.</p>
<h3>Volume</h3>
<ul>
<li>Rxs sent per day / week / month</li>
<li>Distinct patients receiving Rxs</li>
<li>Subscription MRR</li>
<li>Consult volume</li>
</ul>
<h3>Routing quality</h3>
<ul>
<li>% of Rxs routed to lowest-cost pharmacy (target: &gt;99%)</li>
<li>Blended gross margin across all Rxs (target: 63%)</li>
<li>Average cost savings per Rx (vs. single-pharmacy baseline)</li>
<li>% of Rxs in manual review queue (target: &lt;1%)</li>
</ul>
<h3>Reliability</h3>
<ul>
<li>Pharmacy API success rate per partner</li>
<li>Average time from send to pharmacy-accepted</li>
<li>Average time from send to shipped</li>
<li>Circuit breaker trip frequency per pharmacy</li>
<li>Webhook delivery success rate</li>
</ul>
<h3>Compliance</h3>
<ul>
<li>State licensing violations (target: 0, alerted on every occurrence)</li>
<li>Controlled substance attempts (target: 0, critical-severity alert)</li>
<li>PHI audit events flagged as suspicious</li>
<li>Days since last successful backup</li>
</ul>
<h3>Patient experience</h3>
<ul>
<li>Average time from Rx write to delivery</li>
<li>Order status update latency (webhook → patient portal visible)</li>
<li>Patient messages answered within 24h (for pharmacy-related threads)</li>
</ul>
<hr>
<h2>Roadmap at a glance</h2>
<h3>Now (Q2 2026) — Pre-launch</h3>
<ul>
<li>Complete Hallandale and Valiant pharmacy partner integrations</li>
<li>Launch with DTC and consult Rxs flowing through YourmdRx</li>
<li>First live Rx shipped is the milestone fundraise catalyst</li>
</ul>
<h3>Next (Q3-Q4 2026) — Post-launch hardening</h3>
<ul>
<li>ez-eRx quick-refill workflow</li>
<li>Pharmacy secure messaging</li>
<li>Pharmacy invoice reconciliation automation</li>
<li>Admin reporting dashboard replacing pharmacy-native reports</li>
<li>Volume-tier pricing automation (trigger renegotiation at 250 Rx/mo, 500, 1000)</li>
</ul>
<h3>Future (2027+) — Platform evolution</h3>
<ul>
<li>External API for primary care practices (Phase 1: read-only access to status; Phase 2: full prescribing API)</li>
<li>Multi-prescriber support (as United Medical Group adds NPs/PAs)</li>
<li>Patient-direct refill requests with provider approval workflow</li>
<li>Formulary optimization based on patient outcome data</li>
<li>Integration with lab partners for IGF-1, eGFR, A1C automated ordering</li>
</ul>
<hr>
<h2>See also</h2>
<ul>
<li>[[Architecture Overview]]</li>
<li>[[DTC Platform Integration]]</li>
<li>[[Consult Platform Integration]]</li>
<li>[[Future API for External Practices]]</li>
<li>[[Pharmacy Partnership Model]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>