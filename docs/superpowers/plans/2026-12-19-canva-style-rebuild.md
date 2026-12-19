# Canva-Style Rebuild Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild `index.html` as a hash-routed cover → menu → details single-page static site, re-themed in an olive/ivory Canva-inspired visual language, with all current functionality (countdown, Leaflet map, phone/maps links, reveal animation) preserved.

**Architecture:** One `index.html` file (no build step). Three full-viewport `<section class="page">` elements (`#cover`, `#menu`, `#details`) toggled by a small hash-routing controller (`location.hash` + `hashchange`). CSS custom properties carry the new olive/ivory palette; new CSS/SVG supply texture and frame/border motifs in place of Canva's bitmap stickers.

**Tech Stack:** Plain HTML/CSS/vanilla JS, Google Fonts (Great Vibes, Italiana, Jost — already loaded), Leaflet 1.9.4 (already loaded), lucide icons (already loaded). No new dependencies.

**Spec:** `docs/superpowers/specs/2026-12-19-canva-style-rebuild-design.md`

## Global Constraints

- Single static `index.html`, deployable to GitHub Pages unchanged (no backend, no build step, only relative/CDN paths).
- No RSVP submission form/backend (spec non-goal).
- No reuse of Canva's actual bitmap/vector assets or fonts-as-images; new decorative elements are CSS/SVG or existing Pexels photo sources only.
- Keep Malay copy, aria-labels/landmarks, and `prefers-reduced-motion` handling.
- Keep the existing countdown target (`2027-02-06T10:00:00+08:00`), venue coordinates (`5.0289,118.3333`), and all current contact numbers/links byte-for-byte — only their surrounding markup/style changes.

## Review Focus

- Loading the page with a URL hash already set to `#details` or `#menu` (deep link / reload) must show that page immediately, not default to the cover — Task 2 covers this with an explicit initial-hash check.
- `prefers-reduced-motion: reduce` must disable the cover→menu transition and reveal animation instantly, same as today's reveal-only handling — Task 3 extends the existing media query.
- Keyboard/screen-reader users must not be able to tab into or have content announced from the two inactive pages — Task 2's controller sets `inert`/`aria-hidden` on inactive pages, verified with a Tab-key pass.
- The Leaflet map lives on the details page, which is hidden (`display:none`) until routed to; Leaflet sizes itself from its container's dimensions at init, so showing a previously-`display:none` map renders it blank/broken — Task 5 adds an explicit `invalidateSize()` call on every route-to-`#details`, not only the old scroll-based `IntersectionObserver`.
- Narrow mobile widths (<360px, already a named breakpoint in the current CSS) must not let the new oval-frame/lace-border decorations overflow or clip text — Task 6 includes a 375px and 320px viewport check.

---

## File Structure

- Modify: `index.html` — the only file touched. All CSS stays in its existing `<style>` block; all JS stays in its existing `<script>` block at the end of `<body>`.
- Create: none (plan and spec docs already exist under `docs/superpowers/`).

---

### Task 1: Olive/ivory palette and texture tokens

**Files:**
- Modify: `index.html` (`:root` custom properties and new texture utility classes inside the existing `<style>` block)

**Interfaces:**
- Produces: updated `:root` tokens — `--olive-deep`, `--olive-sage`, `--ivory`, `--cream` (existing, keep), `--bronze` (replaces `--gold` role, same usage sites), `--ink` (existing, keep), plus new `--text-on-olive` for light text on dark olive backgrounds. Later tasks reference these names only.
- Produces: new utility classes `.tex-silk`, `.tex-paper`, `.tex-velvet` (background-image/gradient recipes), usable on any section.

- [ ] **Step 1: Inventory current color usages**

Run: `grep -n "var(--wine\|var(--maroon\|var(--rose\|var(--pink\|var(--olive\b\|var(--gold" index.html`
Expected: a list of every selector using the retired wine/maroon/rose/pink tokens — this is the checklist for Step 3.

- [ ] **Step 2: Add new tokens to `:root`**

Add alongside (not yet removing) the existing tokens: `--olive-deep:#3c4a22; --olive-sage:#7c8a52; --bronze:#b08d57; --text-on-olive:#f3ecd8;`. Keep `--ivory`, `--cream`, `--ink` as-is (already close to the reference palette).

