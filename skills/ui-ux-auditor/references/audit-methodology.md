# Repository audit methodology

## 1. Evidence hierarchy
1. **Observed runtime evidence:** manually or automatically reproduced behavior with environment and test steps.
2. **Confirmed code evidence:** exact path/line and control/data flow supporting a defect, with relevant context.
3. **Code-inferred risk:** plausible missing guard or interaction with insufficient full-flow evidence.
4. **Hypothesis:** needs validation; list under open questions, not confirmed defects.

State separately whether a finding is **Confirmed**, **Likely/code-inferred**, **Potential risk**, **Not tested** or **Not applicable**. A code observation may be confirmed while its user-visible effect remains inferred.

## 2. Repository discovery
- Record repository name/URL, commit SHA or branch, access limits, audit date, environment and scope.
- Identify manifests, route map, UI shells, reused components, design tokens/styles, backend/client boundaries, feature flags, permission checks, localization, tests.
- Inventory screens by type: authentication, dashboard, list/table, detail, create/edit form, wizard, settings, reports, files, admin as applicable.
- Select representative high-value journeys and state why sampled paths are sufficient or insufficient.
- Search for handlers and usage, not keywords alone: a missing search result is not proof of a missing behavior.
- Distinguish product requirements from generic suggestions.

## 3. Audit categories
| Category | Key checks |
| --- | --- |
| Information architecture | Navigation, task entry/exit, breadcrumbs, state persistence, terminology |
| Design system | Consistent tokens, spacing, typography, hierarchy, states, component reuse |
| Actions and state | Action clarity, pending/disabled states, truthful success, duplicate prevention |
| Forms | Labels, hints, required/optional, validation timing, error association, draft protection |
| Data grids and search | Scope, filters, sort, row vs selection actions, bulk scope, empty/no-match |
| Accessibility | Semantics, accessible names, focus order/visibility, keyboard, contrast, reflow, targets |
| Responsive | Small viewport, touch, zoom/reflow, dense tables, text expansion |
| Dialogs and overlays | Focus entry/return, Escape, labeling, safe dismissal, modality |
| Errors and recovery | Retry safety, unknown outcomes, offline, partial failure, session expiry |
| Workflow integrity | Permissions, destructive operations, unsaved changes, concurrency/stale data |
| Content and localization | Plain language, errors, dates, number formats, currency, RTL when relevant |
| Performance | Perceived progress, heavy interaction, network waterfalls (if measured), Web Vitals (if measured) |
| Files and long operations | Limits, feedback, cancellation, retries, partial results |
| Privacy and trust | Clear consequences, sensitive information exposure, consent, safe defaults |

Consult the actual product and relevant standards; each category may be not applicable.

## 4. Severity
- **Critical:** data loss/integrity/security failure, or core task unusable for many users with no viable workaround.
- **High:** major accessibility barrier, primary task blocked or error-prone, costly recovery.
- **Medium:** recoverable usability friction or inconsistent patterns affecting task success.
- **Low:** polish, small friction or localized inconsistency with low user impact.

Confidence: **High** (direct reproduction or unambiguous code path), **Medium** (strong code evidence with untested runtime), **Low** (partial context; should generally be a risk/open question).

Avoid conflating severity and confidence. For WCAG, identify a specific success criterion **only if the evidence supports it**; otherwise say “accessibility risk” and request testing. Treat WCAG 2.2 AA as a review baseline, not a blanket certification.

## 5. Tests and non-tests
- Read-only static inspection is the default. Executing tests, package installs or browser automation requires available tools and an appropriate safe environment.
- If running checks, document commands, versions, sample accounts/data, failures and coverage. Avoid modifying production data.
- Mark statuses **Observed**, **Code reviewed**, **Not tested**, or **N/A** in the coverage matrix.
- Never imply every route/component was reviewed based on samples.
- Check at least one keyboard and small-viewport journey *when a testable UI is available*; otherwise list it as not tested.

## 6. Reporting and acceptance
- Report verified strengths as well as shortcomings.
- Group recurring symptoms under one root-cause finding when appropriate.
- Link code evidence by relative path and line (e.g., `src/app/orders/order-form.ts:70-89`), or fixed-commit permalink if available. Do not invent line numbers.
- Suggested fix should respect existing library and architecture; include scope and dependencies.
- Acceptance criterion must be observable and independently testable.
- Include prioritized **Now / Next / Later** actions, open questions, and untested areas.
- Do not give a single percentage score unless scope and denominator are specified and evidence-backed.
