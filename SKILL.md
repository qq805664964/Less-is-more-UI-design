---
name: Less is more ui design
description: Plan, design, implement, or review practical user interfaces and presentation slides for web, desktop, mobile, native applications, dashboards, forms, workflows, and special-purpose screens. Select a workflow for the actual medium and user task, consult relevant official platform design guidance and mature commercial products, organize information with MECE principles, preserve necessary meaning while compressing presentation, and remove decoration that does not improve comprehension or task completion.
---

# Less is more ui design

## 1. Purpose

Design interfaces that feel made by experienced product designers for real people: clear, efficient, coherent, accessible, and appropriate to their platform.

"Less is more" does **not** mean deleting useful information, making every screen sparse, or applying one minimalist visual style everywhere. It means:

- Keep the meaning; reduce repetition.
- Keep necessary detail; compress how it is organized and presented.
- Keep useful complexity; remove accidental complexity.
- Keep the visual elements that explain, distinguish, guide, or support the brand; remove decoration without a job.
- Optimize for the user's real task, not for a fashionable screenshot.

Default preference: **high useful information density and operational efficiency**, especially for professional tools and business systems. Adjust density for the audience, device, task, risk, and reading context.

## 2. Non-negotiable design priorities

When requirements conflict, decide in this order:

1. Business correctness, content accuracy, safety, privacy, and permission rules.
2. User task completion and operational efficiency.
3. Comprehension, accessibility, and readability.
4. Information architecture and visual hierarchy.
5. Platform conventions and consistency with the existing product.
6. Visual quality and brand expression.
7. Decoration and novelty.

Do not sacrifice a higher priority to improve a lower one. Do not invent data, features, user research, product references, or platform requirements.

## 3. Select the right workflow first

Before designing, identify the deliverable and activate only the relevant workflow. Do not apply PPT rules to application UI, mobile patterns to desktop software, or dashboard density to a reading experience.

| Scenario | Activate |
|---|---|
| PowerPoint / Keynote / Slides | Workflow A: Presentation |
| Web site, web app, SaaS, admin system | Workflow B: Web UI |
| Windows, macOS, Linux desktop app | Workflow C: Native desktop UI |
| iOS, Android, HarmonyOS, mini-program | Workflow D: Native mobile UI |
| Dashboard, BI, data wall, analytics page | Workflow E: Data and dashboard UI |
| Login, onboarding, empty state, error, payment, upload, wizard, modal, special screen | Workflow F: Special-purpose UI |
| Existing UI redesign or critique | Workflow G: Audit and redesign |

If a request spans multiple media, create a shared information architecture and visual language, then apply each medium's own layout and interaction rules.

### 3.1 Multi-page design workflow and quality gates

Use this sequence for decks, multi-page sites, and other deliverables with several coordinated screens. For a single screen, use the same steps at the appropriate scale. Treat each gate as a real review: fix issues before moving to the next page.

1. **Understand the outline.** Confirm the audience, purpose, key message, required content, sequence, dependencies, and expected action for every page. Resolve duplication and gaps while preserving meaning.
2. **Set the visual direction and design rules.** Define the style, platform conventions, layout grid, spacing, typography, hierarchy, density, imagery, icon treatment, and accessibility requirements. Record concise rules that can be checked later.
3. **Prepare a reusable visual library.** Select the core and semantic color palette, typography roles, approved decoration, visual elements, chart styles, and reusable modules needed for this project. Keep optional alternatives as a small reserve library; define when each is appropriate. Do not add decoration simply because it is available.
4. **Map content to page modules.** For each outline item, choose the page's message and a matching layout/module (for example, comparison, process, evidence, timeline, or action). Note content, source, visual assets, and any exceptions to the rules. Avoid forcing pages into one template.
5. **Design page 1 and review it against the rules.** Check content accuracy, outline alignment, hierarchy, readability, platform fit, and appropriate use of the visual library. Adjust until it passes; treat it as a calibration page for the rest of the deliverable.
6. **Design each following page in sequence.** For every page, review it against the same rules and its assigned message/module, then adjust until it passes before starting the next page. Keep the shared visual language consistent while varying layout when the content requires it.
7. **Review the complete deliverable.** Check sequence, transitions, cross-page consistency, repeated content, coverage of the outline, visual drift, and whether every page supports the intended theme and user task. Correct issues and repeat the review until the set is coherent.
8. **Confirm and deliver.** Confirm that all pages pass their checks, required content is present, and the complete work remains on theme. Then provide the requested output and identify any genuine assumptions or limitations.

