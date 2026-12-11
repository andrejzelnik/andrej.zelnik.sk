# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A plain HTML/CSS personal landing page for [andrej.zelnik.sk](https://andrej.zelnik.sk). No build step, no framework, no dependencies — just `index.html` and `style.css` served directly via GitHub Pages.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which validates the HTML/CSS and then mirrors the site files onto the `gh-pages` branch with a plain-git step (`rsync --delete`): files deleted from the repo disappear from the live site, while `pr-preview/` is left alone. Pull requests get a preview deployed to `pr-preview/pr-N/` on the same branch (skipped for fork PRs). Repo-only files (`.github/`, `CLAUDE.md`, `README.md`, …) are listed in `.github/deploy-exclude.txt`, which both jobs read; add any new non-site file there. Previews also leave out `CNAME`, because the preview action never deletes CNAME files. The custom domain is set by `CNAME`. There is no local build command — open `index.html` directly in a browser to preview.

CI validates every `.html` and `.css` file with the W3C Nu HTML Checker (`vnu-jar`, a CI-only tool; the site itself has no dependencies). Its version and integrity hash are pinned in `.github/validator/package-lock.json`, `npm ci` verifies them, and Dependabot opens a PR when a new version is out. To run the same check locally (needs Node and Java):

```bash
npm ci --prefix .github/validator --ignore-scripts --no-audit --no-fund
java -jar .github/validator/node_modules/vnu-jar/build/dist/vnu.jar --errors-only --also-check-css --skip-non-html .
```

To enable deployment on a fresh fork, push to `main` once so the `gh-pages` branch exists, then go to **Settings → Pages → Source**, select **Deploy from a branch**, and pick `gh-pages` / root.

## Structure

- `index.html` — the entire page; content and social links live here. The email link's `mailto:` address is written as HTML character references (`&#109;&#97;…`) to hide it from simple scrapers; to change it, re-encode the whole `mailto:…` string (e.g. `python3 -c "print(''.join(f'&#{ord(c)};' for c in 'mailto:new@example.com'))"`). A schema.org `Person` JSON-LD block in `<head>` repeats the name and social profile URLs for search engines: keep its `sameAs` list in sync with the social links (no email there, so it isn't exposed in plain text). It's a data block, not script, so the CSP needs no `script-src`. Social links have no `title` attribute: the icon's `alt` already names the link, and a matching `title` makes some screen readers announce it twice
- `404.html` — custom not-found page; GitHub Pages serves it for any missing URL at any depth, so unlike `index.html` it uses root-absolute paths (`/style.css`, `/favicon.svg`). Marked `noindex`. Styles for its back link (`.home-link`) live in `style.css`
- `style.css` — all styles; fluid type scale via `font-size` at three breakpoints (default 95%, ≥800px 100%, ≥1400px 115%)
- Dark mode — a `prefers-color-scheme: dark` block at the end of `style.css` (`#111` background, `#eee` text); icons are inverted with `filter: invert(1)` because SVGs loaded via `<img>` can't inherit `currentColor`
- `svg/` — social icon SVGs referenced with relative paths as `<img src="svg/*.svg">` (relative so PR previews in subdirectories work) in `index.html`
- `og.png` — 1200×630 link-preview image referenced by the Open Graph / `twitter:card` tags (absolute URL, so previews always show the production image). It is a screenshot of the heading block scaled up (Inter, `#111` on white, `#88b04b` dot); if the heading, handle or tagline change, re-render it and keep it small (it's a 64-colour PNG, ~10 KB)
- `favicon.svg` — the favicon modern browsers use: the Fugaz One "a" as an outlined path (no font needed) in white on a black tile with `rx="5"` in a 48×48 viewBox, matching the original favicon.io design (text "a", Fugaz One, size 125, white on black rounded)
- `favicon.ico` — fallback for browsers without SVG favicon support (16/32/48px, from [favicon.io](https://favicon.io/favicon-generator/) with the settings above). Its `<link>` has `sizes="32x32"` so Chrome prefers the SVG
- `apple-touch-icon.png` — 180×180 icon for iOS home-screen shortcuts and bookmarks (iOS ignores SVG favicons). Same "a" tile as `favicon.svg` but square and full-bleed with no rounded corners, because iOS applies its own mask. 32-colour PNG, ~1 KB

## Accent colour

The dot after the heading (`h1 .dot`) uses `#88b04b` (PANTONE 15-0343 Greenery, Pantone Colour of the Year 2017). This is the only brand colour.
