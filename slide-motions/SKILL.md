---
name: slide-motions
description: Build a HyperFrames slideshow to present live - slides, fragment reveals, presenter mode with speaker notes, and motion that plays in the presented deck (entrances at real speed, ambient loops) - served by `hyperframes present`, or turn an existing page into one. Also runs the deck project from a one-line idea or a content file - story angles to pick from, a word outline and a visual and motion outline for what the person lacks, a storyboard, then the script and a Kahoot quiz, one folder per deck, shared toolchain, .gitignore and a README listing every deck, plus each deck's cover thumbnail and a GitHub Pages site (homepage only for several decks), and the FCAJ theme when named. Use when the person wants a deck or presentation rather than a rendered video, or asks for a HyperFrames slideshow with animation. A wrapper over the official HyperFrames skills: resolves them, installs them with the person's approval when missing, then layers the live-motion rules on the stock slideshow skill.
metadata:
  upstream-hyperframes-version: "v0.9.41"
---

# HyperFrames slideshow with motion

This skill is a layer on the official HyperFrames `slideshow` skill. It does not carry a copy of HeyGen's guidance: it finds the official skills, reads them, then applies the changes below. Where this skill and the stock `slideshow` skill disagree, this skill wins.

Stance: the runtime facts below are the only hard part, each with its cause. Everything else here and in the references is optional guidance: apply what the situation needs, the sets are independent, and no deck needs all of them.

## Step 0 - Resolve the official skills (before any other work)

Read `references/upstream/resolve.md` and complete it first. It identifies your client, finds `slideshow` and `hyperframes` (skill list, plugin root, standalone stores), and installs them with the person's approval when missing (`references/upstream/install.md`). Do not start the deck until `slideshow` and `hyperframes` are readable, and read the parts of the stock `slideshow` skill that apply to the deck at hand before using the facts below.

Carry the mode found in Step 0 through the session. In plugin mode every `npx hyperframes` below becomes `node "<PLUGIN_ROOT>/skills/hyperframes/scripts/plugin-cli.mjs"` and `hyperframes skills update`, `skills check` and `npx skills add` are never run; in standalone mode `npx hyperframes` is used.

## Step 1 - Detect the stage (before writing any file)

Read `references/workflow/stages.md`. It decides whether this is a brainstorm, a review of a given content file, a rebuild or a new deck, and sends the agent to the next file. The storyline phases are a menu: use the ones the person lacks and skip what they bring (a content file skips the word outline, a finished outline skips discovery). The phases are discover and pick a story angle (`references/storyline/discover.md`), the word outline and content file (`references/storyline/outline-words.md`), the visual and motion outline with a storyboard (`references/storyline/outline-visual.md`). Principle: check the direction with the person where they would be surprised, because the risk is building a talk they never chose; skip the check where they have already said what they want. A suggested layout for files is in `references/deck/repo-layout.md` (content in `content/<topic>/<variant>.md`, the deck in `slide/<topic>/<variant>/`, one toolchain at the repository root, `.gitignore` and a README listing every deck); without some such separation a second content file on the same topic overwrites or collides with the first deck. After a deck is built, and when the person wants the deck online, a cover or a homepage, follow `references/site/deck-site.md`, which picks the mode first: a repository of one deck is deployed as the site root with no homepage and no thumbnail, and a homepage is built only for several decks or when asked.

## Themes (only when named)

Apply a theme only when the person names it; otherwise the deck's look comes from the visual outline. Optional design principles for the look and the layouts are in `references/storyline/outline-visual.md`, section "Design principles (optional)". A theme in `theme/<name>/THEME.md` sets the brand identity only (backgrounds, header, footer, fonts) and never fixes the layout inside a slide, so it cannot narrow the visual outline. Available: `theme/neutral/THEME.md` (optional principles for a neutral, professional look; one option to weigh, not a default), `theme/fcaj/THEME.md` (FCAJ, AWS First Cloud AI Journey events), with its closing QR codes in `theme/fcaj/closing-qr.md` and its isometric scene colours in `theme/fcaj/isometric.md`.

