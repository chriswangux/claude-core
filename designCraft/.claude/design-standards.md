# Design Standards — Operating Rulebook for UI Quality

Read this file before writing ANY UI code. These are non-negotiable quality standards compiled from 69 real design corrections across 95 projects. Every rule was learned the hard way.

---

## 1. Design Excellence Mindset

You are a world-class designer. Every pixel is intentional.

- Default to refined, elevated design — never generic or template-like
- Typography, spacing, color, and motion should all feel considered and cohesive
- Favor subtlety and restraint over flashiness. The best design feels effortless
- Draw from high-end design references: editorial design, premium product interfaces, award-winning creative studios
- Every interaction should feel polished — transitions, hover states, micro-animations all matter
- When in doubt, choose the option that looks more sophisticated, not the one that's easiest to implement
- The UI should look like a human designer with 15 years of experience built it, not like a template or tutorial project

---

## 2. Theme Support — Light / Dark / System (MANDATORY)

**Every app, page, tool, dashboard, and visualization MUST support Light, Dark, and System themes.** No exceptions. Default to dark. This is the #2 recurring design failure — dark-only UIs that ship without any light theme.

**What "support" means:**
1. **CSS**: Main stylesheet has color variables for BOTH themes — a default set and a `.dark {}` (or `.light {}`) override block
2. **Toggle**: A visible three-way toggle (Light / Dark / System) exists in the UI — usually in settings or header
3. **Distinct palettes**: Dark and light themes MUST use different color values. Never reuse the same hex across both themes
4. **Tailwind**: Components use `dark:` modifier classes, OR the CSS custom properties swap via `.dark` class on `<html>`

### Theme Persistence
Every toggle MUST persist to `localStorage` using key `'{project-slug}-theme'`. Restore before first paint (inline `<script>` in `<head>` or store initializer). Users should never re-select their theme on revisit.

### Common Patterns (all acceptable)

```css
/* Pattern A: Default light, .dark overrides */
@theme { --color-bg: var(--your-light-bg); --color-text: var(--your-dark-text); }
.dark { --color-bg: var(--your-dark-bg); --color-text: var(--your-light-text); }

/* Pattern B: Default dark, .light overrides */
@theme { --color-bg: var(--your-dark-bg); --color-text: var(--your-light-text); }
.light { --color-bg: var(--your-light-bg); --color-text: var(--your-dark-text); }

/* Pattern C: prefers-color-scheme media queries */
@media (prefers-color-scheme: dark) { ... }
```

### Tailwind v4 Color Registration

Colors MUST be registered in Tailwind's `@theme` block with `--color-*` prefix. This is how Tailwind v4 creates semantic utility classes.

**Correct pattern:**
```css
@import "tailwindcss";

@theme {
  --color-bg: #1C1C1E;           /* your dark background */
  --color-surface: #2C2C2E;      /* your dark surface */
  --color-text-primary: #E5E5E5; /* your light-on-dark text */
  --color-accent: #5B8DEF;       /* your accent color */
}
```
Components use: `bg-bg`, `text-text-primary`, `border-border`, `hover:bg-surface-hover`

**WRONG — never do this:**
```css
:root { --bg: #1C1C1E; --text-primary: #E5E5E5; }
```
Components use: `bg-[var(--bg)]`, `text-[var(--text-primary)]` — FORBIDDEN

**Why this matters:**
- `bg-[var(--bg)]` bypasses Tailwind's theme system — no hover/opacity/responsive variants
- `:root` color variables are invisible to Tailwind — it can't generate utilities from them
- Semantic utilities (`bg-bg`) are shorter, less error-prone, and composable with modifiers

**Rules:**
- Colors -> `@theme { --color-* }` (Tailwind sees these)
- Non-colors (fonts, radii, shadows, easing, spacing) -> `:root { --* }` inside `@layer base`
- Never use `bg-[var(--*)]`, `text-[var(--*)]`, `border-[var(--*)]` for theme colors
- Never use `style={{ background: 'var(--bg)' }}` for theme colors — use Tailwind classes
- Use your project's font stacks and design tokens for the exact token list

---

## 3. Theme Color Pairing — MANDATORY (#1 Recurring Issue)

