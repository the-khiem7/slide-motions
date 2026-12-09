# FCAJ theme

Read this only when the person names the FCAJ theme (AWS First Cloud AI Journey, the FCAJ Hall events). It gives a deck the FCAJ brand: backgrounds, the left stripe, the header, the footer and the closing QR codes. It sets no rule for text boxes, cards or diagrams inside a slide: those stay free, so the theme does not limit the visual outline.

## Install into a deck

1. Copy the folder `assets/` next to this file to `<deck>/assets/fcaj/`. It holds `theme.css`, `brand/`, `backgrounds/` and `fonts/`; every `url()` in `theme.css` is relative to it, so keep the folder whole.
2. Link it in the composition `<head>`, before the deck's own styles: `<link rel="stylesheet" href="assets/fcaj/theme.css">`.
3. Keep a copy of GSAP in the deck (`assets/vendor/gsap.min.js`, from the `gsap` npm package) and load that copy. The usual way to present is the deployed GitHub Pages site, so this copy is the backup for an internet failure: a deck that loads GSAP from a CDN shows no motion and no timeline when the hall's network drops, while the copy keeps the deck playing from the local `present` server.
4. Put `class="fcaj"` on each slide scene: it sets Arimo and white text for the slide.

Arimo ships in `fonts/` (SIL OFL 1.1, licence in `fonts/OFL.txt`; subset to Latin and Vietnamese, weights 400 to 700). HyperFrames bundles no Arimo and swaps an unknown family for the nearest bundled face, so without the file the deck loses the source metrics. The source's second face, Play, is not shipped: it carries a Reserved Font Name, so a subset or converted copy may not keep the name, and only one source deck used it. The font is not a strict brand rule: a deck may use another face that is easy to read, as long as its file ships with its licence (a font that HyperFrames does not bundle needs `@font-face`).

## Slide skeleton

Paint order: background, overlay, stripe, content, header and footer.

```html
<div id="s3" class="fcaj fcaj--t1" data-composition-id="s3" data-start="12" data-duration="6" data-label="Peering" data-width="1920" data-height="1080">
  <div class="fcaj-bg fcaj-bg--navy" id="s3-bg"></div>
  <div class="fcaj-stripe"></div>
  <header class="fcaj-head">
    <p class="fcaj-kicker">Market context</p>
    <h1 class="fcaj-title">The claim this slide proves</h1>
  </header>
  <div class="fcaj-body"><!-- free content --></div>
  <footer class="fcaj-foot">
    <div class="fcaj-logo" role="img" aria-label="AWS First Cloud AI Journey"></div>
    <p class="fcaj-copy">&copy; 2026, Amazon Web Services, Inc. or its affiliates. All rights reserved.</p>
    <p class="fcaj-page">3</p>
  </footer>
</div>
```

| Part | Class | Rule |
|---|---|---|
| Header | `.fcaj-head` with `.fcaj-kicker` and `.fcaj-title` | Kicker: a short orange uppercase label of the section (written in normal case; CSS uppercases it). Title: the slide's claim from the word outline, one line (64 px, about 46 characters) or two even lines with `.fcaj-title--long` (56 px); the title has `text-wrap: balance` (`references/layout/header-title.md`). The cover, a section opener, the Q&A and the closing slide have no header |
| Placement | `.fcaj--t1` or `.fcaj--t2` on the slide, plus `.fcaj--dense` and `.fcaj--foot-low` when needed | The header, body and footer move with the content: the variables `--fcaj-head-top` (44 px, 32 px dense), `--fcaj-body-top` (190 px under one title line, 240 px under two; 172 and 224 px dense), `--fcaj-body-bottom` (130 px, 104 px with the footer lowered) and `--fcaj-foot-drop` (0, 16 px lowered). A slide may set `--fcaj-body-top` itself. The generator writes the classes from each slide's title line count and density |
| Content | `.fcaj-body` | The box between header and footer (x 96 to 1824, top and bottom from the placement variables). Optional: a slide can place its own layout instead |
| Footer | `.fcaj-foot` with `.fcaj-logo`, `.fcaj-copy`, `.fcaj-page` | On every slide. The year in the copyright line is the event year. The page number is written as a literal by the generator, from the slide's place in the main line; the cover and the closing slide leave it out. The logo is a CSS background, not an `<img>`: one `<img>` repeated on every slide makes `check` warn `duplicate_media_discovery_risk` |
| Stripe | `.fcaj-stripe` | On content slides; left out on the cover, the Q&A and the closing slide, as in the source |
| Cover and closing | `.fcaj-cover` with `.fcaj-display` (add `.fcaj-display--white` on the closing), then `.fcaj-who` holding `.fcaj-name` and `.fcaj-role` | Orange display title on the cover, white "Thank you!" on the closing |

