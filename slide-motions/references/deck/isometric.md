# Isometric scenes with a camera zoom

Read this when a slide shows a system as a 3D-looking scene (platforms, bridges, upright icons) that the camera zooms into, one focus per beat. The method comes from a deck of technical diagrams where one isometric world per part let the camera carry the hand-off from slide to slide. In that deck flat diagrams beside one isometric slide read as two styles, so it kept to isometric throughout; a deck may mix them.

## Projection

True isometric, 30 degrees. With a view scale `s` and screen origin `(ox, oy)`:

```
screen x = (x - y) * cos30 * s + ox
screen y = ((x + y) * sin30 - z) * s + oy
```

World x runs to the lower right, y to the lower left, z is up. The viewer sees the top, the +y face (front left) and the +x face (front right) of a block. Painter's order: draw small `x + y` first and low `z` first. Without that order a far object paints over a near one, because SVG has no depth buffer.

## Kit API

The skill ships the kit as `scripts/iso-kit.mjs`: pure functions that return SVG markup strings, deterministic (no randomness), so a generator reruns to the same bytes. Copy it into the repository's `engine/skill/` unchanged and set the deck's look through `theme()`, so the copy stays byte-identical to the skill's and a kit fix reaches every deck. Icon sizes, text sizes and line widths are screen px and ignore the world scale `s`.

| Function | Draws or returns |
|---|---|
| `theme({ face, shadow, edge, text, font, mono, iconDir, base, baseEdge, leader, flow, flowTop, sphere, blocked, blockedSphere, blockEdge })` | Sets the palette, the label fonts and the icon folder for every later call (module state: call it once at the top of a generator, before drawing). Neutral defaults for a dark slide; a theme file gives its own values (FCAJ: `theme/fcaj/isometric.md`) |
| `view({ ox, oy, s })` | Sets the screen position of the world origin and the scale for every later call (module state: call it once at the top of a generator) |
| `iso(x, y, z)` | World point to screen `[sx, sy]` |
| `camTo([x,y,z], [cx,cy], scale)` | `{ x, y, scale }` that puts a world point at a viewport point (see Camera) |
| `slab({ x, y, w, d, h, z, edge, top, side, dash })` | Platform: top face plus the two visible sides, the +x side darker. `x, y` is the back corner, `w` along x, `d` along y, `z` the bottom, `h` the thickness |
| `prism(poly, { z, h, edge, top })` | Vertical prism over a convex ground polygon (round platforms, oriented decks). A slab is a prism over a rectangle |
| `zone({ x, y, w, d, z, color })` | Dashed outline flat on a top face, no thickness (a sub-region of a platform) |
| `bridge({ from, to, z, h, width, post, pathId })` | Raised deck between two ground points, optional pillars and an invisible path above it for packets. Axis-aligned runs only |
| `billboard({ x, y, z, icon, size, lift })` | Upright icon on a small elliptical base, never skewed |
| `label({ x, y, z, text, size, anchor, dx, dy, mono, icon })` | Flat upright text with a dark halo; `dx, dy` shift in screen px; `icon` is drawn left of the text |
| `leader({ from, to, dx, dy })` | Thin dashed line from a world point to another plus a screen shift, tying a label to a platform |
| `pathD(points, radius)` | SVG path data through world points, optional rounded corners |
| `defs(prefix)` | Gradients and glow for the slide, ids `<prefix>-sphere`, `-blocked`, `-glow` |
| `packet({ id, x, y, z, r, blocked })` | Glowing sphere at a world point; GSAP then moves it by screen offsets. The `id` must start with the slide prefix, because the gradient is looked up as `<prefix>-sphere` |
| `block({ x, y, z, r })` | Flat marker (circle with a cross) for a blocked path |
| `svg(prefix, w, h, inner)` | Wraps the scene in the slide's `<svg>` |
| `shade(hex, f)` / `mix(a, b, t)` | Darken a colour by a factor / blend two colours; side faces derive from the top colour this way |

It helps to keep brand values out of the generators: one `theme()` call with the theme's object, then per-object colours only where the subject needs them (the AWS group colours on boundary edges). Why: a kit with one deck's palette hardcoded was not shippable, and colours scattered through generators drift between slides.

## Generator pattern

Each isometric slide is made by a generator in its slide folder (`src/NN/`), which writes the scene markup and the timeline body beside itself; the generated files carry a header saying to edit the generator. Geometry that two slides share goes in a world module (in `src/`, outside the slide folders) that both generators import: the platforms, the view, the camera framings. Why: when the next slide starts from the previous slide's final camera and draws the same objects at the same world coordinates, the figure keeps its place across the cut, so the camera appears to carry on. Change the numbers in the world module and rerun the generators; an edit made to a generated file is lost at the next run.

A world module can also hold helpers the kit lacks: a `fit()` that sets `view` so a list of world points fills a box, a bridge at any angle (built from `prism` over an oriented rectangle), a ring of points, a round platform, a screen offset `off(a, b)` between two world points for a packet tween.

## Camera

Wrap the whole scene in `<g id="sNN-cam">` and tween it with GSAP: `{ x, y, scale, svgOrigin: "0 0" }`. Pick the target with `camTo(worldPoint, [cx, cy], scale)`: the result puts that world point at the viewport point `[cx, cy]`. Draw the scene first, then zoom: the audience sees the whole before the part.