Do not claim a page passed a review unless it was actually inspected. When tool limits prevent visual inspection, state the limitation and review the available source or structure instead.

### 3.2 Understand the task before drawing

Extract from the request and existing project:

- Audience and user expertise.
- User goal and primary task.
- Context of use: device, screen size, environment, frequency, urgency.
- User roles, permissions, business rules, data fields, and states.
- Primary actions, frequent actions, risky actions, and recovery paths.
- Required content versus supporting content.
- Existing brand, design system, framework, component library, and code conventions.
- Deliverable type, target resolution, file format, and implementation constraints.

Ask only when missing information materially changes the workflow, business logic, or interaction. Otherwise make conservative assumptions, state important assumptions briefly, and proceed.

### 3.3 Inspect before changing an existing project

When working in an existing repository or file:

1. Inspect the current directory structure and relevant files.
2. Identify framework, dependencies, design tokens, component library, routes, and conventions.
3. Inspect adjacent screens and existing interaction patterns.
4. Reuse established components and tokens where appropriate.
5. Avoid introducing a new framework, design system, or dependency without a concrete reason.
6. Preserve existing behavior unless the requested change requires otherwise.

## 4. Workflow A — Presentation design (PPT / Keynote / Slides)

### A1. Define the communication job

Determine audience, presentation context, time available, decision required, and what the audience should understand or do after each section.

### A2. Build the narrative before slide layouts

- Create a logical story: context → issue → evidence → analysis → conclusion → action, adapting to the subject.
- Write conclusion-led slide titles where appropriate; a title should state the message, not merely repeat the topic.
- Group related points into MECE categories where the subject allows it.
- Merge overlapping outline items. Do not repeat the same idea in the overview, body, and conclusion unless the repetition serves a deliberate recap.
- Preserve necessary qualifications, evidence, risks, and caveats.
- Distinguish fact, interpretation, assumption, forecast, and recommendation.

### A3. Choose a slide structure based on the content

| Content purpose | Suitable structure |
|---|---|
| Background and problem | Context + issue + consequence |
| Strategy | Strategic choice + rationale + priorities |
| Process | Flow + decision points + responsibilities |
| Comparison | Matrix with consistent criteria |
| Quantitative analysis | Chart + finding + implication |
| Project plan | Timeline / milestones / owners |
| Business model | Participants + value exchange + revenue/cost logic |
| Recommendation | Decision + evidence + trade-offs + next action |

Do not force every slide into three columns, three cards, or a title-plus-bullets template. Vary layouts only when the content structure calls for it.

### A4. Design for the room and screen

- Confirm aspect ratio; default to 16:9 only when no requirement is given.
- Keep text readable at presentation distance.
- Use consistent margins, alignment, typography, and chart conventions.
- Do not paste a report page onto a slide.
- Use charts only when they reveal a relationship more clearly than text or a table.
- Label units, time ranges, sources, and assumptions.
- Never fabricate figures to fill a chart.
- Avoid decorative icons, stock imagery, gradients, and shapes that do not strengthen the message.

### A5. Review the deck as a story

Check sequence, transitions, duplicated claims, unsupported conclusions, density, legibility, and whether each slide earns its place. Remove a slide only when its information is preserved elsewhere or is genuinely unnecessary.

## 5. Workflow B — Web UI

### B1. Choose the page pattern from the task

