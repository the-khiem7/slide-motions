# Section summary: the keynote board

Read when the visual outline has a recap or summary slide at the end of a section or of the talk. It replaces a row of three tiles with a keynote summary board, in the manner of a product keynote's closing summary: one dense, calm grid of every point the section made.

## What the board is

| Element | Holds |
|---|---|
| Grid | One grid filling the body: 8 to 11 tiles of mixed sizes, every edge on the grid, equal gutters (about 20 px) |
| Hero tile | About 2 x 2 cells: the section's key visual (its diagram in miniature, or one large official icon) |
| Figure tiles | One big figure (96 to 150 px, colour or gradient text) and a one-line caption under it ("Up to 5,000" / "attachments per Region") |
| Keyword tiles | One big word or short term and a caption |
| Icon tiles | One icon and a short caption |

- Background: one static colour, never a gradient or a moving background. The board is text-heavy; a gradient behind it lowers contrast unevenly and competes with the coloured figures.
- Tiles: rounded corners (about 28 px), a fill slightly lighter than the background, no heavy border. Colour lives in the figures, not in the tiles.
- Text: the figure or keyword at least 56 px; captions at least 30 px. Captions are the one place a deck goes under its 40 px minimum, because each repeats a point the presenter already made aloud.
- Every figure and keyword comes from the section's own slides or the content file's verified figures; the board adds nothing new. A section with few facts gets fewer, larger tiles, never filler.
- Title: short and on one line ("Part 2 at a glance", or the section's claim in a few words).
- All summary boards of one deck share the tile style, so they read as one family.

## Motion

Tiles pop in grid order (opacity, scale 0.92 to 1, about 0.06 s apart), all at rest at the first fragment. No ambient motion: the audience reads.

## Check

Run the layout check (`references/layout/alignment-check.md`): a board with one tile off the grid looks broken at once.