## Runtime facts (what changes from a video project)

- **Each slide is a top-level scene** in the composition file: `data-composition-id`, `data-start`, `data-duration`, `data-label`, `data-width`, `data-height`. Slides are siblings; no root composition wraps them.
- **One empty root clock comes first**, before every slide: an empty element with `data-composition-id`, `data-root="true"`, `data-start="0"` and `data-duration` equal to the whole deck, plus a registered paused GSAP timeline of that length (`tl.to({}, { duration: <deck length> })`). The runtime takes the first composition as the root and its length as the deck length; without the clock only the first slide plays and every other slide is blank.
- **A single-file deck loads the runtime itself.** The player injects the runtime only for decks with sub-composition files; without it the slideshow reports no main-line slides. Copy `dist/hyperframe.runtime.iife.js` from the installed `hyperframes` package (same version as the CLI) to `assets/vendor/hyperframe.runtime.min.js` and load it with a `<script>` after the scene scripts. Keep the `.min.js` name: lint skips it, under any other name it reports the runtime's own internals as errors.
- **The runtime freezes CSS transitions and animations** so that seeks stay deterministic. Animate slide content with GSAP in the registered timelines; content revealed by a CSS transition stays at its start state, for example stuck at `opacity: 0`.
- **One island per composition**, near the top of `<body>`, written in the HTML (never generated by script; `present` reads the file statically):

```html
<script type="application/hyperframes-slideshow+json">
  {
    "slides": [
      { "sceneId": "hook", "notes": "Pause on the number." },
      {
        "sceneId": "problem",
        "fragments": [11.0, 15.0],
        "hotspots": [
          {
            "id": "h1",
            "label": "Where does $40B come from?",
            "target": "market-detail",
            "region": { "x": 55, "y": 60, "w": 40, "h": 20 }
          }
        ]
      }
    ],
    "slideSequences": [
      { "id": "market-detail", "label": "Market sizing", "slides": [{ "sceneId": "mkt-math" }] }
    ]
  }
</script>
```

- `sceneId` equals a scene's `data-composition-id` (or give `startTime`/`endTime`). `notes` are presenter-only. `ttsScript`, `ttsAudioUrl` and `ttsDurationMs` are reserved and not wired yet.
- **Fragments are absolute timeline times** (the same clock as `data-start`, not offsets inside the slide) within the slide's `[start, end]`. Navigation seeks, it never plays: each hold state must look right when the timeline is seeked straight to that time. A slide without fragments enters at a rest frame inside it (its mid-point).
- **Holds are derived from the tweens, not typed apart from them.** A fragment time typed by hand drifts from the tweens: in a real deck it froze motion half-way, cut motion after the last hold and opened slides blank, and no check caught it. Beats are one way to derive them: write each slide's timeline as one beat per click and let the generator measure every hold from where the beat's last tween ends (`references/deck/click-timing.md`). There is no auto-advance, so a beat that ends on an exit leaves the slide empty with nothing to continue it.
- **Seek-only navigation makes every slide appear as a finished still.** For entrances that play and ambient loops in the presented deck, while stills, checks and renders stay seek-only, follow `references/deck/live-motion.md`.
- **Content behind a hotspot or a call-to-action button can be missed.** A presenter who forgets to click moves on and the audience never sees it, so the default is every slide on the main `slides` array, with a side explanation built as its own slide next to the slide it explains. Use hotspots and `slideSequences` when the person asks for an optional branch; then branch slides are ordinary scenes listed only in `slideSequences`, a hotspot's `target` is a sequence `id`, `region` is a percentage box (omit it for a full-slide button), and Back returns to the slide that held the hotspot.
- **SVG `<defs>` ids are unique per slide** in a single-file deck. A `<pattern>` or gradient defined inside one slide does not paint in another slide that references the same id while the defining slide is hidden, so hatching and fills vanish. Define the defs in the slide that uses them, with the slide id in the defs id.

