# Design Craft

**Portable design quality system for Claude Code.** Elevate your AI's frontend output from "functional template" to "would a senior designer at Pentagram ship this?"

Distilled from 4+ months of daily human-AI design collaboration across 95 projects — brand identities, native desktop apps, ambient visualizers, agentic product interfaces, and multi-agent design sprints. Every rule was learned from real corrections, not theoretical best practices.

## What This Is

A set of markdown instruction files that teach Claude Code how to produce world-class design. Drop them into your project's `.claude/` directory, add a snippet to your CLAUDE.md, and your AI assistant immediately starts producing higher-quality frontend output.

## What This Is NOT

- **Not a design system.** No specific colors, fonts, or brand tokens. Bring your own palette.
- **Not a component library.** No pre-built UI components. Build your own to these standards.
- **Not framework-specific.** The principles are universal. Implementation examples use React + Tailwind v4 + Framer Motion (the most common modern stack), but the design rules apply regardless.

## What's Included

| File | Purpose | When Claude Reads It |
|------|---------|---------------------|
| `design-standards.md` | Operating rulebook — spacing, motion, themes, typography, UI architecture, quality checklist | Every UI task |
| `design-taste.md` | Mindset calibration — what separates template output from world-class design, anti-template patterns, reference comparison | Significant design work |
| `procedural-design.md` | Parameter-space design — for generative/tunable UIs (visualizers, theming, ambient) | When building tunable UIs |
| `commands/frontend.md` | `/frontend` slash command — guided workflow with full checklist | When user invokes `/frontend` |

Plus `CLAUDE.md.snippet` — the text to paste into your project's CLAUDE.md.

## Installation

### Option A: Per-Project (recommended)

```bash
# 1. Copy the .claude files into your project
cp -r _designCraft/.claude/design-standards.md your-project/.claude/
cp -r _designCraft/.claude/design-taste.md your-project/.claude/
cp -r _designCraft/.claude/procedural-design.md your-project/.claude/
mkdir -p your-project/.claude/commands
cp -r _designCraft/.claude/commands/frontend.md your-project/.claude/commands/

# 2. Add the snippet to your project's CLAUDE.md
cat _designCraft/CLAUDE.md.snippet >> your-project/CLAUDE.md
```

### Option B: Global (all projects)

```bash
# 1. Copy to your global Claude config
cp _designCraft/.claude/design-standards.md ~/.claude/
cp _designCraft/.claude/design-taste.md ~/.claude/
cp _designCraft/.claude/procedural-design.md ~/.claude/
mkdir -p ~/.claude/commands
cp _designCraft/.claude/commands/frontend.md ~/.claude/commands/

# 2. Add the snippet to your global CLAUDE.md
cat _designCraft/CLAUDE.md.snippet >> ~/.claude/CLAUDE.md
```

### Option C: Cherry-pick

If you only want part of the system:
- **Just the taste calibration:** Copy `design-taste.md` alone — it's self-contained and has the highest impact-per-line
- **Just the technical rules:** Copy `design-standards.md` alone — it's the operational checklist
- **Full system:** Copy all files for the complete experience

## How to Customize

The package provides the **methodology**, not the **tokens**. You provide:

- **Your color palette** — define dark and light values following the pairing methodology in `design-standards.md`
- **Your typography** — choose fonts with intention, following the hierarchy and pairing rules
- **Your brand identity** — the standards ensure quality, but the aesthetic is yours

The contrast minimums, spacing grid, motion curves, and architectural patterns are universal — they work with any visual direction.

## What Changes in Practice

**Before (default AI output):**
- Single-theme (dark only) with no toggle
- Emoji as favicons and UI icons
- No motion — abrupt show/hide everywhere
- Random spacing (5px here, 14px there, 7px somewhere else)
- Template-like three-card grids, hero+subtitle+two-buttons layouts
- `prompt()` and `alert()` for user interaction
- Default OS scrollbars

**After (with Design Craft):**
- Light/Dark/System toggle with independently optimized palettes, persisted to localStorage
- Proper SVG icons with consistent sizing and stroke width
- Every state change animated with intentional easing and choreography
- Strict 4pt spacing grid, three-tier border radius, typographic hierarchy
- Distinctive layouts with a point of view — not recognizable as a template
- Custom inline UI for all interactions
- Styled scrollbars that match the theme

## The Key Insight

AI design output is not bad because the AI lacks capability — it's bad because nobody told the AI what "good" looks like. These files are 1,264 lines of accumulated design taste, encoded as instructions. They are the difference between Level 1 ("functional and clean") and Level 2 ("would a senior designer at Pentagram ship this?").

---

*Source: Design quality system developed through 4+ months of daily collaboration across 95 projects. The rules are opinionated by design — a design system without opinions is a template.*
