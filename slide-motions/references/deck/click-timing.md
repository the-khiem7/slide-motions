# Click timing: beats, holds and the timing gates

Read before writing or changing any slide timeline, and before handing a built deck over. It states what the slideshow does on each click, the rules a timeline must meet so every click lands on a finished frame, the beat method that makes the generator measure the holds instead of typing them, and the two checks that prove it.

## What a click does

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

## Rules every slide timeline meets

| Rule | Cause | What breaks if ignored |
|---|---|---|
| Every tween ends by the hold of its beat | A seek stops time at the hold | The motion freezes half-way until the next click; on the last hold that click changes slide instead |
| Nothing starts after the last hold, except an ambient loop in the live layer | The Next after the last hold leaves the slide | The motion is never seen. Repeating packets or cursors in the slide timeline are the usual case |
| The first hold shows the slide's main figure | Entering a slide lands on the first hold | The audience sees a background and a title, and the presenter clicks once just to start the slide |
| No exit before a hold: content that leaves must have been held. The move away is the first motion of the next beat | A hold is the only frame the presenter can talk over | A figure appears and leaves inside one click, and the presenter cannot name it |
| One click is one beat: one compact motion, no idle gap over about 0.5 s, about 2.4 s for the arrival and about 3.6 s authored for a step | The audience waits on every moving second, and an idle gap plays as waiting | Several beats play back to back, and the presenter waits on motion they did not announce |
| No auto-advance: never build an exit that expects the deck to move on | Nothing plays after a hold | The slide stops on an emptied frame |

## Beats: the generator measures the holds

Fragment times typed by hand next to tween times written elsewhere drift apart. In the benchmark deck, a fixed grid of 1.5, 3.5 and 5.5 s caused this, with no check failing:

- 15 tweens ran across a hold;
- 43 tweens started after the last hold;
- two slides arrived nearly blank.

The fix is that a slide script declares beats, and the holds are measured from them:

- Everything before `beat(2)` is beat 1, the arrival state (the header entrance included). `beat(N)` opens the tweens of click N, in order.
- At build time each beat is moved to start where the previous beat landed. An idle gap is waiting, and an overlap is a hold inside a tween.
- The beat's hold is the end of its last tween plus 0.05 s. The slide length is the last hold plus 0.4 s, rounded up to an eighth of a second, because lengths like 6.453 s summed in floating point make `check` report neighbouring slides as overlapping.
- Tweens of 60 s or more are ambient and belong in the live layer, never in a beat.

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

- The island is read statically by `present`, so the holds must be written into the HTML. A derive step builds the deck, loads it in headless Chrome and reads `window.__holds`. It writes one generated file per slide (for example `src/NN.holds.json`, holding the holds in local seconds and the length), then builds again until nothing changes; two passes settle.
- The generator reads the fragments and `data-duration` from those files. A slide without one is reported as a build problem, never given a typed grid. The generated files are committed with the deck and never edited by hand.
- Statement order decides the beat, not the position argument, so a slide script is written in beat order. A generator slide (`NN.gen.mjs`) emits the `beat(N)` calls itself.
- In the presented deck, keep each slide's real timeline in `window.__live.tl[id]` and the active slide in `window.__live.current()`, inside `register`. The click walk reads them.

## Gates

| When | Run | Fails on |
|---|---|---|
| After every build and every slide edit, by whoever edited (a worker includes the output in its report) | `node scripts/timing-audit.mjs --deck <deck> [--only NN,..]` | `midair` (a tween across a hold), `cut` (a tween after the last hold), `empty` (an arrival under a quarter of the last hold's content), `stale` (the deck built with other holds than the beats measure), `fade` (content that appeared during a click is gone at its hold) |
| Same run, reviewed but not failing | the same | `bundle` (several beats inside one click), `long` (one click moving over the budget at the live speeds) |
| End of a phase, before the deck goes to the presenter | `node scripts/click-walk.mjs --deck <deck> [--audience]` | A Next that lands on the wrong slide, never comes to rest on its hold, or rests later than the budget (3 s). A Prev that does not land at once |

- `timing-audit.mjs` reads the holds with the runtime's own rule, and every tween of each registered timeline. It walks nested timelines and skips the background settle, the length spacer and long loops. Content is counted as painted leaf elements outside the background and the theme chrome, so name the chrome selectors of a new theme in its `skip` list.
- `click-walk.mjs` serves the deck with `present` through the local `node_modules/hyperframes` CLI and presses Next through every hold, then Prev back to the first slide, then Next twice inside a slide after a Prev, all in headless Chrome. In plugin mode, start `present` yourself and pass `--url`. It reads the live timelines, which is the only check that sees the presented deck instead of seeks. With `--audience` it opens the audience tab and checks that tab, because the presenter tab then becomes a console whose player is a still preview.
- A static check is not evidence that the live deck works. The timing audit says the holds are right. The click walk says the presenter's clicks reach them.
- An orchestrator re-runs both gates itself before accepting a worker's slides. A worker optimises for finishing its task and sees only what its gate measures.
