---
baseline_schema: "3.0"
pack: "slide-motions"
document: "roadmap"
status: "active"
updated: "2026-12-22"
code_ref: "uncommitted"
---

# slide-motions - Roadmap

## Status

| Phase | Subject | Depends on | Status |
|---|---|---|---|
| SLM-P1 | Build the wrapper | - | complete |
| SLM-P2 | Install through the junction tool | SLM-P1 | complete |
| SLM-P3 | First commit | SLM-P1 | complete |
| SLM-P4 | Trial in a fresh session, three install scenarios | SLM-P1, SLM-P2 | in progress |
| SLM-P5 | README front page with illustrations | SLM-P1 | complete |
| SLM-P6 | Deck project workflow and lessons from the vLLM deck | SLM-P1 | complete |
| SLM-P7 | GitHub Pages deploy pilot in S4 | SLM-P6 | in progress |
| SLM-P8 | Carry deploy and thumbnail into the skill | SLM-P7 | in progress |
| SLM-P9 | References grouped by concern | SLM-P6, SLM-P8 | complete |
| SLM-P10 | Storyline phases | SLM-P9 | in progress |
| SLM-P11 | FCAJ theme | SLM-P9 | complete |
| SLM-P12 | Benchmark on the VPC Peering and Transit Gateway talk | SLM-P10, SLM-P11 | in progress |
| SLM-P13 | Click timing gates and the isometric reference | SLM-P12 | complete |
| SLM-P14 | Idle-skip playthrough and the theme-neutral isometric kit | SLM-P13 | complete |
| SLM-P15 | Single-deck Pages mode without a homepage | SLM-P8, SLM-P12 | complete |
| SLM-P16 | Vercel config shipped with the site engine | SLM-P15 | complete |
| SLM-P17 | Audience quiz step | SLM-P12 | complete |
| SLM-P18 | Audience quiz folder | SLM-P17 | complete |
| SLM-P19 | Lighter capture engine evaluation | SLM-P12, SLM-P13 | complete |
| SLM-P20 | Deck repository grouped by role | SLM-P12, SLM-P15 | in progress |
| SLM-P21 | Single HTML file export | SLM-P7 | complete |
| SLM-P22 | Restructure to principles | SLM-P10, SLM-P13 | complete |

## Next action

Phase 22 (SLM-P22, restructure to principles) is complete: six local commits, no push; the push waits for the user.

Phase 20 (SLM-P20, deck repository grouped by role): the skill side is done; migrate `cloudmastery` to the layout of SLM-D52 when the user asks, with the two deck-side fixes recorded there, then the gates.

Phases 10 to 12 (SLM-P10 storyline, SLM-P11 FCAJ theme, SLM-P12 benchmark), in that order, approved by the user 2026-12-09:

- Commit each phase locally with `commit-composer-max`, no ticket reference; never push.
- SLM-P12 started 2026-12-09 at the user's request and runs in its own repository and pack (`docs/baseline/vpc-connectivity/` there, prefix VPC), whose roadmap holds the talk's next action. It decides whether the local GSAP copy (FCAJ-D8 in pack `theme-fcaj`) becomes a general build rule. Skill improvements found on the way are proposed to the user and applied only when approved.
- SLM-P12 runs in `C:\.repos\Personal\the-khiem7\cloudmastery` with the flat layout of SLM-D39 and its own pack from `baselinedocs-init`; only what concerns the skill comes back to this pack.
- Proposals from the benchmark awaiting the user: SLM-Q15 (ticker reveal for ambient loops) and SLM-Q16 (iframe screenshot in the live-motion verification), both for `references/deck/live-motion.md`; SLM-Q17 (beat order pitfall) and SLM-Q18 (click walk failures under load) for `references/deck/click-timing.md`; SLM-Q19 (generators write beside themselves) for `references/deck/isometric.md`; SLM-Q20 (title length threshold) for `references/layout/`; SLM-Q21 (running-story openers) for `references/storyline/`; SLM-Q22 (renumber helper).

Phase 7 (SLM-P7, GitHub Pages deploy pilot), in `C:\.repos\Personal\S4`:

- Steps 1 to 6 of SLM-P7 are done in the S4 working tree. The user commits S4 with `commit-composer` and pushes it; the agent does neither. S4's `.github/workflows/pages.yml` changed after the plan (SLM-D27 and SLM-D29 amendments) and the copy in `slide-motions/scripts/` equals it: commit both.
- The user switches Pages to "GitHub Actions" by hand (SLM-D23). After the push, check the workflow run and the live site against the SLM-P7 acceptance and the live part of the SLM-P8 acceptance.
- SLM-P8 files are in this repository's working tree, uncommitted: commit them when the user asks. Earlier commits `81c2a26` to `b3c6d8c` are not pushed.
- Open: SLM-Q2 (licence). The engine stays root-only under a split toolchain (SLM-D40).
- Never use `npx skills add` or `update` for this skill.
- The folder `references/build/` is now `references/deck/` (SLM-D41), committed as `bc2399d` and `f3e42ab`; `origin/main` was at `f3e42ab` after a push at 2026-12-09 22:42 +0700 that the agent did not make. Open: SLM-Q11 (whether the GitHub `origin` is an allowed target under the STYL Git server rule) next to SLM-Q2 (licence). Push nothing until the user rules.

## SLM-P1: Phase 1 - Build the wrapper

