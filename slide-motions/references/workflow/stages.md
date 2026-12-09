# Detect the stage

Read before writing any content or deck file: it decides what the person brought and which reference file runs next. Where files go is in `references/build/repo-layout.md`.

| The person brings | Stage | Do |
|---|---|---|
| An idea or a table of contents only | Brainstorm | Ask the intake questions (`references/storyline/discover.md`), write the content file (`references/storyline/outline-words.md`), get it approved, then build |
| A content file or a presentation guideline | Review | Check it against the content file sections in `references/storyline/outline-words.md`, ask for what is missing as labelled questions, then build |
| The same approved content, deck asked again | Rebuild | Ask where the new build goes (`references/build/repo-layout.md`, Layout) |
| A new content file on a topic that already has a deck | New deck | Build into a new variant folder; never touch the other decks |
| Changes to a built deck | Deck edit | Edit `src/` and the content file, then rebuild |
| A built deck the person wants in the README, on a homepage or online | Publish | Capture the thumbnail and set up the site, see `references/site/deck-site.md` |
