# Procedural Design — Design Philosophy for AI-Native Products

A design philosophy for AI-native products: treat visual and interactive design as **procedural systems** — not fixed pixel-perfect layouts. Define the design space with parameters, expose those parameters as user controls, and let people navigate the possibility space rather than receive a single static outcome.

This is how to approach design with AI. The AI generates the design space. The human directs and tunes.

## The Core Idea

Traditional design: a designer picks one exact color, one exact animation speed, one exact shape — ships it.

Procedural design: a designer defines the **parameter space** — the ranges of colors, speeds, shapes, densities — and ships the **controllers alongside the design**. The user becomes a co-designer, tuning the experience to their taste, context, or mood.

This isn't "customization" in the settings-page sense. This is the design itself being procedural — the parameters ARE the design, the presets are curated starting points, and the controllers are first-class UI.

## When to Apply This

Apply procedural design thinking whenever building:

- **Generative visuals** — animations, particle systems, shaders, visualizers, backgrounds
- **Ambient environments** — wallpapers, space scenes, orb animations, cursor effects
- **Interactive canvases** — anything where the user inhabits a visual space
- **Theming systems** — where "Light/Dark" is just two presets in a larger space
- **Any feature with tunable behavior** — audio reactivity, motion sensitivity, density, speed

Do NOT apply to:
- Form layouts, data tables, or transactional UI (these need fixed, predictable design)
- Typography scales and reading experiences (readability is not a tuning exercise)

## Architecture Pattern

### 1. Define the Parameter Space

Every procedural element needs a typed parameter definition:

```typescript
interface SpaceParams {
  stars: { density: number; speed: number; size: number; connections: number; opacity: number }
  cursor: { reactivity: number; radius: number; force: number }
  meteors: { rate: number; size: number }
}
```

Parameters should be:
- **Bounded** — min/max with sensible defaults
- **Named semantically** — `density`, `reactivity`, `warmth` — not `param1`
- **Grouped by concern** — Stars, Cursor, Neural Net — not one flat list
- **Smoothly interpolated** — changes animate, never snap

### 2. Create Curated Presets

Presets are named entry points into the parameter space. They aren't modes — they're bookmarks. Users should be able to start from a preset and then fine-tune.

```typescript
const PRESETS: Record<string, SpaceParams> = {
  default: { stars: { density: 2.5, speed: 3.0, ... }, ... },
  calm:    { stars: { density: 1.0, speed: 1.0, ... }, ... },
  dense:   { stars: { density: 5.0, speed: 2.0, ... }, ... },
}
```

**Preset rules:**
- Always include a "Default" preset — the designer's intended experience
- Presets are visual tiles or icons, not dropdowns
- 3-6 presets is the sweet spot — enough variety without overwhelm
- Preset names should be evocative, not technical: "Calm", "Dense", "Ember", "Nebula"

### 3. Build the Controller UI

Controllers are **first-class UI** — not buried in settings. They should feel like part of the product, not an afterthought.

**Controller types by parameter type:**

| Parameter | Control | Notes |
|-----------|---------|-------|
| Continuous (0-1, 0-10) | Slider with value label | Show current value, snap to presets optionally |
| Discrete options | Icon tiles / segmented | Visual tiles > dropdowns, always |
| Color | Swatch circles | With active ring indicator |
| On/Off | Toggle or segmented pair | "Light / Dark", not a checkbox |
| Preset selection | Icon tiles with labels | Grid of small visual previews |

**UI rules:**
- **Never use dropdowns** for visual/aesthetic choices — always visual selectors (tiles, swatches, segments)
- Dropdowns are acceptable ONLY for long lists of non-visual items (voices, fonts, files)
- Group controls by concern with section labels (uppercase, small, muted)
- Show a **live preview** when possible — the user should see the effect immediately
- Include a **Reset** affordance per section or globally
- Controller panels float as a card on the right (no full-screen overlay) — they're tools beside the canvas, not blocking it. The panel auto-reads the app's CSS custom properties to match its theme (light/dark)
- Animate between states — when the user picks a new preset or drags a slider, the transition should be smooth (lerp uniforms, spring physics, CSS transitions)

### 4. Two-Tier Separation: Form vs. Color

When a procedural element has both structural variety (shape, animation type) and aesthetic variety (color palette), **separate them into two tiers:**

```
Tier 1: SHAPE / FORM / ANIMATION TYPE
  → Fundamentally different geometry, behavior, or algorithm
  → Orb, Knot, Gem, Ripple, Flame
  → Particle, Geometric, Volumetric, Glitch

Tier 2: COLOR / PALETTE / TONE
  → Same form, different aesthetic
  → Ember, Plasma, Nebula, Crystal
  → Warm, Cool, Neutral, Custom
```

This lets users mix-and-match: a Knot shape with a Nebula palette. The combinatorics multiply the design space without multiplying the code.

### 5. State Reactivity

Procedural designs should **react to application state**, not just user input:

- **Audio level** → displacement, glow intensity, particle speed
- **Agent state** (idle/thinking/speaking) → color shift, animation speed, energy level
- **Time of day** → warmth, brightness
- **User interaction** (hover, click, drag) → local perturbation, ripple effects

State reactivity makes the design feel alive. Each state needs its own parameter set that the system smoothly interpolates toward.

```typescript
const STATE_CONFIGS: Record<AgentState, ShapeConfig> = {
  idle:      { speed: 0.3, displacement: 0.06, glow: 0.5 },
  thinking:  { speed: 1.5, displacement: 0.18, glow: 1.0 },
  speaking:  { speed: 0.9, displacement: 0.14, glow: 0.8 },
}
```

### 6. Store Pattern

Use Zustand for procedural parameters. Keep shape/palette/params in the global store so all components can react:

```typescript
interface ProceduralState {
  shape: ShapeType
  palette: PaletteType
  params: ParameterValues
  setShape: (s: ShapeType) => void
  setPalette: (p: PaletteType) => void
  setParam: (key: string, value: number) => void
}
```

## Implementation Notes

Build a design controller component for your project following these guidelines:

- **Shortcut**: Register a keyboard shortcut (recommended: Cmd+Shift+D / Ctrl+Shift+D) to toggle the panel
- **Panel**: Floating card on the right side (fixed position, ~380px wide, rounded corners, shadow), theme-aware
- **Controls**: Color pickers for colors, range sliders for numeric values, select/tiles for discrete options
- **Persistence**: Save values to localStorage, restore before first paint
- **CSS mechanism**: Apply via `document.documentElement.style.setProperty(cssVar, value)` for instant, non-destructive updates
- **Standard base sections** every project should start with:
  1. Colors — bg, text-primary, text-secondary, text-muted, accent, surface, border
  2. Typography — font family, body size, line height
  3. Layout — max-width, padding, gap, border-radius
  4. Motion — transition speed, spring damping, spring stiffness
- Add project-specific sections on top (visualization params, game params, animation configs)

## Summary

The procedural design mindset:
1. **Design the space, not the point** — define ranges and parameters, not fixed values
2. **Presets are curated starting points** — not the only options
3. **Controllers are first-class UI** — visual, immediate, part of the experience
4. **Separate form from color** — two-tier system multiplies variety
5. **React to state** — the design is alive, not a wallpaper
6. **Smooth everything** — lerp, spring, transition — never snap
7. **Keyboard shortcut to toggle the controller** — every project, every surface