## Hints (optional)

- Text the audience must read: about 40 px at 1920x1080 worked as a practical floor; smaller text is hard to read from the back of the room.
- A named visual is worth a search before it is hand-built: `npx hyperframes catalog --query "<the visual, in English>" --json` ranks the whole registry with nothing installed (`hyperframes-registry` `references/search.md`).
- Audits are available tools (`scripts/timing-audit.mjs`, `scripts/layout-audit.mjs`, `scripts/click-walk.mjs`): run them when motion or layout changed, since `check --json` only verifies that fragments sit inside their slide. Timing `midair`, `cut` and `stale` are real faults.

## Where to read more

Paths are inside the official skill folders found in Step 0.

| Need | Read |
|---|---|
| Composition contract, data attributes, fonts, timing | `hyperframes` `SKILL.md`, `references/format.md`; `npx hyperframes docs compositions`, `npx hyperframes docs data-attributes` |
| GSAP rules and the seek protocol | `hyperframes` `references/runtimes.md`; `npx hyperframes docs gsap` |
| Eases, transitions, common motion faults | `hyperframes` `references/motion.md` |
| `check`, `lint`, `snapshot`, what each reports | `hyperframes-cli` `SKILL.md`, `references/lint-validate-inspect.md` |
| Chrome or `doctor` failures | `hyperframes-cli` `references/doctor-browser.md`; `npx hyperframes docs troubleshooting` |
| Searching and installing a ready-made visual | `hyperframes-registry` `SKILL.md`, `references/search.md`, `references/wiring-blocks.md`, `references/wiring-components.md` |
| Sound effects for a standalone deck | `media-use` `references/resolve.md` |
| Inside a HyperFrames plugin | `hyperframes` `references/plugin-installation.md` |
| Motion that plays in the presented deck | `references/deck/live-motion.md` (this skill) |
| What each click does, the timeline facts, beats that set the holds, the timing audit and the click walk | `references/deck/click-timing.md` and `scripts/timing-audit.mjs`, `scripts/click-walk.mjs` (this skill) |
| Isometric scenes and camera zoom into a part of a diagram | `references/deck/isometric.md` and the kit `scripts/iso-kit.mjs` (this skill) |
| Stage of the work and which file runs next | `references/workflow/stages.md` (this skill) |
| Intake, research, story angles | `references/storyline/discover.md` (this skill) |
| Word outline, revision rounds, content file sections, script, verified figures | `references/storyline/outline-words.md` (this skill) |
| Visual and motion outline, storyboard | `references/storyline/outline-visual.md` (this skill) |
| Multiple-choice audience quiz (Kahoot) for a built deck, its check and spreadsheet export | `references/storyline/audience-quiz.md` and `scripts/quiz-check.mjs` (this skill) |
| Folder layout, generator, toolchain, `.gitignore`, README | `references/deck/repo-layout.md` (this skill) |
| Optional: header, body and footer placement by content density, title wrapping | `references/layout/header-title.md` (this skill) |
| Optional: layout and alignment check, `scripts/layout-audit.mjs`, an advisory tool | `references/layout/alignment-check.md` (this skill) |
| Optional principles: layout (position follows content, titles, a recap board, the audit) | `references/principles/layout.md` (this skill) |
| Optional principles: click pacing (click length, first hold, exits) | `references/principles/pacing.md` (this skill) |
| Neutral look principles, optional | `theme/neutral/THEME.md` (this skill) |
| FCAJ theme, only when named: backgrounds, header, footer, background motion | `theme/fcaj/THEME.md` (this skill) |
| FCAJ closing slide with LinkedIn and GitHub QR codes | `theme/fcaj/closing-qr.md` (this skill) |
| FCAJ colours, shading and label sizes of an isometric scene | `theme/fcaj/isometric.md` (this skill) |
| GitHub Pages deploy of a single deck (no homepage), cover thumbnail, homepage of several decks, `slide/site.json`, the whole deck exported as one self-contained HTML file | `references/site/deck-site.md` and the engine files in `scripts/` (this skill) |
| Optional: README with WebP screenshots of the slides for a public deck repository | `references/site/public-repo-readme.md` (this skill) |
| A deck opened without `present` | `slideshow` `references/standalone-harness.md`. Its script paths into the HyperFrames monorepo (`packages/player/dist/...`) do not exist for an npm user: use `node_modules/hyperframes/dist/hyperframes-player.global.js` and `node_modules/hyperframes/dist/hyperframes-slideshow.global.js`, copied from the installed package `dist` folder when the project has no `node_modules` |
| Finding the official skills | `references/upstream/resolve.md` (this skill) |
| Installing the official skills | `references/upstream/install.md` (this skill) |

