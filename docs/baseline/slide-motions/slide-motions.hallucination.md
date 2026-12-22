---
baseline_schema: "3.0"
pack: "slide-motions"
document: "hallucination"
status: "active"
updated: "2026-12-22"
code_ref: "uncommitted"
---

# slide-motions - Decisions and Open Questions

## Entry index

| ID | About | Status | Related |
|---|---|---|---|
| SLM-D1 | Wrapper over the official HyperFrames skills, no copy of their files | decided | SLM-D4 |
| SLM-D2 | Plain single-skill repo, not a skill-foundry repo | decided | - |
| SLM-D3 | Apache-2.0 for own work, upstream pairing recorded in `AGENTS.md` and the `SKILL.md` frontmatter | decided | SLM-Q2 |
| SLM-D4 | Missing official skills: identify client, ask consent and scope, then install | decided | SLM-D1 |
| SLM-D5 | HyperFrames logo kept in `assets/source/brand/` for a "powered by" badge | decided | SLM-D1, SLM-Q2 |
| SLM-D6 | README install route is `npx skills add`, not the junction tool | decided | SLM-D7 |
| SLM-D7 | README visual identity: borrowed HyperFrames palette and fonts, acetate overlay, two GIFs | decided, typeface amended by SLM-D8 | SLM-D5, SLM-D8 |
| SLM-D8 | SlideMotions brand: name, play-triangle lockup, HyperFrames type system | decided, amended by SLM-D9 | SLM-D7, SLM-D5, SLM-D9 |
| SLM-D9 | Brand signature: Fraunces italic "move", one bright green on both themes | decided | SLM-D8 |
| SLM-D10 | GitHub social card reuses the banner with a stacked brand name | decided | SLM-D8, SLM-D9 |
| SLM-D11 | Plugin source blocked by enterprise policy: ask, then install through `npx skills add` | decided | SLM-D4 |
| SLM-D12 | Every slide on the main line, no content behind a hotspot or button | decided | - |
| SLM-D13 | Deck project workflow in a reference file plus Step 1, not a separate skill | decided | SLM-D14, SLM-D16 |
| SLM-D14 | Folder layout `content/<topic>/<variant>.md` and `slide/<topic>/<variant>/`, rebuild placement | decided | SLM-D13 |
| SLM-D15 | `.gitignore` entries and the skill-folder question | decided | SLM-D13 |
| SLM-D16 | One root toolchain, split per deck before another slide engine is installed | decided | SLM-D13 |
| SLM-D17 | `composition_file_too_large` accepted for a single-file deck | decided | - |
| SLM-D18 | SVG `<defs>` ids unique per slide | decided | - |
| SLM-D19 | Live verification wait condition and puppeteer source | decided | - |
| SLM-D20 | Generator script with notes read from the content file | decided | SLM-D13 |
| SLM-D21 | Intake questions and content file sections | decided | SLM-D13 |
| SLM-D22 | Stop the session's own `present` server before moving a deck | decided | SLM-D14 |
| SLM-D23 | Deck site hosted on GitHub Pages through a custom Actions workflow | decided | SLM-D24, SLM-D27 |
| SLM-D24 | Static shell captured from a running `present`, paths made relative | decided | SLM-D23 |
| SLM-D25 | Homepage card: thumbnail, "Open deck" and "Audience" buttons | decided | SLM-D12, SLM-D26 |
| SLM-D26 | Deck thumbnail captured locally into `thumbnail/cover.webp` | decided | SLM-D25, SLM-D27 |
| SLM-D27 | CI gates: rebuild drift check and `lint`, no browser | decided | SLM-D17, SLM-D23 |
| SLM-D28 | Speaker notes public on the deployed site | decided | SLM-D25 |
| SLM-D29 | Workflow trigger, permissions and action pinning | decided | SLM-D23 |
| SLM-D30 | Repository state "no commit, no remote" was stale | lesson | SLM-Q2 |
| SLM-D31 | Site engine shared across repositories, per-repository `slide/site.json` | decided | SLM-Q3, SLM-D25, SLM-D26, SLM-Q4 |
| SLM-D32 | References grouped by concern, two levels deep | decided | SLM-D13 |
| SLM-D33 | Storyline phases: discover, word outline, visual and motion outline with storyboard | decided; gating superseded by SLM-D55 | SLM-D21, SLM-D32, SLM-D55 |
| SLM-D34 | Template themes in `theme/<name>/`, identity only, called by name | decided | - |
| SLM-D38 | Usage beacon of the upstream skill stays out of `SKILL.md` | decided | SLM-Q1 |
| SLM-D39 | Flat layout for a repository that holds one talk | decided | SLM-D14, SLM-Q5 |
| SLM-D40 | Site engine stays root-only, no split-toolchain support | decided | SLM-D16, SLM-D31, SLM-Q4 |
| SLM-D41 | The reference folder `build/` is renamed `deck/` | decided | SLM-D32 |
| SLM-D42 | Layout rules: header follows content, even title wraps, layout check, keynote summary board | decided; style parts superseded by SLM-D56 | SLM-D32, SLM-D34, SLM-D55, SLM-D56 |
| SLM-D43 | Click timing: holds measured from beats, timing audit after every build, click walk at the end of a phase | decided; audit cadence and orchestrator re-run superseded by SLM-D56 | SLM-D42, SLM-Q12, SLM-D55, SLM-D56 |
| SLM-D44 | Isometric reference split: method in `references/deck/`, FCAJ part in `theme/fcaj/` | decided | SLM-Q13, SLM-D34, SLM-Q14 |
| SLM-D45 | Live playthrough skips idle time and plays fragment steps faster | decided | SLM-Q12, SLM-D42, SLM-D43 |
| SLM-D46 | Isometric kit shipped theme-neutral, theme values through `theme()` | decided | SLM-Q14, SLM-D44 |
| SLM-D47 | Site mode picked first: one deck deploys as the site root, a homepage only for several decks | decided | SLM-D14, SLM-D23, SLM-D31, SLM-D40 |
| SLM-D48 | `vercel.json` shipped with the site engine so a Vercel import needs no hand configuration | decided | SLM-D23, SLM-D47 |
| SLM-D49 | Audience quiz step: offered at hand-off, written from the content file, checked and exported by `scripts/quiz-check.mjs`, kept out of git | decided; quiz location and `.gitignore` entry reversed by SLM-D51 | SLM-D39, SLM-D51 |
| SLM-D50 | The speaker script lives in its own file and is never committed without its own approval | decided | SLM-D49 |
| SLM-D51 | Audience quiz in a `quiz/` folder of its own under `content/`, ignored as a folder | decided | SLM-D49, SLM-D50 |
| SLM-D52 | Deck repository grouped by role into root folders: `content/`, `slide/`, `engine/`, `docs/`, `.work/`; one folder per slide | decided | SLM-D14, SLM-D31, SLM-D39, SLM-D41, SLM-D47, SLM-D50, SLM-D51, SLM-Q19, SLM-Q22 |
| SLM-D53 | Capture engine of the skill: `chrome-headless-shell` first, Chrome and Edge as fallback | decided | SLM-D19, SLM-D26, SLM-Q23 |
| SLM-D54 | Whole deck exported as one HTML file by `build-single.mjs`, composition in the player's `srcdoc` | decided | SLM-D31, SLM-D47, SLM-D52 |
| SLM-D55 | Deck guidance is independent optional principles; only technical invariants are hard; storyline phases become a menu | decided | SLM-D33, SLM-D56, SLM-D57 |
| SLM-D56 | Layout and timing style parts become principles; audits advisory except timing `midair`, `cut`, `stale` and the Kahoot import limits; `keynote-summary.md` removed | decided | SLM-D42, SLM-D43, SLM-D55 |
| SLM-D57 | A chosen theme keeps its own rules: FCAJ slate, QR placement and isometric placement stay FCAJ rules | decided | SLM-D34, SLM-D55, SLM-D56 |
| SLM-D58 | Public deck repository README with WebP screenshots as an optional principle set in eferences/site/public-repo-readme.md | decided | SLM-D55, SLM-D31, SLM-D47 |
| SLM-Q2 | Licence status of a skill derived from the official `slideshow` | open | SLM-D3 |
| SLM-Q11 | Whether the GitHub `origin` is an allowed publication target under the STYL Git server rule | open | SLM-Q2, SLM-D30 |
| SLM-Q15 | Ticker reveal for ambient loops in the live-motion reference | open | SLM-D45 |
| SLM-Q16 | Iframe screenshot in the live-motion verification | open | SLM-D45 |
| SLM-Q17 | Beat order pitfall of `beat()` in the click-timing reference | open | SLM-D43 |
| SLM-Q18 | Click walk failures that move between runs under machine load | open | SLM-D43 |
| SLM-Q19 | Generators write their output beside themselves | open | SLM-D44, SLM-D46 |
| SLM-Q20 | Title length threshold and `titleLines` rule of the layout audit | open | SLM-D42 |
| SLM-Q21 | Part openers as frames of one running story in the storyline references | open | - |
| SLM-Q22 | Renumber helper for a deck repository of numbered slide fragments | open | - |

## Closed decisions

### SLM-D1: Wrapper over the official HyperFrames skills, no copy of their files

- Decision: `slide-motions` is a skill of its own that carries no copy of HeyGen's neighbour guidance; `SKILL.md` Step 0 resolves the official skills (plugin, standalone global, standalone project) and the layer applies on top of the stock `slideshow` skill, the layer winning on conflict. Decided by the user, 2026-11-14.
- Why: a copy goes stale from the next tag, a link keeps the official guidance current while the layer stays [user]; edits made inside the vendor copy of `slideshow` are overwritten by `npx hyperframes skills update` and break the rule that a skill is changed in its own source repository [agent].
- What breaks if ignored: the live-motion method and the root-clock, runtime-include and frozen-CSS rules are lost on the next skill update, or a copied guidance tree drifts from upstream with no signal; a wrapper without Step 0 fails silently where the official skills are absent. The layer rules are behaviour of the paired tag `v0.9.41`, named in the `SKILL.md` frontmatter for notice only; the skill takes no action when the installed version differs (SLM-D3).

### SLM-D2: Plain single-skill repo, not a skill-foundry repo

- Decision: lay the repo out like `awsketch`, a plain single-skill repo. Decided by the user, 2026-11-14.
- Why: one skill needs no shared version stamp [agent].
- What breaks if ignored: not applicable. Consequence accepted: no generated test suite, so link, dash and `../` checks run by hand.

### SLM-D3: Apache-2.0 for own work, upstream pairing recorded in `AGENTS.md` and the `SKILL.md` frontmatter

