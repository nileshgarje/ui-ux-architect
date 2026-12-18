# Web Application UI/UX & User Interaction Standards

Version 3.1 — region-, industry-, domain- and technology-neutral standard

## 1. Purpose and governance
Apply to the design, implementation and review of web applications. MUST denotes a required outcome; SHOULD denotes a recommended default with documented exceptions; MAY denotes optional capability. Apply only relevant patterns. Establish audience, tasks, product domain, supported locales, devices, risk, existing technology and applicable obligations from evidence. Do not assume any country, industry, business model or implementation stack. Examples are illustrative, not mandatory features. Product requirements may override defaults, but not applicable accessibility, security, privacy or data integrity obligations. Record exceptions, rationale, owner and review date. Inspect existing patterns and reuse accessible components; preserve business rules and data contracts. Never fabricate data, progress or outcomes. Decorative icons are permitted; every interactive control MUST work as advertised.

## 2. Universal experience principles
- Make system status, current context, available actions and consequences understandable.
- Prefer recognition over recall, progressive disclosure, predictable behaviour and minimal cognitive load.
- Prevent errors, preserve user control and provide safe recovery. Avoid repeated data entry and unnecessary interruptions.
- Support first-time and expert users without making advanced features mandatory.

## 3. Information architecture and navigation
- Establish consistent application identity, navigation, page titles, hierarchy and contextual actions. Use breadcrumbs for meaningful hierarchy, not every screen.
- Support deep links, browser Back/Forward, meaningful document titles and direct access subject to authorization.
- Preserve relevant filters, sorting, pagination, grouping, scroll and selections when returning. Scope persistence to user, workspace and dataset; invalidate stale selections.
- Clearly communicate organization, account, workspace or other relevant context. Confirm context switches only when risk or unsaved work warrants it.

## 4. Visual design and layout
- Use consistent typography, spacing, alignment, component sizing, semantic colours, icons and elevation. Define reusable design tokens without prescribing a framework.
- Establish clear visual hierarchy and one dominant action per task context where practical. Do not rely on colour alone.
- Support content expansion, long labels, localization, zoom, light/dark themes if offered and variable data density. Do not truncate essential information without accessible disclosure.

## 5. Actions and component states
- Use meaningful action verbs and distinguish primary, secondary, tertiary and destructive actions. Icon-only actions need accessible names; tooltips are supplementary.
- Define applicable default, hover, focus, pressed, selected, expanded, collapsed, disabled, read-only, invalid, loading, saving and completed states.
- Prevent duplicate submissions while pending without blocking unrelated work. Restore controls when safe. Critical operations require server-side duplicate protection.
- Explain temporarily unavailable actions when useful. Hide irrelevant unauthorized actions where appropriate; enforce authorization independently of the UI.

## 6. Feedback, loading and empty states
- Provide truthful, proportionate feedback. Prefer inline feedback for local issues, banners for persistent issues, toasts for brief noncritical updates and summaries for bulk work.
- Confirm success only when established; distinguish accepted, queued, running and completed operations.
- Use skeletons, retained content, inline indicators or progress bars as appropriate. Show percentages only from actual progress. Avoid unnecessary flashes and layout shifts.
- Distinguish first-use empty, no search matches, restricted access, unavailable data and failure. Provide a relevant next action without revealing restricted information.
- Announce important status changes accessibly without unnecessarily moving focus. Keep actionable errors available until resolved or dismissed.

## 7. Errors, recovery and connectivity
- Explain what failed and what the user can do next in plain language. Keep sensitive technical details out of messages; offer a safe reference ID where useful.
- Preserve valid input on recoverable failure. Retry only when safe; distinguish failed requests from unknown outcomes and verify status before repeating consequential operations.
- Communicate offline, reconnecting and stale data states when relevant. Never claim offline saving unless supported. Reconcile pending changes after reconnection.
- Prevent stale responses from replacing newer results. Keep related views and totals synchronized; mark optimistic updates and reconcile or roll back on failure.

## 8. Confirmation, undo and unsaved work
- Match confirmation friction to risk, reversibility and scope. Routine reversible actions SHOULD avoid confirmation; high-risk irreversible actions MUST explain consequences and scope.
- Use explicit labels such as Delete record and Keep record. Offer Undo where genuinely supported and explain any time limit.
- Detect meaningful unsaved changes. Protect work on navigation, overlay dismissal and context switches; offer Save, Discard and Stay where applicable. Do not warn for unchanged forms.
- Distinguish draft, saving, saved and save-failed states. Autosave must not imply final submission or approval.

