# AGENTS.md

Rules for an agent that improves the `slide-motions` skill in this repository. Read this file in full before changing anything. The repository root is `C:\.repos\Skills\slide-motions`; the skill is the folder `slide-motions/`.

## Stance

Guidance for building a deck is a set of independent principles that an agent applies selectively. Only technical invariants are hard: the runtime facts (what the engine does and what breaks without a measure), consent and safety rules, licence and personal-data rules. A theme's own rules bind when that theme is chosen and not otherwise. A new addition is a principle by default, with its benefit and the case where to skip it; it becomes a rule only with a technical cause that can be named and reproduced. Why: a style habit written as a rule gets applied to every deck, narrows the look and the process to one deck's taste, and is checked by scripts that fail on taste.

## What this skill is

A wrapper over the official HyperFrames skills. It carries no copy of an official file; `SKILL.md` is derived from the official `slideshow` `SKILL.md`. `slide-motions/SKILL.md` is a thin layer on the official `slideshow` skill: Step 0 finds or installs the official skills, then a short list of runtime facts changes how a deck is built, and optional principle sets cover style, layout and process. Everything else belongs to HeyGen and is read from where the person installed it. An improvement that restates official guidance breaks this model: the copy goes stale at the next tag.

## Where an improvement goes

| The improvement is | Put it in | Not in |
|---|---|---|
| A runtime fact: a technical invariant that the stock `slideshow` skill lacks or gets wrong (a runtime behaviour, a seek or freeze fault), stated with its cause | `slide-motions/SKILL.md`, section "What changes from a video project" (or "Porting an existing page", "Present and hand off") | a reference file, if every deck needs it |
| A method with code that only some decks need (live playthrough, ambient loops, a new motion technique) | a file in the topic folder of `slide-motions/references/` that owns it (see "Reference layout"), plus one row in the "Where to read more" table of `SKILL.md` | `SKILL.md` body |
| How to find the official skills, a new search location, a new client | `slide-motions/references/upstream/resolve.md` | `SKILL.md`, which keeps only the stub |
| A new install route, a changed install command, a new client's route | `slide-motions/references/upstream/install.md` | `upstream/resolve.md` |
| A layout fact or principle, or the layout audit (`scripts/layout-audit.mjs`, a standalone advisory tool, not part of the site engine) | `slide-motions/references/layout/` and the script, a style principle in `slide-motions/references/principles/`; try the script on a real deck | `SKILL.md` body beyond its one-line pointer |
| A click-timing fact, the beat method, the timing audit or the click walk (`scripts/timing-audit.mjs`, `scripts/click-walk.mjs`, standalone tools) | `slide-motions/references/deck/click-timing.md` and the scripts; try them on a real deck, the click walk on `present` | `SKILL.md` body beyond its one-line pointer |
| An audience quiz fact or the quiz check (`scripts/quiz-check.mjs`, a standalone tool run from the skill folder) | `slide-motions/references/storyline/audience-quiz.md` and the script; try it on a real deck's quiz file, `--xlsx` included | `SKILL.md` body beyond its one-line reading row |
| A style, layout or process principle for building a deck (optional, applied selectively) | a file of its own in `slide-motions/references/principles/`, one independent set per file, with the benefit of each point and the case where to skip it, plus one row in the "Where to read more" table of `SKILL.md` | `SKILL.md` body; a runtime-facts line; a fixed number written as a requirement |
| An isometric technique, a kit function or a theme key of the isometric kit (`scripts/iso-kit.mjs`, a standalone module the generators import) | `slide-motions/references/deck/isometric.md` and the kit; theme values in `theme/<name>/isometric.md`; regenerate a real deck's scenes and compare the bytes | brand values hardcoded in the kit |
| A change to the deck-site engine (cover capture, homepage, site build, single-deck site build, single HTML file export `build-single.mjs`, Pages workflows, the Vercel `vercel.json`) | the files in `slide-motions/scripts/` and the guidance in `slide-motions/references/site/deck-site.md`; raise the `slide-motions site v<N>` header in every engine file | a copy inside one deck repository only, which leaves the others behind |
| A brand template for a named event or organisation (backgrounds, header, footer, fonts, closing slide) | `slide-motions/theme/<template-name>/` (see "Theme layout"), plus one row in the "Where to read more" table and one name in the "Themes" section of `SKILL.md` | `slide-motions/references/`, which holds methods every deck may use; `SKILL.md` body |
| The upstream version the skill is paired with | `metadata.upstream-hyperframes-version` in the `SKILL.md` frontmatter, and the commit in "Upstream pairing" below | any other file |
| Why something was decided, a rejected option, an open question, status | the pack `docs/baseline/slide-motions/` | `README.md`, code comments in the skill |
| A fault that belongs to HyperFrames itself | report it to the person to raise upstream | any file here, unless it needs a workaround, then it is a rule in `SKILL.md` with the fault named |

