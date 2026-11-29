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

## s046
Continues: s045
Section label: PART 2 · FEES
In: cut · wide · exemption 2; then nomination fee and the 2 April 2025 Gazette text. Sub-shots: `#exempt` 0, `#gazette` 7.60.
Layout: `#gazette`: term pill y 150–210 x 160–900; document card x 160–1760, y 220–640: red source label y 260, Georgia 50 px y 360/430 "deletes the Schedule II entry for cancellation" / "or change of nomination", postmark (1620, 360) r 100, gist panel y 500–630; order card slot (s047) scale 0.55 x 575–1345, y 670–978.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | exemptions carried |
| 0.28 | | — | slide row 2 chip "HO" bold + "प्रधान डाकघर पर" 40 px |
| 1.04 | | — | words "तय frozen या बंद schemes के खाते" 44 px |
| 5.42 | | — | fade "Administrative Transfer" 52 px bold |
| 5.92 | | — | fade "प्रशासनिक स्थानांतरण" 40 px |
| 7.60 | | — | shot `#gazette`: doc card; pill "Nomination Fee" 44 px bold |
| 8.10 | | — | fade "नामांकन शुल्क" 36 px |
| 9.06 | | — | type source "G.S.R. 214(E) · 2 April 2025" |
| 9.94 | | — | stamp postmark "2 APR 2025" |
| 11.28 | | — | fade the two Georgia lines |

## s047
Continues: s046
Section label: PART 2 · FEES
In: cut · wide · the fee leaves Schedule II; SB Order 05/2025 of 3 April 2025 below.
Layout: as s046 `#gazette`.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | Gazette card carried |
| 0.80 | | — | highlight words "cancellation" |
| 2.20 | | — | highlight words "change of nomination" |
| 4.80 | | — | highlight words "deletes the Schedule II entry" |
| 5.58 | | — | fade gist "सार (gist): nomination रद्द करने या बदलने की fee, Schedule II से हटाई गई" 42 px |
| 6.18 | | — | pop order card "SB ORDER 05/2025", keyword "nomination fee हटी" |
| 9.60 | | — | stamp card postmark; type "3 APR 2025" |

## s048
Continues: s047
Section label: PART 2 · FEES
In: cut · wide · in force from the notification date, not the order date; then "the fee went, the work did not". Sub-shots: `#gazette` 0, `#form` 7.96.
Layout: `#form`: label y 160–210; `consent-form-sheet` scale 1.25 (525×700) x 160–685, y 230–930, header band blank until s049; caption y 940–990. Right x 800–1800: row 1 y 220–400, row 2 y 440–600, row 3 y 640–960 (two ticked lines + pill).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | Gazette + order carried |
| 2.04 | | — | pop pill "सबको भेजा" + envelope (x 1380–1760, y 780–860) |
| 4.92 | | — | fade "लागू" 44 px green under the Gazette postmark; draw green tick |
| 6.42 | | — | fade "लागू" 44 px beside the order postmark |
| 7.06 | | — | strike that "लागू" (slate); slate cross |
| 7.96 | | — | shot `#form`: draw form sheet; fade row 1 "Nomination Fee" 52 px bold |
| 8.24 | | — | strike "Nomination Fee" (slate); fade "हटी" 48 px |
| 8.96 | | — | words row 2 "काम नहीं हटा" 52 px; 9.36 underline "नहीं" |
| 10.01 | | — | fade row 3 "Nomination की request लेना" 46 px; draw green tick |
| 12.51 | | — | fade "उसे दर्ज करना" 46 px; draw green tick |

