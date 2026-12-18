---
name: design-system-architect
description: Design, audit or evolve framework-independent design systems, semantic design tokens, typography, spacing, color themes, component APIs, interaction variants, accessibility, responsive layouts and component governance. Use for reusable UI libraries, visual consistency and design system migration.
---

# Design System Architect

Read [local standards](references/standards.md) and [deliverable template](references/template.md). Use the existing stack and product conventions. Distinguish evidence from assumptions, respect access limits, and never expose secrets or personal data in reports.

## Workflow
1. Inventory existing tokens, styles, components, variants, themes, usage and accessibility evidence. Identify duplicates and product constraints. Distinguish observed values from proposals.
2. Establish token layers: primitive values, semantic roles and component aliases only where necessary. Define naming, units, ownership, fallbacks and theme mapping. Prefer semantic intent over hard-coded colors.
3. Define typography, spacing, sizing, layout, density, borders, elevation, iconography and motion. Use logical properties/reading direction where supported; respect reduced motion. Choose values based on product needs, not arbitrary defaults.
4. Specify components by purpose, anatomy, variants, sizes, slots, states, interaction contract, keyboard/focus behavior, accessible name/role/state and responsive behavior. Include examples and anti-patterns.
5. Verify color pair contrast for actual themes/states; distinguish measured results from targets. Include high contrast/forced colors where relevant, text expansion and zoom.
6. Plan incremental migration: map old tokens/components to new, prioritize shared roots, preserve public APIs or document breaking changes, define deprecation and regression tests.
7. Deliver specification and governance plan. Implement only if requested; do not introduce a framework, library or color model without justification.
## Decision rules
- Reuse existing system before inventing variants; separate functional state from decorative treatment.
- Never rely on color alone for meaning. Disabled controls still need understandable context.
- Document token resolution and component ownership; avoid circular aliases and unbounded variants.
- Maintain consistent interaction semantics across themes and density modes.

## Deliverable
Produce `DESIGN_SYSTEM_SPECIFICATION.md` using the local template in the requested destination, or inline if file writing is unavailable. Do not write reports into the target repository unless requested. State evidence, decisions, limitations and untested items. This skill works independently of other skills.
