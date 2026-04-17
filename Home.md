# Wiki Contributing Guide

`STABLE` · _Last updated: April 17, 2026_

---

## Who can edit this wiki

Write access to the `yourmdRx` repo is controlled through the GitHub organization. Current wiki maintainers:

- Primary: Dr. Teja Surapaneni (CEO/CTO)
- Clinical contributors: YourMD clinical leadership
- Engineering contributors: contracted engineering agents

Write access requires HIPAA training completion and BAA sign-off. Request access through the CTO.

---

## What belongs in the wiki

**Yes:**
- Architecture decisions and their reasoning
- API contracts and data model documentation
- Operational runbooks and incident response procedures
- Clinical workflows and policies
- Onboarding documentation for new contributors
- Roadmap documents and long-term proposals

**No:**
- Patient data, PHI, or any production identifiers
- Pharmacy pricing data in detail (keep pricing in the `yourmd_rx_routes` table, not in markdown)
- API keys, secrets, or credentials (use Azure Key Vault)
- Specific dollar amounts from in-negotiation partner deals (keep confidential until final)
- Snapshots of third-party UIs that would expose licensed content

If you are unsure whether something belongs, ask before committing.

---

## Page conventions

### Status tag at the top

Every page opens with a status tag and last-updated line:

```markdown
# Page Title

`STATUS` · _Last updated: MMM DD, YYYY_

---
```

Statuses:

- `STABLE` — current behavior, reviewed within 30 days
- `DRAFT` — work in progress, expected to change
- `DEPRECATED` — kept for historical reference, replaced by another page
- `PROPOSAL` — future state, not yet implemented

### Section structure

Most pages follow this structure:

1. Purpose — one paragraph: what this page is for, who should read it
2. Overview or summary — the essential information
3. Detailed sections — the meat
4. See also — links to related pages

Deep-dive pages can use more sections. Short reference pages can skip to the essential information.

### Code blocks

Use fenced code blocks with a language identifier:

```php
final class Example {
    public function __construct(
        public readonly string $name,
    ) {}
}
```

Supported languages we use: `php`, `sql`, `bash`, `json`, `yaml`, `html`, `css`, `javascript`, `typescript`.

PHP code should be real, runnable, and follow PSR-12. SQL should be valid MySQL 8 syntax. Examples that cannot compile or run are confusing — fix them or remove them.

### Tables

Use markdown tables for structured comparisons. Keep them narrow enough to read on a 13" laptop screen. Long tables should break into sections.

### Links

Internal links use wiki syntax: `[[Page Title]]` — resolved to the page URL. External links use standard markdown: `[text](url)`.

When linking to code, link to a specific line in the repo if possible. When linking to a pull request or issue, link by number. Never link to ephemeral URLs like Slack messages or chat histories.

### Images

Screenshots and diagrams are valuable but keep files under 500KB. Use PNG for UI screenshots, SVG for diagrams where possible. Name files descriptively (`doctor-portal-prescribe-page.png` not `Screenshot 2026-04-17.png`).

Images go in an `/wiki/images/` folder. Reference them with relative paths.

---

## Style

### Write for the next person, not yourself

Assume the reader is:

- Technically competent but new to our codebase
- Looking for a specific answer, not a history lesson
- Reading on a second monitor while building something

Structure the page so they can find what they need in 30 seconds.

### Lead with the answer

Start each page and each section with the answer, not the backstory. Details and reasoning follow.

Bad:
> "In 2025 we considered several options for pharmacy integration, including SureScripts, direct API, and a third-party middleware. After evaluating, we chose..."

Better:
> "YourmdRx uses the adapter pattern: one PHP class per pharmacy API, all implementing a shared interface. This is why..."

### Use short paragraphs

A wall of prose is harder to scan than several short paragraphs. Three to five sentences per paragraph. Break up ideas.

### Be specific

"We handle errors gracefully" is useless. "On timeout, the adapter retries up to 3 times with exponential backoff. On repeated failure, the order goes to the manual review queue and the on-call is paged" is useful.

### Don't be cute

Keep the tone professional. Internal wikis age — jokes that were funny in 2026 will be confusing in 2028.

### Avoid "simply" and "just"

"Simply configure the adapter" and "just add a row to the table" both imply the task is trivial. If it were trivial, it wouldn't need documenting. Describe what to do without editorializing about its difficulty.

### Use American English spelling

`color` not `colour`, `behavior` not `behaviour`, `organization` not `organisation`. Consistent with the codebase.

### Numbers and units

- Dollar amounts: `$1,234.56` — with commas, with decimal for cents even when zero if precision matters
- Percentages: `45.6%` — one decimal place unless more precision is meaningful
- Times: ISO-8601 for timestamps, human-readable for durations ("15 minutes" not "PT15M")
- Dates: `April 17, 2026` in prose, `2026-04-17` in code and tables
- Measurements: metric for clinical (kg, cm, mL), imperial for consumer-facing (lbs, inches) — be explicit about units always

---

## Pull request process

Wiki changes go through the same PR process as code:

1. Create a branch: `wiki/update-routing-engine-v2`
2. Make your edits
3. Open a PR against `main`
4. Request review from at least one maintainer
5. Address feedback
6. Merge after approval

For tiny fixes (typos, broken links), maintainers can commit directly to `main`. For any substantive change to a `STABLE` page, use a PR.

### What to include in a PR description

- What changed
- Why it changed
- Who should know (tag relevant people)
- Whether the change is backwards-compatible with existing processes

---

## Changelog per page

Pages with significant history maintain a changelog section at the bottom:

```markdown
## Changelog

- **2026-04-17** — Initial version (Teja)
- **2026-05-02** — Added section on shipping consolidation (Teja)
- **2026-06-15** — Updated for addition of third pharmacy adapter (Teja)
```

Small edits don't need changelog entries. Major revisions do.

---

## Archiving

When a page becomes deprecated:

1. Update status tag to `DEPRECATED`
2. Add a note at the top linking to the replacement page
3. Do not delete the page — deletion loses history

Example:

```markdown
# Old Page Title

`DEPRECATED` · _Last updated: 2026-06-15_

**This page has been replaced by [[New Page Title]]. Content kept for historical reference.**

---
```

---

## Meta

This wiki is maintained in the `yourmdRx` GitHub repo under `/wiki/`. The structure is standard GitHub Wiki:

- `Home.md` — landing page
- `Page-Name-With-Hyphens.md` — individual pages
- `_Sidebar.md` — optional sidebar navigation
- `_Footer.md` — optional footer across all pages

Changes to the wiki are published automatically when merged to `main`.

---

## See also

- [[Home]]
- [[Repository Layout]]