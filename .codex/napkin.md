# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".

## Execution and Validation (Highest Priority)
1. **[2026-05-28] Publish only static root files**
   Do instead: keep GitHub Pages artifact limited to `index.html`, `privacy/`, `termos/`, `assets/`, `styles.css`, `robots.txt`, `app-ads.txt`, `site.webmanifest`, `.nojekyll`, and `404.html`.

## Shell and Command Reliability
1. **[2026-05-28] Logo assets derive from source PNG**
   Do instead: regenerate web logos from `../giramais/giramaislogo_new.png` if branding changes.

## Domain Behavior Guardrails
1. **[2026-05-28] Public privacy text must match app behavior**
   Do instead: keep accessibility, OCR fallback, local-only processing, and dashcam storage language (videos stay until the user deletes them) aligned with `giramais/` code and docs.
2. **[2026-12-23] Home page says "corrida", legal pages keep "oferta"**
   Do instead: on the home page use `corrida` (user decision, replaces the offer-neutral rule); in `privacy/` and `termos/` keep `oferta` and `apps monitorados`.

## User Directives
1. **[2026-05-28] Site mirrors Gira Mais Emerald identity**
   Do instead: preserve dark Emerald palette and direct privacy-policy access in future edits.
