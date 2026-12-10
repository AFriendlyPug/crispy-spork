# Tarot Table 3D Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the flat tarot spread on `index.html` into a three.js reading table (table layout at 720px and wider, swipeable phone layout below), keeping the flat spread as fallback.

**Architecture:** Progressive enhancement. The page loads as today's flat spread. `scene.js` (ES module) checks capability, dynamically imports three.js, builds the scene, and only after the first frame adds `has-3d` to `<html>`. Card open state stays owned by `script.js`; the scene drives it by clicking the flat buttons and reacts to it with a `MutationObserver`.

**Tech Stack:** HTML, CSS, vanilla JS. three.js `0.170.0` from `https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js` via an import map. Checks run in headless Chrome against a tiny Node static server (ES modules do not load over `file://`).

**Spec:** `docs/superpowers/specs/2026-12-10-tarot-table-3d-design.md` (builds on `docs/superpowers/specs/2026-12-10-tarot-homepage-design.md`)

## Global Constraints

- No build step, no `package.json`, no downloaded models or textures. Only three.js from the CDN.
- Page copy in British English. No em or en dashes in copy, comments or docs.
- Lato only; colours and card data as in the flat spec.
- Fallback to flat spread when: `prefers-reduced-motion: reduce`, no WebGL2, three.js import fails, or any error while building. Fallback users must not download three.js (check before `import()`).
- `has-3d` is added only after the first frame has rendered.
- Layout: `table` at viewport width 720px and wider, `phone` below. Switching across 720px closes any open card and does not rebuild the scene.
- Copy: table hint "Click a card to turn it over"; phone hint "Swipe to see the others, tap a card to turn it over"; flat hint unchanged "Tap a card to turn it over".
- Only the candle moves once the deal has finished. Clicks during the deal are ignored.
- Pixel ratio capped at 2. Render loop paused when `document.hidden` or the canvas is out of view.
- Vertical swipes on the canvas scroll the page (`touch-action: pan-y`).

## Review Focus

- Slow or failed CDN: the flat spread must stay usable the whole time, with no layout jump until `has-3d` lands.
- `has-3d` CSS: `.tarot` and `.tarot-inner` carry `rotate`, `translate`, `perspective` and `transform` from the flat version. Any of these on an ancestor turns `position: fixed` into "fixed to that ancestor", so the details panel lands in the wrong place unless they are all reset under `has-3d`. The flat deal-in `animation` must also be off.
- Visually hiding the flat fronts must not hide the open `.tarot-back` (do not clip a shared ancestor).
- Resize while a card is open, including crossing 720px.
- Rapid repeated clicks or taps on a card while it is mid-turn.

---

## File structure

- `index.html`: add canvas, import map, module script, phone dots, per-mode hint spans.
- `style.css`: add `has-3d` and `data-layout` rules.
- `script.js`: add Esc to close; otherwise unchanged.
- Create `scene.js`: capability check, boot, scene graph, deal, picking, open/close, phone swipe, layout switch, render loop.
- Create `card-textures.js`: 2D canvas drawing for card faces, card back and cloth.
- Create `.superpowers/checks/serve.mjs`, `.superpowers/checks/harness.html`, `.superpowers/checks/run.sh`: local check tooling. Add `.superpowers/` to `.gitignore` (the Pages workflow deploys the whole repo).

## Shared DOM contract

Every task reads and writes only these:

- `<html class="has-3d" data-layout="table|phone">`: set by `scene.js`.
- `<canvas id="table" aria-hidden="true" data-dealt="true">`: `data-dealt` set when the deal finishes.
- `.tarot`, `.tarot-front`, `.tarot-back`, `.tarot-flip`, `.is-flipped`, `aria-pressed`, `inert`: from the flat build, owned by `script.js`.
- `.tarot` CSS vars `--panel-x`, `--panel-y`, `--panel-w`, `--panel-h` (px): the open card's projected screen rectangle, set by `scene.js`.
- `.tarot.is-focused`: set by `scene.js` while that card's front button has focus (drives the 3D glow only).
- `<div class="deck-dots">` with three `<button aria-label="Show Azalea">` etc.; the centred one has `aria-current="true"`.
- `.spread-hint` contains `<span class="hint-flat">`, `<span class="hint-table">`, `<span class="hint-phone">`; CSS shows one.

---

### Task 1: Check tooling, boot and fallback

**Files:**
- Create: `.superpowers/checks/serve.mjs`, `.superpowers/checks/harness.html`, `.superpowers/checks/run.sh`
- Modify: `.gitignore`, `index.html`, `style.css`
- Create: `scene.js`

**Interfaces:**
- Produces: `node .superpowers/checks/serve.mjs` serves the repo root on `http://localhost:8123`.
- Produces: `harness.html?case=<name>&w=<px>&h=<px>` loads `/index.html` in a same-origin iframe of that size, runs the named case, writes `PASS <case>` or `FAIL <case>: <reason>` into `<pre id="result">`.
- Produces: `bash .superpowers/checks/run.sh <case> [w] [h] [extra chrome flags...]` starts the server if needed, runs Chrome headless with `--dump-dom --virtual-time-budget=8000`, prints the `#result` line, exits non-zero on FAIL.
- Produces: `scene.js` default behaviour on import, no exports.

