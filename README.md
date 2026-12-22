<h1 align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp"><img src="assets/banner.webp" alt="SlideMotions: slide decks that move the moment you present, powered by HyperFrames. The SlideMotions logo, a gradient play triangle beside the wordmark. A larger play triangle glides onto a transparent sheet laid over a slide and holds there while dotted motion trails flow behind it." width="100%"></picture>
</h1>

<p align="center"><b>Ask your agent for a deck, then present a HyperFrames slideshow whose slides actually move: entrances play at real speed and ambient loops keep running while you talk.</b></p>

<p align="center">
<a href="#what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-does-dark.webp"><img src="assets/btn-does.webp" alt="What it does" height="34"></picture></a>
<a href="#how-it-works"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-how-dark.webp"><img src="assets/btn-how.webp" alt="How it works" height="34"></picture></a>
<a href="#install"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-install-dark.webp"><img src="assets/btn-install.webp" alt="Install" height="34"></picture></a>
<a href="#use"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-use-dark.webp"><img src="assets/btn-use.webp" alt="Use" height="34"></picture></a>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-does-dark.webp"><img src="assets/ic-does.webp" alt="" height="32" align="top"></picture> What it does

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-motion-dark.webp"><img src="assets/fig-motion.webp" alt="Two slides side by side. Stock slideshow: navigation seeks straight to the hold, the playhead jumps and every slide lands as a finished still. With SlideMotions: the title, cards and icons enter one after another as the playhead travels to the hold at real speed, then dots flow between the cards and a ring pings while the slide is held." width="100%"></picture>

A stock HyperFrames slideshow moves between slides by seeking, so every slide appears already finished. SlideMotions makes the presented deck play: entrances run at their authored speed up to each hold, and ambient loops (flowing lines, sweeps, pings) keep going while a slide is on screen. Stills, `check` and snapshots still see the clean, seek-only composition.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-clicks-dark.webp"><img src="assets/fig-clicks.webp" alt="Two timelines with a ring on each hold. Stock slideshow: a click seeks straight to the next hold, so the playhead jumps and the slide is already there. With SlideMotions: a click plays the motion up to the next hold, the playhead travels to it and the new card enters, then a ring pings while the slide is held." width="100%"></picture>

Everything the HyperFrames slideshow gives you comes along:

- slides with fragment reveals, every slide on the main line, and branching hotspots when you ask for them
- presenter mode with speaker notes, served by `hyperframes present`
- turning an existing page into a deck, keeping its look, motion and media

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-flow-dark.webp"><img src="assets/fig-flow.webp" alt="From idea to site. Story angles, a word outline, a visual and motion outline, the built deck, the presented deck (hyperframes present) and a GitHub Pages site are stages on one path, and a play triangle travels along it. They are a menu, not a sequence: a content file or a finished outline you bring lets you skip the earlier stages and start part-way along." width="100%"></picture>

And it runs the project around the deck:

- from a one-line idea, the storyline phases the deck still lacks: story angles to pick from, a word outline titled by claims, a visual and motion outline with a storyboard to review by eye, then the script and sourced figures; bring a content file or a finished outline and the earlier phases are skipped, and you can confirm a direction wherever a surprise would be costly
- one folder per content file, so a second version of a topic never overwrites the first (a suggested layout, `references/deck/repo-layout.md`)
- one shared toolchain, a `.gitignore`, and a README that lists every deck with the command that serves it
- a GitHub Pages site deployed by a browser-free workflow: a repository of one deck publishes the deck itself, with no homepage; a repository of several decks gets a cover thumbnail per deck and a homepage with "Open deck" and "Audience" buttons

  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-site-dark.webp"><img src="assets/fig-site.webp" alt="Two ways the site is published. One deck: the deck is the site root, with no homepage and no thumbnail. Several decks: a homepage of cover cards, each with a cover, a title and two buttons, Open deck and Audience; more cards continue past the edge." width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-extras-dark.webp"><img src="assets/fig-extras.webp" alt="Optional extras, each one standalone. Look: design principles, and the FCAJ theme when you name it. Timing: click timing and isometric scenes with a camera zoom. Check: the timing audit, the layout audit and the click walk. Share: an audience quiz for Kahoot, and the whole deck as one HTML file." width="100%"></picture>

Optional, each one on its own, so a deck takes only what it needs; only the runtime facts in `SKILL.md` are firm. Paths and scripts, including the audits and the `vercel.json`, are in the Reference table below.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-how-dark.webp"><img src="assets/ic-how.webp" alt="" height="32" align="top"></picture> How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-layers-dark.webp"><img src="assets/fig-layers.webp" alt="Two stacked layers. On top, a transparent sheet with the SlideMotions logo, the layer on top: finds the official skills, or installs them with your OK; adds the rules a live deck needs; adds motion while you present. Underneath, the HyperFrames logo and its official skills, read from where you installed them: slideshow, hyperframes, hyperframes-cli, hyperframes-registry, media-use." width="100%"></picture>

