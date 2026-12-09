---
baseline_schema: "3.1.0"
pack: "theme-fcaj"
document: "introduction"
status: "active"
updated: "2026-12-09"
code_ref: "uncommitted"
---

# theme-fcaj - Introduction

## Scope

The FCAJ theme of the `slide-motions` skill, in `slide-motions/theme/fcaj/`: the brand identity of a HyperFrames deck for a talk at an FCAJ Hall event (AWS First Cloud AI Journey): backgrounds, left stripe, header, footer, font and a closing slide with QR codes. It sets no rule for objects inside a slide. The skill mechanism that applies a theme, only when the person names it, is SLM-D34 in the pack `slide-motions`; this pack holds what is specific to FCAJ.

## Current truth

| Claim | State |
|---|---|
| `theme/fcaj/` holds `THEME.md`, `closing-qr.md` and an `assets/` folder copied whole into a deck as `assets/fcaj/` (`theme.css`, `backgrounds/`, `brand/`, `fonts/`) | implemented 2026-12-09, uncommitted (FCAJ-P1) |
| Backgrounds: five CSS (`navy`, `slate`, `violet`, `bloom`, `sweep`), seven SVG (`arc-glow`, `light-sweep`, four auroras, `cubes` overlay), three WebP (two ribbons at 2560x1440, the illustration at 1672x941) | implemented; difference to the source 1.5 to 15.6 of 255, measured 2026-12-09 |
| Header (orange uppercase kicker, white bold title), footer (logo, copyright, page number) and stripe at the positions and sizes of the source decks | implemented; crop compared with the source render 2026-12-09 |
| A demo deck of 14 slides passes `check --json`, renders every slide in `snapshot` and opens in `present` without a theme 404 | observed 2026-12-09 |
| The closing slide holds LinkedIn and GitHub QR codes generated locally with `segno`; both decode to their URLs | observed 2026-12-09 |
| Background motion recipes play live in `present`; the QR codes scan from a phone | not run (FCAJ-P2) |

## Target

A talk at an FCAJ Hall event gets the FCAJ look from one named theme: copy `assets/` into the deck, link `theme.css`, pick a background per slide from the visual outline, and the header, footer, font and closing slide follow, with the layout inside each slide left to the visual outline.

## Constraints

- The theme sets identity only: no rule for text boxes, cards or diagrams (SLM-D34 in pack `slide-motions`).
- Used only when the person names it.
- No personal data from a sample deck: no presenter name, profile link or QR image; QR codes are generated locally from the presenter's own URLs (FCAJ-D2).
- A font ships only under a licence that allows redistribution, with its licence file (FCAJ-D6).
- Background motion moves `transform` and `opacity` only and goes through GSAP, since the runtime freezes CSS animation (FCAJ-D1).
- ASCII hyphen only and no hard-wrapped paragraph in own files.
- No commit and no push without the user's authorization.