- [ ] **Step 1: Write the check tooling and the boot cases**

Cases in `harness.html`:
- `boot`: after load, `html.classList.contains('has-3d')` and `html.dataset.layout === 'table'` (w=1280).
- `boot-phone`: same, `data-layout === 'phone'` (w=360).
- `fallback`: `has-3d` absent and the first `.tarot-front` has a non-zero bounding box. Used with chrome flags below.
- `no-three`: same assertions as `fallback`; the harness rewrites the iframe's import map URL to a 404 before load (serve `index.html?no-three` and have `serve.mjs` substitute the three.js URL with `/missing.js` when that query is present).

- [ ] **Step 2: Run to verify they fail**

Run: `bash .superpowers/checks/run.sh boot`
Expected: `FAIL boot: has-3d missing`

- [ ] **Step 3: Implement boot**

`index.html`: add `<canvas id="table" aria-hidden="true">` before `.spread`; the import map; `<script type="module" src="scene.js">`; hint spans; `.deck-dots` (hidden by default).
`scene.js`: bail out (leave flat) on reduced motion or no `webgl2`; otherwise `await import('three')` inside `try`; build renderer with `setPixelRatio(Math.min(devicePixelRatio, 2))`, scene, camera, an empty table plane; render one frame; then set `has-3d` and `data-layout`. Any throw: remove the canvas, leave flat.
`style.css`: canvas hidden unless `has-3d`; under `has-3d` canvas `height: 70vh; min-height: 480px; width: 100%; touch-action: pan-y`; flat fronts visually hidden but focusable; reset `rotate`, `translate`, `perspective`, `transform`, `animation` on `.tarot` and `.tarot-inner`; hint span visibility per mode.

- [ ] **Step 4: Run all Task 1 cases**

Run:
```bash
bash .superpowers/checks/run.sh boot 1280 900
bash .superpowers/checks/run.sh boot-phone 360 800
bash .superpowers/checks/run.sh fallback 1280 900 --force-prefers-reduced-motion
bash .superpowers/checks/run.sh fallback 1280 900 --disable-webgl --disable-3d-apis
bash .superpowers/checks/run.sh no-three 1280 900
```
Expected: five `PASS` lines.

- [ ] **Step 5: Commit** `feat: boot 3D table with flat fallback`

### Task 2: Card, back and cloth textures

**Files:**
- Create: `card-textures.js`
- Modify: `.superpowers/checks/harness.html`

**Interfaces:**
- Produces:
  - `drawCardFace({ numeral: string, name: string, ink: string, glow: string, image: HTMLImageElement }, width: number) -> HTMLCanvasElement` (height = round(width * 12 / 7))
  - `drawCardBack(width: number) -> HTMLCanvasElement` (same ratio; moon and sun motif, violet `#4e3668` and gold)
  - `drawCloth(size: number) -> HTMLCanvasElement` (square, `#1f1830` base with faint weave, tileable)
- Callers must `await document.fonts.load('900 1em Lato')` before `drawCardFace`.

- [ ] **Step 1: Write case `textures`**: imports the module, draws one face per `.tarot` (data from DOM: numeral text, name text, `--ink`, `--glow`, img), one back, one cloth; asserts face/back height equals `round(w*12/7)`, cloth is square, and each canvas has at least 1000 non-transparent pixels in its centre region. Appends the canvases to the harness page for the screenshot.
- [ ] **Step 2: Run** `bash .superpowers/checks/run.sh textures`. Expected: `FAIL textures: module not found`.
- [ ] **Step 3: Implement** the three functions. Face matches the flat card front: stock `#fcfbf6`, inner rule, numeral, arched window (`50% 50% 6px 6px / 24% 24% 6px 6px` equivalent) with radial `glow` to `ink` gradient and the art cover-fitted top-aligned, uppercase tracked name.
- [ ] **Step 4: Run** the case. Expected: `PASS textures`. Then screenshot `harness.html?case=textures` with Chrome `--screenshot` and compare by eye with the flat cards: art sharp, crop matches, text legible.
- [ ] **Step 5: Commit** `feat: draw tarot card textures on canvas`

### Task 3: Table scene and deal

**Files:**
- Modify: `scene.js`, `.superpowers/checks/harness.html`

**Interfaces:**
- Consumes: Task 2 functions; Task 1 boot.
- Produces: `canvas.dataset.dealt = 'true'` when the deal ends.