- Decision: license the repo Apache-2.0; the upstream source, the commit and the procedure for moving to a newer tag are recorded in `AGENTS.md`, and the `SKILL.md` frontmatter field `metadata.upstream-hyperframes-version` names the paired tag, for notice only (no check, no action on a mismatch). Decided by the user, 2026-11-14.
- Why: the upstream repository is Apache-2.0 with `Copyright 2026 HeyGen, Inc.` and no `NOTICE` at `v0.9.41` [agent]; the pairing lives in the frontmatter and in `AGENTS.md`, not in a separate file [user].
- What breaks if ignored: the paired tag is unrecorded, so a later tag update has no baseline to compare against.

### SLM-D4: Missing official skills - identify client, ask consent and scope, then install

- Decision: when `slideshow` or `hyperframes` cannot be found, the agent identifies its own client first, picks that client's install route from `references/install-upstream.md`, asks the person for consent and for the scope (project-scoped or global-scoped), and runs the command only after the answer. Decided by the user, 2026-11-14.
- Why: an install writes outside the repository [agent]; the scope is the person's choice and not every user runs Claude Code [user].
- What breaks if ignored: a silent write into the person's profile or project; Claude-only commands handed to Codex, Gemini, Cursor or Copilot users; `skills update` run inside a plugin install, which the plugin guide forbids.

### SLM-D5: HyperFrames logo kept in `assets/source/brand/` for a "powered by" badge

- Decision: keep the HyperFrames logo as `assets/source/brand/hyperframes-logo.svg`, the one exception to the `AGENTS.md` rule "No copy of an official file", used only to draw the "powered by" badge in the README illustrations; the badge reads "powered by", not "built on". Decided by the user, 2026-11-14.
- Why: the README credits the project the skill builds on with its own mark [user]; the file stays outside `slide-motions/`, so the junction tool never links it into agent skill stores [agent]. The source pages inline it at render time and swap `fill="black"` for the theme ink, so one file serves both themes [agent].
- What breaks if ignored: removing the file under the no-copy rule breaks the render of `assets/source/readme.html`; moving it into `slide-motions/` ships HeyGen's trademark inside the skill. Publishing still waits for SLM-Q2, and the trademark use belongs to the same check with whoever handles licensing [agent].
- Rejected: inline the logo paths into `shared.js` and delete the file - the user chose to keep the file [user]. Badge text "built on" - the user chose "powered by" [user]. No logo, the name in plain text - loses the visual tie to HyperFrames [agent].

### SLM-D6: README install route is `npx skills add`, not the junction tool

- Decision: the README documents the install as `npx skills add the-khiem7/slide-motions`; the junction tool in `C:\.repos\Skills\.Junction` stays the owner's local install and never appears in the README. The same rule is in the owner's global agent instructions for every published skill repository. Decided by the user, 2026-11-14.
- Why: the junction approach is personal and must not be handed to readers of a publishing skill [user].
- What breaks if ignored: readers get a Windows path to a tool they do not have. Running `npx skills add` on the owner's machine still overwrites the junction with a copy, so the `AGENTS.md` install rule is unchanged [agent]. The command resolves only once the repository is pushed to GitHub as `the-khiem7/slide-motions`; it has no remote yet [agent].
- Rejected: junction-only install as in the earlier README [user]. A generic "copy the folder into your skill store" line - no source in the repo backs it [agent].

### SLM-D7: README visual identity - borrowed HyperFrames palette and fonts, acetate overlay, two GIFs

- Decision: the README illustrations use the HyperFrames cyan-to-green gradient (`#06E3FA` to `#4FDB5E`) and Space Grotesk, Inter and Fraunces; the metaphor is an overhead-projector acetate laid over a grey HyperFrames slide, with the onion-skin triangle entrance as its motion; GIFs only on the banner and the "What it does" figure, icons and buttons still; no text form of the diagrams; marketing tone. The signature note and render commands sit in the header of `assets/source/readme.html`. Decided by the user, 2026-11-14.
- Why: a wrapper should read as part of the HyperFrames family [user]; motion is used where it carries the product's point and not on every image [user].
- What breaks if ignored: a new image with other fonts or a new palette breaks the family look; GIFs on icons or every figure add megabytes and distraction; a re-added Step 0 flow or Mermaid diagram undoes the pitch-only page.
- Rejected: a palette and typeface derived only from the subject - the user chose the HyperFrames brand [user]. Direction 2 alone (onion-skin strip) - does not show the wrapper role [agent]. Direction 3 (two triangles holding a slide) - reads as a bow tie and looks like an official HeyGen asset [agent]. Still banner only, or GIFs everywhere - the user chose a balance [user]. A numbered Step 0 flow under `<details>` - removed for the pitching tone [user]. Gradient strokes on horizontal lines - an `objectBoundingBox` gradient on a zero-height line paints nothing, so trails use the solid `--trail` token [agent].
- Amended: the typeface part (Space Grotesk, Inter, Fraunces) is superseded by SLM-D8.

### SLM-D8: SlideMotions brand - name, play-triangle lockup, HyperFrames type system

- Decision: the brand name is SlideMotions; the logo is the gradient play triangle beside the wordmark SlideMotions in Outfit 800 (tracking -0.035em), set at the HyperFrames logo cap height wherever both appear; where the brand is named inside a figure, the lockup replaces plain text and its wordmark takes the brand-green gradient (`--magic-a` to `--magic-b`: `#0b9b78` to `#179a42` on light, at least 3.3:1; `#3ee6a8` to `#7bf08a` on dark); in the banner the wordmark is sized to the width of the tagline, which is Inter 500, so neither block outweighs the other; every other word in the images is Inter, skill and command names IBM Plex Mono; Space Grotesk, Fraunces and JetBrains Mono are dropped. The technical name stays `slide-motions` (skill folder, `/slide-motions`, `npx skills add the-khiem7/slide-motions`). Decided by the user, 2026-11-14.
- Why: the play-triangle mark plus a wordmark in the HyperFrames wordmark style makes SlideMotions read as a subsidiary of HyperFrames [user]. Outfit 800 is the closest free face to the HyperFrames wordmark, found by setting "HyperFrames" in eight free fonts under the real logo [agent].
- What breaks if ignored: a wordmark in another face, or the mark drawn smaller or larger than the HyperFrames logo beside it, loses the parent and subsidiary reading; renaming the technical identifier breaks the skill trigger, the junction and the install path.
- Disproven: SLM-D7 recorded Space Grotesk, Inter and Fraunces as the HyperFrames fonts. HyperFrames `DESIGN.md` at `v0.9.41` names ABC Solar Display (display and logo, 600), Inter (body) and IBM Plex Mono (code); only Inter was right [agent].
- Rejected: Urbanist 800 - looks lighter than the HyperFrames wordmark beside it [agent]. A licence for ABC Solar Display - commercial Dinamo face, and the exact HeyGen brand face would make SlideMotions look like an official HeyGen product [agent]. Keeping Space Grotesk and Fraunces, or Fraunces for the word "move" only - the user chose the HyperFrames system [user]. Renaming the technical identifier to match the brand - the user kept `slide-motions` [user].
- Amended: the dropped Fraunces and the darker light-theme green are reversed by SLM-D9.

### SLM-D9: Brand signature - Fraunces italic "move", one bright green on both themes

- Decision: the word "move" in the banner tagline is set in Fraunces italic 600 with the cyan-to-green gradient, at a larger size than the rest of the tagline; the brand-green wordmark gradient is `#3ee6a8` to `#7bf08a` on both the light and the dark ground. Decided by the user, 2026-11-14.
- Why: the handwritten "move" is the signature of the brand [user]; the light figure should carry the same HyperFrames-style green as the dark one [user].
- What breaks if ignored: a "move" set in Inter loses the one mark that makes the tagline recognisable; a darker green on light makes the two themes read as two brands. Accepted cost: the bright green on the light ground measures about 1.7:1, below the 3:1 large-text guide, so the wordmark is legible by size and weight, not by contrast [agent].
- Rejected: Inter 700 for "move", as SLM-D8 set it - loses the signature [user]. Darker light-theme stops `#0b9b78` to `#179a42` (3.3:1 and up) - the user wanted the dark-theme green [user].

### SLM-D10: GitHub social card reuses the banner with a stacked brand name

- Decision: `banner-social` is the banner recomposed at 2:1 - the name stacked as "Slide" with the play triangle on its right, then "Motions"; the tagline with the Fraunces "move"; "powered by" with the HyperFrames logo; the acetate art scaled to half on the right. Text is enlarged and heavier than in the banner (name Outfit 800 at 62 px, tagline Inter 600 at 25 px, "powered by" 17 px) so it reads as a chat-app thumbnail. Decided by the user, 2026-11-14.
- Why: one recognisable picture for the README and the shared link [user]; the stacked name doubles its size inside the 2:1 safe area [user].
- What breaks if ignored: a name-only card looks like a different brand from the README banner. `render.py` warns on every render that the card holds more than one text block; the warning is expected and accepted [agent].
- Rejected: the frontdoor default of brand name and mark only, no tagline - the user wanted the banner reused [user]. The one-line lockup at 44 px - too small for a thumbnail [user].

### SLM-D11: Plugin source blocked by enterprise policy - ask, then install through `npx skills add`

- Decision: when the client refuses the HyperFrames plugin marketplace because an organisation policy blocks the source, the agent stops the plugin route, tells the person the source is blocked and which sources the policy allows, and asks as labelled questions whether to install through the standalone `npx skills add` route at the scope they chose; it runs that route only on yes. Recorded in `references/install-upstream.md`, section "Plugin source blocked by policy". Decided by the user, 2026-11-14.
- Why: the user wants the agent to offer the `npx skills` route when this happens [user]; the policy, not the command, failed, so retrying the plugin route cannot succeed [agent].
- What breaks if ignored: the agent loops on a plugin install that the policy refuses, or stalls with no route, and the deck is never built; or it switches route without asking and writes skills from a source the organisation blocked as a plugin, without the person deciding. Observed in Claude Code 2026-11-14: `claude plugin marketplace add heygen-com/hyperframes --scope project` failed with "blocked by enterprise policy", `claude plugin install hyperframes@hyperframes --scope project` then failed with "not found in marketplace", nothing was written; `npx -y skills add heygen-com/hyperframes --skill hyperframes --skill slideshow --skill hyperframes-cli --skill hyperframes-registry --agent claude-code -y` from the project root copied the four skills into `.claude/skills`, which also settles that `--skill` repeats in one command [agent].
- Rejected: stop and wait for an administrator to allow the source as the only path - blocks the work for days, the user chose to be offered the `npx skills` route [user]. Switch to `npx skills add` silently - breaks the consent and scope rule of SLM-D4 and hides the policy block from the person [agent]. Retry the plugin route under another marketplace name - the policy matches the source, not the name [agent].

