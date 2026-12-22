# Deck site and thumbnails

Read when a deck is built and the person wants its cover in the README, a homepage listing every deck, or the decks online on GitHub Pages. It assumes the layout of `references/deck/repo-layout.md`. For a public repository whose README shows the slides as WebP screenshots, an optional extra, see `references/site/public-repo-readme.md`.

## Pick the mode first

Decide before copying anything. A homepage is for a repository of several decks; it is never the default for a repository of one.

| Repository | Mode | Engine | Result |
|---|---|---|---|
| One deck, a single topic (the person says so, or `slide/` holds one deck and nothing is planned) | Single deck | `build-pages.mjs`, `pages-single.yml` | The deck's presenter page is the site root; no homepage, no `slide/site.json`, no `decks.mjs`, no thumbnail |
| Two or more decks, or the person asks for a homepage | Homepage | `decks.mjs`, `thumbs.mjs`, `build-site.mjs`, `pages.yml` | A homepage of covers plus one presenter page per deck |

- One deck and the person has not said whether more will come: ask as a labelled question, default Single deck. Why: the homepage engine needs `slide/<topic>/<variant>/` and a cover per deck, so forcing it on one deck costs a folder move, a dependency and a page nobody asked for, and the move breaks every generator path.
- Never move an existing deck to `slide/<topic>/<variant>/` to satisfy the homepage engine. A deck at `slide/` (`slide/index.html`, `slide/src/`, `slide/assets/`) is deployed in place by Single deck mode.
- A repository that later gains a second deck switches to Homepage mode in that change: copy the homepage engine, move the decks into the topic layout, and delete `build-pages.mjs` and its workflow.

## What ships

The engine is seven files in the `scripts/` folder next to this skill's `SKILL.md`, in two sets and one add-on (`build-single.mjs`). Each starts with the header `slide-motions site v4`. In a deck repository they live in `engine/skill/` (`references/deck/repo-layout.md`); the scripts find the repository root as the nearest folder above them that holds `package.json`. `vercel.json` is an optional seventh file for Vercel; JSON takes no comment, so it carries no header (see "Vercel (optional second host)").

| Set | Files |
|---|---|
| Homepage | `decks.mjs`, `thumbs.mjs`, `build-site.mjs`, `pages.yml` |
| Single deck | `build-pages.mjs`, `pages-single.yml` |
| One-file export (either mode, see "Single HTML file export") | `build-single.mjs`, which needs `build-pages.mjs` beside it |

The table below describes the homepage set; the single-deck files are described in "Single deck mode".

| File | Becomes | Does |
|---|---|---|
| `decks.mjs` | `engine/skill/decks.mjs` | Finds every deck (a `slide/<topic>/<variant>/index.html` with a slideshow island) and every content file with no deck yet |
| `thumbs.mjs` | `engine/skill/thumbs.mjs` | `npm run thumbs`: captures slide 1 into `slide/<topic>/<variant>/thumbnail/cover.webp` |
| `build-site.mjs` | `engine/skill/build-site.mjs` | `npm run site`: writes `_site/`, the homepage plus one presenter page per deck |
| `pages.yml` | `.github/workflows/pages.yml` | Builds `_site/` and deploys it to GitHub Pages |

- Copy the files unchanged. Everything specific to the repository goes in `slide/site.json`, so a later engine version replaces the files without losing the repository's look. When the repository already holds the files, compare the header and offer the newer version; never overwrite silently.
- The workflow is not run from the skill folder: the CI runner has no skill.

## Install into a deck repository (Homepage mode)

Ask first, as labelled questions: it writes a workflow and a dependency into the person's repository.

