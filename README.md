<div align="center">

# claudePPT

### Turn words into world-class presentations. Instantly.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-blueviolet)](https://claude.ai)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Dheeraj12789/claudePPT/pulls)
[![10 Themes](https://img.shields.io/badge/Themes-10_built--in-orange)](#themes)
[![15+ Components](https://img.shields.io/badge/Components-15+-teal)](#features)

**A Claude Code skill that generates production-ready HTML presentations from natural language.**

Zero dependencies · Zero build steps · Open in any browser · Print to pixel-perfect PDF

[Install](#installation) · [Usage](#usage) · [Themes](#themes) · [Examples](examples/) · [Contributing](#contributing)

</div>

---

## Why claudePPT?

Most AI presentation tools give you bullet points on colored rectangles. claudePPT generates **agency-quality decks** — with data visualizations, comparison tables, narrative structure, and a complete design system.

**One prompt. One HTML file. Done.**

```
> Create a pitch deck for a fintech startup that automates invoice processing
```

What you get:
- A single `.html` file — no React, no npm, no build step
- **1440 × 810px** slides (16:9 widescreen)
- Pixel-perfect **PDF export** via Cmd+P / Ctrl+P
- Professional **three-act narrative** (10–14 slides)
- CSS-only **data visualizations** — bar charts, donut charts, trend lines
- **Three-color rule** — every slide uses max 3 colors

---

## Themes

10 enterprise-grade color palettes, each with a complete CSS custom property system:

| # | Theme | Palette | Best For |
|:---:|-------|---------|----------|
| 01 | **Classic Light** | Warm white + blue | Corporate, SaaS, general purpose |
| 02 | **Midnight Dark** | Dark + soft blue glow | Tech, product launches |
| 03 | **Executive Gold** | Near-black + brass gold | Investor decks, board presentations |
| 04 | **Navy Orange** | Deep navy + burnt orange | Enterprise, government |
| 05 | **Minimal Mono** | Pure black & white | Editorial, design-forward |
| 06 | **Forest Green** | Deep green + warm neutrals | Sustainability, healthcare |
| 07 | **Warm Slate** | Warm grays + sienna | Real estate, consulting |
| 08 | **Cream Noir** | Cream + bold red | Media, legal, bold brands |
| 09 | **Ice Blue** | Cool white + muted teal | Healthcare, AI/ML, fintech |
| 10 | **Indigo Night** | Dark + deep indigo | Creative tech, developer tools |

> Plus: generate **custom themes** from any single brand color.

---

## Installation

### Quick install (one command)

```bash
git clone https://github.com/Dheeraj12789/claudePPT.git ~/.claude/skills/claudePPT
```

### Or copy just the skill file

```bash
mkdir -p ~/.claude/skills/claudePPT
curl -o ~/.claude/skills/claudePPT/SKILL.md \
  https://raw.githubusercontent.com/Dheeraj12789/claudePPT/main/.claude/skills/claudePPT/SKILL.md
```

### For development (clone + symlink)

```bash
git clone https://github.com/Dheeraj12789/claudePPT.git ~/claudePPT
ln -s ~/claudePPT/.claude/skills/claudePPT ~/.claude/skills/claudePPT
```

> **That's it.** The skill auto-activates when you ask Claude for a deck, presentation, slides, pitch deck, or PPT.

---

## Usage

Open Claude Code and describe what you need:

```
> Create a pitch deck for a fintech startup that automates invoice processing

> Make a dark-themed investor memo for a Series A raise, $5M ARR, 3x growth

> Generate a security compliance deck for an enterprise SaaS product, use the Forest theme

> Build a brand guidelines document with our colors #1A56DB and #C8291C
```

### Customization

Tell Claude what you want and it maps everything to the design system:

| What you say | What happens |
|:---|:---|
| "Use #1A56DB as the primary color" | Maps to full token system (accent, bg, border) |
| "Add our logo from ./logo.png" | Logo on every slide + print output |
| "Use Space Grotesk" | Applies matching font pairing |
| "Use the Midnight theme" | Full dark theme with all tokens |
| "For Acme Corp" | Company in title, cover, CTA slides |
| "For investors" | Adjusts tone, depth, and data density |
| "Keep it to 8 slides" | Respects count, adjusts structure |

---

## Features

### Design System
- **10 built-in themes** with full CSS custom property systems
- **8 font pairings** — Inter, Playfair Display, Space Grotesk, DM Sans, and more
- **Three-color rule** — max 3 colors per slide for professional clarity
- **Enterprise-grade palettes** — no Tailwind defaults, think McKinsey & Goldman Sachs

### Components
- **15+ reusable patterns** — cards, pills, grids, comparison tables, quote blocks, flow steps, timelines
- **CSS-only data viz** — bar charts, donut charts (conic-gradient), vertical bars, SVG trend lines
- **Comparison tables** — with highlight rows and accent headers
- **Number badges, step flows, progress bars** — all CSS, no JavaScript required

### Display Modes
- **Presentation mode** — keyboard navigation, animated transitions, slide dots, progress bar
- **Scroll mode** — all slides stacked vertically for long-form documents (15+ slides)

### Print & Export
- **Pixel-perfect PDF** — `@page` rules at 1440×810px with zero margins
- **Fixed font sizes** — `clamp()` values resolve to exact sizes in print
- **Dark/accent slide support** — proper background colors in print CSS

### Content Intelligence
- **Three-act narrative** — every deck follows problem → solution → proof
- **Assertion headlines** — "We grew 3x" not "Growth metrics"
- **Data-driven** — at least 2 visualizations per deck with named sources
- **50-word max** per slide — no walls of text

---

## Examples

The [`examples/`](examples/) directory contains **10 complete presentations** — one per theme.

Open any `.html` file directly in your browser:

| File | Theme | Type |
|:---|:---|:---|
| `01-classic-light.html` | Classic Light | Pitch Deck |
| `02-midnight-dark.html` | Midnight Dark | Product Explainer |
| `03-executive-gold.html` | Executive Gold | Investor Memo (scroll) |
| `04-navy-orange.html` | Navy Orange | Sales Deck |
| `05-minimal-mono.html` | Minimal Mono | Whitepaper (scroll) |
| `06-forest-green.html` | Forest Green | Security & Compliance |
| `07-warm-slate.html` | Warm Slate | Case Study |
| `08-cream-noir.html` | Cream Noir | Competitive Analysis |
| `09-ice-blue.html` | Ice Blue | Demo Deck |
| `10-indigo-night.html` | Indigo Night | Brand Guidelines (scroll) |

---

## How It Works

claudePPT is a single `SKILL.md` file (~960 lines) that teaches Claude how to be a presentation designer. It encodes:

| Layer | What it covers |
|:---|:---|
| **Architecture** | 1440×810px slide sections with flex centering |
| **Design System** | CSS custom properties for colors, spacing, typography |
| **Themes** | 10 complete `:root` variable blocks |
| **Typography** | Exact sizes, weights, and line heights for every text level |
| **Components** | 15+ reusable HTML/CSS patterns |
| **Narrative** | Three-act structure, slide sequencing, assertion headlines |
| **Content Rules** | Data-driven, no filler, three-color max, no emoji |
| **Quality Gate** | 25+ validation criteria checked for every deck |

No magic. No API calls. Just a well-engineered prompt that produces consistent, professional output.

---

## Contributing

Contributions are welcome! Whether it's new themes, components, bug fixes, or documentation improvements.

1. Fork the repo
2. Create your branch (`git checkout -b feature/new-theme`)
3. Commit your changes
4. Push to the branch (`git push origin feature/new-theme`)
5. Open a Pull Request

See the [examples/](examples/) directory for the expected output quality.

---

## Compatibility

| Platform | Status |
|:---|:---|
| Claude Code (CLI) | Fully supported |
| Claude Code (VS Code) | Fully supported |
| Cursor | Compatible (copy SKILL.md to .cursor/skills/) |
| Other AI editors | Compatible (follow skill file conventions) |

---

## License

[MIT](LICENSE) — use it however you want.

---

<div align="center">

**Built with Claude Code**

[Report an issue](https://github.com/Dheeraj12789/claudePPT/issues) · [Request a theme](https://github.com/Dheeraj12789/claudePPT/issues/new)

</div>