- Deliver: `slide-motions/SKILL.md`, `references/live-motion.md`, `references/resolve-upstream.md`, `references/install-upstream.md`, `AGENTS.md`, `README.md`, `LICENSE`.
- Status: complete.
- Evidence: no `../` in `SKILL.md`; every file in `references/` is named in `SKILL.md` and exists; the 15 official paths named in its reading table exist at tag `v0.9.41` (checked with `gh api ... ?ref=v0.9.41`); no en or em dash in own files; description 612 characters. Search paths of Step 0 checked on this machine 2026-11-14: Claude store `$CLAUDE_CONFIG_DIR/skills` (set here to an Orca profile, not `~/.claude`), `~/.agents/skills`, `~/.gemini/config/skills`; plugin root is `installPath` in `installed_plugins.json`. `~/.bob/skills` and `~/.cursor/plugins/local` are absent here and rest on the upstream docs. FireHydra vendor copies of `slideshow` equal the committed `v0.9.41`.
- Acceptance: the checks above pass.
- Decisions: SLM-D1 to SLM-D4.

## SLM-P2: Phase 2 - Install through the junction tool

- Deliver: two junctions, `slide-motions` under the `agents` and `claude` skill targets.
- Status: complete.
- Acceptance: `(Get-Item <target>\slide-motions).LinkType` is `Junction` for both; a second Scan shows `slide-motions` as OK.
- Evidence: 2026-11-15, `~/.claude/skills/slide-motions`, `~/.agents/skills/slide-motions` and the Orca profile store `skills/slide-motions` are all `Junction` to `C:\.repos\Skills\slide-motions\slide-motions`. Who ran Apply and the second Scan were not observed.

## SLM-P3: Phase 3 - First commit

- Deliver: one commit of the repo, message by `commit-composer-max`.
- Status: complete, observed 2026-11-15 (SLM-D30): nine commits `bbca5f3` to `b597984` dated 2026-11-14, pushed to the public `origin` `the-khiem7/slide-motions`. Who committed and pushed was not observed.
- Acceptance: `git log` shows the commit and the working tree is clean.
- Open: SLM-Q2 (licence status), now that the repository is public.

## SLM-P4: Phase 4 - Trial in a fresh session

- Deliver: evidence that `/slide-motions` is listed in a new session and that a deck request follows Step 0 of `SKILL.md`, in three scenarios: official skills installed as a plugin, installed standalone, and not installed (the agent names its client, asks consent and scope, proposes the right command).
- Status: in progress.
- Acceptance: the skill appears in the skill list; in each scenario Step 0 reaches `slideshow/SKILL.md` or the install prompt; one deck passes `check --json` and `present`, and reads `references/live-motion.md` when motion is asked for. The scenario with nothing installed can be tried on this machine: no `hyperframes` or `slideshow` skill is in `~/.claude/skills`, `~/.agents/skills`, `~/.gemini/config/skills` or the plugin list.
- Evidence: 2026-11-14 and 2026-11-15 in Claude Code, repository `C:\.repos\Personal\S4`: `/slide-motions` was listed and invoked with nothing installed; the plugin route was refused by policy (SLM-D11), the standalone project route installed the skills, and the 23-slide vLLM deck passed `check --json` (ok, warnings per SLM-D17), `snapshot` of every hold, `present`, and a live playthrough and ambient check (SLM-D19).
- Not run: the plugin scenario and the standalone global scenario.

## SLM-P5: Phase 5 - README front page with illustrations

- Deliver: `README.md` rewritten as a pitch page; `assets/` with the banner and the "What it does" figure as GIF plus WebP, the "How it works" figure, five section icons and four navigation buttons, each in light and dark; `assets/banner-social.png` and `-dark.png` for the GitHub social preview; sources in `assets/source/` (`readme.html`, `shared.css`, `shared.js`, `brand/hyperframes-logo.svg`). Built with `frontdoor-readme` and `frontdoor-illustrate`; directions board in `.frontdoor/readme/` (git-ignored), round 1, directions 1 and 2 mixed.
- Status: complete.
- Evidence: after the SlideMotions rebrand (SLM-D8, SLM-D9), `render.py` 2026-11-14 wrote 26 images, the only WARN being the accepted social-card text-block warning (SLM-D10); fonts loaded Outfit, Inter, Fraunces, IBM Plex Mono; largest WebP 87 KB, social PNG 79 KB. `animate.py` wrote `banner.gif` 0.40 MB and `fig-motion.gif` 0.22 MB per theme, 90 frames at 10/s, 256 colours; frames checked by eye. Logo choice on the board, round 2. Every image path and anchor in `README.md` resolves; no en or em dash.
- Not observed: the README on github.com in light and dark, on a phone, and a `<picture>` inside a heading; `npx skills add the-khiem7/slide-motions` was not run (no remote). The social preview is uploaded by hand in the repository Settings.
- Decisions: SLM-D5 to SLM-D10.

## SLM-P6: Phase 6 - Deck project workflow and lessons from the vLLM deck

- Deliver: `references/project-workflow.md` (stage, intake, content file, layout, generator, toolchain, `.gitignore`, README); `SKILL.md` Step 1, a reading-table row, the main-line rule, the SVG defs rule and the `composition_file_too_large` note; the Verify wait condition in `references/live-motion.md`; README feature list and layout table.
- Status: complete.
- Evidence: the rules come from the vLLM deck built in `C:\.repos\Personal\S4` on 2026-11-14 and 2026-11-15: main-line slide 7b, per-slide defs ids, `domcontentloaded` verification, the `deck/` to `slide/vllm/restaurant/` migration with a root `package.json` (`check` ok from the root, snapshots of slides 7 and 7b reviewed). The `AGENTS.md` checks were run after the edit.
- Not run: the toolchain split before another slide engine (SLM-D16), a rebuild into `<variant>-r2`, and a fresh session reading Step 1.
- Decisions: SLM-D12 to SLM-D22.

## SLM-P7: Phase 7 - GitHub Pages deploy pilot in S4

