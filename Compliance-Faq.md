<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Compliance FAQ</h1>
<p><code>STABLE</code> · <em>Last updated: April 21, 2026</em></p>
<hr>
<blockquote>
<p><strong>This is a cross-reference summary.</strong> The authoritative version of this FAQ lives at <a href="https://telehealth.yourmd.online/trust/compliance-faq">telehealth.yourmd.online/trust/compliance-faq</a> and is maintained as part of YourMD's public transparency posture. Patients, investors, journalists, and regulators should refer to the authoritative version. This wiki page exists as a convenience cross-reference for engineering and product readers who want to understand what we say publicly about our compliance posture.</p>
</blockquote>
<hr>
<h2>About this FAQ</h2>
<p>YourMD Telehealth is a physician-led pre-launch direct-to-consumer healthcare practice. This FAQ describes the compliance architecture we have built and are implementing at launch. Where something is operational today, we say so. Where something will become operational at launch or shortly after, we say that too. Operational metrics (attestation counts, incident response history, audit results) will be added to the authoritative public version once we accumulate them — see <a href="https://telehealth.yourmd.online/trust/">Trust Center</a> for timing.</p>
<p>If you have a specific compliance question not answered here, email <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a>.</p>
<hr>
<h2>Questions</h2>
<ol>
<li><a href="https://claude.ai/new?incognito#1-who-operates-yourmd-telehealth">Who operates YourMD Telehealth?</a></li>
<li><a href="https://claude.ai/new?incognito#2-how-does-yourmd-train-its-providers">How does YourMD train its providers?</a></li>
<li><a href="https://claude.ai/new?incognito#3-how-does-yourmd-prevent-prescribing-errors">How does YourMD prevent prescribing errors?</a></li>
<li><a href="https://claude.ai/new?incognito#4-how-does-yourmd-handle-personal-health-information">How does YourMD handle personal health information?</a></li>
<li><a href="https://claude.ai/new?incognito#5-does-yourmd-prescribe-controlled-substances">Does YourMD prescribe controlled substances?</a></li>
<li><a href="https://claude.ai/new?incognito#6-what-happens-if-there-is-a-security-incident-or-breach">What happens if there is a security incident or breach?</a></li>
<li><a href="https://claude.ai/new?incognito#7-how-does-yourmd-keep-its-policies-current">How does YourMD keep its policies current?</a></li>
<li><a href="https://claude.ai/new?incognito#8-how-is-yourmd-different-from-larger-dtc-telehealth-platforms">How is YourMD different from larger DTC telehealth platforms?</a></li>
<li><a href="https://claude.ai/new?incognito#9-how-can-i-verify-what-is-on-this-page">How can I verify what is on this page?</a></li>
</ol>
<hr>
<h2>1. Who operates YourMD Telehealth?</h2>
<p>YourMD Telehealth is operated by two affiliated entities:</p>
<ul>
<li><strong>United Medical Group, PLLC</strong> (Nevada) is the professional medical group that employs clinicians and delivers all clinical care.</li>
<li><strong>YourMD Online, LLC</strong> (Nevada) is the technology company that operates the platform, software, and subscription infrastructure.</li>
</ul>
<p>All clinical care is delivered by <strong>Dr. Teja V. Surapaneni, MD, MS</strong>, a board-certified internal medicine physician (American Board of Internal Medicine) licensed in Nevada, Washington, Oregon, and Wisconsin. Dr. Surapaneni has practiced clinical telehealth for more than a decade and cared for more than 10,000 patients.</p>
<p>YourMD is currently a solo-physician practice. We do not represent ourselves as a multi-provider network. If and when additional clinicians join, their credentials will be published on our Provider page.</p>
<hr>
<h2>2. How does YourMD train its providers?</h2>
<p>Every YourMD provider completes an annual <strong>Provider Compliance Orientation</strong> before accessing patient records. The orientation covers six subject areas:</p>
<ul>
<li><strong>Prescribing policy</strong> — clinical evaluation standards, pharmacy-agnostic decision-making, when and how to decline a prescription</li>
<li><strong>Compounded medications and treatment categories</strong> — how compounded medications differ from FDA-approved drugs, what the platform offers, disclosure requirements</li>
<li><strong>HIPAA refresher</strong> — Privacy Rule, Security Rule, and Breach Notification Rule obligations (satisfies 45 CFR § 164.530(b))</li>
<li><strong>Data security practices</strong> — authentication, device security, data handling, workspace safety</li>
<li><strong>Incident response</strong> — what counts as an incident, how to report, the 2-hour reporting timeline, evidence preservation</li>
<li><strong>Controlled substances</strong> — why we don't prescribe any, how to decline patient requests professionally</li>
</ul>
<p>Each module ends with an individual acknowledgment. After all six, the provider signs a final attestation. The completion is timestamped, logged to our tamper-evident audit record, and stored on the provider's profile with a 12-month expiration.</p>
<p><strong>Enforcement.</strong> If a provider's annual attestation expires and is not renewed within a 30-day grace period, the provider's access to patient records is automatically restricted at next login until renewal is complete. The restriction applies at login, not during an active patient session.</p>
<p>When a material policy change occurs — for example, a regulatory update or a new treatment category — administrators can trigger a renewal across all active providers. Renewal is required to maintain access.</p>
<hr>
<h2>3. How does YourMD prevent prescribing errors?</h2>
<p>Several overlapping practices reduce prescribing risk:</p>
<ul>
<li><strong>Physician review of every prescription.</strong> No prescription is issued based on a static questionnaire alone. Every order follows individualized clinical evaluation documented in the patient chart.</li>
<li><strong>Pharmacy-agnostic decisions.</strong> Clinical decisions are made independently of pharmacy routing. No prescriber compensation is tied to pharmacy volume, pharmacy selection, or specific product selection.</li>
<li><strong>Treatment Acknowledgment gate.</strong> For compounded medications, our software requires patients to complete a detailed acknowledgment with per-risk checkboxes before any shipment. The software will not transmit a prescription until the acknowledgment is complete.</li>
<li><strong>Refill safety checkpoint.</strong> Before each refill, patients answer a short set of questions about new medications, new conditions, hospitalizations, pregnancy, and health changes. Any affirmative response triggers physician review before shipment.</li>
<li><strong>Technical controls blocking controlled substance prescriptions.</strong> Prescribing software refuses to issue prescriptions on DEA Schedules I–V, with each attempt logged for audit.</li>
<li><strong>Clinically grounded consent.</strong> Risk language for each medication is anchored to the current FDA-approved drug label of the underlying active ingredient, not drafted from marketing copy.</li>
</ul>
<hr>
<h2>4. How does YourMD handle personal health information?</h2>
<p>YourMD complies with the HIPAA Privacy Rule (45 CFR Part 164 Subpart E) and Security Rule (45 CFR Part 164 Subpart C). Specific practices include:</p>
<ul>
<li><strong>No third-party advertising trackers on authenticated pages.</strong> We do not run Meta, Google, TikTok, LinkedIn, or similar advertising or analytics pixels on any page where health information is handled.</li>
<li><strong>We do not sell or share health information for marketing.</strong> We do not receive payment from any party for patient data.</li>
<li><strong>Encryption at rest and in transit.</strong> Patient records are encrypted with multiple independent layers.</li>
<li><strong>Tamper-evident audit logging.</strong> Every access to a patient record is logged, and the audit log is sealed into a cryptographic chain that makes undetected modification of log entries infeasible.</li>
<li><strong>Minimum-necessary access with break-the-glass controls.</strong> Clinicians can only see records for patients with whom they have a treatment relationship, except via a documented break-the-glass request that writes to the audit chain.</li>
<li><strong>Business Associate Agreements with every vendor handling PHI.</strong> This includes our cloud infrastructure, payment processor, compounding pharmacies, and any other party that receives or processes protected health information on our behalf.</li>
</ul>
<p>Full details are in our <a href="https://telehealth.yourmd.online/interface/legal/privacy.php">Privacy Policy and HIPAA Notice of Privacy Practices</a> and <a href="https://telehealth.yourmd.online/interface/legal/security.php">Platform Security</a> page.</p>
<hr>
<h2>5. Does YourMD prescribe controlled substances?</h2>
<p><strong>No.</strong> YourMD does not prescribe controlled substances of any kind — including opioids, benzodiazepines, stimulants (such as Adderall), testosterone in any form, ketamine, or any other medication on DEA Schedules I–V.</p>
<p>This is an absolute policy enforced by independent technical controls in our prescribing software. Attempted prescriptions of controlled substances are blocked and logged as security events.</p>
<p>We made this choice for three reasons:</p>
<ul>
<li>Controlled substances require ongoing monitoring, prescription drug monitoring program (PDMP) queries, and often in-person evaluation that a small cash-pay telehealth practice cannot reliably deliver.</li>
<li>Recent federal enforcement actions against DTC telehealth companies have concentrated in the controlled-substance space. The risk profile of controlled-substance prescribing at our scale does not fit our model.</li>
<li>Patients who genuinely need controlled substances are better served by providers who specialize in those treatments and can provide the in-person oversight those medications warrant.</li>
</ul>
<p>If you need a controlled substance prescription, we will decline the request, document it, and help you find appropriate in-person or specialty care.</p>
<hr>
<h2>6. What happens if there is a security incident or breach?</h2>
<p>YourMD maintains a documented Incident Response Plan with dual accountability between a Security Officer (Dr. Teja Surapaneni, per 45 CFR § 164.308(a)(2)) and a Privacy Officer (Dipika Surapaneni, per 45 CFR § 164.530(a)).</p>
<p>The plan defines:</p>
<ul>
<li>Four severity tiers (P1 critical through P4 informational)</li>
<li>A 2-hour target for initial triage on P1 incidents</li>
<li>Evidence preservation procedures</li>
<li>A formal HIPAA breach risk assessment performed within 5 business days</li>
<li>State-specific breach notification timelines for the states where we operate (Nevada, Washington, Oregon, Wisconsin), in addition to the federal 60-day HIPAA notification window</li>
</ul>
<p>If an incident results in a breach of unsecured PHI, affected individuals will be notified directly, and the U.S. Department of Health and Human Services will be notified per HIPAA § 164.408. State regulators will be notified where state law requires it.</p>
<p>If you believe there has been an incident involving your information, contact our Privacy Officer at <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a>.</p>
<hr>
<h2>7. How does YourMD keep its policies current?</h2>
<p>Our compliance documents, informed consent materials, and clinical policies are reviewed on the following cadence:</p>
<ul>
<li><strong>Annual full review</strong> — all major policies are reviewed at least once per year</li>
<li><strong>Triggered review within 30 days</strong> of any of: new FDA guidance affecting our treatment categories, new state regulatory developments in our licensed states, a relevant enforcement action in the DTC telehealth industry, or a serious incident</li>
<li><strong>Material revisions trigger re-attestation</strong> from providers, with a 30-day window to complete</li>
</ul>
<p>Each consent document and policy is versioned. Every patient or provider signature records the exact version signed, via a cryptographic content hash, so that the specific version an individual agreed to is preserved even after the document is revised.</p>
<hr>
<h2>8. How is YourMD different from larger DTC telehealth platforms?</h2>
<p>We are deliberately smaller and more focused than the large publicly traded DTC telehealth platforms. Concrete differences:</p>
<ul>
<li><strong>Solo physician, not a network.</strong> One board-certified internal medicine physician, not a directory of interchangeable providers.</li>
<li><strong>Four states, not fifty.</strong> Nevada, Washington, Oregon, and Wisconsin. We practice only where our physician is personally licensed.</li>
<li><strong>Focused scope.</strong> We treat non-emergency conditions appropriate for telehealth delivery — weight management, sexual wellness, hair restoration, dermatology, longevity and preventive health, peptide therapy, and wellness injectables. We do not treat emergencies, complex chronic disease requiring hands-on examination, active psychiatric crises, or conditions requiring controlled substances.</li>
<li><strong>Cash-pay, no insurance.</strong> We do not accept insurance, Medicare, or Medicaid, and we do not bill any payer. Pricing is transparent on every treatment page.</li>
<li><strong>No volume-based prescribing incentives.</strong> No portion of physician compensation is tied to prescription volume, pharmacy selection, or product selection.</li>
</ul>
<p>This is the operational posture behind our compliance architecture. A smaller focused practice has different risks than a large multi-provider platform; we designed our policies for the risks we actually face.</p>
<hr>
<h2>9. How can I verify what is on this page?</h2>
<p>Independent verification sources:</p>
<ul>
<li><strong>Physician licensure.</strong> Dr. Surapaneni's active medical licenses can be verified through each state's medical board: <a href="https://medboard.nv.gov/">Nevada</a>, <a href="https://wmc.wa.gov/">Washington</a>, <a href="https://www.oregon.gov/omb/">Oregon</a>, <a href="https://dsps.wi.gov/">Wisconsin</a>.</li>
<li><strong>Board certification.</strong> American Board of Internal Medicine certification can be verified at <a href="https://www.certificationmatters.org/">certificationmatters.org</a>.</li>
<li><strong>Your medical record.</strong> Under HIPAA § 164.524, patients have the right to access their own records. Patients can download records from the patient portal at any time or email <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a>.</li>
<li><strong>Our legal documents.</strong> <a href="https://telehealth.yourmd.online/interface/legal/privacy.php">Privacy Policy</a>, <a href="https://telehealth.yourmd.online/interface/legal/terms.php">Terms of Service</a>, <a href="https://telehealth.yourmd.online/interface/legal/hipaa_security.php">HIPAA Notice</a>, <a href="https://telehealth.yourmd.online/interface/legal/security.php">Platform Security</a>, <a href="https://telehealth.yourmd.online/interface/legal/cookies.php">Cookies Disclosure</a>, <a href="https://telehealth.yourmd.online/interface/legal/referral-disclaimer.php">Referral Program Disclaimer</a>.</li>
<li><strong>HIPAA complaint channel.</strong> File a HIPAA complaint directly with the U.S. Department of Health and Human Services Office for Civil Rights at <a href="https://www.hhs.gov/hipaa/filing-a-complaint/index.html">hhs.gov/hipaa/filing-a-complaint</a>.</li>
<li><strong>Security concern reporting.</strong> Security vulnerabilities and concerns can be reported to <a href="mailto:security@yourmd.online">security@yourmd.online</a> with subject line <code>SECURITY</code>.</li>
</ul>
<p>If you have a specific concern about whether YourMD is meeting any commitment on this page, email <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a> and we will respond within two business days.</p>
<hr>
<h2>Contact</h2>

