# Detect the stage

Read before writing any content or deck file: it works out what the person brought and which reference file helps next. Where files go is in `references/deck/repo-layout.md`.

The stages and the storyline phases are a menu, not a sequence: use the phases the person lacks, skip what they bring, and follow their say on order and on how much to confirm.

| The person brings | Stage | Usually helps |
|---|---|---|
| An idea, a one-line topic, a tech stack or a table of contents only | Brainstorm | The storyline phases they lack: discover and pick an angle (`references/storyline/discover.md`), a word outline (`references/storyline/outline-words.md`), a visual and motion outline and a storyboard (`references/storyline/outline-visual.md`); then the script and the build |
| A content file or a presentation guideline | Review | Read it against the content file shape in `references/storyline/outline-words.md` as a suggestion, ask for what is missing as labelled questions, run only the phase it lacks, then build |
| The same approved content, deck asked again | Rebuild | Ask where the new build goes (`references/deck/repo-layout.md`, Layout) |
| A new content file on a topic that already has a deck | New deck | Build into a new variant folder; never touch the other decks |
| Changes to a built deck | Deck edit | A change to a claim usually goes back to the word outline and a change to what a slide shows to the visual outline, so the files stay consistent; then edit `src/` and the content file and rebuild |
| A built deck the person wants an audience quiz for (Kahoot or another multiple-choice game) | Quiz | Write it from the content file and export it as in `references/storyline/audience-quiz.md`; the quiz stays out of git |
| A built deck the person wants in the README, on a homepage or online | Publish | Pick the site mode first: a repository of one deck deploys the deck as the site root with no homepage, several decks get a homepage with covers; see `references/site/deck-site.md`; optionally a README with screenshots of the slides, `references/site/public-repo-readme.md` |

- Agreement before a heavy build is a principle: building from an outline the person has not agreed to risks a rebuild that costs more than asking. Ask where they would be surprised; follow their say where they have already told you what they want.
- Checks are tools you can reach for after a build or a deck edit, not a cadence. The layout and alignment check (`references/layout/alignment-check.md`) catches a title that wraps badly or a chip off its centre line, which a clean `check --json` does not. The timing audit (`references/deck/click-timing.md`) reports a hold inside a tween or motion after the last hold; its `midair` (a tween across a hold), `cut` (a tween after the last hold) and `stale` (the deck built with other holds than the beats measure) findings are real faults, because a click then rests in a half-played tween or the build disagrees with the measure. The click walk (`scripts/click-walk.mjs`) is the one check that presses the presenter's keys in the live deck instead of seeking, and is worth running before a deck goes to the presenter, whoever built the slides.
- At hand-off of a built deck, a multiple-choice audience quiz (`references/storyline/audience-quiz.md`) is an option to mention once: a classroom or bootcamp talk often closes with one, and asking costs one labelled question. Skip it when the talk is not that kind.
