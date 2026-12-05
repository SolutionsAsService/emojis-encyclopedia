# DESIGN-LOG: Emoji Encyclopedia makeover (2026-12-05)

Run: DADA, **Adaptive** (a public search tool), run type **Full makeover** of an existing front end (function, URLs and data kept), cost **lean**, **bounded**: one author, no sub-agent panel.

## 1. Traversal Plan
- Tooling: headless Chromium via Playwright (`NODE_PATH` script serving the folder) for measurement; no graph tool used.
- Inventory (Landing rule): the site is one page and one tool (single-purpose search), with 9 families: Smileys, People, Animals, Food, Travel, Activities, Objects, Symbols, Flags.
- Landing graphic: **the plate**, one tile per family with its flagship glyph, name, a count computed from the CSV, a share bar, and a click that filters. It summarizes every topic of the site.
- Palette source (Decision Record M1): the nine families coloured from their flagship glyph (yellow, skin, green, red, blue, orange, teal, violet, magenta). Night values on `#16111F`, deepened inks on `#F7F4FB`. Signal colour `#FF4F66`, reserved for favorites.
- Zones: night slab (header, hero, stats, footer), paper (results), and a per-family wash when a family is chosen (`body[data-group]`).
- Frontier: M1 palette (BREAK: replaces the pastel SaaS system), M2 plate hero, M3 per-family wash and card colour, M4 phone sheet modal, M5 metadata. Deferred: sub-agent panel rounds, multi-page split (single-purpose tool).

## 2. Decision Records (short form)
- M1 palette (BREAK). Alternatives rejected: keep indigo/pastel; one accent. Consequence: every surface re-derived.
- M2 plate hero (BREAK). Alternatives: giant emoji wall (not a summary); centred search-only hero (no figure).
- M3 family wash. Meaning is carried by glyph + name + colour, never hue alone.
- M4 modal as bottom sheet at <= 600px.

## 3. Measurements (after the last edit)
| Check | 1280x800 | 375x812 | 390x844 |
|---|---|---|---|
| Plate bottom edge (px, must be < height) | 528 | 567 | 532 |
| Horizontal overflow (scrollWidth - width) | 0 | 0 | 0 |
| Text under 12px | 0 | 0 | 0 |
| Buttons/inputs under 44px tall | 0 | 0 | 0 |
| Tiles with clipped text | 0 | 0 | 0 |
| Console errors | 0 | 0 | 0 |

Colour: min pairwise ΔE76 between the nine night hues 35.6; between inks 33.5. Contrast of night hues on `#16111F` 5.8 to 12.8; inks on `#F7F4FB` 3.9 to 6.8 (inks are used for marks and large labels; body text uses `#1C1727`, 15+:1).
Figures shown (tile counts, totals) are computed from `data/emojis.csv` at load: 3,963 fully-qualified emojis; the nine counts sum to it.

## 4. Panel and stop conditions: NOT MET
No critic panel was convened (lean, single author). S2 and S3 are unmet. Open frontier, resume with `full`: Krug + Debord + Cairo + Mace seats on the rendered site; measure the favorites view and the empty and error states on a phone; check a real iOS device.
