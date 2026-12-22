---
baseline_schema: "3.0"
pack: "slide-motions"
document: "introduction"
status: "active"
updated: "2026-12-22"
code_ref: "uncommitted"
---

# slide-motions - Introduction

## Scope

One agent skill, `slide-motions`: build a HyperFrames slideshow that presents live, with motion that plays in the presented deck. It is a wrapper over the official HyperFrames skills from https://github.com/heygen-com/hyperframes (rules verified at tag `v0.9.41`): Step 0 finds the installed `slideshow`, `hyperframes`, `hyperframes-cli`, `hyperframes-registry` and `media-use` skills, installs them with the person's approval when missing, and layers the live-motion rules on top. It also runs the project around a deck: brainstormed content and script, one folder per content file, a shared toolchain, `.gitignore` and a README listing every deck, a cover thumbnail per deck, and a GitHub Pages site: the deck itself for a repository of one deck, a homepage of all decks for several. Out of scope: video rendering guidance, upstream authoring guidance, and the FireHydra deck itself.

## Current truth

| Claim | State |
|---|---|
| Repo `C:\.repos\Skills\slide-motions` on `main`, public `origin` `the-khiem7/slide-motions`; `origin/main` equals `f3e42ab` (reflog: updated by push 2026-12-09 22:42 +0700, not by the agent); working tree clean; whether `origin` is an allowed target is open, SLM-Q11 | observed 2026-12-09 |
| `references/site/deck-site.md` and the engine files in `slide-motions/scripts/` hold the cover capture, the homepage, the captured `present` shell and the Pages workflow (SLM-D23 to SLM-D31); the site mode is picked first and a repository of one deck deploys as the site root with `build-pages.mjs` and `pages-single.yml`, no homepage (SLM-D47); `SKILL.md` Step 1 and the reading table reach them | implemented 2026-11-15, single-deck mode 2026-12-10, uncommitted; run in S4, in a fresh scratch repository and, single-deck, in the VPC Peering deck repository; no deploy to GitHub observed; a split toolchain is not supported (SLM-D40) |
| A deck repository groups its files by role into `content/`, `slide/`, `engine/` (`skill/` copies, `deck/` own scripts), `docs/` and `.work/`, one `src/NN/` folder per slide, the site engine at `slide-motions site v4` finding the root from `package.json` (SLM-D52); `cloudmastery` itself is not migrated yet | implemented 2026-12-12, uncommitted; run on a clone of `cloudmastery`, the homepage set not run |
| `slide-motions/SKILL.md` is a wrapper: Step 0 (identify client, resolve plugin or standalone official skills) plus the layer over `slideshow` - root clock, single-file runtime include, frozen CSS transitions, mid-point rest frame, `present` serving the raw root `index.html`, run from the parent folder - and a reading table into the official skill folders | implemented, static checks 2026-11-14 |
| `references/upstream/resolve.md` holds Step 0 in full: client, search locations, mode | implemented, static checks 2026-11-14 |
| `references/upstream/install.md` holds the install routes per client and scope, asked before running, and the fallback when a plugin source is blocked by policy (SLM-D11) | implemented; in Claude Code 2026-11-14 the plugin route failed on an enterprise policy block and the standalone project route `npx skills add ... --agent claude-code -y` installed the four skills; other routes not run |
| `references/deck/live-motion.md` holds the playthrough and ambient-loop method built for the FireHydra deck | implemented |
| The repository holds no copy of an official file; `slide-motions/SKILL.md` is derived from the official `slideshow` `SKILL.md`; the paired upstream version is the frontmatter field `metadata.upstream-hyperframes-version` and `AGENTS.md` records the source and update procedure | implemented |
| Neither `hyperframes` nor `slideshow` is installed on this machine (Claude, agents and Gemini skill stores, plugin list) | observed 2026-11-14 |
| The FireHydra vendor copies `.agents/skills/slideshow` and `.claude/skills/slideshow` equal the committed v0.9.41 | implemented |
| `references/workflow/stages.md`, `references/storyline/discover.md`, `references/storyline/outline-words.md`, `references/deck/repo-layout.md` and `SKILL.md` Step 1 hold the deck project workflow (split from `project-workflow.md` by SLM-D32 on 2026-12-09); `SKILL.md` keeps every slide on the main line (SLM-D12), unique SVG defs ids per slide (SLM-D18) and accepts `composition_file_too_large` (SLM-D17) | implemented 2026-11-15; rules observed on the vLLM deck in `C:\.repos\Personal\S4`; the toolchain split (SLM-D16) not run |
| `references/storyline/` runs a brainstorm as three phases: discover with story angles, word outline in revision rounds, visual and motion outline with a storyboard (SLM-D33); the gating is superseded by SLM-D55 and the phases are a menu in `workflow/stages.md` and the storyline files (SLM-P22 steps 2 and 4) | implemented 2026-12-09, uncommitted; not yet run on a talk (SLM-P12) |
| Deck guidance is a set of independent optional principles an agent applies selectively; only the runtime facts, consent and safety, licence and personal-data rules are hard, and a chosen theme keeps its own rules (SLM-D55 to SLM-D57); `AGENTS.md` states it in "Stance". `SKILL.md` is a router plus "Runtime facts" with their causes, `references/principles/` holds independent principle sets, the layout, storyline, deck and site references read as defaults, menus or advice, and the audit scripts fail only on `midair`, `cut`, `stale` and the Kahoot import limits (SLM-P22) | implemented 2026-12-22, six local commits, not pushed; documentation and script checks only, no deck build, `check --json`, `snapshot` or `present` beyond the step 5 trials |
| `slide-motions/theme/<name>/` holds brand templates applied only when named (SLM-D34); `SKILL.md` "Themes (only when named)" and `AGENTS.md` "Theme layout" reach them; the FCAJ theme, its assets and its evidence are in the pack `theme-fcaj` | implemented 2026-12-09, uncommitted |
| Junctions `slide-motions` exist under the `agents` and `claude` skill targets | implemented, observed 2026-11-15 |
| `/slide-motions` is listed in a session and drives a deck build | observed 2026-11-14 in Claude Code, standalone project install after a policy block; plugin and standalone global scenarios unverified |
| `README.md` is a pitch page for the brand SlideMotions (SLM-D8) with illustrations from `assets/source/readme.html`; it documents the install as `npx skills add the-khiem7/slide-motions` (SLM-D6) | implemented 2026-11-14, not viewed on github.com; the repo is pushed under that path, the command not run |
| The attribution in `AGENTS.md` is enough for the text derived from the official `slideshow` skill | unverified, see SLM-Q2 in `hallucination` |

## Target

A user types `/slide-motions` in any supported agent client and gets a deck workflow: the skill finds the official HyperFrames skills, or asks to install them (consent and project or global scope first), then applies the live-motion method on top of them.

## Constraints

- On the owner's machine, install by the junction tool in `C:\.repos\Skills\.Junction`, never `npx skills add` or `update`, which overwrite a junction with a copy. Readers of the README install with `npx skills add` (SLM-D6).
- The skill carries no copy of the official neighbour guidance; its reading table names paths inside the official skill folders found in Step 0.
- Installing the official skills asks the person for consent and scope first, and follows the route of the client the agent runs in; a plugin install is never touched by `skills update`.
- `SKILL.md` carries no `../` path and no hardcoded path into another skill's folder; Step 0 lists search locations, not dependencies.
- ASCII hyphen only and no hard-wrapped paragraph in own files.
- Apache-2.0 for own work; `AGENTS.md` names the upstream source and the frontmatter names the paired tag (SLM-D3).
- A change to `slide-motions/scripts/` is tried in a real deck repository and its copies there stay byte-identical (`AGENTS.md`).
- No commit and no push without the user's authorization.
