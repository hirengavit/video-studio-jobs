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

## s357
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · older orders asked by number too; table in three parts; part 1 begins.
Sub-shots: #intro 0.00, #o1a 5.30.
#intro: three envelope tabs x 160–1760, y 400–680, "1", "2", "3" Inter Bold 120; heading "पुराने orders भी number से पूछे जाते हैं" 52 red y 180.
#o1a (older-orders card, kept to s363): white card x 120–1800 from y 150; red header y 150–260 "SB Order"/"बचत बैंक आदेश" x 150–600 · "विषय" x 620–1780; 4 rows 165 tall from y 270 (card to y 970). Number Inter Bold 60 red, date grey 36 under it where given; subject 46. Rows: 17/2017 (3 अक्टूबर 2017) · नए POSB खाते के लिए mobile number ज़रूरी | 12/2018 · Agent commission दरें; SCSS पर कोई नहीं | 01/2019 (3 जनवरी 2019) · Intra-operable net banking | 05/2019 · Deceased-claim अधिकार और समय-सीमा; nomination या evidence नहीं.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #intro heading |
| 3.92 | — | — | tabs pop, stagger 0.2 |
| 5.30 | — | — | cut to #o1a: card + header |
| 6.62 | — | — | four rows reveal, stagger 0.5 (ink); holds to read |

## s358
Continues: s357 (#o1a)
Section label: PART 15 · REGISTER
In: cut · wide · 17/2017; then part 1b with 13/2019.
Sub-shots: #o1a 0.00, #o1b 6.40 (same card; rows 08/2019 · SCWF Rules 2016 के तहत unclaimed खातों की SOP | 09/2019 · CBS–CSI GL integration के बाद SOP | 11/2019 · DoP Mobile Banking की SOP | 13/2019 (18 दिसंबर 2019) · National Savings Schemes (POSB) Rules 2019).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | four rows held; band on 17/2017 |
| 4.82 | — | — | highlight "mobile number ज़रूरी" |
| 6.40 | — | — | cut to #o1b: card + header; rows reveal, stagger 0.3 |
| 8.00 | — | — | band on 13/2019 |
| 8.32 | — | — | underline "18 दिसंबर 2019" |
| 11.56 | — | — | highlight "National Savings Schemes (POSB) Rules 2019"; holds |

## s359
Continues: s358 (same card; part 2 rows)
Section label: PART 15 · REGISTER
In: cut · wide · part 2a: 2020 orders.
Rows: 14/2020 · COVID-19: RD, PPF, SSA में default fee माफ़ | 17/2020 · CBS और non-CBS offices के लिए एक जैसे forms | 31/2020 · Deceased claims में गवाहों की physical presence | 35/2020 · संशोधित forms, हिंदी और अंग्रेज़ी; standing instructions के लिए SB-83.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card + header; grey tag "भाग 2 · 2020–2021" 40 in header right |
| 1.24 | — | — | four rows reveal, stagger 0.5 |
| 4.52 | — | — | band on 14/2020 |
| 6.64 | — | — | highlight "COVID-19" |
| 8.32 | — | — | underline "RD, PPF, SSA" |
| 12.52 | — | — | highlight "default fee माफ़"; holds |

