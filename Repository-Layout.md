<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Repository Layout</h1>
<p><code>STABLE</code> · <em>Last updated: April 17, 2026</em></p>
<hr>
<h2>The two repositories</h2>
<p>YourMD engineering maintains two private GitHub repositories:</p>

Repository | Scope
-- | --
ceoumg/yourmdRx | YourMD Telehealth EHR — doctor portal, patient portal, therapy portal, DTC intake, YourmdRx prescribing engine, admin tooling
ceoumg/yourmd.online | Commercial marketing site at www.yourmd.online, AskUnitedMedical AI tools, public content


<p>PR flow: feature → develop → (integration testing) → main → deploy.</p>
<p>Hotfix flow: hotfix → main → deploy → backport to develop.</p>
<hr>
<h2>Commit conventions</h2>
<p>We use Conventional Commits:</p>
<pre><code>feat: add ez-eRx quick refill button to patient chart
fix: correct semaglutide concentration to 2.5 mg/mL
docs: update routing engine documentation
refactor: extract shipping consolidator into own class
test: add adapter contract tests for partner B
chore: bump phpstan to 1.11
</code></pre>
<p>Types: <code>feat</code>, <code>fix</code>, <code>docs</code>, <code>refactor</code>, <code>test</code>, <code>chore</code>, <code>perf</code>, <code>ci</code>, <code>build</code>.</p>
<p>Subject line: imperative mood, lowercase, no period, under 72 characters.</p>
<p>Body (optional): what and why, not how. The diff shows how.</p>
<hr>
<h2>CODEOWNERS</h2>
<p>Critical files require specific reviewers:</p>
<pre><code># .github/CODEOWNERS

# Core prescribing engine
/library/yourmdrx/src/Rx/                  @surapaneni
/library/yourmdrx/src/Routing/             @surapaneni
/library/yourmdrx/src/Pharmacy/Adapter/    @surapaneni

# Database migrations
/sql/migrations/                           @surapaneni

# Deployment config
/.github/workflows/deploy.yml              @surapaneni
/config/                                   @surapaneni

# Compliance-critical
**/prescribing-policy.php                  @surapaneni
**/EPCS-and-Controlled-Substances.md       @surapaneni
</code></pre>
<hr>
<h2>See also</h2>
<ul>
<li>[[Tech Stack]]</li>
<li>[[Local Development Setup]]</li>
<li>[[Deployment]]</li>
<li>[[Database Schema]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>