- Scope: repository `C:\.repos\Personal\S4` (`the-khiem7/vllm-highlevel-understanding`, public, Pages not enabled on 2026-11-15); site URL `https://the-khiem7.github.io/vllm-highlevel-understanding/`.
- Deliver, in order:
  1. `scripts/thumbs.mjs` and `npm run thumbs`: slide 1 at its end minus 0.5 s to `slide/<topic>/<variant>/thumbnail/cover.webp`, `sharp` as devDependency (SLM-D26).
  2. `scripts/build-site.mjs` and `npm run site`: shell captured from `present --no-open`, paths made relative, `_site/<topic>/<variant>/` with `composition/` and the thumbnail, `_site/hf/` (player, slideshow, homepage fonts); `_site/` in `.gitignore` (SLM-D24).
  3. Homepage `_site/index.html` with cards by topic (SLM-D25).
  4. `.github/workflows/pages.yml` (SLM-D27, SLM-D29).
  5. README: thumbnail column linking to the live decks, site URL, a Deploy section.
  6. Local test: `_site` served under `/vllm-highlevel-understanding/`; puppeteer opens a deck and its Audience tab, checks the audience follows navigation, fonts load.
  7. The user enables Pages; push on the user's authorization; check the live site.
- Status: in progress; steps 1 to 6 done in the S4 working tree, uncommitted; step 7 waits for the user.
- Evidence, 2026-11-15 in S4: `npm run thumbs` wrote `cover.webp` for restaurant (7.5 s, 15 KB) and llmhotel48 (9.5 s, 30 KB) in 24 s; `sharp` `^0.35.5`, deduplicated with the copy `hyperframes` already pulls in. `npm run site` built `_site/` (2.5 MB, 2 decks, 1 not built) in 1.6 s with the rewrite counts 1, 1 and 5. Local test, `_site` served under `/vllm-highlevel-understanding/` and driven by `puppeteer-core` with Chrome: homepage 3 cards, both thumbnails, Be Vietnam Pro 400, 600 and 800 loaded, no horizontal scroll at 390 px; the restaurant deck at 1/23, three ArrowRight moved it and its `?mode=audience` tab to slide 4; P opened one more audience tab and turned the deck tab into the presenter view with notes; no page or console error; the only 404s are the four optional `composition/sfx/*.mp3` clips the shell requests. Re-running both `build.mjs` left `slide/` unchanged; `hyperframes lint` exits 0 on both decks; the workflow parses as YAML (PyYAML). Not run: `actionlint` (blocked by a local hook), the workflow on GitHub, the live site.
- Refactor to the shared engine (SLM-D31), 2026-11-15: S4 values moved to `slide/site.json`; `npm run site` and the local test give the same result as above; without `slide/site.json` the build falls back to the repository name, English labels, system font and the neutral theme. `titleHighlight` keeps the gradient on the word "S4" alone, as before; local test rerun with the same result.
- Workflow changes after the refactor, 2026-11-15 (amendments to SLM-D27 and SLM-D29): the rebuild loop skips a deck with no `src/build.mjs` (observed: the old loop exits 1 under `bash -e`, the guarded one exits 0), and `configure-pages` is dropped. The workflow still parses as YAML (PyYAML); the run on GitHub is not observed.
- Acceptance: the live homepage lists both decks with thumbnails; "Open deck" presents with Present and notes; "Audience" follows the deck tab in the same browser; the workflow passes on `main`.
- Decisions: SLM-D23 to SLM-D29.

## SLM-P8: Phase 8 - Carry deploy and thumbnail into the skill

- Deliver: the engine files from S4 in `slide-motions/scripts/` with the `slide/site.json` contract (SLM-D31) and a layout row in `AGENTS.md`; a reference for the site build (shell capture, pathname rule, same-browser sync limit, setup of `site.json` from `deck.css`); `references/project-workflow.md` gains the thumbnail step after each build and a Deploy stage; README feature list; `AGENTS.md` layout rule checked before any new template folder.
- Status: in progress. Delivered 2026-11-15, uncommitted: `slide-motions/scripts/` (`decks.mjs`, `thumbs.mjs`, `build-site.mjs`, `pages.yml`, header `slide-motions site v1`), `references/deck-site.md`, a `SKILL.md` description, Step 1 sentence and reading-table row, `project-workflow.md` (Publish stage, thumbnail and `site.json` paths, `_site/` in `.gitignore`, cover gallery in the README), `README.md` bullets and layout rows, and `AGENTS.md` (layout row, engine check, update step, remote line corrected).
- Evidence: the four engine files are byte-identical to S4's (`cmp`). Installed by the steps of `deck-site.md` into a fresh scratch repository (no `slide/site.json`, no `src/build.mjs`, `origin` `https://github.com/someone/demo-decks.git`, `node_modules` junctioned to S4's): `npm run site` built it with title `demo-decks`, `lang` en, a not-built card linking `blob/main/content/demo/other.md`, and `npm run thumbs` wrote a 15 KB `cover.webp`; the scratch repository and the junction were removed and S4's `node_modules` checked intact. `AGENTS.md` checks: no `../` in `SKILL.md`, every named reference present and every reference named, 15 official paths ok at `v0.9.41`, no en or em dash, description 869 characters. Lesson for the verification text: cover images use `loading="lazy"`; right after `load` they read `complete` false and width 0, and 960 after 1.5 s.
- Acceptance: the live site of SLM-P7 builds from the files in `slide-motions/scripts/`; a fresh session installs them from `deck-site.md`.
- Not run: the workflow on GitHub, the live site, a fresh session reading `deck-site.md`, an engine run in a repository other than S4 with a real `site.json` of another look, the split toolchain (SLM-D40).

## SLM-P9: Phase 9 - References grouped by concern

