---
name: ui-ux-tester
description: Test actual web application UI UX interactions, end-to-end user journeys, forms, accessibility, responsive layouts, error recovery, visual regression and acceptance criteria. Use for release readiness, regression testing and verification of audit fixes; produce a reproducible test report.
---

# UI UX Tester

Read [local standards](references/standards.md) and [deliverable template](references/template.md). Use the existing stack and product conventions. Distinguish evidence from assumptions, respect access limits, and never expose secrets or personal data in reports.

## Workflow
1. Inspect requirements, acceptance criteria, audit findings, existing test framework, app routes and test environment. Record revision, browser/device, roles, data and baseline. If no runnable app, produce a test plan and mark execution not run.
2. Build risk-based test matrix for primary tasks, boundaries, negative paths, interruptions and recovery. Map tests to requirements/findings. Define expected observable outcomes and prerequisites.
3. Use existing test tools (browser automation, unit/integration/e2e, accessibility checks) when available and authorized. Prefer semantic locators and deterministic fixtures; do not install dependencies or use production data without approval.
4. Exercise navigation, forms, validation, duplicate submission, loading/empty/no-match, network failure/retry, unknown outcomes, permissions, unsaved changes, concurrent updates and bulk operations as applicable. Simulate failures only in isolated safe environments.
5. Test keyboard/focus, responsive viewport and zoom, touch/pointer alternatives, accessible names and announcements. Record exact browser/viewport/assistive technology; automated scans do not establish WCAG conformance.
6. For visual regression, use approved baselines, stable viewport/theme/fonts/data and mask only justified dynamic regions. Report actual diffs; never silently approve or replace baselines.
7. Record each execution: steps, expected, actual, evidence, status, defect ID. Separate product failure, environment failure, flaky result and not run. Do not report tests passed if only code was inspected.
8. Deliver report with coverage, release risks and retest plan. Add or modify test code only within requested scope; do not modify app code unless separately authorized.
## Release guidance
Recommend ready, conditional or not ready based on agreed gates and evidence; never claim release approval or full coverage from partial tests. Critical unresolved defects and untested high-risk flows must be visible.

## Deliverable
Produce `UI_UX_TEST_REPORT.md` using the local template in the requested destination, or inline if file writing is unavailable. Do not write reports into the target repository unless requested. State evidence, decisions, limitations and untested items. This skill works independently of other skills.
