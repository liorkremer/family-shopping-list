---
name: רשימת קניות משפחתית
description: Hebrew RTL family shopping list — the shared-list canon, finished past the category.
colors:
  bg: "#f7f6f3"
  surface: "#ffffff"
  sunken: "#efede7"
  line: "#e4e1d9"
  line-soft: "#efece5"
  ink: "#17171b"
  ink-2: "#5c5a54"
  ink-3: "#6f6c65"
  accent: "#0d7a52"
  accent-hi: "#0a6243"
  accent-ink: "#ffffff"
  accent-soft: "#e4f1ea"
  warn: "#9a5208"
  warn-soft: "#fbf0e2"
  err: "#b42318"
  err-soft: "#fdeceb"
typography:
  title:
    fontFamily: "Rubik, 'Segoe UI', system-ui, -apple-system, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.45
    letterSpacing: "-0.022em"
  item:
    fontFamily: "Rubik, 'Segoe UI', system-ui, -apple-system, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.012em"
  body:
    fontFamily: "Rubik, 'Segoe UI', system-ui, -apple-system, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: "normal"
  label:
    fontFamily: "Rubik, 'Segoe UI', system-ui, -apple-system, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "normal"
rounded:
  sm: "9px"
  md: "13px"
  lg: "18px"
  pill: "999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "14px"
  lg: "22px"
  gutter: "16px"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    rounded: "{rounded.sm}"
    padding: "13px 16px"
  button-primary-hover:
    backgroundColor: "{colors.accent-hi}"
    textColor: "{colors.accent-ink}"
  button-ghost:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "13px 16px"
  item-tile:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "16px"
    padding: "8px 5px 9px"
    size: "80px"
  item-tile-done:
    backgroundColor: "{colors.sunken}"
    textColor: "{colors.ink-3}"
  tile-qty-badge:
    rounded: "{rounded.pill}"
    padding: "3px 6px"
  aisle-chip:
    rounded: "{rounded.sm}"
    size: "31px"
  product-tile:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-2}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "12px 7px 10px"
  product-tile-in-list:
    backgroundColor: "{colors.accent-soft}"
    textColor: "{colors.accent}"
  stepper:
    backgroundColor: "{colors.sunken}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "2px"
  tile-check:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    rounded: "{rounded.pill}"
    size: "19px"
---

# Design System

## Overview

The owner named **Bring!** as the bar, and Bring! is not a list of rows — it is
a grid of coloured product tiles under aisle headings. A first pass kept the
incumbent row list and raised only its finish; the owner looked at it and said it
was indistinguishable from what it replaced, and he was right. The structure is
the design here, so the structure changed.

**The list is a tile grid.** One tile per item, four across on a phone, tinted
with its aisle hue. Tapping anywhere on a tile marks it bought; it desaturates
and drops into a "בעגלה" block at the foot of the list, so everything above the
fold is always what is still missing.

What is not standard is the finish. Alongside it the finish refuses the category defaults: the system sans, emoji
standing in for icons, untouched focus rings and scrollbars, one undifferentiated
fade for every transition. Every one of those is decided here. But finish alone
was not the brief, and shipping only finish is what failed the first time.

Two constraints shape every decision and outrank taste:

1. **It is read in a supermarket.** One hand, a moving cart, overhead fluorescent
   light. The whole tile is the tap target, so marking an item needs no aim;
   contrast is measured and never below 4.5:1 (worst tile 6.55 light, 5.57 dark);
   and aisle headers stick so you always know which aisle you are standing in.
2. **It is one file with zero runtime network requests.** The typeface is
   embedded as a 23KB base64 woff2 subset. There is no CDN, no icon package, no
   image file. Anything visual is embedded, drawn in CSS, or authored as SVG.

## Colors

Strategy: **Restrained.** A warm near-white ground, a cooler recessed layer, and
one accent that carries every meaning that matters.