- Deliver: `slide-motions/references/` regrouped into `upstream/` (`resolve.md`, `install.md`), `workflow/stages.md`, `storyline/` (`discover.md`, `outline-words.md`), `build/` (`repo-layout.md`, `live-motion.md`) and `site/deck-site.md` by `git mv`; `project-workflow.md` split verbatim into the stage table, the intake, the content file and the layout; `SKILL.md` Step 0, Step 1 and the reading table; `AGENTS.md` "Reference layout", paths and a recursive reference check; `README.md` layout rows.
- Status: complete, uncommitted.
- Evidence, 2026-12-09: no `../` in `SKILL.md`; the reference paths named in `SKILL.md` equal the files found under `references/` in every subfolder; no en or em dash in `AGENTS.md`, `README.md` or the skill folder; description 869 characters; the 15 official paths of the reading table exist at `v0.9.41` (`gh api`); no old file name left in `AGENTS.md`, `README.md` or the skill folder. No rule text changed, so no deck was rebuilt.
- Decisions: SLM-D32.

## SLM-P10: Phase 10 - Storyline phases

- Deliver: `references/storyline/discover.md` (intake, research, two or three story angles), `outline-words.md` (assertion titles, numbered revision rounds, content file), `outline-visual.md` (visual type, metaphor, motion beats, storyboard snapshots); `workflow/stages.md` Brainstorm row; `SKILL.md` reading rows.
- Status: in progress; files delivered 2026-12-09, the run in SLM-P12 pending.
- Evidence, 2026-12-09: the official `slideshow` `SKILL.md` at `v0.9.41` says nothing on content, outline or storyboard, so nothing restates upstream. `SKILL.md` Step 1, the description (983 characters) and three reading rows; `workflow/stages.md` Brainstorm, Review and Deck edit rows route through the phases; `README.md` feature line and layout row. `AGENTS.md` checks: no `../`; named references equal the files in every subfolder; every `references/<concern>/<file>.md` cited inside a reference exists; no en or em dash.
- Not run: the phases on a real talk (SLM-P12); the storyboard snapshot and contact sheet commands.
- Acceptance: the `AGENTS.md` checks pass; the phases are run for real in SLM-P12.
- Decisions: SLM-D33.

## SLM-P11: Phase 11 - FCAJ theme

- Deliver: the skill side of the theme: `AGENTS.md` "Theme layout", a "Where an improvement goes" row and two checks; `SKILL.md` "Themes (only when named)", two reading rows and the description (1014 characters); `README.md` feature line and layout row. The theme itself, its evidence and its decisions live in the pack `theme-fcaj` (FCAJ-P1 and FCAJ-D1 to FCAJ-D10).
- Status: complete, uncommitted.
- Evidence, 2026-12-09: no `../` in `SKILL.md`; the reference and theme paths named in `SKILL.md` equal the files found under `references/` and `theme/`; no en or em dash in the changed files; description 1014 characters; the demo deck of FCAJ-P1 passes `check --json`.
- Decisions: SLM-D34. SLM-D35, SLM-D36 and SLM-D37 (backgrounds, closing QR, brand assets) and SLM-Q6, SLM-Q7, SLM-Q8, SLM-Q9 and SLM-Q10 (raster size, aurora backgrounds, font, page number, GSAP copy) moved to the pack `theme-fcaj` as FCAJ-D1 to FCAJ-D8.

## SLM-P15: Phase 15 - Single-deck Pages mode without a homepage

- Deliver: SLM-D47 (`references/site/deck-site.md` "Pick the mode first" and "Single deck mode", `scripts/build-pages.mjs`, `scripts/pages-single.yml`, the `\u002f` rewrite fix and the v2 header in the four homepage engine files, a rule in `references/deck/repo-layout.md`, the Publish row of `references/workflow/stages.md`, `SKILL.md` Step 1, the reading row and the description, `README.md`, `AGENTS.md`).
- Status: complete 2026-12-10 for the files; uncommitted.
- Evidence: `npm run site` with the shipped `build-pages.mjs` in the VPC Peering deck repository wrote `_site` (2.4 MB), served under a sub-path and driven in a browser as recorded in SLM-D47; `cmp` identical; no `../` in `SKILL.md`; every reference named in `SKILL.md` exists and the reverse; no en or em dash in the changed files; description 1019 characters.
- Not verified: the Pages workflow on GitHub (the deck repository pushed its own copy, no run seen at the time), `build-site.mjs` and `thumbs.mjs` after the header change.

## SLM-P16: Phase 16 - Vercel config shipped with the site engine

- Deliver: SLM-D48 (`scripts/vercel.json`, "Vercel (optional second host)" in `references/site/deck-site.md`, the v3 header in the six engine files, rows in `README.md` and `AGENTS.md`).
- Status: complete 2026-12-10 for the files; uncommitted.
- Evidence: `vercel.json`, `engines.node` and `.gitignore` applied in the VPC Peering deck repository; `npm run site` wrote `_site/`; the JSON parses.
- Not verified: an import and build on Vercel; `build-site.mjs` and `thumbs.mjs` after the header change.

## SLM-P22: Phase 22 - Restructure to principles

