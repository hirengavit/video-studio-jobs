# Storyboard — SB Orders (POSB), Postal Exams

Hindi narration, calm-annotated-slides look. No character, no rigs, ever. Canvas #fbf7ee; the app draws the
fixed frame (section label top left, series pill top right); scenes keep the area **y 130–1000, x 80–1840**
for content. Every scene: `data-section` = its section label below.

## Shared

**Series tag: POSB** (top-right pill, every scene).

**Section labels** (English, uppercase, change only with the section):
| Scenes | Section label |
|---|---|
| s001–s008 | INTRODUCTION |
| s009–s029 | PART 1 · READING AN ORDER |
| s030–s049 | PART 2 · FEES |
| s050–s052 | RECAP · PARTS 1–2 |
| s053–s073 | PART 3 · KYC AND PAN |
| s074–s100 | PART 4 · PAPERLESS KYC |
| s101–s104 | RECAP · PARTS 3–4 |
| s105–s126 | PART 5 · TDS |
| s127–s154 | PART 6 · MSSC |
| s155–s168 | PART 7 · PM CARES |
| s169–s172 | RECAP · PARTS 5–7 |
| s173–s203 | PART 8 · IRREGULAR ACCOUNTS |
| s204–s219 | PART 9 · E-BANKING AND ATM |
| s220–s235 | PART 10 · FREEZING |
| s236–s239 | RECAP · PARTS 8–10 |
| s240–s272 | PART 11 · CORRECTIONS |
| s273–s290 | PART 12 · DECEASED CLAIMS |
| s291–s293 | RECAP · PARTS 11–12 |
| s294–s320 | PART 13 · ACCOUNTING AT CPRC |
| s321–s335 | PART 14 · FORMS AND TERMS |
| s336–s340 | RECAP · PARTS 13–14 |
| s341–s371 | PART 15 · REGISTER |
| s372–s383 | KEY POINTS |
| s384 | CLOSE |

**Recurring layouts (drawn in each scene, same every time):**
- **Order card** = `sb-order-card` piece: white document card, number big in Inter Bold ("SB ORDER 05/2025"),
  round red postmark at right with the issue date, one Hindi keyword line beneath. Every order named for the first
  time in a scene gets it, so number + year show together. Standard place: centred at (960, 560), card 1400×560.
  When an order appears beside other content it moves to a left column (x 120–820) at scale 0.55.
