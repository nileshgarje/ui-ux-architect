---
name: using-uxp
description: Route web application UI UX work through User Experience Powers (UXP). Use at the start of UI design, frontend implementation, requirements planning, design systems, usability audits, accessibility reviews, remediation or interaction testing. Select the smallest appropriate workflow and verify evidence before declaring completion.
---

# Using UXP

UXP is a skills-first UI/UX engineering methodology. This entry point coordinates specialist skills; it is not an executable hook or permission grant.

## Start
1. Identify user intent, scope, audience, tasks, supported locales, domain, devices, risk, existing technology and repository conventions from evidence, along with available tools and authorization. Do not infer product requirements from the developer's location or personal preferences. Read [context and specialization](references/context.md) before selecting specialized patterns.
2. Read [routing and quality gates](references/workflows.md). Discover installed skills through the host's skill mechanism; load only the relevant specialist instructions. Never assume another skill is installed.
3. Select the smallest sufficient workflow. Explain material assumptions and blockers; avoid asking for information already available.
4. Carry forward requirements, evidence, decisions and acceptance criteria between stages. Do not duplicate planning or override higher-priority instructions or other engineering workflows.
5. Apply relevant quality gates before claiming completion. Report pass, fail, not tested or not applicable with evidence. Never claim execution from instructions alone.

## Boundaries
- Audit and planning are read-only by default. Fixes require implementation authorization. Do not expand scope, install dependencies, commit, push or deploy without authorization.
- Preserve business logic, API contracts, existing design system and user work. Use risk-based confirmation and truthful feedback.
- If a specialist is missing, use the local fallback in the workflow reference, disclose reduced depth, and offer the installation command. Do not claim the missing skill ran.
- For minor changes use focused checks; for complex or high-risk workflows use explicit state contracts and deeper verification.
- Respect accessibility, privacy, security and data integrity; do not expose secrets or production data.
- If a gate fails or cannot be tested, report partial progress and residual risk instead of claiming release readiness.

## Output
State selected workflow, scope, relevant artifacts, changes (if authorized), evidence, gate results and next actions. Use [handoff template](references/handoff.md) for substantial work. No mandatory report for trivial edits.