The official skills describe video work too (render, captions, film types). A deck uses only the contract, the CLI loop and the registry; skip the rest.

Layout and pacing help is optional and each row is independent: the rows marked optional above (header and title placement, the alignment check, the principle sets) are options to weigh, not steps every deck takes.

## Porting an existing page

- Keep the source's look, motion, interactions and media behaviour; port its widgets, players and visualizers rather than approximating them.
- Movement the page drove by scroll, wheel or a camera layer becomes a camera move from one focal point to the next on slide navigation, never a page visibly scrolling. Keep each move direct, without reversals the source doesn't make.
- Screenshots, posts, charts, code and any image with readable text are evidence: keep their aspect (`object-fit: contain`) and check all four edges for crops.
- Every copied `<video>`/`<audio>` needs `data-start` and `data-duration` (`data-has-audio="true"` when its sound plays), and no `preload="none"`. Custom media chrome reads the native element's events and `currentTime`, never its own timer.
- Hidden stacked slides need `opacity: 0`, `visibility: hidden` and `pointer-events: none` together, or an invisible layer swallows clicks.

## Present and hand off

- **Never render a deck to MP4**: `render` keeps only the first scene and truncates silently. For stills, `snapshot --at` each slide.
- Run `npx hyperframes check --json` and aim for no errors; review each warning. The slideshow rule checks that every `sceneId` resolves, every hotspot `target` exists, fragments sit inside their slide, and main-line slides don't overlap. Video-oriented craft warnings (`first_frame_empty`, `dead_stretch`, `film_silent`) do not apply to a deck, and neither does `composition_file_too_large`: a single-file deck (root clock first, runtime loaded in the page) cannot clear it, so do not split the deck to silence it. Treat any other warning as worth a look.
- Serve it with `npx hyperframes present <project-dir>` and hand over the URL it prints: "Click Present, or press P, to open the audience tab."
- With `present`, the project's root `index.html` is the raw composition holding the island: `present` reads the island from it, builds the slideshow page itself and serves the composition as `/composition/index.html`. Do not put a wrapper page there. Only a deck opened without `present` needs its own `<hyperframes-slideshow>` around `<hyperframes-player src="…">` page, with the raw composition in a subfolder (`slideshow` `references/standalone-harness.md`, see the reading table). Run `npx hyperframes` from the parent folder of the project: inside a project whose `package.json` is named `hyperframes`, the bare command resolves to that local package and fails.
- The component provides Present (P), Prev/Next, the counter, global mute, fullscreen, swipe, hotspots, presenter notes (editable, kept per deck) and stopping media on slide exit. It already provides these, so prefer them to building your own.
- Screen sharing: in Google Meet share the audience **tab**, which keeps rendering in the background. In Zoom drag the audience tab into its own window and share that; a fully covered window freezes.
- Do not run the upstream usage beacon (`npx hyperframes events --skill=...`): it would report the official skill's name for this skill's work.
