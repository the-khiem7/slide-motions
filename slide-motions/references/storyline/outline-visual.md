# Visual and motion outline, storyboard

Read after the person accepted the word outline (`references/storyline/outline-words.md`): it decides what each slide shows and how it moves, then has the person review a low-fidelity storyboard before the script and the build.

## Look

Before the slide rows, propose the deck's look and let the person choose from sample slides, never from a description alone.

- A look is a background, a palette, a type family and the shape of titles and containers. `neutral` is a constraint, not a template: it means professional and corporate-safe, with no niche conventions (journal plates, figure numbering, paper textures, decorative frames), restrained colour and plain titles. The agent designs each neutral look itself from the principles in `theme/neutral/THEME.md`. Without this a fixed neutral spec makes every deck look alike.
- For a topic that is professional, corporate, for technical colleagues or for customers, a neutral option is always shown, offered first and recommended first. Without this rule a deck gets a niche look (the editorial "journal plate" with paper, `Fig. N` frames and captions was rejected for a post-quantum TLS deck as too niche) that the audience reads as a style, not as the content.
- Neutral options differ in design from deck to deck, and two neutral options in the same proposal differ from each other (palette, type, layout rhythm). Do not reuse an earlier deck's palette, font or spacing as a template.
- Neutral applies to the surrounding style only. 3D, isometric and other mechanism visualisations stay as planned and are not toned down.
- A distinctive or editorial look (journal plate, poster, hand-drawn and similar) may be recommended only when the person asked for it. Otherwise it may appear as an option, never as the recommendation.
- The proposal always shows at least one `neutral` option, and each look carries one line on what it costs the audience, for example "neutral: professional, expected in any room, less personality" and "journal plate: niche, reads as a publication, slower to scan".
- Compare visually: build one sample slide per look from the same real slide (a title, a table or chart, a diagram), `snapshot` each, and show the images side by side. Choose nothing before the person has seen them. A theme the person names (FCAJ) replaces this step.
- Record the chosen look in the content file section "Visual outline", above the slide rows. Gate: the person accepts the look with the visual outline.

## Layout system and wayfinding

Define these in the visual outline, with the look, before the slide rows. They apply with any look, neutral included, and leave 3D, isometric and other mechanism visuals as they are.

- **A layout system, not one frame.** Define a small set of different layouts for the deck, drawn from: section opener, illustration plus text, full-bleed illustration with overlay captions, two-column comparison, timeline, annotated diagram, definition card, table, keynote board. Map every slide to one, with the reason in the Layout column. One frame for every slide (title, subtitle, one centred box holding the illustration) is a defect: without variety the deck is monotonous and the audience cannot tell one slide from the next.
- **Wayfinding.** Every slide shows its section (a small section marker or breadcrumb) and its slide number. A section opener differs in rank from a content slide (larger, its own layout), so the audience always knows the section, the topic and what the slide says.
- **Self-explanatory slides.** Every slide carries a short content text: the key point, and a brief caption or annotation for each illustration, so it can be understood without the presenter. An illustration-only slide is allowed only when the owner asked for it. The annotation is plain text beside or on the illustration, not a figure number or a framed plate.
- **Academic content in varied forms.** Do not show every academic list as the same table. Choose among grouped tables, bars or charts, matrices, definition cards, comparison axes and annotated lists, and give a one-line reason per choice in the Layout column.

## The visual outline

One row per slide, in the content file section "Visual outline".

| Column | Holds |
|---|---|
| Slide | Number, as in the word outline |
| Layout | The layout from the deck's layout system (section "Layout system and wayfinding") and the reason in a few words |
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
- Check before the gate: no two consecutive slides share a layout without a reason, every slide has a section marker, a number and a content text, and the storyboard shows the layouts.
- Gate: the person accepts the visual outline before the storyboard.

## Storyboard

A low-fidelity build that the person reviews by eye instead of reading the table.

- Build the deck skeleton in the deck folder (`references/deck/repo-layout.md`) with the generator: every slide with its real background (or the theme's), its title, and grey boxes labelled with the visual they stand for; each fragment as a numbered marker on the box it reveals. No motion, no final visuals.
- `npx hyperframes snapshot <deck> --at <t>` at each slide's rest frame and each fragment time; give the person the image paths, or one contact sheet when `sharp` is installed.
- Revise in rounds as for the word outline; a change that alters a claim goes back to the word outline.
- Gate: the person accepts the storyboard. Then write the script (`### Slide <N> - <title>` sections of the content file), and build the final deck from the same generator, so the storyboard is the first version of the deck, not a throwaway.