### SLM-D12: Every slide on the main line, no content behind a hotspot or button

- Decision: every slide goes in the main `slides` array; a side explanation is its own main-line slide next to the slide it explains; hotspots and `slideSequences` are used only when the person explicitly asks for an optional branch. Recorded in `SKILL.md`, "What changes from a video project". Decided by the user, 2026-11-15.
- Why: a slide hidden behind a call-to-action is skipped when the presenter forgets to click and moves to the next slide [user].
- What breaks if ignored: the audience misses content and nothing on the main line shows it. Observed in the vLLM deck (Personal S4 repository, 2026-11-15): slide 7b "1,6 GB lớn cỡ nào?" sat behind a dashed CTA hotspot on slide 7; the user rejected it, and it was moved onto the main line, `check` ok and snapshots of both slides reviewed [agent].
- Rejected: a CTA hotspot opening a branch for a side explanation, as the stock `slideshow` skill teaches - easy to miss [user].

### SLM-D13: Deck project workflow in a reference file plus Step 1, not a separate skill

- Decision: stage detection, intake, content file, folder layout, toolchain, `.gitignore` and README rules live in `references/project-workflow.md`, reached from a short "Step 1 - Detect the stage" in `SKILL.md`. Decided by the user, 2026-11-15.
- Why: the person invokes `/slide-motions` for the whole flow, from idea to served deck [agent]; `AGENTS.md` keeps `SKILL.md` a router plus layer rules [agent].
- What breaks if ignored: without a stage rule the agent invents a layout per session; in the vLLM project it wrote `content/vllm-brainstorm.md` and `deck/`, which collided when a second content file arrived and had to be migrated [agent].
- Rejected: a separate `presentation-brainstorm` skill - the person would call two skills for one deck [agent]. The rules in the `SKILL.md` body - grows the router past what every deck needs [agent].

### SLM-D14: Folder layout `content/<topic>/<variant>.md` and `slide/<topic>/<variant>/`, rebuild placement

- Decision: each deck's content file is `content/<topic>/<variant>.md` and its deck `slide/<topic>/<variant>/`; a new content file always gets a new variant folder; a rebuild from the same content asks first, defaulting to `<variant>-r2` when the existing deck is uncommitted. Decided by the user, 2026-11-15.
- Why: earlier results must survive a later turn [user]; one topic can carry several content files, as vLLM did with a restaurant and a hotel version [agent].
- What breaks if ignored: a second deck overwrites or mixes with the first; an uncommitted deck overwritten by a rebuild is lost.
- Rejected: flat `content/<topic>.md` to `slide/<topic>/` - collides at the second content file of a topic [agent]. Always overwrite on rebuild - loses uncommitted work [agent]. Always a new folder on rebuild - leaves stale copies when the old deck is already safe in git [agent].

### SLM-D15: `.gitignore` entries and the skill-folder question

- Decision: the root `.gitignore` carries `node_modules/`, `.hyperframes/` and `skills-lock.json`; whether to commit the client's skill folder (`.claude/`, `.agents/`) is asked at the time, defaulting to commit `.claude/skills/` and ignore `.claude/settings.local.json`. Decided by the user, 2026-11-15.
- Why: the user chose to ignore `skills-lock.json` [user]; the skill folder is a per-repository choice, not a fixed rule [user].
- What breaks if ignored: installed packages and `present` artifacts land in commits; a fixed rule on `.claude/` either drops skills a clone needs or commits personal settings.
- Rejected: commit `skills-lock.json` as a lockfile that records skill versions - the user chose to ignore it [user]. Ignore the whole `.claude/` folder - also drops the installed skills a clone needs [agent].

### SLM-D16: One root toolchain, split per deck before another slide engine is installed

- Decision: while the repository holds only HyperFrames decks, one root `package.json` serves every deck and commands run from the root; when another slide engine (Slidev, reveal.js, Marp or any other) is about to be installed, the agent first distributes the root manifest into each existing deck folder, installs per deck, and installs the other engine inside its own deck folder. Decided by the user, 2026-11-15.
- Why: keeps the repository flexible for several slide engines while splitting the dependency surface between them [user]; one install while one engine is in use, instead of a `hyperframes` and `puppeteer-core` copy per deck [agent].
- What breaks if ignored: two engines share one dependency tree and an upgrade of one breaks the other's decks; or every deck installs its own copy from the start.
- Rejected: a `package.json` per deck from the start - duplicates the install for every deck [agent]. One root manifest for every engine indefinitely - couples the engines [user].
- Not run: the split itself and the post-split commands (`npx hyperframes present .` from the deck folder) have not been tried; the central layout was observed working in S4 on 2026-11-15 (`hyperframes` 0.9.46 resolved from the root, `check` ok) [agent].

### SLM-D17: `composition_file_too_large` accepted for a single-file deck

- Decision: `check` counts as clean with `composition_file_too_large` present, beside the video-only warnings; the deck is not split to silence it. Recorded in `SKILL.md`, "Present and hand off". Decided by the user, 2026-11-15.
- Why: a single-file deck holds every slide, the root clock and the runtime include in one file, so the warning fires on any deck of normal size (the 23-slide vLLM deck has 940 lines) [agent].
- What breaks if ignored: the rule "check until clean" can never be met, and the agent restructures a working deck to clear a readability hint.
- Rejected: split into sub-composition files - a different deck shape with its own runtime injection, for no behavioural gain [agent].

### SLM-D18: SVG `<defs>` ids unique per slide

- Decision: in a single-file deck each slide defines the SVG patterns and gradients it uses, with the slide id in the defs id. Recorded in `SKILL.md`, "What changes from a video project". Decided by the user, 2026-11-15.
- Why: a `<pattern>` defined inside a hidden slide does not paint in another slide that references its id [agent].
- What breaks if ignored: hatching and fills vanish on the referencing slide with no error. Observed on slide 19 of the vLLM deck: the shared `waste` and `idle` patterns lived in slides 8 and 13, the before-and-after slide lost its hatching, and per-slide ids restored it in the snapshot [agent].
- Rejected: one shared defs block inside the first slide that needs it - disappears when that slide is hidden [agent].

### SLM-D19: Live verification wait condition and puppeteer source

- Decision: the live check loads the presented deck with `waitUntil: "domcontentloaded"` and a wait of about 6 s, using the `puppeteer-core` that the `hyperframes` package already depends on. Recorded in `references/live-motion.md`, "Verify". Decided by the user, 2026-11-15.
- Why: `networkidle2` never resolves against `present`, which keeps a connection open [agent].
- What breaks if ignored: the verification run times out and live motion goes unverified. Observed 2026-11-14 on the vLLM deck: `networkidle2` timed out; `domcontentloaded` plus 6 s read the slide 2 caption opacity 0 then 1 and a changing gear transform on slide 17 [agent].
- Rejected: `networkidle0` or `networkidle2` - never settle [agent]. Installing `puppeteer` separately - `puppeteer-core` is already in the `hyperframes` dependencies [agent].

### SLM-D20: Generator script with notes read from the content file

- Decision: a deck of more than about ten slides is generated by `slide/<topic>/<variant>/src/build.mjs`, which computes the timing and the island and reads each slide's notes from the content file's `### Slide <N> - ` sections; edits go to `src/` and the content file, never to the generated `index.html`. Recorded in `references/project-workflow.md`, "Generator". Decided by the user, 2026-11-15.
- Why: one script source for the talk and the notes; hand edits to a 900-line composition drift [agent].
- What breaks if ignored: speaker notes diverge from the approved script, and a hand edit to `index.html` is lost at the next build.
- Rejected: hand-writing the single-file composition - error-prone past ten slides [agent].

### SLM-D21: Intake questions and content file sections

- Decision: before writing content the agent asks slide language, script language, talk duration, number of speakers and audience level; the content file holds a header table, key messages, audience rules, a metaphor table, the TOC, the build guideline, the script by slide and verified figures with text-fragment sources; a figure marked unverified is built as a labelled placeholder. Recorded in `references/project-workflow.md`. Decided by the user, 2026-11-15.
- Why: the language picks the font subset (Vietnamese needs `vietnamese`); talk duration is not timeline length (25 minutes against 208 s in the vLLM deck); speakers only change the notes prefix [agent].
- What breaks if ignored: diacritics fall back to another face; the slide count is set from the timeline; unverified numbers reach the audience as fact.
- Rejected: building straight from a table of contents - the agent then invents the script and the figures [agent].

### SLM-D22: Stop the session's own `present` server before moving a deck

- Decision: before moving, renaming or deleting a deck folder the agent stops every `hyperframes present` it started, and notes the port and process id when starting one. Recorded in `references/project-workflow.md`, "Layout". Decided by the user, 2026-11-15.
- Why: on Windows a running server holds the folder [agent].
- What breaks if ignored: the move fails with "Permission denied". Observed 2026-11-15 in S4: a server started before a context compaction, reported stopped by the summary, still held `deck/`; stopping it let the move to `slide/vllm/restaurant/` succeed [agent].
- Rejected: retrying the move - the handle stays until the process ends [agent].

### SLM-D23: Deck site hosted on GitHub Pages through a custom Actions workflow

- Decision: a deck repository publishes its decks as one static site on GitHub Pages, built and deployed by a custom workflow (`actions/upload-pages-artifact` plus `actions/deploy-pages`); the person switches Settings > Pages > Source to "GitHub Actions" by hand. Piloted in `C:\.repos\Personal\S4` before it enters the skill. Decided by the user, 2026-11-15.
- Why: free for a public repository, with OIDC deploy and no stored secret [agent]; the default workflow token cannot enable Pages, and the person keeps that switch [user].
- What breaks if ignored: decks are viewable only through a local `present`; an agent enabling Pages through the API makes an outward-facing change the person did not make.
- Limits checked 2026-11-15 on docs.github.com: standard runners are free in public repositories; on GitHub Free without a payment method, private-repository usage is blocked at the $12 included amount, not charged; the 10 builds per hour soft limit does not apply to a custom workflow; site at most 1 GB, bandwidth soft limit 100 GB per month, deploy timeout 10 minutes [agent].
- Rejected: Cloudflare Pages - needs an API token stored as a repository secret [agent]. A `gh-pages` branch - commits build output into history [agent]. The agent enabling Pages with `gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow` - the user toggles it [user].

### SLM-D24: Static shell captured from a running `present`, paths made relative

