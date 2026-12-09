# FCAJ closing slide QR codes

Read this when a deck in the FCAJ theme (`THEME.md`, same folder) needs the closing slide, which carries the presenter's LinkedIn and GitHub as QR codes.

## Ask for the links

Ask the presenter for both URLs: the LinkedIn profile and the GitHub profile or the repository of the talk. Never guess one, and never copy a QR code or a link out of a source deck: the FCAJ sample decks hold another person's profile. A presenter who wants only one code gets one.

## Generate the code locally

Generate each code on this machine with `segno` (pure Python, no network), as an inline SVG:

```sh
uvx segno "<url>" --error=m --border=2 --dark="#141B4D" --light="#ffffff" --no-xmldecl --no-namespace --no-size --svgclass=fcaj-qr-code --output=qr-<name>.svg
```

- Why local: an online QR service receives the presenter's profile link and returns an image the deck then depends on; the local tool sends nothing and the code stays inside the deck file.
- `--error=m` survives a projector's glare and a phone at an angle; `--border=2` is the quiet zone the scanner needs; navy modules on white are read by phone cameras more reliably than white modules on a dark slide.
- Keep the file next to the generator, not in the deck: the generator reads it and writes the `<svg>` inline into the slide. Inline SVG has no `<defs>` id, so two codes on one slide do not collide.

## Place it

```html
<div class="fcaj-qr-row" id="closing-qr">
  <figure class="fcaj-qr"><!-- inline svg of qr-linkedin.svg --><figcaption>LinkedIn</figcaption></figure>
  <figure class="fcaj-qr"><!-- inline svg of qr-github.svg --><figcaption>GitHub</figcaption></figure>
</div>
```

The row sits bottom right, above the footer, at 240 px per code, on the `light-sweep.svg` background with the white "Thank you!" in `.fcaj-cover` on the left.

## Verify the codes scan

Decode the closing slide's snapshot and compare each result with the URL the presenter gave:

```sh
npx hyperframes snapshot <deck> --at <closing slide mid-point> --no-end --output snaps-qr
uv run --with zxing-cpp --with pillow python -c "import sys,zxingcpp;from PIL import Image;[print(r.text) for r in zxingcpp.read_barcodes(Image.open(sys.argv[1]))]" snaps-qr/frame-00-at-<t>s.png
```

A code that does not decode, or decodes to a different URL, is regenerated before the deck is handed over. Scan it once with a phone from the back of a room as well when the hall is available.
