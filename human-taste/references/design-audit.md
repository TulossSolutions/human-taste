# Design and live-URL audit

Read this when asked to critique, review, or audit an existing design, local screen, or live URL without modifying files. Deliver an evidence-backed, prioritized audit report. Do not edit code, refactor styles, or launch a redesign interview unless the user explicitly asks to act on the findings.

## Establish scope and evidence mode

Identify what is being audited—a live URL, a locally served screen/codebase, or supplied screenshots/mockups—plus the visitor's task, primary action, and any stated audience or brand constraints.

Adapt inspection to the available evidence and tools, and disclose limitations honestly:

- **Live URL with browser or DevTools tools:** Inspect and capture representative desktop (`~1440px`) and mobile (`~390px`) viewports. Check layout stability, overflow, typography, spacing, contrast, imagery, visible focus, keyboard navigation, interactive states (menus, tabs, forms), and `prefers-reduced-motion` behavior where tools allow. Never bypass login walls, paywalls, or CAPTCHA/anti-bot gates; report gated or unreachable areas plainly.
- **Local codebase (with or without browser tools):** Pair rendered inspection (if available) with selective source inspection of semantic HTML, CSS tokens/layout rules, asset handling, and accessibility attributes.
- **Screenshots or mockups only (or when browser tools are unavailable):** State clearly that inspection is limited to static visual evidence. Audit only what is directly visible (hierarchy, clutter, alignment, apparent contrast, typography balance, imagery fit) and never claim verified DOM semantics, keyboard access, interactive states, hover behavior, or responsive reflow across unobserved viewports.

## Apply the ordered audit rubric

Evaluate the experience in order so structural issues take precedence over surface polish:

1. **Clarity and content credibility:** Does the first screen explain the actual offering and primary next step? Are claims specific and believable, or padded with vague promises, fabricated metrics, or competing calls to action?
2. **Composition, spacing, and responsive behavior:** Do grouping, margins, grid rhythm, and visual weight guide reading order? Do captions and actions stay attached to their subjects? Is mobile intentionally composed rather than cramped or overflowing?
3. **Typography and hierarchy:** Do heading/body contrast, measure, line height, weight, and line breaks make scanning effortless? Is there clear separation between primary, secondary, and metadata levels?
4. **Color, contrast, and imagery:** Do palette roles clarify hierarchy and meet readable contrast targets across light and dark surfaces? Does imagery reinforce the subject with proper crop and resolution rather than acting as unrelated filler?
5. **Interaction and accessibility:** Are links, buttons, controls, and focus states clear and distinguishable? Do interactive components expose usable states, labels, and keyboard/reduced-motion behavior (only report what was directly observed in DOM or live interaction)?

Separate automated accessibility check results (when run) from qualitative visual and editorial judgment. Do not assign an arbitrary numerical "human taste score." Never invent unobserved bugs or fabricate user data.

## Report format

Keep the audit concise, specific, and actionable:

1. **Context and evidence scope:** Target URL/screen/files, viewports and states actually inspected, tools used, and any unverified areas or access limits.
2. **Executive verdict:** Two to three direct sentences summarizing whether the design serves its visitor task and what holds it back most.
3. **Prioritized findings:** Group issues by severity—`P0 Blocking` (broken usability, unreadable contrast, missing core clarity/action, severe overflow), `P1 High-Impact` (weak hierarchy, structural clutter, inconsistent composition, mobile friction), and `P2 Polish` (typographic rhythm, spacing refinement, micro-detail). For each finding, record:
   - **Location:** Section, element, or viewport.
   - **Observed issue:** What is actually seen (and in code/DOM if inspected).
   - **Visitor impact:** Why it hurts comprehension, trust, or completion.
   - **Concrete fix:** Specific, actionable change scoped to the existing direction.
4. **What is working (preserve):** Note strengths worth keeping so future fixes do not break what already works.
5. **Optional next step:** Offer to apply targeted fixes via [visual-refinement.md](visual-refinement.md) or plan a fuller redesign brief—waiting for explicit user approval before modifying anything.
