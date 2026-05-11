# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A single-file static HTML landing page for 口コミ365 奈良支社 — a Japanese AI-powered Google Maps review management and MEO (Map Engine Optimization) service operated by MST Consulting (北野 雅夫). There is no build system, no package manager, and no JavaScript framework.

## Development

**To preview**: Open `index.html` directly in a browser. No server required for local development, though some browsers restrict external resource loading (Google Fonts, ibb.co images) without a server. Use any static file server if needed:

```bash
python3 -m http.server 8080
```

There are no lint commands, test commands, or build steps.

## File Structure

The entire site is `index.html` — all CSS is embedded in a `<style>` block in `<head>`, and all HTML sections follow sequentially in `<body>`. There are no external JS files or local assets; images are hosted on ibb.co and fonts are loaded from Google Fonts.

## CSS Architecture

CSS custom properties are defined on `:root` at the top of the style block and must be used for all colors:

```css
--gold: #C9A84C   --gold-light: #F0D080   --gold-pale: #FDF6E3
--dark: #1A1A2E   --navy: #0F3460         --navy2: #16213E
--red: #E63946    --green: #2D6A4F        --green2: #40916C
--orange: #F4631E --bg: #F8F4EE           --white: #fff
--cyan: #7EE8FA
```

Each section has its own CSS comment block (e.g., `/* ========== HERO ========== */`) and a corresponding BEM-style class namespace (`.hero-*`, `.problem-*`, `.why-*`, etc.). Follow this pattern when adding sections.

## Page Sections (in order)

1. **Hero** — gradient dark background, two-column grid (text left, card right), collapses to single column on mobile
2. **Problem** (`.problem`) — white background, 3-column problem cards with red left-border accent
3. **Why** (`.why`) — cream background, 6-column feature cards with gold top-border
4. **Cases** (`.cases`, `id="cases"`) — white background, 6 case study cards with navy top-border
5. **Video** (`.video-sec`) — YouTube iframe embed
6. **Profile** (`.profile`) — 2-column cards for local representative and parent company CEO
7. **FAQ** (`.faq`) — 2-column grid of Q&A items with gold left-border
8. **Flow** (`.flow`) — 4-step horizontal flow with connecting line via `::before` pseudo-element
9. **CTA Final** (`.cta-final`, `id="cta"`) — red gradient, QR code + LINE ID + signup URL
10. **Footer** — dark background, logo left / copyright right

## Responsive Breakpoint

All multi-column grids collapse to single-column at `max-width: 768px`. The hero card (`.hero-card`) is hidden entirely on mobile (`display:none`). The flow grid becomes 2-column instead of 4-column.

## Key External Dependencies

- **Google Fonts**: Noto Sans JP (body), Noto Serif JP (headings), Oswald (numbers/stats)
- **Images**: Hosted on `i.ibb.co` — QR code and profile photos
- **YouTube embed**: `https://www.youtube.com/embed/Y6vWix1_2SQ`
- **CTA signup link**: `https://meo-tools.com/users/sign_up?agency=mr5sf5f7`
- **LINE ID**: masasan27
