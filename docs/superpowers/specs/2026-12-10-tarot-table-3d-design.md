# Tarot table 3D homepage: design

Builds on `2026-12-10-tarot-homepage-design.md` (the flat spread). Colours, type, card data and copy rules from that spec still apply unless this one overrides them. Two overrides: the angel (XIV, files under `images/temperence/`) is now named Lyra, and the phoenix (XIX, files under `images/phoenix/`) is now named Seraphine. Her species stays Phoenix.

## Intent

Tama wants the homepage to be a full 3D scene: a tarot reading table where the three character cards are dealt and can be picked up and turned over. The flat spread already built stays inside the page as the fallback, so nobody ever gets a blank or broken page.

## Goals

- A 3D reading table that replaces the flat spread on `index.html` for capable browsers, desktop and phone.
- On phones, the same table with the cards swiped through one at a time.
- Cards dealt from a deck on load, then picked up and turned over to show each character's details.
- The details stay real HTML: selectable text, working links, readable by screen readers.
- Everyone else (no WebGL, reduced motion, script or CDN failure) gets the flat spread exactly as it works today.

## Non-goals

- No build step, bundler or package.json. Static files served by GitHub Pages as now.
- No sound.
- No downloaded 3D models or textures. Everything in the scene is built in code.
- No changes to the character template pages or `embed.html`.

## Anti-goals

- A blank, frozen or half-loaded scene for any visitor.
- Links or details that only exist inside a texture and so cannot be clicked or read aloud.
- Art that looks blurry or worse cropped than on the flat cards.
- Constant motion beyond the candle flicker once the deal has finished.
- A page that turns a laptop fan on.

## Approaches

1. **Reading table (picked).** Camera looks down onto a cloth table lit by a candle; cards dealt from a deck; click lifts a card to the camera and turns it over.
2. Floating ring of cards in a starry sky. Rejected: loses the reading table story the site already tells.

Candle options considered: code-built stylised candle (picked), a free CC0 model, or light only with no visible candle.

Placement options considered: replace the flat spread on `index.html` with the flat version kept as fallback (picked), or a separate `table.html`.

Phone options considered: flat spread on phones, or the 3D table with swipeable cards (picked by Tama).

## Design

### Page structure

```
            Tama
          25 | GMT
   Hi, surprised you found this…
 ┌──────────────────────────────────┐
 │  ▯ candle             ▣ deck     │  canvas, about 70vh,
 │  ☼                               │  min 480px tall
 │      ┌───┐   ┌───┐   ┌───┐       │
 │      │   │   │   │   │   │       │
 │      └───┘   └───┘   └───┘       │
 └──────────────────────────────────┘
     Click a card to turn it over
          Toyhou.se
```

- Header, hint and Toyhou.se link stay as HTML, unchanged from the flat version.
- The 3D view is a `<canvas>` with `aria-hidden="true"` placed where the spread was.
- The flat `.spread` markup stays in the page. It is the fallback and the keyboard and screen reader layer (see Accessibility).
- In the 3D table layout the hint reads "Click a card to turn it over". The phone layout has its own hint (see Phone layout).

### Progressive enhancement

The page loads as the flat spread. The 3D scene only takes over once it has fully built and rendered its first frame; then a `has-3d` class goes on `<html>` and CSS swaps the views. If any of these are true, the scene never starts and the flat spread stays:

- `prefers-reduced-motion: reduce`
- WebGL unavailable or context creation fails
- three.js fails to load from the CDN, or any error is thrown while building the scene

The scene has two layouts, picked by viewport width: the **table layout** at 720px and wider, and the **phone layout** below 720px (see Phone layout). Resizing across 720px switches layout in place without rebuilding the scene; an open card closes first.

### Scene

- **Library:** three.js, a pinned version loaded as an ES module from jsDelivr via an import map. No other libraries.
- **Camera:** perspective, looking down at the table at about 35° from horizontal. Follows the pointer by a few degrees (eased) for a sense of depth.
- **Table:** a plane with a dark violet cloth texture (`#1f1830` base, faint woven noise drawn on a 2D canvas). Light falls off into darkness towards the edges.
- **Candle (stylised, code-built):** off to the left of the spread. A short wax cylinder in card stock off-white `#fcfbf6`, a flame sprite with a soft additive glow, and a warm point light (around `#ffb46b`) that casts soft shadows. Flame scale and light intensity flicker gently (within about 10%).
- **Deck:** a stack of around 20 thin boxes on the right, top showing the shared card back.
- **Cards:** thin boxes at the same 7:12 ratio as the flat cards.
  - Face texture drawn at runtime on a 2D canvas from the real assets: card stock, inner rule, numeral, arched art window with the character's gradient and full-body PNG, name. Same look as the flat card front. Draw only after Lato has loaded.
  - Shared back texture: a moon and sun motif in violet and gold on `#4e3668`, also drawn on a 2D canvas.
