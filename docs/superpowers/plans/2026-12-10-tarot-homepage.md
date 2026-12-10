# Tarot Spread Homepage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single frosted card on `index.html` with a tarot-spread page of three flippable character cards.

**Architecture:** Static page, no build. `index.html` holds markup, `style.css` holds all styling, `script.js` fills the age/timezone line and toggles card flips.

**Tech Stack:** HTML, CSS, vanilla JS (ES5 style, matching `script.js`), Lato from Google Fonts. GitHub Pages deploy via `.github/workflows/static.yml` (unchanged).

**Spec:** `docs/superpowers/specs/2026-12-10-tarot-homepage-design.md`

## Global Constraints

- Font: Lato only. 900 for name and numerals, 300 for body, 400 italic for credits.
- Colours: table `#1f1830`, pool `#3a2d52`, card stock `#fcfbf6`, page text `#ebdae4`.
- Azalea `#4e3668` / `#a56eb5`; Phoenix `#75332e` / `#f0c890`; Temperence `#353336` / `#c6c4c6`.
- Arcana: Azalea `XVIII · Luna Velata`, Phoenix `XIX · Ignis Eternal`, Temperence `XIV · Im-Equilibra`.
- Links: `https://toyhou.se/24493539.azalea`, `https://toyhou.se/38583178.phoenix`, `https://toyhou.se/39972696.angel`, profile `https://toyhou.se/TamaCat`, artist `https://www.deviantart.com/sirinart95`.
- Art: `images/azalea/fullbody.png`, `images/phoenix/fullbody.png`, `images/temperence/fullbody.png`.
- Keep `#meta-line` and the existing age/BST logic in `script.js` untouched.
- Keep the commented-out Twitch link.
- Page copy in British English. No em or en dashes anywhere in copy.
- No idle animation. Deal-in animation only, disabled under `prefers-reduced-motion: reduce`.

## Review Focus

- Phone width (360px): cards stack in one column, no horizontal page scroll.
- Keyboard: Tab reaches each card, Enter/Space flips it, focus ring visible on both faces.
- Links on the card back must work without flipping the card back first, and must not be focusable while the card shows its front.
- Reduced motion: cards appear in place, flip is instant.
- Art crop: each character's face is visible on the card front.

---

### Task 1: Markup and styles

**Files:**
- Modify: `index.html` (replace body content, swap font link to Lato weights 300/400/400i/900, bump `style.css?v=3`)
- Modify: `style.css` (rewrite)

**Interfaces:**
- Produces: each card is `<article class="tarot" style="--ink:…; --glow:…">` with two faces. `.tarot-front` is itself a `<button class="tarot-flip" aria-pressed="false">` (accessible name from its visible text). `.tarot-back` is a `<div>` with the details, links, and a second `<button class="tarot-flip">Turn back</button>`. Back face has `inert` while unflipped; front has `inert` while flipped. `.tarot.is-flipped` rotates the inner card 180°.
- Produces: `#meta-line` stays in the header.

- [ ] **Step 1:** Write header (`h1` "Tama", `p#meta-line`, intro copy fixed for typo "Surprised"), `<section class="spread">` with three cards in spec order Azalea, Phoenix, Temperence, hint line "Tap a card to turn it", Toyhou.se profile link with existing SVG.
- [ ] **Step 2:** Card front: numeral, `<img>` with `alt="<Name>, full-body art"`, `object-position` set per card so the face shows, name band. Card back: name, arcana title, rows for species (Phoenix, Angel; none for Azalea), pronouns She/Her, birthday (June 3rd, February 11th, May 24th), artist link, "View on Toyhou.se" link.
- [ ] **Step 3:** Style per Global Constraints. Fan cards at -4°, 0°, 4° above 720px; single column below. Deal-in keyframe staggered 0 / 120 / 240ms inside `@media (prefers-reduced-motion: no-preference)`.
- [ ] **Step 4: Verify.** Open `index.html` in a browser at 1280px and 360px. Expected: three cards visible, faces in crop, no horizontal scroll at 360px.
- [ ] **Step 5: Commit** `feat: tarot spread homepage layout`

### Task 2: Flip behaviour

**Files:**
- Modify: `script.js` (append a second IIFE; leave the existing one unchanged)

**Interfaces:**
- Consumes: `.tarot`, `.tarot-flip`, `.tarot-back`, `is-flipped`, `aria-pressed`, `inert` from Task 1.

- [ ] **Step 1:** On any `.tarot-flip` click: toggle `is-flipped` on the closest `.tarot`, set the front's `aria-pressed`, swap `inert` between the faces, then move focus to the now-visible face's `.tarot-flip`. Native button gives Enter/Space.
- [ ] **Step 2: Verify.** In browser: click flips, Tab reaches back-face links only when flipped, `#meta-line` shows e.g. `25 | GMT`. With OS reduced motion on, flip is instant.
- [ ] **Step 3: Commit** `feat: flip tarot cards on click`
