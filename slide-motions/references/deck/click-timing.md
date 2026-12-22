# Click timing: runtime facts, beats and the timing tools

Read before writing or changing any slide timeline. It states what the slideshow does on each click and the timeline facts that follow from it, one method (beats) that makes the generator measure the holds instead of typing them, and the audit tools available. The runtime facts are firm, each with its cause. Pacing habits (how long a click should take, what the first hold shows) are optional and live in `references/principles/pacing.md`.

## Runtime facts

### What a click does

The slideshow never plays a slide. It seeks, and each seek target is a hold: the frame the audience looks at while the presenter talks.

| Action | The slideshow seeks to |
|---|---|
| Entering a slide (Next from the previous slide) | Its first fragment, or the slide's mid-point when it has no fragments |
| Next inside a slide | The next fragment |
| Next on the last fragment | The first hold of the next slide. Before that it seeks the slide being left to its end, out of sight |
| Prev | The first hold of the previous slide, never the previous fragment |
| Nothing pressed | Nothing. There is no auto-advance: a slide waits on its hold until the presenter clicks |

- The runtime floors every seek to its 30 fps frame grid, so a slide rests up to 1/30 s before its hold time. The hold pad (0.05 s after the last tween) must stay above one frame, or the rest frame falls inside the tween.
- On a slide change the runtime also seeks the slide being left, to its end going forwards and to its start going back. The live layer must ignore those edge seeks (`references/deck/live-motion.md`), or it replays the entered slide on the next click.

The live playthrough (`references/deck/live-motion.md`) plays the motion between two holds, skipping the idle stretch before and after it (entrance at authored speed, steps at 1.5x by default), so each click shows exactly the tweens between the previous hold and the next one.

### What the timeline must do because of it

| Fact | Cause | What breaks without it |
|---|---|---|
| Every tween ends by the hold of its beat | A seek stops time at the hold | The motion freezes half-way until the next click; on the last hold that click changes slide instead |
| Nothing starts after the last hold, except an ambient loop in the live layer | The Next after the last hold leaves the slide | The motion is never seen. Repeating packets or cursors in the slide timeline are the usual case |
| Nothing relies on auto-advance, so a beat does not end on an exit | Nothing plays after a hold | The slide stops on an emptied frame with nothing to continue it |
| Holds are derived from the tweens, not typed | A hand-typed fragment time drifts from the tweens | A hold inside a tween freezes the motion, a tween after the last hold is never seen, slides arrive nearly blank, and no lint reports it |

## Beats: one way to let the generator measure the holds

Fragment times typed by hand next to tween times written elsewhere drift apart. In the benchmark deck, a fixed grid of 1.5, 3.5 and 5.5 s caused this, with no check failing:

- 15 tweens ran across a hold;
- 43 tweens started after the last hold;
- two slides arrived nearly blank.

One way to avoid it is that a slide script declares beats, and the holds are measured from them. The `beats()` code below is one reference implementation; any method that derives the holds from the tweens does the same job.