A hand-off between slides: the first slide ends at a camera `CAM_A`, the next slide starts its camera at `CAM_A` and tweens to its own framing in its first beat. Both read the framings from the shared world module.

## Billboards

Service icons stand upright on a small base and are never skewed, rotated or recoloured. Why: the official icon terms forbid altering an icon, and a skewed icon reads as a different glyph. The base ellipse is the only part tied to the ground plane. A group icon (a boundary) goes next to a label, not on a slab.

## Soft scene edges

When the scene overflows the viewport during a zoom, mask the `<svg>` with two crossed CSS gradients so the scene fades into the background instead of ending on a hard crop:

```css
#sNN #sNN-svg {
  mask-image: linear-gradient(to right, transparent, #000 90px, #000 calc(100% - 90px), transparent), linear-gradient(to bottom, transparent, #000 60px, #000 calc(100% - 60px), transparent);
  mask-composite: intersect;
  -webkit-mask-image: /* same list */; -webkit-mask-composite: source-in;
}
```

## Ambient loops

Motion that carries meaning while a slide is held (a packet that keeps crossing a link, a ping ring around a hub) goes in the slide's live file, with the rules of `references/deck/live-motion.md`. Specifics for isometric scenes: put the looping copies in a group with class `amb` (hidden in stills), leave the timeline's own packet untouched, and move the loop copy by the same screen offset `off(a, b)` as the timeline packet. A ping ring on a ground plane is an ellipse with `ry = 0.58 * rx` (tan 30), animated through `attr: { rx, ry }`.

## Camera moves and beats

| Rule | Why | What breaks if ignored |
|---|---|---|
| The move to a new focus is the first motion of the next beat, not the tail of the previous one | A hold is where a beat's last tween ends; a move at the tail of beat N would land after hold N and show the audience a half-moved camera | The hold shows the scene mid-zoom |
| Each hold shows its focus complete: everything the beat introduced has landed and the camera is at rest | The presenter talks over the hold | Labels still entering while the presenter speaks |
| Tip: elements the new focus does not need can fade out in the same beat as the move (for example `opacity` to 0, or to 0.12 for a platform) | Labels of the wide shot are the wrong size and position after the zoom | Wide-shot labels crowd the close-up |
| Tip: a slide that starts on a camera hand-off can tween the camera from the previous slide's framing early in beat 1 (0.2 s on the benchmark deck) | The previous slide's last frame is the first frame of this one | A visible jump between slides |

## Pitfalls

| Do | Why | What breaks if ignored |
|---|---|---|
| To animate only `scale` under `svgOrigin: "0 0"`, put the translation on an outer static `<g transform="translate(...)">` and the scale on the inner camera group (or move the outer group's `x, y` and scale the inner one) | GSAP rescales an unchanged `x` with the scale when `svgOrigin` is set, so a tween that changes only `scale` also moves x | The scene drifts sideways during a zoom |
| Animate a camera group that has no `transform` attribute; wrap any group that carries one in a parent `<g>` and move the parent | GSAP overwrites the `transform` attribute | The element's own placement is lost |
| `fromTo` with explicit start values for every camera, packet and rise tween, and `immediateRender: false` on a tween that must not render before its start | The slide is seeked in any order; an implicit start reads whatever the last seek left | A back seek lands on a wrong frame; a later tween blanks an element early |
| Start a packet with `tl.set(id, { x: 0, y: 0, opacity: 0 }, 0)`, then move it by `off(a, b)` | A packet is placed at its first world point and GSAP moves it by screen offsets | Packets start at the wrong place or show before the beat |
| Use `bridge()` only for axis-aligned runs; for any other angle build a deck with `prism` over an oriented rectangle | The kit throws on a diagonal because it draws the sides exactly | Generator error, or a skewed deck |
| Keep a prism's ground polygon convex and wound x+ then y+ | The visible-face test uses the edge normal of that winding | Missing or wrong side faces |
| Tip: to place two things on one screen row, choose world points on the same line `x + y = const` | Screen y depends on `x + y`; a bridge between points on that line is horizontal | A "straight" link tilts on screen |
| Tip: keep labels flat, with the halo, at a size the back of the room can read (40 px or more worked on the benchmark deck) | Labels are audience text; the halo keeps them readable over a slab edge | Unreadable labels over a slab |
| Give every `label()` with an icon an `anchor` and check it in a snapshot | The icon position uses a rough text width estimate (0.56 em per character, 0.6 mono) | An icon overlapping or far from its text |
| Give every id a slide prefix (`s08-pk`) and every CSS selector the same prefix | A deck merges all slides in one document | A selector or gradient id of one slide hits another |
| Name each layer that enters separately (`cloud`, `vpc`, `cidr`) and key them in a groups object | Each slide places the same objects in its own order | A reordered beat means a rewrite of the markup |
| Tip: take a still `snapshot` at each hold, and the layout audit can run on it | A zoomed scene can run under the header or into the footer | A scene bleeding into the footer band |
| Draw the scene in an svg sized to the body box and leave the title area free | The header and the footer sit around the body box, wherever the slide's density places them (`references/layout/header-title.md`) | A scene hidden under the header |
