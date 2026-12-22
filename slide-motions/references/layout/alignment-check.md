# Layout and alignment check (optional tool)

Read when you want a measured look at the layout of a built deck, for example after a layout change or before handing the deck over. The audit is advisory: `check --json` validates the composition, not whether a chip sits on the centre line of the icon above it, and this tool reports what the eye may miss. The agent decides which findings are real.

## Why it can help

An element that misses a shared centre by 10 to 30 px passes every lint, looks fine in a thumbnail and is the first thing a presenter sees on the projector. Elements placed by eye and by separate offsets miss often: a stack of chips under an icon, a caption under a box, a row of boxes whose middles drift.

## Run

1. Serve the deck or open it from disk, and run the audit on it:

   ```sh
   node <skill>/scripts/layout-audit.mjs --deck <deck folder>          # opens <deck>/index.html from disk
   node <skill>/scripts/layout-audit.mjs --url <composition url> --only 03,04
   ```

   It needs `puppeteer-core` (shipped among the installed `hyperframes` package's dependencies) and a browser: `--chrome <path>` or `CHROME_PATH` when given, else `HYPERFRAMES_BROWSER_PATH`, else the newest `chrome-headless-shell` under `%LOCALAPPDATA%/chrome-headless-shell` or `~/.cache/puppeteer`, else a local Chrome or Edge. `chrome-headless-shell` is the lighter choice: on a 39-slide deck it gave the same findings as Chrome at 631 against 879 MB and 23 against 52 s. Install it per user with `npx @puppeteer/browsers install chrome-headless-shell@stable --path "%LOCALAPPDATA%/chrome-headless-shell"` and point `HYPERFRAMES_BROWSER_PATH` at its executable, so `snapshot` and `thumbs` use it too. `timing-audit.mjs` and `click-walk.mjs` pick the browser the same way.

   The exit code is always 0. The title, head-gap and foot checks read the FCAJ theme classes; on a deck without any `fcaj-*` class the script prints one line, `no theme classes matched; title, head-gap and foot checks skipped`, and only the alignment checks run.
2. It seeks each slide to its last hold (the last fragment, or the mid-point of a slide without fragments) and prints one line per finding:

   | Kind | Means | Possible fix |
   |---|---|---|
   | `title` | The title wraps to a different line count than the slide is laid out for, or its last line is short against the longest (starting value: under 60 percent) | Reword or set the line count (`references/layout/header-title.md`) |
   | `head-gap` | Content starts close under the title, or leaves an empty band | Move the body top |
   | `foot` | Content reaches into the footer band, or off the canvas | Re-lay out, or lower the footer on that slide |
   | `align-x` | Two stacked elements whose centres miss by a few px (starting range: 5 to 40 px) | Look in the snapshot; when they are meant to share a centre, set both from one centre value |
   | `align-y` | Two side-by-side elements whose middles miss by a few px (starting range: 5 to 24 px) | The same, for a row |

3. Every finding is a heuristic. Open the snapshot of each flagged slide, fix the misses that are real, and leave the ones that are deliberate (a scene that bleeds off the canvas on purpose). The thresholds are tool parameters and can be changed per deck.

## Fixing at the source

- Elements that share a centre line are easier to keep aligned when they take one shared value (a CSS variable, one `left: 50%` with `translateX(-50%)`, one computed x in a generator) than separate offsets tuned by eye.
- In an SVG, centre text with `text-anchor="middle"` on the shared x; centre a box on it with `x = cx - w / 2`.
- Re-running the audit after a fix and snapshotting the slide again confirms it.
