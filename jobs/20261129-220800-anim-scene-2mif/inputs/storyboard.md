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

## s345
Continues: s344
Section label: PART 15 · REGISTER
In: cut · wide · rows 08, 2A; then sub-shot to block 2b.
Sub-shots: #b2a 0.00 (card with 07, 08, 2A), #b2b 10.02 (same card, row 1 = 09; rows 2–3 empty slots not drawn).
Rows: 08/2025 · Interest certificate · 7 मई · 30 अप्रैल (deployed) | 2A/2025 · MSSC निकासी का ECS भुगतान · 12 जून · (blank) | 09/2025 · ब्याज दरें जुलाई–सितंबर: कोई बदलाव नहीं · 30 जून · (blank).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | 07 row held; "e-KYC" highlight |
| 0.84 | — | — | row 08 reveal; band to 08 |
| 3.78 | — | — | row 2A reveal (amber number, addendum); band to 2A |
| 8.04 | — | — | underline "ECS" |
| 10.02 | — | — | cut to #b2b: row 09 shown with band |
| 11.38 | — | — | highlight "जुलाई–सितंबर"; holds |

## s346
Continues: s345 (#b2b)
Section label: PART 15 · REGISTER
In: cut · wide · rows 07A and 10 complete block 2.
Rows: 07A/2025 · RD और PPF का e-KYC · 7 जुलाई · 27 जून से | 10/2025 · Mature खातों का freeze (हर छमाही) · 15 जुलाई · (blank).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card with 09; row 07A reveal (amber number) + band |
| 3.20 | — | — | underline "27 जून से" |
| 5.38 | — | — | row 10 reveal; band to 10 |
| 7.90 | — | — | highlight "freeze" |
| 9.01 | — | — | tab "11–17" pulse; holds |

## s347
Continues: s346 (same card; block 3)
Section label: PART 15 · REGISTER
In: cut · wide · block 3: 11–13, then 14–15.
Sub-shots: #b3a 0.00 (rows 11, 12, 13; tab 3 lit), #b3b 7.82 (4-row card to y 970, no tab strip; rows 14, 15 now, 16, 17 in s348).
Rows: 11/2025 · Account-holder शब्दावली · 10 सितंबर · (blank) | 12/2025 · APT accounting · 15 सितंबर · 15 मई से | 13/2025 · APY form · 26 सितंबर · 1 अक्टूबर से | 14/2025 · ब्याज दरें अक्टूबर–दिसंबर: कोई बदलाव नहीं · 30 सितंबर | 15/2025 · Migration से पहले के सुधार · 20 नवंबर.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 11 shown with band |
| 1.90 | — | — | row 12 reveal; band |
| 5.08 | — | — | row 13 reveal; band |
| 7.82 | — | — | cut to #b3b: row 14 shown with band |
| 11.40 | — | — | row 15 reveal; band; holds |

