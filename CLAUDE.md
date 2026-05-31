# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the site

No build step. Open `Portfolio/index.html` directly in a browser, or serve with any static HTTP server:

```
python -m http.server 8000
```

Then visit `http://localhost:8000/Portfolio/`.

## Architecture

Static multi-page HTML portfolio with zero dependencies and no build tooling.

**Files:**
- `Portfolio/index.html` — home / hero
- `Portfolio/about.html` — biography
- `Portfolio/projects.html` — project showcase
- `Portfolio/resume.html` — CV (print-optimized)
- `Portfolio/styles.css` — global design system (tokens, reset, nav, shared components)
- `Portfolio/pages.css` — page-specific layouts
- `Portfolio/main.js` — shared behaviors (theme toggle, mobile nav, scroll reveal, copyright year)
- `Portfolio/image-slot.js` — `<image-slot>` custom Web Component for drag-and-drop image upload

## Design system

All design tokens are CSS custom properties on `:root` in `styles.css`. Dark mode is toggled by setting `data-theme="dark"` on `<html>` and persisted to `localStorage` under the key `me-theme`.

**Token groups:** colors (`--cream`, `--paper`, `--paper-2`, `--ink`, `--ink-soft`, `--ink-faint`, `--clay`, `--clay-deep`), typography (`--font-sans`, `--font-mono`), layout (`--maxw: 1180px`, `--gutter`, `--radius: 14px`), animation (`--ease`, `--shadow`).

Fluid sizing uses `clamp()` throughout. The custom easing is `cubic-bezier(0.22, 1, 0.36, 1)`.

## Scroll-reveal animations

Elements get the class `reveal` in HTML. `main.js` uses `IntersectionObserver` to add the class `in` when they enter the viewport, triggering the CSS transition defined in `styles.css`. Stagger delays are set via `--delay` custom property inline.

## `<image-slot>` component

Defined in `image-slot.js`. Accepts drag-and-drop or click-to-upload images (PNG/JPEG/WebP/AVIF). Downscales to 1200 px max and encodes to WebP at quality 0.85. Supports reframe mode (double-click) with pan and aspect-locked resize. State is persisted to a `.image-slots.state.json` sidecar file when running in the Omelette runtime; falls back to in-memory storage otherwise.

Shape is set via the `shape` attribute: `rect`, `rounded`, `circle`, `pill`, or a custom `clip-path` string.