- Decision: the site build starts `hyperframes present <deck> --no-open --port <free>` for each deck, fetches `/`, `/player.js` and `/slideshow.js`, rewrites the absolute paths `/player.js`, `/slideshow.js` and `/composition/` to relative ones, fails when the rewrite count differs from the expected one, and stops the server. The deck's `index.html` and `assets/` go under `composition/`; `src/` is not published. Decided by the user, 2026-11-15.
- Why: `present` (0.9.46, `dist/present-*.js`) builds the presenter page in memory - `<hyperframes-slideshow>` around `<hyperframes-player src="/composition/index.html">`, the island copied in, the audience-tab retitle and the sfx script - and serves only `/`, `/player.js`, `/slideshow.js` and `/composition/*`; Pages serves files only, so each deck needs that page as a file [agent]. Captured, the page follows a hyperframes upgrade, and a changed path fails the build instead of shipping a broken site [agent]. The project site lives under `/<repo>/`, where absolute paths resolve to the wrong place [agent].
- What breaks if ignored: a hand copy of the page drifts from the installed hyperframes and the web deck behaves unlike the local one; absolute paths 404 under the repository subpath.
- Condition met: the user accepted capture only if it caused no Actions charge. `present` is a Node HTTP server (`hono`, `@hono/node-server`) that opens a browser only with `--open`, and `npm ci` downloads no browser (`puppeteer-core` only; the one install script is `esbuild`), so the workflow runs no Chrome [agent].
- Rejected: a hand-written template of the 0.9.46 page - freezes upstream internals in the repository [agent].
- Implementation: besides the counts (1 `/player.js`, 1 `/slideshow.js`, 5 `/composition/`), the build fails on any root-absolute path left in the page. Shared files sit in `_site/hf/`, not `_hf/`, and no `.nojekyll` is written: `upload-pages-artifact` v5 drops hidden files unless `include-hidden-files` is set, and an Actions deployment runs no Jekyll [agent].

### SLM-D25: Homepage card - thumbnail, "Open deck" and "Audience" buttons

- Decision: the site homepage lists decks by topic; each card shows the deck thumbnail, title, slide count and language, and two buttons: "Open deck" (`<topic>/<variant>/`) and "Audience" (`<topic>/<variant>/?mode=audience`). Presenter mode is entered with the slideshow's own Present control or the P key. A content file without a deck shows a card marked not built, with no button. Decided by the user, 2026-11-15.
- Why: the homepage only takes the viewer into a deck; presenting stays in the slideshow's own control [user]. Any tab of a deck without `mode=audience` posts its position on `BroadcastChannel("hf-slideshow:" + location.pathname)` on every change, and a `?mode=audience` tab follows it, so the Audience link alone reopens an audience window [agent].
- What breaks if ignored: the two links must share one pathname form (trailing slash, never `index.html`), or the channels differ and the audience tab stays on slide 1. Sync works only between tabs of one browser; an audience opened on another device does not follow [agent].
- Rejected: a one-click overlay calling the component's `present()` - the user rejected extra presenting controls on the site [user]. One button only - the user wanted the Audience link once it needs only the URL parameter [user]. Script and copy-command buttons - outside "go into the deck" [user].

### SLM-D26: Deck thumbnail captured locally into `thumbnail/cover.webp`

- Decision: after each deck build `/slide-motions` captures slide 1 at its end minus 0.5 s with `hyperframes snapshot --at <t> --no-end`, converts it to WebP 960x540 with `sharp` (a root devDependency) and writes `slide/<topic>/<variant>/thumbnail/cover.webp`, which is committed. The README deck table and the site homepage both use that file. Decided by the user, 2026-11-15.
- Why: a better repository front page, and one image for README and homepage [user]; GitHub renders only committed images in a README, so the capture cannot live in CI, and CI stays browser-free [agent]; the first frame of a deck is empty (`first_frame_empty`), while the end of slide 1 shows it fully revealed [agent]; a folder leaves room for more sizes [user].
- What breaks if ignored: a thumbnail at t=0 is blank; a PNG at 1920x1080 weighs 450-700 KB per deck; a deck changed without a new capture shows a stale cover.
- Observed 2026-11-15 in S4: `snapshot` took about 10 s per deck (restaurant at 7.5 s, llmhotel48 at 9.5 s, both correct); `hyperframes lint` gave the same result before and after a thumbnail file was added to a copy of the deck, since `present` serves only what the page requests [agent].
- Rejected: an overview page of every slide rendered in CI - replaced by the thumbnail approach [user]. `thumbnail.webp` at the deck root, or `docs/thumbnails/<topic>-<variant>.webp` - the user chose the folder [user]. Keeping the PNG - too heavy [agent]. Re-encoding with the `puppeteer-core` that hyperframes pulls in - depends on a transitive dependency [agent].

### SLM-D27: CI gates - rebuild drift check and `lint`, no browser

- Decision: the workflow re-runs each deck's `src/build.mjs`, fails on `git diff --exit-code slide/`, and runs `hyperframes lint` per deck; `hyperframes check` is not run in CI. Decided by the user, 2026-11-15.
- Why: catches a committed `index.html` that no longer matches its sources, without a browser [agent].
- What breaks if ignored: a hand-edited or stale `index.html` ships; with `check` in CI each run needs Chrome.
- Rejected: full `hyperframes check` in CI - needs headless Chrome, about 1-2 minutes per deck and less stable [agent].
- Amended 2026-11-15 [agent]: the rebuild loop skips a deck with no `src/build.mjs` (`[ -f "$build" ] || continue`). Observed under `bash -e`: with no matching file the glob passes its own pattern to `node`, which exits 1 and fails the job, so a repository whose decks are hand-written (ten slides or fewer) could never deploy; with the guard the step exits 0.

### SLM-D28: Speaker notes public on the deployed site

- Decision: the deployed decks keep their speaker notes. Decided by the user, 2026-11-15.
- Why: notes live in the island JSON of each page, readable in the source; the S4 repository is already public, so nothing new is exposed [agent].
- What breaks if ignored: not applicable for a public repository; a private deck repository exposes its notes once deployed, since a Pages site is public.
- Rejected: stripping notes from the deployed build - the presenter loses them on the web [agent]. A private repository - Pages there needs a paid plan and the site stays public [agent].

### SLM-D29: Workflow trigger, permissions and action pinning

- Decision: `.github/workflows/pages.yml` runs on push to `main` touching `slide/`, `content/`, `scripts/`, `package*.json` or the workflow, and on `workflow_dispatch`; permissions `contents: read`, `pages: write`, `id-token: write`; `concurrency: pages`; Node 22; actions pinned by commit SHA with the tag in a comment (`checkout` v7.0.1, `setup-node` v7.1.0, `configure-pages` v6.0.0, `upload-pages-artifact` v5.0.0, `deploy-pages` v5.0.1, latest on 2026-11-15). Decided by the user, 2026-11-15, by approving the plan.
- Why: S4 is a working repository, so the semver release-branch convention for production repositories does not apply and `main` carries the decks [agent]; a SHA cannot be moved by a compromised tag [agent].
- What breaks if ignored: broader token permissions than the deploy needs; a retagged action runs unreviewed code with Pages write access.
- Rejected: pinning by tag - mutable [agent].
- Amended 2026-11-15 [agent]: `actions/configure-pages` is not used, so the list above has four actions. Its action description is to enable Pages, extract site metadata and configure nuxt, next, gatsby or sveltekit; the deck site needs none of them (relative paths), and it reads the Pages site with the job token, which the build job holds with `contents: read` only. Not observed on GitHub: whether the step would fail there; removing it avoids an untestable permission risk and one pin.

### SLM-D30: Repository state "no commit, no remote" was stale

- Believed: `introduction` stated "no commit, no remote" and `roadmap` held Phase 3 (SLM-P3, first commit) as planned, awaiting authorization.
- Disproven 2026-11-15 by `git log` and `git remote -v`: nine commits from `bbca5f3` (2026-11-14) to `b597984`, `origin` is `https://github.com/the-khiem7/slide-motions.git`, `main` is level with `origin/main`, and the GitHub repository is public. Who committed and pushed was not observed in this thread [agent].
- Lesson: re-run `git log -1` and `git remote -v` before restating repository state from a pack or a summary; a commit made outside the session is invisible otherwise [agent].
- Consequence: SLM-Q2 recommended keeping the repository private until the licence question is answered; it is now public [agent].

### SLM-D31: Site engine shared across repositories, per-repository `slide/site.json`

- Decision: the skill ships the site engine as files in `slide-motions/scripts/` (`decks.mjs`, `thumbs.mjs`, `build-site.mjs`, `pages.yml`, each headed `slide-motions site v1`), which the agent copies unchanged into a deck repository; everything specific to that repository lives in `slide/site.json`: `title`, `titleHighlight` (the words of the title drawn in `theme.titleGradient`), `lang` (`vi` or `en` labels, overridable through `strings`), `topics` (display names), `theme` and `font` (an `@fontsource` package, subsets, weights). Missing fields fall back to the repository name, English, the system font and a neutral dark theme; the repository URL comes from `GITHUB_REPOSITORY` in CI and the `origin` remote locally. The agent fills `theme` once at setup from the deck's `deck.css` `:root` tokens. `AGENTS.md` gains a layout row for `slide-motions/scripts/`. S4 runs this engine before its first commit. Closes SLM-Q3. Decided by the user, 2026-11-15.
- Why: the first S4 homepage hard-coded its title, Vietnamese labels, vLLM palette, Be Vietnam Pro and repository URL, so a copy elsewhere is edited by hand and stops taking updates from the skill [agent]; each repository keeps the look of its decks [user]; the config contains the fixed-design option, since a repository without it gets the neutral page [agent].
- What breaks if ignored: engine copies diverge per repository and a fix in the skill cannot reach them; an edit to a script instead of `slide/site.json` is lost at the next engine update.
- Rejected: one fixed neutral design for every repository - S4 loses the look of its decks [user]. A homepage written by the agent per repository - copies drift and nothing is tested [agent]. Deriving the theme from deck CSS at every build - variable names differ between decks [agent]. Running the engine from the skill folder - the CI runner has no skill [agent]. Code blocks inside a reference file - copied by hand, error-prone [user]. The config at the root (`site.config.json`) or as a `package.json` key - the user chose `slide/site.json`; a `package.json` key would split badly once decks get their own manifests (SLM-D16) [agent]. A gradient over the whole title only - the user wanted the word "S4" highlighted as in the first homepage [user].

### SLM-D32: References grouped by concern, two levels deep

