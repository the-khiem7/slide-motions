# Visual and motion outline, storyboard

Read after the person accepted the word outline (`references/storyline/outline-words.md`): it decides what each slide shows and how it moves, then has the person review a low-fidelity storyboard before the script and the build.

## The visual outline

One row per slide, in the content file section "Visual outline".

| Column | Holds |
|---|---|
| Slide | Number, as in the word outline |
| Visual | The type (table below) and what it concretely shows: which boxes, which numbers, which arrow |
| Metaphor | Where the talk's metaphor appears on this slide, or none |
| Beats | One line per fragment: what moves, and the sentence of the script it lands on |
| Ambient | Motion that runs while the slide is held, and what it means, or none |
| Background | The theme background named for this slide, when a theme is used |

| The claim is about | Visual type |
|---|---|
| How parts connect | A diagram built up part by part |
| How something flows | A path with moving packets, in the direction of the flow |
| A number | One big number with its comparison beside it |
| Two options | A side-by-side split with the difference marked |
| Change over time or scale | One figure that morphs from the before state to the after state |
| A rule or a limit | The broken case shown, then the rule that explains it |
| Configuration or code | Code with the lines that matter highlighted in turn |
| A takeaway | A full-bleed statement, nothing else |
| The points of a whole section | A keynote summary board (`references/layout/keynote-summary.md`) |

Before hand-building any named visual, search the registry as `SKILL.md` says.

## Motion carries meaning

| Motion | Means |
|---|---|
| An element enters | It is introduced now, as the presenter names it |
| An element moves along a path | Flow or causality, in that direction |
| A figure morphs | The same thing changes state; keep it the same element, never a new one |
| An element is highlighted, others dim | Focus: this is the part being discussed |
| An element exits | It no longer matters for what follows |

- One idea per fragment. A fragment that reveals two things the presenter names at different moments becomes two fragments.
- A figure reused on the next slide keeps its colour, size and place, and morphs there instead of entering again, so the audience sees it is the same thing.
- Ambient motion only where it means something (packets in a flow, a sync turning) and only on slides held long enough to watch it. Text-heavy slides stay still so the audience can read.
- Entrances and ambient loops that play in the presented deck follow `references/deck/live-motion.md`; a background that moves follows the theme's own guidance.
- Every slide planned for more than about two minutes of speaking has at least one beat or one ambient motion (`outline-words.md`, speaking time).
- Gate: the person accepts the visual outline before the storyboard.

## Storyboard

A low-fidelity build that the person reviews by eye instead of reading the table.

- Build the deck skeleton in the deck folder (`references/deck/repo-layout.md`) with the generator: every slide with its real background (or the theme's), its title, and grey boxes labelled with the visual they stand for; each fragment as a numbered marker on the box it reveals. No motion, no final visuals.
- `npx hyperframes snapshot <deck> --at <t>` at each slide's rest frame and each fragment time; give the person the image paths, or one contact sheet when `sharp` is installed.
- Revise in rounds as for the word outline; a change that alters a claim goes back to the word outline.
- Gate: the person accepts the storyboard. Then write the script (`### Slide <N> - <title>` sections of the content file), and build the final deck from the same generator, so the storyboard is the first version of the deck, not a throwaway.
