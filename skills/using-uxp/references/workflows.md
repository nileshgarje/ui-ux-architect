# UXP routing and quality gates

| Intent | Specialist sequence |
| --- | --- |
| New feature | ui-ux-planner → ui-ux-architect → ui-ux-tester |
| Redesign | ui-ux-auditor → ui-ux-planner → ui-ux-architect → ui-ux-tester |
| Design system | design-system-architect → ui-ux-architect (if authorized) → ui-ux-tester |
| Repository review | ui-ux-auditor; accessibility-auditor for deeper evaluation |
| Accessibility review | accessibility-auditor |
| Approved fixes | ui-ux-remediator → ui-ux-tester |
| Release assessment | ui-ux-tester; ui-ux-auditor for unresolved UX risks |
| Minor UI edit | ui-ux-architect → focused verification |

Use [context and specialization](context.md) to determine applicability before routing. Arrows describe recommended handoffs, not automatic execution. Stop at the user's authorization boundary. Reuse existing plans and reports. Iterate when evidence invalidates a decision.

## Gates
| Gate | Evidence required when applicable |
| --- | --- |
| Requirements | Scope, roles, primary tasks, business constraints, acceptance criteria |
| Design | Appropriate components, action hierarchy, state and recovery contracts |
| Implementation | Real controls, preserved contracts, no unrelated changes |
| Accessibility | Semantics, keyboard/focus, contrast and applicable WCAG checks; actual runtime evidence distinguished |
| Interaction | Loading, empty, error, retry, permissions, duplicate prevention and unsaved work as relevant |
| Verification | Actual commands/results or explicit not-tested status, residual risks |

Use pass/fail/not tested/not applicable. A gate is not a release approval. Do not block reporting of partial work.

## Standalone fallback
If a specialist is unavailable, inspect relevant requirements and code, map tasks and states, reuse components, check accessible names and keyboard behavior, preserve data and business logic, and report evidence with limitations. For audit findings record ID, location, impact, severity, confidence, fix and acceptance test. For testing record expected/actual, environment and execution status. For planning record screen/action IDs, assumptions and acceptance criteria. For design systems record semantic tokens, component contracts and migration constraints. Do not claim specialist-level coverage or WCAG conformance.

Install missing skills using: `npx skills add nileshgarje/ui-ux-architect --skill <skill-name>`. Host discovery and activation vary.