1. Copy the four files as in the table.
2. `npm pkg set scripts.thumbs="node engine/skill/thumbs.mjs" scripts.site="node engine/skill/build-site.mjs"`.
3. `npm install -D sharp@<range>`, taking the range from `npm ls sharp`: `hyperframes` already depends on `sharp`, and declaring the same range keeps one copy in the tree.
4. Add `_site/` to `.gitignore`.
5. Write `slide/site.json` (below).
6. Run `npm run thumbs`, then `npm run site`, and verify (below).
7. Update the README: a gallery of the covers linking to the deployed decks, the site URL, a section on `thumbs`, `site` and the workflow. The URL is `https://<owner>.github.io/<repo>/`.
8. Tell the person to switch Settings > Pages > Source to "GitHub Actions" themselves. Never enable Pages through the API, and never commit or push without being asked.

## `slide/site.json` (Homepage mode only)

Every field is optional. Without the file the homepage uses the repository name, English labels, the system font and a neutral dark theme.

| Field | Holds |
|---|---|
| `title`, `titleHighlight` | Homepage title; the words of it drawn in `theme.titleGradient`, or the whole title when omitted |
| `lang`, `intro`, `strings` | `vi` or `en` labels; a replacement intro paragraph (HTML); per-key label overrides |
| `topics` | Display name per topic folder, for example `{ "vllm": "vLLM" }` |
| `theme` | `bg`, `panel`, `line`, `ink`, `muted`, `accent`, `accentEnd`, `titleGradient` |
| `font` | `family`, `package` (an `@fontsource` package), `subsets`, `weights`; the package must be installed |

Fill `theme` once, at setup, from the `:root` tokens of the deck's `src/deck.css` or its `<style>`: `--bg`, `--panel`, `--line`, `--ink`, `--muted` map to the same keys; take `accent` and `accentEnd` from the deck's two main accent colours; take `font` from the family the deck loads. Show the person the result before building. The repository URL needs no field: it is read from `GITHUB_REPOSITORY` in CI and from the `origin` remote locally.

## Thumbnails

- After every build or rebuild of a deck run `npm run thumbs -- <topic>/<variant>` (no argument: every deck) and commit `thumbnail/cover.webp` with the deck. A deck changed without a new capture shows a stale cover.
- The capture snapshots slide 1 half a second before it ends, when every element has entered. The first frame of a deck is empty, so a capture at 0 s is blank.
- It runs on the person's machine with the Chrome that HyperFrames manages. It never runs in CI: GitHub renders only committed images in a README, and a browser-free workflow stays fast and cheap.
- Output is WebP, 960 by 540, about 15 to 30 KB per deck.

## Site build