- Deliver: six steps, one local commit each, approved by the user 2026-12-22 on the flexibility audit. Step 1 `AGENTS.md` stance and the pack decisions SLM-D55 to SLM-D57 (docs only). Step 2 `SKILL.md`: router, "Runtime facts" with their causes and one stance line. Step 3 `references/principles/` with independent principle sets, `layout/keynote-summary.md` removed into one optional paragraph, the layout and storyline references reduced to principles. Step 4 `workflow/stages.md` and the storyline references as a menu of phases. Step 5 the scripts: audits advisory except timing `midair`, `cut`, `stale` and the Kahoot import limits, selectors and numbers left as the FCAJ defaults (no flags added). Step 6 the `deck/` and `site/` references, the README line and the final checks.
- Status: complete 2026-12-22 (steps 1 to 6, one local commit each: ca008f8, 23cdbcf, f2e0f16, c9dcf1a, c8e65de and the step 6 commit that follows c8e65de, subject "soften repo layout, site and live-motion wording and close the principles phase"); step 1 recorded 2026-12-22, step 2 done 2026-12-22 (`SKILL.md` only: "Runtime facts (what changes from a video project)" with causes, one stance line, storyline phases as a menu, the "Slide layout (every deck)" section removed, the layout rows of the reading table marked optional, L98, hotspot, 40 px, catalog search, `check --json` and component-control wording softened), step 3 done 2026-12-22 (`references/principles/layout.md` and `pacing.md` added; `layout/header-title.md` and `alignment-check.md` reduced to optional guidance with starting values; `layout/keynote-summary.md` removed into one paragraph of `principles/layout.md`; `deck/click-timing.md` split into runtime facts, beats and available tools; `deck/isometric.md` softened as audit B lists; the reading table of `SKILL.md` repointed), step 5 done 2026-12-22 (scripts only: `layout-audit.mjs` prints a notice when no `fcaj-*` class is found and skips the title, head-gap and foot checks then, FCAJ output unchanged; `timing-audit.mjs` fails only on `midair`, `cut`, `stale`; `click-walk.mjs` reports a late rest as `SLOW`, `--strict` fails on it; `quiz-check.mjs` reports key and spread as `WARN`), step 4 done 2026-12-22 (`workflow/stages.md` as a menu with the agreement-before-build principle and the audits as available tools, `storyline/discover.md`, `outline-words.md`, `outline-visual.md` and `audience-quiz.md` softened to suggested tables, principles and tips; the "Design principles (optional)" block, the speaker script path and the never-commit-a-script rule, never-invent-a-number, the Kahoot import limits and the quiz-out-of-git reason kept; the rule that a slide over about two minutes has a beat or ambient motion removed; the AGENTS.md check list gained the theme-linked paths check), step 6 done 2026-12-22 (`deck/repo-layout.md` as a default layout to adapt, mandatory only for the homepage engine, no `.claude/skills` commit default, `.gitignore` and README parts suggested, the second `package.json` split and the ten-slide generator as advice, the protective lines kept; `site/deck-site.md` states the two homepage buttons as the engine default and its verify lists as ways to verify; `deck/live-motion.md` makes the hidden `.amb` layer a convention and the still text slides a candidate wording; the pack closes the phase). Open inconsistency until step 5 (closed by step 5): `click-timing.md` is written for the post-step-5 behaviour (only `midair`, `cut` and `stale` fail, the click walk budget is a starting value), while `scripts/timing-audit.mjs` still fails on `empty` and `fade` and `scripts/click-walk.mjs` still fails on its fixed budget; step 5 brings the scripts to the document. `quiz-check.mjs` still fails on the answer spread, which `audience-quiz.md` now calls a tip, until step 5.
- Evidence: step 6 checks as observed: no `../` in `SKILL.md`; every `references/` and `theme/` file is named in `SKILL.md` and every named file exists; no en or em dash in the changed files; description line 1014 characters; `git rev-parse` of `slide-motions/theme`, `theme/fcaj`, `theme/neutral` and `docs/baseline/theme-fcaj` equals `.orchestrator/theme-baseline.txt` lines 2 to 5 and `git diff --stat 95b206b..HEAD -- slide-motions/theme docs/baseline/theme-fcaj` is empty (themes untouched since the start of the run); the four paths themes link exist. Run-wide: not run, a deck build, `check --json`, `snapshot` and `present` beyond the step 5 trials on `post-quantum-tls`, the homepage and single-deck engine in a deck repository (no engine file changed), the official-path check with `gh api` against the paired tag, and the quiz import into Kahoot. Step 5 as observed on `post-quantum-tls` (FCAJ classes, 52 slides, read-only, run on a temp copy): `layout-audit.mjs` old and new stdout identical (106 lines, same SHA-256), exit 0; on a copy with `fcaj-` renamed the new script prints the one notice line and runs the alignment checks; `timing-audit.mjs` old and new output identical, exit 0 (this deck has no `empty` or `fade` finding, so the changed exit is by reading only); `quiz-check.mjs` on small files: a spread-only and a key-only problem exit 1 before and 0 with `WARN` and the xlsx written after, a count problem exits 1 both times with no xlsx; `click-walk.mjs` ran on `present`: a rest of 3.20 s against the 3 s budget is now a `SLOW` line, and the 3 failures it reported are in the walk's "again after Prev" tail, logic untouched (old script not re-run for comparison); `node --check` clean. Step 4 checks as observed: no `../` in `SKILL.md`; every `references/` and `theme/` file is named in `SKILL.md` and every named file exists; no en or em dash in the changed files; theme hashes equal the baseline; the paths themes link exist; not run: a deck build, `check --json`, `snapshot`, `present` and the quiz import (documentation change only, scripts untouched). Step 3 checks as observed: no `../` in `SKILL.md`; every `references/` and `theme/` file is named in `SKILL.md` and every named file exists; no en or em dash in the changed files; description line 1014 characters; theme hashes equal the baseline; the four paths themes link (`layout/header-title.md`, `deck/live-motion.md`, `deck/isometric.md`, `storyline/outline-visual.md`) exist; not run: a deck build, `check --json`, `snapshot` and `present` (documentation change only, scripts untouched). Step 2 checks as observed: no `../` in `SKILL.md`; every `references/` and `theme/` file is named in `SKILL.md` and every named file exists; no en or em dash; description line 1013 characters; theme hashes equal the baseline; not run: a deck build, `check --json`, `snapshot` and `present` (wording change only, no behaviour change); each step reports its `AGENTS.md` checks and the theme hashes in its own commit.
- Constraint: `theme/` and `docs/baseline/theme-fcaj/` stay byte-identical (SLM-D57); a general file a theme names keeps its path.
- Decisions: SLM-D55, SLM-D56, SLM-D57; supersedes in part SLM-D33, SLM-D42, SLM-D43.

