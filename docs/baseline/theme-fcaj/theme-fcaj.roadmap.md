---
baseline_schema: "3.1.0"
pack: "theme-fcaj"
document: "roadmap"
status: "active"
updated: "2026-12-10"
code_ref: "uncommitted"
---

# theme-fcaj - Roadmap

## Status

| Phase | Subject | Depends on | Status |
|---|---|---|---|
| FCAJ-P1 | Build the FCAJ theme | - | complete |
| FCAJ-P2 | Live check in a presented deck | FCAJ-P1 | planned |

## Next action

FCAJ-P1 is delivered and uncommitted. Waiting for the user:

- Approve the commit grouping; the commit is local, made with `commit-composer-max`, never pushed.
- FCAJ-P2 runs inside SLM-P12 (the benchmark in `C:\.repos\Personal\the-khiem7\cloudmastery`, pack `slide-motions`), which the user starts.

## FCAJ-P1: Phase 1 - Build the FCAJ theme

- Deliver: `slide-motions/theme/fcaj/` with `THEME.md`, `closing-qr.md` and `assets/` (copied whole into a deck as `assets/fcaj/`): `theme.css` (Arimo face, palette, five CSS backgrounds, stripe, header, footer, cover and QR layout), `backgrounds/` (seven SVG, three WebP), `brand/fcaj-logo.webp` (lossless, 880x217), `fonts/arimo-latin-vi-wght.woff2` with `OFL.txt`.
- Source: `.requirement/base-slide/1.pptx` to `3.pptx` (git-ignored), 1920x1080 slides with default masters, every element placed per slide. The sample decks hold a person's name and a LinkedIn QR code: neither was extracted.
- Status: complete, uncommitted.
- Evidence, 2026-12-09, demo deck of 14 slides (one per background, cover, agenda, Q&A, closing) in `.requirement/fcaj-demo/` (git-ignored) on HyperFrames 0.9.41:
  - Background fidelity, mean absolute pixel difference of 255 against the source at 640x360 in headless Chrome: PowerPoint gradients 1.5, arc glow 4.4, navy glow 6.2, light sweep 6.2, violet diagonal 6.7, auroras 10.3 to 15.6.
  - Header and footer: crop of slide 2 next to the source render at 1920 wide; kicker, title, logo and copyright at the source positions and sizes after the fix in FCAJ-D9.
  - `check --json`: ok; lint `composition_file_too_large` only (SLM-D17 in pack `slide-motions`), craft `first_frame_empty`, `dead_stretch`, `film_silent` only (exempt for a deck in `SKILL.md`); runtime, layout and contrast (23 of 23) clean.
  - `snapshot --at` the mid-point of every slide: all 14 render with background, stripe, header, footer and font.
  - `present` in Chromium through Playwright: 14 slides, arrow navigation, no 404 for a theme asset; the four 404s are the slideshow component's optional `sfx/*.mp3`.
  - QR: both codes decoded from the closing snapshot with `zxing-cpp` to the URLs they were made from.
- Not run: the background motion recipes in a live `present` playthrough (only seek snapshots); a phone scan of the QR codes.
- Acceptance: met for snapshots, `check` and `present`; the live motion is FCAJ-P2.
- Decisions: FCAJ-D1 to FCAJ-D10.

## FCAJ-P2: Phase 2 - Live check in a presented deck

- Scope: the theme used in the real talk deck of SLM-P12 (pack `slide-motions`): the background motion recipes of `THEME.md` played through `present` with entrances at real speed, the closing QR codes scanned from a phone, the deployed GitHub Pages site opened with the local GSAP copy (FCAJ-D8) and with the network cut.
- Status: in progress; the benchmark deck plays live with entrances at real speed (2026-12-10); the header placement changed there (FCAJ-D11); the click walk on that deck rested every one of 85 next and 29 prev presses on the presenter tab and on the audience tab (2026-12-10); isometric scene values recorded in `isometric.md` (FCAJ-D12); background recipes, QR scan and the network-off run not checked yet.
- Acceptance: each recipe plays without a jump on seek-back; both QR codes open the right page from a phone; the deck still plays with the network off.
