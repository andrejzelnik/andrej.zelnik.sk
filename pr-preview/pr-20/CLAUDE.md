# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A plain HTML/CSS personal landing page for [andrej.zelnik.sk](https://andrej.zelnik.sk). No build step, no framework, no dependencies — just `index.html` and `style.css` served directly via GitHub Pages.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which validates the HTML/CSS and pushes the repo root to the `gh-pages` branch (with `keep_files: true`, so PR previews under `pr-preview/` survive). Pull requests get a preview deployed to `pr-preview/pr-N/` on the same branch. The custom domain is set by `CNAME`. There is no local build command — open `index.html` directly in a browser to preview.

To enable deployment on a fresh fork, push to `main` once so the `gh-pages` branch exists, then go to **Settings → Pages → Source**, select **Deploy from a branch**, and pick `gh-pages` / root.

## Structure

- `index.html` — the entire page; content and social links live here
- `style.css` — all styles; fluid type scale via `font-size` at three breakpoints (default 95%, ≥800px 100%, ≥1400px 115%)
- Dark mode — a `prefers-color-scheme: dark` block at the end of `style.css` (`#111` background, `#eee` text); icons are inverted with `filter: invert(1)` because SVGs loaded via `<img>` can't inherit `currentColor`
- `svg/` — social icon SVGs referenced with relative paths as `<img src="svg/*.svg">` (relative so PR previews in subdirectories work) in `index.html`
- `og.png` — 1200×630 link-preview image referenced by the Open Graph / `twitter:card` tags (absolute URL, so previews always show the production image). It is a screenshot of the heading block scaled up (Inter, `#111` on white, `#88b04b` dot); if the heading, handle or tagline change, re-render it and keep it small (it's a 64-colour PNG, ~10 KB)
- `favicon.ico`, `favicon-{16,32}x32.png` — favicons; regenerate at [favicon.io](https://favicon.io/favicon-generator/) (settings: text "a", Fugaz One, size 125, white on black rounded)

## Accent colour

The dot after the heading (`h1 .dot`) uses `#88b04b` (PANTONE 15-0343 Greenery, Pantone Colour of the Year 2017). This is the only brand colour.
