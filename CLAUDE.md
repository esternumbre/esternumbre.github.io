# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static GitHub Pages site (`https://esternumbre.github.io/`, deployed from branch `main`, root folder) with two independent parts:

- `index.html`: Ester Numbre's single-page personal portfolio. All CSS and JS live inline in this one file. It uses Tailwind via the CDN (`cdn.tailwindcss.com`, configured inline) plus hand-written CSS with custom properties (`--dark`, `--accent`, `--fd`/`--fb` fonts and so on), Font Awesome 6.5, and Google Fonts (DM Serif Display and DM Sans). `css/style.css` and `assets/home.html` are empty and are not referenced.
- `aisurvey/`: "Survei Penerapan AI (Artificial Intelligence) di Papua", a survey app backed by Google Sheets. `aisurvey/README.md` is the source of truth for deploying it and for its behaviour.

There is no build step, package manager, linter, or test suite. You edit the HTML/JS directly, and pushing to `main` publishes the site. All user-facing text is in Indonesian, and commit messages are written in Indonesian too.

## Previewing

Open the files directly in a browser, or serve the repo root with any static server. Python is not installed on this machine. To check a layout, take a screenshot with headless Chrome (PowerShell):

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --disable-gpu --hide-scrollbars --virtual-time-budget=6000 --window-size=1400,700 "--screenshot=<out>.png" "file:///<abs path>/index.html"
```

Headless Chrome won't render narrower than about 500px, so screenshots taken at phone widths come out clipped on the right.

The survey results page has an offline mode with random data: `aisurvey/index.html?demo=1`.

## Survey architecture (`aisurvey/`)

- `pertanyaan.js` is shared config loaded by both pages: `SCRIPT_URL` (the Apps Script Web App `/exec` URL), `PIC`, `TARGET_RESPONDEN`, and `SECTIONS` (every question, with its `id` `q1`…`q29`, type, options, plus `other`, `exclusive` and `aiUser` flags). Change questions here only.
- `isi.html` is the form, built with Alpine.js and showing one question per tab. It `POST`s the answers to `SCRIPT_URL`, with field names matching the question ids, plus `sumber` (from `?src=`) and a `website` honeypot field. Skip logic: q9–q18 are skipped for non-AI users and q16–q17 for people who are not working. Skipped answers are stored as `(dilewati)`, and multi-select answers are joined with `"; "`.
- `index.html` is the results dashboard. It fetches `SCRIPT_URL?aksi=hasil` (plus `&kunci=` when `KUNCI_HASIL` is set) and draws the charts, cross-tabs, filters, and the CSV/PDF export on the client.
- `Code.gs` is the Google Apps Script backend; it is not served by Pages. `doPost` appends a row using the `COLUMNS` mapping. `doGet?aksi=hasil` returns anonymised rows: the date only, `"Lainnya: …"` cut down to `"Lainnya"`, and q29 reduced to 0/1. The response is cached for `CACHE_DETIK`.
- `hasil.html` only redirects to `index.html`, so that old links keep working.

**Adding or changing a question** means updating `SECTIONS` in `pertanyaan.js` and `COLUMNS` in `Code.gs` together. Then the user has to paste `Code.gs` into the Apps Script editor and redeploy it as a **new version** under Manage deployments, so the `/exec` URL stays the same. You cannot deploy `Code.gs` from this repo.

Traffic sources are tracked through `?src=` on links (for example the portfolio's CTA uses `?src=web-ester`, and the posters use `ig-story` and `ig-feed`). Keep these codes when you edit links.

## Posters (`aisurvey/posters/`)

Each `*.png` (Story 1080×1920 and Feed 1080×1350) is rendered from the `.html` file with the same name. Edit the HTML, then re-screenshot it at exactly that size. The mockups `mockup-desktop.png` and `mockup-mobile.png` are screenshots of the live site and need re-capturing when the site's look changes. The QR SVGs encode `isi.html?src=ig-story` and `isi.html?src=ig-feed`.

## Shared look

The survey pages and the posters reuse the portfolio's visual identity: a warm dark/cream palette with accent `#c0622a`, a faint grid background, DM Serif Display with DM Sans, and sharp (non-rounded) corners. Keep new UI consistent with it.
