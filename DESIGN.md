---
name: רשימת קניות משפחתית
description: Hebrew RTL family shopping list built on the market chalk board's structure, worn in the exercise-book palette — white paper, navy ink, one red.
colors:
  slate: "#fbfaf6"
  slate-deep: "#eef0f3"
  slate-lift: "#ffffff"
  chalk: "#1b2a4a"
  chalk-2: "#3e4d6b"
  chalk-3: "#5b6782"
  amber: "#c0392b"
  amber-deep: "#a02d21"
  rule: "rgba(27, 42, 74, 0.22)"
  rule-soft: "rgba(27, 42, 74, 0.11)"
  err: "#a02d21"
typography:
  board-title:
    fontFamily: "Suez One, Alef, serif"
    fontSize: "1.8125rem"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.015em"
  product:
    fontFamily: "Suez One, Alef, serif"
    fontSize: "1.5625rem"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  aisle:
    fontFamily: "Suez One, Alef, serif"
    fontSize: "0.8125rem"
    fontWeight: 400
    letterSpacing: "0.02em"
  quantity:
    fontFamily: "Alef, 'Segoe UI', system-ui, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 400
    letterSpacing: "0.01em"
  body:
    fontFamily: "Alef, 'Segoe UI', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.4
  apparatus:
    fontFamily: "Alef, 'Segoe UI', system-ui, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "Alef, 'Segoe UI', system-ui, sans-serif"
    fontSize: "0.6875rem"
    fontWeight: 400
    lineHeight: 1.3
rounded:
  none: "0px"
spacing:
  pitch: "39px"
  gut: "20px"
components:
  ln:
    textColor: "{colors.chalk}"
    typography: "{typography.product}"
    rounded: "{rounded.none}"
    padding: "6px 0 5px"
    height: "{spacing.pitch}"
  ln-done:
    textColor: "{colors.chalk-3}"
  ln-quantity:
    textColor: "{colors.amber}"
    typography: "{typography.quantity}"
  cat-name:
    textColor: "{colors.amber}"
    typography: "{typography.aisle}"
  cat-count:
    textColor: "{colors.chalk-2}"
    typography: "{typography.apparatus}"
  composer:
    backgroundColor: "transparent"
    textColor: "{colors.chalk}"
    rounded: "{rounded.none}"
    padding: "9px 13px 9px 9px"
  add-btn:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.slate}"
    rounded: "{rounded.none}"
    width: "46px"
    height: "46px"
  add-btn-hover:
    backgroundColor: "{colors.amber-deep}"
  mic-btn:
    backgroundColor: "transparent"
    textColor: "{colors.chalk-2}"
    width: "46px"
    height: "46px"
  mic-btn-recording:
    textColor: "{colors.amber}"
  finish-btn:
    backgroundColor: "transparent"
    textColor: "{colors.chalk}"
    typography: "{typography.quantity}"
    rounded: "{rounded.none}"
    padding: "13px"
    width: "100%"
  qt:
    backgroundColor: "transparent"
    textColor: "{colors.chalk-3}"
    typography: "{typography.body}"
    padding: "7px 0"
  qt-in:
    textColor: "{colors.chalk}"
  prod:
    textColor: "{colors.chalk}"
    typography: "{typography.product}"
    rounded: "{rounded.none}"
    padding: "9px 0"
  sheet:
    backgroundColor: "{colors.slate-lift}"
    textColor: "{colors.chalk}"
    rounded: "{rounded.none}"
    padding: "22px 20px"
  btn:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.slate}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: "14px"
  btn-hover:
    backgroundColor: "{colors.amber-deep}"
  btn-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.chalk-2}"
    rounded: "{rounded.none}"
    padding: "14px"
  suggest-chip:
    backgroundColor: "transparent"
    textColor: "{colors.chalk-2}"
    typography: "{typography.apparatus}"
    rounded: "{rounded.none}"
    padding: "5px 10px"
  status:
    textColor: "{colors.chalk-2}"
    typography: "{typography.label}"
    padding: "4px 0"
  nav-badge:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.slate}"
    rounded: "{rounded.none}"
    height: "17px"
    padding: "0 4px"
---

# Design System: רשימת קניות משפחתית

## Palette change, 2026-12-14: the exercise book

**Read this first; it overrides every colour value quoted below.** The structure,
type, rules, dust layer, strokes, folding foot and wipe described in this file are
unchanged. The palette is not. Talia found the slate board too dark, which is the
named risk of the chalk direction (a dark ground under supermarket fluorescent
light) showing up in use. Three light palettes from the same structure were
rendered on one list and measured; Lior chose the exercise book.