- Everything before `beat(2)` is beat 1, the arrival state (the header entrance included). `beat(N)` opens the tweens of click N, in order.
- At build time each beat is moved to start where the previous beat landed. An idle gap is waiting, and an overlap is a hold inside a tween.
- The beat's hold is the end of its last tween plus 0.05 s. The slide length is the last hold plus 0.4 s, rounded up to an eighth of a second, because lengths like 6.453 s summed in floating point make `check` report neighbouring slides as overlapping.
- Long loops (60 s or more in the reference code) are ambient and belong in the live layer, not in a beat.
```js
// In the composition script, before the slide scripts. Each slide calls beats(id, tl) right after its background
// tween, runs its own script with `beat` in scope, then stores beat.done(<holds the deck was built with>).
window.__holds = {};
function beats(id, tl) {
  var marks = [tl.getChildren(false, true, true).length], n = 1;
  function beat(k) {
    if (k === 1 && n === 1) return;
    if (k !== n + 1) throw new Error(id + ": beat(" + k + ") follows beat(" + n + ")");
    marks.push(tl.getChildren(false, true, true).length); n = k;
  }
  beat.done = function (expected) {
    var kids = tl.getChildren(false, true, true), holds = [], prev = 0;
    marks.forEach(function (m, i) {
      var group = kids.slice(m, i + 1 < marks.length ? marks[i + 1] : kids.length)
        .filter(function (c) { return c.totalDuration() < 60; });
      if (!group.length) throw new Error(id + ": beat " + (i + 1) + " has no tween");
      if (i > 0) {
        var first = Math.min.apply(null, group.map(function (c) { return c.startTime(); }));
        group.forEach(function (c) { c.startTime(c.startTime() + prev - first); });
      }
      var end = Math.max.apply(null, group.map(function (c) { return c.startTime() + c.totalDuration(); }));
      prev = Math.round((Math.max(end, prev) + 0.05) * 1000) / 1000;
      holds.push(prev);
    });
    if (expected && JSON.stringify(expected) !== JSON.stringify(holds)) console.warn("[holds] " + id + " is stale: rebuild");
    return { holds: holds, duration: Math.ceil((prev + 0.4) * 8) / 8 };  // eighths add up exactly
  };
  return beat;
}
```

- The island is read statically by `present`, so the holds must be written into the HTML. A derive step builds the deck, loads it in headless Chrome and reads `window.__holds`. It writes one generated file per slide (for example `src/NN/holds.json`, holding the holds in local seconds and the length), then builds again until nothing changes; two passes settle.
- The generator reads the fragments and `data-duration` from those files. A slide without one is reported as a build problem, not given a typed grid. The generated files are committed with the deck and are not edited by hand, because a hand edit drifts from the beats.
- Statement order decides the beat, not the position argument, so a slide script is written in beat order. A generator slide emits the `beat(N)` calls itself.
- `window.__live.tl[id]` (each slide's real timeline) and `window.__live.current()` (the active slide), set inside `register`, are needed only when you run the click walk, which reads them.

## Available tools

Both tools are standalone and run from the deck repository's `engine/skill/` copy. Run them when motion changed; nothing requires a cadence.

| Tool | Run | Reports |
|---|---|---|
| Timing audit | `node engine/skill/timing-audit.mjs --deck <deck> [--only NN,..]` | Faults, the only findings that fail the run: `midair` (a tween across a hold), `cut` (a tween after the last hold), `stale` (the deck built with other holds than the beats measure). Report-only items: `empty` (an arrival with little of the last hold's content), `fade` (content that appeared during a click is gone at its hold), `bundle` (several beats inside one click), `long` (one click moving over a pacing budget at the live speeds) |
| Click walk (optional) | `node engine/skill/click-walk.mjs --deck <deck> [--audience]` | A Next that lands on the wrong slide, never comes to rest on its hold, or rests later than a pacing budget (starting value 3 s). A Prev that does not land at once |

- `timing-audit.mjs` reads the holds with the runtime's own rule, and every tween of each registered timeline. It walks nested timelines and skips the background settle, the length spacer and long loops. Content is counted as painted leaf elements outside the background and the theme chrome, so name the chrome selectors of a new theme in its `skip` list.
- `click-walk.mjs` serves the deck with `present` through the local `node_modules/hyperframes` CLI and presses Next through every hold, then Prev back to the first slide, then Next twice inside a slide after a Prev, all in headless Chrome. In plugin mode, start `present` yourself and pass `--url`. It reads the live timelines, which is the only check that sees the presented deck instead of seeks. With `--audience` it opens the audience tab and checks that tab, because the presenter tab then becomes a console whose player is a still preview.
- A static check is not evidence that the live deck works. The timing audit says the holds are right. The click walk says the presenter's clicks reach them.
- The scripts catch up with this wording in step 5 of SLM-P22: until then `timing-audit.mjs` still fails on `empty` and `fade` and `click-walk.mjs` still fails on its fixed budget.
