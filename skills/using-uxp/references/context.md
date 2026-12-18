# Context and specialization

## Establish context
Use explicit requirements, repository evidence and established product conventions. Record audience, tasks, supported locales, domain, device/input needs, risk, existing stack and applicable obligations as known, inferred or unknown. Do not infer product locale from developer location. Ask only when an unresolved decision materially affects outcomes; otherwise preserve existing conventions.

## Activate by task, not industry label
| Evidence of need | Relevant guidance |
| --- | --- |
| Multiple locales or regional data | Locale-aware formats, translation, text expansion, direction, input validation |
| Structured records or large datasets | Search, selection, grids, pagination, aggregation and scope |
| Multi-stage or consequential tasks | Progress, review, confirmation, recovery and status |
| Quantitative data | Units, precision, rounding, scaling and truthful visualization |
| Sensitive data or restricted actions | Privacy, authorization and safe disclosure |
| Concurrent or asynchronous work | Conflict handling, pending states, cancellation and reconciliation |
| Diverse devices or input modalities | Adaptive layouts and equivalent interactions |

These are conditional patterns, not feature requirements. Multiple patterns may apply; irrelevant patterns should be marked not applicable. Do not assume that a domain label implies a particular workflow or regulation. Specialized requirements must be grounded in the product's requirements or authoritative applicable sources. Do not invent compliance obligations.

## Neutrality gate
Before proposing or implementing, check for unsupported defaults in locale, currency, dates, calendars, names, addresses, measurement, numeric precision, language, business processes, devices, libraries and frameworks. Before auditing, distinguish a real defect from an absent optional feature. Document evidence, assumptions, applicability and unresolved questions.

## Examples
A simple content page does not require record approval or a data grid. A multilingual application requires its actual supported locales, not an assumed locale. A quantitative application requires its own precision and unit contracts. A small UI change does not justify replacing the existing design system.

The core remains portable; domain-specific reference packs may be added separately in the future. No additional pack is required for this policy.
