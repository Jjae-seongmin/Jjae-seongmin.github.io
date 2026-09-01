# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a static personal portfolio site ("Seongmin's Portfolio") built on the **DevFolio** Bootstrap HTML template (bootstrapmade.com). There is no build system, package manager, or bundler — it's plain HTML/CSS/JS served directly.

## Commands

There is no build/lint/test tooling in this repo. To preview the site, simply open `index.html` in a browser, or serve the directory locally, e.g.:

```
python -m http.server 8000
```

then visit `http://localhost:8000/`.

There are no automated tests, linters, or CI configured.

## Architecture

- `index.html` — the entire site is a single page with anchor-linked sections (`#hero`, `#about`, `#portfolio` [Main Project], `#personal-project` [Personal Project]), navigated via the header nav in `#navmenu`. To add/remove a page section, edit this file directly and update the corresponding `<li><a href="#...">` entry in the nav.
- `assets/css/main.css` — hand-editable compiled CSS (no SCSS source is available in this free template tier). Edit this file directly for style changes.
- `assets/js/main.js` — a single IIFE containing all page behavior: scroll-based header state, mobile nav toggle, dropdown toggles, preloader removal, scroll-to-top button, AOS (Animate On Scroll) init, and Typed.js init (`.typed` elements, config via `data-typed-items` attribute on the element).
- `assets/vendor/` — third-party libraries vendored in full (Bootstrap, Bootstrap Icons, AOS, Typed.js). Do not hand-edit vendor files; if a library needs updating, replace the vendor directory contents.

## Known limitations

- No SCSS sources — style changes must be made directly in `assets/css/main.css`.