Every improvement lands in a reference file, one of two ways:

1. **Add to an existing reference file** when one already owns the topic: `deck/live-motion.md` for live motion, `upstream/resolve.md` for finding the official skills, `upstream/install.md` for install routes. Extend that file, in its own section if the point is distinct, rather than starting a parallel file on the same topic.
2. **Create a new reference file** in the topic folder of `slide-motions/references/` that owns the concern, when no existing file owns the topic. Name it for the topic (kebab-case, `.md`), start it with a one-line statement of when to read it, and write it in the same style as the existing ones. Content that only some decks need always goes here, never into the `SKILL.md` body.

### Reference layout

`slide-motions/references/` holds one folder per concern and the files inside it, never a file at its own root and never a folder deeper than `references/<concern>/<file>.md`. Why: one flat folder mixed the stage, the content and the repository layout in one file (`project-workflow.md`), so a change to one concern meant reading the other two; a deeper tree hides files from the reader of `SKILL.md`.

| Folder | Concern |
|---|---|
| `upstream/` | Finding and installing the official HyperFrames skills |
| `workflow/` | Which stage the work is at and which file runs next |
| `storyline/` | Topic discovery, the word outline and content file, the visual and motion outline |
| `deck/` | The deck repository layout, the generator, the toolchain, live motion, click timing, isometric scenes |
| `layout/` | Header, body and footer placement, title wrapping, the layout and alignment check, the section summary board |
| `site/` | Cover thumbnails, the homepage of all decks, the Pages deploy |
| `principles/` | Optional principle sets for style, layout and process; each file stands alone |

A new concern gets a new folder and a row here in the same change.

### Theme layout

A brand template lives in `slide-motions/theme/<template-name>/`, kebab-case, one folder per template, and is applied only when the person names it. Exception: `theme/neutral/` holds optional principles only, never a fixed palette, font or spacing, and is one option to weigh for professional topics, not a default. Why: a theme applied by default would put one event's brand on every deck, and a theme mixed into `references/` would be read as a method every deck must follow.

| Path | Holds |
|---|---|
| `theme/<name>/THEME.md` | When to use it, how to install it into a deck, the slide skeleton, the background catalogue with its source fidelity, the background motion recipes, how to verify |
| `theme/<name>/<topic>.md` | A part only some decks of the theme need (for example `closing-qr.md`), named from `THEME.md` and from the "Where to read more" table |
| `theme/<name>/assets/` | Everything copied into a deck as one folder: `theme.css`, `brand/`, `backgrounds/`, `fonts/`, with every `url()` relative to `theme.css` |

- A theme sets identity only: backgrounds, header, footer, fonts, a closing slide. It sets no rule for text boxes, cards or diagrams inside a slide. Why: object rules narrow the visual outline to one look and were dropped for that reason.
- Background order of preference: CSS, then SVG, then a raster in WebP (2560x1440 at most, or the source size when smaller) only when CSS and SVG cannot reproduce it. Why: CSS and SVG are a few kilobytes, sharp at any size and can be moved by GSAP; a raster is kept for shading a gradient cannot draw.
- Record each background's measured difference to its source in the background catalogue of `THEME.md`, so the next agent knows which ones are approximations.
- A font ships only under a licence that allows redistribution, with the licence file next to it. A font with a Reserved Font Name is shipped unmodified or not at all.
- No personal data in a theme: no presenter name, profile link or QR code copied from a source deck.

Then make `SKILL.md` reach it, because an agent never opens a file `SKILL.md` does not name:

- A new file needs a row in the "Where to read more" table: the need in the left column, the path in the right.
- Add or change a section of `SKILL.md` only when the improvement is a runtime fact every deck needs (it then goes under "What changes from a video project", "Porting an existing page" or "Present and hand off", stated in one or two lines with its cause) or when the router needs a new step. If the point is long, keep one line in `SKILL.md` and the detail in the reference file.
- A new section in `SKILL.md` stays short; if it grows past a few lines, move the body into a reference file and leave a pointer.

