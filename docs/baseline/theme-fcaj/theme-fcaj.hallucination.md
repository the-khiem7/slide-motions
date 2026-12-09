---
baseline_schema: "3.1.0"
pack: "theme-fcaj"
document: "hallucination"
status: "active"
updated: "2026-12-09"
code_ref: "uncommitted"
---

# theme-fcaj - Decisions and Open Questions

## Entry index

| ID | About | Status | Related |
|---|---|---|---|
| FCAJ-D1 | Backgrounds as CSS or SVG, raster only when not reproducible | decided | FCAJ-D4, FCAJ-D5 |
| FCAJ-D2 | Closing QR slide belongs to the FCAJ theme only | decided | - |
| FCAJ-D3 | FCAJ and AWS brand assets committed to the repository | decided | - |
| FCAJ-D4 | Raster size: 2560x1440 only for a 4K source, others keep their size | decided | FCAJ-D1 |
| FCAJ-D5 | Aurora backgrounds stay SVG | decided | FCAJ-D1 |
| FCAJ-D6 | Font: Arimo shipped, not a strict brand rule | decided | - |
| FCAJ-D7 | Page number written by the generator | decided | - |
| FCAJ-D8 | GSAP copied into the deck as the offline backup | decided | - |
| FCAJ-D9 | Lesson: header sizes read from a grouped PowerPoint shape | decided | - |
| FCAJ-D10 | Lesson: the logo as a repeated image trips a lint warning | decided | - |

## Closed decisions

### FCAJ-D1: Backgrounds as CSS or SVG, raster only when not reproducible

- Decision: a theme background is rebuilt in CSS or SVG when a side-by-side snapshot against the source matches; only what cannot be rebuilt (the glossy 3D ribbon, illustrations) ships as WebP at 2560x1440. Background motion uses GSAP, since the runtime freezes CSS animation. Decided by the user, 2026-12-09.
- Why: CSS and SVG stay sharp at any size and can move with GSAP [user]; Full HD blurs on a 40-50 inch hall TV and on a projector, so a raster takes 2K [user].
- Evidence 2026-12-09, first trial at 1920x1080 in headless Chrome against the sources from the sample decks: navy glow and the two PowerPoint gradient fills close in CSS; the four aurora sweeps right in colour, curve shape needing tuning; the cube pattern right in stroke style through SVG `<use>`; the light arc short of the 3D form; the glossy ribbon not reproducible in layered SVG [agent].
- Rejected: WebP at 1920x1080 - blurs on hall screens [user]. Gradients exported as images - static and heavier [user].

### FCAJ-D2: Closing QR slide belongs to the FCAJ theme only

