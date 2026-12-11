# Detect the stage

Read before writing any content or deck file: it decides what the person brought and which reference file runs next. Where files go is in `references/deck/repo-layout.md`.

| The person brings | Stage | Do |
|---|---|---|
| An idea, a one-line topic, a tech stack or a table of contents only | Brainstorm | Run the storyline phases in order, each with its gate: discover and pick an angle (`references/storyline/discover.md`), word outline (`references/storyline/outline-words.md`), visual and motion outline and storyboard (`references/storyline/outline-visual.md`); then the script and the build |
| A content file or a presentation guideline | Review | Check it against the content file sections in `references/storyline/outline-words.md`, ask for what is missing as labelled questions, run any storyline phase it lacks with its gate, then build |
| The same approved content, deck asked again | Rebuild | Ask where the new build goes (`references/deck/repo-layout.md`, Layout) |
| A new content file on a topic that already has a deck | New deck | Build into a new variant folder; never touch the other decks |
| Changes to a built deck | Deck edit | A change to a claim goes back to the word outline, a change to what a slide shows to the visual outline; then edit `src/` and the content file and rebuild |
| A built deck the person wants an audience quiz for (Kahoot or another multiple-choice game) | Quiz | Write it from the content file, check it and export it as in `references/storyline/audience-quiz.md`; the quiz stays out of git |
| A built deck the person wants in the README, on a homepage or online | Publish | Pick the site mode first: a repository of one deck deploys the deck as the site root with no homepage, several decks get a homepage with covers; see `references/site/deck-site.md` |

Do not build a deck from an outline the person has not accepted: the rebuild that follows costs more than the gate.

After every build and every deck edit, run the layout and alignment check (`references/layout/alignment-check.md`) and the timing audit (`references/deck/click-timing.md`) before handing the deck over: a clean `check --json` does not catch a title that wraps badly, a chip off its centre line, a hold inside a tween or motion after the last hold.

At the end of every build phase, before the deck goes to the presenter, run the click walk on the presented deck (`scripts/click-walk.mjs`, `references/deck/click-timing.md`): it is the only check that presses the presenter's keys in the live deck instead of seeking. A phase whose slides were built by subagent workers is accepted only after the orchestrator ran both gates itself.

At hand-off of a built deck, ask once whether the person wants a multiple-choice audience quiz (`references/storyline/audience-quiz.md`): a classroom or bootcamp talk often closes with one, and asking costs one labelled question.