## SLM-P21: Phase 21 - Single HTML file export

- Deliver: SLM-D54 (`scripts/build-single.mjs`, section "Single HTML file export" in `references/site/deck-site.md`, the router row in `SKILL.md`, the engine row and a check in `AGENTS.md`).
- Status: complete 2026-12-14, uncommitted.
- Evidence: in SLM-D54. Checks of `AGENTS.md`: no `../` in `SKILL.md`; no new reference file, so the reference and theme naming checks are unchanged.
- Not verified: see "Not run" in SLM-D54.

## SLM-P20: Phase 20 - Deck repository grouped by role

- Deliver: SLM-D52 (the Layout, Generator and `.gitignore` sections of `references/deck/repo-layout.md`; `engine/skill/` paths in `references/site/deck-site.md`, `references/deck/click-timing.md`, `references/deck/isometric.md`, `theme/fcaj/isometric.md`; the speaker script path for several decks in `references/storyline/outline-words.md`; the root search and the v4 header in the six engine files, `engine/**` in both workflows, usage lines in the audit scripts and the kit; `AGENTS.md` and `README.md`).
- Status: skill side complete 2026-12-12, uncommitted; the `cloudmastery` migration comes after, on the user's order (skill first).
- Evidence: results in SLM-D52, run on a clone; checks of `AGENTS.md`: no `../` in `SKILL.md`; every reference and theme file named in `SKILL.md` and every named file present; no en or em dash in the changed files; description line 1021 characters; `node --check` on the four engine scripts.
- Not verified: the homepage set in a repository of several decks; the workflows on GitHub. SLM-P19 compares capture engines on `cloudmastery` worktrees cut before this layout: its scripts sit in `scripts/`, not `engine/skill/`.

## SLM-P23: Phase 23 - README with screenshots for a public deck repository

- Scope: SLM-D58. Added eferences/site/public-repo-readme.md, one row in the SKILL.md reading table, a pointer in deck-site.md and in the Publish row of stages.md.
- Evidence: recipe tried on a temp copy of a 52-slide deck (52 PNG 8.3 MB in about 86 s, 52 WebP 2.5 MB in about 9 s, hyperframes 0.10.58), copy deleted; the deck repository was not changed. Not run: extra holds, the README preview, a Vercel deploy.

## SLM-P19: Phase 19 - Lighter capture engine evaluation

- Goal: find a browser engine lighter in RAM than full Chrome that still captures pixels, so `hyperframes snapshot`, `npm run thumbs` and the audits (`layout-audit.mjs`, `timing-audit.mjs`, `click-walk.mjs`) keep working; asked by the user 2026-12-12 after the workstation ran low on memory. Lightpanda is out: it has no rendering pipeline, so it cannot screenshot.
- Current engine, observed 2026-12-12 in `cloudmastery` (HyperFrames CLI 0.10.17): HyperFrames drives Chrome through `puppeteer-core`; it takes the browser from `HYPERFRAMES_BROWSER_PATH`, `PRODUCER_HEADLESS_SHELL_PATH` or `PUPPETEER_EXECUTABLE_PATH`, then its own managed `chrome-headless-shell`, then the system Chrome; `npx hyperframes browser path` prints the system `chrome.exe`. The skill's audit scripts launch `puppeteer-core` with `headless: "new"` on `--chrome`, `CHROME_PATH`, Chrome, then Edge.
- Consequence: `chrome-headless-shell` can replace Chrome for HyperFrames and for the skill scripts through one environment variable. Obscura and Servo cannot replace it for HyperFrames, which launches the executable with Chrome arguments; they could serve only the skill's own scripts, so a deck would run both engines [agent].
- Worktrees (Orca, `--no-parent`, from `cloudmastery` `main` at `7893a59`), one per engine, each needing its own `npm ci`:

| Engine | Worktree | Branch |
|---|---|---|
| chrome-headless-shell, plus the Chrome baseline | `C:/Users/STYLVN/orca/workspaces/cloudmastery/engine-headless-shell` | `the-khiem7/engine-headless-shell` |
| Obscura | `C:/Users/STYLVN/orca/workspaces/cloudmastery/engine-obscura` | `the-khiem7/engine-obscura` |
| Servo | `C:/Users/STYLVN/orca/workspaces/cloudmastery/engine-servo` | `the-khiem7/engine-servo` |

- Steps, each measured on the same holds of the benchmark deck (peak RAM of every browser process, wall time, one PNG per hold, the audit output):