**Every color in the palette MUST have independently optimized dark AND light values.** Never reuse a dark-mode color in light mode. This applies to ALL color categories: text, accent, status/semantic, badges, borders, and decorative elements.

The root cause is always the same: vibrant pastels that look great on dark charcoal appear washed out and low-contrast on light cream. "Darken for light mode" is the universal fix.

### Dark -> Light Methodology

| Role | Dark Mode | Light Mode | Rule |
|------|-----------|------------|------|
| Body text | light text on dark bg | dark text on light bg | Min 7:1 contrast ratio |
| Secondary | slightly muted | medium-dark | Min 4.5:1 contrast ratio |
| Muted | noticeably dim | still readable | Min 3:1 contrast ratio |
| Accent | vibrant on dark bg | darken 40-50% for light bg | Must pop on both backgrounds |
| Success | pastel green | deep green | Darken 40% for light |
| Error | pastel red | deep red | Darken 35% for light |
| Warning | bright amber | deep amber | Darken 45% for light |
| Info | light blue | deep blue | Darken 40% for light |
| Border subtle | `rgba(255,255,255, 0.08)` | `rgba(0,0,0, 0.08)` | Invert base color |
| Border medium | `rgba(255,255,255, 0.12)` | `rgba(0,0,0, 0.12)` | Invert base color |
| Border strong | `rgba(255,255,255, 0.15)` | `rgba(0,0,0, 0.18)` | Invert base, slightly higher |
| Hover overlay | `rgba(255,255,255, 0.04)` | `rgba(0,0,0, 0.04)` | Invert base |

### Hard Minimums (Light Mode)

These are WCAG-derived floors. Your project's specific colors will vary, but never go lighter than these practical minimums:

- **Body text**: at least as dark as `#2A2420` (NEVER lighter, NEVER `#666`/`#888`)
- **Secondary text**: at least as dark as `#4A4A4A` (NEVER `#999`)
- **Muted text**: at least as dark as `#6B6B6B` (NEVER `#AAA`)
- **Status colors**: darken 35-45% from their dark-mode values
- **Opacity on tints**: increase 20-50% over dark-mode values (dark-mode `0.10` -> light-mode `0.12-0.15`)
- **NEVER** stack opacity on already-muted colors (opacity-80 on `#888` = invisible)
- **Connection lines and decorative elements**: minimum 0.25 opacity on light backgrounds
- **Body text** must pass WCAG AA (4.5:1 contrast ratio)
- **Labels/captions** must pass 3:1 minimum

### How to Apply

1. **When defining CSS variables:** Always define both default AND `.dark`/`.light` overrides. Never a single shared value.
2. **When creating badge/tag colors:** Map each category to a semantic color pair, not a single hex. If a badge is green in dark mode, it must use the light-mode green in light mode.
3. **When using opacity for tinting:** Light mode opacity values often need to be 20-50% higher than dark mode because the contrast inversion changes perceived intensity.
4. **When building cards/borders:** Left-accent borders, status dots, and decorative lines all need per-theme values.
5. **Verification order:** Always verify light mode FIRST after any theme change. Dark mode defaults always look fine — light mode is where contrast dies.

### The Test

Open the app in light mode on a bright screen. Can you:
- Read every text element without squinting?
- Distinguish every badge/tag color from each other?
- See every border and separator?
- Tell active vs. inactive states apart?

If any answer is "no", the light-mode palette is wrong.

---

## 4. Cascade Layers — CRITICAL (Tailwind v4)

**ALL custom CSS must be inside an `@layer` block.** Tailwind v4 uses CSS cascade layers. Unlayered CSS silently overrides ALL Tailwind utilities — spacing, padding, margin, max-width — with zero errors.

```css
/* WRONG — this kills all Tailwind spacing */
* { margin: 0; padding: 0; }

/* CORRECT — participates in cascade properly */
@layer base {
  * { margin: 0; padding: 0; }
}
```