`SKILL.md` stays a router plus the runtime facts: do not let it grow by pasting a method or a style principle into it.

## Before adding a rule or a principle

1. Check the rule against the official skill at the paired version and, when the installed version differs, against the installed one. Read the official `slideshow` `SKILL.md` in full. If upstream already says it, do not add it.
2. For a rule (a technical invariant), reproduce the fault or the gain, or have evidence from a real deck: `check --json` output, a `snapshot`, or an observation of the presented deck. A rule written from memory or from a guess is not added. A static check is not evidence that motion works live. For a principle (style, layout, process), a fault reproduction is not needed: name the deck or the reason it helped, and say what it is for and when to skip it.
3. State a rule with its cause in the same sentence: what happens without it and why (for example, "without the root clock only the first slide plays"). A rule without its cause is the one a later agent deletes as noise. State a principle with its benefit and its exception; a number may appear only as "worked on one deck", never as a requirement. A principle that cannot name a technical cause is not worded as a rule.
4. When upstream later absorbs a rule, remove it from `SKILL.md` as part of the next tag update (procedure in "Upstream pairing" below).

## Constraints that every edit keeps

- No copy of an official file in this repository: no official `SKILL.md`, reference, script or licence file. Point to the official skill by name and path inside it. One exception: the HyperFrames logo at `assets/source/brand/hyperframes-logo.svg`, kept only to draw the "powered by" attribution in the README illustrations; it never enters the skill folder `slide-motions/`, which the junction tool links into agent skill stores.
- `slide-motions/SKILL.md` carries no `../` and no hardcoded path into another skill's folder. Search locations listed in `upstream/resolve.md` are places to look, not dependencies.
- Plugin mode: never run `hyperframes skills update`, `skills check` or `npx skills add`. Never run `npx skills add` or `update` for `slide-motions` itself: it overwrites the junction with a copy. Install through `C:\.repos\Skills\.Junction\scripts\Junction.ps1`.
- Installing the official skills writes outside the repository. The skill asks the person for consent and for scope (project or global) before running; do not weaken that when editing `upstream/install.md`.
- Keep the `description` in the `SKILL.md` frontmatter accurate and under 1024 characters; it is what makes the skill trigger.
- ASCII hyphen only; no en or em dash in any file. No hard-wrapped paragraph: one paragraph is one line.
- No `Co-Authored-By` or other AI attribution trailer in commits.

## Check after every change

Run from the repository root and report the result as observed, never as assumed:

- `grep -n '\.\./' slide-motions/SKILL.md` finds nothing.
- Every `references/<concern>/<file>.md` named in `SKILL.md` exists, and every file under `slide-motions/references/`, in every subfolder, is named in `SKILL.md` (a file nothing names is never read): `find slide-motions/references -name '*.md'` against `grep -o 'references/[a-z-]*/[a-z-]*\.md' slide-motions/SKILL.md`.
- Every `theme/<name>/*.md` is named in `SKILL.md` and every theme file `SKILL.md` names exists: `find slide-motions/theme -name '*.md'` against `grep -o 'theme/[a-z-]*/[a-zA-Z-]*\.md' slide-motions/SKILL.md`.
- Every relative path a theme file names (`references/layout/header-title.md`, `references/deck/live-motion.md`, `references/deck/isometric.md`, `references/storyline/outline-visual.md`, and any other found with `git grep -n 'references/' -- slide-motions/theme`) still exists, so a restructure of the general files never breaks a theme link.
- A change to a theme is tried on a demo deck: copy its `assets/` in, `check --json` clean, `snapshot --at` each slide next to the source slide, `present` opened with no 404 for a theme asset.
- Every official path named in the "Where to read more" table exists at the paired version: `gh api "repos/heygen-com/hyperframes/contents/<path>?ref=<tag>"`, with `<tag>` from the frontmatter.
- No en or em dash: `LC_ALL=C grep -n $'\xe2\x80\x93\|\xe2\x80\x94'` over the changed files finds nothing.
- Description length: `sed -n '3p' slide-motions/SKILL.md | wc -c` stays below 1024.
- A change to how a deck behaves is tried on a real deck: `npx hyperframes check --json` clean, `snapshot --at` each affected slide, `present` opened. If it was not run, say "not run" in the pack and in the reply.
- A change to `slide-motions/scripts/` is tried in a real deck repository: copy the files into the repository's `engine/skill/` (workflows into `.github/workflows/`), run `npm run thumbs` and `npm run site`, and run the checks under "Verify before handing over" in `references/site/deck-site.md`. Try the set that applies: `build-pages.mjs` and `pages-single.yml` in a repository of one deck, the four homepage files in a repository of several. Every engine file carries the same `slide-motions site v<N>` header, and the copies in that repository are byte-identical to the skill's (`cmp`).
- A change to `build-single.mjs` is tried in a deck repository (it needs `build-pages.mjs` beside it): run `npm run single`, serve only the `dist/` folder over http, open it and check the network list shows no request for a second file, the console shows no error, slide 1 shows the theme font and background and ArrowRight reaches slide 2. The byte size must not change when only the replacement style of the script changes: a `$&` or `$'` in the inlined JavaScript read as a replacement pattern shrinks the file silently.