- **Document card** (exact text): white #ffffff, #ead9a8 border, Georgia 44–52 px, source line beneath in grey
  Inter 34 px, Hindi "सार (gist)" line under it; highlight band (#fde9a6) sweeps behind the phrase being said.
  Full width x 160–1760.
- **Table card**: white card, red header row (Inter bold white, Hindi pale yellow beneath), rows build one per
  spoken beat, ~1 s of voice per row; the row being spoken gets the soft-yellow band, earlier rows stay ink.
  At most 5 rows per screen; longer tables split across scenes (block 1, block 2…).
- **Key term**: perforated-edge red stamp card, English term Inter Bold 96–120 px white, Hindi translation
  ~0.5 s later, 56 px pale yellow, beneath.
- **Recap**: envelope card (`recap-card` component), 3–5 keywords, English term + Hindi beneath, each ticks green
  as said.
- **Trap line**: `exam-trap` banner; hold one extra second after every "trap" line and after ₹86,171.
- Wrong/rejected: slate #4b4f58 strike + slate cross; allowed/correct: green #2e7d4f tick. Red is never "wrong".

**Pieces (library: reuse = true):** `passbook`, `pda-passbook`, `atm-card`, `cheque-leaf`, `mssc-quarter-strip`,
`calendar-quarters`, `person-icons`, `system-screen-icon`, `complaint-form-sheet`, `registered-list-sheet`,
`form-register`; components as named per scene. Scene lists for every piece are in shared.json.

**New pieces (made once):**
- `sb-order-card` — white card 1400×560, #ead9a8 border 4 px, radius 18; red top edge strip 18 px; blank number
  line (y 120–260), blank keyword line (y 330–420); right side an empty round postmark ring (#9e1b1b, r 120,
  double ring, centre x 1180 y 230) with blank centre for the date; blank small label row bottom-left. No text.
  Anchors: base, top, postmark. Used in every part wherever an order is named.
- `round-postmark` — red double ring r 110 with two wavy cancel lines to its right, blank centre; for a date,
  verdict or "effective from". Anchors: base, centre. Many scenes.
- `finacle-screen` — flat ink monitor 900×560 with sand bezel, cream screen area 820×420 with a blank top menu
  bar (for a menu code like HCAACTD, CASBAO) and three blank field rows; no lettering. Anchors: base, screen.
  Parts 4, 6, 8, 10, 11, 13.
- `fingerprint-scanner` — small flat ink biometric device 360×240 (sand body, slate glass pad with a green
  ready light). Anchors: base, top. Part 4.
- `consent-form-sheet` — white A4 form 420×560, red header band blank, six field lines, signature box and
  thumb box at bottom; no lettering. Anchors: base, top, grip. Parts 3, 4, 14.
- `rupee-stack` — flat ink stack of three rupee notes (sand/green-grey) with a ₹ coin; no number. Anchors:
  base, top. Parts 2, 5, 6, 9.
- `approval-arrow-chain` is NOT a piece: chains are drawn per scene from `cause-chain`/`step-list`.

**Real photos** (cut-outs: white border, soft shadow, 1–2° tilt, small caption): library
`post-office-counter-scale` (s384); new ones in materials.json: `posb-passbook-india` (s030, s367),
`biometric-fingerprint-scanner` (s086), `chennai-gpo-building` (s161). Every such scene also works drawn
(passbook piece, fingerprint-scanner, ink building icon).

## Continuity

No character; one place throughout: the cream lecture page with the fixed frame. Scenes inside one teaching
point cut (`data-in="cut"`) and often continue the same card (`Continues: sNNN`), adding the next row or highlight.
A new Part opens with a `wipe` from right; a recap opens with a `fade`; everything else is `cut`. A table or list
that spans several scenes keeps the same card position and row heights in each, so the cut is invisible.
Reading direction left → right; time and chains flow left → right, then down.
`state.json` is empty: nothing physical changes across scenes.

## s341
Continues: no
Section label: PART 15 · REGISTER
In: wipe (from right) · wide · the whole 2025 register at a glance: 19 numbers, and the column layout.
Layout: left red perforated stamp card x 120–620, y 190–700: "2025" Inter Bold 150 white, "SB Orders" Inter Bold 60 white, "बचत बैंक आदेश" 44 pale yellow. Under it (y 760–960): "19" Inter Bold 160 ink + "orders और addenda" 46. Right grid x 700–1800, y 190–700: 19 cream number chips 140×130 (Inter Bold 56), rows 01–06 / 07 08 2A 09 07A 10 / 11–17; 2A and 07A soft-yellow fill, amber #8a5d00 border. Right bottom (y 780–960): red header strip x 700–1800 "SB Order · विषय · जारी · लागू" (white; Hindi pale yellow).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | stamp card shown |
| 2.02 | — | — | chips pop, stagger 0.06, in register order |
| 5.82 | — | — | count "19" |
| 7.44 | — | — | pulse 2A, 07A |
| 8.20 | — | — | header strip reveal from left |
| 8.90 | — | — | highlight "लागू" cell |
| 9.92 | — | — | fade amber note "जहाँ अलग हो" under "लागू"; holds |

## s342
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · register block 1 card, rows 01–03.
Layout (register card, kept identical in s343–s348): white card x 120–1800 from y 150, #ead9a8 border; red header y 150–260, columns "SB Order"/"बचत बैंक आदेश" x 150–470 · "विषय" 490–1180 · "जारी" 1200–1480 · "लागू" 1500–1780. Rows 165 tall from y 270 (270/445/620/795). Number Inter Bold 60 red ("01/2025"); subject 46 (English terms inline, Inter bold); dates 44. 3-row screens: card ends y 800; tab strip below y 850–950: "01–06 · 07–10 · 11–17", current tab soft yellow. Register rows carry number + year together with issue date (stand in for 19 order cards).
Rows: 01/2025 · Paperless KYC · 1 जनवरी · 6 जनवरी (पूरे भारत में) | 02/2025 · MSSC: 40% निकासी · 17 मार्च · 7 मार्च से | 03/2025 · MSSC नई जमा बंद · 28 मार्च · अंतिम तिथि 31 मार्च.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card, header, tab strip (tab 1 lit) |
| 2.56 | — | — | row 01 reveal from left + soft-yellow band |
| 4.84 | — | — | row 02 reveal; band moves to 02 |
| 7.58 | — | — | row 03 reveal; band moves to 03; holds |

## s343
Continues: s342 (same card; rows 04–06 in the three row slots at the cut)
Section label: PART 15 · REGISTER
In: cut · wide · block 1 continued.
Layout: as s342. Rows: 04/2025 · ब्याज दरें अप्रैल–जून: कोई बदलाव नहीं · 28 मार्च · (blank) | 05/2025 · Nomination fee हटी · 3 अप्रैल · 2 अप्रैल से | 06/2025 · Finance Act: TDS और NSS राहत · 4 अप्रैल · 1 अप्रैल से.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card, tab 1; row 04 shown with band |
| 3.26 | — | — | row 05 reveal; band to 05 |
| 5.20 | — | — | underline "2 अप्रैल से" (issue ≠ effective) |
| 6.10 | — | — | row 06 reveal; band to 06 |
| 9.70 | — | — | highlight "TDS" in row 06; holds to cut |