| Step | Work | Status |
|---|---|---|
| 19.1 | Baseline: full Chrome as used today, in `engine-headless-shell` | complete 2026-12-12: Chrome 158, 124 holds captured, peak 808 MB, 98 s; `check` ok (4 warnings), layout audit 87 align findings, timing audit none, click walk 0 failures (`--budget 5`) |
| 19.2 | `chrome-headless-shell`, installed per user (`npx @puppeteer/browsers install chrome-headless-shell@stable`), set through `HYPERFRAMES_BROWSER_PATH` and `--chrome`; HyperFrames `snapshot` and the three audits | complete 2026-12-12: 159.0.8154.59 under `%LOCALAPPDATA%\chrome-headless-shell`, `headless: "new"` works on it; capture peak 556 MB (-31%), 108 s; layout audit 631 against 879 MB and 23 against 52 s; `check`, timing audit, click walk and `snapshot` within 5-7% of Chrome; same findings in every audit; PNGs not byte-equal (anti-aliasing and gradient dither: median 0.09% of pixels above delta 16, worst hold s22-h02 1.87%), `snapshot` frames 5 of 5 identical. Results in the worktree's `engine-eval/RESULTS.md` |
| 19.3 | Obscura: build or install on Windows, CDP bound to `127.0.0.1` only (its CDP server has no authentication), `puppeteer.connect`; screenshots and the audits | complete 2026-12-12, fails the need: prebuilt Windows v0.2.9 (SHA256 checked, 217 MB, no build); capture peak 138 MB, 106.9 s, 0 errors, but 123 of 124 PNGs blank white and the first shows text with no background or SVG (mean pixel difference 97%, none identical); through a `puppeteer.connect` wrapper the layout audit finds 0 align findings against 87 and the timing audit crashes reading `getChildren`; the scripts cannot launch it as `--chrome` (unexpected argument `--allow-pre-commit-input`); root cause of the blank render not investigated |
| 19.4 | Servo: headless `--screenshot` and WebDriver; screenshots, and whether the audits can be ported off CDP | complete 2026-12-12, fails the need: prebuilt Windows `servoshell` 0.9.0 (SHA256 checked, 104 MB zip, 277 MB unpacked); WebDriver dropped because `--webdriver=<port>` binds `0.0.0.0` with no authentication and takes no address, and its first start raised a Windows Firewall admin prompt the user declined (never run again); `--headless -o` one process per hold from a `127.0.0.1` server: 6 of 124 holds captured, every seek from 9.0 s hangs past 60 s, peak 608 MB for one hold, 16-35 s per hold on a busy host; the 6 PNGs differ from Chrome by 35-58% of pixels (wrong GSAP state, regular instead of bold title font); the layout audit callback injected in-page returns 0 findings on s02 against Chrome 3, 40-100 s per slide; timing audit and click walk not tried (need CDP); hang cause not isolated |
| 19.5 | Compare: RAM, time, pixel difference to the baseline per hold, audit findings equal or not; a recommendation asked as an open question | complete 2026-12-12: table below; the user adopted `chrome-headless-shell` (SLM-D53) |
| 19.6 | Adopt: `chrome-headless-shell` first in the three audit scripts, `HYPERFRAMES_BROWSER_PATH` at user scope, the order in `references/layout/alignment-check.md`; the three engine worktrees removed | complete 2026-12-12: evidence in SLM-D53; worktrees and their branches removed, the measurements live only in this phase |

| Engine | Peak RAM | Capture time (124 holds) | Valid PNGs | Pixel difference to Chrome | Audits | Replaces Chrome for HyperFrames |
|---|---|---|---|---|---|---|
| Chrome 158 (baseline) | 808 MB | 98 s | 124 | - | layout 87, timing none, click walk 0 failures | - |
| `chrome-headless-shell` 159 | 556 MB (-31%) | 108 s | 124 | median 0.09% above delta 16, worst 1.87% | same findings; layout audit 631 against 879 MB | yes, one environment variable |
| Obscura 0.2.9 | 138 MB | 107 s | 1 (123 blank) | mean 97% | layout 0 against 87; timing audit crashes | no |
| Servo 0.9.0 | 608 MB (one hold) | not completed, 16-35 s per hold | 6 | 35-58% | layout 0 against 3 on s02; timing and click walk not portable off CDP | no |

- Acceptance: every engine has a row in the 19.5 table, or a recorded reason it could not run on this machine. Met 2026-12-12.
- Changed after the decision: `layout-audit.mjs`, `timing-audit.mjs`, `click-walk.mjs`, `references/layout/alignment-check.md`.

## SLM-P18: Phase 18 - Audience quiz folder

- Deliver: SLM-D51 (Where it lives and the command in `references/storyline/audience-quiz.md`, the Layout row and the `.gitignore` row in `references/deck/repo-layout.md`).
- Status: complete 2026-12-12 for the files; uncommitted.
- Evidence: results in SLM-D51; no en or em dash in the changed files.
- Not verified: a deck of the topic layout with `content/<topic>/quiz/`.

## SLM-P17: Phase 17 - Audience quiz step

- Deliver: SLM-D49 (`references/storyline/audience-quiz.md`, `scripts/quiz-check.mjs`, the Quiz row and the hand-off line in `references/workflow/stages.md`, the `.gitignore` row in `references/deck/repo-layout.md`, the reading row and the description in `SKILL.md`, a row in `AGENTS.md`).
- Status: complete 2026-12-12; approved by the user (answers on placement, trigger, check script, `.gitignore`, spreadsheet export, commit).
- Evidence: results in SLM-D49; checks of `AGENTS.md`: no `../` in `SKILL.md`; every reference named in `SKILL.md` and every named file present; no en or em dash in the changed files; description line 1021 characters with its key.
- Not verified: an import into Kahoot.

## SLM-P14: Phase 14 - Idle-skip playthrough and the theme-neutral isometric kit

