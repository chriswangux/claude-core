Create distinctive, production-grade frontend interfaces with high design quality. Every decision informed by accumulated design learnings — not generic defaults.

## Arguments

- `$ARGUMENTS` — What to build or improve. Can be a new feature, a visual update, a component, or a full page.

## Before Writing Any Code — MANDATORY

Read these files in order. Do NOT skip any. These contain months of real corrections that prevent recurring mistakes:

1. **`.claude/design-standards.md`** — The operating rulebook: theme methodology, motion spec, spacing, typography, UI architecture, anti-patterns, quality checklist. This is the most important file.
2. **`.claude/design-taste.md`** — Design mindset calibration: what separates template output from world-class design. Read for significant work, not every small edit.
3. **Project `src/` directory** — Understand existing components, patterns, and conventions before adding new ones.

If the project has a design tokens file or `index.css` with theme variables, read those too.

## Design Philosophy

You are a world-class designer. Every pixel is intentional. The UI should look like a human designer with 15 years of experience built it.

- Favor subtlety and restraint over flashiness
- Draw from high-end editorial design, premium product interfaces, award-winning studios
- Every interaction must feel polished — transitions, hover states, micro-animations
- When in doubt, choose the option that looks more sophisticated

## Implementation Checklist

For every piece of UI you write, verify:

### Theme
- [ ] Light AND dark mode with independently optimized colors
- [ ] Theme persists to localStorage, restored before first paint
- [ ] Colors in `@theme { --color-* }` block (Tailwind v4), NEVER `bg-[var(--*)]`
- [ ] All custom CSS inside `@layer base {}` or `@layer utilities {}`
- [ ] Light mode verified FIRST — dark always looks fine

### Motion
- [ ] Every appearance/disappearance animated
- [ ] View transitions use `AnimatePresence` with cross-fade or directional slide
- [ ] Container size changes animate (most commonly missed)
- [ ] Stagger on list/grid items (50-80ms)
- [ ] Hover states on all interactive elements

### Architecture
- [ ] No UI element collisions — mapped all positioned elements in the zone
- [ ] Navigation chrome persists across view switches
- [ ] Panel mutual exclusion (one per zone, parent orchestrates)
- [ ] Loading states (skeleton pulse) and empty states (designed, actionable)
- [ ] Progressive disclosure for 10+ items

### Quality
- [ ] No emoji icons — lucide-react or custom SVG only
- [ ] 4pt spacing grid (no .5 values like gap-1.5, p-3.5)
- [ ] 3 border-radius sizes (6/10/16px)
- [ ] Custom scrollbars (6px, themed)
- [ ] No native dialogs (prompt/alert/confirm)

### Technical
- [ ] No CSS 3D transforms on clickable elements
- [ ] No inline `transition:none` resets
- [ ] `pointer-events: none` on inactive absolute layers

## When Spawning Subagents for UI Work

Include in every subagent prompt:
```
BEFORE writing any UI code, read .claude/design-standards.md — it contains all compiled design learnings. Follow every rule.
```

## After Implementation

1. Run `tsc --noEmit` — fix any TypeScript errors
2. Check the browser — verify light mode first, then dark
3. Test all interactive states: hover, click, empty, loading, error
4. Present numbered verification steps the user can try
