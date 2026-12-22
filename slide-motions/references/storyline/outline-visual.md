# Visual and motion outline, storyboard

Read after the person accepted the word outline (`references/storyline/outline-words.md`): it decides what each slide shows and how it moves, then has the person review a low-fidelity storyboard before the script and the build.

## Design principles (optional)

These are principles, not rules: each stands alone, and the agent decides which apply to this deck, adapts them or leaves them out. They never gate the outline or the storyboard. 3D, isometric and other mechanism visuals are unaffected.

- **Looks can be compared on sample slides.** Seeing the same real slide in two or three looks is easier to judge than a description. It helps when the person is unsure of the style; it is unnecessary when a theme is named or the look is already settled.
- **A neutral look suits professional audiences.** For corporate, customer or technical-colleague topics, a plain look keeps attention on the content, and `theme/neutral/THEME.md` describes what that can mean. It is one option to weigh next to others, not a default. A distinctive look can be right when the person wants it or the audience expects it; it costs reach with a general audience.
- **Layout variety helps against monotony.** A deck where every slide reuses one frame is hard to tell apart and to follow. A few different layouts (an opener, illustration with text, full-bleed illustration, comparison, timeline, annotated diagram, definition card, table, keynote board) can fit the content slide by slide. A repeated frame is fine where the content really repeats.
- **Wayfinding helps the audience keep their place.** A small section marker, a slide number or a larger section opener tells the audience where they are. It helps most in long decks with several sections and little in a short one.
- **Words help a slide stand without the presenter.** Ask whether the audience can understand this slide; where they cannot, add the key point or a short annotation. A mostly visual slide is fine when the picture carries the point.
- **Varied forms help academic content.** A list of concepts or results can be a grouped table, bars or a chart, a matrix, definition cards, comparison axes or an annotated list. A table is right when the content is a table.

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
| The points of a whole section | A dense summary board is one option (`references/principles/layout.md`) |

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
