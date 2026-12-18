# Repository audit intake

Collect these details from repository context when available; do not block on questions that can be inferred safely.

- Repository URL or local workspace root, access permissions, branch or commit.
- Scope requested (whole repository, frontend directory, selected screens or PR/diff).
- Users, core tasks, audience, product risk, supported devices and locales, known design system.
- Runtime availability: hosted preview, local dev server, credentials/test data, supported tooling.
- Report destination and desired level of detail. Default is a Markdown audit report, not a repository commit.
- Constraints: no writes by default; avoid running production-impacting commands or exposing secrets.

## Suggested prompts

- "Use ui-ux-auditor to review this repository read-only and produce UI_UX_AUDIT_REPORT.md with evidence, severity and fixes."
- "Audit our admin dashboard, forms and tables for accessibility, interactions and responsiveness. Cite paths and lines, and mark runtime checks untested unless performed."
- "Compare these changed frontend files against UI/UX standards and provide an evidence-backed release-readiness report."

## Completion contract

An audit is complete when the report identifies its inspected revision and scope, records evidence-backed findings and strengths, states exactly what was not tested, and provides actionable acceptance criteria. Never claim full application coverage from a sampled review.
