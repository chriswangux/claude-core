# Claude Core

**Portable quality packages for Claude Code.** Drop a module into your project's `.claude/` directory and immediately raise the bar on what your AI assistant produces.

Each module is an independent package of markdown instruction files — no runtime dependencies, no framework lock-in, no build step. Copy the files, add a snippet to your CLAUDE.md, and the quality difference is instant.

Distilled from 4+ months of daily human-AI collaboration across 95 projects.

## Modules

| Module | What It Does | Status |
|--------|-------------|--------|
| **[designCraft](./designCraft/)** | Elevates frontend/UI output from "functional template" to world-class design. Motion, theming, typography, spacing, anti-patterns, quality checklists. | Available |

More modules coming — engineering craft, writing quality, architecture patterns, and more.

## How It Works

Each module contains:
- **`.claude/` directory** — instruction files that Claude Code reads when working in the module's domain
- **`CLAUDE.md.snippet`** — a block to paste into your project's CLAUDE.md that tells Claude when to read which files
- **`README.md`** — installation guide and what's included

### Quick Install (any module)

```bash
# 1. Copy the module's .claude files into your project
cp -r _ClaudeCore/{module}/.claude/* your-project/.claude/

# 2. Add the snippet to your CLAUDE.md
cat _ClaudeCore/{module}/CLAUDE.md.snippet >> your-project/CLAUDE.md
```

### Global Install (all projects)

```bash
cp -r _ClaudeCore/{module}/.claude/* ~/.claude/
cat _ClaudeCore/{module}/CLAUDE.md.snippet >> ~/.claude/CLAUDE.md
```

## Philosophy

AI output quality is not a capability problem — it's an instruction problem. These modules are the accumulated corrections, standards, and taste calibrations that turn "good enough" into "would an expert ship this?" Each rule was learned the hard way across real projects, not theorized from best practices.

The modules provide **methodology**, not **specifics**. Bring your own design tokens, your own code style, your own brand. The standards ensure quality regardless of aesthetic direction.

---

*Source: Quality systems developed through intensive human-AI collaboration. The rules are opinionated by design — standards without opinions are templates.*
