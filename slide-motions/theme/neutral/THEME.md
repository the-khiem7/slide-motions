# Neutral look

Read this when the visual outline proposes looks (`references/storyline/outline-visual.md`, section "Look"), when the person asks for a neutral look, or when the topic is professional, corporate, for technical colleagues or for customers. Neutral is a constraint on style, not a template: it ships no palette, no font, no spacing and no component set, and no two decks should share them. The agent designs the look of each deck, and of each neutral option in a proposal, so that it reads as neutral and professional. Copying the look of an earlier deck defeats the point: decks come out alike and the design stops being a choice.

## What neutral means

- Professional and corporate-safe: the deck fits any meeting room, a customer, a manager or a colleague, with nothing that needs explaining.
- No niche conventions: no journal plates, no figure numbering, no captions styled as plates, no paper or texture backgrounds, no decorative frames or corner ornaments, no poster or hand-drawn style, no serif display titles used as a statement of taste.
- Restrained colour: few hues, one colour doing the pointing, the rest quiet. Contrast stays legible on a projector that washes colours out.
- Plain titles: the claim as a sentence, no kicker, no ornament, no section tag above it.
- The style is never noticed before the content. If a viewer's first remark would be about the look, it is not neutral.

## What the agent still decides per deck

- The palette: background, ink, the pointing colour and any support tones, chosen for this topic and audience, with the contrast checked.
- The type: a family (or two) from the HyperFrames bundled font list, read from the official `hyperframes` skill typography reference; a family it does not bundle needs `@font-face` and a file shipped with its licence. Sizes, weights and the title treatment are decided here too.
- The layout rhythm: margins, grid, density, how a title, a table, a chart and a diagram sit on the slide, and how the slides of the deck repeat or vary.
- Which details carry the deck's character within the constraint (a proportion, a line weight, a way of highlighting), so that it is a designed deck and not a blank one.

## Scope

Neutral applies to the surrounding style only: background, palette, type, titles, containers, footer. Mechanism visualisations (3D, isometric scenes, animated flows, camera moves) stay as the visual outline and `references/deck/isometric.md` set them, and are not toned down to fit. Their colours may follow the deck palette, their richness stays.

## Check list

Test each neutral option on its sample slides before proposing it:

1. A reader with no context would call it professional, not stylish, within a few seconds.
2. None of the niche conventions above appears.
3. Titles are plain claim sentences.
4. The colour count is small and one colour marks what to look at.
5. Text and chart marks are legible from the back of the room at projector size, on a washed-out projector too.
6. It differs in design from the previous neutral deck and from the other neutral option in the same proposal.
7. `npx hyperframes check --json` is clean and the layout audit (`references/layout/alignment-check.md`) passes.
