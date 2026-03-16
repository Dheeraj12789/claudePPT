# claudePPT

A Claude Code skill that generates world-class single-file HTML presentations.

**Zero dependencies. Zero build steps. Open in any browser. Print to pixel-perfect PDF.**

---

## What It Does

Ask Claude for a presentation and get a self-contained `.html` file that:

- Renders at **1440 x 810px** (16:9 widescreen)
- Prints to **pixel-perfect PDF** via Cmd+P / Ctrl+P
- Uses a **complete design system** with CSS custom properties
- Follows a **three-act narrative structure** (10–14 slides)
- Requires **no build step**, no npm, no framework — just open the file

## Themes

| # | Theme | Style | Best For |
|---|-------|-------|----------|
| 01 | Classic Light | Warm white + blue | Corporate, SaaS, general purpose |
| 02 | Midnight Dark | Dark + soft blue glow | Tech, product launches |
| 03 | Executive Gold | Near-black + brass gold | Investor decks, board presentations |
| 04 | Navy Orange | Deep navy + burnt orange | Enterprise, government |
| 05 | Minimal Mono | Pure black & white | Editorial, design-forward |
| 06 | Forest Green | Deep green + warm neutrals | Sustainability, healthcare |
| 07 | Warm Slate | Warm grays + sienna | Real estate, consulting |
| 08 | Cream Noir | Cream + bold red | Media, legal, bold brands |
| 09 | Ice Blue | Cool white + muted teal | Healthcare, AI/ML, fintech |
| 10 | Indigo Night | Dark + deep indigo | Creative tech, developer tools |

You can also generate **custom themes** from any single brand color.

## Installation

### Option 1: Clone into your skills directory

```bash
git clone https://github.com/Dheeraj12789/claudePPT.git ~/.claude/skills/claudePPT
```

### Option 2: Copy just the skill file

```bash
mkdir -p ~/.claude/skills/claudePPT
curl -o ~/.claude/skills/claudePPT/SKILL.md \
  https://raw.githubusercontent.com/Dheeraj12789/claudePPT/main/.claude/skills/claudePPT/SKILL.md
```

### Option 3: Clone and symlink (for development)

```bash
git clone https://github.com/Dheeraj12789/claudePPT.git ~/claudePPT
ln -s ~/claudePPT/.claude/skills/claudePPT ~/.claude/skills/claudePPT
```

## Usage

Open Claude Code and ask for a presentation:

```
> Create a pitch deck for a fintech startup that automates invoice processing

> Make a dark-themed investor memo for a Series A raise, $5M ARR, 3x growth

> Generate a security compliance deck for an enterprise SaaS product, use the Forest theme

> Build a brand guidelines document with our colors #1A56DB and #C8291C
```

The skill **auto-activates** when you ask for a deck, presentation, slides, pitch deck, or PPT.

### Customization

Provide any of these in your prompt:

| Parameter | Example |
|-----------|---------|
| **Brand colors** | "Use #1A56DB as the primary color" |
| **Logo** | "Add our logo from ./logo.png" |
| **Font** | "Use Space Grotesk" |
| **Theme** | "Use the Midnight theme" or just "dark" |
| **Company** | "For Acme Corp" |
| **Industry** | "Enterprise security" |
| **Audience** | "For investors" / "For customers" / "Internal" |
| **Slide count** | "Keep it to 8 slides" |

## Examples

The [`examples/`](examples/) directory contains 10 complete presentations — one per theme. Open any `.html` file directly in your browser to preview.

## Features

- **10 built-in themes** with full CSS custom property systems
- **8 font pairings** from Google Fonts (Inter, Playfair Display, Space Grotesk, and more)
- **15+ components**: cards, pills, grids, comparison tables, quote blocks, flow steps, timelines
- **CSS-only data visualizations**: bar charts, donut charts, vertical bars, SVG trend lines
- **Two display modes**: presentation (keyboard nav + transitions) and scroll (document-style)
- **Print-perfect PDF**: `@page` rules with fixed font sizes for clean output
- **Three-act narrative**: every deck follows problem → solution → proof
- **Three-color rule**: max 3 colors per slide for professional clarity
- **No emoji**: arrows (→), checkmarks (✓), and badges only

## How It Works

The skill is a single `SKILL.md` file (~960 lines) that teaches Claude how to be a presentation designer. It encodes:

1. **Slide architecture** — 1440×810px sections with flex centering
2. **Design system** — CSS custom properties for colors, spacing, typography
3. **10 theme presets** — complete `:root` variable blocks ready to use
4. **Typography scale** — exact sizes and weights for every text level
5. **Component library** — 15+ reusable patterns with HTML/CSS
6. **Narrative methodology** — three-act structure, slide sequencing rules
7. **Content rules** — data-driven, no filler, three-color max
8. **Quality checklist** — 25+ validation criteria for every deck

## License

[MIT](LICENSE)
