<h1 align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp"><img src="assets/banner.webp" alt="SlideMotions, powered by HyperFrames: a gradient play triangle beside the wordmark, then a larger triangle gliding onto a transparent sheet over a slide, with dotted trails behind it." width="100%"></picture>
</h1>

<p align="center"><b>Ask your agent for a deck, then present it.</b></p>

<p align="center">
<a href="#what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-does-dark.webp"><img src="assets/btn-does.webp" alt="What it does" height="34"></picture></a>
<a href="#how-it-works"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-how-dark.webp"><img src="assets/btn-how.webp" alt="How it works" height="34"></picture></a>
<a href="#install"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-install-dark.webp"><img src="assets/btn-install.webp" alt="Install" height="34"></picture></a>
<a href="#use"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-use-dark.webp"><img src="assets/btn-use.webp" alt="Use" height="34"></picture></a>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-does-dark.webp"><img src="assets/ic-does.webp" alt="" height="32" align="top"></picture> What it does

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-motion-dark.webp"><img src="assets/fig-motion.webp" alt="Two slides side by side. Stock slideshow: the slide lands as a finished still. With SlideMotions: title, cards and icons enter one after another, then dots flow between the cards and a ring pings while the slide is held." width="100%"></picture>

A stock slideshow seeks, so every slide appears finished. SlideMotions plays entrances at their authored speed and keeps ambient loops running; stills, `check` and snapshots stay seek-only.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-clicks-dark.webp"><img src="assets/fig-clicks.webp" alt="Two timelines with a ring on each hold. Stock slideshow: a click jumps to the next hold. With SlideMotions: a click plays the motion up to the next hold, where the new card enters." width="100%"></picture>

A click plays up to the next hold.

The HyperFrames slideshow comes along: fragment reveals, optional branching hotspots, presenter mode with notes, and porting an existing page.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-flow-dark.webp"><img src="assets/fig-flow.webp" alt="From idea to site. Story angles, a word outline, a visual and motion outline, the built deck, the presented deck (hyperframes present) and a GitHub Pages site are stages on one path, and a play triangle travels along it. They are a menu, not a sequence: a content file or a finished outline you bring lets you skip the earlier stages." width="100%"></picture>

And it runs the project around the deck:

- from a one-line idea, only the storyline phases you lack; bring a content file or a finished outline and start part-way
- one folder per content file, one shared toolchain and a README listing every deck (a suggested layout, `references/deck/repo-layout.md`)
- a GitHub Pages site from a browser-free workflow

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-site-dark.webp"><img src="assets/fig-site.webp" alt="Two ways the site is published. One deck: the deck is the site root, with no homepage and no thumbnail. Several decks: a homepage of cover cards, each with a cover, a title and two buttons, Open deck and Audience; more cards continue past the edge." width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-extras-dark.webp"><img src="assets/fig-extras.webp" alt="Optional extras, each one standalone. Look: design principles, and the FCAJ theme when you name it. Timing: click timing and isometric scenes with a camera zoom. Check: the timing audit, the layout audit and the click walk. Share: an audience quiz for Kahoot, and the whole deck as one HTML file." width="100%"></picture>

Optional, each on its own; only the runtime facts in `SKILL.md` are firm. Paths and scripts are in the Reference table below.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-how-dark.webp"><img src="assets/ic-how.webp" alt="" height="32" align="top"></picture> How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/fig-layers-dark.webp"><img src="assets/fig-layers.webp" alt="Two stacked layers. On top, a transparent sheet with the SlideMotions logo, the layer on top: finds the official skills, or installs them with your OK; adds the rules a live deck needs; adds motion while you present. Underneath, the HyperFrames logo and its official skills, read from where you installed them: slideshow, hyperframes, hyperframes-cli, hyperframes-registry, media-use." width="100%"></picture>

A thin layer over the official HyperFrames skills by HeyGen, not a fork. It ships no copy of their guidance and reads the skills you installed, tested against HyperFrames `v0.9.41`.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/ic-install-dark.webp"><img src="assets/ic-install.webp" alt="" height="32" align="top"></picture> Install

```sh
npx skills add the-khiem7/slide-motions
```

You also need Node.js 22+ and npm for the HyperFrames CLI. The official HyperFrames skills are set up on first use, with your approval, or ahead of time:

```sh
# Claude Code, as a plugin
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes

# any agent, standalone and global
npx hyperframes skills update
npx hyperframes skills update slideshow
```

Other clients have their own route, listed in `slide-motions/references/upstream/install.md`; the skill picks the right one.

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

- No MP4 render (`render` keeps only the first scene; use `snapshot`).
- Nothing installed without asking.
- No copy of HeyGen's guidance.
- No usage beacon under the official skill's name.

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