- [ ] **Step 3: Repoint each usage found in Step 1**

For every selector listed in Step 1, replace `var(--wine)`/`var(--maroon)` → `var(--olive-deep)`, `var(--rose)` → `var(--bronze)`, `var(--pink)` → `var(--olive-sage)` at 30-40% mix (use the existing color but swap the hue family — exact shade is the implementer's call as long as it reads as olive/ivory, not wine/maroon). Do not touch structural properties (padding, layout) on these rules, only color values.

- [ ] **Step 4: Remove the now-unused retired tokens from `:root`**

Delete `--wine`, `--wine2`, `--maroon`, `--rose`, `--pink` declarations once Step 1's grep returns no matches.

- [ ] **Step 5: Add three texture utility classes**

```css
.tex-silk{background:
  repeating-linear-gradient(115deg,rgba(255,255,255,.05) 0 2%,transparent 2% 6%),
  radial-gradient(ellipse at 30% 20%,rgba(255,255,255,.08),transparent 55%),
  linear-gradient(135deg,var(--olive-deep),var(--olive-sage) 60%,var(--olive-deep))}
.tex-paper{background:
  radial-gradient(circle at 15% 25%,rgba(0,0,0,.025) 0 1px,transparent 1px) 0 0/6px 6px,
  var(--cream)}
.tex-velvet{background:
  repeating-linear-gradient(90deg,rgba(0,0,0,.18) 0 1.5%,rgba(255,255,255,.03) 1.5% 3%),
  var(--olive-deep)}
```

- [ ] **Step 6: Verify in browser**

Open `index.html` in the browser pane, screenshot. Expected: no wine/maroon anywhere; existing sections now read olive/ivory; no console errors.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Repoint palette from wine/maroon to olive/ivory, add texture tokens"
```

---

### Task 2: Hash-routing controller with accessibility

**Files:**
- Modify: `index.html` (wrap existing `<main>` content, add controller script)

**Interfaces:**
- Consumes: none from Task 1.
- Produces: three top-level sections `<section id="cover" class="page">`, `<section id="menu" class="page">`, `<section id="details" class="page">` (the existing `<main>` content from the current file moves inside `#details`, unchanged for now — Task 5 restyles it); a JS function `goToPage(name)` (`name` one of `'cover'|'menu'|'details'`) that later tasks' buttons/links call via `location.hash = name`; this is the only page-switch entry point other tasks use.

- [ ] **Step 1: Add the three `.page` wrapper sections**

Replace the current single `<main>` wrapper so that `#cover` and `#menu` are new empty placeholder `<section>`s (filled in Tasks 3-4) positioned before the existing content, and the current `<main>` content is moved as-is inside `<section id="details" class="page">` (replacing the bare `<main>` tag with this section; keep all children and ids unchanged).

- [ ] **Step 2: Add page CSS**

```css
.page{display:none}
.page--active{display:block}
```

- [ ] **Step 3: Write `goToPage` and the routing controller**

```js
function goToPage(name){ location.hash = name; }
function applyRoute(){
  const name = (location.hash.replace('#','') || 'cover');
  const valid = ['cover','menu','details'].includes(name) ? name : 'cover';
  document.querySelectorAll('.page').forEach(el=>{
    const active = el.id === valid;
    el.classList.toggle('page--active', active);
    el.toggleAttribute('inert', !active);
    el.setAttribute('aria-hidden', String(!active));
  });
  document.querySelectorAll('.reveal:not(.visible)').forEach(el=>revealObserver.observe(el));
}
window.addEventListener('hashchange', applyRoute);
applyRoute();
```

Place this before the existing `DOMContentLoaded` reveal-observer setup, and move `revealObserver`'s declaration earlier in the script so `applyRoute` can reference it (or call `applyRoute()` at the end of the existing `DOMContentLoaded` handler, after `revealObserver` is defined — implementer's choice, either satisfies the ordering requirement).

- [ ] **Step 4: Manual verification — default route**

Open `index.html` with no hash. Expected: only `#cover` has `page--active`; `#menu` and `#details` have `inert` and `aria-hidden="true"`.

- [ ] **Step 5: Manual verification — deep link**

