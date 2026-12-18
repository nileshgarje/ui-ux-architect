# UI/UX Architect & Auditor — Agent Skills for AI Coding Agents

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/nileshgarje/ui-ux-architect)](https://github.com/nileshgarje/ui-ux-architect/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/nileshgarje/ui-ux-architect)](https://github.com/nileshgarje/ui-ux-architect/issues)
[![Agent Skills](https://img.shields.io/badge/Agent-Skills-555555)](https://agentskills.io/)

**Build usable, accessible, consistent web applications with AI.**

Open-source, framework-independent **UI/UX architect and repository auditor agent skills** for AI coding agents. Design accessible web interfaces, review existing codebases, identify usability and accessibility issues, and generate actionable Markdown audit reports with code evidence, severity and acceptance criteria.

Designed for SaaS products, ERP and CRM applications, admin panels, dashboards, business software and data-intensive web applications.

## Install the skills

Install either skill directly from GitHub with the [Skills CLI](https://github.com/vercel-labs/skills).

**UI/UX design and implementation:**

```bash
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-architect
```

**Repository UI/UX audit and report:**

```bash
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-auditor
```

**Install both:**

```bash
npx skills add nileshgarje/ui-ux-architect
```

For global installation append `-g` to the command. Check available options using `npx skills add --help` if your CLI version differs.

**Design example:**

> Use ui-ux-architect to design and implement an accessible customer management screen. Reuse existing components, preserve business logic, cover interaction states and verify acceptance criteria.

**Audit example:**

> Use ui-ux-auditor to inspect the existing repository read-only and create UI_UX_AUDIT_REPORT.md, including verified strengths, findings with code paths and lines, risk severity, remediation, acceptance criteria and untested scenarios.

The repository follows the Agent Skills directory convention. End-to-end CLI installation and individual agent compatibility have not yet been verified.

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
| Enterprise UX | CRUD, approvals, bulk operations, reporting, filters, concurrency and permissions |
| Frontend quality | Performance, resilience, localization, personalization and usability testing |
| AI agent workflows | Design and implementation, UX review, acceptance verification |
| Repository UX auditing | Read-only code inspection, scoped coverage, evidence-linked findings, severity/confidence, audit report templates |

## Explore both skills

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

**Design a dashboard:** “Use ui-ux-architect to design an enterprise analytics dashboard with meaningful filters, accessible charts, loading and empty states.”

**Improve a form:** “Review this form for validation timing, error recovery, keyboard accessibility and unnecessary fields. Preserve existing business logic.”

**Audit an existing repository:** “Use ui-ux-auditor to inspect our frontend repository and produce UI_UX_AUDIT_REPORT.md with findings prioritized by severity, exact file references, evidence, fixes, acceptance criteria and test coverage.”

**Audit a data grid:** “Use ui-ux-auditor to review selection, sorting, filtering, pagination, bulk actions, responsive behavior and permission states. Distinguish code observations from runtime tests.”

**Release review:** “Run the acceptance workflow for the changed screens and report evidence, failures and untested scenarios.”

## Framework and agent compatibility

Both skills are independent of Angular, React, Vue, Svelte, Next.js, Tailwind CSS, shadcn/ui, Material UI and other frontend frameworks or component libraries. It does not require replacing your existing design system.

Intended for Agent Skills-compatible coding assistants such as Claude Code, Codex, Cursor and other agents supported by the Skills CLI. These are intended usage targets, not a tested compatibility matrix.

### Google Antigravity integration

Optional [Antigravity rules and workflows](integrations/antigravity/.agent) can be copied into your project's `.agent` directory. Configure activation according to your agent version. Installing the portable skill does not automatically activate these separate project rules.

## What an audit report contains

The auditor reports the inspected repository revision and routes, audit method and coverage, verified strengths, prioritized issues, affected paths/lines, severity and confidence, suggested fixes, testable acceptance criteria, remaining unknowns and verification actions. **Static code review alone does not prove rendered behavior or WCAG conformance.** The auditor will mark runtime checks as not tested if browser/runtime access is unavailable. Source files remain unchanged unless you separately request remediation.

See the [report format](skills/ui-ux-auditor/references/report-template.md) and [auditor workflow](skills/ui-ux-auditor/SKILL.md).

## Design principles and references

The skill draws on enterprise design guidance including Clarity, WCAG, WAI-ARIA Authoring Practices and usability heuristics. It does not copy a design system's visual identity or require its implementation APIs. See [source notes](skills/ui-ux-architect/references/sources.md).

## Contributing

Suggestions for interaction patterns, repository audit methods, accessibility improvements, enterprise UX and testable acceptance criteria are welcome. Open an [issue](https://github.com/nileshgarje/ui-ux-architect/issues/new) or see [CONTRIBUTING.md](CONTRIBUTING.md). If the skill helps your project, consider starring the repository.

## License

[MIT License](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for version history.
