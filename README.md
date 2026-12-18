# UXP — User Experience Powers

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/nileshgarje/ui-ux-architect)](https://github.com/nileshgarje/ui-ux-architect/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/nileshgarje/ui-ux-architect)](https://github.com/nileshgarje/ui-ux-architect/issues)
[![Agent Skills](https://img.shields.io/badge/Agent-Skills-555555)](https://agentskills.io/)

**The skills-first UI/UX engineering framework for AI coding agents.**

Plan · Design · Build · Audit · Fix · Verify

UXP coordinates seven specialist skills through `using-uxp`, a lightweight orchestration entry point. Inspired by composable engineering workflows such as [Superpowers](https://github.com/obra/superpowers), UXP focuses on user experience engineering and complements existing development methodologies.

Open-source, framework-independent **UI/UX engineering agent skills** for AI coding agents. Design accessible web interfaces, review existing codebases, identify usability and accessibility issues, and generate actionable Markdown audit reports with code evidence, severity and acceptance criteria.

Designed for web applications across regions, industries, audiences and technology stacks. Specialized patterns are conditional on established product requirements, not default features.

## Interactive UXP prompt generator

[View the standalone HTML generator](https://nileshgarje.github.io/ui-ux-architect/prompt-generator.html) or [download the HTML source](https://raw.githubusercontent.com/nileshgarje/ui-ux-architect/develop/docs/prompt-generator.html) (save as `prompt-generator.html` and open in a browser).

Choose from 15 scenarios, enter context and authorization, preview a generated prompt, copy it or save it as Markdown. No backend or external dependencies. GitHub's file viewer displays source; to run online, enable GitHub Pages for the develop branch and /docs folder. The expected Pages URL is https://nileshgarje.github.io/ui-ux-architect/prompt-generator.html once deployed; hosting has not been verified.

## Quick start with UXP

```bash
npx skills add nileshgarje/ui-ux-architect
```

Select `using-uxp` and the specialist skills you need. Then ask your agent: **Use using-uxp to plan, design and verify this feature.**

For the orchestration skill alone:

```bash
npx skills add nileshgarje/ui-ux-architect --skill using-uxp
```

The orchestrator routes work through available skills, scales effort to risk, respects authorization and records quality gate evidence. It includes a fallback when specialists are missing. Automatic activation depends on the host; no executable hooks or native plugins are included in this milestone.

- [Orchestration skill](skills/using-uxp/SKILL.md)
- [Routing and quality gates](skills/using-uxp/references/workflows.md)
- [Workflow handoff template](skills/using-uxp/references/handoff.md)

## Install the skills

Install any skill directly from GitHub with the [Skills CLI](https://github.com/vercel-labs/skills).

**UI/UX design and implementation:**

```bash
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-architect
```

**Repository UI/UX audit and report:**

```bash
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-auditor
```

**Select skills from the suite:**

```bash
npx skills add nileshgarje/ui-ux-architect
```

For global installation append `-g` to the command. Check available options using `npx skills add --help` if your CLI version differs.

**Design example:**

> Use ui-ux-architect to design and implement an accessible customer management screen. Reuse existing components, preserve business logic, cover interaction states and verify acceptance criteria.

**Audit example:**

> Use ui-ux-auditor to inspect the existing repository read-only and create UI_UX_AUDIT_REPORT.md, including verified strengths, findings with code paths and lines, risk severity, remediation, acceptance criteria and untested scenarios.

The repository follows the Agent Skills directory convention. End-to-end CLI installation and individual agent compatibility have not yet been verified.

## Eight skills — v4.1 development milestone

| Skill | Purpose | Deliverable |
| --- | --- | --- |
| [using-uxp](skills/using-uxp/SKILL.md) | Orchestration and quality gates | Workflow handoff |
| [ui-ux-architect](skills/ui-ux-architect/SKILL.md) | Design and implementation | Working interfaces |
| [ui-ux-auditor](skills/ui-ux-auditor/SKILL.md) | Repository UX audit | UI_UX_AUDIT_REPORT.md |
| [ui-ux-planner](skills/ui-ux-planner/SKILL.md) | Requirements, journeys, screen specifications | [UI_UX_SPECIFICATION.md template](skills/ui-ux-planner/references/template.md) |
| [design-system-architect](skills/design-system-architect/SKILL.md) | Tokens, themes, components and governance | [DESIGN_SYSTEM_SPECIFICATION.md template](skills/design-system-architect/references/template.md) |
| [accessibility-auditor](skills/accessibility-auditor/SKILL.md) | WCAG 2.2 AA evidence-based evaluation | [ACCESSIBILITY_AUDIT_REPORT.md template](skills/accessibility-auditor/references/template.md) |
| [ui-ux-remediator](skills/ui-ux-remediator/SKILL.md) | Approved fixes and regression verification | [UI_UX_REMEDIATION_REPORT.md template](skills/ui-ux-remediator/references/template.md) |
| [ui-ux-tester](skills/ui-ux-tester/SKILL.md) | Interaction, visual regression and acceptance testing | [UI_UX_TEST_REPORT.md template](skills/ui-ux-tester/references/template.md) |

Install a specific skill:

```bash
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-planner
npx skills add nileshgarje/ui-ux-architect --skill design-system-architect
npx skills add nileshgarje/ui-ux-architect --skill accessibility-auditor
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-remediator
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-tester
```

Each skill includes local standards and can be installed independently. For all skills, use the Skills CLI selection prompt or check your CLI version's all-skills option.

## Engineering lifecycle

Plan requirements → establish design system → design and implement → audit UX and accessibility → remediate approved findings → test and verify.

- Planner: “Turn these requirements into screen specifications, action/state matrices and traceable acceptance criteria.”
- Design system architect: “Inventory existing tokens and components; propose a compatible semantic token system and migration plan.”
- Accessibility auditor: “Evaluate representative complete journeys against WCAG 2.2 AA; distinguish static evidence from actual assistive technology tests.”
- Remediator: “Implement the approved audit findings, preserve business logic, and report regression checks and residual risks.”
- Tester: “Execute available acceptance tests for core workflows, keyboard interaction and responsive behavior; report failures and untested cases.”

Planning and audits do not authorize implementation. Remediation requires approved scope. Testing must distinguish actual execution from static inspection.

## How to use UXP — step by step

1. Open your project directory and run the installation command above.
2. Select using-uxp and the required specialist skills (all eight for the complete suite).
3. Open your coding agent and confirm skill discovery.
4. Provide requirements, repository scope, existing conventions, constraints and authorization.
5. Invoke using-uxp or a specific skill using the examples below.
6. Review plans or audit reports before authorizing changes; verify actual test evidence before completion.

### Choose your workflow

| Scenario | Recommended sequence | Starter prompt |
| --- | --- | --- |
| New application | Planner → Design System (if needed) → Architect → Auditor → Remediator (approved findings) → Tester | Use using-uxp to plan a new application from these requirements. Stop for approval before implementation. |
| Existing application | Auditor → Accessibility Auditor (as relevant) → Planner → Remediator → Tester | Use using-uxp to audit this repository read-only and propose prioritized improvements. |
| New feature | Planner → Architect → Tester | Plan [feature] using existing conventions, then implement only the approved scope. |
| Redesign | Auditor → Planner → Architect → Tester | Review [screen] and propose a redesign preserving existing behavior. |
| Design system | Design System Architect → Architect → Tester | Define compatible tokens and component contracts; no implementation until approved. |
| Accessibility audit | Accessibility Auditor | Evaluate [journeys] against applicable WCAG 2.2 AA criteria and report evidence. |
| Approved fixes | Remediator → Tester | Fix approved findings [IDs] only and verify regressions. |
| Release assessment | Tester → Auditor as needed | Assess [scope] against agreed acceptance criteria and report blockers. |
| Minor UI change | Architect → Focused verification | Make [requested change] and verify affected behavior without expanding scope. |

### Detailed guides

- [Step-by-step usage guide](docs/usage-guide.md): greenfield, brownfield, design-only, audits, migrations, responsive, localization, forms, data views and release assessment.
- [Sample prompt library](docs/sample-prompts.md): all eight skills, reusable request template and follow-up prompts.

The sequences are recommendations, not automatic execution. Adapt to risk, available skills and authorization. Reports are illustrative deliverables, not evidence of completed tests.

## Why use these skills?

AI-generated interfaces can look polished while missing loading states, keyboard navigation, validation, permissions, error recovery or real business workflows. This skill helps agents consider the complete user experience, not just the happy path.

- **Design:** select suitable page layouts, navigation, forms, tables, dialogs and interaction patterns.
- **Implement:** reuse existing components, protect user input and preserve business contracts.
- **Audit:** review existing repositories with reproducible evidence, risk severity and recommended changes.
- **Verify:** distinguish tested, failed, untested and inapplicable scenarios before release.

## What is included?

| Area | Coverage |
| --- | --- |
| UI/UX architecture | Information architecture, visual hierarchy, page anatomy, responsive layouts |
| Interaction design | Action hierarchy, loading, empty states, notifications, errors, undo, confirmations |
| Design system patterns | Forms, comboboxes, data grids, master-detail views, drawers, dialogs, trees, wizards |
| Accessibility (a11y) | WCAG 2.2 AA baseline, keyboard interaction, focus, contrast and accessible semantics |
| Context-specific UX | Applicable record operations, workflows, bulk actions, reporting, filters, concurrency and permissions |
| Frontend quality | Performance, resilience, localization, personalization and usability testing |
| AI agent workflows | Design and implementation, UX review, acceptance verification |
| Repository UX auditing | Read-only code inspection, scoped coverage, evidence-linked findings, severity/confidence, audit report templates |

## Explore foundation skills

| Resource | Description |
| --- | --- |
| [UI/UX Architect SKILL.md](skills/ui-ux-architect/SKILL.md) | Design, implement and improve application UI/UX |
| [UI/UX Auditor SKILL.md](skills/ui-ux-auditor/SKILL.md) | Audit an existing repository and generate a report |
| [Audit methodology](skills/ui-ux-auditor/references/audit-methodology.md) | Evidence classification, severity, coverage and audit criteria |
| [Report template](skills/ui-ux-auditor/references/report-template.md) | Reusable structured Markdown audit report |
| [Audit intake](skills/ui-ux-auditor/references/repository-intake.md) | Scope, inspection inputs and completion checklist |
| [UI/UX standards](skills/ui-ux-architect/references/standards.md) | 23-section master standard |
| [Component patterns](skills/ui-ux-architect/references/component-patterns.md) | Technology-independent component decision guidance |
| [Interaction rules](skills/ui-ux-architect/references/rules.md) | Mandatory guardrails |
| [Design workflow](skills/ui-ux-architect/references/workflows/ui-ux-design.md) | Plan and implement screens |
| [Review workflow](skills/ui-ux-architect/references/workflows/ui-ux-review.md) | Audit existing interfaces |
| [Acceptance workflow](skills/ui-ux-architect/references/workflows/ui-ux-acceptance.md) | Verify release readiness |
| [Sources](skills/ui-ux-architect/references/sources.md) | Reference guidance and attribution |

## Example prompts

**Design a dashboard:** “Use ui-ux-architect to design an analytics dashboard with meaningful filters, accessible charts, loading and empty states.”

**Improve a form:** “Review this form for validation timing, error recovery, keyboard accessibility and unnecessary fields. Preserve existing business logic.”

**Audit an existing repository:** “Use ui-ux-auditor to inspect our frontend repository and produce UI_UX_AUDIT_REPORT.md with findings prioritized by severity, exact file references, evidence, fixes, acceptance criteria and test coverage.”

**Audit a data grid:** “Use ui-ux-auditor to review selection, sorting, filtering, pagination, bulk actions, responsive behavior and permission states. Distinguish code observations from runtime tests.”

**Release review:** “Run the acceptance workflow for the changed screens and report evidence, failures and untested scenarios.”

## Framework and agent compatibility

All eight skills are independent of Angular, React, Vue, Svelte, Next.js, Tailwind CSS, shadcn/ui, Material UI and other frontend frameworks or component libraries. It does not require replacing your existing design system.

Intended for Agent Skills-compatible coding assistants such as Claude Code, Codex, Cursor and other agents supported by the Skills CLI. These are intended usage targets, not a tested compatibility matrix.

### Google Antigravity integration

Optional [Antigravity rules and workflows](integrations/antigravity/.agent) can be copied into your project's `.agent` directory. Configure activation according to your agent version. Installing the portable skill does not automatically activate these separate project rules.

## What an audit report contains

The auditor reports the inspected repository revision and routes, audit method and coverage, verified strengths, prioritized issues, affected paths/lines, severity and confidence, suggested fixes, testable acceptance criteria, remaining unknowns and verification actions. **Static code review alone does not prove rendered behavior or WCAG conformance.** The auditor will mark runtime checks as not tested if browser/runtime access is unavailable. Source files remain unchanged unless you separately request remediation.

See the [report format](skills/ui-ux-auditor/references/report-template.md) and [auditor workflow](skills/ui-ux-auditor/SKILL.md).

## Design principles and references

The suite draws on enterprise design guidance including Clarity, WCAG, WAI-ARIA Authoring Practices and usability heuristics. It does not copy a design system's visual identity or require its implementation APIs. See [source notes](skills/ui-ux-architect/references/sources.md).

## Contributing

Suggestions for interaction patterns, repository audit methods, accessibility improvements, context-specific UX and testable acceptance criteria are welcome. Open an [issue](https://github.com/nileshgarje/ui-ux-architect/issues/new) or see [CONTRIBUTING.md](CONTRIBUTING.md). If the skill helps your project, consider starring the repository.

## License

[MIT License](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for version history.

## Universal core and context-aware specialization
UXP does not prescribe any country, locale, currency, industry, business model, framework or component library. Use existing conventions and established requirements; activate specialized guidance only when relevant. See [context and specialization](skills/using-uxp/references/context.md). WCAG 2.2 AA remains a proposed accessibility baseline, not a jurisdiction-specific legal determination.