## 9. Forms and validation
- Provide persistent associated labels, meaningful grouping, required/optional cues, instructions and safe defaults. Placeholders do not replace labels.
- Choose controls by task and data: radio for small exclusive sets, checkbox for independent choices, switch for immediate binary settings, combobox for searchable selection, numeric input for precision, slider for approximate values.
- Support appropriate autofill, paste, input methods, manual date entry and locale-aware formats. Avoid arbitrary input restrictions.
- Validate at useful moments, not before users have a reasonable chance to complete input. Display field errors and a summary for complex forms; help users reach invalid fields. Validate authoritative rules on submission as well.
- Preserve entered values, distinguish read-only from disabled, manage conditional fields and dependencies without silent data loss. Explain calculated values and units.
- Multi-step forms SHOULD show progress, permit safe backward navigation and preserve completed steps. Review consequential submissions before commitment where appropriate.

## 10. Search, selection, filters and sorting
- Distinguish global and local search, define scope and matching rules, support clearing, keyboard navigation, loading, no matches and failure.
- Use validated selection for references requiring a canonical record identifier; store identifiers rather than display labels. Support progressive retrieval, dependent selections and authorized add/edit where appropriate.
- Support combined filters, active filter indicators, clear/reset, meaningful defaults and pending versus applied state. Validate dependent selections. Avoid stale responses.
- Provide saved views, multi-column sorting and shareable state when justified and safe. Preserve context during drill-down. Exports must clearly reflect applied scope and ordering.

## 11. Data tables, grids and reporting (where applicable)
- Provide meaningful headers, units, consistent numeric alignment, sorting state, accessible row/column relationships and appropriate pagination or incremental loading.
- Distinguish row navigation, selection and editing. Show selected count and scope; distinguish select page from select all matching records. Revalidate selection before consequential bulk actions.
- Support grouping, group counts, subtotals, per-group and global expansion where useful. Distinguish page totals from full dataset totals.
- Offer column visibility, resizing, ordering, sticky headers and frozen columns for complex grids when justified. Preserve preferences safely. Provide access to truncated values.
- Inline edits need clear edit/save/cancel states, validation and conflict handling. Avoid sacrificing keyboard and assistive technology access for rendering efficiency.
- Charts need clear units, labels, legends, time ranges, accessible summaries or data alternatives, and truthful scales. Distinguish missing data from zero.

## 12. Dialogs, drawers, menus and overlays
- Use full pages for complex tasks; dialogs for focused tasks; drawers for contextual work; popovers for compact options; tooltips for supplementary guidance only.
- Provide clear titles, labelled actions and accessible names. Modal focus stays within the modal and returns to a logical location on close. Nonmodal overlays must not trap focus.
- Escape and outside dismissal should work when safe; protect unsaved work. Avoid nested overlays and off-screen content. Provide keyboard/touch alternatives to hover.

## 13. Record lifecycle and workflows (where applicable)
- Define allowed transitions and available actions by record status, permissions and business rules. Distinguish draft, submitted, approved, rejected, archived and other applicable states.
- Provide appropriate create, view, edit, duplicate, archive, restore and delete patterns. Clarify whether duplication includes related data.
- Show current workflow stage, pending responsibility, history, permitted next steps and consequences. Support reasons, comments, reassignment and escalation where required.
- For concurrent editing, detect conflicts when integrity requires it; preserve work and provide safe reload, compare or merge options. Never silently overwrite protected changes.

## 14. Long-running operations, files and bulk work (where applicable)
- Show queued/running/completed/failed/cancelled status and actual progress where known. Support cancellation only if meaningful; explain whether partial work remains.
- Provide completion summaries and identify successful, failed and skipped items. Retry only eligible failures without duplicating successful work. Provide authorized error reports.
- Explain file types, limits, counts, upload progress, scanning status, duplicates, previews, removal and safe retry. Provide a file picker alternative to drag-and-drop.
- Exports must state format, scope, applied filters, sorting and grouping where supported. Distinguish file generation from download initiation and completion. Protect sensitive exports.

## 15. Accessibility
- Adopt WCAG 2.2 AA as the proposed baseline, including all applicable success criteria, not only the examples below. Test keyboard and assistive technology use.
- Normal text contrast at least 4.5:1, large text 3:1, applicable non-text contrast 3:1, subject to WCAG exceptions. Do not use colour alone.
- Support logical focus order, visible unobscured focus, appropriate Enter/Space/Escape behaviour, accessible names, roles, states and status announcements. Avoid keyboard traps.
- Support 200% text resizing and reflow at 320 CSS pixels subject to applicable exceptions. Minimum pointer targets 24 by 24 CSS pixels subject to WCAG exceptions; prefer 44 by 44 for touch.
- Provide alternatives to dragging and complex gestures, reduced-motion support, meaningful text alternatives, captions/transcripts where applicable and accessible authentication. Avoid unnecessary time limits; handle required limits accessibly.

