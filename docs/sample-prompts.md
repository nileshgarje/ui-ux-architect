# UXP sample prompt library

Copy a prompt and replace bracketed placeholders. These are examples, not observed agent outputs.

| Skill | Use case | Sample prompt | Output |
| --- | --- | --- | --- |
| using-uxp | End-to-end | Use using-uxp to coordinate [task]. Identify relevant skills, context and scope; stop at authorization boundaries and report quality gates. | Handoff |
| using-uxp | Quick change | Use using-uxp for this small change [request]. Avoid unnecessary planning and verify only affected behavior. | Focused verification |
| ui-ux-planner | New app | Translate [requirements] into journeys, screen IDs, action/state matrices and acceptance criteria. Do not implement. | UI_UX_SPECIFICATION.md |
| ui-ux-planner | Existing feature | Inspect [feature] and propose a compatible improvement specification with assumptions and traceability. | UI_UX_SPECIFICATION.md |
| design-system-architect | New system | Define semantic tokens, component anatomy, variants, states, accessibility and governance for [requirements]. | DESIGN_SYSTEM_SPECIFICATION.md |
| design-system-architect | Existing system | Inventory tokens and components; identify duplication and propose incremental migration with compatibility checks. | DESIGN_SYSTEM_SPECIFICATION.md |
| ui-ux-architect | Implementation | Implement approved [specification] within [scope]. Reuse components and preserve contracts; verify applicable states. | Working interfaces |
| ui-ux-architect | Design only | Propose page structure, component choices and interaction contracts for [task]. No code changes. | Design proposal |
| ui-ux-auditor | Full repo | Audit [repository/revision] read-only. Include scope, evidence paths/lines, severity, confidence, fixes and acceptance criteria. | UI_UX_AUDIT_REPORT.md |
| ui-ux-auditor | Targeted audit | Review [route/component] for usability, state completeness and recovery. Distinguish static observations from runtime tests. | Scoped audit |
| accessibility-auditor | Full journey | Evaluate [journeys] against applicable WCAG 2.2 AA criteria; report exact criteria, evidence and untested areas. | ACCESSIBILITY_AUDIT_REPORT.md |
| accessibility-auditor | Keyboard/focus | Inspect [dialog/form] for keyboard access, focus order, focus return, accessible names and announcements. | Scoped accessibility report |
| ui-ux-remediator | Approved fixes | Implement findings [IDs] from [report] only; preserve logic, run available regression checks and record residual risk. | UI_UX_REMEDIATION_REPORT.md |
| ui-ux-remediator | Plan only | Validate [findings] against current code and propose a fix sequence. Do not edit source until approved. | Remediation plan |
| ui-ux-tester | Acceptance | Execute authorized tests for [acceptance IDs], including negative and recovery paths. Record expected/actual and evidence. | UI_UX_TEST_REPORT.md |
| ui-ux-tester | Regression | Compare [baseline] and [revision] for changed journeys and adjacent consumers. Do not silently update visual baselines. | UI_UX_TEST_REPORT.md |

## Reusable request structure

```text
Use using-uxp for [goal].
Context: [users, tasks, requirements, supported locales/devices].
Repository: [path/revision], scope: [routes/components].
Constraints: [existing stack, business rules, accessibility, privacy].
Authorization: [plan/audit only OR implement specified scope].
Verification: [available runtime/test tools and acceptance criteria].
Output: [report destination or inline].
Report assumptions, evidence, blockers and not-tested scenarios.
```

## Follow-up prompts

| Situation | Prompt |
| --- | --- |
| Review plan | Compare the specification with the original requirements; identify gaps and unresolved decisions. |
| Approve scope | Implement only [screen IDs or finding IDs] from the approved plan. |
| Request evidence | Show exact evidence for each finding and distinguish observed behavior from inference. |
| Missing runtime | Continue with static inspection and list runtime checks to perform later. |
| Verify fixes | Re-test [IDs] and report pass, fail, not tested or not applicable with evidence. |
| Stop work | Stop implementation and summarize current changes, unresolved risks and next actions. |

See [step-by-step usage guide](usage-guide.md).