Open `index.html#details` directly (simulating a reload on that hash). Expected: `#details` is the only active page immediately on load, with no flash of `#cover`.

- [ ] **Step 6: Manual verification — keyboard trap**

With `#cover` active, press Tab repeatedly. Expected: focus never lands on an element inside `#menu` or `#details`.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Add hash-routed cover/menu/details page controller"
```

---

### Task 3: Cover page

**Files:**
- Modify: `index.html` (`#cover` section content + styles + `prefers-reduced-motion` block)

**Interfaces:**
- Consumes: `.tex-silk` (Task 1), `goToPage('menu')` (Task 2).
- Produces: nothing new consumed by later tasks (menu/details don't reference cover internals).

- [ ] **Step 1: Build cover markup**

Inside `<section id="cover" class="page tex-silk">`: couple name heading (reuse `.script`/`.serif` classes from the existing type system), an eyebrow label ("UNDANGAN PERKAHWINAN" style, reuse `.eyebrow`), and a clickable seal/envelope control: a `<button type="button" class="cover-seal">` containing a short "Klik untuk buka" label, `onclick="goToPage('menu')"`.

- [ ] **Step 2: Style the seal as an oval frame (CSS/SVG, not a bitmap)**

Build the oval using `border-radius:50%`/`45%` with layered `box-shadow` (outer soft shadow + inset highlight) to suggest an engraved metal ring, per the design doc's "CSS bevel" decision — no external image.

- [ ] **Step 3: Add the open transition**

```css
.cover-seal{transition:transform .5s var(--ease-smooth),opacity .5s var(--ease-smooth)}
.cover-seal.opening{transform:scale(1.15);opacity:0}
```
On click, add the `opening` class, then call `goToPage('menu')` after the transition duration (`setTimeout(…,500)`), guarded by a `prefers-reduced-motion` check that skips straight to `goToPage('menu')`.

- [ ] **Step 4: Manual verification**

Click the seal with motion enabled: expect a brief scale/fade before `#menu` appears. With OS/browser reduced-motion simulated (`resize_window` colorScheme doesn't cover this — instead temporarily set `@media(prefers-reduced-motion:reduce)` in devtools or trust the existing project-wide reduced-motion block, which must list `.cover-seal` alongside its other transition-cancelling selectors): expect an instant switch.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Build click-to-open cover page"
```

---

### Task 4: Menu (hub) page

**Files:**
- Modify: `index.html` (`#menu` section content + styles)

**Interfaces:**
- Consumes: `.tex-paper` (Task 1), `goToPage('details')` (Task 2), the existing venue Google Maps URL (reuse the literal URL already in the current `#venue-map-link`/`#floating-map-link` hrefs — do not introduce a second copy of it; read it from the existing anchor at render time is unnecessary, just paste the same literal string).

- [ ] **Step 1: Build menu markup**

Inside `<section id="menu" class="page tex-paper">`: a monogram/plaque heading (couple initials in a circular CSS frame, same bevel technique as Task 3's seal), then three link-cards:
- "Butiran Majlis" — `<button onclick="goToPage('details')">`
- "Hubungi / RSVP" — `<a href="#details-contacts">` style anchor that also triggers `goToPage('details')` (set `onclick="goToPage('details')"` alongside the href, or simpler: `onclick="location.hash='details'; setTimeout(()=>document.getElementById('contacts').scrollIntoView(),50)"`)
- "Lokasi Majlis" — plain external `<a href="…">` to the same Google Maps URL used elsewhere in the file, `target="_blank" rel="noopener noreferrer"`.

- [ ] **Step 2: Style link-cards**

Reuse the existing `.map-cta` button styling as the base (already has hover/focus states) rather than inventing a new button style; adjust only color to the new palette.

- [ ] **Step 3: Manual verification**

From `#menu`, click each of the three cards: "Butiran Majlis" and "Hubungi / RSVP" both land on `#details` (the latter additionally scrolled to the contacts list); "Lokasi Majlis" opens Google Maps in a new tab.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Build menu hub page with links to details and maps"
```

---

### Task 5: Details page restyle + map fix

**Files:**
- Modify: `index.html` (everything now inside `#details`, plus the script's Leaflet setup)

**Interfaces:**
- Consumes: `applyRoute()` (Task 2) — extended here to call map invalidation.
- Produces: nothing new for later tasks.

- [ ] **Step 1: Re-skin each existing sub-section's background/texture**

`.stationery`/`.details`/`.venue`/`.contacts`/`.closing` (the existing section classes, unchanged names) each get one of: `.tex-velvet` (details hero — matches the reference's curtain), `.tex-paper` (invitation/venue/contacts), keeping all existing layout/grid/flex properties untouched — only background and the Task-1-repointed color variables change.

- [ ] **Step 2: Rebuild the countdown frame as an oval**

Wrap the existing `#countdown` block in a container styled with the same oval-bevel technique as Tasks 3-4 (reuse a shared CSS class, e.g. `.oval-frame`, defined once and applied in all three tasks — if not already factored out, factor it out now into one shared rule).

- [ ] **Step 3: Fix Leaflet sizing for the hidden-until-routed map**

In the script's `applyRoute` (Task 2's function), add: when `valid === 'details'` and `window.L` and the map instance exists, call `map.invalidateSize()`. Keep the existing `IntersectionObserver`-based `invalidateSize()` call too (harmless no-op if already sized) for the case where `#details` loads as the initial deep-linked route.

- [ ] **Step 4: Add new line-art contact icons**

Add two new inline `<symbol>` defs beside the existing `#leaf-sprig` (same `viewBox`/stroke conventions): `#icon-candlestick`, `#icon-bouquet`. Use them as small accents above each `.contact-list li` (purely decorative, `aria-hidden="true"`, do not replace the existing `lucide` phone icons already on the contact links).

- [ ] **Step 5: Manual verification — map after route**

Load `index.html` with no hash (cover shown). Click through to `#menu` then `#details`. Expected: the Leaflet map tiles render filling `#venue-map` immediately, not blank/cropped.

- [ ] **Step 6: Manual verification — deep link to details**

Load `index.html#details` directly. Expected: map still renders correctly (covers Review Focus item 4).

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Restyle details page, fix map sizing across routed visibility"
```

---

### Task 6: Cross-page QA pass

**Files:**
- Modify: `index.html` (fixes arising from this pass only; no new features)

**Interfaces:**
- Consumes: all prior tasks' output.

- [ ] **Step 1: Console error check**

Open each route (`#cover`, `#menu`, `#details`) in the browser pane; check `read_console_messages` for errors on each. Expected: none.

- [ ] **Step 2: Mobile viewport check**

Use `resize_window` to 375×812 and 320×568 on each route. Expected: no horizontal scroll, no clipped text, oval frames shrink via existing `clamp()`-based sizing patterns already used in the file (follow that convention for any new frame sizes rather than fixed pixels).

- [ ] **Step 3: Reduced-motion check**

Confirm the existing `@media(prefers-reduced-motion:reduce)` block (already present in the file) now also lists `.cover-seal` and any other new transition-bearing selectors added in Tasks 3-5.

- [ ] **Step 4: Full click-through**

cover → menu → each of the three link-cards → (from details) browser back button → confirm it returns correctly per route.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Fix cross-page QA issues from manual pass"
```

(If Step 1-4 find nothing to fix, skip this commit — no empty commits.)

---

## Self-Review Notes

- **Spec coverage:** cover/menu/details routing (Task 2-5), palette/texture (Task 1), frame/border motifs via CSS/SVG not bitmaps (Tasks 3-5), typography reuse — no change needed since existing fonts already match (no task required), countdown/map/contacts preserved (Task 5), non-goals (no RSVP backend, no asset copying) — nothing in the plan violates either.
- **Review Focus:** all five items each have an owning task and explicit verification step (deep-link default in Task 2 Step 5, reduced-motion in Task 3 Step 4 and Task 6 Step 3, keyboard/inert in Task 2 Step 6, map invalidate in Task 5 Step 3/5/6, mobile widths in Task 6 Step 2).
- **Type/name consistency:** `goToPage(name)` used identically in Tasks 3-5; `.tex-silk`/`.tex-paper`/`.tex-velvet` names fixed in Task 1 and reused verbatim; `applyRoute()` defined once in Task 2, extended (not redefined) in Task 5.
