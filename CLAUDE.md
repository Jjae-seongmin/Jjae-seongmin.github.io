# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a static personal portfolio site ("Seongmin's Portfolio") built on the **DevFolio** Bootstrap HTML template (bootstrapmade.com). There is no build system, package manager, or bundler — it's plain HTML/CSS/JS served directly. The pro (paid) version of the template includes SCSS sources and a working PHP contact form backend; this repo only has the free-tier assets, so `assets/scss/` and `forms/contact.php` are stubs (see Known limitations below).

## Commands

There is no build/lint/test tooling in this repo. To preview the site, simply open `index.html` in a browser, or serve the directory locally, e.g.:

```
python -m http.server 8000
```

then visit `http://localhost:8000/`.

There are no automated tests, linters, or CI configured.

## Architecture

- `index.html` — the entire site is a single page with anchor-linked sections (`#hero`, `#about`, `#resume`, `#portfolio`, `#contact`), navigated via the header nav in `#navmenu`. To add/remove a page section, edit this file directly and update the corresponding `<li><a href="#...">` entry in the nav.
- `assets/css/main.css` — hand-editable compiled CSS (no SCSS source is available in this free template tier; `assets/scss/Readme.txt` confirms `.scss` files are pro-only). Edit this file directly for style changes.
- `assets/js/main.js` — a single IIFE containing all page behavior: scroll-based header state, mobile nav toggle, dropdown toggles, preloader removal, scroll-to-top button, AOS (Animate On Scroll) init, Typed.js init (`.typed` elements, config via `data-typed-items` attribute on the element), Isotope/GLightbox portfolio filtering, and a Swiper carousel initializer that reads config from a `.swiper-config` JSON `<script>` block in the DOM near each `.init-swiper` element.
- `assets/vendor/` — third-party libraries vendored in full (Bootstrap, Bootstrap Icons, AOS, Typed.js, php-email-form). Do not hand-edit vendor files; if a library needs updating, replace the vendor directory contents.
- `forms/contact.php` — contact form handler. It depends on `assets/vendor/php-email-form/php-email-form.php`, which is **not present** in this repo (pro-only library) — the form will `die()` with "Unable to load the PHP Email Form Library!" until that library is added. Update `$receiving_email_address` in this file if/when the form is wired up.

## Known limitations

- No SCSS sources — style changes must be made directly in `assets/css/main.css`.
- Contact form backend (`forms/contact.php`) is non-functional out of the box because it requires the pro-only `php-email-form` library.