## Upstream pairing

- Source: the official HyperFrames skills (https://github.com/heygen-com/hyperframes: `skills/slideshow`, `skills/hyperframes`, `skills/hyperframes-cli`, `skills/hyperframes-registry`, `skills/media-use`).
- Paired version: the `SKILL.md` frontmatter field `metadata.upstream-hyperframes-version` names the tag the rules were verified against, `v0.9.41` (commit `20084cb`, 2026-11-13). It is informational: the skill runs no check on it and takes no action when the installed version differs.
- Licence: the upstream repository is Apache-2.0, `Copyright 2026 HeyGen, Inc.`, with no `NOTICE` at that tag. `slide-motions/SKILL.md` is derived from the official `slideshow` `SKILL.md`; `LICENSE` in this repository covers its own work. Whether this attribution is enough is open (SLM-Q2 in the pack).
- Updating to a newer tag:
  1. Read the new tag's `skills/slideshow/SKILL.md`.
  2. For each rule under "What changes from a video project" in `SKILL.md`, check with `check --json` and a `snapshot` whether upstream now covers it; remove a rule upstream absorbed, keep the rest.
  3. Check that the paths in the "Where to read more" table exist in the new tag, and whether `skills/slideshow/references/standalone-harness.md` still uses monorepo script paths (the table gives the npm paths that replace them).
  4. Run `npm run site` in a deck repository on the new CLI: `build-site.mjs` pins the page `present` serves by its rewrite counts and stops when they differ; adjust `rewrites`, raise the engine version and update `references/site/deck-site.md`.
  5. Update the frontmatter version and the commit in this section.

## Recording the change in the pack

The pack in `docs/baseline/slide-motions/` is the decision log and status record. Before creating or editing any pack file, read the pack contract in the `baseline-core` skill (`references/pack-contract.md`) in full, every time.

- A new rule that changes behaviour, a principle, or a rejected alternative: add an entry to `slide-motions.hallucination.md` with Decision, Why, What breaks if ignored, Rejected, the field "Principle or rule?" (principle: optional, applied selectively, "What breaks if ignored" names the cost of skipping it; rule: a technical invariant with its cause), and its row in the Entry index. Allocate the next `SLM-D<N>` by scanning every pack document, never from memory.
- The user closes a decision. A choice between alternatives the user has not ruled on is an open question with your Recommendation, tagged `[agent]`, never a decision. Tag a reason `[user]` only when the user stated or confirmed it.
- Work that finishes or starts goes in `slide-motions.roadmap.md` as a phase with its final evidence; a layout change goes in `slide-motions.sourcecode.md`; a change of current truth goes in `slide-motions.introduction.md`.
- Do not delete a decision or a claim that was disproven: relocate it as a closed entry that records what was believed and what disproved it.
- A theme keeps its own pack, `docs/baseline/theme-<name>/` (prefix in capitals), for its decisions, its phases and its evidence: the FCAJ theme is `docs/baseline/theme-fcaj/`. The pack `slide-motions` keeps only the skill-side rule that applies a theme. Why: one pack mixing the skill and every theme made each theme change read the other concerns.
- The `baselinedocs-save` and `baselinedocs-sync-decisions` skills do this work; use them when available.

## Approval and commits

- Improvements found while the skill is in use are proposed to the person first: say what to change, why, and the expected effect. Apply only the items they approve.
- Edit this repository, never the vendor copies under another project's `.agents/skills` or `.claude/skills`. An edit made there is overwritten by the next skills update.
- Do not commit or push without the person's explicit authorization. The `origin` remote is `https://github.com/the-khiem7/slide-motions.git`.
- Do not publish or share the repository before the licence question SLM-Q2 in the pack is answered.