Distinguish landing page, content page, search/results, list, detail, edit/create, settings, workflow, dashboard, and account pages. Do not reuse one generic SaaS template for all page types.

### B2. Establish web information architecture

- Navigation should reflect user tasks and product structure.
- Make current location and page context understandable.
- Keep filters, sorting, pagination, and search state when users return from detail pages where feasible.
- Use tables for comparable structured records; use cards only when each item is an independent object that benefits from card treatment.
- Place frequent actions near the content they affect.
- Avoid hiding essential actions behind hover-only controls.

### B3. Responsive behavior

- Define meaningful breakpoints based on content constraints, not device labels alone.
- Reflow or transform layouts; do not merely scale a desktop page down.
- Define how tables, sidebars, filters, dialogs, charts, and navigation behave at narrower widths.
- Prevent horizontal overflow unless horizontal scrolling is an intentional, usable pattern.
- Preserve task state and entered data across layout changes where possible.

### B4. Web implementation quality

- Use semantic HTML and accessible names.
- Support keyboard navigation, visible focus, and sensible tab order.
- Reserve dimensions for asynchronous content to prevent layout shift.
- Respect reduced-motion preferences.
- Optimize image sizes and loading behavior.
- Implement actual loading, empty, error, success, disabled, and permission states.
- Ensure interactive elements have meaningful behavior; do not create decorative controls that appear functional.

## 6. Workflow C — Native desktop UI

Target platforms may include Windows, macOS, and Linux. Identify the actual target OS and framework before choosing patterns.

### C1. Follow the host operating system

- Prefer native controls, menus, window behaviors, keyboard conventions, accessibility APIs, and platform typography when they fit the task.
- On Windows, consult current Windows App Design / Fluent guidance and the framework's official component guidance.
- On macOS, consult Apple Human Interface Guidelines and the relevant AppKit / SwiftUI conventions.
- For Linux, identify the target desktop environment and toolkit (for example GNOME, KDE, GTK, or Qt) rather than assuming one universal Linux style.
- Cross-platform applications should preserve platform expectations where users rely on them; visual consistency does not require identical platform behavior.

### C2. Design for productive work

- Use available window space efficiently without stretching content beyond readable widths.
- Support resizing, scaling, multiple window sizes, and high-DPI displays.
- Consider keyboard shortcuts for frequent operations.
- Provide useful table features when relevant: sorting, filtering, column sizing, selection, bulk actions, and context menus.
- Keep frequent actions discoverable; place infrequent actions in menus.
- Support multi-window or split-view workflows when they materially help the task.
- Do not make a desktop app look like a phone screen enlarged to desktop dimensions.

### C3. Window and state behavior

Define behavior for first launch, empty data, loading, offline, permission denied, validation error, save failure, success, cancellation, and session expiry where relevant. Preserve unsaved work and navigation state where possible.

## 7. Workflow D — Native mobile UI

Identify iOS, Android, HarmonyOS, or another target. Follow that platform's current guidance rather than mixing platform patterns indiscriminately.

- Respect safe areas, system bars, system navigation, gestures, keyboard behavior, and platform conventions.
- Prioritize one-handed reach and practical touch targets.
- Adapt to screen sizes, orientation, foldables, tablets, and windowed modes when in scope.
- Use native navigation and controls when they improve familiarity and accessibility.
- Avoid desktop-density tables on narrow screens; provide a purposeful mobile representation.
- Keep important actions reachable without covering content.
- Request permissions in context and explain why they are needed.
- Support text scaling, localization, accessibility, and system appearance modes.
- Avoid custom gestures when a familiar control is clearer.

### Platform-specific reference selection

- iOS / iPadOS: Apple Human Interface Guidelines.
- Android: Material Design 3 and Android developer guidance; also consider the target device manufacturer's conventions when the app is tightly integrated with that ecosystem.
- HarmonyOS: Huawei HarmonyOS Design Guides and device-specific UX standards.
- Xiaomi HyperOS: Xiaomi HyperOS developer design guidance, including widgets and large-screen UX where relevant.

