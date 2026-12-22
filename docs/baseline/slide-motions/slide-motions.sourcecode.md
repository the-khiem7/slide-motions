---
baseline_schema: "3.0"
pack: "slide-motions"
document: "sourcecode"
status: "active"
updated: "2026-12-22"
code_ref: "uncommitted"
---

# slide-motions - Source Layout

## Repository topology

| Path | Role |
|---|---|
| `slide-motions/` (skill folder) | The unit the junction tool links into `agents` and `claude` skill targets |
| `slide-motions/SKILL.md` | Entry: Step 0 (resolve official skills), Step 1 (detect the stage), slide rules, reading table into the official skill folders, hand-off. Frontmatter holds `name` and `description` only |
| `slide-motions/references/` | Own work, one folder per concern, never deeper (SLM-D32) |
| `slide-motions/references/upstream/resolve.md` | Step 0 in full (client, search locations, mode) |
| `slide-motions/references/upstream/install.md` | Install routes per client and scope, asked before running |
| `slide-motions/references/workflow/stages.md` | The stage table as a menu and which file helps next; agreement before a heavy build as a principle; audits as available tools (SLM-D55, SLM-D56) |
| `slide-motions/references/storyline/discover.md` | Intake as things worth knowing, research, story angles with suggested fields, agreeing the direction as a principle |
| `slide-motions/references/storyline/outline-words.md` | Word outline with suggested columns and claim titles as a heuristic, revision rounds, a suggested content file shape (a brought file is accepted as it is), the speaker script path, numbers and sources |
| `slide-motions/references/storyline/outline-visual.md` | Optional design principles, visual and motion outline with suggested columns, motion meanings as one grammar, a skippable low-fidelity storyboard |
| `slide-motions/references/storyline/audience-quiz.md` | Multiple-choice audience quiz: offered once, source principles, format fixed only by the Kahoot import limits, suggested place kept out of git, check and export (SLM-D49) |
| `slide-motions/references/principles/` | Independent optional principle sets (`layout.md`, `pacing.md`), each with the benefit of a point and the case to skip it (SLM-D55, SLM-D56) |
| `slide-motions/references/deck/repo-layout.md` | Default folder layout (mandatory only for the homepage engine), generator, toolchain, `.gitignore`, README as suggestions; protective lines kept (SLM-D52, SLM-D55) |
| `slide-motions/references/deck/live-motion.md` | Stand-in clock playthrough and ambient loops; technical rules kept, the hidden ambient layer a convention |
| `slide-motions/references/deck/click-timing.md` | Runtime facts (what each click seeks, the timeline facts), beats that measure the holds, the timing audit and the click walk as available tools (SLM-D43, SLM-D56) |
| `slide-motions/references/deck/isometric.md` | Isometric scenes: projection, kit API and `theme()`, generators, camera zoom, pitfalls (SLM-D44, SLM-D46) |
| `slide-motions/references/layout/` | `header-title.md`, `alignment-check.md`: optional header placement and title wrap guidance and the layout audit tool docs (SLM-D42, loosened by SLM-D56); the summary board is one paragraph of `principles/layout.md` |
| `slide-motions/references/site/deck-site.md` | The site mode (single deck or homepage), cover thumbnails, the homepage of several decks, the GitHub Pages deploy, `slide/site.json`, install into a deck repository, ways to verify; the two homepage buttons are the engine default |
| `slide-motions/references/site/public-repo-readme.md` | Optional principles and a recipe for a README with WebP screenshots of the slides of a public deck repository (SLM-D58) |
| `slide-motions/theme/` | Brand templates, one folder per template, applied only when named (SLM-D34); the FCAJ template is described in the pack `theme-fcaj` |
| `slide-motions/scripts/` | Own work, copied unchanged into a deck repository's `engine/skill/` (SLM-D31, SLM-D52): homepage set `decks.mjs` (finds decks), `thumbs.mjs` (`npm run thumbs`), `build-site.mjs` (`npm run site`), `pages.yml` (becomes `.github/workflows/pages.yml`); single-deck set `build-pages.mjs` (`npm run site`, deck as the site root) and `pages-single.yml` (SLM-D47); add-on `build-single.mjs` (`npm run single`, the deck as one HTML file, SLM-D54); each headed `slide-motions site v4`, finding the repository root as the nearest folder above it holding `package.json`. Standalone tools, not part of the site engine: `layout-audit.mjs` (SLM-D42), `timing-audit.mjs` and `click-walk.mjs` (SLM-D43). Run from the skill folder, never copied: `quiz-check.mjs`, the audience quiz check and Kahoot spreadsheet export (SLM-D49). A module the generators import: `iso-kit.mjs`, theme-neutral, set through `theme()` (SLM-D46) |
| `AGENTS.md` | Rules for an agent improving the skill: where a change goes, constraints, checks, upstream pairing and update procedure, pack records, approval |
| `README.md`, `LICENSE` | Repo front page, Apache-2.0 text for own work |
| `assets/` | README images: WebP and GIF pairs (light, dark), `banner-social.png` for the GitHub social preview |
| `assets/source/` | HTML sources of those images (`readme.html` with the signature note and render commands, `shared.css`, `shared.js`) and `brand/hyperframes-logo.svg` (SLM-D5); outside the skill folder, so never linked into agent skill stores |
| `docs/baseline/slide-motions/` | This pack |

## Reading flow

The agent loads `SKILL.md`, which sends it first to `references/upstream/resolve.md` (Step 0): identify its client, find `slideshow` and `hyperframes` (skill list, plugin root, standalone stores), and read `references/upstream/install.md` only when they are missing. Step 1 sends it to `references/workflow/stages.md` before any file is written, to settle the stage; that table sends it on to the intake (`storyline/discover.md`), the content file (`storyline/outline-words.md`) and where content and decks go (`deck/repo-layout.md`). It then reads the stock `slideshow` skill and applies the layer in `SKILL.md`. The reading table sends it to one file per need inside the official skill folders found in Step 0. `site/deck-site.md` is read once a deck is built and the person wants its cover, a homepage or a deploy; it sends the agent to the engine files in `scripts/`. `deck/live-motion.md` is read only when the deck should animate while presented; the official `slideshow` skill's `references/standalone-harness.md` only for a deck opened without `present`, with the npm script paths given in the reading table.
