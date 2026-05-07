# Namecard.ai — Redesign

Visual + UX redesign of [namecard.ai](https://namecard.ai/), Chainsight's AI-powered professional networking platform.

## Preview

### Landing page

![Landing page](screenshots/landing.png)

### Product app

![Product search page](screenshots/product-search.png)

## Files

- `index.html` — Landing page (final)
- `app.html` — Product app mockup with three pages: Search / Matches / Profile (final)
- `screenshots/` — Preview images
- `archive/` — Earlier iterations kept for reference

## Design system

**Landing page** — Brand-forward, warm/inviting
- Colors: Yellow `#FCDC2A` + Stone gray (`#1C1917` / `#57534E` / `#A8A29E`)
- Typography: Geist (display), IBM Plex Sans (body)
- Personality: 2px borders, subtle drop shadows, yellow as a frequent accent

**Product app** — Tool-forward, calm/utilitarian
- Colors: Yellow `#FCDC2A` + Slate cool gray (`#0F172A` / `#475569` / `#94A3B8`)
- Typography: Geist (display), Inter (body), JetBrains Mono (numbers)
- Personality: 1px borders, ink-on-white surfaces, yellow only as semantic accent (mutual indicators, active states, key CTAs)

The two surfaces share the brand color and logo, but use different gray families and body fonts to match their roles — the landing page convinces, the product helps you work.

## Local preview

```bash
# Just open the files
open index.html
open app.html

# Or run a local server
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Tech stack

Static HTML + inline CSS + vanilla JS. No build step. No framework.

External dependencies (loaded via CDN):
- [Geist](https://fonts.google.com/specimen/Geist), [Inter](https://fonts.google.com/specimen/Inter), [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (Google Fonts)
- [Tabler Icons webfont](https://tabler.io/icons) (jsdelivr)

## Deploying

This repo works as-is on:
- GitHub Pages (set source to `main` branch, root)
- Netlify / Vercel (drag and drop, no config)
- Any static host

## Status

Mockup / prototype. Not connected to a backend. Search, ROI calculator, and FAQ accordion all run on static JS.