- **Token names stayed, values changed.** `--slate` is now the paper ground
  `#fbfaf6`, `--slate-deep` the nav shelf `#eef0f3`, `--slate-lift` the sheet
  `#ffffff`. `--chalk` is navy ink `#1b2a4a`, `--chalk-2` `#3e4d6b`, `--chalk-3`
  `#5b6782`. `--amber` is the notebook red `#c0392b` and keeps the Amber Law
  unchanged in meaning: a quantity, something pressable, an aisle name, the strike.
- **Every alpha colour derives from `--ink`** (an RGB triplet, `27, 42, 74`):
  rules, dust, wipe flash, finish frame. No colour literal remains in the CSS.
- **Paper has no smears.** `--smear-1/2` are transparent; the dust layer carries
  only a navy fibre grain at 30%. The tooth and worn masks are alpha-only and
  unchanged.
- **Browser chrome follows the tokens.** `color-scheme: light`, theme-color
  `#eef0f3`, iOS status bar `default` (the old `black-translucent` would have put
  a white clock on white paper), and the manifest and icon read the live tokens.
- **Measured:** every visible text on the board, open foot, settings sheet and
  catalogue (270 nodes) passes 4.5:1, or 3:1 for 25px names and wiped lines. Ink on
  paper 13.6:1, quiet grey 5.4:1, red quantity 5.2:1.
- **The chalk board is kept dormant** as `:root[data-theme="chalk"]`, reachable
  with `?theme=chalk`, and was verified identical to the shipped chalk build.

## The shopping tab is its own surface (2026-12-21)

"אני בקניות" is the one screen allowed to leave the notebook's flat ruled page,
because it is read at arm's length from a moving cart. Lior chose this over
three quieter treatments (aisle bands, a yellow fridge note, a receipt strip).

- **Ground** `#eef0f4`, a cool grey, so white cards lift off it.
- **Progress card** at the top: the open count in Suez One at 3.6rem, then
  "X מתוך Y כבר בעגלה", then a rounded 10px bar in the red.
- **Aisle plaques:** each aisle in walking order is a rounded plaque in its own
  category hue (`hsl(h s 26%)` from CATS), with a white numbered disc, the
  aisle emoji and a count pill. They stick 8px below the header; a ground-coloured
  shadow above hides the cards scrolling behind.
- **Items** are white 16px-radius cards with a soft shadow, a 44px emoji tile
  tinted in the aisle hue, the name at 1.625rem, and the quantity as a red pill.
  A first tap rings the card in red and says "עוד נקישה".
- **The cart** is a card at the foot with the finish button.
- Every rule is scoped to `body.in-shop`, so the list and catalogue never change.

## Overview

**Creative North Star: "The Market Chalk Board"**

This is the slate board hung over a stall at Mahane Yehuda or the Carmel: a deep
green-black ground that owns the whole surface, warm chalk white as the only text
colour, market amber as the single other colour in the system, and divisions made
of nothing but ruled chalk lines and the dust of what was wiped. The board is one
continuous surface. It has no cards, no tiles, no rounded corners and no shadows,
because a board does not have any — every corner radius in the system is `0px`
and the stylesheet carries no `box-shadow` at all.

The world is held by material restraint rather than by ornament. Two Hebrew faces,
each at a single weight, carry everything: Suez One writes the things you read at
arm's length and Alef sets all the apparatus, because chalk has one weight. State
is drawn, never recoloured: a rule, an underline, a dot, a strikethrough. Depth is
a two-stop tonal step (`#22302b` board, `#1b2621` nav shelf, `#2a3932` sheet) and
a layer of chalk dust that lies over everything, writing included: fine grain plus
two broad radial smears of 3.8–5.2% chalk, drawn in code with no image and no
network request.

Two constraints outrank taste, and both were measured on the shipped file rather
than assumed. The board is read one-handed in a supermarket under fluorescent
light, so product names run at 25px and every text pair was measured against the
`#22302b` ground: product name 11.78:1, aisle name and quantity and quick-strip
item 7.50:1, day-and-count subtitle and aisle count 8.15:1, composer placeholder
5.30:1, and a wiped line's name, quantity and attribution all 5.30:1. And the app
is one file with zero runtime network requests, so both faces ship as embedded
base64 Hebrew subsets (~31KB together) and all twenty-one icons are hand-drawn
SVG symbols in an inline sprite on a 24 grid at 1.75 stroke.