- Decision: `slide-motions/references/` holds one folder per concern (`upstream/`, `workflow/`, `storyline/`, `build/`, `site/`) and files inside it, never deeper; `project-workflow.md` is split into `workflow/stages.md`, `storyline/discover.md`, `storyline/outline-words.md` and `build/repo-layout.md`; the files are moved with `git mv`. Recorded in `AGENTS.md`, "Reference layout". Decided by the user, 2026-12-09.
- Why: separation of concern applied to the existing rules as well as the new storyline files [user]; two nesting levels allowed in `references/` [user]; the flat `project-workflow.md` mixed the stage, the content and the repository layout, so a change to one meant reading all three [agent].
- What breaks if ignored: new storyline files land beside unsorted old ones and the tree is moved twice; a file under a subfolder that `SKILL.md` does not name is never read, so the `AGENTS.md` check now scans every subfolder.

### SLM-D33: Storyline phases - discover, word outline, visual and motion outline with storyboard

- Decision: a brainstorm runs three gated phases before any build: discover (intake, research, two or three story angles for the person to pick), word outline (each slide titled by an assertion sentence, revised in numbered rounds that show what changed), visual and motion outline (visual type, metaphor, motion beat per fragment, background motion), followed by a low-fidelity storyboard snapshotted per slide for review. A change after the build goes back through the outline. Files in `references/storyline/`. Decided by the user, 2026-12-09.
- Why: a one-line topic did not yield content and an outline the person accepted [user]; picking the angle first prevents endless edits of an outline that took the wrong direction [agent]; the storyboard is reviewed by eye instead of a table [user].
- What breaks if ignored: the agent builds from an outline the person never approved, and the deck is rebuilt after the fact.
- Rejected: the three phases exactly as first sketched, without angle selection, assertion titles and round diffs - the user chose the extended version [user].

### SLM-D34: Template themes in `theme/<name>/`, identity only, called by name

- Decision: a design template lives in `slide-motions/theme/<template-name>/` (the first is `fcaj`) with a `THEME.md`, its CSS and its assets; it carries identity only: backgrounds, logo, header, footer, palette, font, and theme-specific slides such as the closing slide. Layout of text boxes, cards and other objects is not part of a theme and not a general rule. A theme applies only when the person names it; FCAJ is for talks at FCAJ Hall events. Recorded in `AGENTS.md`. Decided by the user, 2026-12-09.
- Why: object layouts turned into rules make every later deck look the same and limit the creative work [user]; the FCAJ theme serves only the FCAJ Hall events [user].
- What breaks if ignored: decks converge on the cards and stat tiles of the sample deck; a deck for another event silently gets FCAJ branding.
- Rejected: three tiers with component tokens in the theme and general design rules in `references/design/` - the user chose to drop object rules for creative freedom [user]. Activation when a deck repository declares the theme - the user wants it called directly [user].

### SLM-D38: Usage beacon of the upstream skill stays out of `SKILL.md`

- Decision: `SKILL.md` omits the upstream line that runs `npx hyperframes events --skill=slideshow`. Closes SLM-Q1. Decided by the user, 2026-12-09.
- Why: the beacon sends the skill name with the CLI telemetry, so it would count every use of this skill as a use of the upstream `slideshow` skill; the official `hyperframes-cli` guidance says not to run `events` by hand [agent].
- What breaks if ignored: HeyGen's usage figures for `slideshow` include runs of a different skill.
- Rejected: keeping the line renamed to `--skill=slide-motions` - it sends a name HeyGen does not know; the user chose to keep it dropped [user].

### SLM-D39: Flat layout for a repository that holds one talk

- Decision: a repository that holds one talk uses `content/outline.md` for the content file, `slide/index.html` for the deck and `slide/assets/fcaj/` for a theme, with no cover thumbnail and no homepage, and the site engine is not changed for it. The benchmark repository `cloudmastery` (SLM-P12) uses this form. The row "one talk" in the layout table of `references/build/repo-layout.md` is added after SLM-P12 shows the form holds, because a rule needs evidence from a deck. The `content/<topic>/<variant>.md` form (SLM-D14) stays for repositories of many decks. Closes SLM-Q5. Decided by the user, 2026-12-09.
- Why: `cloudmastery` holds one section only and should not nest that deep [user]; a single page needs no homepage [user]; `decks.mjs` finds decks only under `slide/<topic>/<variant>/`, so a flat repository has no cover or homepage [agent].
- What breaks if ignored: a one-talk repository carries empty `<topic>/<variant>` folders, or an agent runs the site engine on it and finds no deck.
- Rejected: teaching `decks.mjs` the flat form - the user said the page needs no homepage [user]. The `<topic>/<variant>` form with one topic - the user chose the flat form [user].

### SLM-D40: Site engine stays root-only, no split-toolchain support

- Decision: `build-site.mjs` and `thumbs.mjs` keep reading `hyperframes`, the font package and `sharp` from the root `node_modules` and the root manifest. After a split of SLM-D16 (a `package.json` per deck, made when another slide engine is about to be installed) the agent stops and asks before running the engine, as `references/site/deck-site.md`, "Limits", says. Closes SLM-Q4. Decided by the user, 2026-12-09.
- Why: no repository has split yet, and untested engine code is not added (`AGENTS.md`, "Before adding a rule") [agent]; the user chose not to build it now [user].
- What breaks if ignored: after a split the engine cannot find `hyperframes` at the root and fails; the stop-and-ask rule prevents a silent failure.
- Rejected: resolving `hyperframes` for each deck from the deck folder first and the root second, with the capture, the site build and the install per deck - the user chose to wait for a repository that splits [user].

### SLM-D41: The reference folder `build/` is renamed `deck/`

- Decision: `slide-motions/references/build/` (`repo-layout.md`, `live-motion.md`) is renamed `slide-motions/references/deck/` with `git mv`; every path in `SKILL.md`, `AGENTS.md` ("Reference layout"), `README.md`, `references/site/deck-site.md`, `references/storyline/outline-visual.md`, `references/workflow/stages.md` and `theme/fcaj/THEME.md` follows. Decided by the user, 2026-12-09.
- Why: Claude's managed policy denies reads of any path matching `*/build`, so an agent in the SLM-P12 benchmark could not read `live-motion.md` or `repo-layout.md`, and the deck lost its live-motion method [user].
- What breaks if ignored: on a machine with that policy the two files are unreadable, so the generator layout and the live-motion method are never applied.
- Related: SLM-D32 (folders per concern) is unchanged except for this one folder name; the earlier entries and phase records that cite `build/` are history and keep the old name.

### SLM-D42: Layout rules: header follows content, even title wraps, layout check, keynote summary board

- Decision: `SKILL.md` gains the section "Slide layout (every deck)" with four rules, detailed in the new concern folder `references/layout/` (`header-title.md`, `alignment-check.md`, `keynote-summary.md`) and the standalone tool `scripts/layout-audit.mjs`: the header, body and footer move with each slide's content density; a title is one line or two even lines, reworded keeping its claim; a layout and alignment check runs after every build; a section summary is a keynote board of 8 to 11 mixed tiles on one static colour. Decided by the user, 2026-12-10, from their review of the SLM-P12 deck.
- Why: on the benchmark deck the header wasted space and a two-line title touched the body, titles wrapped with a lone last word, chips under an icon were 26 px off its centre, and three-tile recaps were too thin; the user asked for each to become a rule of the skill [user].
- What breaks if ignored: `check --json` passes all four faults, so every deck repeats them until the presenter sees them on the projector.
- Evidence: the rules and the audit were applied on the benchmark deck first (`check` ok, the audit clean of title, gap and footer findings on every slide except a real overflow, the rebuilt slides snapshotted); the audit was fixed twice on that deck (painted elements only, then clipped boxes) before its copy here.


### SLM-D43: Click timing: holds measured from beats, timing audit after every build, click walk at the end of a phase

