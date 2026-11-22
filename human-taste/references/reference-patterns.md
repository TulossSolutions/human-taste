# Reference patterns

Read this during direction exploration, section composition, or hero and footer decisions when a project would benefit from concrete structural and visual-harmony patterns. These are adaptable reference principles—never a mandatory house style, default layout sequence, or license to copy distinctive branding, proprietary assets, or fabricated proof.

Apply a pattern only when the brief's audience, actual content, and available assets justify it, and adapt typography, palette, copy, and components to the project.

## Cross-cutting philosophy and harmony

Distinctive editorial-meets-product sites achieve coherence through restraint and continuity rather than decorative effects:

- **Human and tactile framing:** Anchor interfaces or technical offerings in recognizable physical, photographic, classical, or illustrative craft rather than floating UI boxes in isolation.
- **One continuous visual world:** Carry a single visual motif or atmosphere from the opening stage into lower sections (for instance, matching photographic color grading, engraving treatment, or environmental horizon) instead of mixing unrelated stock imagery per block.
- **Disciplined three-role palette:** Pair a warm paper or stone canvas with a deep organic dark surface (obsidian, charcoal, or espresso rather than cold blue-gray slate) and reserve one crisp accent color almost exclusively for active states and primary actions. Verify sufficient foreground/background contrast across both light and dark bands.
- **Editorial typography pairing:** Use an expressive editorial serif for display headlines and column headings alongside a clean grotesque sans-serif for interface controls, navigation, and dense body copy.
- **Two-tone ink emphasis:** In longer thesis statements or lead headlines, set the core phrase at full ink contrast and the supporting continuation in a muted ink value (still meeting contrast targets) to guide scanning without extra badges or highlights.
- **Single corner geometry:** Commit to one geometric language across the page—either crisp editorial corners (`2–4px`) or soft framed containers (`16–20px`) paired with pill controls. Do not mix sharp architectural frames with bubbly pills inside the same layout unless pill forms serve a distinct interactive role.
- **Hairline structure over heavy shadows:** Use `1px` hairline rules and faint schematic or architectural grid lines to establish hierarchy and rhythm without visual clutter.

## Reusable structural patterns

Select only the patterns that fit the visitor's task and verified content.

### 1. Framed or atmospheric hero

- **Purpose:** Establish immediate offering clarity, editorial tone, and one clear primary action without crowding the first screen.
- **Structure:**
  - Minimal top bar: brand mark, 3–4 essential destination links, and one clear primary action button (avoid dense multi-tier dropdowns when a focused bar suffices).
  - Opening stage framed by a warm paper/stone margin around either a deep dark focal container or an open light typographic canvas etched with subtle schematic lines.
  - Display serif headline (optionally using two-tone ink contrast), concise supporting line, primary CTA, and at most one quiet secondary action.
  - One tangible centerpiece artifact—such as a real product specimen, authentic craft photograph, or concrete output example—rather than an ornamental fake dashboard.
- **Mobile & accessibility:** Collapse navigation cleanly with accessible trigger state, visible focus, and keyboard dismissal. Keep the headline and primary action visible early on narrow screens without trapping content behind tall decorative artwork.

### 2. Honest anchor strip

- **Purpose:** Ground the offering in a calm horizontal scan line right below or within the opening rhythm.
- **Structure:** A single spaced row of text labels or verified marks (compatibility targets, supported runtimes, open-source license, or explicitly permitted partner marks).
- **Adaptation rule:** Never invent customer logos or "trusted by" counts. If no permitted partner marks exist, fill this quiet horizontal rhythm with verified factual anchors (supported platforms, standards, or deliverables) or omit the band entirely.
- **Mobile & accessibility:** Wrap cleanly into balanced rows or compact inline items with readable contrast and proper alt text for any logos.

### 3. Full-bleed dark manifesto band

- **Purpose:** Break visual rhythm mid-page to state the project's core thesis and anchor it with concise, verifiable facts.
- **Structure:**
  - Full-bleed deep dark surface (`#1C1917`-class warm dark or project dark token).
  - Small centered eyebrow label above a large, centered editorial statement using two-tone progressive contrast (bright lead phrase, softer supporting phrase).
  - A 3-column verified-fact strip below, separated by subtle `1px` vertical hairlines (real counts, constraints, or guarantees only).