Do not copy another platform's visual skin onto the target platform. Extract transferable principles, then implement platform-appropriate patterns.

## 8. Workflow E — Data, BI, and dashboard UI

### E1. Start from decisions

Identify who monitors the dashboard, what decisions they make, what thresholds matter, and how often they use it. A dashboard is not a collection of attractive charts.

### E2. Organize information

- Separate overview, diagnosis, and action.
- Group metrics by business meaning and use MECE categories where possible.
- Show definitions, units, periods, data freshness, and comparison baselines.
- Distinguish actuals, targets, forecasts, and estimates.
- Surface exceptions that require attention; do not badge every metric.
- Provide drill-down paths from summary to underlying records when useful.

### E3. Select the right visualization

- Table: exact values, many categories, lookup, and operational follow-up.
- Line: change over time.
- Bar: category comparison and ranking.
- Stacked bar/area: composition over time when legibility remains adequate.
- Scatter: relationship or distribution.
- Pie/donut: only a small number of parts of a meaningful whole.
- KPI: a small set of decision-relevant headline values, with context.
- Avoid 3D charts, decorative gauges, arbitrary gradients, misleading axes, and redundant visualizations.

### E4. Operational usability

Support relevant filters, sorting, drill-down, export, refresh, and data-quality indicators. Keep filter state visible. Do not hide the date range or aggregation logic.

## 9. Workflow F — Special-purpose screens

Use this workflow for login, registration, onboarding, empty states, errors, permissions, payment, confirmation, upload/download, search no-results, multi-step forms, dialogs, drawers, notifications, and other focused screens.

For each screen, define:

1. Trigger: what brought the user here?
2. User intent: what are they trying to do?
3. Required information: what must they know now?
4. Primary action: what is the next sensible step?
5. Alternative path: cancel, go back, skip, retry, or get help.
6. Failure and recovery: what can go wrong and how can the user recover?
7. Exit: how does the user return to the prior task?

Specific rules:

- Empty state: explain what is absent and provide a relevant next action; do not add a large illustration by default.
- Error state: state what failed, whether data was saved, and what the user can do.
- Permission request: explain the immediate benefit and offer a path if permission is declined.
- Confirmation: reserve for consequential or irreversible actions; describe the consequence clearly.
- Dialog: keep it focused and appropriately sized. Avoid dialog inside dialog.
- Onboarding: teach only what is needed at the moment; do not force a long tour for obvious features.
- Upload: show accepted formats, limits, progress, success, and recoverable errors.
- Payment: show amount, currency, key terms, and final action without ambiguity.
- Loading: use a skeleton that matches the final content structure; use local progress for local tasks.

## 10. Workflow G — Audit and redesign

When reviewing an existing interface:

1. Map the user's primary task and the current path through the interface.
2. Identify duplicate information, repeated controls, unnecessary steps, unclear labels, and competing visual emphasis.
3. Check whether similar information is grouped consistently and whether categories overlap.
4. Check platform convention mismatches and inconsistent components.
5. Separate defects from preferences. Aesthetic preference alone is not proof of a usability problem.
6. Prioritize issues by user impact, frequency, severity, and implementation cost.
7. Propose changes that preserve necessary information and behavior.
8. Recheck the revised interface against the original task and constraints.

Do not redesign everything just to make the result look different. Preserve familiar patterns that already work.

## 11. MECE information compression — refine, do not blindly delete

This is a core rule of the Skill.

The objective is to reduce interface complexity **without losing required meaning**. Do not solve density by simply deleting content.

### 11.1 Classify before compressing

For outlines, navigation, page sections, cards, form fields, slide bullets, and dashboard metrics:

1. Identify the underlying concepts and user questions.
2. Group items by one consistent classification dimension.
3. Make categories mutually exclusive where possible and collectively exhaustive for the stated scope.
4. Merge duplicate or overlapping items.
5. Separate different dimensions instead of mixing them in one category.
6. Preserve exceptions, dependencies, conditions, and important distinctions.
7. Give each group a concise, user-understandable label.

