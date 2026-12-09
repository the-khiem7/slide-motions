---
baseline_schema: "3.1.0"
pack: "theme-fcaj"
document: "sourcecode"
status: "active"
updated: "2026-12-09"
code_ref: "uncommitted"
---

# theme-fcaj - Source Layout

## Topology

| Path | Role |
|---|---|
| `slide-motions/theme/fcaj/THEME.md` | Install into a deck, slide skeleton, background catalogue with source fidelity, motion recipes, verification |
| `slide-motions/theme/fcaj/closing-qr.md` | Closing slide QR codes generated locally with `segno`, placement, decode check |
| `slide-motions/theme/fcaj/assets/theme.css` | Arimo `@font-face`, palette tokens, five CSS backgrounds, `.fcaj-bg`, `.fcaj-overlay`, `.fcaj-stripe`, header, footer, cover, content box, QR row |
| `slide-motions/theme/fcaj/assets/backgrounds/` | Seven SVG and three WebP files |
| `slide-motions/theme/fcaj/assets/brand/fcaj-logo.webp` | The AWS First Cloud AI Journey logo, lossless, 880x217 (FCAJ-D3) |
| `slide-motions/theme/fcaj/assets/fonts/` | `arimo-latin-vi-wght.woff2` and `OFL.txt` (FCAJ-D6) |
| `.requirement/base-slide/1.pptx` to `3.pptx` | The sample decks the theme was drawn from; git-ignored |
| `.requirement/fcaj-demo/` | The 14-slide demo deck and its generator `gen.mjs`; git-ignored |

## Reading flow

`SKILL.md` ("Themes (only when named)" and two reading rows) sends the agent to `THEME.md`. `THEME.md` sends it to `closing-qr.md` for the closing slide. The agent copies `assets/` into the deck as `assets/fcaj/` and links `theme.css`; every `url()` in it is relative to that file.
