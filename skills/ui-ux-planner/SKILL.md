---
name: ui-ux-planner
description: Translate business requirements, PRDs, BRDs, user stories and existing workflows into implementation-ready web UI UX specifications, screen inventories, navigation, user journeys, interaction contracts and acceptance criteria. Use before designing or implementing new features or redesigns.
---

# UI UX Planner

Read [local standards](references/standards.md) and [deliverable template](references/template.md). Use the existing stack and product conventions. Distinguish evidence from assumptions, respect access limits, and never expose secrets or personal data in reports.

## Workflow
1. Inspect supplied requirements, existing routes, components, business contracts and user roles. Identify source references and distinguish requirements, assumptions and proposals. Ask only about consequential unresolved decisions.
2. Map primary and alternate journeys: entry, prerequisites, task steps, decisions, exit, interruption and recovery. Identify permission boundaries and data dependencies.
3. Inventory screens with stable IDs, routes (proposed if unknown), purpose, roles, entry points and links. Choose page, panel, dialog or inline interaction based on task complexity and context.
4. Define page anatomy, action hierarchy, content, field semantics, validation, search/filter/sort, responsive behavior and accessibility. Reuse established patterns; avoid arbitrary visual specifications.
5. Specify each action contract: trigger, eligibility, inputs, pending behavior, authoritative outcome, error/retry, focus, persistence and duplicate prevention. Cover applicable empty, loading, no-match, permission, stale, partial failure and unknown-outcome states.
6. Trace each requirement to screen/action IDs and testable acceptance criteria. Resolve conflicts or record open decisions with owners if known. Identify dependencies and rollout sequencing.
7. Deliver the specification using the local template. Do not implement, alter requirements or invent API contracts unless separately authorized.
## Decision rules
- Prefer the simplest complete task flow; do not add features merely because a checklist mentions them.
- Treat permissions and business validation as server-enforced contracts, not just visual controls.
- Preserve drafts and user intent; risk-based confirmations, accessible alternatives and clear recovery are essential.
- For data-intensive applications distinguish record identity, display label, selection scope and aggregation semantics.
- Mark optional enhancements separately from required behavior.

## Deliverable
Produce `UI_UX_SPECIFICATION.md` using the local template in the requested destination, or inline if file writing is unavailable. Do not write reports into the target repository unless requested. State evidence, decisions, limitations and untested items. This skill works independently of other skills.