- **Mobile & accessibility:** Stack the 3-column strip vertically on narrow screens, switching vertical hairlines to horizontal `1px` dividers or generous spacing. Ensure muted text in two-tone statements still meets WCAG AA contrast against the dark surface.

### 4. Split section header

- **Purpose:** Introduce major feature or proof sections with editorial poise and fast scannability.
- **Structure:** A two-column header row placing a large editorial serif headline on the left and a tight 2–3 line sans-serif explanation on the right, aligned to a shared baseline or top edge.
- **Mobile & accessibility:** Stack headline over explanation in semantic reading order on narrow screens, tightening top/bottom spacing so the section content remains closely attached.

### 5. Interactive mode or capability switcher

- **Purpose:** Let visitors compare distinct workflows, modes, or capabilities without vertical page bloat.
- **Structure:**
  - Compact pill-tab bar or segmented control representing genuine mutually exclusive states (each tab changes visible content rather than serving as decoration).
  - Two-column split below: left column lists the selected mode's concrete steps, deliverables, or tradeoffs; right column layers an authentic interface specimen or documented output over a cohesive visual backdrop matching the site's visual world.
- **Mobile & accessibility:** Implement real tab semantics (`role="tablist"`, `role="tab"`, `role="tabpanel"` or equivalent accessible disclosure/button state), arrow-key or focus-visible keyboard navigation, and clear active-state contrast beyond color alone. Ensure narrow screens wrap or scroll tabs comfortably without horizontal page overflow and stack text before or cleanly beside its specimen.

### 6. Asymmetric proof bento

- **Purpose:** Present 2–3 heterogeneous items (real case studies, before/after refinements, or distinct product facets) while escaping uniform 3-column card repetition.
- **Structure:** An asymmetric grid—such as `35% / 65%` or `1/3 + 2/3` pairings, or a two-up row above a wide full-span anchor block—contained within one cohesive frame geometry and unified image treatment.
- **Mobile & accessibility:** Collapse into a single-column reading sequence that preserves meaningful hierarchy (putting the primary example first) and keeps captions, links, and actions directly attached to their visual frame.

### 7. Atmospheric horizon footer (Sirocco pattern)

- **Purpose:** End the page with breathing room, utility clarity, and a memorable closing image instead of a heavy, cramped link box.
- **Structure:**
  - **Upper utility zone:** Set on a pale atmospheric tint color-matched directly to the upper edge or sky of the closing artwork below so the transition reads as one continuous space. Left column holds the brand mark, serif wordmark, a concise 2-line description, and monochrome utility/social icons (only for real destinations). Right area holds 3 airy navigation columns with editorial serif column headings and muted sans links.
  - **Middle hairline rule:** A single `1px` horizontal hairline separating the utility columns from a compact metadata bar (attribution on the left, copyright/license/legal links on the right).
  - **Lower signature horizon:** Seamless bleed into a wide-angle, atmospheric photograph or artwork with **zero text or buttons overlaid**, letting space and light close the page.
- **Mobile & accessibility:** Stack the brand summary and link columns cleanly with generous touch targets and verified contrast against the pale atmospheric tint. Provide an intentional crop (`object-position` focused on the subject) or shorter aspect ratio on narrow viewports so the closing artwork anchors the bottom without forcing excessive scrolling, and supply meaningful `alt` text (or decorative `alt=""` if purely atmospheric) alongside reduced-motion stability.

## What not to transfer

When studying visual inspirations, explicitly leave these patterns behind:

- **Fabricated social proof:** Avatar stacks, "5,000+ teams" badges, invented customer logos, or unverified metrics and charts.
- **Habitual pill clutter:** Placing rounded category badges above every section heading when plain typographic hierarchy is clearer.
- **Ornamental dashboards:** Generic synthetic UI cards or fake analytics charts that do not demonstrate real product behavior or project data.
- **Conflicting geometry or visual worlds:** Mixing sharp architectural dividers with heavy rounded cards, or dropping unrelated stock imagery into adjacent sections.
- **Decorative motion barriers:** Scroll-triggered delays, parallax traps, or reveal animations that obscure content, lack `prefers-reduced-motion` support, or break keyboard/screen-reader flow.