- Decision: the closing slide with QR codes (default LinkedIn and the deck's GitHub repository) and its method live in `theme/fcaj/closing-qr.md`, not in the general rules; the codes are generated locally as inline SVG, never through an online QR service, and the QR image of the sample deck is not reused. Decided by the user, 2026-12-09.
- Why: FCAJ talks are public speaking, where QR codes at the end are good practice [user]; the method stays out of the main rules [user]; an online generator would receive the person's URLs [agent].
- What breaks if ignored: every deck of every theme gets a QR slide it may not want.
- Rejected: the method shared by every deck as an option, on by default for FCAJ - the user kept it in the theme [user].

### FCAJ-D3: FCAJ and AWS brand assets committed to the repository

- Decision: the FCAJ theme commits the AWS and First Cloud AI Journey logo, the copyright line and the background assets taken from the sample decks into `slide-motions/theme/fcaj/`. Decided by the user, 2026-12-09.
- Why: the user is the organizer of FCAJ and approves the push [user].
- What breaks if ignored: not applicable. The licence of the skill text itself is SLM-Q2 in the pack `slide-motions`.
- Rejected: keeping the assets out of git and extracting them from the PowerPoint files with a script - the user approved committing them [user]. A separate private repository for the theme - the user chose this repository [user].

### FCAJ-D4: Raster size: 2560x1440 only for a 4K source, others keep their size

- Decision: a raster background is exported at 2560x1440 only when its source is 4K (the two fluid ribbons, 3073x1728); every other raster keeps its source size (the illustration, 1672x941). Decided by the user, 2026-12-09.
- Why: the 2K proposal is for images that have 4K resolution, the rest stay unchanged [user]; an upscale adds bytes and no detail, and on the Q&A slide the illustration fills about 1190 px, below its source width [agent].
- Rejected: upscaling the illustration to 2560x1440 - the user kept it unchanged [user].
- Closes SLM-Q6 (pack `slide-motions`).

### FCAJ-D5: Aurora backgrounds stay SVG

- Decision: the four aurora backgrounds (`aurora-magenta`, `aurora-gold`, `aurora-green`, `aurora-teal`) ship as SVG. Decided by the user, 2026-12-09.
- Why: the SVG looks very alike the source [user]; about 1 KB each against about 300 KB for a raster, sharp at any size, movable by GSAP [agent]. Measured difference 10.3 to 15.6 of 255: same colours and sweep, softer edges [agent].
- Rejected: WebP from the 1920x1080 source PNGs - exact look but soft on a 2K hall screen and about 300 KB each; the user chose SVG [user].
- Closes SLM-Q7 (pack `slide-motions`).

### FCAJ-D6: Font: Arimo shipped, not a strict brand rule

- Decision: the theme ships Arimo (subset to Latin and Vietnamese, woff2, 34 KB, SIL OFL with `OFL.txt`); a deck may use another face as long as it is easy to read and its file ships with its licence. Play is not shipped. Decided by the user, 2026-12-09.
- Why: the user is not strict about the font; it must be easy to look at [user]. Arimo matches the metrics of the source decks [agent]. Play carries a Reserved Font Name, so a subset or converted copy may not keep the name, and one of three source decks used it [agent].
- Rejected: shipping the two Play TTF files unmodified (410 KB) for the page number - the user is not strict about the font [user].
- Closes SLM-Q8 (pack `slide-motions`).

### FCAJ-D7: Page number written by the generator

- Decision: the generator writes the page number into `.fcaj-page` from the slide's place in the main line; the cover and the closing slide leave it out. Approved by the user, 2026-12-09.
- Why: a CSS counter depends on how the runtime hides the other slides and on slide order in the file, which the theme does not control; the generator already knows the main-line order from the island [agent].
- Rejected: a CSS counter - the user approved the literal [user].
- Closes SLM-Q9 (pack `slide-motions`).

### FCAJ-D8: GSAP copied into the deck as the offline backup

- Decision: a themed deck keeps a copy of GSAP at `assets/vendor/gsap.min.js` and loads it. Decided by the user, 2026-12-09.
- Why: the usual way to present is the deployed GitHub Pages site; the local copy is the backup for an internet failure [user]. Without it a deck that loads GSAP from a CDN has no motion and no timeline when the hall network drops [agent].
- Closes SLM-Q10 (pack `slide-motions`). Whether the copy becomes a general build rule is left to SLM-P12 in pack `slide-motions`.

### FCAJ-D9: Lesson: header sizes read from a grouped PowerPoint shape

- Decision: the header takes the source point sizes at 4/3 px per point (kicker 24 px, title 68 px, long title 60 px, copyright 14 px), not the sizes scaled by the group's transform.
- Why it looked right: the source groups are drawn at 0.75 scale (a 1510 px text box shown 1133 px wide), so scaling 18 pt and 51 pt by 0.75 looked consistent with the shape [agent].
- What disproved it: the crop of slide 2 next to the source render at 1920 wide showed the first build visibly smaller [agent].
- Fix: PowerPoint does not scale text with its group; the sizes are the point sizes at 4/3 px, and the title top margin moved from 7 px to 21 px to hold the source baseline [agent].

### FCAJ-D10: Lesson: the logo as a repeated image trips a lint warning

- Decision: the logo is a CSS background on `.fcaj-logo`, not an `<img>`.
- Why it looked right: an `<img>` is the plain way to place a logo [agent].
- What disproved it: `check --json` on the 14-slide demo warned `duplicate_media_discovery_risk` (14 matching `img` entries with the same source, start and duration) [agent].
- Fix: `.fcaj-logo` is a `div` with `role="img"` and a `background` of `brand/fcaj-logo.webp`; the warning is gone [agent].

## Open questions

None.
