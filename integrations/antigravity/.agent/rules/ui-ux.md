# Universal UI/UX rules

Apply to every UI change. MUST is mandatory; SHOULD is a default; MAY is optional. Apply only relevant patterns. Read the UI/UX architect skill for complex design or review tasks.

- MUST inspect existing screens, shared components, conventions, user roles and data contracts before changing UI. Reuse accessible patterns; do not introduce a competing design system.
- MUST preserve business logic and authorization. Never invent API capabilities, data, progress or success. Identify mock or disconnected functionality.
- MUST make every interactive control functional, labelled and keyboard accessible. Decorative elements are not controls. Use semantic controls and visible focus; never rely on colour or hover alone.
- MUST provide applicable initial, loading, empty, no-match, error, success, disabled and recovery states. Use contextual feedback before global notifications; announce important status changes accessibly.
- MUST protect meaningful unsaved work, prevent duplicate submissions and unsafe retries, and distinguish unknown outcomes from failures. Critical mutations require authoritative duplicate protection. Preserve input on failure.
- MUST use persistent form labels, clear requirements, safe defaults, actionable errors and authoritative validation. Avoid premature validation. Store canonical identifiers for reference selections.
- MUST match confirmation friction to risk and reversibility. Explain irreversible consequences and selection scope; offer Undo only when supported.
- MUST preserve relevant navigation, filter and selection context safely; invalidate stale or unauthorized state. Never expose sensitive data through URLs or persistence.
- MUST enforce permissions outside the UI and communicate restrictions without leaking protected information.
- MUST support applicable WCAG 2.2 AA criteria, responsive reflow, keyboard and touch. Test focus, contrast, zoom, screen reader behaviour and alternatives to drag gestures.
- SHOULD establish a clear task hierarchy, consistent action placement, concise microcopy and minimal necessary inputs. Choose the simplest suitable component; do not add advanced features without a user need.
- MUST distinguish missing data from zero, use correct units and scope, preserve canonical precision and keep related views consistent. Formatting, scaling and reporting periods must follow established data semantics and product requirements.
- MUST test relevant happy paths, failures, interruptions, permissions and recovery. Report untested scenarios, blockers and exceptions; never claim tests ran when they did not.
- Product-specific defaults may override SHOULD rules with rationale, but not applicable accessibility, security, privacy or integrity obligations.

- MUST NOT assume geography, locale, industry, domain, device strategy or technology. Activate specialized patterns only when supported by user tasks and product requirements; preserve existing conventions when unknown.