- [ ] **Step 1: Write cases** `dealt` (after load, `canvas.dataset.dealt === 'true'`), `dpr-cap` (`canvas.width <= canvas.clientWidth * 2`), `ignore-during-deal` (click canvas centre immediately on `has-3d`; after load no `.tarot.is-flipped`).
- [ ] **Step 2: Run** them. Expected: `dealt` FAIL, `dpr-cap` PASS, `ignore-during-deal` PASS (no click handling yet; it must stay passing after Task 4).
- [ ] **Step 3: Implement** cloth plane, dim violet ambient, candle (wax cylinder `#fcfbf6`, additive flame sprite, warm point light about `#ffb46b` with soft shadows, flicker within about 10%), deck of about 20 thin boxes with the back texture, three cards with face and back textures, camera at about 35° for `table`. Deal: cards leave the deck about 0.25s apart, arc, turn face up in flight, land at -4°, 0°, 4° with a small settle, about 2s total. Pointer drift a few degrees, eased, only on `(hover: hover)`. Render loop pauses on `visibilitychange` hidden and via `IntersectionObserver` on the canvas.
- [ ] **Step 4: Run** all three cases. Expected: three `PASS`. Screenshot at 1280x900 and compare with the spec sketch: candle left, deck right, three fanned cards, warm falloff.
- [ ] **Step 5: Commit** `feat: deal tarot cards on the 3D table`

### Task 4: Open, close and keyboard

**Files:**
- Modify: `scene.js`, `script.js`, `style.css`, `.superpowers/checks/harness.html`

**Interfaces:**
- Consumes: shared DOM contract; `script.js` flip behaviour (click `.tarot-front` to open, `.tarot-back .tarot-flip` to close).
- Produces: `--panel-x/y/w/h` on the open `.tarot`; `.tarot.is-focused`.

- [ ] **Step 1: Write cases**
  - `open-click`: after deal, click canvas centre; the second `.tarot` has `is-flipped`; its `.tarot-back` rect is visible, inside the canvas rect, and its aspect ratio is 7:12 within 5%.
  - `close-esc`: open as above, dispatch `keydown` Escape on the document; no `.is-flipped`; `document.activeElement` is the second `.tarot-front`.
  - `close-outside`: open, click canvas at 10% from the left and top; no `.is-flipped`.
  - `keyboard`: focus the first `.tarot-front`; it has `is-focused`; press Enter (call `.click()`); first `.tarot` is `is-flipped`.
  - `one-open`: open first via its front button, then click the third front; only the third is `is-flipped`.
  - `resize-open`: open, set iframe width to 1000; panel rect still inside canvas.
- [ ] **Step 2: Run** them. Expected: all FAIL except `keyboard` may partly pass; note which.
- [ ] **Step 3: Implement**
  - `script.js`: Escape closes any open card (flat and 3D) by clicking its "Turn back".
  - `scene.js`: raycast on `pointerup` with under 6px movement; hit card: click its `.tarot-front` (close another open card first); miss while open: click the open card's "Turn back". `MutationObserver` on `.tarot` class changes animates rise, turn and centre, or return. While open, project the card corners each frame and write `--panel-*`. Hover lift, `cursor: pointer`. `focusin`/`focusout` on fronts toggle `is-focused` and the matching card's glow and lift. Ignore input until `data-dealt`.
  - `style.css`: under `has-3d`, `.tarot.is-flipped .tarot-back` is `position: fixed` at the `--panel-*` rectangle; other cards' backs stay hidden.
- [ ] **Step 4: Run** all Task 3 and Task 4 cases. Expected: all `PASS`.
- [ ] **Step 5: Commit** `feat: pick up and turn over cards on the 3D table`

### Task 5: Phone layout and swipe

**Files:**
- Modify: `scene.js`, `style.css`, `.superpowers/checks/harness.html`

**Interfaces:**
- Consumes: everything above.
- Produces: `.deck-dots` buttons with `aria-current` on the centred card.

- [ ] **Step 1: Write cases** (all at w=360, h=800)
  - `phone-dots`: `.deck-dots` visible, first dot `aria-current="true"`, `.hint-phone` visible.
  - `phone-swipe`: synthetic pointerdown/move/up on the canvas, 150px leftwards over 200ms; second dot is current.
  - `phone-flick`: 40px leftwards over 60ms; second dot is current.
  - `phone-edge`: from the first card, swipe right 150px; first dot still current.
  - `phone-vertical`: 150px upwards drag; first dot still current.
  - `phone-tap-side`: tap at 92% of canvas width, mid height; second dot current, nothing `is-flipped`.
  - `phone-tap-centre`: tap canvas centre; first `.tarot` is `is-flipped`.
  - `phone-dot`: click third dot; third dot current.
  - `switch-layout`: open a card, resize iframe from 360 to 1000; `data-layout === 'table'`, nothing `is-flipped`.
- [ ] **Step 2: Run** them. Expected: FAIL.
- [ ] **Step 3: Implement** phone camera (closer, steeper, one card fills most of the width), cards in a row with neighbours dimmed, drag tracking on horizontal pointer moves only, ease to nearest, flick threshold, edge resistance, side tap slides, centre tap opens, dots, layout switch on `resize` across 720px (close open card, retarget camera and card positions, keep the scene). No drift or hover on phone. Smaller shadow map on phone.
- [ ] **Step 4: Run** every case from Tasks 1 to 5. Expected: all `PASS`. Screenshot at 360x800 and compare with the spec's phone sketch.
- [ ] **Step 5: Commit** `feat: swipeable phone layout for the 3D table`
