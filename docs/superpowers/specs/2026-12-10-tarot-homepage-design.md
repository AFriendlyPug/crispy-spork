# Tarot spread homepage: design

## Intent

The current `index.html` is a plain frosted card with one text button. Tama wants it to be more interesting. The character cards already use tarot arcana (Phoenix XIX, Temperence XIV), so the homepage becomes a tarot reading table that shows off the characters and their art.

## Goals

- Show all three characters (Azalea, Phoenix, Temperence) with their full-body art.
- Each card carries its character's own colours, taken from their existing character card templates.
- Tap or click a card to flip it and see details plus a Toyhou.se link.
- Keep the intro text, the live age / timezone line, and the Toyhou.se profile link.

## Non-goals

- No change to the character template pages, `embed.html`, or the deploy workflow.
- No build step or framework. Plain HTML, CSS, JS like today.

## Anti-goals

- Art cropped so badly the characters are unrecognisable.
- Flip that only works on hover (unusable on phones).
- Animation that never stops or ignores reduced-motion settings.

## Approaches

1. **Tarot spread (picked).** Three tall cards on a table, flip for details. Builds on the existing arcana theme.
2. Character spotlight: one character full screen at a time. Rejected: hides the others.
3. Restyle the current card. Rejected: too close to what exists.

## Design

**Colour**
- Table: deep violet `#1f1830`, soft lighter pool behind the cards `#3a2d52`.
- Card stock: `#fcfbf6` (already used across all character cards).
- Page text: pale lilac `#ebdae4`.
- Azalea: `#4e3668` / `#a56eb5`. Phoenix: `#75332e` / `#f0c890`. Temperence: `#353336` / `#c6c4c6`.

**Type** (Google Fonts)
- Lato throughout (Tama's choice, already used on the site). Personality comes from weight and size: 900 for the name and numerals, 300 for body, 400 italic for credits.

**Layout**
```
             Tama
          25 | GMT
   Hi, surprised you found this…

  ┌──────┐   ┌──────┐   ┌──────┐
  │XVIII │   │ XIX  │   │ XIV  │
  │ art  │   │ art  │   │ art  │
  │Azalea│   │Phoenx│   │Tempr.│
  └──────┘   └──────┘   └──────┘
        Tap a card to turn it

           Toyhou.se
```
- Header centred. Cards in a row, fanned slightly (about -4°, 0°, 4°). Wrap to a single column on phones.
- Card front: arcana numeral top, art (transparent PNG, top-aligned, cover) on the character's colour, name band bottom.
- Card back: name, arcana, species, pronouns, birthday, artist link, "View on Toyhou.se" link.
- Each card is a `<button>` with `aria-pressed`; keyboard focus visible.

**Motion**
- One load moment: cards dealt in, staggered. Disabled under `prefers-reduced-motion`.
- Flip on click / tap / Enter. No idle animation; drop the drifting mesh background.

**Data** (from the repo's character templates and `embed.html`)
- Azalea: XVIII · Luna Velata (The Moon: masks, deep water). Species not given, so no species row. June 3rd. She/Her. Art by SirinArt95. `toyhou.se/24493539.azalea`.
- Phoenix: XIX · Ignis Eternal. Phoenix. February 11th. She/Her. Art by SirinArt95. `toyhou.se/38583178.phoenix`.
- Temperence: XIV · Im-Equilibra. Angel. May 24th. She/Her. Art by SirinArt95. `toyhou.se/39972696.angel`.

## Left to the builder

- Exact card size and crop per artwork.
- `script.js` keeps filling `#meta-line`; flip logic is added to it.
- The avatar image leaves the header; the "Art by Sirinart95" credit moves onto the card backs.
