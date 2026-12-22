# Deck repository layout

Read before writing any deck file: it describes a default folder layout, the generator, the toolchain, `.gitignore` and the README of the repository the decks live in. It is a default for a new repository: adapt it to the repository a person already has, and keep the layout as written only when the homepage engine (`decks.mjs`) is used, because that engine reads decks at `slide/<topic>/<variant>/` and `slide/site.json`. The stage is decided in `references/workflow/stages.md`; covers, the homepage and the deploy are in `references/site/deck-site.md`.

## Layout

In a new repository, a useful default is that every file sits under the root folder of its role, so the root holds only the role folders and the files a tool reads from the root. Why: a root that collects scripts, captures and scratch copies hides which files are the talk, which are the deck and which are tooling, and a later agent places the next file by guess.

| Root folder | Role | Holds |
|---|---|---|
| `content/` | The words | Content files, `research/`, `speaker/` (the speaker script, out of git unless approved), `quiz/` (the audience quiz, out of git) |
| `slide/` | The deck | Each deck's `index.html`, `src/`, `assets/`, `export/`, and `thumbnail/` in Homepage mode; `slide/site.json` |
| `engine/` | The tooling | `engine/skill/`: the files copied from this skill (site engine, audits, click walk, isometric kit), byte-identical to the skill's. `engine/deck/`: the repository's own scripts, in a repository of one deck |
| `docs/` | Records | Documentation and decision packs |
| `.work/` | Local scratch, ignored | Snapshots, contact sheets, QR captures, drafts; anything that is not committed and that no tool names |

- Stay at the root, because a tool reads them there: `README.md`, `.gitignore`, `package.json`, `package-lock.json`, `node_modules/`, `vercel.json`, `.github/`, `_site/`, `skills-lock.json`, the client's skill folder (`.claude/`, `.agents/`). A folder a tool creates under a fixed name (`.hyperframes/`, `slide/.work/`, `.playwright-mcp/`) stays where the tool writes it.
- The rules below that protect files stay as written: never name a folder `build`: a managed policy can deny reads of any `*/build` path, and the files inside become unreadable to the agent.
- `engine/skill/` is replaced whole at an engine update and compared with `cmp`; a script edited for one repository goes to `engine/deck/` (one deck) or the deck folder (several decks), never into `engine/skill/`.

| Path | One deck | Several decks |
|---|---|---|
| Content file | `content/<name>.md` (for example `content/outline.md`) | `content/<topic>/<variant>.md` |
| Speaker script | `content/speaker/script.<lang>.md` | `content/<topic>/speaker/<variant>.<lang>.md` |
| Audience quiz | `content/quiz/` | `content/<topic>/quiz/` |
| Deck | `slide/` | `slide/<topic>/<variant>/` |
| One slide's sources | `slide/src/NN/` | `slide/<topic>/<variant>/src/NN/` |
| Deck-wide sources | `slide/src/deck.json`, shared world modules | the same under the deck's `src/` |
| The deck's own scripts (assembler, holds derive, seeding) | `engine/deck/` | the deck's `src/`, so the deck moves as one folder |
| Exported slide images | `slide/export/slide-NN.webp` | `slide/<topic>/<variant>/export/` |
| Cover | none | `slide/<topic>/<variant>/thumbnail/cover.webp`, captured after each build and committed (`references/site/deck-site.md`); `present` ignores it |
| Homepage settings | none | `slide/site.json` |

- One folder per slide under `src/`: `NN/` holds that slide's markup, style, timeline, live loops, metadata, measured holds and its generator, named by role inside the folder. Why: inserting a slide renames one folder per later slide instead of every file of every later slide. A generator writes beside itself (`path.dirname(fileURLToPath(import.meta.url))`), never into the working folder.
- Paths in the table and bullets below follow the default layout; a repository with its own structure keeps it unless the homepage engine is used. A repository that holds one deck and says so (single topic, no second variant planned) may keep it at `slide/` (`slide/index.html`, `slide/src/`, `slide/assets/`), with its content file anywhere under `content/`. Never move such a deck into `slide/<topic>/<variant>/` to deploy it: the move breaks every generator path and buys nothing, because the single-deck site mode deploys it in place (`references/site/deck-site.md`). The topic layout starts when a second deck arrives.
- The variant names the content, for example `content/vllm/restaurant.md` and `slide/vllm/restaurant/`. A flat `content/<topic>.md` to `slide/<topic>/` mapping breaks as soon as one topic has a second content file.
- A new content file always gets a new variant folder. Never write into another variant's folder.
- A rebuild from the same content asks first. Default: build into `<variant>-r2` (then `-r3`) when the existing deck is uncommitted, because overwriting an uncommitted deck loses it.
- Before moving, renaming or deleting a deck folder, stop every `hyperframes present` the session started: on Windows a running server holds the folder and the move fails with "Permission denied". Note the port and process id when starting a server, so a later summary cannot report it stopped while it still runs.