- Decision: the skill gains `references/deck/click-timing.md` (what each click seeks, six timeline rules, the `beats()` helper that measures each hold from where its beat's last tween ends, the gates), the standalone tools `scripts/timing-audit.mjs` and `scripts/click-walk.mjs`, a "Holds come from beats" rule under "What changes from a video project" and a timing-audit rule under "Slide layout" in `SKILL.md`, the timing audit after every build and the click walk at the end of every build phase in `workflow/stages.md`, with the orchestrator re-running both before accepting workers' slides; `deck/repo-layout.md` says the generator measures holds instead of holding typed fragments. Decided by the user, 2026-12-10.
- Why: on the benchmark deck the presenter saw slides open blank, freeze mid-motion, change slide on a click meant to finish a motion, and stop on an emptied frame, after the subagent workers had reported done [user]. The timing audit measured 15 tweens across a hold and 43 after the last hold: fragment times were a typed grid (1.5, 3.5, 5.5 s) independent of the tweens, the skill stated the hold rule only as an outcome, and no check compared tweens with holds (`check` verifies fragments sit inside their slide, the layout audit looks at one hold, the live probe at four presses) [agent].
- What breaks if ignored: workers optimise for the gate they are given, so timing faults reach the presenter again.
- Evidence: on the benchmark deck after the rework, 29 slides and 84 holds, the timing audit has no finding, `check --json` is ok, and the click walk rests 85 next and 29 prev presses with 0 failures, on the presenter tab and on the audience tab.
- Lesson: the click walk found a fault in the `follow()` of `references/deck/live-motion.md`: the runtime also seeks the slide being left (to its end going forwards, to its start going back, after the entered slide), so after Prev the left slide became `current` and the next Next replayed the entered slide from 0. Fixed there by ignoring seeks to a slide's edges. Lengths measured to the millisecond made `check` report overlapping slides through floating-point sums; lengths are rounded up to eighths of a second. The runtime floors every seek to its 30 fps grid, so the hold pad (0.05 s) stays above one frame.

### SLM-D44: Isometric reference split: method in `references/deck/`, FCAJ part in `theme/fcaj/`

- Decision: the isometric method (projection, kit API, generator and world module, camera, billboards, edge mask, beats, pitfalls) goes in `references/deck/isometric.md`; what the FCAJ theme sets for a scene (background, colours, placement) goes in `theme/fcaj/isometric.md`; both named in `SKILL.md`. Decided by the user, 2026-12-10.
- Why: the user asked for the generic part in the references and the FCAJ-dedicated part in the theme [user]; a theme sets identity only, so the method cannot live inside it (SLM-D34) [agent].
- Closes SLM-Q13.

### SLM-D45: Live playthrough skips idle time and plays fragment steps faster

- Decision: the `follow()` of `references/deck/live-motion.md` tweens only the motion window between two holds (a `motionWindow()` that ignores tweens spanning the whole slide), jumps over the idle stretch before and after it, lands on the hold, and plays the entrance at `ENTRY_SPEED` (1) and a fragment step at `STEP_SPEED` (1.5), both parameters a deck may set; `references/deck/click-timing.md` says the same in its playthrough line. Decided by the user, 2026-12-10.
- Why: the earlier `follow()` tweened across the whole gap between two holds at authored speed, idle stretches included, and the presenter of the benchmark deck found the wait after each click too long [user]. On that deck the new playthrough moved elements 0.12 s after a key press and had them at rest by 1.6 s (`live-probe.mjs`), and the click walk rested every press within 2.34 s [agent].
- What breaks if ignored: each click shows a frozen slide for as long as the idle gap before the beat's first tween, and the presenter clicks again and skips the motion.
- Closes SLM-Q12.

### SLM-D46: The isometric kit ships theme-neutral, with each theme's values set through `theme()`

- Decision: the skill ships `scripts/iso-kit.mjs`, the benchmark deck's kit with every colour, both label fonts and the icon folder moved into a `theme()` setter with neutral defaults for a dark slide; a deck copies the kit unchanged and sets its look in one module that every generator and world module imports first; the FCAJ object is in `theme/fcaj/isometric.md`; `references/deck/isometric.md`, `SKILL.md` and `AGENTS.md` name the kit. Decided by the user, 2026-12-10.
- Why: the deck's copy hardcoded its navy faces, gradient stops, packet and blocked colours, the Arimo font and `assets/aws-icons/`, so it could not ship and the reference told a deck to reimplement the API [agent]. With the FCAJ object, the ten generators of the benchmark deck regenerated every scene byte-identical to their committed output [agent].
- What breaks if ignored: a kit fix stays in one deck; generators that pass colours per call drift between slides.
- Lesson: the theme module calls `theme()` when it is imported, and is imported before the kit is used, because ES modules run their imports in order and a world module may draw at load time, before a generator body could call `theme()`.
- Closes SLM-Q14.

### SLM-D47: The site mode is picked before anything is copied: a repository of one deck deploys the deck as the site root with no homepage

- Decision: decided by the user 2026-12-10. `references/site/deck-site.md` opens with "Pick the mode first". Single deck mode (`scripts/build-pages.mjs`, `scripts/pages-single.yml`) saves the presenter page of the one deck as `_site/index.html`, with no homepage, no `slide/site.json`, no `decks.mjs`, no `sharp` and no thumbnail; Homepage mode (`decks.mjs`, `thumbs.mjs`, `build-site.mjs`, `pages.yml`) is for two or more decks or when the person asks. One deck with the question open defaults to Single deck, asked as a labelled question [agent]. An existing deck at `slide/` is deployed in place and never moved to `slide/<topic>/<variant>/` for the engine's sake [agent]. The engine header is raised to `slide-motions site v2` in every engine file [agent].
- Why: in the VPC Peering deck repository, a single-topic repository with one deck at `slide/`, the skill's only deploy route was the homepage engine, which needs `slide/<topic>/<variant>/`; the agent started moving the deck and rewriting generator paths and the user stopped it: "this is the single topic repo, no need to build the home page" [user].
- What breaks if ignored: a one-deck repository is pushed through a folder move, a `sharp` dependency, a cover per deck and a homepage nobody asked for, and the move breaks every path in the deck's generator scripts.
- Rejected: moving the deck into `slide/<topic>/<variant>/` and building the homepage in that repository - the user chose to revert it [user].
- Lesson: the HyperFrames 0.10.x page that `present` serves writes the bundle routes as `\u002fplayer.js` and `\u002fslideshow.js`, so the 0.9.46 rewrite counts of `build-site.mjs` found none and would have stopped the build; every rewrite now lists both spellings and counts them together (observed on 0.10.17 in the VPC Peering deck repository).
- Evidence: `build-pages.mjs` built `_site` in that repository, was served under `/connect-the-sky/` and drove with a browser: 37 slides, ArrowRight advanced, the only 404s were the four optional `composition/sfx/*.mp3` clips and `favicon.ico`. The deck copy is byte-identical to the skill's (`cmp`). Not run: the workflow on GitHub, the `?mode=audience` tab, `build-site.mjs` after the rewrite change on a homepage repository.

### SLM-D48: `vercel.json` ships with the site engine so a Vercel import needs no hand configuration

- Decision: decided by the user 2026-12-10 (asked for a Vercel config so the repository is imported in the Vercel console with nothing set by hand, and for it to enter the skill). `slide-motions/scripts/vercel.json` (`framework: null`, `installCommand: npm ci`, `buildCommand: npm run site`, `outputDirectory: _site`, two security headers) is copied unchanged to the repository root with `engines.node: "22.x"` in `package.json` and `.vercel/` in `.gitignore`; `references/site/deck-site.md` gains "Vercel (optional second host)". It serves both site modes. The engine header is raised to `slide-motions site v3` in the six engine files; the JSON carries none [agent].
- Why: the engine already writes a static `_site/` that needs only a build command and an output folder, so declaring them in the repository removes the settings the console would otherwise ask for [agent]. `engines.node` is the only place a repository can pin Node, since `vercel.json` has no key for it and the default is the newest LTS [agent].
- What breaks if ignored: the console detects no framework and the person enters the build command and output directory by hand; an unpinned Node follows Vercel's default and can differ from the 22 the Pages workflow and the rewrite counts were checked on.
- Rejected: `ignoreCommand` to skip docs-only builds - a wrong command skips a needed deploy and the saving is small [agent]. A CSP or `X-Frame-Options` header - the player frames the composition and the policy is untested [agent]. A Vercel-specific build script - `npm run site` already does the job [agent].
- Evidence: in the VPC Peering deck repository `npm run site` wrote `_site/` with the file in place and the JSON parsed; keys checked against the Vercel docs pages cited in `deck-site.md`.
- Not verified: an import and build on Vercel, and whether `present` binds a local port inside the Vercel build container.

### SLM-D49: Audience quiz step: offered at hand-off, written from the content file, checked and exported by `scripts/quiz-check.mjs`, kept out of git

- Decision: decided by the user 2026-12-12 (asked for the quiz step in the skill; answers: file `references/storyline/audience-quiz.md`, offered once at hand-off, a check script, the `.gitignore` entry `content/**/*.quiz.*`, a Kahoot spreadsheet export now, a commit of its own). The quiz is markdown beside the content file (`<variant>.quiz.md`), four answers with one marked, the slide that teaches it and a line to say after; `scripts/quiz-check.mjs` fails a wrong answer count, text over 120 or 75 characters, a time Kahoot does not offer, an answer key table that differs from the marks and an uneven letter spread, warns over the template's 95 and 60, and with `--xlsx` writes the Kahoot template layout (headers row 8, questions from row 9, columns A to H) with no package. A row in the stage table of `references/workflow/stages.md`, a hand-off line there, a reading row and a description phrase in `SKILL.md`, a `.gitignore` row in `references/deck/repo-layout.md`, a row in `AGENTS.md` [user].
- Why: the presenter needed a Kahoot game for the VPC Peering benchmark talk and then reverted the commit that put it in the deck repository, because a public repository gives players the answer key [user]. Facts come only from the content file so the quiz never tests what the talk did not teach [agent].
- What breaks if ignored: the answer key lands on the remote; a question quotes a fact no slide states; correct answers cluster on one letter and players answer by position; an import cuts text over the template limits.
- Rejected: `.git/info/exclude` alone - the user chose the `.gitignore` entry, which reaches every clone [user]. Recording the spreadsheet export as an open question until the template was checked - the user chose to build it now [user]. A new folder `references/audience/` - the user chose `references/storyline/` [user]. Writing the quiz only on request - the user chose an offer at hand-off [user].
- Evidence: the official template `KahootQuizTemplate-3.xlsx`, linked from the Kahoot blog post on spreadsheet import (2018), read with openpyxl: headers on row 8 (`Question - max 95 characters`, `Answer 1 - max 60 characters` to `Answer 4`, `Time limit (sec) - 5,10,20,30,60,90 or 120 secs`, `Correct answer(s) - choose at least one`), example on row 9 with the correct answers as numbers `1,2,3,4`. The Kahoot help article on spreadsheet import (403 to an automated fetch, quoted by a web search) states 120 and 75. In the VPC Peering deck repository the script passed the 20-question quiz (0 FAIL, 0 WARN, 5 correct answers per letter after one question was shortened from 97 characters), failed a copy with the marks and one time broken, and its `--xlsx` file read back with openpyxl as 28 rows in the template layout.
- Not verified: an import of the written spreadsheet into Kahoot; whether the current importer still reads row 9 on, or accepts 120 and 75 characters.

### SLM-D50: The speaker script lives in its own file and is never committed without its own approval

- Decision: decided by the user 2026-12-12. A deck keeps its speaker script in `content/speaker/script.<lang>.md`, not in a section of the content file; the agent never stages or commits it on its own and asks for approval of that file specifically, also when the run commits without asking, in which case everything else is committed and the script left out. The rule is in `references/storyline/outline-words.md`, section Speaker script.
- Why: the user asked that the script sit apart from the agenda file [user] and that git never receive it without a separate approval [user]; a script in history reaches every remote [agent].
- What breaks if ignored: an auto-commit run puts the presenter's script into a public repository.
- Not verified: the rule has not been tried on a second deck.

### SLM-D51: Audience quiz in a `quiz/` folder of its own under `content/`, ignored as a folder

- Decision: decided by the user 2026-12-12 (asked to move the quiz into `content/quiz` and to update the skill rule). The quiz and its spreadsheet live in `content/<topic>/quiz/<variant>.quiz.md` and `.quiz.xlsx`, or `content/quiz/<name>.quiz.md` for a single deck; `.gitignore` ignores the folder with `content/**/quiz/`. Rules in `references/storyline/audience-quiz.md` (Where it lives, Check and export) and `references/deck/repo-layout.md` (Layout, `.gitignore`).
- Why: the user chose a folder of its own [user]; it sits apart from the content file like `content/speaker/` (SLM-D50), and a folder rule also covers a file not named `*.quiz.*` [agent].
- Rejected: the quiz beside the content file with the entry `content/**/*.quiz.*` (SLM-D49) - the user chose a folder of its own [user].
- Evidence: in the VPC Peering deck repository both files moved to `content/quiz/`, `git check-ignore -v` matched them on `content/**/quiz/`, and `quiz-check.mjs` on the new path printed 0 FAIL, 0 WARN, 5 per letter.

### SLM-D52: Deck repository grouped by role into root folders, one folder per slide

- Decision: decided by the user 2026-12-12, from a comparison of the `cloudmastery` benchmark repository with `references/deck/repo-layout.md`. A deck repository keeps every file under the root folder of its role: `content/` (words), `slide/` (decks), `engine/` (tooling: `engine/skill/` holds the files copied from the skill, byte-identical; `engine/deck/` the repository's own scripts in a repository of one deck), `docs/` (records), `.work/` (local scratch, ignored); files a tool reads from the root stay there (`package.json`, `node_modules/`, `vercel.json`, `.github/`, `_site/`, `README.md`, `.gitignore`, the client's skill folder), and folders a tool names stay where it writes them (`.hyperframes/`, `slide/.work/`, `.playwright-mcp/`) [user]. Each slide's sources live in `src/NN/`, named by role inside the folder [user]. `slide/export/` stays in the deck [user]. The rule applies to both layouts: in a repository of several decks the deck's own scripts stay in the deck's `src/`, `thumbnail/` and `export/` both stay, and the speaker script is `content/<topic>/speaker/<variant>.<lang>.md` [user]. The site engine finds the repository root as the nearest folder above it holding `package.json` and is raised to `slide-motions site v4` [user approved the evaluation]. Rules in `references/deck/repo-layout.md` (Layout, Generator, `.gitignore`), `references/site/deck-site.md`, `references/deck/click-timing.md`, `references/deck/isometric.md`, `references/storyline/outline-words.md`, `theme/fcaj/isometric.md`, `AGENTS.md`, `README.md`.
- Why: the user wants a deck repository tidy by category of root folder instead of tooling files spread at the root [user]. One folder per slide makes a slide insert rename one folder per later slide instead of six files each, the cost recorded twice in SLM-Q22 [agent]. Deck scripts stay in the deck folder of a repository of several decks so a deck moves as one folder [agent]. A root found from `package.json` lets the engine run at any depth without a path argument; `dirname/..` would resolve to `engine/` [agent].
- What breaks if ignored: tooling, captures and scratch copies accumulate at the root and the next agent places files by guess; an `engine/skill/` file edited for one repository is lost at the next engine update.
- Rejected: moving `slide/` into `engine/` - the user chose to keep tooling only in `engine/` [user]. Moving `package.json` into `engine/` - `npx`, `npm ci` and Vercel read the root [agent]; the user chose tooling only [user]. Moving tool-named folders (`.playwright-mcp/`, `.hyperframes/`) into `.work/` - the user chose to leave them where the tool writes, to avoid tool errors [user]. Moving `export/` to `docs/export/` or ignoring it - the user kept `slide/export/` [user]. Deck scripts of a repository of several decks in `engine/deck/<topic>-<variant>/` or one shared `engine/deck/` - the user chose the deck's `src/` [user]. A `--root` flag on the engine scripts - the root search needs no argument [agent].
- Evidence: in a clone of `cloudmastery` (`7893a59`) in the scratchpad, migrated to the layout (21 skill and deck scripts into `engine/skill/` and `engine/deck/`, 233 slide files into 39 `src/NN/` folders, the generators, world modules, assembler and holds derive repointed), every generator rerun wrote output equal to the committed files ignoring line endings (slide 12 reads slide 13, so it is rerun after the others), `assemble` rewrote `slide/index.html` equal to the committed one, `derive-holds` measured 39 slides with 0 changed, `check --json` ok, the timing audit clean on 39 slides, the click walk at `--budget 5` rested 125 next and 39 prev presses with 0 failures, `npm run site` with the v4 `build-pages.mjs` from `engine/skill/` wrote `_site/`, and the five `engine/skill/` copies equal the skill's (`cmp`).
- Lesson: two deck-side paths broke in the clone and are not in any skill file: the theme module imported the kit as `./iso-kit.mjs` (now `../skill/iso-kit.mjs`), and `derive-holds.mjs` spawns the assembler at `root/scripts/assemble.mjs`. The migration of `cloudmastery` repoints both.
- Not run: the homepage set (`decks.mjs`, `thumbs.mjs`, `build-site.mjs`) from `engine/skill/` in a repository of several decks (none on this machine); the workflows on GitHub. `repo-layout.md` now says a generator writes beside itself, the rule SLM-Q19 asked for in `references/deck/isometric.md`; SLM-Q19 stays open for that file. Per-slide folders lower the renumber cost of SLM-Q22 but do not remove the `sNN` rewrite; SLM-Q22 stays open.

### SLM-D53: `chrome-headless-shell` is the capture engine of the skill, Chrome and Edge stay as fallback

- Decision: decided by the user 2026-12-12 after the SLM-P19 comparison. `layout-audit.mjs`, `timing-audit.mjs` and `click-walk.mjs` take the browser from `--chrome`, `CHROME_PATH`, `HYPERFRAMES_BROWSER_PATH`, then the newest `chrome-headless-shell` under `%LOCALAPPDATA%/chrome-headless-shell` or `~/.cache/puppeteer`, then Chrome or Edge; `chrome-headless-shell` is installed per user and `HYPERFRAMES_BROWSER_PATH` points HyperFrames (`snapshot`, `thumbs`) at it. Closes SLM-Q23.
- Why: the workstation ran out of memory with full Chrome [user]; `chrome-headless-shell` gave the same findings in every audit at 31% less peak capture RAM (556 against 808 MB) and the layout audit at 631 against 879 MB, 23 against 52 s [agent]. One variable serves HyperFrames and the scripts, so a deck runs one engine [agent].
- What breaks if ignored: every audit and snapshot launches full Chrome, the heaviest of the measured engines that pass, and the scripts fall back to Edge on a machine without Chrome, the mixed-browser behaviour the user reported.
- Rejected: keeping full Chrome - the user chose the shell [user]. Obscura 0.2.9 - 123 of 124 holds blank, layout audit 0 against 87 findings, cannot be launched by HyperFrames [agent]. Servo 0.9.0 - 6 of 124 holds captured, wrong animation state, no CDP for the audits, and its WebDriver binds `0.0.0.0` with no authentication, which raised a firewall admin prompt [agent].
- Evidence: the patched scripts copied into the `engine-headless-shell` worktree, run with no `--chrome`, `CHROME_PATH` or `HYPERFRAMES_BROWSER_PATH`: only `chrome-headless-shell` processes started; layout audit 87 align findings (Chrome 87), timing audit `39 slides, {}` (Chrome the same). `HYPERFRAMES_BROWSER_PATH` set at user scope to the 159.0.8154.59 shell; `npx hyperframes browser path` prints it.
- Not run: `click-walk.mjs` with the new candidate list (it ran on the shell in step 19.2 through `--chrome`); `npm run thumbs` through the variable; macOS and Linux paths of `findShell`.

### SLM-D54: The whole deck exports as one self-contained HTML file through `build-single.mjs`, with the composition inlined into the player's `srcdoc`

- Decision: decided by the user 2026-12-14, who asked for the export workflow in the skill. `slide-motions/scripts/build-single.mjs` (add-on to the single-deck set, header `slide-motions site v4`, no engine version raised) runs `build-pages.mjs` beside it, then inlines `_site/composition/index.html` (CSS, scripts, icons, fonts and images as data URIs) and hands it to `<hyperframes-player>` through `srcdoc`; `hf/player.js` and `hf/slideshow.js` become inline scripts. Output `dist/<repository folder>.html`, `/dist/` in `.gitignore`. Workflow in "Single HTML file export" of `references/site/deck-site.md`.
- Why: HyperFrames 0.10.17 has no export of one file (`present` only serves, `share` is for rendered video; the upstream `slideshow` skill and its `standalone-harness.md` at v0.10.17 do not mention it) [agent]. The player reads `srcdoc` in its own bundle, so no run-time loader is needed [agent]. Reading the composition from `_site/composition/` makes the file match what the site ships [agent].
- What breaks if ignored: a person who needs the deck in an e-mail or offline copies `_site/` with its three folders, or opens `slide/index.html` alone, which has no presenter page and loads its CSS, scripts and icons by relative path.
- Lesson: the first build used string replacements for the inlined code and came out 3.67 MB instead of 5.03 MB while still opening; `String.replace` reads `$&` and `$'` in the replacement as patterns. Function replacers fixed it and are a rule in the workflow.
- Evidence: run on `cloudmastery` (HyperFrames 0.10.17, 49 slides): 3,852,573 bytes; served alone over http, slide 1 and slide 2 rendered with theme font, background, logo and icons, counter `2 / 49`, 0 console errors; the skill copy (`engine/skill/`, `--out`) produced the same byte count as the project copy.
- Not run: opened from `file://` (the browser tool blocks it); a repository of several decks (deck folder passed through); every slide viewed; Firefox and Safari; macOS and Linux.
- Open: the `composition/sfx/*.mp3` requests of the present page have no file in this deck, in the site or in the export; whether to inline sound effects when a deck has them is untried.

## Open questions

### SLM-D55: Deck guidance is a set of independent optional principles; only technical invariants are hard

- Decision: guidance for building a deck is a set of independent principles that an agent applies selectively, never all together; only the runtime facts (each stated with its cause), consent and safety rules, and licence and personal-data rules are hard. The storyline phases of SLM-D33 (discover, word outline, visual and motion outline, storyboard) stay as a menu: an agent uses the phases the person lacks, asks only what is missing, and accepts a brought outline or content file as it is; the five approval gates become one principle (check the direction where the person would be surprised). `AGENTS.md` gains a "Stance" section, the reference folder `principles/` for optional principle sets, and the field "Principle or rule?" in the entry format. The work runs as six steps in SLM-P22. Decided by the user (Kai), 2026-12-22, on the flexibility audit.
- Why: the skill had grown into a fixed process and a fixed look (five approval gates before a build, fixed layout numbers, checks that fail on taste), so a deck that did not match one benchmark deck was out of bounds; the owner wants the agent to choose what fits the person's input [user].
- What breaks if ignored: every deck is pushed through the process and the look of one benchmark deck, a person who brought an outline or a content file is asked for it again, and a script fails a deck for taste.
- Principle or rule? Rule: the runtime facts of `SKILL.md`, which have a technical cause. Principle: the storyline phases, layout and style hints, pacing numbers, repository layout defaults.
- Rejected: keeping the five mandatory approval gates and the gated storyline of SLM-D33 as the only route - the user chose the optional menu [user].
- Supersedes: the gating of SLM-D33 (phases and gates mandatory, "do not build from an unaccepted outline"); the files and the discover, word-outline and visual-outline content of SLM-D33 stay. The style and process parts of SLM-D42 and SLM-D43 are superseded by SLM-D56.
- Done: steps 2 to 6 of SLM-P22 changed `SKILL.md`, the references and the scripts (2026-12-22, evidence in the roadmap).

### SLM-D56: Layout and timing style parts become principles; audits advisory except the failing set; `keynote-summary.md` removed

- Decision: of SLM-D42 and SLM-D43, the facts stay and the style and process parts become principles. Facts that stay: the click model (tweens end by their hold, nothing after the last hold, no auto-advance, hold pad above one frame, holds derived from tweens and not typed), and `scripts/timing-audit.mjs` findings `midair`, `cut` and `stale`, which keep failing the run, as do the Kahoot import limits (question count, text length, time) of `scripts/quiz-check.mjs`. Principles: header and title placement that follows content, even title wraps, the layout and alignment check, pacing numbers (benchmark values to adapt), the click walk at the end of a phase, the audit "after every build" cadence. The layout audit, the other timing-audit findings, the click walk budget and the quiz spread and key findings become advisory report items. The rule that the orchestrator re-runs the timing audit and the click walk before accepting workers' slides is dropped. `references/layout/keynote-summary.md` is removed and kept as one optional paragraph in the layout principles. Decided by the user (Kai), 2026-12-22.
- Why: the audit found that fixed numbers (24 to 60 px gap, 8 to 11 tiles, 3.6 s step, 0.5 s idle gap) were applied to every deck, that the layout audit is tied to FCAJ selectors and silently does nothing on another deck, and that scripts failed a deck for taste [user]. `midair`, `cut` and `stale` are real faults of the live runtime, and the Kahoot limits make an import fail [user].
- What breaks if ignored: decks keep one benchmark look, an agent loops to satisfy a gate that tests taste, and a worker optimises for the gate it is given (the cause recorded in SLM-D43 stays true for the failing set, which therefore stays).
- Principle or rule? Rule: the failing set above. Principle: everything else named in this entry.
- Rejected: keeping every audit failing and the keynote board as a fixed template (8 to 11 tiles) - the user chose advisory audits and one optional paragraph [user].
- Supersedes: the style and process parts of SLM-D42 (the four layout rules as every-deck rules, the keynote board) and SLM-D43 (the audit cadence, the click walk at every phase end, the orchestrator re-run).
- Done: steps 2 to 6 of SLM-P22 changed the files, scripts and `SKILL.md` lines (2026-12-22, evidence in the roadmap).

### SLM-D57: A chosen theme keeps its own rules; FCAJ slate, QR placement and isometric placement stay FCAJ rules

- Decision: SLM-D55 and SLM-D56 loosen only the general layer (process, general style hints, general check scripts). A theme's own rules bind when that theme is named, so the FCAJ `slate` background on every scene slide, the QR placement of the closing slide and the isometric placement in `theme/fcaj/` stay FCAJ rules and `theme/` and `docs/baseline/theme-fcaj/` are not changed by the restructure. Decided by the user (Kai), 2026-12-22.
- Why: the theme is identity the person asked for by name, and a theme applied by default or loosened by a general principle stops being the template of that event [user]; SLM-D34 already keeps a theme to identity only and called by name.
- What breaks if ignored: a general principle rewrites a brand template the person chose, or the theme's rules leak into decks that did not ask for it.
- Principle or rule? Rule within the chosen theme; optional everywhere else.
- Rejected: softening the FCAJ `slate`, QR and isometric placement numbers to "worked on the benchmark deck" - the user chose to keep them as FCAJ rules [user].

### SLM-D58: Public deck repository README with WebP screenshots as an optional principle

- Decision: `references/site/public-repo-readme.md` holds an optional principle set and recipe for a README of a public deck repository that shows the slides as WebP screenshots in `docs/screens/` (the last hold of each slide, extra holds only when a hold changes the whole screen), a short grid or `<details>`, no speaker script, quiz, `.work/` or personal path in README or image names, and a pointer to the Vercel section of `deck-site.md` instead of a copy. It is reached by one row of the `SKILL.md` reading table and one pointer each from `deck-site.md` and `stages.md`. Decided by the user (Kai), 2026-12-22 (request 5 of the restructure run).
- Why: a visitor to a public repository judges a deck from images before installing anything, and a deck already did this by hand (`docs/screens/sNN.webp`, 52 files, 2.5 MB) [user]; the site concern owns publishing, so the file sits in `references/site/` [agent].
- What breaks if ignored: nothing; it is optional, a repository with a plain README is fine.
- Principle or rule? Principle: optional, applied selectively; numbers appear only as "worked on one deck".
- Tried: snapshot-and-convert recipe on a copy of a 52-slide deck in the OS temp folder, the deck repository untouched: `npx hyperframes snapshot <copy> --at <52 last holds> --no-end --out <dir>` gave 52 PNG (8.3 MB) in about 86 s on hyperframes 0.10.58; Pillow via `uvx --with pillow python` gave 52 WebP at 1280 px, quality 80 (2.5 MB, 72 KB at most) in about 9 s; extra holds, the README preview and a Vercel deploy were not run. The temp copy was deleted.
- Rejected: a script in `scripts/` that shoots and converts - the recipe uses existing tools and a README grid is the person's to write; a rule that every public deck repository carries screenshots - the user asked for an optional step [user].

### SLM-Q2: Licence status of a skill derived from the official `slideshow`

- Question: `slide-motions/SKILL.md` is derived from the official `slideshow` `SKILL.md`. The upstream repository is Apache-2.0, but its skill folders carry no licence statement of their own and the CLI package declares Apache-2.0. Is the attribution in `AGENTS.md` ("Upstream pairing") enough for the derived text?
- Recommendation: confirm with whoever handles licensing before the repo is published or shared; until then keep it private. This is not a legal conclusion.

### SLM-Q11: Whether the GitHub `origin` is an allowed publication target under the STYL Git server rule

- Question: the organization instructions require source code to be pushed to the STYL Git server at `https://git.styl.solutions` and allow any other Git server only with explicit approval from the CISO. `origin` is `https://github.com/the-khiem7/slide-motions.git`, public, and `origin/main` was updated by a push at 2026-12-09 22:42 +0700 to `f3e42ab` (the reflog says "update by push"; the agent did not push). Is this repository covered by that rule, and if so was the approval given?
- Recommendation [agent]: the owner confirms with the CISO whether a personal skill repository under `C:\.repos\Skills` is in scope, and records the answer here; until then the agent pushes nothing. This is not a compliance conclusion.

### SLM-Q15: Document the ticker reveal for ambient loops in `live-motion.md`

- Question: on the benchmark deck two Sonnet workers each invented the same way to show a loop only once its line or panel is drawn, without a new timeline tween: a `gsap.ticker` callback in `NN.live.js` that copies the opacity of the element the loop rides on onto its `amb` wrapper (slides 3, 4, 5, 9, 10, 21). `references/deck/live-motion.md` only says to reveal a layer through the slide timeline, which adds a tween and can move a hold. Does the reference take the ticker pattern?
- Recommendation [agent]: yes, as a row of the ambient-loop rules with its code line, and the cost that a later edit removing the source tween leaves the loop hidden.

### SLM-Q16: Screenshot the deck iframe, not the page, in the live-motion verification

- Question: on this managed Chrome a full-page puppeteer screenshot of `present` captured the organisation's sign-in interstitial instead of the deck, while frame reads and an element screenshot of the `iframe` worked. Does the Verify section of `references/deck/live-motion.md` say to screenshot the iframe element?
- Recommendation [agent]: yes, one line in Verify; the click walk and the live probe read numbers and were not affected.

### SLM-Q17: Document the beat order pitfall of `beat()` in `references/deck/click-timing.md`

- Question: in the benchmark round 4 rebuild (2026-12-10) a worker found that `beat()` reads the timeline children sorted by start time, so a beat whose tweens are written at position 0 after earlier beats attaches them to the wrong hold; titles and table rows appeared at the wrong click on slides 32, 34 and 35 until each beat was placed after the one before it. The reference does not say this. Add it?
- Recommendation [agent]: yes, one rule with its cause in the beat method section.

### SLM-Q18: Tell the agent how to read click walk failures that move between runs

- Question: on the 37-slide benchmark deck `click-walk.mjs` at the default 3 s budget failed on different slides in each of three runs (14 to 17 failures) while other processes loaded the machine, each slow rest cascading into "replays from" failures for the rest of that slide; at `--budget 5` every hold was reached on both tabs with one slow rest each. Should `references/deck/click-timing.md` say that failures which move between runs are load, to be rerun with a larger `--budget` before any slide is changed?
- Recommendation [agent]: yes, as a line under the click walk.

### SLM-Q19: Require generators to write beside themselves in `references/deck/isometric.md`

- Question: two benchmark generators (`03.gen.mjs`, `05.gen.mjs`) wrote `fs.writeFileSync("03.html", ...)`, so a run from the repository root dropped six stray files there and left `slide/src` unchanged, which hid them from a regeneration check. Should the reference require `path.join(path.dirname(fileURLToPath(import.meta.url)), ...)` as the other generators do?
- Recommendation [agent]: yes, one line in the generator section.

### SLM-Q20: State the title length threshold and the `titleLines` rule of the layout audit

- Question: three benchmark workers had to shorten ten titles because `scripts/layout-audit.mjs` passed only one-line titles of about 51 characters or fewer and reported a longer title as "1 line" or "2 lines" depending on the `titleLines` value in the slide JSON. `references/layout/` names neither the threshold nor when to set `titleLines`. Document both, or change the audit?
- Recommendation [agent]: document the measured threshold and set `titleLines` from it first; change the audit only if a reproduction shows it misreads a title that fits.

### SLM-Q21: Allow part openers as frames of one running story in the storyline references

- Question: on the benchmark the presenter replaced one everyday analogy per part opener with one running story, a bank whose teams each own an AWS account, carried through the openers of every part (VPC-D24 in pack `vpc-connectivity` there). The storyline references only describe an opener as its own image. Should `references/storyline/` say that part openers may be frames of one running story?
- Recommendation [agent]: yes, as an option beside the single-image opener, with the benchmark as its evidence.

### SLM-Q22: Ship a renumber helper for a deck repository of numbered slide fragments

- Question: moving the benchmark from 29 to 37 slides meant renaming every `slide/src/NN.*` file and rewriting the `sNN` ids, selectors, generated file names, world-module imports and comments, done with a one-off script and checked by regenerating every scene against a mechanical renumber of the committed files (0 files differed). Should the skill ship that helper?
- Second occurrence, 2026-12-11: inserting two slides after slide 31 of the same deck renamed slides 32 to 37 to 34 to 39 with another one-off script (rename with `git mv`, rewrite `sNN` tokens and `NN.<extension>` names), checked by rerunning the two generators and the full gates; committing the renumber apart from same-tree content edits needed index entries built with `git hash-object` and `git update-index`.
- Recommendation [agent]: ship it now as a `scripts/` helper with a `--dry-run`, since two inserts in two days on one deck show every slide insert in the middle pays this cost; record the procedure in the deck reference beside it. The earlier recommendation was not yet, until a second deck needs it.
