# UI/UX Architect — Agent Skill for AI Coding Agents

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/nileshgarje/ui-ux-architect)](https://github.com/nileshgarje/ui-ux-architect/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/nileshgarje/ui-ux-architect)](https://github.com/nileshgarje/ui-ux-architect/issues)
[![Agent Skills](https://img.shields.io/badge/Agent-Skills-555555)](https://agentskills.io/)

**Build usable, accessible, consistent web applications with AI.**

An open-source, framework-independent UI/UX design and frontend architecture skill for AI coding agents. Give your agent practical design system guidance, user interaction standards, enterprise UX patterns, component selection rules, accessibility requirements and repeatable design, review and acceptance workflows.

Designed for SaaS products, ERP and CRM applications, admin panels, dashboards, business software and data-intensive web applications.

## Quick start

Install with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-architect
```

Install globally:

```bash
npx skills add nileshgarje/ui-ux-architect --skill ui-ux-architect -g
```

Then ask your agent:

> Use the ui-ux-architect skill to design and implement an accessible customer management screen. Reuse existing components, preserve business logic, cover interaction states and verify acceptance criteria.

The repository follows the Agent Skills directory convention. End-to-end CLI installation and individual agent compatibility have not yet been verified.

## Why use this skill?

AI-generated interfaces can look polished while missing loading states, keyboard navigation, validation, permissions, error recovery or real business workflows. This skill helps agents consider the complete user experience, not just the happy path.

- **Design:** select suitable page layouts, navigation, forms, tables, dialogs and interaction patterns.
- **Implement:** reuse existing components, protect user input and preserve business contracts.
- **Audit:** identify usability, accessibility and consistency gaps with actionable acceptance criteria.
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

## Explore the skill

| Resource | Description |
| --- | --- |
| [SKILL.md](skills/ui-ux-architect/SKILL.md) | Agent entry point and operating method |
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

**Audit a data grid:** “Review selection, sorting, filtering, pagination, bulk actions, responsive behavior and permission states using the UI/UX review workflow.”

**Release review:** “Run the acceptance workflow for the changed screens and report evidence, failures and untested scenarios.”

## Framework and agent compatibility

The guidance is independent of Angular, React, Vue, Svelte, Next.js, Tailwind CSS, shadcn/ui, Material UI and other frontend frameworks or component libraries. It does not require replacing your existing design system.

Intended for Agent Skills-compatible coding assistants such as Claude Code, Codex, Cursor and other agents supported by the Skills CLI. These are intended usage targets, not a tested compatibility matrix.

### Google Antigravity integration

Optional [Antigravity rules and workflows](integrations/antigravity/.agent) can be copied into your project's `.agent` directory. Configure activation according to your agent version. Installing the portable skill does not automatically activate these separate project rules.

## Design principles and references

The skill draws on enterprise design guidance including Clarity, WCAG, WAI-ARIA Authoring Practices and usability heuristics. It does not copy a design system's visual identity or require its implementation APIs. See [source notes](skills/ui-ux-architect/references/sources.md).

## Contributing

Suggestions for interaction patterns, accessibility improvements, enterprise UX and testable acceptance criteria are welcome. Open an [issue](https://github.com/nileshgarje/ui-ux-architect/issues/new) or see [CONTRIBUTING.md](CONTRIBUTING.md). If the skill helps your project, consider starring the repository.

## License

[MIT License](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for version history.
