---
name: accessibility-auditor
description: Audit web application accessibility against WCAG 2.2 AA using source inspection, keyboard navigation, focus, accessible names, semantics, contrast, reflow and assistive technology testing when available. Produce evidence-based a11y findings and remediation criteria without claiming certification.
---

# Accessibility Auditor

Read [local standards](references/standards.md) and [deliverable template](references/template.md). Use the existing stack and product conventions. Distinguish evidence from assumptions, respect access limits, and never expose secrets or personal data in reports.

## Workflow
1. Record revision, scope, representative pages, complete processes, environments, browsers and assistive technology availability. Read official WCAG 2.2 and APG references when accessible; identify unavailable criteria/evidence.
2. Inspect semantics, landmarks, headings, labels, accessible names, role/value/state, reading order, status announcements and custom widgets. Native controls preferred when appropriate.
3. When runtime access is authorized, test keyboard-only journeys (Tab/Shift+Tab, Enter/Space, Escape and pattern-specific keys), focus visibility/order, traps, dialogs and focus restoration. Record actual steps.
4. Measure contrast for actual rendered foreground/background pairs, zoom/reflow, text spacing, target size, pointer alternatives and reduced motion as applicable. WCAG thresholds have exceptions; verify the relevant criterion before claiming failure.
5. Inspect forms, errors, redundant entry, authentication, dragging alternatives, focus not obscured, media alternatives and time limits. Evaluate complete processes, not isolated components.
6. Run available automated checks only in a safe authorized environment. Record tool/version/rules/results; manually validate findings. Screen reader tests require actual assistive technology; DOM inspection is not equivalent.
7. Map each supported finding to exact WCAG success criterion and level, evidence, affected users, severity, confidence, remediation and retest. Mark untested criteria and applicability explicitly.
8. Deliver report. Do not edit source or certify conformance from a sample or automated scan.
## Baselines
WCAG 2.2 AA includes applicable A and AA criteria. Normal text contrast generally 4.5:1, large text 3:1; relevant non-text contrast 3:1. Reflow at equivalent 320 CSS px width and target size 24 by 24 CSS px have criterion-specific exceptions. Verify definitions and exceptions against the normative text.
References: https://www.w3.org/TR/WCAG22/ ; https://www.w3.org/WAI/WCAG22/Understanding/ ; https://www.w3.org/WAI/ARIA/apg/ ; https://www.w3.org/WAI/test-evaluate/ . APG is informative, not a conformance standard.

## Deliverable
Produce `ACCESSIBILITY_AUDIT_REPORT.md` using the local template in the requested destination, or inline if file writing is unavailable. Do not write reports into the target repository unless requested. State evidence, decisions, limitations and untested items. This skill works independently of other skills.
