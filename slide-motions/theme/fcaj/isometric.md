# FCAJ theme: isometric scenes

Read this with `references/deck/isometric.md` (the method) when a deck uses the FCAJ theme and draws isometric scenes. It holds only what the theme changes: the colours and the placement. The method, the kit API and the pitfalls are in the method file.

## Backgrounds

The scenes were proven on `fcaj-bg--slate` (flat #161E2D), which gives every platform edge a clean contrast. A gradient background (`navy`, `violet`) was not tried under a scene; its bright corner would sit behind the soft edge mask. Use `slate` for any slide that holds a scene.

## Colours

| Part | Colour | Source |
|---|---|---|
| Boundary edge, default | `#cbd5f5` (`--fcaj-ice`) | Theme palette |
| Packet, accents, address text | `#ff9900` (`--fcaj-orange`) | Theme palette |
| Slab top fill, dark translucent | `#101646` default, `#161c58` for the outer platform, `#0f2f55` for the middle one, `#16345a` for the inner one | Chosen against `slate`; the kit default is a navy near `--fcaj-navy` |
| Side faces | The edge colour mixed toward `#0a0f3a` (84 % for the +x face, 72 % for the +y face) | Kit `prism()` |
| Label halo | `#0a0f3a`, 7 px stroke behind the text | Kit `label()` |
| Region, private subnet | `#00a4a6` | AWS group colour, from the deck brief |
| VPC, public subnet | `#7aa116` | AWS group colour, from the deck brief |
| Transit Gateway, hub, attachment | `#8c4fff` | AWS group colour, from the deck brief |
| Allowed marker | `#3ddc84` | Deck |
| Blocked marker | `#ff5c5c` | Deck |

Set the theme rows through the kit's `theme()` (`scripts/iso-kit.mjs`) once at the top of each generator, with this object kept in one file of the deck (for example `engine/deck/iso-theme.mjs`) and imported by every generator:

```js
export const FCAJ_ISO = {
  face: "#101646", shadow: "#0a0f3a", edge: "#cbd5f5", text: "#fff",
  font: "Arimo, Arial, sans-serif", mono: "Consolas, 'Courier New', monospace",
  iconDir: "assets/aws-icons/", base: "#050824", baseEdge: "rgba(214,222,255,0.45)", leader: "rgba(214,222,255,0.6)",
  flow: "#ff9900", flowTop: "#2a1d0a", sphere: ["#fff2cc", "#ffb43a", "#e07800"],
  blocked: "#ff5c5c", blockedSphere: ["#ffd0d0", "#ff7a7a", "#c22a2a"], blockEdge: "#141b4d",
};
```

With these values the shipped kit gives the same bytes as the benchmark deck's kit before it was made theme-neutral. Only the first two rows of the table come from the theme; the group colours are the AWS ones and belong to the subject, not to FCAJ. A deck on another subject picks its own.

## Placement

| Item | Value | Why |
|---|---|---|
| Scene svg size | 1728 x 760 inside `.fcaj-body` (x 96 to 1824) | The body box under a one-line title, `--fcaj-body-top` 190 px; the scene shares the box width |
| Text in the scene | 40 px minimum, Arimo (`font-family="Arimo, Arial, sans-serif"`; mono for addresses) | Audience text; matches the theme font |
| Camera centre | About `[864, 430]` for a centred focus, `[520, 440]` when a card sits on the right | The centre of the 1728 px body, shifted to leave room for a card |
| Edge mask | 50 to 90 px left and right, 60 px top and bottom | Clears the stripe on the left and the footer band at the bottom |
| Footer | Keep the scene above the footer band (top about 983 px) at every hold | The layout audit flags a bleed. A deck may keep one on purpose: the benchmark deck's Nitro scene reaches 27 px into the band at its last hold, and the presenter kept it |

A zoomed scene is the only content that may run edge to edge; the header stays at its normal place, so keep the focus below `--fcaj-body-top`.
