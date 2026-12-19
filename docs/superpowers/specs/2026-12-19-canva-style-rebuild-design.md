# Rebuild walimatul-urus in the Canva reference style — Design

## Intent & why

The live site (`index.html`, deployed via GitHub Pages at
`afiqharith20.github.io/walimatul-urus`) is a wine/maroon + olive single-scroll
wedding invitation. The owner wants it re-themed to match the visual and
navigational feel of a separate Canva "share as website" invitation
(`weddingofaliffxadilla.my.canva.site`), which they like, while keeping it as
their own working, static, GitHub-Pages-hosted site. Navigation structure is
explicitly in scope, not just colors: the Canva reference opens on a
click-to-open cover, then a hub menu, then a long details page — not one
continuous scroll.

## What the reference actually is (constraint)

Canva's "share as website" export is a canvas of absolutely-positioned image
layers at one fixed design size — not a responsive layout. Confirmed by
walking every page in a sized browser: decorative elements (silver oval
frames, lace doilies, embossed plaques, floral cutouts, line-art illustrations)
are individual bitmap/vector stickers pinned at pixel coordinates, and the
console logs Canva's own `rect-element is not present in the container` layout
errors outside its native viewport. None of that is reusable responsive
markup, and the specific graphic assets belong to that Canva project/template
— they are not ours to copy or re-host.

So: rebuild the **navigation structure** (click-to-open cover → hub menu →
details page, via hash routing) and the **visual language** (palette,
textures, frame/border motifs, typography pairing, illustration style) as new,
original, responsive implementation — not a pixel copy of the Canva page.

## Goals

- Single static `index.html` (no build step, no backend), deployable to
  GitHub Pages exactly as today.
- Three-stage flow, hash-routed so each stage is linkable/back-button-able:
  1. **Cover** — click-to-open envelope/seal interaction, olive silk-like
     textured background, couple name + "Buka Undangan" cue.
  2. **Menu** — hub page: couple monogram/plaque, and link-cards to
     "Butiran Majlis" (→ Details top), "Lokasi Majlis" (→ external Google
     Maps, as the reference does), "Hubungi / RSVP" (→ Details, contacts
     section).
  3. **Details** — one long scrolling page carrying everything the current
     site already has: formal invitation wording (Bismillah, host names,
     couple names), date/time, live countdown, venue address + embedded
     Leaflet map, contacts list (phone links), closing thank-you — restyled
     to the new look.
- New visual language throughout: deep olive-green + ivory/cream palette,
  paper-grain / velvet-curtain / silk CSS-gradient textures, oval "frame"
  motifs built from CSS/SVG (not bitmap stickers), a cursive-script +
  tracked-serif type pairing, fine SVG line-art accents in the same spirit as
  the current leaf-sprig symbol, pill-shaped phone buttons, circular icon
  links.
- Keep all existing functionality: live countdown, Leaflet/OpenStreetMap
  venue map, floating "open in Maps" link, reveal-on-scroll animation,
  reduced-motion support, Malay copy, accessibility attributes (aria-labels,
  landmarks).
- Keep it a single file (matches the project's current single-`index.html`
  convention) unless the owner later wants it split.

## Non-goals / anti-goals

- No working RSVP submission form/backend — the reference site doesn't
  actually have one either (just an icon); out of scope.
- No copying Canva's actual images/graphics/fonts-as-images; replace with
  CSS/SVG or stock photography from sources already used in the project
  (Pexels), kept thematically consistent (olive/floral).
- No literal absolute-position "sticker collage" layout — it won't survive
  different screen sizes and isn't accessible.
- Not a goal to match every one of the reference's many pages 1:1 (e.g. its
  separate music-player widget) — reproduce the *feel*, not every widget.

## Approaches considered

1. **Reskin only, keep single scroll.** Lowest risk, but rejected — the
   owner explicitly chose to rebuild navigation too.
2. **Hash-routed cover → menu → details, single file.** Mirrors the
   reference's actual navigation shape (it also uses `#page-0`/`#page-1`
   anchors) while staying static and responsive. **Chosen.**
3. **True multi-page site (separate `.html` files per route).** Would also
   work, but a single file with JS-toggled "page" sections is simpler to
   keep deploy-identical to today (still just `index.html`) and easier to
   share state (e.g. countdown target, map init) across routes. Picked over
   this for lower complexity.

## Decided

- Routing: `location.hash` (`#cover` default, `#menu`, `#details`) driving a
  small JS controller that toggles a `.page--active` class on three
  full-viewport `<section>`s; `hashchange` + initial load both handled;
  browser back/forward works for free.
- Cover's "click to open" sets `location.hash = '#menu'` with a short CSS
  transition (not a hard cut), respecting `prefers-reduced-motion`.
- Palette: replace `--wine`/`--maroon`/`--rose`/`--pink` tokens with an
  olive-forward set (deep olive, sage, ivory/cream, warm gold-brown, dark
  bronze-green for text) — reusing the existing CSS custom-property
  structure so the rest of the stylesheet's logic doesn't need rewriting.
- Textures: CSS gradients/noise-SVG for silk (cover), paper-grain (menu),
  velvet-curtain (details hero) — no external texture image downloads
  without the owner picking a license-clear source first.
- Frames/borders: CSS (double borders, inset box-shadow "bevel", radial
  vignette) and new inline SVG (oval frame outline, scalloped/lace-style
  border pattern, simple line-art candlestick/bouquet/rings icons in the
  same hand-drawn stroke style as the existing `#leaf-sprig` symbol).
- Typography: keep the existing Google Fonts (`Great Vibes` for script,
  `Italiana`/`Jost` for serif/sans) since they already match the
  cursive + tracked-serif pairing seen in the reference; no new font load
  needed.
- Countdown, Leaflet map, lucide icons, phone/maps links: carried over
  as-is from the current `index.html`, restyled only.

## Left to the builder

- Exact copy for the menu page's three link-card labels (Malay wording can
  follow current site's existing phrases).
- Exact SVG paths for the new line-art icons (candlestick, bouquet, rings) —
  style must match the existing leaf-sprig's stroke weight/roundedness, not
  be pixel-identical to the Canva ones.
- Minor animation timing/easing choices for the cover→menu transition.