Purpose | Contact
-- | --
Privacy and compliance inquiries | privacy@yourmd.online
General support | support@yourmd.online
Security disclosures | security@yourmd.online
Partnership, licensing, press | admin@yourmd.online
Clinical phone | (702) 430-7801
Clinical office | 9205 W. Russell Rd, Bldg 3, Ste 240, Las Vegas, NV 89148


<hr>
<p><em>This page is a cross-reference summary. Updates to compliance posture are published first at the <a href="https://telehealth.yourmd.online/trust/compliance-faq">authoritative version</a> on telehealth.yourmd.online and then mirrored here. For the latest information, refer to the authoritative source.</em></p>
<p><em>Last updated: April 21, 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Compliance FAQ

`STABLE` · *Last updated: April 21, 2026*

---

> **This is a cross-reference summary.** The authoritative version of this FAQ lives at [[telehealth.yourmd.online/trust/compliance-faq](https://telehealth.yourmd.online/trust/compliance-faq)](https://telehealth.yourmd.online/trust/compliance-faq) and is maintained as part of YourMD's public transparency posture. Patients, investors, journalists, and regulators should refer to the authoritative version. This wiki page exists as a convenience cross-reference for engineering and product readers who want to understand what we say publicly about our compliance posture.

---

## About this FAQ

YourMD Telehealth is a physician-led pre-launch direct-to-consumer healthcare practice. This FAQ describes the compliance architecture we have built and are implementing at launch. Where something is operational today, we say so. Where something will become operational at launch or shortly after, we say that too. Operational metrics (attestation counts, incident response history, audit results) will be added to the authoritative public version once we accumulate them — see [[Trust Center](https://telehealth.yourmd.online/trust/)](https://telehealth.yourmd.online/trust/) for timing.

If you have a specific compliance question not answered here, email [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online).

---

## Questions

1. [[Who operates YourMD Telehealth?](https://claude.ai/new?incognito#1-who-operates-yourmd-telehealth)](#1-who-operates-yourmd-telehealth)
2. [[How does YourMD train its providers?](https://claude.ai/new?incognito#2-how-does-yourmd-train-its-providers)](#2-how-does-yourmd-train-its-providers)
3. [[How does YourMD prevent prescribing errors?](https://claude.ai/new?incognito#3-how-does-yourmd-prevent-prescribing-errors)](#3-how-does-yourmd-prevent-prescribing-errors)
4. [[How does YourMD handle personal health information?](https://claude.ai/new?incognito#4-how-does-yourmd-handle-personal-health-information)](#4-how-does-yourmd-handle-personal-health-information)
5. [[Does YourMD prescribe controlled substances?](https://claude.ai/new?incognito#5-does-yourmd-prescribe-controlled-substances)](#5-does-yourmd-prescribe-controlled-substances)
6. [[What happens if there is a security incident or breach?](https://claude.ai/new?incognito#6-what-happens-if-there-is-a-security-incident-or-breach)](#6-what-happens-if-there-is-a-security-incident-or-breach)
7. [[How does YourMD keep its policies current?](https://claude.ai/new?incognito#7-how-does-yourmd-keep-its-policies-current)](#7-how-does-yourmd-keep-its-policies-current)
8. [[How is YourMD different from larger DTC telehealth platforms?](https://claude.ai/new?incognito#8-how-is-yourmd-different-from-larger-dtc-telehealth-platforms)](#8-how-is-yourmd-different-from-larger-dtc-telehealth-platforms)
9. [[How can I verify what is on this page?](https://claude.ai/new?incognito#9-how-can-i-verify-what-is-on-this-page)](#9-how-can-i-verify-what-is-on-this-page)

---

## 1. Who operates YourMD Telehealth?

YourMD Telehealth is operated by two affiliated entities:

- **United Medical Group, PLLC** (Nevada) is the professional medical group that employs clinicians and delivers all clinical care.
- **YourMD Online, LLC** (Nevada) is the technology company that operates the platform, software, and subscription infrastructure.

All clinical care is delivered by **Dr. Teja V. Surapaneni, MD, MS**, a board-certified internal medicine physician (American Board of Internal Medicine) licensed in Nevada, Washington, Oregon, and Wisconsin. Dr. Surapaneni has practiced clinical telehealth for more than a decade and cared for more than 10,000 patients.

YourMD is currently a solo-physician practice. We do not represent ourselves as a multi-provider network. If and when additional clinicians join, their credentials will be published on our Provider page.

---

## 2. How does YourMD train its providers?

Every YourMD provider completes an annual **Provider Compliance Orientation** before accessing patient records. The orientation covers six subject areas:

- **Prescribing policy** — clinical evaluation standards, pharmacy-agnostic decision-making, when and how to decline a prescription
- **Compounded medications and treatment categories** — how compounded medications differ from FDA-approved drugs, what the platform offers, disclosure requirements
- **HIPAA refresher** — Privacy Rule, Security Rule, and Breach Notification Rule obligations (satisfies 45 CFR § 164.530(b))
- **Data security practices** — authentication, device security, data handling, workspace safety
- **Incident response** — what counts as an incident, how to report, the 2-hour reporting timeline, evidence preservation
- **Controlled substances** — why we don't prescribe any, how to decline patient requests professionally

Each module ends with an individual acknowledgment. After all six, the provider signs a final attestation. The completion is timestamped, logged to our tamper-evident audit record, and stored on the provider's profile with a 12-month expiration.

**Enforcement.** If a provider's annual attestation expires and is not renewed within a 30-day grace period, the provider's access to patient records is automatically restricted at next login until renewal is complete. The restriction applies at login, not during an active patient session.

When a material policy change occurs — for example, a regulatory update or a new treatment category — administrators can trigger a renewal across all active providers. Renewal is required to maintain access.

---

## 3. How does YourMD prevent prescribing errors?

Several overlapping practices reduce prescribing risk:

- **Physician review of every prescription.** No prescription is issued based on a static questionnaire alone. Every order follows individualized clinical evaluation documented in the patient chart.
- **Pharmacy-agnostic decisions.** Clinical decisions are made independently of pharmacy routing. No prescriber compensation is tied to pharmacy volume, pharmacy selection, or specific product selection.
- **Treatment Acknowledgment gate.** For compounded medications, our software requires patients to complete a detailed acknowledgment with per-risk checkboxes before any shipment. The software will not transmit a prescription until the acknowledgment is complete.
- **Refill safety checkpoint.** Before each refill, patients answer a short set of questions about new medications, new conditions, hospitalizations, pregnancy, and health changes. Any affirmative response triggers physician review before shipment.
- **Technical controls blocking controlled substance prescriptions.** Prescribing software refuses to issue prescriptions on DEA Schedules I–V, with each attempt logged for audit.
- **Clinically grounded consent.** Risk language for each medication is anchored to the current FDA-approved drug label of the underlying active ingredient, not drafted from marketing copy.

---

## 4. How does YourMD handle personal health information?

YourMD complies with the HIPAA Privacy Rule (45 CFR Part 164 Subpart E) and Security Rule (45 CFR Part 164 Subpart C). Specific practices include:

- **No third-party advertising trackers on authenticated pages.** We do not run Meta, Google, TikTok, LinkedIn, or similar advertising or analytics pixels on any page where health information is handled.
- **We do not sell or share health information for marketing.** We do not receive payment from any party for patient data.
- **Encryption at rest and in transit.** Patient records are encrypted with multiple independent layers.
- **Tamper-evident audit logging.** Every access to a patient record is logged, and the audit log is sealed into a cryptographic chain that makes undetected modification of log entries infeasible.
- **Minimum-necessary access with break-the-glass controls.** Clinicians can only see records for patients with whom they have a treatment relationship, except via a documented break-the-glass request that writes to the audit chain.
- **Business Associate Agreements with every vendor handling PHI.** This includes our cloud infrastructure, payment processor, compounding pharmacies, and any other party that receives or processes protected health information on our behalf.

Full details are in our [[Privacy Policy and HIPAA Notice of Privacy Practices](https://telehealth.yourmd.online/interface/legal/privacy.php)](https://telehealth.yourmd.online/interface/legal/privacy.php) and [[Platform Security](https://telehealth.yourmd.online/interface/legal/security.php)](https://telehealth.yourmd.online/interface/legal/security.php) page.

---

## 5. Does YourMD prescribe controlled substances?

**No.** YourMD does not prescribe controlled substances of any kind — including opioids, benzodiazepines, stimulants (such as Adderall), testosterone in any form, ketamine, or any other medication on DEA Schedules I–V.

This is an absolute policy enforced by independent technical controls in our prescribing software. Attempted prescriptions of controlled substances are blocked and logged as security events.

We made this choice for three reasons:

- Controlled substances require ongoing monitoring, prescription drug monitoring program (PDMP) queries, and often in-person evaluation that a small cash-pay telehealth practice cannot reliably deliver.
- Recent federal enforcement actions against DTC telehealth companies have concentrated in the controlled-substance space. The risk profile of controlled-substance prescribing at our scale does not fit our model.
- Patients who genuinely need controlled substances are better served by providers who specialize in those treatments and can provide the in-person oversight those medications warrant.

If you need a controlled substance prescription, we will decline the request, document it, and help you find appropriate in-person or specialty care.

---

## 6. What happens if there is a security incident or breach?

YourMD maintains a documented Incident Response Plan with dual accountability between a Security Officer (Dr. Teja Surapaneni, per 45 CFR § 164.308(a)(2)) and a Privacy Officer (Dipika Surapaneni, per 45 CFR § 164.530(a)).

The plan defines:

- Four severity tiers (P1 critical through P4 informational)
- A 2-hour target for initial triage on P1 incidents
- Evidence preservation procedures
- A formal HIPAA breach risk assessment performed within 5 business days
- State-specific breach notification timelines for the states where we operate (Nevada, Washington, Oregon, Wisconsin), in addition to the federal 60-day HIPAA notification window

If an incident results in a breach of unsecured PHI, affected individuals will be notified directly, and the U.S. Department of Health and Human Services will be notified per HIPAA § 164.408. State regulators will be notified where state law requires it.

If you believe there has been an incident involving your information, contact our Privacy Officer at [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online).

---

## 7. How does YourMD keep its policies current?

Our compliance documents, informed consent materials, and clinical policies are reviewed on the following cadence:

- **Annual full review** — all major policies are reviewed at least once per year
- **Triggered review within 30 days** of any of: new FDA guidance affecting our treatment categories, new state regulatory developments in our licensed states, a relevant enforcement action in the DTC telehealth industry, or a serious incident
- **Material revisions trigger re-attestation** from providers, with a 30-day window to complete

Each consent document and policy is versioned. Every patient or provider signature records the exact version signed, via a cryptographic content hash, so that the specific version an individual agreed to is preserved even after the document is revised.

---

## 8. How is YourMD different from larger DTC telehealth platforms?

We are deliberately smaller and more focused than the large publicly traded DTC telehealth platforms. Concrete differences:

- **Solo physician, not a network.** One board-certified internal medicine physician, not a directory of interchangeable providers.
- **Four states, not fifty.** Nevada, Washington, Oregon, and Wisconsin. We practice only where our physician is personally licensed.
- **Focused scope.** We treat non-emergency conditions appropriate for telehealth delivery — weight management, sexual wellness, hair restoration, dermatology, longevity and preventive health, peptide therapy, and wellness injectables. We do not treat emergencies, complex chronic disease requiring hands-on examination, active psychiatric crises, or conditions requiring controlled substances.
- **Cash-pay, no insurance.** We do not accept insurance, Medicare, or Medicaid, and we do not bill any payer. Pricing is transparent on every treatment page.
- **No volume-based prescribing incentives.** No portion of physician compensation is tied to prescription volume, pharmacy selection, or product selection.

This is the operational posture behind our compliance architecture. A smaller focused practice has different risks than a large multi-provider platform; we designed our policies for the risks we actually face.

---

## 9. How can I verify what is on this page?

Independent verification sources:

- **Physician licensure.** Dr. Surapaneni's active medical licenses can be verified through each state's medical board: [[Nevada](https://medboard.nv.gov/)](https://medboard.nv.gov), [[Washington](https://wmc.wa.gov/)](https://wmc.wa.gov), [[Oregon](https://www.oregon.gov/omb/)](https://www.oregon.gov/omb/), [[Wisconsin](https://dsps.wi.gov/)](https://dsps.wi.gov).
- **Board certification.** American Board of Internal Medicine certification can be verified at [[certificationmatters.org](https://www.certificationmatters.org/)](https://www.certificationmatters.org).
- **Your medical record.** Under HIPAA § 164.524, patients have the right to access their own records. Patients can download records from the patient portal at any time or email [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online).
- **Our legal documents.** [[Privacy Policy](https://telehealth.yourmd.online/interface/legal/privacy.php)](https://telehealth.yourmd.online/interface/legal/privacy.php), [[Terms of Service](https://telehealth.yourmd.online/interface/legal/terms.php)](https://telehealth.yourmd.online/interface/legal/terms.php), [[HIPAA Notice](https://telehealth.yourmd.online/interface/legal/hipaa_security.php)](https://telehealth.yourmd.online/interface/legal/hipaa_security.php), [[Platform Security](https://telehealth.yourmd.online/interface/legal/security.php)](https://telehealth.yourmd.online/interface/legal/security.php), [[Cookies Disclosure](https://telehealth.yourmd.online/interface/legal/cookies.php)](https://telehealth.yourmd.online/interface/legal/cookies.php), [[Referral Program Disclaimer](https://telehealth.yourmd.online/interface/legal/referral-disclaimer.php)](https://telehealth.yourmd.online/interface/legal/referral-disclaimer.php).
- **HIPAA complaint channel.** File a HIPAA complaint directly with the U.S. Department of Health and Human Services Office for Civil Rights at [[hhs.gov/hipaa/filing-a-complaint](https://www.hhs.gov/hipaa/filing-a-complaint/index.html)](https://www.hhs.gov/hipaa/filing-a-complaint/index.html).
- **Security concern reporting.** Security vulnerabilities and concerns can be reported to [[security@yourmd.online](mailto:security@yourmd.online)](mailto:security@yourmd.online) with subject line `SECURITY`.

If you have a specific concern about whether YourMD is meeting any commitment on this page, email [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online) and we will respond within two business days.

---

## Contact

| Purpose | Contact |
| --- | --- |
| Privacy and compliance inquiries | [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online) |
| General support | [[support@yourmd.online](mailto:support@yourmd.online)](mailto:support@yourmd.online) |
| Security disclosures | [[security@yourmd.online](mailto:security@yourmd.online)](mailto:security@yourmd.online) |
| Partnership, licensing, press | [[admin@yourmd.online](mailto:admin@yourmd.online)](mailto:admin@yourmd.online) |
| Clinical phone | (702) 430-7801 |
| Clinical office | 9205 W. Russell Rd, Bldg 3, Ste 240, Las Vegas, NV 89148 |

---

*This page is a cross-reference summary. Updates to compliance posture are published first at the [[authoritative version](https://telehealth.yourmd.online/trust/compliance-faq)](https://telehealth.yourmd.online/trust/compliance-faq) on telehealth.yourmd.online and then mirrored here. For the latest information, refer to the authoritative source.*

*Last updated: April 21, 2026*<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Compliance FAQ</h1>
<p><code>STABLE</code> · <em>Last updated: April 21, 2026</em></p>
<hr>
<blockquote>
<p><strong>This is a cross-reference summary.</strong> The authoritative version of this FAQ lives at <a href="https://telehealth.yourmd.online/trust/compliance-faq">telehealth.yourmd.online/trust/compliance-faq</a> and is maintained as part of YourMD's public transparency posture. Patients, investors, journalists, and regulators should refer to the authoritative version. This wiki page exists as a convenience cross-reference for engineering and product readers who want to understand what we say publicly about our compliance posture.</p>
</blockquote>
<hr>
<h2>About this FAQ</h2>
<p>YourMD Telehealth is a physician-led pre-launch direct-to-consumer healthcare practice. This FAQ describes the compliance architecture we have built and are implementing at launch. Where something is operational today, we say so. Where something will become operational at launch or shortly after, we say that too. Operational metrics (attestation counts, incident response history, audit results) will be added to the authoritative public version once we accumulate them — see <a href="https://telehealth.yourmd.online/trust/">Trust Center</a> for timing.</p>
<p>If you have a specific compliance question not answered here, email <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a>.</p>
<hr>
<h2>Questions</h2>
<ol>
<li><a href="https://claude.ai/new?incognito#1-who-operates-yourmd-telehealth">Who operates YourMD Telehealth?</a></li>
<li><a href="https://claude.ai/new?incognito#2-how-does-yourmd-train-its-providers">How does YourMD train its providers?</a></li>
<li><a href="https://claude.ai/new?incognito#3-how-does-yourmd-prevent-prescribing-errors">How does YourMD prevent prescribing errors?</a></li>
<li><a href="https://claude.ai/new?incognito#4-how-does-yourmd-handle-personal-health-information">How does YourMD handle personal health information?</a></li>
<li><a href="https://claude.ai/new?incognito#5-does-yourmd-prescribe-controlled-substances">Does YourMD prescribe controlled substances?</a></li>
<li><a href="https://claude.ai/new?incognito#6-what-happens-if-there-is-a-security-incident-or-breach">What happens if there is a security incident or breach?</a></li>
<li><a href="https://claude.ai/new?incognito#7-how-does-yourmd-keep-its-policies-current">How does YourMD keep its policies current?</a></li>
<li><a href="https://claude.ai/new?incognito#8-how-is-yourmd-different-from-larger-dtc-telehealth-platforms">How is YourMD different from larger DTC telehealth platforms?</a></li>
<li><a href="https://claude.ai/new?incognito#9-how-can-i-verify-what-is-on-this-page">How can I verify what is on this page?</a></li>
</ol>
<hr>
<h2>1. Who operates YourMD Telehealth?</h2>
<p>YourMD Telehealth is operated by two affiliated entities:</p>
<ul>
<li><strong>United Medical Group, PLLC</strong> (Nevada) is the professional medical group that employs clinicians and delivers all clinical care.</li>
<li><strong>YourMD Online, LLC</strong> (Nevada) is the technology company that operates the platform, software, and subscription infrastructure.</li>
</ul>
<p>All clinical care is delivered by <strong>Dr. Teja V. Surapaneni, MD, MS</strong>, a board-certified internal medicine physician (American Board of Internal Medicine) licensed in Nevada, Washington, Oregon, and Wisconsin. Dr. Surapaneni has practiced clinical telehealth for more than a decade and cared for more than 10,000 patients.</p>
<p>YourMD is currently a solo-physician practice. We do not represent ourselves as a multi-provider network. If and when additional clinicians join, their credentials will be published on our Provider page.</p>
<hr>
<h2>2. How does YourMD train its providers?</h2>
<p>Every YourMD provider completes an annual <strong>Provider Compliance Orientation</strong> before accessing patient records. The orientation covers six subject areas:</p>
<ul>
<li><strong>Prescribing policy</strong> — clinical evaluation standards, pharmacy-agnostic decision-making, when and how to decline a prescription</li>
<li><strong>Compounded medications and treatment categories</strong> — how compounded medications differ from FDA-approved drugs, what the platform offers, disclosure requirements</li>
<li><strong>HIPAA refresher</strong> — Privacy Rule, Security Rule, and Breach Notification Rule obligations (satisfies 45 CFR § 164.530(b))</li>
<li><strong>Data security practices</strong> — authentication, device security, data handling, workspace safety</li>
<li><strong>Incident response</strong> — what counts as an incident, how to report, the 2-hour reporting timeline, evidence preservation</li>
<li><strong>Controlled substances</strong> — why we don't prescribe any, how to decline patient requests professionally</li>
</ul>
<p>Each module ends with an individual acknowledgment. After all six, the provider signs a final attestation. The completion is timestamped, logged to our tamper-evident audit record, and stored on the provider's profile with a 12-month expiration.</p>
<p><strong>Enforcement.</strong> If a provider's annual attestation expires and is not renewed within a 30-day grace period, the provider's access to patient records is automatically restricted at next login until renewal is complete. The restriction applies at login, not during an active patient session.</p>
<p>When a material policy change occurs — for example, a regulatory update or a new treatment category — administrators can trigger a renewal across all active providers. Renewal is required to maintain access.</p>
<hr>
<h2>3. How does YourMD prevent prescribing errors?</h2>
<p>Several overlapping practices reduce prescribing risk:</p>
<ul>
<li><strong>Physician review of every prescription.</strong> No prescription is issued based on a static questionnaire alone. Every order follows individualized clinical evaluation documented in the patient chart.</li>
<li><strong>Pharmacy-agnostic decisions.</strong> Clinical decisions are made independently of pharmacy routing. No prescriber compensation is tied to pharmacy volume, pharmacy selection, or specific product selection.</li>
<li><strong>Treatment Acknowledgment gate.</strong> For compounded medications, our software requires patients to complete a detailed acknowledgment with per-risk checkboxes before any shipment. The software will not transmit a prescription until the acknowledgment is complete.</li>
<li><strong>Refill safety checkpoint.</strong> Before each refill, patients answer a short set of questions about new medications, new conditions, hospitalizations, pregnancy, and health changes. Any affirmative response triggers physician review before shipment.</li>
<li><strong>Technical controls blocking controlled substance prescriptions.</strong> Prescribing software refuses to issue prescriptions on DEA Schedules I–V, with each attempt logged for audit.</li>
<li><strong>Clinically grounded consent.</strong> Risk language for each medication is anchored to the current FDA-approved drug label of the underlying active ingredient, not drafted from marketing copy.</li>
</ul>
<hr>
<h2>4. How does YourMD handle personal health information?</h2>
<p>YourMD complies with the HIPAA Privacy Rule (45 CFR Part 164 Subpart E) and Security Rule (45 CFR Part 164 Subpart C). Specific practices include:</p>
<ul>
<li><strong>No third-party advertising trackers on authenticated pages.</strong> We do not run Meta, Google, TikTok, LinkedIn, or similar advertising or analytics pixels on any page where health information is handled.</li>
<li><strong>We do not sell or share health information for marketing.</strong> We do not receive payment from any party for patient data.</li>
<li><strong>Encryption at rest and in transit.</strong> Patient records are encrypted with multiple independent layers.</li>
<li><strong>Tamper-evident audit logging.</strong> Every access to a patient record is logged, and the audit log is sealed into a cryptographic chain that makes undetected modification of log entries infeasible.</li>
<li><strong>Minimum-necessary access with break-the-glass controls.</strong> Clinicians can only see records for patients with whom they have a treatment relationship, except via a documented break-the-glass request that writes to the audit chain.</li>
<li><strong>Business Associate Agreements with every vendor handling PHI.</strong> This includes our cloud infrastructure, payment processor, compounding pharmacies, and any other party that receives or processes protected health information on our behalf.</li>
</ul>
<p>Full details are in our <a href="https://telehealth.yourmd.online/interface/legal/privacy.php">Privacy Policy and HIPAA Notice of Privacy Practices</a> and <a href="https://telehealth.yourmd.online/interface/legal/security.php">Platform Security</a> page.</p>
<hr>
<h2>5. Does YourMD prescribe controlled substances?</h2>
<p><strong>No.</strong> YourMD does not prescribe controlled substances of any kind — including opioids, benzodiazepines, stimulants (such as Adderall), testosterone in any form, ketamine, or any other medication on DEA Schedules I–V.</p>
<p>This is an absolute policy enforced by independent technical controls in our prescribing software. Attempted prescriptions of controlled substances are blocked and logged as security events.</p>
<p>We made this choice for three reasons:</p>
<ul>
<li>Controlled substances require ongoing monitoring, prescription drug monitoring program (PDMP) queries, and often in-person evaluation that a small cash-pay telehealth practice cannot reliably deliver.</li>
<li>Recent federal enforcement actions against DTC telehealth companies have concentrated in the controlled-substance space. The risk profile of controlled-substance prescribing at our scale does not fit our model.</li>
<li>Patients who genuinely need controlled substances are better served by providers who specialize in those treatments and can provide the in-person oversight those medications warrant.</li>
</ul>
<p>If you need a controlled substance prescription, we will decline the request, document it, and help you find appropriate in-person or specialty care.</p>
<hr>
<h2>6. What happens if there is a security incident or breach?</h2>
<p>YourMD maintains a documented Incident Response Plan with dual accountability between a Security Officer (Dr. Teja Surapaneni, per 45 CFR § 164.308(a)(2)) and a Privacy Officer (Dipika Surapaneni, per 45 CFR § 164.530(a)).</p>
<p>The plan defines:</p>
<ul>
<li>Four severity tiers (P1 critical through P4 informational)</li>
<li>A 2-hour target for initial triage on P1 incidents</li>
<li>Evidence preservation procedures</li>
<li>A formal HIPAA breach risk assessment performed within 5 business days</li>
<li>State-specific breach notification timelines for the states where we operate (Nevada, Washington, Oregon, Wisconsin), in addition to the federal 60-day HIPAA notification window</li>
</ul>
<p>If an incident results in a breach of unsecured PHI, affected individuals will be notified directly, and the U.S. Department of Health and Human Services will be notified per HIPAA § 164.408. State regulators will be notified where state law requires it.</p>
<p>If you believe there has been an incident involving your information, contact our Privacy Officer at <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a>.</p>
<hr>
<h2>7. How does YourMD keep its policies current?</h2>
<p>Our compliance documents, informed consent materials, and clinical policies are reviewed on the following cadence:</p>
<ul>
<li><strong>Annual full review</strong> — all major policies are reviewed at least once per year</li>
<li><strong>Triggered review within 30 days</strong> of any of: new FDA guidance affecting our treatment categories, new state regulatory developments in our licensed states, a relevant enforcement action in the DTC telehealth industry, or a serious incident</li>
<li><strong>Material revisions trigger re-attestation</strong> from providers, with a 30-day window to complete</li>
</ul>
<p>Each consent document and policy is versioned. Every patient or provider signature records the exact version signed, via a cryptographic content hash, so that the specific version an individual agreed to is preserved even after the document is revised.</p>
<hr>
<h2>8. How is YourMD different from larger DTC telehealth platforms?</h2>
<p>We are deliberately smaller and more focused than the large publicly traded DTC telehealth platforms. Concrete differences:</p>
<ul>
<li><strong>Solo physician, not a network.</strong> One board-certified internal medicine physician, not a directory of interchangeable providers.</li>
<li><strong>Four states, not fifty.</strong> Nevada, Washington, Oregon, and Wisconsin. We practice only where our physician is personally licensed.</li>
<li><strong>Focused scope.</strong> We treat non-emergency conditions appropriate for telehealth delivery — weight management, sexual wellness, hair restoration, dermatology, longevity and preventive health, peptide therapy, and wellness injectables. We do not treat emergencies, complex chronic disease requiring hands-on examination, active psychiatric crises, or conditions requiring controlled substances.</li>
<li><strong>Cash-pay, no insurance.</strong> We do not accept insurance, Medicare, or Medicaid, and we do not bill any payer. Pricing is transparent on every treatment page.</li>
<li><strong>No volume-based prescribing incentives.</strong> No portion of physician compensation is tied to prescription volume, pharmacy selection, or product selection.</li>
</ul>
<p>This is the operational posture behind our compliance architecture. A smaller focused practice has different risks than a large multi-provider platform; we designed our policies for the risks we actually face.</p>
<hr>
<h2>9. How can I verify what is on this page?</h2>
<p>Independent verification sources:</p>
<ul>
<li><strong>Physician licensure.</strong> Dr. Surapaneni's active medical licenses can be verified through each state's medical board: <a href="https://medboard.nv.gov/">Nevada</a>, <a href="https://wmc.wa.gov/">Washington</a>, <a href="https://www.oregon.gov/omb/">Oregon</a>, <a href="https://dsps.wi.gov/">Wisconsin</a>.</li>
<li><strong>Board certification.</strong> American Board of Internal Medicine certification can be verified at <a href="https://www.certificationmatters.org/">certificationmatters.org</a>.</li>
<li><strong>Your medical record.</strong> Under HIPAA § 164.524, patients have the right to access their own records. Patients can download records from the patient portal at any time or email <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a>.</li>
<li><strong>Our legal documents.</strong> <a href="https://telehealth.yourmd.online/interface/legal/privacy.php">Privacy Policy</a>, <a href="https://telehealth.yourmd.online/interface/legal/terms.php">Terms of Service</a>, <a href="https://telehealth.yourmd.online/interface/legal/hipaa_security.php">HIPAA Notice</a>, <a href="https://telehealth.yourmd.online/interface/legal/security.php">Platform Security</a>, <a href="https://telehealth.yourmd.online/interface/legal/cookies.php">Cookies Disclosure</a>, <a href="https://telehealth.yourmd.online/interface/legal/referral-disclaimer.php">Referral Program Disclaimer</a>.</li>
<li><strong>HIPAA complaint channel.</strong> File a HIPAA complaint directly with the U.S. Department of Health and Human Services Office for Civil Rights at <a href="https://www.hhs.gov/hipaa/filing-a-complaint/index.html">hhs.gov/hipaa/filing-a-complaint</a>.</li>
<li><strong>Security concern reporting.</strong> Security vulnerabilities and concerns can be reported to <a href="mailto:security@yourmd.online">security@yourmd.online</a> with subject line <code>SECURITY</code>.</li>
</ul>
<p>If you have a specific concern about whether YourMD is meeting any commitment on this page, email <a href="mailto:privacy@yourmd.online">privacy@yourmd.online</a> and we will respond within two business days.</p>
<hr>
<h2>Contact</h2>

Purpose | Contact
-- | --
Privacy and compliance inquiries | privacy@yourmd.online
General support | support@yourmd.online
Security disclosures | security@yourmd.online
Partnership, licensing, press | admin@yourmd.online
Clinical phone | (702) 430-7801
Clinical office | 9205 W. Russell Rd, Bldg 3, Ste 240, Las Vegas, NV 89148


<hr>
<p><em>This page is a cross-reference summary. Updates to compliance posture are published first at the <a href="https://telehealth.yourmd.online/trust/compliance-faq">authoritative version</a> on telehealth.yourmd.online and then mirrored here. For the latest information, refer to the authoritative source.</em></p>
<p><em>Last updated: April 21, 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Compliance FAQ

`STABLE` · *Last updated: April 21, 2026*

---

> **This is a cross-reference summary.** The authoritative version of this FAQ lives at [[telehealth.yourmd.online/trust/compliance-faq](https://telehealth.yourmd.online/trust/compliance-faq)](https://telehealth.yourmd.online/trust/compliance-faq) and is maintained as part of YourMD's public transparency posture. Patients, investors, journalists, and regulators should refer to the authoritative version. This wiki page exists as a convenience cross-reference for engineering and product readers who want to understand what we say publicly about our compliance posture.

---

## About this FAQ

YourMD Telehealth is a physician-led pre-launch direct-to-consumer healthcare practice. This FAQ describes the compliance architecture we have built and are implementing at launch. Where something is operational today, we say so. Where something will become operational at launch or shortly after, we say that too. Operational metrics (attestation counts, incident response history, audit results) will be added to the authoritative public version once we accumulate them — see [[Trust Center](https://telehealth.yourmd.online/trust/)](https://telehealth.yourmd.online/trust/) for timing.

If you have a specific compliance question not answered here, email [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online).

---

## Questions

1. [[Who operates YourMD Telehealth?](https://claude.ai/new?incognito#1-who-operates-yourmd-telehealth)](#1-who-operates-yourmd-telehealth)
2. [[How does YourMD train its providers?](https://claude.ai/new?incognito#2-how-does-yourmd-train-its-providers)](#2-how-does-yourmd-train-its-providers)
3. [[How does YourMD prevent prescribing errors?](https://claude.ai/new?incognito#3-how-does-yourmd-prevent-prescribing-errors)](#3-how-does-yourmd-prevent-prescribing-errors)
4. [[How does YourMD handle personal health information?](https://claude.ai/new?incognito#4-how-does-yourmd-handle-personal-health-information)](#4-how-does-yourmd-handle-personal-health-information)
5. [[Does YourMD prescribe controlled substances?](https://claude.ai/new?incognito#5-does-yourmd-prescribe-controlled-substances)](#5-does-yourmd-prescribe-controlled-substances)
6. [[What happens if there is a security incident or breach?](https://claude.ai/new?incognito#6-what-happens-if-there-is-a-security-incident-or-breach)](#6-what-happens-if-there-is-a-security-incident-or-breach)
7. [[How does YourMD keep its policies current?](https://claude.ai/new?incognito#7-how-does-yourmd-keep-its-policies-current)](#7-how-does-yourmd-keep-its-policies-current)
8. [[How is YourMD different from larger DTC telehealth platforms?](https://claude.ai/new?incognito#8-how-is-yourmd-different-from-larger-dtc-telehealth-platforms)](#8-how-is-yourmd-different-from-larger-dtc-telehealth-platforms)
9. [[How can I verify what is on this page?](https://claude.ai/new?incognito#9-how-can-i-verify-what-is-on-this-page)](#9-how-can-i-verify-what-is-on-this-page)

---

## 1. Who operates YourMD Telehealth?

YourMD Telehealth is operated by two affiliated entities:

- **United Medical Group, PLLC** (Nevada) is the professional medical group that employs clinicians and delivers all clinical care.
- **YourMD Online, LLC** (Nevada) is the technology company that operates the platform, software, and subscription infrastructure.

All clinical care is delivered by **Dr. Teja V. Surapaneni, MD, MS**, a board-certified internal medicine physician (American Board of Internal Medicine) licensed in Nevada, Washington, Oregon, and Wisconsin. Dr. Surapaneni has practiced clinical telehealth for more than a decade and cared for more than 10,000 patients.

YourMD is currently a solo-physician practice. We do not represent ourselves as a multi-provider network. If and when additional clinicians join, their credentials will be published on our Provider page.

---

## 2. How does YourMD train its providers?

Every YourMD provider completes an annual **Provider Compliance Orientation** before accessing patient records. The orientation covers six subject areas:

- **Prescribing policy** — clinical evaluation standards, pharmacy-agnostic decision-making, when and how to decline a prescription
- **Compounded medications and treatment categories** — how compounded medications differ from FDA-approved drugs, what the platform offers, disclosure requirements
- **HIPAA refresher** — Privacy Rule, Security Rule, and Breach Notification Rule obligations (satisfies 45 CFR § 164.530(b))
- **Data security practices** — authentication, device security, data handling, workspace safety
- **Incident response** — what counts as an incident, how to report, the 2-hour reporting timeline, evidence preservation
- **Controlled substances** — why we don't prescribe any, how to decline patient requests professionally

Each module ends with an individual acknowledgment. After all six, the provider signs a final attestation. The completion is timestamped, logged to our tamper-evident audit record, and stored on the provider's profile with a 12-month expiration.

**Enforcement.** If a provider's annual attestation expires and is not renewed within a 30-day grace period, the provider's access to patient records is automatically restricted at next login until renewal is complete. The restriction applies at login, not during an active patient session.

When a material policy change occurs — for example, a regulatory update or a new treatment category — administrators can trigger a renewal across all active providers. Renewal is required to maintain access.

---

## 3. How does YourMD prevent prescribing errors?

Several overlapping practices reduce prescribing risk:

- **Physician review of every prescription.** No prescription is issued based on a static questionnaire alone. Every order follows individualized clinical evaluation documented in the patient chart.
- **Pharmacy-agnostic decisions.** Clinical decisions are made independently of pharmacy routing. No prescriber compensation is tied to pharmacy volume, pharmacy selection, or specific product selection.
- **Treatment Acknowledgment gate.** For compounded medications, our software requires patients to complete a detailed acknowledgment with per-risk checkboxes before any shipment. The software will not transmit a prescription until the acknowledgment is complete.
- **Refill safety checkpoint.** Before each refill, patients answer a short set of questions about new medications, new conditions, hospitalizations, pregnancy, and health changes. Any affirmative response triggers physician review before shipment.
- **Technical controls blocking controlled substance prescriptions.** Prescribing software refuses to issue prescriptions on DEA Schedules I–V, with each attempt logged for audit.
- **Clinically grounded consent.** Risk language for each medication is anchored to the current FDA-approved drug label of the underlying active ingredient, not drafted from marketing copy.

---

## 4. How does YourMD handle personal health information?

YourMD complies with the HIPAA Privacy Rule (45 CFR Part 164 Subpart E) and Security Rule (45 CFR Part 164 Subpart C). Specific practices include:

- **No third-party advertising trackers on authenticated pages.** We do not run Meta, Google, TikTok, LinkedIn, or similar advertising or analytics pixels on any page where health information is handled.
- **We do not sell or share health information for marketing.** We do not receive payment from any party for patient data.
- **Encryption at rest and in transit.** Patient records are encrypted with multiple independent layers.
- **Tamper-evident audit logging.** Every access to a patient record is logged, and the audit log is sealed into a cryptographic chain that makes undetected modification of log entries infeasible.
- **Minimum-necessary access with break-the-glass controls.** Clinicians can only see records for patients with whom they have a treatment relationship, except via a documented break-the-glass request that writes to the audit chain.
- **Business Associate Agreements with every vendor handling PHI.** This includes our cloud infrastructure, payment processor, compounding pharmacies, and any other party that receives or processes protected health information on our behalf.

Full details are in our [[Privacy Policy and HIPAA Notice of Privacy Practices](https://telehealth.yourmd.online/interface/legal/privacy.php)](https://telehealth.yourmd.online/interface/legal/privacy.php) and [[Platform Security](https://telehealth.yourmd.online/interface/legal/security.php)](https://telehealth.yourmd.online/interface/legal/security.php) page.

---

## 5. Does YourMD prescribe controlled substances?

**No.** YourMD does not prescribe controlled substances of any kind — including opioids, benzodiazepines, stimulants (such as Adderall), testosterone in any form, ketamine, or any other medication on DEA Schedules I–V.

This is an absolute policy enforced by independent technical controls in our prescribing software. Attempted prescriptions of controlled substances are blocked and logged as security events.

We made this choice for three reasons:

- Controlled substances require ongoing monitoring, prescription drug monitoring program (PDMP) queries, and often in-person evaluation that a small cash-pay telehealth practice cannot reliably deliver.
- Recent federal enforcement actions against DTC telehealth companies have concentrated in the controlled-substance space. The risk profile of controlled-substance prescribing at our scale does not fit our model.
- Patients who genuinely need controlled substances are better served by providers who specialize in those treatments and can provide the in-person oversight those medications warrant.

If you need a controlled substance prescription, we will decline the request, document it, and help you find appropriate in-person or specialty care.

---

## 6. What happens if there is a security incident or breach?

YourMD maintains a documented Incident Response Plan with dual accountability between a Security Officer (Dr. Teja Surapaneni, per 45 CFR § 164.308(a)(2)) and a Privacy Officer (Dipika Surapaneni, per 45 CFR § 164.530(a)).

The plan defines:

- Four severity tiers (P1 critical through P4 informational)
- A 2-hour target for initial triage on P1 incidents
- Evidence preservation procedures
- A formal HIPAA breach risk assessment performed within 5 business days
- State-specific breach notification timelines for the states where we operate (Nevada, Washington, Oregon, Wisconsin), in addition to the federal 60-day HIPAA notification window

If an incident results in a breach of unsecured PHI, affected individuals will be notified directly, and the U.S. Department of Health and Human Services will be notified per HIPAA § 164.408. State regulators will be notified where state law requires it.

If you believe there has been an incident involving your information, contact our Privacy Officer at [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online).

---

## 7. How does YourMD keep its policies current?

Our compliance documents, informed consent materials, and clinical policies are reviewed on the following cadence:

- **Annual full review** — all major policies are reviewed at least once per year
- **Triggered review within 30 days** of any of: new FDA guidance affecting our treatment categories, new state regulatory developments in our licensed states, a relevant enforcement action in the DTC telehealth industry, or a serious incident
- **Material revisions trigger re-attestation** from providers, with a 30-day window to complete

Each consent document and policy is versioned. Every patient or provider signature records the exact version signed, via a cryptographic content hash, so that the specific version an individual agreed to is preserved even after the document is revised.

---

## 8. How is YourMD different from larger DTC telehealth platforms?

We are deliberately smaller and more focused than the large publicly traded DTC telehealth platforms. Concrete differences:

- **Solo physician, not a network.** One board-certified internal medicine physician, not a directory of interchangeable providers.
- **Four states, not fifty.** Nevada, Washington, Oregon, and Wisconsin. We practice only where our physician is personally licensed.
- **Focused scope.** We treat non-emergency conditions appropriate for telehealth delivery — weight management, sexual wellness, hair restoration, dermatology, longevity and preventive health, peptide therapy, and wellness injectables. We do not treat emergencies, complex chronic disease requiring hands-on examination, active psychiatric crises, or conditions requiring controlled substances.
- **Cash-pay, no insurance.** We do not accept insurance, Medicare, or Medicaid, and we do not bill any payer. Pricing is transparent on every treatment page.
- **No volume-based prescribing incentives.** No portion of physician compensation is tied to prescription volume, pharmacy selection, or product selection.

This is the operational posture behind our compliance architecture. A smaller focused practice has different risks than a large multi-provider platform; we designed our policies for the risks we actually face.

---

## 9. How can I verify what is on this page?

Independent verification sources:

- **Physician licensure.** Dr. Surapaneni's active medical licenses can be verified through each state's medical board: [[Nevada](https://medboard.nv.gov/)](https://medboard.nv.gov), [[Washington](https://wmc.wa.gov/)](https://wmc.wa.gov), [[Oregon](https://www.oregon.gov/omb/)](https://www.oregon.gov/omb/), [[Wisconsin](https://dsps.wi.gov/)](https://dsps.wi.gov).
- **Board certification.** American Board of Internal Medicine certification can be verified at [[certificationmatters.org](https://www.certificationmatters.org/)](https://www.certificationmatters.org).
- **Your medical record.** Under HIPAA § 164.524, patients have the right to access their own records. Patients can download records from the patient portal at any time or email [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online).
- **Our legal documents.** [[Privacy Policy](https://telehealth.yourmd.online/interface/legal/privacy.php)](https://telehealth.yourmd.online/interface/legal/privacy.php), [[Terms of Service](https://telehealth.yourmd.online/interface/legal/terms.php)](https://telehealth.yourmd.online/interface/legal/terms.php), [[HIPAA Notice](https://telehealth.yourmd.online/interface/legal/hipaa_security.php)](https://telehealth.yourmd.online/interface/legal/hipaa_security.php), [[Platform Security](https://telehealth.yourmd.online/interface/legal/security.php)](https://telehealth.yourmd.online/interface/legal/security.php), [[Cookies Disclosure](https://telehealth.yourmd.online/interface/legal/cookies.php)](https://telehealth.yourmd.online/interface/legal/cookies.php), [[Referral Program Disclaimer](https://telehealth.yourmd.online/interface/legal/referral-disclaimer.php)](https://telehealth.yourmd.online/interface/legal/referral-disclaimer.php).
- **HIPAA complaint channel.** File a HIPAA complaint directly with the U.S. Department of Health and Human Services Office for Civil Rights at [[hhs.gov/hipaa/filing-a-complaint](https://www.hhs.gov/hipaa/filing-a-complaint/index.html)](https://www.hhs.gov/hipaa/filing-a-complaint/index.html).
- **Security concern reporting.** Security vulnerabilities and concerns can be reported to [[security@yourmd.online](mailto:security@yourmd.online)](mailto:security@yourmd.online) with subject line `SECURITY`.

If you have a specific concern about whether YourMD is meeting any commitment on this page, email [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online) and we will respond within two business days.

---

## Contact

| Purpose | Contact |
| --- | --- |
| Privacy and compliance inquiries | [[privacy@yourmd.online](mailto:privacy@yourmd.online)](mailto:privacy@yourmd.online) |
| General support | [[support@yourmd.online](mailto:support@yourmd.online)](mailto:support@yourmd.online) |
| Security disclosures | [[security@yourmd.online](mailto:security@yourmd.online)](mailto:security@yourmd.online) |
| Partnership, licensing, press | [[admin@yourmd.online](mailto:admin@yourmd.online)](mailto:admin@yourmd.online) |
| Clinical phone | (702) 430-7801 |
| Clinical office | 9205 W. Russell Rd, Bldg 3, Ste 240, Las Vegas, NV 89148 |

---

*This page is a cross-reference summary. Updates to compliance posture are published first at the [[authoritative version](https://telehealth.yourmd.online/trust/compliance-faq)](https://telehealth.yourmd.online/trust/compliance-faq) on telehealth.yourmd.online and then mirrored here. For the latest information, refer to the authoritative source.*

*Last updated: April 21, 2026*