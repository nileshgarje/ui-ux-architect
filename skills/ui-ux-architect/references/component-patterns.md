# Component decision patterns

These are technology-independent recommendations, informed in part by Clarity. Use only when justified by the task.

## Forms and controls
- Remove unnecessary fields; collect optional information at a more natural point. Keep labels visually close to controls. Use vertical option lists when comparison matters; adapt form layout to space and density.
- Validate after meaningful interaction (often blur) or submission; real-time feedback is useful for correcting known errors or showing constraints. Avoid errors before input is reasonably complete. Associate messages with controls and provide non-colour cues.
- Use a select/combobox to choose a value, a menu to execute a command, a switch for immediately applied binary settings, and a checkbox for independent choices. Avoid arbitrary option-count thresholds.
- Use inline editing for short, local changes; full forms for interdependent changes. Show pending, committed and failed states. Do not save on blur without a clear contract.

## Data presentation
- Use a simple table for comparison without complex interaction, a grid for substantial sorting/filtering/selection needs, and cards for heterogeneous content. Choose pagination or virtualization based on task and accessibility, not volume alone.
- Keep identifying columns visible when pinning is useful; limit pinned width. Use a detail pane for repeated record inspection and expansion for brief supplementary data. Preserve list position and selection when closing details.
- Use compact density only when readable and operable. Make row navigation, selection and editing distinct. Communicate page versus all-matching selection and revalidate bulk scope.
- Use property lists for structured read-only details, timelines for chronological events, and trees for genuine hierarchy. Distinguish tree expansion, selection and navigation; provide keyboard interaction and partial selection semantics where applicable.

## Containers and navigation
- Use full pages for complex or linkable tasks; inline forms for nonblocking edits; dialogs for focused decisions; side panels for contextual inspection; popovers for compact interactive content; tooltips for supplementary text only.
- Tabs separate related views, not information users must compare at once. Accordions disclose independent sections; do not hide required errors or essential actions. Breadcrumbs represent hierarchy, not arbitrary browsing history.
- Place actions close to affected content; use a consistent primary/secondary ordering appropriate to reading direction and container. Do not hardcode left/right placement across all products.
- Use persistent contextual help for essential instructions; optional signposts can explain unfamiliar concepts without interrupting work.

## Multi-step tasks
- Choose a wizard when steps have meaningful dependencies or users need guidance. Use a single form for short tasks, and a stepper for related stages where appropriate.
- Give steps task-oriented names, show current/completed/error/skipped states, preserve input when going back and validate prerequisites before advancing. Explain conditional changes and invalidate dependent values safely; do not mark skipped work completed falsely.
- Provide explicit cancellation, protect drafts, and review consequential submissions. Never dismiss a workflow merely because an asynchronous request was accepted.

## Additional review cases
- Notifications: distinguish persistent application-wide issues from local errors and transient feedback; prevent duplicate announcements.
- File handling: accessible picker, limits before selection, per-file progress and errors, safe retry, scanning and download scope.
- Authentication: accessible sign-in, expiry recovery and secure restoration of intended destination.
- Charts: truthful scales, units, accessible alternatives, comparison baseline and freshness.
- Collaboration: conflict detection, changed permissions, stale records and safe resolution.