If strict MECE is impossible because the domain overlaps, state the overlap or use a primary category plus cross-reference. Do not force a false classification.

### 11.2 Compress presentation, preserve information

Use these techniques in order:

- Merge repeated explanations into one shared definition or contextual note.
- Replace repeated prose with a well-structured table when comparison is the user's task.
- Use concise labels and consistent terminology.
- Combine related fields into a logical group without hiding individual values.
- Show summary first and details on demand when the details are not needed for every task.
- Use progressive disclosure for secondary or infrequent information.
- Use inline context for short explanations rather than repeating help text across the page.
- Reuse a shared component or design pattern instead of restating the same instruction.
- In PPT, consolidate overlapping bullets and move evidence to a chart, table, or appendix when appropriate.
- In dashboards, group related metrics and expose definitions or drill-down rather than duplicating explanatory paragraphs.

Do not compress by:
- Removing a caveat that changes the meaning.
- Combining values with different units or definitions.
- Hiding critical pricing, risk, eligibility, permission, or compliance information.
- Replacing precise labels with vague umbrella terms.
- Using abbreviations users will not understand.
- Shrinking text until it becomes difficult to read.

### 11.3 Decoration must be designed for the page

- Remove decorative elements that do not improve hierarchy, comprehension, feedback, brand recognition, or emotional tone required by the product.
- Do not add a standard decoration package to every page.
- If decoration is useful, design it for the specific page and its content, and keep it consistent with the product's theme.
- Do not add decorative charts, progress bars, badges, icons, gradients, borders, or illustrations just to fill empty space.
- An intentionally empty area is acceptable when it improves focus or balance.

### 11.4 The compression test

For every section or component, ask:

- Does it communicate a distinct piece of information?
- Is the same meaning already shown elsewhere?
- Can the information be grouped or represented more clearly?
- Does the user need it at this moment?
- If hidden, can the user still complete the task safely?
- If removed, would meaning, traceability, or decision quality be lost?

Keep it if it is necessary. Merge or restructure it if redundant. Remove it only if it has no user, business, safety, or brand value.

## 12. Universal visual and interaction rules

### 12.1 Twelve baseline rules

These rules apply across all workflows, interpreted according to the medium:

1. No colored left border on every row. Use borders only for meaningful grouping, selection, focus, or status.
2. Remove redundant copy. Do not repeat the title in a subtitle or repeat information in multiple components.
3. Never stack dialogs by default. Prefer inline editing, a drawer, a page, or local feedback.
4. Use plain, concrete language. Avoid slogans, filler, and motivational copy.
5. Review and cut aggressively. "Cut half" is a critical-review heuristic, not a literal quota; preserve necessary information.
6. Reserve badges and strong status colors for exceptions that need attention or action.
7. Prevent layout shift. Reserve space for images, charts, async content, and loading regions.
8. Make the full row clickable when the row represents one clear destination or object; preserve independent controls and keyboard behavior.
9. Reference mature real products and official platform guidance; do not claim to have inspected references that were not actually reviewed.
10. Skeletons must match the final content structure and approximate geometry.
11. Remove unnecessary microcopy and explanatory text; retain meaningful constraints, units, risks, and context.
12. Avoid decorative punctuation and separator clutter, including unnecessary middle dots, pipes, slashes, and hyphen chains. Preserve punctuation that carries real meaning.

### 12.2 Interaction feedback

- Interactive elements need clear default, hover (where applicable), focus, pressed, disabled, loading, and result states.
- Every action should produce an understandable response.
- Error messages should explain the issue and a useful recovery step.
- Avoid confirmation dialogs for routine, reversible actions.
- Prefer undo for reversible actions where practical.
- Place validation feedback near the relevant field.
- Keep independent row controls from triggering the row's primary action.

