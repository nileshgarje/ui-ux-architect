# UXP usage guide

All examples are illustrative, region-, industry-, domain- and technology-neutral. Replace bracketed placeholders with actual requirements. UXP does not grant tool access or permission to modify a repository.

## Interactive prompt generator

Open [prompt-generator.html](prompt-generator.html) locally in a browser after downloading it. Select a scenario, enter requirements, scope, constraints and authorization, then copy or save the generated prompt. GitHub Pages can host the same standalone file.

## 1. Install and start

1. Open a terminal in your application repository (or intended new project directory). Ensure Node.js/npm and an Agent Skills-compatible host are available.
2. Run `npx skills add nileshgarje/ui-ux-architect`. Select using-uxp and the specialists you need; select all eight for the complete suite. For a single skill use `npx skills add nileshgarje/ui-ux-architect --skill using-uxp`. Append `-g` for global installation if desired.
3. Open the project in your coding agent. Confirm the host discovers the installed skills; reload the session if required by the host.
4. Supply requirements, repository access, relevant screenshots or design references, supported locales, constraints, and desired output location. Do not share secrets or production data.
5. Invoke using-uxp explicitly or name a specialist. Ask the agent to identify scope, selected skills and authorization before proceeding.
6. Review outputs and approve implementation separately when the initial request was planning or audit only. Request evidence and unresolved risks at completion.

CLI installation and host-specific activation are not yet end-to-end verified by this project. Use the CLI help and host documentation if discovery differs.

## 2. New application (greenfield)

| Step | Skill | Copyable prompt | Expected result |
| --- | --- | --- | --- |
| 1 | using-uxp | Use using-uxp to assess [requirements]. Identify users, tasks, constraints, unknowns and a proportionate workflow. Planning only. | Scope and workflow |
| 2 | ui-ux-planner | Turn the agreed requirements into user journeys, screen inventory, action/state contracts and traceable acceptance criteria. | UI_UX_SPECIFICATION.md |
| 3 | design-system-architect | Propose semantic tokens and reusable component contracts for the approved screens. Do not choose a new stack without justification. | DESIGN_SYSTEM_SPECIFICATION.md |
| 4 | ui-ux-architect | Implement the approved [screen IDs] using the agreed stack and design system. Cover applicable states, accessibility and real data contracts. Do not deploy. | Working scoped interfaces |
| 5 | ui-ux-auditor | Review the implemented journeys read-only; report evidence, severity and acceptance criteria. | UI_UX_AUDIT_REPORT.md |
| 6 | accessibility-auditor | Evaluate applicable WCAG 2.2 AA criteria for the implemented journeys. Separate static and runtime evidence. | ACCESSIBILITY_AUDIT_REPORT.md |
| 7 | ui-ux-remediator | Implement only approved findings [IDs], preserve contracts and report changes and residual risks. | UI_UX_REMEDIATION_REPORT.md |
| 8 | ui-ux-tester | Execute available authorized tests against acceptance IDs; report actual results and untested cases. | UI_UX_TEST_REPORT.md |

Review the specification before implementation. A design system stage or separate audit may be unnecessary for small applications. No mock success, invented backend behavior or assumed domain features.

## 3. Existing application (brownfield)

| Step | Skill | Copyable prompt | Expected result |
| --- | --- | --- | --- |
| 1 | using-uxp | Inspect [repository/revision] read-only. Identify existing routes, components, design conventions, business contracts and available test tools. | Inventory and scope |
| 2 | ui-ux-auditor | Audit [routes/journeys] without changing source. Prioritize evidence-linked findings and distinguish missing optional features from defects. | UI_UX_AUDIT_REPORT.md |
| 3 | accessibility-auditor | Review keyboard, focus, semantics, contrast and applicable WCAG criteria for [journeys]. Mark unavailable runtime checks not tested. | ACCESSIBILITY_AUDIT_REPORT.md |
| 4 | ui-ux-planner | Convert approved priorities into an incremental improvement plan with acceptance criteria and dependencies. Planning only. | UI_UX_SPECIFICATION.md |
| 5 | ui-ux-remediator | Fix approved findings [IDs] only. Reuse existing components and preserve APIs, permissions, validation and persistence. | Changes and remediation report |
| 6 | ui-ux-tester | Verify changed journeys and adjacent consumers using available tests. Compare baseline and post-change evidence. | UI_UX_TEST_REPORT.md |

Do not rewrite the application or replace its stack merely to improve UX. If runtime access is unavailable, produce a static audit with limitations.

## 4. Other common workflows

| Scenario | Steps in order | Starter prompt |
| --- | --- | --- |
| New feature in existing app | Inspect conventions → plan feature → approve → implement → focused test | Use using-uxp to plan [feature] in this repository; reuse existing patterns. Stop for approval before implementation. |
| Redesign a screen | Audit current journey → plan alternatives → approve → implement → test | Review [screen] and propose a redesign that preserves behavior and improves task completion. Do not edit yet. |
| Design-only request | Identify tasks → compare patterns → specify layout/states → review | Design [screen] with component rationale, interaction states and accessibility criteria. No source edits. |
| Design system creation | Inventory → token/component specification → approve → implement → verify | Use design-system-architect to define a reusable system compatible with [constraints]. |
| Design system migration | Inventory consumers → map old/new contracts → pilot → approved incremental migration → regression | Propose a migration without breaking existing consumers. Implement only the approved pilot. |
| UX audit only | Scope → inspect → evidence → prioritize → report | Use ui-ux-auditor to audit [scope] read-only and save the report to [destination]. |
| Accessibility only | Scope complete journeys → inspect → authorized manual/automated checks → report | Use accessibility-auditor to assess [journeys] against WCAG 2.2 AA; do not claim conformance from static checks. |
| Fix audit findings | Validate findings → approve IDs → implement → verify → report | Use ui-ux-remediator to fix [IDs] from [report] only. |
| Responsive improvement | Inspect layout/input needs → plan → approved changes → viewport/keyboard checks | Improve [screen] for supported viewport sizes and input modes without hiding essential functionality. |
| Localization | Identify supported locales → inspect formats/layout → approved changes → test | Review [journey] for actual supported locales, text expansion, direction and formatting. Do not assume a locale. |
| Forms and recovery | Trace input → validation → submit → failure/retry → test | Review [form] for labels, validation timing, input preservation, duplicate prevention and recovery. |
| Search and data views | Establish scope → inspect states → verify filters/selection → report | Review [data view] for applicable search, filters, sorting, selection, loading and empty states. |
| Small UI change | Inspect → scoped edit if authorized → focused verification | Change [label/control] as requested, preserve behavior and run focused checks. |
| Release readiness | Agree gates → execute available tests → review failures → report | Use ui-ux-tester to assess [release scope] against agreed acceptance criteria; report blockers and not-tested cases. |

## 5. Handoff and output

For substantial work ask for a workflow handoff with scope, selected skills, requirements/acceptance IDs, artifact locations, decisions, evidence, gate statuses and next actions. Save reports only to the requested destination; if file writing is unavailable, return Markdown inline. Do not commit, push or deploy unless authorized. A report is not a certification or release approval.

See [prompt library](sample-prompts.md) for all eight skills and [routing rules](../skills/using-uxp/references/workflows.md) for the governing workflow.
