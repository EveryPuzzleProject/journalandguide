# Batch jguide-1925: through the pipeline (2026-12-13)

The Norfolk Journal and Guide's two saved crosswords, 1925-01-31 and 1925-02-07, went through blitz's run (`blitz
drive`). Each went as far as it honestly goes. Nothing is uploaded to the review site and no edition is published.

**Result: 0 shipped; 1 held (its key printed but not linked), 1 counted and not linked. Neither reached the readers.**

| Date | Puzzle | State | Why |
|---|---|---|---|
| 1925-01-31 | "STEPPING STONES", 11x11 ((Copyright, 1924.); the same title as the Hancock Democrat's No. 1 of 1924-12-04) | held: no key fits | Its key is printed on 1925-02-07 ("Answer to last week's puzzle"). The grid finder missed that key, so it was drawn by its corners and size (`rules/grids.tsv`). But its mottled black squares read mostly white from the pixels: 4 of them. So no pattern fit pairs it. Its hold names the nearest key: 02-07's drawn grid, 20 squares off where at most 15 fit (blitz #184). |
| 1925-02-07 | "THE FOUR ANGLES", 13x13 (the Hancock Democrat's No. 3 of 1924-12-18) | counted | Not linked: on numbers-fit, 43 of the 48 numbers read are start squares, 89.6% (shown as such since blitz #184), just under the 90% needed. The grey half-tone blacks read as white, so the grid's numbering is off. Its key would be on 02-14, which is not saved. |

## What went wrong, by stage

| Stage | What | Puzzles |
|---|---|---|
| layout (grid finder, xword-ocr 1.0.1) | the 02-07 answer grid missed | 01-31's key, drawn |
| cells from pixels (`grid_from_corners`) | grey half-tone and mottled blacks read as white | 01-31's key (so no fit), 02-07 (so numbers-fit fails) |
| keys not saved | 1925-02-14 | 02-07 |

The same `grid_from_corners` miss stops 13 Richmond Planet puzzles at count. It is the one xword-ocr fix that would
move these papers furthest. It is not attempted here.

## Cost and time

| | Tasks | Dollars | Tokens |
|---|---|---|---|
| First maps (superseded by the re-maps below) | 2 | 0.56 | 0.6M |
| Map superseded (02-07, re-mapped after its key grid was drawn) | 1 | 0.28 | 0.3M |
| Drawing the 02-07 key (half of one drawer subagent) | 0.5 | 0.29 | 0.6M |
| Re-maps of both issues after their pages were OCR'd again in 2 tiles, as the rules say (blitz #175's tiles check) | 2 | 0.57 | 0.6M |
| Driving session's share (2 of the session's 56 puzzles) | | 0.88 | 2.9M |
| **Total** | | **2.58** | |

## Decisions for a person

1. **01-31's key**: pin it (`rules/pins.tsv`: key on 1925-02-07, leaf 0, box [1984,1755,2328,2103], the drawn grid
   printed as "Answer to last week's puzzle"), or read the puzzle unsolved. Either sends it to the readers. A pin is a
   link made by hand, so it is left to a person.
2. **02-07's link**: confirm the map's link on the count page (`blitz harvest confirm-link`, blitz #175), or wait for
   the half-tone fix in xword-ocr. Then it reads unsolved (its key's page is not saved).
3. **Keys to find**: 1925-02-14.