What this world rejects is on the record, because both were built and both were
rejected with the same sentence: the pale ground with one accent, and the grid of
coloured tiles. Neither is a straw man — they are the two previous builds of this
same app.

**Key Characteristics:**
- Slate edge to edge; no chrome colour, no second background anywhere on the board
- Chalk white is the only text colour; its two dimmer stops mean smeared and dust
- Amber means a quantity, something pressable, or an aisle name — and nothing else
- Zero radii, zero shadows, one continuous surface divided only by ruled lines
- One font weight (400) in both faces, deliberately
- The 39px rule pitch is the layout grid; everything locks to a line

## Colors

A green-black slate, warm chalk in three stops of wear, and one amber that is
rationed by law.

### Primary
- **Market Amber** (#e8b93f): The one other colour in the system. It is the
  quantity beside a product name, the aisle name on its half-erased rule, the
  filled plus on the composer and the sheet's commit button, the open-item count
  on the nav, the caret, the selection, the focus ring, and the stroke that
  strikes a wiped line. Nothing else.
- **Amber Deep** (#c99a22): Pressed and hover state of filled amber controls only.

### Neutral
- **Slate** (#22302b): The board. Owns the full surface edge to edge, carries the
  two fixed chalk-dust radial smears, and is also the ink colour on filled amber.
- **Slate Deep** (#1b2621): The nav shelf, and the `theme-color` the OS paints.
  One step down, not a different material.
- **Slate Lift** (#2a3932): Bottom sheets only, over a `rgba(16,22,19,.72)` scrim.
- **Chalk** (#f2ede1): Fresh chalk. All live text: product names, the title, the
  input, the active quick-strip item, the progress fill.
- **Chalk Smeared** (#c3c9c0): Chalk rubbed but still legible — counts, status,
  sheet notes, ghost-button labels, the note dot.
- **Chalk Dust** (#9aa39b): What has already been wiped, and the quietest
  apparatus — placeholders, attribution, inactive quick-strip items, labels.
- **Rule** (rgba(242,237,225,0.20)): Every ruled chalk line and dashed box edge.
- **Rule Soft** (rgba(242,237,225,0.10)): The line each product row is written on.
- **Clay Red** (#e4705c): Failure and destruction only — sync error status, a
  sheet's error note, the delete link.

### Named Rules

**The Amber Law.** Amber may mean exactly three things — a quantity, something
pressable, and an aisle name — plus the strike on a wiped line, which is the
signature move. Nothing else on the board is ever amber. This law was broken once
and repaired: nine states were moved off amber to restore it, and the progress
fill is chalk white rather than amber for exactly that reason. The audit test is
one pass down the screen: every amber pixel must answer "how many", "you can
press this", "which aisle", or "this one is wiped".

**The Chalk Mark Rule.** Every other state is a chalk mark, never a colour
change: the active quick-strip item gets a 2px chalk underline, a catalogue line
already on the list gets a chalk `text-decoration: underline`, a line somebody
else changed gets a 6px chalk square in the margin, a note is a 6px smeared-chalk
square, the live tab gets a 2px chalk bar at the top of its button, and a wiped
line goes to dust grey with an amber strike. No state anywhere changes a
background colour.

## Typography

**Display Font:** Suez One (fallback Alef, serif) — a single-weight Hebrew display
face with slab-like, stencil-adjacent terminals; it is the crate-stencil voice of
the world and it writes only what has to be read while moving.

**Apparatus Font:** Alef (fallback "Segoe UI", system-ui, sans-serif) — a plain,
high-legibility Hebrew text face that sets every label, count, field and hint.

Both ship as self-hosted base64 woff2 Hebrew subsets, ~31KB together, at
`font-weight: 400` and `font-display: block`. There is no second weight in the
system and no synthetic bolding: chalk has one weight.

### Hierarchy
- **Board Title** (Suez One 400, 1.8125rem / 29px, line-height 1, -0.015em): The
  app name at the head of the board, and nothing else.
- **Product** (Suez One 400, 1.5625rem / 25px, line-height 1.1, -0.015em): Product
  names on the board, catalogue lines, sheet headings and empty-state headlines.
  This is the arm's-length size and it is the one size that may not shrink.
- **Aisle** (Suez One 400, 0.8125rem / 13px, +0.02em): Aisle names, small and
  tracked out, sitting in amber against the half-erased section rule.
- **Quantity** (Alef 400, 1.1875rem / 19px, +0.01em, tabular numerals): The amber
  quantity beside a name; also the composer field, the search field and the
  finish control's label.
- **Body** (Alef 400, 1rem / 16px, line-height 1.4): Quick-strip items, sheet
  inputs, reorder rows.
- **Apparatus** (Alef 400, 0.8125rem / 13px): The day-and-count subtitle, aisle
  counts, sheet notes, suggestion chips.
- **Label** (Alef 400, 0.6875rem / 11px, line-height 1.3): Status, attribution,
  field labels, the composer hint, tab names.

All numerals in counts, quantities and badges run `font-variant-numeric:
tabular-nums`, so a changing count never shifts the marks beside it.

## Layout

The document is a five-row `grid` on `100dvh` with `overflow: hidden`, and only
the board itself scrolls: header, finish shelf, composer and nav are fixed rows.
RTL is set on `<html>`, and every directional value is logical (`inset-inline`,
`margin-inline-start`, `padding-inline`) — there are no left/right physical
offsets in the layout.

**The Pitch Rule.** The chalk rule pitch is the real grid: `--pitch: 39px` is the
minimum height of a product line, and every row on the board locks to a line
rather than to a box. Vertical steps elsewhere are deliberately odd-numbered
(5, 6, 7, 9, 11, 13, 17, 22, 26px) so nothing reads as a mechanical 8pt rhythm —
the board was ruled by hand.

The horizontal gutter is a single token, `--gut: 20px`, applied to the header,
board, composer, finish shelf and nav alike, so the whole stack shares one edge.
The quick strip deliberately breaks that edge with `margin: 0 -20px` and a
left-fading mask, so it reads as running off the side of the board.

One breakpoint, at `min-width: 620px`: the gutter becomes
`max(20px, (100% - 608px) / 2)` on every one of those rails at once. The board
stays a board and simply centres; it never becomes a multi-column layout. The
catalogue's `.grid` is `flex-wrap` with a `0 22px` gap and its lines are forced
to `flex: 1 1 100%`, so the catalogue is a single column of lines at every width.

Aisle headers are `position: sticky; top: 0` with a
`linear-gradient(var(--slate) 86%, transparent)` backing, so the aisle you are
standing in stays named while its products scroll under it. The backing is flat
slate, and it does not show as a box only because the dust layer lies over it
too (see The Dust Over the Writing).

**The Foot Folds.** With anything on the board, the foot is one row: the dashed
composer box, mic and plus. The quick strip and the hint open when the composer
is touched or focused (`.composer-wrap.open`) and whenever the board is empty
(`.roomy`), and close on blur. A press on a button inside the foot is
`preventDefault`-ed on pointerdown/mousedown while the field has focus, so a
strip tap never closes the keyboard mid-entry. After an add, focus returns to
the field only if it was there before, so a spoken add never raises the keyboard.
Measured at 412×830 with the finish shelf showing, the board holds 64% of the
height (it held 46% before the fold).

## Elevation & Depth

**Shadow Vocabulary: none.** There is no `box-shadow` anywhere in the system, and
no `filter: drop-shadow`. A board is one continuous surface; depth is tonal and
nothing is lifted off it.

**The One Surface Rule.** Separation is earned three ways and no others: a tonal
step in the slate (`#22302b` board → `#1b2621` nav shelf → `#2a3932` sheet), a
ruled chalk line (`1px`/`2px`/`3px` of `--rule` or `--rule-soft`), or a scrim
(`rgba(16,22,19,.72)` behind a sheet). The only blur in the system is the 1.6px
`filter: blur()` on the dust animation, which is chalk behaviour, not elevation.

**The Dust Over the Writing.** The board's texture is one fixed layer,
`body::after` at `z-index: 80` (under sheets at 90 and the toast at 95),
`pointer-events: none`, carrying `--grain` (a 180px feTurbulence tile, mean
alpha 0.02, 95th percentile 0.10) and two radial smears at 5.2% and 3.8%. It sits
**over** the writing, as real dust does, and that is load-bearing: because the
sticky aisle header and the ground under it receive the same dust, the header no
longer paints a flat rectangle over a smudged board. The smear strength is capped
by contrast, not taste: at the peak of the strongest smear the quietest small
text (dust grey, placeholder) measures 4.62:1 and red chalk 4.58:1; at 7.5% they
fell to 4.41. Raise the smears and that measurement must be rerun.

## Shapes

Every corner in the system is square: `border-radius` is `0` throughout, and the
one inherited rounded chip is explicitly reset to `border-radius: 0`. Nothing is
a pill, nothing is a circle except inside an icon's own 24-grid drawing.

Form language is drawn, not contained:
- **The ruled line.** A `1px solid rgba(242,237,225,0.10)` bottom border under
  each product line; the last line in an aisle drops it.
- **The chalk stroke.** The aisle header's filler, the heavy rule under the title
  and the finish control's frame are solid chalk masked by `--tooth` (a 220px
  low-frequency noise tile, mean coverage 0.75), so they read as one stroke with
  a broken edge, not as dashes.
- **The dashed chalk box.** `2px dashed rgba(242,237,225,0.20)` means one thing
  only: write here. The composer and the catalogue search field. Nothing that is
  pressed rather than written in is ever dashed.
- **The chalk square.** 6px solid squares, never dots, mark a note and an unseen
  change; the status indicator is the same square at `currentColor`.

Icons are twenty-one hand-drawn SVG symbols on a 24 grid, `stroke-width: 1.75`,
round caps and joins, `fill: none`, at 15/20/25px. There are no icon fonts, no
icon packages and no emoji in any interface role.

## Components

**Chalk Line (`.ln`) — the signature component.** One product written on a ruled
line: the Suez One name at 25px, then, pushed to the far margin, an optional note
square, an optional attribution initial in dust grey, and the amber quantity.
Baseline-aligned, `min-height: 39px`, the full width of the line is the tap
target, `role="button"` with `aria-pressed`. Wiped state (`.is-done`) takes the
name to dust grey, rubs it with `--worn` (a fine noise mask, mean coverage 0.84,
5th percentile 0.60, so no letter is ever removed whole), and strikes it with a
2px amber line **drawn as a background at .54em on a 1.1em repeat**, not
`text-decoration`: Suez One places `line-through` at the Latin x-height middle,
which is the roof of a Hebrew letter, so the strike covered the roof and פ read as
ב. The drawn strike crosses the middle of the Hebrew letter body on every wrapped
line. Wiped names measure 3.55:1 at the worst smear (25px, large-text floor 3.0).
Quantity and attribution dim to dust. The wipe itself (`.just-done`) is a 420ms chalk flash to 17%
white behind the line plus a 1.6px blur pulse on the name, both easing on
`cubic-bezier(.16,1,.3,1)`, and it fires on the live element in place.

**The Live Node Rule.** `render()` replaces `#view`'s `innerHTML`, so any
transition declared on a list element dies the moment the list is re-rendered.
`toggleLine()` therefore toggles classes on the live node and updates only the
section count and the chrome — it never re-renders and never re-sorts. Items sort
on `created_at` alone, so the board never reorders under the hand. Breaking this
rule does not throw and does not look broken in code review; it silently kills
the signature move. Any future state that must animate on the board is applied
the same way, to the live node.

**Aisle Header (`.cat-head`).** Sticky at the top of the scroller: an amber Suez
One aisle name at 13px, then the chalk stroke filling the width,
then the open count in smeared chalk pushed to the far end. Baseline-aligned, no
background of its own beyond the slate fade that lets products pass under it.

**Composer (`.composer`).** The dashed chalk box pinned above the nav: an
auto-growing borderless `textarea` at 19px with a dust-grey placeholder and an
amber caret, an unfilled chalk mic button (amber and pulsing at 1.1s while
recording), and the filled amber plus at 46×46 — the only filled amber on the
board. Hover deepens the amber to `#c99a22`; active scales to `.93`. Under it sit
dust-grey suggestion chips (`1px` chalk rule, square, hover brightens text and
border) and an 11px hint whose code samples are marked with a chalk underline
instead of a monospace face.

**Finish Control (`.finish-btn`).** Full-width box drawn in a chalk stroke (a
`::before` frame masked by `--tooth`, so the label is not masked), Suez One at 19px,
with the in-cart count in amber; hover lifts the border to dust grey, active
scales to `.987`, and it enters with a 320ms 9px rise the first time it appears.
It sits on a fixed shelf above the nav and is hidden until something is wiped.

**Quick Strip (`.qt`).** A horizontally scrolling row of bare text buttons at 16px
in dust grey, 18px apart, scrollbar hidden, left-masked. Hover goes to chalk; a
name already on the list (`.in`) goes to chalk and gains a 2px chalk bottom
border. No chip, no background, no radius. Its scroll position is preserved
across `render()`.

**Catalogue Line (`.prod`).** The same written-on-a-line form as the board, at
one line per row: Suez One name at 25px, a dust-grey count badge pushed to the
margin, and, when the item is already on the list, a stepper of two 32px chalk
rule-bordered buttons with an amber value between them. Already-on-list state is
a chalk underline, 2px, offset 4px — not a colour change.

**Sheet (`.sheet`).** Slate-lift panel rising 300ms from the bottom edge over a
`rgba(16,22,19,.72)` scrim, `max-height: 86dvh`, topped by a 3px chalk rule and
padded for `env(safe-area-inset-bottom)`. Inside: Suez One heading at 25px, 11px
dust labels, square 1px-ruled inputs on the board slate that take an amber border
on focus, and a two-button action row — filled amber commit, chalk ghost cancel.
Destructive action is a separate underlined clay-red link, never a filled button.

**Status (`.status`).** A 6px square plus an 11px label in smeared chalk. The
local, pending and synced states are all the same smeared chalk; only failure
takes clay red. Sync state is apparatus, not a thing to look at in the aisle.

**Nav.** Two bare buttons on the slate-deep shelf over a 1px chalk rule, 11px
labels in dust grey, the live tab in chalk with a 2px chalk bar across the top of
its button. The open count rides as a square amber badge with slate digits.

**Head and Rule.** The title, the sync status and a single chalk settings button
sit on one row; beneath them the day and the remaining count in smeared chalk
with the number in full chalk; beneath that the 3px chalk rule across the full
width, whose chalk fill doubles as the only progress reading in the system.

## Do's and Don'ts

### Do:
- **Do** keep the slate (`#22302b`) edge to edge, and keep the one dust layer
  (grain plus two smears) over the writing as the only texture on it.
- **Do** keep dashes for "write here" alone; draw every other line and frame as a
  chalk stroke.
- **Do** spend amber (`#e8b93f`) on exactly four things: a quantity, something
  pressable, an aisle name, and the strike on a wiped line.
- **Do** draw every other state as a chalk mark — a rule, an underline, a 6px
  square, a strikethrough — and never as a background or colour change.
- **Do** set every product name in Suez One at `--t-xl` (25px); it is the
  arm's-length size and the supermarket is the design condition.
- **Do** keep both faces at weight 400 and reach for size, tracking and chalk
  stop (`#f2ede1` → `#c3c9c0` → `#9aa39b`) for hierarchy instead.
- **Do** lock rows to the 39px rule pitch and use the single 20px gutter on every
  fixed rail, so the stack shares one edge.
- **Do** apply any state that must animate on the board to the live node, as
  `toggleLine()` does, and leave `created_at` as the only sort.
- **Do** keep every graphic in code: inline SVG symbols on the 24 grid at 1.75
  stroke, and base64 font subsets. Zero runtime network requests is the product.
- **Do** use logical properties (`inset-inline`, `margin-inline-start`,
  `padding-inline`) for every directional value; the board is RTL.
- **Do** measure contrast against `#22302b` on every change rather than assuming
  it; the dark ground under fluorescent light is the accepted, named risk.

### Don't:
- **Don't** introduce a card, tile, pill or any `border-radius` above `0`. Two
  earlier builds of this app were rejected as tiles and cards.
- **Don't** add a `box-shadow` or a lifted surface. Separation is a tonal slate
  step, a chalk rule, or a scrim.
- **Don't** add a third colour. Clay red (`#e4705c`) already exists for failure
  and destruction and is the system's one exception; it is not a licence for a
  fourth.
- **Don't** colour a state. If a new state needs to read, give it a mark.
- **Don't** re-render the list to express a change on it, and don't re-sort the
  board on `done`; both silently destroy the wipe.
- **Don't** use emoji, an icon font, or a system display face in any interface
  role; the sprite and the two embedded faces are the whole vocabulary.
- **Don't** add a second font weight or a bold.
- **Don't** fetch anything at runtime — no CDN, no webfont, no build step.
- **Don't** shrink a product name below 25px for density; the board may scroll.

## Denser shopping tab and honest pictures (2026-12-22)

- Shopping rows are 50px (were 64), the progress card is one line, plaques are slimmer. 9 products fit a 412x780 screen instead of 6; the 1.625rem product name did not shrink.
- A wrong picture is worse than none. `pictureHtml()` shows a picture only when the name matches a product in the same aisle; otherwise the tile carries the product's first letter. Do not fall back to the aisle icon.
- Peppers are a drawn SVG in the named colour, because emoji have one pepper and its hue differs between phones.
- The plaque's ground-coloured shadow must not exceed the 9px gap above it, or it clips the card before it.
