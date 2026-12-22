# Header, title and footer placement (optional)

Read when laying out the header, body and footer of a deck and you want a way to place them by content. It is optional guidance: the principles behind it are in `references/principles/layout.md`, and a theme that sets its own header and footer binds when that theme is chosen.

## The header can move with the content

A header fixed at one position fits one title length. Under a one-line title it leaves an empty band above the content; under a two-line title the content collides with it. Setting the positions from each slide's own density avoids both. One way to do it, as an example:

| Slide | Header | Body |
|---|---|---|
| One-line title | Default top | Starts right under the title |
| Two-line title | Default top | Starts under the second line |
| Dense content (a diagram plus a table, a grid of many tiles) | Lifted | Starts higher; the footer may drop to give the body more height |
| Sparse content (one statement, one figure) | Default top | Content centred in the body, not stuck to the title |

- Positions can live in CSS variables on the slide (for example `--head-top`, `--body-top`, `--body-bottom`, `--foot-drop`), switched by classes the generator writes from the slide's metadata (`titleLines`, `density`, a lowered footer). The names are an example; hardcoding the body top in the markup is what makes a later title edit cost a rework of the slide.
- Starting values worked on one deck: content starts about 24 to 60 px under the title, a dead band of more than about 110 px reads as wasted room and a gap under about 16 px reads as a collision.
- The footer can keep its brand position on most slides and drop a little (about 16 px on that deck) on a slide whose content needs the height, as long as the page number and the logo stay inside the safe area.
- A theme that sets a header gives these variables defaults; a theme's positions from a source deck are starting values.

## A title can wrap evenly

A full line followed by one or two words reads as an unfinished title, and the lone word pulls the eye. Ways to avoid it, in the order that tends to cost least:

1. Fit the title on one line.
2. Write it as two lines of about the same length, with `text-wrap: balance` on the title so the browser shares the words out, and look at the result.
3. When balance still leaves a short last line, reword: cut words while keeping the claim (same subject, same verb, same fact), or use the free width beside the title when the slide has no content there.

A short last word is fine when it is deliberate. A reworded title is a change to the word outline: update the content file's title for that slide in the same change.

## Audit tool

`scripts/layout-audit.mjs` (this skill) measures each slide at its last hold and reports the real line count of the title against the slide's class, a short last line, the gap between the title and the first visible content, and content inside the footer band. It is advisory. See `references/layout/alignment-check.md` for how to run it.
