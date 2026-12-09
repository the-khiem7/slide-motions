# Header, title and footer placement

Read when laying out the slides of a deck, before the build and again at every deck edit that changes a title or the amount of content on a slide. It decides where the header, the body and the footer sit, and how a title wraps.

## The header moves with the content

A header fixed at one position fits only one title length. Under a one-line title it leaves an empty band above the content; under a two-line title the content collides with it. So the header, the body and the footer are placed by variables the slide sets from its own density, never by one absolute position for every slide.

| Slide | Header | Body |
|---|---|---|
| One-line title | Default top | Starts right under the title |
| Two-line title | Default top | Starts under the second line |
| Dense content (a diagram plus a table, a grid of many tiles) | Lifted | Starts higher; the footer may drop to give the body more height |
| Sparse content (one statement, one figure) | Default top | Content centred in the body, not stuck to the title |

- Put the positions in CSS variables on the slide (for example `--head-top`, `--body-top`, `--body-bottom`, `--foot-drop`) and switch them with classes the generator writes from the slide's metadata (`titleLines`, `density`, a lowered footer). The slide markup never hardcodes the body top.
- Content starts 24 to 60 px under the title. More than about 110 px of empty band under the title is wasted room; less than 16 px reads as a collision.
- The footer keeps its brand position on most slides. Lower it (by about 16 px) only on a slide whose content needs the height, never so far that the page number or the logo leaves the safe area.
- A theme that sets a header gives these variables defaults; a theme's positions from a source deck are starting values, not fixed ones.

## A title wraps evenly

A title the audience reads is one line, or two lines of about the same length. A full line followed by one or two words reads as an unfinished, messy title, and the lone word pulls the eye.

1. Prefer one line. At 64 px in a 1728 px wide header about 46 characters fit.
2. When it cannot be one line, write it as two even lines. Set `text-wrap: balance` on the title so the browser shares the words out, and check the result: the last line is at least 60 percent of the longest.
3. When balance still leaves a short last line, reword: cut words while keeping the claim (same subject, same verb, same fact), or use the free width beside the title when the slide has no content there.
4. Never shrink the title below the theme's long-title size to force a fit.

A reworded title is a change to the word outline: update the content file's title for that slide in the same change.

The same rule covers the big lines of a cover, a section opener and a closing slide.

## Check

`scripts/layout-audit.mjs` (this skill) measures each slide at its last hold and reports the real line count of the title against the slide's class, a last line under 60 percent of the longest, the gap between the title and the first visible content, and content inside the footer band. See `references/layout/alignment-check.md` for how to run it.