- `present` builds its page in memory and serves only `/`, `/player.js`, `/slideshow.js` and `/composition/*`, so a static host needs that page as a file. `build-site.mjs` starts `hyperframes present <deck> --no-open`, saves the page, makes its three absolute paths relative and stops the server. A page captured this way follows the installed HyperFrames.
- The rewrite counts (1 for the player route, 1 for the slideshow route, 5 for `/composition/`) were read on HyperFrames 0.9.46 and again on 0.10.17. From 0.10.x the page writes the two bundle routes as `\u002fplayer.js` and `\u002fslideshow.js`, so each rewrite lists both spellings and counts them together. When another version serves a different page the build stops and names the count it found; read the page that version serves, adjust `rewrites` in `build-site.mjs`, and raise the engine version in the header of every file.
- The build fails on any root-absolute path left in the page, which would 404 under `/<repo>/`.
- `_site/<topic>/<variant>/` holds the presenter page, `composition/` (the deck's `index.html` and `assets/`) and `thumbnail/`; `_site/hf/` holds the shared player, the slideshow and the homepage fonts. `src/` is never published.

## Homepage

- Homepage mode only: Single deck mode builds none.
- Each card shows the cover, title, slide count, language and two buttons by default: "Open deck" (`<topic>/<variant>/`) and "Audience" (`<topic>/<variant>/?mode=audience`). Presenting stays with the slideshow's own Present control or the P key. The engine ships these two buttons; to add more, change `site.json` or the engine copy.
- A content file without a deck appears as a card marked not built, with no button.
- Link every deck with its trailing slash and never to `index.html`. The audience tab follows the presenter tab through a `BroadcastChannel` named after `location.pathname`, so two spellings of one deck are two channels and the audience stays on slide 1.
- The audience follows only inside one browser on one machine. Say so on the page and in the README; another device does not follow.
- Speaker notes are part of each deck page, so they are public once deployed. State this to the person before the first deploy. Making the repository private is not a fix as far as known: a Pages site is public on a standard plan (not verified).

## Workflow

- Applies to both modes (`pages.yml` for Homepage, `pages-single.yml` for Single deck; the single-deck one has no `content/` trigger and uploads `_site`).
- Runs on a push to `main` that touches `slide/`, `content/`, `engine/`, the package files or the workflow, and on `workflow_dispatch`. Steps: `npm ci`; rebuild each deck's `src/build.mjs` and fail on `git diff --exit-code -- slide/` (a committed `index.html` that no longer matches its sources); `hyperframes lint` per deck; `npm run site`; upload and deploy. No browser runs in CI.
- Permissions: `contents: read` for the build; `pages: write` and `id-token: write` only on the deploy job. Actions are pinned by commit SHA with the tag in a comment. To refresh a pin, resolve the tag with `gh api repos/<owner>/<action>/git/ref/tags/<tag>`; an annotated tag needs one more `git/tags/<sha>` call for the commit.
- A repository with a deck that has no `src/build.mjs` (a hand-written deck of ten slides or fewer) is handled: the loop skips a missing generator. An unmatched glob would otherwise pass its own pattern to `node` and fail the job.
- Cost, checked 2026-11-15: standard runners are free in public repositories; the 10 builds per hour Pages limit does not apply to a custom workflow; a site is at most 1 GB with a soft bandwidth limit of 100 GB per month. Sources: [free in public repositories](https://docs.github.com/en/billing/concepts/product-billing/github-actions#:~:text=Standard%20GitHub%2Dhosted%20runners%20in%20public%20repositories), [no build limit for a custom workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits#:~:text=This%20limit%20does%20not%20apply%20if%20you%20build%20and%20publish%20your%20site%20with%20a%20custom%20GitHub%20Actions%20workflow). A private repository draws on the plan's included amount and is blocked, not charged, when that runs out and no payment method is on file.

## Limits

- The engine finds `hyperframes` and the font package in the root `node_modules`. After the toolchain split of `references/deck/repo-layout.md` (a `package.json` per deck) it does not find them; do not run it unchanged after a split.
- Windows: stop every `hyperframes present` the session started before moving a deck folder, as in `references/deck/repo-layout.md`. `build-site.mjs` stops its own servers.

## Single deck mode

Ask first, as labelled questions: it writes a workflow into the person's repository.

1. Copy `build-pages.mjs` to `engine/skill/build-pages.mjs` and `pages-single.yml` to `.github/workflows/pages.yml`, unchanged. No `sharp`, no `decks.mjs`, no `thumbs.mjs`, no `slide/site.json`.
2. `npm pkg set scripts.site="node engine/skill/build-pages.mjs"`.
3. Add `_site/` to `.gitignore`.
4. Run `npm run site` and verify (below).
5. README: the site URL `https://<owner>.github.io/<repo>/` and the `site` command. A cover image is optional and is not captured by this mode.
6. Tell the person to switch Settings > Pages > Source to "GitHub Actions" themselves. Never enable Pages through the API, and never commit or push without being asked.

- Deck folder: the script takes it as an argument, else `slide/` when `slide/index.html` carries a slideshow island, else the only `slide/<topic>/<variant>/` that does; with several decks it stops and names the count. Why: a guess between decks would publish the wrong one.
- The site root is the presenter page: `_site/index.html`, `_site/hf/` (player and slideshow bundles) and `_site/composition/` (the deck's `index.html` and `assets/`). `src/`, `.work/` and `export/` are never published. A deck at `v3` or older keeps the engine in `scripts/`: move the files to `engine/skill/`, raise them to the new version and point the `package.json` scripts there.
- The audience tab follows the presenter tab through a `BroadcastChannel` named after `location.pathname`: open the site only at `/<repo>/`, never as `/<repo>/index.html`, or the two tabs sit on different channels.
- Speaker notes are part of the page and public once deployed; state this to the person before the first deploy.
- The workflow's rebuild step runs `slide/src/build.mjs` (or `slide/*/*/src/build.mjs`) when present and fails on `git diff --exit-code -- slide/`. A repository whose generator has another name or path (for example `engine/deck/assemble.mjs`) edits that one line to run its own generator, or drops the step when the generator is not deterministic on Linux; say which in the README.
- Permissions, action pins and cost are those of the Workflow section below.

## Single HTML file export

Read when the person wants the whole deck as one file to send, attach, archive or open offline, with no host and no folder beside it. Tried in a repository of one deck; in one of several, pass the deck folder to it (not run).

Ask first, as labelled questions: it writes a script into the person's repository.

1. Copy `build-single.mjs` to `engine/skill/build-single.mjs` next to `build-pages.mjs`, unchanged. It runs `build-pages.mjs` itself, so the single-deck set must be there too.
2. `npm pkg set scripts.single="node engine/skill/build-single.mjs"`.
3. Add `/dist/` to `.gitignore`. Why: the file is a build product of 3 to 5 MB that changes with every slide edit; committed, it bloats history and goes stale.
4. Run `npm run single` and verify (below). `--out <path>` names the file; the default is `dist/<repository folder>.html`.

- What it does: `build-pages.mjs` writes `_site/`; the script then inlines `_site/composition/index.html` (every `<link>` and `<script src>`, every `href` and `src` under `assets/`, every `url(assets/...)`, and the `url()` inside the stylesheets, as data URIs) and puts the result into the player's `srcdoc` attribute; `hf/player.js` and `hf/slideshow.js` become inline scripts in the order they loaded. The result is the presenter page of the site: View, Present (P) and `?mode=audience` work.
- Why `srcdoc` and not a blob or a second file: the player (`<hyperframes-player>`) accepts `srcdoc` as an alternative to `src` (read in the 0.10.17 bundle), so no script has to build the composition at run time and nothing is fetched.
- Why the composition is read from `_site/composition/`: that folder is exactly what the site ships, so the single file and the site cannot differ.
- Fonts and icons must resolve to a file the script knows: an extension missing from its `MIME` table stops the build and names the file. Add the extension there instead of skipping the asset.
- The script stops, and writes nothing, when the present page no longer matches its two anchors (the loader script and the player tag) or when a relative `assets/` path survives. Why: an upgrade of HyperFrames that changes the page would otherwise produce a file that loads a blank player.
- Use a function as the replacement of every `String.replace` that inserts inlined code. A replacement string reads `$&` and `$'` inside the JavaScript as patterns and corrupts it silently: the first build came out 1.4 MB too small and still opened.
- Not covered: a deck that fetches a remote font, image or script at run time is not offline, and the file does not change that. Sound effects: the page asks for `composition/sfx/*.mp3`; a deck without an `sfx/` folder has none, in the site and in the file, and the slides stay silent.
- Speaker notes sit in the page, so anyone who receives the file reads them. State this to the person before they send it.

Ways to verify before handing over:

- Serve only the `dist/` folder (`node -e` with `http.createServer` answering one file) and open it: every browser tool that blocks `file:` needs this, and it proves no second file is requested. The network list shows only the `sfx/*.mp3` calls above.
- Console shows no error (the two sandbox warnings about `allow-scripts` and `allow-same-origin` come from the player's own frames).
- Slide 1 shows the theme font, background and logo; ArrowRight moves the counter to `2 / <slide count>`.
- Open it once from the file system in the person's own browser if the tool could not.

## Vercel (optional second host)

Read when the person wants the deck on Vercel, or will import the repository in the Vercel console. It works in both modes: Vercel runs the same `npm run site` and serves `_site/`, so the person clicks Import and Deploy and sets nothing by hand.

Ask first, as labelled questions: it writes a file into the person's repository.

1. Copy `scripts/vercel.json` to `vercel.json` at the repository root, unchanged.
2. `npm pkg set engines.node="22.x"`. Why: `vercel.json` has no Node key and Vercel's default is the newest LTS (26.x on 2026-12-10), while the build is verified on 22; `engines.node` overrides the project setting.
3. Add `.vercel/` to `.gitignore`.
4. Run `npm run site` and check `_site/index.html` exists.
5. README: one line, Vercel > Add New > Project > Import the repository deploys with no setting changed.
6. Never run `vercel deploy` or `vercel link`, never create the project for the person, and never commit or push without being asked.

| Key | Value | Why |
|---|---|---|
| `framework` | `null` | The "Other" preset: no framework is detected here, and a wrong guess adds a build step or output path of its own |
| `installCommand` | `npm ci` | Installs exactly `package-lock.json`, so the `hyperframes` version whose page the engine pins by rewrite counts is the one built; `npm install` may rewrite the lock |
| `buildCommand` | `npm run site` | The script both modes use; Homepage mode needs no change because covers are committed, not captured on the host |
| `outputDirectory` | `_site` | Where both engines write |
| `headers` | `nosniff` and `strict-origin-when-cross-origin` on every path | Static-site hardening at no cost; no frame, CSP or cache header, because the player loads the composition in a frame and an untested policy could blank the deck |

- The site is served at the domain root, so the relative paths the engine writes (`hf/player.js`, `composition/...`) resolve as on Pages under `/<repo>/`. Open `https://<domain>/`, never `/index.html`, or the audience tab and the presenter tab sit on different channels.
- Not set: `cleanUrls` and `trailingSlash` (one page at the root), `ignoreCommand` (a wrong command skips a needed deploy and the saving is small).
- Sources, read 2026-12-10: [`outputDirectory` and the other keys](https://vercel.com/docs/project-configuration/vercel-json#outputdirectory), [Node version from `engines`](https://vercel.com/docs/functions/runtimes/node-js/node-js-versions#:~:text=Version%20overrides%20in%20package.json), [the "Other" preset is `null`](https://vercel.com/docs/project-configuration/vercel-json#:~:text=To%20select%20%22Other%22%20as%20the%20Framework%20Preset%2C%20use%20null).
- Verified: `npm run site` wrote `_site/` and the file parses. Not run: an import and build on Vercel, so the first deploy is the test; if `present` cannot bind a local port in the Vercel build container, the build stops with `present did not start` (not observed).
- Speaker notes are public on Vercel as on Pages; state this before the first deploy. A Vercel Hobby plan is for non-commercial use (not verified for the person's case); say so.

## Ways to verify before handing over

Serve `_site/` under `/<repo>/`, as GitHub Pages does, and drive it with `puppeteer-core` (already a dependency of `hyperframes`; the Chrome path comes from `npx hyperframes browser path`). Load with `waitUntil: "domcontentloaded"` and wait about 6 s, as in `references/deck/live-motion.md`.

- Homepage mode: the homepage lists every deck, the covers load, and a 390 px viewport has no horizontal scroll. Cover images use `loading="lazy"`: right after `load` they read `complete` false and a width of 0, so wait a second before asserting.
- Single deck mode: the root page loads the deck under `/<repo>/` with the slide counter at `1 / N`, and ArrowRight advances it; there is no homepage to check.
- A deck tab and a `?mode=audience` tab open in the same browser: three ArrowRight presses on the deck tab move both to the same slide.
- P on the deck tab opens one more audience tab and turns the deck tab into the presenter view with notes.
- No page or console error. The only 404s are the four optional `composition/sfx/*.mp3` clips that the page requests; `present` answers the same.
- After the deploy, repeat the checks against the live URL. Not run until then.
