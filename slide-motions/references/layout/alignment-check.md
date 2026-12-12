# Layout and alignment check

Read after every build and every deck edit, before handing the deck over. It is a stage of its own, run after `check --json` is clean: `check` validates the composition, not whether a chip sits on the centre line of the icon above it.

## Why a separate stage

An element that misses a shared centre by 10 to 30 px passes every lint, looks fine in a thumbnail and is the first thing a presenter sees on the projector. Agents place elements by eye and by separate offsets, so the miss is common: a stack of chips under an icon, a caption under a box, a row of boxes whose middles drift.

## Run

1. Serve the deck or open it from disk, and run the audit on it:

   ```sh
   node <skill>/scripts/layout-audit.mjs --deck <deck folder>          # opens <deck>/index.html from disk
   node <skill>/scripts/layout-audit.mjs --url <composition url> --only 03,04
   ```

   It needs `puppeteer-core` (shipped among the installed `hyperframes` package's dependencies) and a browser: `--chrome <path>` or `CHROME_PATH` when given, else `HYPERFRAMES_BROWSER_PATH`, else the newest `chrome-headless-shell` under `%LOCALAPPDATA%/chrome-headless-shell` or `~/.cache/puppeteer`, else a local Chrome or Edge. Prefer `chrome-headless-shell`: on a 39-slide deck it gave the same findings as Chrome at 631 against 879 MB and 23 against 52 s. Install it per user with `npx @puppeteer/browsers install chrome-headless-shell@stable --path "%LOCALAPPDATA%/chrome-headless-shell"` and point `HYPERFRAMES_BROWSER_PATH` at its executable, so `snapshot` and `thumbs` use it too. `timing-audit.mjs` and `click-walk.mjs` pick the browser the same way.
2. It seeks each slide to its last hold (the last fragment, or the mid-point of a slide without fragments) and prints one line per finding:

   | Kind | Means | Do |
   |---|---|---|
   | `title` | The title wraps to a different line count than the slide is laid out for, or its last line is under 60 percent of the longest | Reword or set the line count (`references/layout/header-title.md`) |
   | `head-gap` | Content starts too close under the title, or leaves an empty band | Move the body top |
   | `foot` | Content reaches into the footer band, or off the canvas | Re-lay out, or lower the footer on that slide |
   | `align-x` | Two stacked elements whose centres miss by 5 to 40 px | Look in the snapshot; when they are meant to share a centre, set both from one centre value |
   | `align-y` | Two side-by-side elements whose middles miss by 5 to 24 px | The same, for a row |

3. Clear every `title`, `head-gap` and `foot` line, or state why one is deliberate (a scene that bleeds off the canvas on purpose).
4. The alignment lines are heuristics: open the snapshot of each flagged slide, fix the misses that are real, and list the ones left on purpose.

## Fix at the source

- Give elements that share a centre line one shared value (a CSS variable, one `left: 50%` with `translateX(-50%)`, one computed x in a generator), never separate offsets tuned by eye.
- In an SVG, centre text with `text-anchor="middle"` on the shared x; centre a box on it with `x = cx - w / 2`.
- Re-run the audit after the fix, then snapshot the slide again.
