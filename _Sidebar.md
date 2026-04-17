<html>
<body>
<!--StartFragment--><html><head></head><body><h1>YourmdRx Wiki</h1>
<blockquote>
<p><strong>Internal engineering and clinical documentation for the YourMD Telehealth prescribing platform.</strong>
Access is restricted to the United Medical Group engineering team, clinical leadership, and authorized contributors. Do not share externally.</p>
</blockquote>
<hr>
<h2>What is YourmdRx?</h2>
<p>YourmdRx is the e-prescribing engine embedded inside the YourMD Telehealth EHR. It handles the full lifecycle of a prescription — from the moment a physician selects a treatment on the doctor portal, through pharmacy routing, order submission, compounding, shipment, and delivery tracking — all with compliance, audit, and patient-safety gates built in.</p>
<p>The system is <strong>pharmacy-agnostic by design</strong>. Each pharmacy partner is a swappable adapter behind a unified internal interface. Adding a new pharmacy is a one-adapter change, not a core rewrite. Whether the pharmacy is a 503A compounder, a 503B outsourcing facility, a commercial fulfillment pharmacy, or a specialty pharmacy, the same core workflow applies.</p>
<p>YourmdRx is currently used by United Medical Group physicians to serve:</p>
<ol>
<li><strong>DTC treatment subscriptions</strong> — patients order compounded or commercial medications through <code>telehealth.yourmd.online</code></li>
<li><strong>Telehealth consults</strong> — providers conduct virtual visits and prescribe as part of the standard consult workflow on the same platform</li>
</ol>
<p>Future roadmap: exposing YourmdRx as an API layer for independent primary care practices who need a modern prescribing and pharmacy-routing stack without building one themselves.</p>
<hr>
<h2>Navigation</h2>
<h3>For engineers</h3>
<ul>
<li>[[Architecture Overview]] — how the system fits together</li>
<li>[[Tech Stack]] — PHP 8.2, MySQL 8, Azure App Service</li>
<li>[[Repository Layout]] — directory structure and module boundaries</li>
<li>[[Database Schema]] — table design and migrations</li>
<li>[[Canonical Rx Object]] — the internal data model every adapter translates from</li>
<li>[[Pharmacy Adapter Pattern]] — how to add a new pharmacy integration</li>
<li>[[Routing Engine]] — state, availability, cost, and consolidation logic</li>
<li>[[Webhook Ingress]] — security, signature validation, and event dispatch</li>
<li>[[Circuit Breakers]] — failure isolation per pharmacy</li>
<li>[[Idempotency]] — safe retries without duplicate orders</li>
<li>[[Audit and Event Log]] — HMAC-chained tamper-evident logging</li>
<li>[[Local Development Setup]] — run YourmdRx on your machine</li>
<li>[[Testing Strategy]] — unit, integration, contract, and end-to-end</li>
<li>[[Deployment]] — Azure App Service, CI/CD, blue-green strategy</li>
</ul>
<h3>For clinicians</h3>
<ul>
<li>[[Provider Workflow]] — how to write an Rx in YourmdRx</li>
<li>[[ez-eRx Quick Refill]] — one-click refills for established patients</li>
<li>[[Pharmacy Secure Messaging]] — communicating with pharmacy staff</li>
<li>[[Order Status Tracking]] — interpreting order lifecycle states</li>
<li>[[Prescribing Policy]] — what we prescribe, what we never prescribe</li>
<li>[[EPCS and Controlled Substances]] — our hard-policy stance</li>
<li>[[State Licensing Rules]] — how the system enforces prescriber and pharmacy state licenses</li>
<li>[[Manual Review Queue]] — when and why Rxs land here</li>
</ul>
<h3>For product and business</h3>
<ul>
<li>[[Product Overview]] — what YourmdRx does for our business</li>
<li>[[DTC Platform Integration]] — how intake flows into YourmdRx</li>
<li>[[Consult Platform Integration]] — how telehealth visits flow into YourmdRx</li>
<li>[[Future API for External Practices]] — the primary-care-practice roadmap</li>
<li>[[Pharmacy Partnership Model]] — multi-pharmacy strategy</li>
<li>[[Pricing and Routing Strategy]] — blended margin and smart routing</li>
<li>[[Compliance and Audit Posture]] — regulatory and payor requirements</li>
</ul>
<h3>For operations</h3>
<ul>
<li>[[Admin UI Guide]] — updating pricing, adding pharmacies, managing users</li>
<li>[[Pharmacy Onboarding Checklist]] — from first contact to live Rx</li>
<li>[[Incident Response]] — what to do when something breaks</li>
<li>[[Monitoring and Alerts]] — what gets logged, what gets paged</li>
<li>[[Runbooks]] — common operational procedures</li>
</ul>
<hr>
<h2>Repository map</h2>
<p>The YourMD engineering org maintains two private repositories. Both are in the <code>ceoumg</code> GitHub organization and require SSO + 2FA.</p>

Repository | Scope | URL
-- | -- | --
yourmdRx | Full YourMD Telehealth EHR including YourmdRx e-prescribing, patient portal, therapy portal, doctor portal, admin tooling, intake system | github.com/ceoumg/yourmdRx (private)
yourmd.online | Commercial marketing site www.yourmd.online, AskUnitedMedical AI tools, public-facing content | github.com/ceoumg/yourmd.online (private)


<p>Access requests go through the CTO (currently Dr. Surapaneni). Contributors must complete HIPAA training and sign the BAA addendum before being added to the <code>yourmdRx</code> repo since it contains PHI-adjacent schemas and logic.</p>
<hr>
<h2>Who maintains this wiki</h2>
<p>Primary maintainer: <strong>Dr. Teja Surapaneni</strong> (CEO, CTO)
Contributors: Engineering agents, clinical leadership, contracted developers</p>
<p><strong>Style guide:</strong> short paragraphs, minimal formatting, code-first where appropriate, screenshots OK but keep image files under 500KB. Every page has a "Last updated" line at the bottom and a changelog for significant revisions.</p>
<p><strong>Page status conventions</strong> at the top of each page:</p>
<ul>
<li><code>STABLE</code> — current behavior, reviewed within 30 days</li>
<li><code>DRAFT</code> — in-progress, subject to change</li>
<li><code>DEPRECATED</code> — kept for historical reference, no longer current</li>
<li><code>PROPOSAL</code> — future work, not yet implemented</li>
</ul>
<hr>
<h2>Recent updates</h2>
<ul>
<li><strong>April 17, 2026</strong> — Initial wiki created during the pre-launch build phase</li>
<li><strong>April 17, 2026</strong> — Added multi-pharmacy architecture docs, EPCS compliance stance, routing engine design</li>
</ul>
<hr>
<p><em>Last updated: April 17, 2026</em></p></body></html><!--EndFragment-->
</body>
</html>