`accent` (#0d7a52) is the only colour with authority. It means exactly three
things: the primary action, a checked item, and a healthy sync. It is never
decoration. `warn` means the network is waiting. `err` means something failed.
Nothing else gets colour.

The ground is #f7f6f3, not #ffffff — pure white glares under supermarket
lighting, and the warm tint is what gives the tinted aisle tiles something to sit
on without either of them looking washed.

Dark mode is a full remap of the same roles, not an inversion
(`accent` lifts to #2fbd84 so it still carries on a #141416 ground), and it is
driven by `prefers-color-scheme` with matching `theme-color` meta tags.

**Aisle identity is generated, not hand-picked.** Each of the twelve aisles
carries an `h` (hue) and `s` (saturation) in the `CATS` array, and the chip is
drawn with `hsl(var(--h) var(--s) 92%)` on a `hsl(var(--h) calc(var(--s) + 12%) 28%)`
glyph. One formula, so all twelve chips sit at identical contrast and read as a
set. Adding an aisle means adding two numbers, never choosing a colour. Do not
replace this with twelve literal hex values.

## Typography

**One family: Rubik** (Hebrew by Meir Sadan), variable 300–900, OFL, embedded.
Product UI does not need a display/body pairing; weight and size carry the whole
hierarchy.

The scale is fixed rem at roughly a 1.2 ratio — never `clamp()`. Users read this
at a consistent distance, and a heading that shrinks with the viewport is worse,
not better.

| token | size | used for |
|---|---|---|
| `--t-xs` | 12px | labels, counts, the sub-line, hints |
| `--t-sm` | 13px | aisle names, notes, sheet copy |
| `--t-md` | 15px | body, form fields, buttons |
| `--t-lg` | 17px | **item names**, the composer, search |
| `--t-xl` | 20px | page title, sheet titles |

Every number in the interface — quantities, counts, badges — carries
`font-variant-numeric: tabular-nums`. A quantity badge must not change width when
it goes from 9 to 10.

## Layout

The body is a fixed `100dvh` grid of four bands — header, list, the primary-action
dock, nav — with
`overflow: hidden`. **The list is the scroll container, not the document.** This
is load-bearing: it is what lets aisle headers pin to the top of the list instead
of sliding under the page header and disappearing. If you change the body to
`min-height`, you break the sticky headers.

Because the scroll container has 14px of padding, the sticky aisle header is
offset `top: -14px` with a compensating `padding-top: 21px`. That offset is not a
hack to tidy away; without it the padding band shows scrolling content above the
pinned header.

Above 620px the content centres in a 608px column via
`padding-inline: max(16px, calc((100% - 608px) / 2))` on the header bar, progress
bar, list and nav — the backgrounds stay full-bleed, only the content centres.

Responsive behaviour is structural. Nothing about the type scale is fluid.

## Elevation & Depth

Three shadows, each with both an offset and a blur. A zero-offset coloured halo
is not a shadow and does not belong here.

- `--sh-1` — resting surfaces: tiles, catalog cards, the composer
- `--sh-2` — lifted and focused: the primary action, a focused field
- `--sh-3` — bottom sheets and the toast

The header and nav are translucent with `backdrop-filter: saturate(180%) blur(14px)`
so content reads as passing beneath them. That is the only use of blur, and it is
a specific effect, not decoration.

## Shapes

`9px` for fields and inner controls, `13px` for catalog cards, `16px` for list
tiles, `18px` for the composer and sheets, full pill for the stepper, status,
badges and the confirm mark. The circle is reserved for state, never for
structure: the only round things in the interface are the quantity badge, the
status dot and the mark that lands on a tile when you buy it.

## Components

**Icons.** Twenty-one authored SVG `<symbol>`s in a sprite at the top of `<body>`,
all on a 24px grid at `stroke-width: 1.75`, round caps and joins, referenced with
`<use href="#i-name">` through the `ico()` helper. Emoji are **never** an icon.
Emoji appear only as product imagery, on a 36px `--sunken` plate so a pale product
like 🧻 still reads — that is content, the way Bring! uses product photographs.

**States.** Every interactive element ships default, hover, active, focus-visible
and disabled. The tile adds bought; the sync pill adds ok / pending / error;
product tiles and quick tiles add an in-list state.

**Browser surfaces are part of the system.** `::selection`, `caret-color`,
`accent-color`, `::placeholder`, both scrollbar stacks and `:focus-visible` are
all themed from the palette, and `-webkit-tap-highlight-color` is cleared. This is
the cheapest signal that a page was built rather than assembled, and it is the one
most often skipped.

**Motion.** 140–320ms on `cubic-bezier(.16, 1, .3, 1)`. Motion reports state and
nothing else; there is no page-load choreography. There is exactly one authored
moment: checking an item off. The check strokes itself in over 260ms via
`stroke-dasharray`, the name takes a strikethrough, the product emoji desaturates,
the tile flies down to the "בעגלה" block with a FLIP transform rather than
jumping, the aisle count drops, and the progress bar advances. The class is
toggled on the live node — never re-rendered into place, or none of it runs. `prefers-reduced-motion` collapses all of it.

## Do's and Don'ts

**Do**

- Size anything a shopper reads mid-aisle at `--t-lg` or larger.
- Add an aisle by adding `h` and `s` to `CATS`; let the formula pick the colour.
- Draw a new icon into the sprite at 24/1.75 to match the set.
- Keep quantities on `tabular-nums`.
- Measure contrast against the real computed background. A `color-mix()` or
  `color(srgb …)` background will defeat a naive hex-based contrast check.

**Don't**

- Don't use an emoji, or any Unicode glyph, as an interface icon.
- Don't introduce a second typeface, or any font that is fetched at runtime.
- Don't add a coloured border to signal category. The tile's own fill carries the
  aisle; a border on top of it is the same information twice.
- Don't wrap tiles in cards, and never nest a card in a card. Tiles live directly
  in one `.tiles` grid under a sticky header.
- Don't reach for a modal. The sheets that exist earn their interruption; a new
  one almost certainly does not.
- Don't let colour mean anything beyond action, checked, sync, waiting, failed.
- Don't switch the body back to `min-height: 100dvh`.
