---
name: ui-ux-remediator
description: Implement approved UI UX audit findings and accessibility fixes in an existing repository, preserving business logic, APIs and design system. Validate findings, prioritize root causes, make scoped changes, run regression checks and generate a remediation report.
---

# UI UX Remediator

Read [local standards](references/standards.md) and [deliverable template](references/template.md). Use the existing stack and product conventions. Distinguish evidence from assumptions, respect access limits, and never expose secrets or personal data in reports.

## Workflow
1. Read audit report, requested scope, repository instructions, current revision and existing tests. Inspect working tree; preserve unrelated changes. If no approved findings or implementation authorization, produce a plan only.
2. Reproduce or validate each finding against current code/runtime. Mark stale, duplicate, false positive, blocked or confirmed. Do not blindly implement an old report.
3. Prioritize by user harm, accessibility, integrity, dependencies and reach. Group shared component root causes; estimate affected consumers. Record proposed changes and acceptance tests.
4. Implement only authorized fixes with minimal coherent changes. Reuse existing tokens/components; preserve data contracts, permissions, validation, navigation, persistence and error semantics. Avoid unrelated refactors and dependency changes.
5. Protect data and user work: never weaken security, bypass validation, hide errors or use fake success. Seek approval for destructive changes, schema/API changes, production operations or materially expanded scope.
6. Add/update focused tests where appropriate. Run available existing tests, lint/build and safe runtime checks. Compare baseline failures to new failures; do not delete tests or suppress checks to obtain a pass.
7. Re-evaluate original acceptance criteria and adjacent consumers, keyboard/focus, responsive and failure paths as applicable. Record actual evidence and residual risk.
8. Deliver remediation report with finding-to-change traceability, changed files, tests, unresolved items and rollback considerations. Do not commit/push/deploy unless requested.
## Status model
Fixed and verified; implemented but unverified; partially fixed; not reproducible; deferred; blocked. A code change alone is not a verified fix.

## Deliverable
Produce `UI_UX_REMEDIATION_REPORT.md` using the local template in the requested destination, or inline if file writing is unavailable. Do not write reports into the target repository unless requested. State evidence, decisions, limitations and untested items. This skill works independently of other skills.