SlideMotions is a thin layer over the official HyperFrames skills by HeyGen, not a fork. It ships no copy of their guidance: on every run it finds the skills you installed and reads them there, so you always build with the version you have. Missing skills are installed only after you approve the command and choose project or global scope. The layer's runtime facts are tested against HyperFrames `v0.9.41`.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-install-dark.webp"><img src="assets/ic-install.webp" alt="" height="32" align="top"></picture> Install

```sh
npx skills add the-khiem7/slide-motions
```

You also need Node.js 22+ and npm for the HyperFrames CLI. The official HyperFrames skills are set up on first use, with your approval, or you can install them ahead of time:

```sh
# Claude Code, as a plugin
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes

# any agent, standalone and global
npx hyperframes skills update
npx hyperframes skills update slideshow
```

Other clients (Copilot CLI, VS Code, Cursor, Gemini CLI, Codex, OpenCode, IBM Bob, Antigravity) have their own route; the skill picks the right one for the agent it runs in.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-use-dark.webp"><img src="assets/ic-use.webp" alt="" height="32" align="top"></picture> Use

Type `/slide-motions` and describe the deck, or point it at a page to turn into one. The agent builds the slideshow, checks it until it is clean, and serves it:

```sh
npx hyperframes check --json
npx hyperframes present <project-dir>
```

Open the URL it prints, then click Present, or press P.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-present-dark.webp"><img src="assets/fig-present.webp" alt="Presenting. Open the URL that present prints. Clicking Present, or pressing P, opens the audience tab beside the presenter tab, which has the slide and its notes. In Google Meet, share the audience tab; it keeps rendering in the background. In Zoom, drag the audience tab into its own window and share that window; a fully covered window freezes." width="100%"></picture>

<sub>Present opens the audience tab: share that tab in Google Meet, or its own window in Zoom.</sub>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-wont-dark.webp"><img src="assets/ic-wont.webp" alt="" height="32" align="top"></picture> What it will not do

- Render a deck to MP4. `render` keeps only the first scene; stills come from `snapshot` instead.
- Install anything without asking you first.
- Carry or rewrite HeyGen's guidance. It reads the official skills where you installed them.
- Report its work under the official skill's name through the HyperFrames usage beacon.

## Reference

<details>
<summary>Repository layout</summary>

| Path | Content |
|---|---|
| `slide-motions/SKILL.md` | The skill: finding the official skills, detecting the stage, then the runtime facts for slides, the root clock, the runtime include, fragments, holds, hotspots and hand-off, and the reading table |
| `slide-motions/references/upstream/` | Finding the official skills (client, search locations, mode) and installing them per client and scope, asked before running |
| `slide-motions/references/workflow/stages.md` | Which stage the work is at and which file runs next |
| `slide-motions/references/storyline/` | A menu of phases: discovery and story angles, the word outline and content file, the visual and motion outline and storyboard, the audience quiz |
| `slide-motions/references/deck/` | Folder layout, generator, toolchain, `.gitignore`, README; entrances that play at real speed and ambient loops in the presented deck; click timing and beats; isometric scenes with a camera zoom |
| `slide-motions/references/layout/` | Optional: header, body and footer placement by content density, title wrapping, and the layout and alignment check |
| `slide-motions/references/principles/` | Optional principle sets, each standing alone: layout and click pacing |
| `slide-motions/references/site/deck-site.md` | The site mode (single deck or homepage), cover thumbnails, the homepage of several decks, the GitHub Pages deploy and the `slide/site.json` settings |
| `slide-motions/theme/neutral/` | Optional principles for a neutral, professional look: `THEME.md` only, no fixed palette, font or assets |
| `slide-motions/theme/fcaj/` | The FCAJ theme, used only when named: `THEME.md`, `closing-qr.md`, `isometric.md` and the `assets/` folder copied into a deck (`theme.css`, logo, backgrounds, font) |
| `slide-motions/scripts/` | The deck-site engine copied into a deck repository's `engine/skill/`: `build-pages.mjs` and `pages-single.yml` for one deck; `decks.mjs`, `thumbs.mjs`, `build-site.mjs` and `pages.yml` for a homepage of several; `build-single.mjs` for the one-file HTML export; `vercel.json` so the repository imports into Vercel with no setting changed. Standalone tools: `timing-audit.mjs`, `layout-audit.mjs`, `click-walk.mjs`, `quiz-check.mjs` and the `iso-kit.mjs` module |
| `AGENTS.md` | Rules for an agent that improves this skill |
| `assets/` | README images; their HTML sources are in `assets/source/` |

</details>

### Licence

Apache-2.0 for this repository's own work (`LICENSE`). `slide-motions/SKILL.md` is derived from the official HyperFrames `slideshow` skill. HyperFrames and its logo belong to HeyGen; the logo appears here only to credit the project this skill builds on.