- **Lighting:** dim violet ambient light plus the candle. No other lights.

### Load sequence

- Deck is in place at first frame.
- Cards leave the deck one at a time (about 0.25s apart), arc through the air, turn face up in flight, and land in a slight fan (about -4°, 0°, 4°, matching the flat version) with a small settle.
- Whole deal takes about 2 seconds. After that only the candle moves.

### Interaction

- **Hover:** the card under the pointer lifts slightly and tilts towards the camera. Cursor becomes a pointer.
- **Click or tap a card:** it rises towards the camera, turns over, and settles facing the viewer in the centre. Other cards dim. The card's details appear as an HTML panel laid exactly over the card's on-screen rectangle (projected from the 3D card's corners), using the card's existing `.tarot-back` markup and styling.
- **Close:** click outside the card, press Esc, or press "Turn back". The card turns back and returns to its spot; focus returns to that card's button.
- Only one card open at a time. Clicking another card while one is open closes the first, then opens the second.
- Clicks during the deal are ignored. (My call: avoids cards being yanked mid-flight.)
- The details panel follows the card if the window is resized while it is open.
- On touch screens 720px and wider (tablets), there is no pointer drift and no hover lift; a tap opens the card. (My call.)
### Phone layout (below 720px)

```
 ┌────────────────────┐
 │ ☼          ▣      │  candle glow and deck at
 │┌─┐  ┌──────┐  ┌─┐ │  the top corners, partly
 ││ │  │      │  │ │ │  off-screen
 ││ │  │ XIX  │  │ │ │
 │└─┘  │      │  └─┘ │  neighbours peek in from
 │     └──────┘      │  the sides, dimmed
 └────────────────────┘
        ● ○ ○
 Swipe to see the others,
   tap a card to turn it over
```

- Same scene, cloth, candle, deck and deal. The camera sits closer and looks down more steeply so one card fills most of the width.
- After the deal the cards lie in a row on the table, one centred, the neighbours partly visible at the edges and dimmed.
- **Swipe left or right** on the canvas: the row slides across the cloth with the finger, then eases to the nearest card. A fast flick moves one card. The row stops at the first and last card with a small resistance, no wrap-around.
- **Tap the centred card** to open it (same rise, turn and HTML details panel as the table layout). Tapping a side card slides it to the centre instead of opening it.
- Three HTML dots under the canvas show which card is centred. They are buttons; tapping one slides to that card.
- Vertical swipes still scroll the page (`touch-action: pan-y` on the canvas; only horizontal drags move the cards).
- Hint text on phones: "Swipe to see the others, tap a card to turn it over".
- No pointer drift, no hover.
- Shadows and texture sizes may be reduced on phones to keep the frame rate smooth.

### Shared state

- Open state is shared with the flat version: opening a card in 3D sets the same `is-flipped`, `aria-pressed` and `inert` state that `script.js` sets for the flat flip, so there is one source of truth for which card is open. (My call.)

### Accessibility

- In 3D mode the flat cards' front buttons stay in the page, visually hidden but focusable.
- Focusing one highlights the matching 3D card (same lift as hover plus a visible glow); Enter or Space opens it, exactly like a click.
- The open card's details panel is the existing `.tarot-back` markup, so focus handling and `inert` work as in the flat version.

### Performance

- Pixel ratio capped at 2.
- Render loop pauses when the tab is hidden or the canvas is scrolled out of view.
- Card face textures sized to stay sharp when a card is centred on screen, no larger.
- Target: smooth on a mid-range laptop's integrated graphics; added download about 200 KB gzipped (three.js) on top of the existing art.

### Files

- `index.html`: add the canvas, import map and module script tag. Flat markup unchanged.
- `style.css`: add `has-3d` rules (hide flat spread visually, show canvas, position details panel).
- `script.js`: unchanged except it must keep working in both modes.
- New `scene.js` (ES module): scene, camera, lights, animation, picking, mode switching.
- New `card-textures.js` (ES module): canvas drawing for card faces, card back and cloth.

## Left to the builder

- Exact world units, camera position, card spacing and animation curves.
- Texture resolutions within the performance rule above.
- How the flicker is computed.
- The detailed shape of the moon and sun motif, within the palette.