## 16. Responsive and adaptive interaction
- Design for available space and input modality, not device names alone. Support touch, pointer and keyboard. Avoid clipped overlays, inaccessible actions and unintended horizontal page scrolling.
- Adapt navigation, forms, tables and dialogs appropriately. Preserve essential data relationships; horizontal scrolling may be appropriate for genuinely two-dimensional data.
- Test orientation changes, virtual keyboards, zoom, long content and safe viewport boundaries. Do not hide essential functionality solely because the screen is small.

## 17. Content, localization and data presentation
- Use consistent plain-language terminology, sentence case where appropriate, specific action labels and actionable errors. Avoid blame, unexplained jargon and misleading urgency.
- Support locale-specific dates, time zones, currencies, number separators, pluralization, text expansion and right-to-left layouts when required. Distinguish zero, missing, unknown and not applicable.
- Define units, precision and rounding by domain. Preserve canonical values and round only for presentation unless business rules require otherwise. Never double-scale.
- Date presets MAY include Today, Yesterday, week/month/quarter/year to date, previous periods, rolling windows and custom ranges. Define inclusive boundaries, time zone and applicable calendar or reporting-period rules.
- Apply number scaling, precision, rounding and aggregation only where justified by data semantics and established product requirements. Label units and scope; do not impose fixed decimal counts or regional grouping conventions.
- Do not assume a country, language, currency, time zone, calendar, measurement system, name/address structure, telephone format, workweek or text direction. Use supported locales and user preferences; preserve existing conventions when requirements are unknown and document material assumptions.
- Apply specialized workflows, terminology and jurisdiction-specific obligations only when established by the application context. Do not introduce them merely because examples appear in guidance.

## 18. Authentication, privacy and trust
- Provide clear sign-in, recovery, MFA, sign-out, session expiry and access-denied flows. Preserve unfinished work and intended destination only where secure and permitted.
- Explain sensitive actions and data collection at the point of need. Request only necessary information; mask sensitive values appropriately and avoid exposing them in URLs, notifications or logs.
- Enforce permissions server-side; recheck on consequential operations. Handle permission changes safely. Avoid revealing existence of restricted resources.
- Use transparent consent and preference controls; avoid deceptive defaults, hidden costs, forced consent and unnecessary friction in cancellation.

## 19. Performance and resilience
- Provide immediate meaningful acknowledgement of input; keep unrelated interactions responsive during background work. Avoid unnecessary layout movement, repeated requests and excessive loading indicators.
- Recommended real-user targets at the 75th percentile: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1. Measure representative devices and networks; define product-specific budgets and monitor regressions.
- Define supported browsers and devices; test slow networks, interruptions, refresh, multiple tabs, expired sessions and stale data.

## 20. Productivity, onboarding and help
- Provide contextual guidance, useful first-use states and optional onboarding. Do not repeatedly interrupt experienced users.
- Support discoverable keyboard shortcuts, bulk actions, saved views, copy and paste and safe defaults where useful. Avoid overriding browser or assistive technology shortcuts.
- Provide searchable help or support paths appropriate to the product. Preserve context when users seek help without disclosing sensitive information.

## 21. User preferences and personalization
- Persist appropriate preferences such as density, page size, columns, locale and theme with clear scope. Respect system preferences where relevant.
- Provide reset-to-default behaviour and distinguish personal preferences from shared configuration. Do not persist sensitive data unnecessarily.

## 22. Quality assurance and acceptance checklist
- [ ] Existing patterns reviewed; reusable accessible components used; exceptions documented.
- [ ] Task flow, hierarchy, labels and all visible interactive controls verified.
- [ ] Applicable default, loading, empty, no-match, error, success, partial and recovery states tested.
- [ ] Form validation, input preservation, draft and unsaved-change protection tested.
- [ ] Destructive actions, duplicate submissions, unknown outcomes and safe retries tested.
- [ ] Permissions, session expiry, sensitive data handling and concurrent changes tested.
- [ ] Keyboard, focus, screen reader, contrast, zoom, reflow and touch interactions tested.
- [ ] Responsive layouts, localization, long content and representative browsers tested.
- [ ] Navigation, deep links, Back/Forward, filters, selection and preferences verified.
- [ ] Tables, reports, exports, units, precision and totals match defined scope and authoritative data.
- [ ] Long-running work, cancellation and partial failure tested where applicable.
- [ ] Performance measured; usability evaluated with representative tasks and users; defects prioritized.

## 23. Reference baselines
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI-ARIA Authoring Practices: https://www.w3.org/WAI/ARIA/apg/
- Core Web Vitals: https://web.dev/articles/vitals
- Nielsen usability heuristics: https://www.nngroup.com/articles/ten-usability-heuristics/

These are reference pointers; this document is not a certification of conformance. Product teams must validate applicable requirements.

## Core principle
Every user action must have a clear and truthful response. Users should understand where they are, what they can do, what is happening, what happened, what requires attention and how to recover or continue.