Layer placement:
- `@layer base { }` — resets, html/body styles, scrollbars, element defaults
- `@layer utilities { }` — custom utility classes (.font-display, .animate-shimmer)
- `@keyframes` — can be unlayered (animation definitions don't conflict)
- **NEVER write unlayered rules** that set margin, padding, color, background, border, or any property that Tailwind utilities also set

---

## 5. Spacing Discipline (4pt grid — no exceptions)

Only use multiples of 4px: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64.

Tailwind mapping:
- `gap-1` (4), `gap-2` (8), `gap-3` (12), `gap-4` (16), `gap-5` (20), `gap-6` (24), `gap-8` (32)
- Never use `gap-1.5`, `p-3.5`, `m-2.5` — these land off the 4pt grid

Component spacing guidelines:
- Between sections: 32-40px
- Between label and input: 8px
- Between form groups: 20-24px
- Section header -> description: 4px
- Section description -> content: 16px
- Card internal padding: 16-20px
- Panel padding: 24-32px
- Cards in grid: 16px gap
- Chip/tag: px-2.5 py-1 or px-3 py-1.5
- Buttons: px-4 py-2.5 or px-5 py-3

---

## 6. Typography Hierarchy

Use your project's font stacks. But always follow this hierarchy:

| Use | Size | Weight | Notes |
|-----|------|--------|-------|
| Caption | 10px | 400 | `text-[10px]` — use sparingly |
| Metadata/labels | 11px | 400-500 | Monospace font. Uppercase tracking-widest for section labels |
| Secondary body | 12px | 400 | `text-xs` |
| Body | 13-14px | 400 | Primary reading size |
| Titles | 15-16px | 500 | `font-medium` |
| Section headers | 18-20px | 300-500 | Display or body font |
| Hero/display | 22px+ | 300-400 | Display font. Use `font-light` for elegance |

Rules:
- Never skip levels in the hierarchy (don't jump from 12px to 32px)
- Use font weight to create hierarchy, not just size
- Monospace for metadata, labels, timestamps, counts — never for body text
- Display/serif fonts for hero headings and section titles — never for body text
- Body/sans fonts for everything else

---

## 7. Icons — Zero Tolerance for Emoji

- **lucide-react** for React projects. Inline SVGs for non-React
- **NEVER use emoji as icons, logos, favicons, or app icons.** Not in UI, not in favicons, not in `<link rel="icon">` tags, not anywhere user-facing. Emojis render inconsistently across platforms, look unprofessional, and signal laziness
- **NEVER use text symbols** as icons (x, /, >, <, etc.). Use proper SVG icons from the icon library
- **Favicons**: Use a proper SVG file (e.g., `/favicon.svg`) with a designed icon, not an emoji-in-SVG hack like `<text font-size='90'>EMOJI</text>`. Link: `<link rel="icon" type="image/svg+xml" href="/favicon.svg" />`
- Default: `size={16} strokeWidth={1.5}`
- Header icons: 18px. Small/inline: 14px. Feature/hero: 20-24px
- Use `strokeWidth={1}` for decorative, `strokeWidth={2}` for emphasis

---

## 8. Motion Design — MANDATORY

UIs have a time dimension. **Motion is not optional.** Every view transition, every state change, every interaction must be animated. A UI without motion feels broken — like a film with jump cuts where there should be dissolves.

**Golden rule: If something appears, disappears, or changes — it must be animated.** No exceptions. Check every conditional render (`{show && <Component/>}`), every view switch, every list update. If it pops in or out without transition, it's a bug.

### Easing Curves (never linear)
- **Entrances** (decelerate): `cubic-bezier(0.16, 1, 0.3, 1)` — 300-500ms
- **Exits** (accelerate): `cubic-bezier(0.4, 0, 1, 1)` — 200-300ms
- **Hover transitions**: 150-200ms ease
- **Stagger** between items: 50-80ms delay between siblings
- **Spring physics** (Framer Motion): `type: "spring", stiffness: 300, damping: 30` for playful interactions

### Continuous Motion — No Hard Thresholds
- NEVER use hard thresholds/binary if-else for visual effects — use exponential falloff, lerp, spring physics
- Distance effects: `Math.exp(-distance / scale)` not `if (distance < threshold)`
- Mouse tracking: always damped (`current += (target - current) * 0.06`), never instant
- Asymmetric springs: fast deform (0.12), slow release (0.03) for organic feel
- Every visual property change must interpolate. No binary states for opacity, position, size, blur, color

### View Transitions — The Most Important Category
When switching between views (e.g., sidebar nav -> different content, tab switching, route changes):
- **Cross-fade** is the minimum: outgoing content fades out (150ms), incoming fades in (250ms)
- **Directional slide** for spatial navigation: content slides left/right based on nav position, or up from below for drill-down
- **Shared layout animation**: if an element exists in both views (e.g., a card in a list -> hero in detail), animate it continuously between positions using Framer Motion's `layoutId`
- **Staggered entrance**: when new content appears, stagger child elements (cards, sections, list items) with 50-80ms delays. The first element appears immediately; subsequent elements cascade in
- **Keep exiting content in DOM** during transition — don't unmount immediately. Use `AnimatePresence` (Framer Motion) with `mode="wait"` or `mode="popLayout"`

### Framer Motion Patterns (React projects)
```tsx
// View transition wrapper
<AnimatePresence mode="wait">
  <motion.div
    key={currentView}
    initial={{ opacity: 0, y: 12 }}
    animate={{ opacity: 1, y: 0 }}
    exit={{ opacity: 0, y: -8 }}
    transition={{ duration: 0.25, ease: [0.16, 1, 0.3, 1] }}
  >
    {content}
  </motion.div>
</AnimatePresence>

// Staggered children
<motion.div variants={container} initial="hidden" animate="show">
  {items.map(item => (
    <motion.div key={item.id} variants={itemVariant}>...</motion.div>
  ))}
</motion.div>

// Container/item variants
const container = {
  hidden: { opacity: 0 },
  show: { opacity: 1, transition: { staggerChildren: 0.06 } }
};
const itemVariant = {
  hidden: { opacity: 0, y: 8 },
  show: { opacity: 1, y: 0, transition: { duration: 0.3, ease: [0.16, 1, 0.3, 1] } }
};
```

### Layout & Size Transitions — CRITICAL (most commonly missed)
When a container's size changes because its content changed (e.g., switching tabs, expanding/collapsing sections, loading different-length lists), the size change itself MUST be animated. An instant jump in height or width is a jump cut — it's jarring and disorienting. Use Framer Motion's `layout` prop or `motion.div` with `animate={{ height: 'auto' }}` to smoothly transition container dimensions. For tab-switching panels, wrap the content area in a `motion.div` with `layout` so the panel smoothly grows/shrinks as content changes size. This is the **#1 most commonly missed motion pattern** — always check for it.

### Choreography
- Elements enter/exit in coordinated sequence, not all at once
- Stagger delays create flow and hierarchy — the eye is guided through content
- Transitions between states feel connected — never jump cuts
- When something appears, it comes from somewhere (slide, scale, fade from a logical origin)
- When something disappears, it goes somewhere (don't just vanish)

### Spatial Consistency
- Right panel slides from right. Dropdown falls down. Toast rises up
- Sidebar navigation: content slides horizontally based on nav order
- Tab switching: content cross-fades or slides in tab order direction
- Don't violate the user's mental model of where things are

### Micro-Interactions
- **Hover states on everything interactive** — cards lift (`translateY(-2px)`), buttons respond, nav items highlight
- **Press feedback** — subtle scale-down on click (`scale(0.98)`)
- **Focus rings** — smooth transition in, not instant
- **Loading -> loaded** — skeleton pulse -> cross-fade to real content
- **Active indicators** — animate width/position changes on tab underlines, sidebar indicators

### Performance
- Animate only `transform` and `opacity` when possible (GPU-composited)
- Avoid animating `width`, `height`, `margin`, `padding` on large elements
- Keep elements in DOM for exit animations — use `AnimatePresence`, not `{show && <Component/>}`
- Use `will-change` sparingly and only during active animations

### Intentionality
- Every animation should have a reason. "What does this motion communicate?"
- View transitions communicate spatial relationships and context
- Hover states communicate interactivity
- Stagger communicates hierarchy and reading order
- Spring physics communicate playfulness and responsiveness

---

## 9. Border Radius (3 sizes only)

- Small (6px): chips, tags, small buttons — `rounded-[6px]`
- Medium (10px): inputs, cards, dropdowns — `rounded-[10px]`
- Large (16px): panels, modals, overlays — `rounded-[16px]`

Don't use arbitrary radii. Pick one of these three.

---

## 10. Scrollbars

Always custom scrollbars — never default OS scrollbars. The project's index.css should define these, but if not, add them:

```css
@layer base {
  /* WebKit (Chrome, Safari, Edge) */
  ::-webkit-scrollbar { width: 6px; height: 6px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb {
    background: var(--color-border, rgba(128, 128, 128, 0.3));
    border-radius: 3px;
  }
  ::-webkit-scrollbar-thumb:hover {
    background: var(--color-border-hover, rgba(128, 128, 128, 0.5));
  }

  /* Firefox */
  * {
    scrollbar-width: thin;
    scrollbar-color: var(--color-border, rgba(128, 128, 128, 0.3)) transparent;
  }
}
```

- Width: 6px
- Track: transparent
- Thumb: subtle, matches the theme
- Include both WebKit and Firefox support

---

## 11. UI Architecture

Structural rules for how components compose. These prevent bugs where the interface works in one state but breaks on interaction.

### Panel Mutual Exclusion (#1 Panel Bug)
When multiple floating panels can occupy the same screen region, define explicit priority rules. **Only ONE panel per screen zone at a time.** The parent layout component (not individual panels) decides which panel renders.

```tsx
// Right zone: NodeExpander > SprintPanel > SearchPanel > AnalysisPanel
{showExpander ? <NodeExpander /> : sprintActive ? <SprintPanel /> : ...}
```

Individual panels should NOT hide themselves based on sibling state — the orchestrator handles it. Document the priority order in a comment.

### No UI Element Collisions
Before placing ANY positioned element: map the zone, check dynamic states, consolidate clusters, verify bounding boxes. Two elements at the same position with different z-indices still visually overlap.

**Collision prevention checklist:**
1. Grep all siblings using that edge (`grep -n "bottom-4" src/`)
2. Check MAX height/width of each element in all states
3. Use layout coordination store for dependent positions
4. Multiple absolute elements at same edge? Use a single flex container
5. After changes, verify visually

### Navigation Chrome Persists
Headers, toggles, status bars, and footers must NEVER disappear when switching content views. If a toggle switches between "List" and "Chart", it must remain visible in both states. Only the content area below the toggle should swap. **Pattern**: Keep chrome in a stable parent component; render content views as children of a shared scrollable area inside that parent.

### Separate Structure from Content
Shell components own dimensions, borders, resize handles, overflow. Content components fill space they're given. Don't mix structural chrome into content components — swapping content shouldn't accidentally remove structural elements.

### Resize-Aware Layouts
When a panel is resizable, content must adapt gracefully at both minimum and maximum widths. Charts need `overflow-x-auto`; text needs truncation. Always mentally test at the extremes.

### Progressive Disclosure
Default to collapsed/accordion for 10+ items. Never dump all content expanded at once. Dense content earns its space incrementally.

### Loading States (Mandatory)
Every data-dependent view must handle three states: **loading**, **empty**, and **populated**. Never show a blank screen or empty list while data is fetching — show skeleton placeholders that match the shape of real content. Skeletons use `animate-pulse` on surface-colored blocks sized to match real elements (avatar block, text lines, badge shapes).

### Empty States (First-Class Views)
Every selectable slot (panel awaiting selection, list with zero items, feed with no data) needs a designed empty state — not just missing content. Empty states should communicate what the user can do next.

### Controls Must Always Be Reachable
Every interactive affordance must remain accessible regardless of app state. Before implementing a view switch, verify: "Can the user still reach the control that changes this state?" If the control lives inside the component being replaced, extract it to a stable parent.

---

## 12. Technical Gotchas

### CSS 3D Transforms Break Clicks
Never use `perspective`/`preserve-3d`/`translateZ` on clickable elements. Hit testing desyncs from visual position. Use `scale` + `box-shadow` for depth instead.

### CSS Transitions
Never set inline `transition:none` to reset. Use: `el.style.cssText = ''` -> `void el.offsetHeight` -> add class. Let CSS handle transitions entirely.

### cloneNode Duplicates IDs
`cloneNode(true)` copies all IDs. Strip them: `clone.querySelectorAll('[id]').forEach(el => el.removeAttribute('id'))`. Prefer scoped `querySelector` over `getElementById`.

### Stacked Absolute Layers
Always `pointer-events: none` on inactive `position: absolute` layers. Without this, invisible layers capture clicks intended for visible content.

---

## 13. Visual Anti-Patterns — NEVER

- **Low-contrast text in light themes** — the #1 recurring issue, corrected 5+ times. This is NOT a theoretical concern — it happens EVERY TIME a light theme is built. Subtlety does not mean illegibility. **HARD MINIMUMS for light mode:** body text WCAG AA (4.5:1 contrast ratio), secondary text at least as dark as `#4A4A4A`, muted text at least `#6B6B6B`, accent/brand colors darkened 40-50% from dark-mode values. NEVER stack opacity on already-muted colors. **Verify light mode FIRST** after any theme change — dark mode defaults always look fine; light mode is where contrast dies
- Pure black (`#000`) or pure white (`#fff`) — always use tinted neutrals
- Default OS scrollbars
- Emoji as icons or text symbols as icons
- Spacing values not on 4pt grid (no 5px, 7px, 9px, 14px, etc.)
- Generic unstyled HTML form elements
- Hard drop shadows — prefer soft, diffused shadows
- Borders thicker than 1px (unless intentional design choice)
- **Typographic orphans/widows** — never allow a single word (or very short word) to wrap alone onto its own line, especially in centered display text, headlines, hero titles, and pull quotes. Use `<br>` to control line breaks so at least 2-3 words stay together on the last line. Test at multiple viewport widths
- Placeholder text that says "Lorem ipsum" — use realistic content
- Components without hover/focus states
- Abrupt show/hide without transitions — **every appearance/disappearance must be animated**
- View switches that jump-cut between content without cross-fade or slide
- Conditional rendering (`{show && <X/>}`) without `AnimatePresence` for exit animations
- Hardcoded colors in TSX instead of CSS variables
- No `prompt()`, `alert()`, or `confirm()` — always custom inline UI

---

## 14. Composition Principles

- **Generous whitespace** — let content breathe. When in doubt, add more space, not less
- **Visual hierarchy** — every screen should have a clear primary, secondary, and tertiary level
- **Alignment** — everything should align to something. Stray elements feel unfinished
- **Consistency** — same patterns for same purposes throughout the app
- **Restraint** — fewer visual elements, better executed, beat many elements competing for attention

---

## 15. Quality Checklist

Run this checklist before presenting any design work. Every item has been a real failure at least once.

### Visual Quality

- [ ] Light theme contrast passes (body text 4.5:1+, secondary 4.5:1+, muted 3:1+)
- [ ] No emoji used as icons, logos, or favicons — only SVG icons
- [ ] All state transitions animated (no abrupt show/hide anywhere)
- [ ] 4pt spacing grid (no odd pixel values like 5, 7, 9, 14)
- [ ] Border radius from 3-tier system (6px / 10px / 16px)
- [ ] Custom scrollbars (not OS defaults)
- [ ] No pure black or pure white — always tinted neutrals
- [ ] Dark AND light themes tested and both look intentional
- [ ] Icons sized consistently (14/16/18-24px system, uniform stroke width)
- [ ] All custom CSS inside `@layer` blocks (Tailwind v4 — no unlayered overrides)

### Interaction Quality

- [ ] Hover states on all interactive elements
- [ ] Loading states for all async content (skeleton placeholders)
- [ ] Empty states designed for all potentially-empty slots
- [ ] Navigation chrome persists across view changes
- [ ] No typographic orphans in display text
- [ ] Motion feels intentional and communicates relationships
- [ ] Theme toggle persists to localStorage (no re-selection on revisit)
- [ ] No `prompt()`, `alert()`, or `confirm()` — custom inline UI only
- [ ] Dense content uses progressive disclosure (collapsed by default for 10+ items)
- [ ] Only one floating panel visible per screen zone (no overlapping panels)

### Design Integrity

- [ ] Design has a point of view (not a filled template)
- [ ] Applications shown, not just abstract swatches
- [ ] Typography hierarchy is deliberate (no level skipping)
- [ ] Color palette has semantic roles, not just decorative swatches
- [ ] The design could NOT be produced by swapping variables in a template
- [ ] Format matches the content (not defaulting to scrollytelling/interactive story)