## Generator

For more than about ten slides (advice, not a threshold), consider generating `index.html` from a generator script (`slide/<topic>/<variant>/src/build.mjs` in a repository of several decks, `engine/deck/` in a repository of one, as in the layout table) and its stylesheet instead of editing the composition by hand; skip it for a short deck that is easy to keep by hand.

- The script holds the slide list (id, script key, HTML, timeline code written as beats), computes each `data-start` and the absolute fragment times, writes the island, and reads each slide's notes from the content file's `### Slide <N> - ` section.
- Each slide's holds and length are measured from its beats by a derive step and kept in a generated file per slide, never typed (`references/deck/click-timing.md`). Why: typed fragment times drift from the tweens, and a hold inside a tween freezes the motion until the next click.
- Why: a single-file deck of twenty slides passes 900 lines; hand edits drift from the script, and notes pasted by hand go stale when the script changes.
- Edits go to `src/` and the content file, never to `index.html`, which the next build overwrites.

## Toolchain

| Repository state | Layout |
|---|---|
| Only HyperFrames decks (the default) | One `package.json` at the repository root holds `hyperframes`, `gsap` and the font packages; `npm install` runs once; every command runs from the root as `npx hyperframes <command> slide/<topic>/<variant>`. The root package is never named `hyperframes` |
| Another slide engine is about to be installed (Slidev, reveal.js, Marp, Spectacle or any other); the split is advice | Before installing it, consider distributing the root `package.json`: give each existing deck folder its own `package.json` with the dependencies that deck uses, run `npm install` in each, then remove those dependencies from the root manifest. Install the other engine inside its own deck folder, and update the README commands |

- Watch for the trigger: the person names another engine, a deck folder gains `slides.md` or another engine's config, or a non-HyperFrames presentation dependency is about to land in the root `package.json`.
- Why: one install serves every deck while one engine is in use; once two engines share the repository, each deck carries its own dependency surface, so upgrading one engine cannot break the other's decks.
- `slide-motions` never edits another engine's decks or dependencies.
- After the split, `npx` at the root no longer finds a deck's local `hyperframes`; run the commands from the deck folder instead (`npx hyperframes present .`). Try the command once before handing it over.

## `.gitignore`

A suggested root `.gitignore`, to create or extend:

| Entry | Why |
|---|---|
| `node_modules/` | Restored by `npm install` |
| `.hyperframes/` | `check`, `snapshot` and `present` artifacts |
| `skills-lock.json` | The local install record that `npx skills add` writes |
| `_site/` | The built deck site, when one is set up; the workflow rebuilds it |
| `.work/` | Local scratch: snapshots, contact sheets, drafts |
| `.vercel/` | Vercel link data, when Vercel is set up |
| `content/**/quiz/` | The audience quiz folder: the quiz and its spreadsheet hold the answer key; a public repository would give it to the players before the game (`references/storyline/audience-quiz.md`) |

- Ask about the client's skill folder (`.claude/`, `.agents/`) at the time, as a labelled question; there is no default. Ignore `.claude/settings.local.json`, which is personal.
- Commit the generated `index.html`, `assets/vendor/` and `assets/fonts/`: `present` reads `index.html` as it is, and the deck must run offline. Commit `thumbnail/cover.webp` and `export/` too: a README shows only committed images.

## README

The repository root `README.md` is a good place to list every deck; if it does, update it in the same turn a deck is added, moved or rebuilt into a new folder, or the toolchain is split. The parts below are suggested, and a repository may keep fewer or other ones.

| Part | Holds |
|---|---|
| Setup | Node.js version and where `npm install` runs |
| Deck table | Topic, deck folder, engine, link to the content file, slide count and talk duration, status |
| Cover gallery | The `thumbnail/cover.webp` of each deck, linking to the deployed deck, once a site is set up (`references/site/deck-site.md`) |
| One block per deck | The build, `check` and `present` commands, each `present` with its own `--port` so several decks can be served at once |
| Editing note | Edit `src/` and the content file, never the generated `index.html`, which the next build overwrites (keep this one) |
| Presenting | Click Present or press P; share the audience tab in Google Meet; in Zoom drag the audience tab into its own window |
