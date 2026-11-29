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

## s158
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · the death period was extended by MWCD; a letter of 20 Feb 2022.
Layout: term block left x 160–1100: "Ministry of Women and Child Development" Inter Bold 64 px two lines (y 300, 380), Hindi "महिला एवं बाल विकास मंत्रालय" 48 px y 460. Below (y 600–720) a cream track x 160–1100: solid ink segment "Death की अवधि" then dashed yellow extension with arrow and Hindi label "आगे बढ़ाई (guidelines में)" — no end date. `round-postmark` right (centre 1460, 520, scale 1.5) with "20 FEB 2022"; Hindi beneath "एक letter" 48 px y 760.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | track solid segment drawn, label "Death की अवधि" |
| 1.24 | — | — | words English ministry name |
| 1.74 | — | — | fade Hindi name |
| 6.02 | — | — | grow dashed extension (axis x, from left); fade "आगे बढ़ाई" |
| 8.02 | — | — | pop postmark ring |
| 8.76 | — | — | stamp "20 FEB 2022"; 10.90 fade "एक letter" |

## s159
Continues: no
Section label: PART 7 · PM CARES
In: cut · wide · table card: two accounts kept separate (block, 2 rows).
Layout: table card x 120–1320, y 170–900. Title row y 170–250 "दो खाते — अलग रखने हैं" 48 px. Red header y 250–340: "खाता" · "कहाँ" · "धारक" (pale-yellow Hindi, 40 px), columns x 120–560 / 560–940 / 940–1320. Row 1 y 340–620, row 2 y 620–900. Right panel x 1380–1800: icon/photo per scene (this scene `passbook` scale 1.2 at (1590, 620)).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card + title on |
| 2.84 | — | — | draw header row |
| 5.36 | — | — | row 1 band soft yellow; words "Basic Savings Account" (Inter Bold 46) |
| 6.74 | — | — | fade "बुनियादी बचत खाता" (36) beneath |
| 6.80 | — | — | pop passbook at right |
| 8.44 | — | — | type col 2 "तय जिला post office" (44) |

## s160
Continues: s159
Section label: PART 7 · PM CARES
In: cut · wide · row 1 holder; row 2 begins.
Layout: as s159. Right panel: passbook goes out at 6.32; `person-icons` #guardian (scale 1.4, centre 1590, 620) in its place for row 1's holder.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s159 screen |
| 1.04 | — | — | type row 1 col 3 "minor के नाम single" |
| 3.02 | — | — | fade "District Magistrate" Inter Bold 40 + "ज़िला मजिस्ट्रेट" 34 beneath; then "guardian" line "(guardian बनकर चलाता)" at 4.28 |
| 4.30 | — | — | pop #guardian icon beside passbook (passbook stays) |
| 6.32 | — | — | row band moves to row 2 (row 1 back to ink) |
| 7.60 | — | — | words "PM CARES scheme account" Inter Bold 44; 8.10 fade "PM CARES योजना खाता" |

