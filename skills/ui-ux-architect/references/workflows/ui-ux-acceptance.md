---
description: Verify UI changes against interaction and accessibility acceptance criteria before release.
---
# Acceptance gate
1. Identify changed tasks and applicable requirements from the master standard.
2. Build a test matrix: scenario, precondition, action, expected outcome, evidence, result (pass/fail/not tested/not applicable).
3. Exercise happy path, validation, duplicate action, slow request, failure, retry, unknown outcome, cancellation, unsaved work and partial success where relevant.
4. Verify keyboard, focus, accessible names/status, contrast, reflow, touch and supported browsers. Automated checks do not replace manual accessibility tests.
5. Verify authorization, data integrity, context restoration, selection scope and export accuracy where relevant.
6. Record performance measurements if available; do not claim targets without evidence.
7. Summarize release blockers, remaining issues, documented exceptions and untested cases. Never claim conformance solely from this checklist.