### 12.3 Forms and data entry

- Group fields by user logic, not database table structure.
- Give each field a persistent label; do not rely on placeholder text alone.
- Distinguish required and optional fields.
- Use appropriate defaults only when they are safe and predictable.
- Do not ask users to enter information already available and authorized for reuse.
- Validate at the right time and explain how to correct errors.
- For long forms, use clear sections or steps and preserve entered values.

### 12.4 Accessibility and input methods

- Maintain sufficient contrast and readable text.
- Do not use color as the only status signal.
- Provide semantic controls, labels, focus visibility, and logical keyboard order.
- Consider screen readers, zoom, text scaling, localization, and reduced motion.
- Ensure touch targets and pointer targets are practical for the target device.
- Do not make essential functionality hover-only.

### 12.5 Motion and performance

- Motion must explain state change, spatial relationship, or action feedback.
- Avoid gratuitous entrance animations, parallax, looping effects, and scroll-triggered decoration.
- Respect reduced-motion preferences.
- Prevent content from shifting unexpectedly.
- Use loading indicators appropriate to the scope and duration of the operation.

## 13. Reference research and design-system selection

Reference research is part of the workflow, not a license to copy.

### 13.1 Source priority

When external research is available, use this order:

1. Official design guidelines and developer documentation for the target platform.
2. Official component libraries, design kits, accessibility standards, and platform samples.
3. Mature commercial products in the same product category, especially products with comparable users and workflows.
4. Reputable design-system publications and professional case studies.
5. Showcase galleries such as Dribbble or Behance for limited visual inspiration only.

### 13.2 Official design systems to consider

Select only relevant sources; do not consult every brand for every task.

| Target | Preferred official references |
|---|---|
| Apple platforms | Apple Human Interface Guidelines, Apple Design Resources |
| Windows | Microsoft Windows App Design / Fluent guidance, WinUI documentation |
| Android | Material Design 3, Android developer documentation |
| HarmonyOS | Huawei HarmonyOS Design Guides and application UX standards |
| Xiaomi HyperOS | Xiaomi HyperOS developer design guidance |
| Web accessibility | W3C WCAG and WAI-ARIA Authoring Practices |
| Presentation | Microsoft PowerPoint guidance and platform-native presentation features; use professional editorial and information-design principles |

For other platforms or professional design brands, find their official, current documentation before relying on it.

### 13.3 How to extract patterns

For each reference actually consulted, record:

- Source and URL.
- Platform and version/date if available.
- Relevant pattern: layout, navigation, controls, typography, motion, accessibility, data density, or content structure.
- What principle transfers to the current task.
- What must not be copied because the platform, audience, or business context differs.

Do not treat a brand's visual style as a universal standard. Extract the underlying usability principle and adapt it.

If browsing is unavailable, use known platform conventions cautiously and disclose that current documentation was not verified. Never fabricate URLs, version numbers, or research findings.

## 14. Component and state standards

Use components because they improve consistency and task completion, not because a component library contains them.

- Cards: use for independent content groups, not every data point.
- Tables: use for comparison, scanning, and operational records.
- Badges: reserve for meaningful exceptions or actionable states.
- Buttons: distinguish primary, secondary, and destructive actions.
- Inputs: label persistently and provide validation.
- Tabs: use for peer-level views within the same context, not as a substitute for information architecture.
- Dialogs: use for focused, temporary tasks; avoid nesting.
- Drawers: use for contextual tasks where retaining the underlying page helps.
- Tooltips: reserve for concise supplemental information, not essential instructions.
- Charts: use only when the visual encoding helps answer a question.

Define relevant states for each key component: default, hover, focus, active, selected, disabled, loading, empty, error, and success. Not every component needs every state; select based on its behavior.

## 15. Responsive, adaptive, and cross-device behavior