- Deliver: SLM-D45 (`motionWindow()`, `ENTRY_SPEED` and `STEP_SPEED` in the `follow()` of `references/deck/live-motion.md`, the playthrough line of `references/deck/click-timing.md`); SLM-D46 (`scripts/iso-kit.mjs` with `theme()`, the kit row and the rule in `references/deck/isometric.md`, the FCAJ object and the kept-bleed footer row in `theme/fcaj/isometric.md`, the kit named in `SKILL.md` and a row in `AGENTS.md`).
- Status: complete 2026-12-10; approved by the user (answers on the idle-skip fold and the theme-neutral kit).
- Evidence: the benchmark deck's ten generators, run with the shipped kit and the FCAJ object, wrote every scene file byte-identical to the committed output; the deck then took the kit unchanged (`cmp` against this copy). The idle-skip `follow()` is the one the benchmark deck runs, measured there in SLM-D45.
- Not verified: a deck on another theme with the neutral defaults; the `follow()` text here run as written (the deck's copy is the same logic inside its assembler).

## SLM-P13: Phase 13 - Click timing gates and the isometric reference

- Deliver: SLM-D43 (`references/deck/click-timing.md`, `scripts/timing-audit.mjs`, `scripts/click-walk.mjs`, the rules in `SKILL.md`, `workflow/stages.md` and `deck/repo-layout.md`, the edge-seek fix in `deck/live-motion.md`, a row in `AGENTS.md`); SLM-D44 (`references/deck/isometric.md`, `theme/fcaj/isometric.md`, written by a Sonnet worker from the benchmark deck and reviewed by the orchestrator).
- Status: complete 2026-12-10; approved by the user (click timing analysis answers: beats, gate, beat method, click walk; isometric placement).
- Evidence: the scripts were tried on the benchmark deck first and copied byte-identical (`cmp`); results there in SLM-D43. Checks of `AGENTS.md`: no `../` in `SKILL.md`; every reference and theme file named in `SKILL.md` and every named file present; no en or em dash; description 1014 characters.
- Not verified: the click walk in plugin mode (it needs `--url` there), a deck on another theme (its chrome selectors in the timing audit's skip list).

## SLM-P12: Phase 12 - Benchmark on the VPC Peering and Transit Gateway talk

- Scope: the user's section at FCAJ x FPT University Cloud Mastery, event day "CloudOps - Enterprise In Action", audience bootcamp students learning AWS; tech stack VPC Peering and Transit Gateway; the section title comes out of the discover phase. Repository `C:\.repos\Personal\the-khiem7\cloudmastery`, new git repository, no remote.
- Deliver: the deck built through SLM-P10 with the FCAJ theme; a topic pack there.
- Status: in progress. Discover done (three angles merged by the user, title "VPC Peering & Transit Gateway: Connecting the Sky"); word outline accepted in round 1 (29 slides); visual outline, storyboard and build done 2026-12-09 by an orchestrator with Sonnet subagents (deck `check --json` clean, 29 slides snapshotted, `present` serves every asset); presenter feedback, speaker script and live check pending. `references/deck/live-motion.md` is readable after the rename (SLM-D41), so the live-motion method can now be applied to the deck; not applied yet.
- Observations from the build, 2026-12-09, for the skill (none applied): the whole folder `references/build/` was unreadable here (`live-motion.md` and `repo-layout.md` denied by a managed policy on `*/build` paths; the folder was then renamed `deck/`, SLM-D41), so the deck has seek-only motion and its own fragment assembler instead of the skill's generator; the official `slideshow` at 0.10.17 still lacks the root clock and the runtime rule and ships `dist/hyperframe.runtime.iife.js`, so those `SKILL.md` rules hold; the slideshow component enters a slide with fragments by seeking to its first fragment, so the first fragment must be the slide's opening rest state, which `SKILL.md` does not say; one icon file in several `<img>` tags makes `check` warn `duplicate_media_discovery_risk`; GSAP overwrites an SVG group's `transform` attribute when the group is tweened (drawn at 0,0); a second `fromTo` on the same property needs `immediateRender: false`; the FCAJ page number fails contrast on the bloom and aurora backgrounds; the official VPC group icon is purple while the deck drew green VPC borders.
- Observations so far, for the skill: Step 0 of `SKILL.md` was skipped at first because `workflow/stages.md` sent the agent straight to discover; no official HyperFrames skill was installed on this machine, and the user chose a project-scoped install, which also wrote `skills-lock.json` at the repository root; the installed official skills are for CLI 0.10.17, newer than the paired v0.9.41, and their header says every `npx hyperframes` runs through `plugin-cli.mjs` even in a standalone install, unlike `SKILL.md`; `storyline/discover.md` asks nothing about visual register, so the first angles carried one everyday metaphor through a technical talk and the user redirected them to AWS architecture diagrams with official icons, an isometric hardware illustration and Apple-keynote-style recap tiles; `outline-words.md` has no exemption for the cover, recaps and closing from the claim-title rule; the permission settings deny reading `references/build/repo-layout.md`. None of these is applied to the skill yet.
- Presenter review, 2026-12-10: the user reviewed the built deck; the deck got live playthrough with faster fragment steps, isometric scenes with a camera zoom-in, keynote recap boards and the header and title rules (pack `vpc-connectivity` there, phase 6). Applied to the skill on the user's request: SLM-D42 (layout rules, `references/layout/`, `scripts/layout-audit.mjs`) and the FCAJ header placement (FCAJ-D11 in pack `theme-fcaj`).
- Observations from the presenter review, 2026-12-10, for the skill (not applied, proposed): `references/deck/live-motion.md` plays a whole fragment gap at authored speed, idle stretches included, which the presenter found too slow; the deck now skips the idle stretch and plays steps at 1.5x. Isometric scenes with a camera zoom-in proved the strongest technical visual, built with a shared projection kit (`scripts/iso-kit.mjs` there) whose `bridge()` was axis-aligned only. GSAP rescales an unchanged `x` when only `scale` changes under `svgOrigin: "0 0"`, shifting a scene.
- Storyline round 4, 2026-12-10: the presenter replaced the analogies with one running bank story and the deck was rebuilt to 37 slides by five Sonnet workers in parallel previews, then gated on the full deck (status and evidence in pack `vpc-connectivity` there, phase 9). Proposals for the skill from this round: SLM-Q17 to SLM-Q22 (not applied).
- Senior banker review, 2026-12-11: a banker's review of the deck was checked against AWS documentation and applied on the presenter's answers - two new slides after slide 31 (one account per edge of the bank, one inspection VPC with a Gateway Load Balancer and third-party firewall VMs), attachment icons on the hub opener, a fifth decision row and a thank-you closing; slides 32 to 37 renumbered 34 to 39, 39 slides, gated on the full deck (status and evidence in pack `vpc-connectivity` there, phase 10). For the skill: a second renumber of the same deck, recorded in SLM-Q22.
- Acceptance: rounds of outline revision counted; every slide titled by an assertion; motion explains the mechanism (peering mesh against the transit hub); theme matches the sample decks in snapshots; `check --json` clean; `present` played live.
