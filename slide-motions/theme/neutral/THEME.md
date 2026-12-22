# Neutral theme

Read this when the visual outline proposes looks (`references/storyline/outline-visual.md`, section "Look"), when the person names "neutral", or when the topic is professional, corporate, for technical colleagues or for customers. It is the default recommendation for those topics. It sets identity only (background, ink, accent, type, spacing); it sets no brand, so it fits any audience. It ships no asset folder: the rules below are the whole theme.

## Palette

| Role | Value | Use |
|---|---|---|
| Background | `#FFFFFF`, or `#F6F7F9` for a deck on a projector that washes out white | Every slide, one flat colour, no gradient, no texture |
| Ink | `#14181F` | Titles and body text |
| Secondary ink | `#4B5563` | Subtitles, labels, axis text, notes on a slide |
| Hairline | `#E3E6EB` | Table rules, chart grid, divider between two columns, never a frame |
| Accent | one colour per deck, default `#0B5FFF` | The one thing to look at: the highlighted row, series, node or number |
| Accent tint | the accent at 10 percent over the background | Fill behind a highlighted row or a focused box |

- One accent. A second hue appears only when a chart or a diagram needs to tell series apart, and then as greys first, the accent for the series that matters.
- Contrast: ink on background at least 7:1, secondary ink at least 4.5:1, checked on the projector's likely wash-out, not on a monitor.
- A warning or an error uses the accent's shape and a label, not a new red, unless the claim is about a failure.

## Type

- One sans-serif family from the HyperFrames bundled font list, default Inter. Read the font list in the official `hyperframes` skill (typography reference) before naming another family; a family HyperFrames does not bundle needs `@font-face` and a file shipped with its licence. Monospace for code only, from the same list.
- Title 56 px, weight 600, ink, sentence case, left aligned, at most two lines, no kicker line above it, no underline, no figure number.
- Body 32 px minimum on a 1920x1080 slide, weight 400, line height 1.35. Table and chart text 28 px minimum. Labels 24 px at the smallest.
- Emphasis by weight (600) or accent colour, never by italics, never all caps for more than a short label.

## Spacing and layout

- Slide margin 96 px left and right, 80 px top and bottom. The title sits at the top margin; the body starts 48 px under it.
- A 12-column grid with 32 px gutters; align every box, table and chart to it. Spacing steps are multiples of 8 px.
- One idea per slide. A takeaway slide is the title or one sentence, large, with nothing else.
- Footer: slide number at the right in secondary ink, 24 px, and an optional short deck name at the left. Nothing else.

## Components

| Component | Rule |
|---|---|
| Title | Plain claim sentence, as in the word outline. No ornament, no `Fig. N`, no section tag |
| Table | No outer border, no zebra fill. Header row in weight 600 with a 1 px hairline under it, a hairline between rows only when a table has more than five rows. The highlighted row takes the accent tint. Numbers right aligned |
| Chart | Flat fills, no 3D, no shadow, no gradient. Grey series with the accent on the one that matters. Label the series directly instead of a legend. A light hairline grid on the value axis only |
| Diagram | Boxes with a 1 px ink or hairline stroke, 8 px corner radius or square, no shadow. Arrows 2 px in secondary ink, the arrow for the flow in focus in the accent. Label on the arrow or in the box, never in a caption |
| Code | Light grey panel `#F6F7F9`, no frame, the lines that matter tinted with the accent tint |
| Source or note | One line of secondary ink 24 px under the content when needed. It is a source line, not a caption for a framed plate |

Not part of this theme, so a deck on it never has them: decorative frames, plates or cards with a border and a shadow, figure numbering, captions under each visual, serif titles, paper or texture backgrounds, a different background colour per slide, corner ornaments.

## Motion

Neutral motion only, following `references/deck/live-motion.md`: short fades and 8 to 16 px slides for entrances (0.3 to 0.5 s), the accent moves to the part being discussed, others dim to secondary ink. No bounce, no parallax, no moving background.

## Verify

1. `npx hyperframes check --json` clean.
2. `snapshot --at` a title slide, a table slide, a chart slide and a diagram slide; read each at projector size from the back of the room: the accent is the first thing seen, and no element has a frame the content did not need.
3. Run the layout audit (`references/layout/alignment-check.md`).