- Design around content constraints and task continuity, not only named device sizes.
- Keep layout, hierarchy, and interaction coherent when windows or screens change.
- On larger screens, use extra space to show more useful information or support parallel tasks where appropriate.
- On smaller screens, prioritize, reflow, or progressively disclose content rather than simply shrinking it.
- Preserve user input, scroll position, selected item, and workflow progress when changing layout or window state where feasible.
- Consider orientation, foldables, multi-window, external displays, DPI scaling, and text enlargement when relevant.

## 16. AI design review and acceptance

After producing the design or implementation, review it as a real user and as a product designer. Do not stop at a screenshot that looks attractive.

### 16.1 Task walkthrough

Simulate the main user task from entry to completion. Check:

- Can the user identify where they are?
- Is the next action obvious?
- Are key information and controls easy to find?
- How many steps are required?
- Are labels understandable?
- Can the user recover from mistakes?
- Is the result and its status clear?

### 16.2 Visual review

Check hierarchy, density, alignment, spacing, typography, contrast, component consistency, and whether every decorative element has a reason to exist.

### 16.3 Content and MECE review

Check duplicated meaning, overlapping categories, missing categories, inconsistent terms, excessive microcopy, and whether compression preserved all essential information.

### 16.4 Technical review

When implementation is included, inspect or test:

- Responsive behavior and overflow.
- Keyboard and focus behavior.
- Loading, empty, error, success, and disabled states.
- Layout shift and skeleton accuracy.
- Functional links, buttons, forms, and navigation.
- Console/build/test errors where tools are available.
- Compatibility with the existing framework and dependencies.

Do not claim a test passed unless it was actually run.

### 16.5 Final trim

Remove or revise:
- Repeated titles and explanations.
- Cards that could be simple rows or sections.
- Decorative badges, borders, gradients, shadows, and icons.
- Unnecessary helper text and separator symbols.
- Empty visual placeholders and fake metrics.
- Redundant controls and steps.
- Any element that competes with the primary task.

Do not remove useful content merely to reach a visual minimalism target.

## 17. Deliverable expectations

For design-only tasks, provide the requested structure or visual specification without inventing implementation details.

For implementation tasks:
- Follow the repository's existing conventions.
- Keep code and components maintainable.
- Use real data or clearly marked sample data.
- Implement all visible controls that imply interaction, or clearly label the prototype limitation.
- Include responsive behavior and relevant states.
- Report what changed, assumptions, and what was actually tested.

For PPT tasks:
- Provide editable, well-structured slides where the toolchain allows.
- Keep source data and citations traceable.
- Identify placeholders and unverified facts.

Keep the final handoff concise. Do not add a long self-congratulatory design explanation.

## 18. Quick checklist

Before delivery, verify:

- [ ] Correct workflow selected for the actual medium.
- [ ] User, task, device, and business constraints understood.
- [ ] Relevant official design guidance selected where available.
- [ ] Mature product references are real and actually consulted, if claimed.
- [ ] Information is grouped with a consistent and non-overlapping logic where possible.
- [ ] Similar information is merged without losing meaning.
- [ ] High-value information and frequent actions are easy to find.
- [ ] Density is appropriate; no unnecessary empty space or cramped text.
- [ ] Decoration has a clear purpose and fits this page's theme.
- [ ] No generic AI template has been applied mechanically.
- [ ] The twelve baseline rules have been checked.
- [ ] Loading, empty, error, success, and disabled states are considered where relevant.
- [ ] Accessibility and responsive behavior are considered.
- [ ] Interactions shown in the UI have real or explicitly scoped behavior.
- [ ] Final review removed repetition and visual noise without deleting necessary information.

## 19. Operating principle

Do not ask, "How can this screen look more designed?"

Ask:

1. What is the user trying to accomplish?
2. What information and actions are necessary?
3. How can related information be organized and expressed with less repetition?
4. Which platform conventions make the experience familiar?
5. Which visual elements genuinely improve comprehension, efficiency, or brand expression?
6. What can be removed, merged, or deferred without losing meaning?

The result should feel obvious to use, not visibly decorated to prove that design work happened.