The kicker (24 px), the copyright line (14 px) and the page number (20 px) are brand chrome, not text the audience must read: the 40 px minimum of the deck applies to the content, not to them. Kicker, copyright and page sizes are the source's (PowerPoint point sizes at 4/3 px per point; PowerPoint does not scale text with its group). The header positions are not: the source's kicker at y 65 and title at y 113 (68 px) left a two-line title touching the body at y 250, so the header was lifted and tightened and the body follows the title.

## Backgrounds

Pick per slide from the visual outline (`references/storyline/outline-visual.md`, column Background). A CSS background is a `<div class="fcaj-bg fcaj-bg--<name>">`; a file background is an `<img class="fcaj-bg" src="assets/fcaj/backgrounds/<file>" alt="">`. Give it an id (`<slide>-bg`) so its timeline can move it.

| Name | Kind | Use for | Source fidelity |
|---|---|---|---|
| `fcaj-bg--navy` | CSS | Default content slide, agenda, Q&A | Mean pixel difference 6 of 255 against the source |
| `fcaj-bg--slate` | CSS | Dense content, diagrams, code | Exact (#161E2D) |
| `fcaj-bg--violet` + `cubes.svg` overlay | CSS + SVG | Architecture or building-block slides; the cubes overlay is optional | 7 of 255 |
| `fcaj-bg--bloom` | CSS | Section opener | 1.5 of 255 (source PowerPoint gradient) |
| `fcaj-bg--sweep` | CSS | Turning point, big number | 1.5 of 255 (source PowerPoint gradient) |
| `arc-glow.svg` | SVG | Cover | 4 of 255 |
| `light-sweep.svg` | SVG | Closing | 6 of 255 |
| `aurora-magenta.svg`, `aurora-gold.svg`, `aurora-green.svg`, `aurora-teal.svg` | SVG | Big statement, act change, takeaways; one colour per act | 10 to 16 of 255: the same colour family and sweep, softer edges than the source |
| `fluid-ribbon.webp`, `fluid-corner.webp` | WebP 2560x1440 | A quote, a hero statement on the left half | Source raster, downscaled from 3073x1728 |
| `illustration.webp` | WebP 1672x941 (source size) | Q&A, right panel: `object-fit: cover; object-position: right center` on 62 % of the width | Source raster |

The glossy ribbons and the illustration stay raster because a gradient or SVG cannot reproduce their shading; the illustration keeps its source size because an upscale adds bytes and no detail. Put text on the dark half of a raster or aurora background, never over the bright band.

## Background motion

Move only `transform` and `opacity` on a background: the SVG backgrounds are blurred shapes, and animating their filter or path repaints the whole blur on every frame. Every tween goes in the slide's registered GSAP timeline with `fromTo`, so a seek lands on the same frame. For motion that plays while the deck is presented, follow `references/deck/live-motion.md`.

| Recipe | Tween | Fits |
|---|---|---|
| Slow settle | `tl.fromTo(bg, { scale: 1.06, xPercent: 1.5 }, { scale: 1, xPercent: 0, duration: <slide length>, ease: "sine.out" }, 0)` | Any background; the default |
| Ribbon rise | `tl.fromTo(bg, { yPercent: 6, opacity: 0.6 }, { yPercent: 0, opacity: 1, duration: 1.4, ease: "power2.out" }, 0)` | `fluid-ribbon.webp`, `fluid-corner.webp` |
| Arc reveal | `tl.fromTo(bg, { xPercent: 8 }, { xPercent: 0, duration: 1.2, ease: "power3.out" }, 0)` | `arc-glow.svg` on the cover |
| Cubes drift in | `tl.fromTo(overlay, { y: 40, opacity: 0 }, { y: 0, opacity: 1, duration: 1.2, ease: "power2.out" }, 0.2)` | `cubes.svg` |
| Header entrance | kicker `{ x: -24, opacity: 0 }` at 0.15 s, title `{ y: 24, opacity: 0 }` at 0.3 s, both to rest in 0.5 to 0.6 s with `power3.out` | Every slide with a header |

A scaled background must start at a scale of 1 or more: a scale below 1 shows the slide edge.

## Closing slide

The QR codes of the presenter's LinkedIn and GitHub go on the closing slide; follow `closing-qr.md` (same folder).

## Verify

- `npx hyperframes check --json` passes with no other warning than those the skill exempts for a deck.
- `snapshot --at` each slide and put a slide of each background next to its source slide.
- `present`: every theme asset loads (no 404 for `assets/fcaj/...`), the font is Arimo, the footer sits at the bottom on every slide.
