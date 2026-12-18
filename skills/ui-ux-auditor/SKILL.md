---
name: ui-ux-auditor
description: Audit an existing web application repository and generate a prioritized, evidence-based UI UX and accessibility audit report. Use when asked to review a codebase, repo, frontend or web application across industries for usability, interaction completeness, design consistency, navigation, forms, tables, WCAG accessibility, responsive behavior, loading and error states, and implementation risks. Perform a read-only audit unless fixes are explicitly requested.
---

# UI/UX Repository Auditor

## Purpose
Audit an existing repository against technology-independent interaction standards, then produce a reproducible Markdown report with evidence, severity, limitations and recommended fixes. **A code review is not a live usability test or WCAG conformance certification.** Report exactly what was inspected and tested.

## Default behavior
- **Read-only.** Do not edit source code, install dependencies, launch external services, change configuration or submit issues/PRs without explicit authorization.
- Begin with repository discovery: README, manifest(s), routes, layouts, components, design tokens/styles, forms, API integration, tests and relevant documentation. Use available filesystem/repository tools. Do not assume permission to access another repository or private deployment.
- Read the [audit methodology](references/audit-methodology.md), [report template](references/report-template.md) and relevant [universal standards](references/standards.md). The auditor includes its own local standards reference so it works when installed independently.
- Establish the actual scope (repository, branch/commit, representative journeys, file types, restrictions). Sample broadly; prioritize core workflows and risky actions. State exclusions and sampling limitations.
- Evaluate **actual code paths and rendered UI** separately. Never claim a keyboard, screen-reader, breakpoint, network-error or performance test was run from static code inspection alone.
- Protect privacy. Do not put secrets, tokens, customer data or unnecessary source dumps into reports. Cite repository-relative paths with lines or stable commit permalinks where possible.
- Avoid invented defects, invented scores and false certainty. Clearly separate **Confirmed**, **Likely/code-inferred**, **Potential risk**, **Not tested** and **Not applicable**.
- Do not classify omitted features as defects unless their use case or requirement is established. Respect the existing application architecture and design system.
- If asked to audit but no repo access is available, provide the inspection plan and exact access limitations; do not issue a fabricated audit.

## Audit sequence
1. **Inventory:** identify stack, app entry points, navigation map, screen families, design components and test setup. Note repository revision.
2. **Trace journeys:** at minimum inspect a representative create/edit/view/search or equivalent primary flow. Include high-risk permissions, irreversible actions, file processing and asynchronous operations when present.
3. **Inspect states:** idle, loading, disabled, validation, empty, no-match, success, error, retry, unknown outcome, offline, expired session, stale data and partial failures **as applicable**.
4. **Review criteria:** task flow and information architecture; content and labels; component appropriateness; accessibility; responsive layouts; forms; tables and filters; overlays; feedback; destructive/undo behavior; persistence; privacy/trust; data integrity; internationalization; performance clues.
5. **Verify:** run existing non-destructive linters/tests and browser checks only where tools, permission and environment allow. Record commands, environment, actual outputs and skipped checks. Static code evidence is not proof of runtime behavior.
6. **Triage:** use the severity and confidence rubric in the methodology. Prioritize by user harm, task frequency, reach, recovery cost and evidence strength. Dedupe root causes.
7. **Deliver:** use the report template. Include a scope/coverage table, executive summary, prioritized findings, exact evidence, fixes, acceptance criteria, unknowns and verification plan. Do not generate a numeric score without an explicit transparent denominator and tested coverage.
8. **Optional remediation:** only when explicitly asked. Prepare a separate prioritized plan; seek authorization before source changes.

## Required deliverable
Write `UI_UX_AUDIT_REPORT.md` in the **requested report destination** when file-writing tools are available. If only chat output is possible, provide the same Markdown inline. Do not put audit output in the target repository unless requested.

Each finding must contain an ID, severity, confidence, status, affected path/screen, user impact, factual evidence, applicable guideline, proposed remediation and testable acceptance criterion. Distinguish **not observed in reviewed code** from **does not exist**.

## References
- [Audit methodology and checklist](references/audit-methodology.md)
- [Report template](references/report-template.md)
- [How to scope a repository audit](references/repository-intake.md)
- Related skill (optional when installed): `ui-ux-architect`

## Context neutrality
Establish product context from evidence. Do not assume a region, industry, domain, technology or business workflow. Apply specialized patterns only where relevant; mark inapplicable checks accordingly.
