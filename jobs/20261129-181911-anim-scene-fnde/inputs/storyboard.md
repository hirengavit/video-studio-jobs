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

## s058
Continues: s057
Section label: PART 3 · KYC AND PAN
In: cut · wide · a corrigendum fixed that word; one word can change the right answer.
Layout: document card carried (x 160–1760, y 200–700). Source line beneath the Georgia text (y 590, grey Inter 36 px): "Corrigendum dated 29 May 2023 to SB Order 12/2023". `round-postmark` at card's right (centre 1600, 330), "29 MAY 2023". Big "exceeds" stays (y 820, x 560). Right of it, key-term stamp (x 1060–1760, y 740–960): "Corrigendum" Inter Bold 80 px white, "शुद्धिपत्र" 52 px pale yellow. Takeaway sits left of the stamp under "exceeds" (x 160–1000, y 930), after "exceeds" moves up 60 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | return to zoom 1 by 0.8 | — | doc card + big "exceeds" carried |
| 0.92 | — | — | source line `type`; postmark `stamp` |
| 3.34 | — | — | Corrigendum stamp `stamp`; 3.84 Hindi `fade` |
| 6.80 | — | — | "exceeds" `move` up 60; Hindi "एक शब्द बदला → सही जवाब बदला" 48 px `words` at (160–1000, 930) |
| 9.10 | — | — | "सही जवाब" `underline` (holds to cut) |

## s059
Continues: no
Section label: PART 3 · KYC AND PAN
In: cut · wide · what High risk brings: proof of source of funds; foreign PEPs.
Layout: left: red key-term stamp x 120–620, y 220–700: "High risk" Inter Bold 96 px white, "उच्च जोखिम" 52 px pale yellow. Right x 700–1800, two rows: row 1 (y 220–480) `rupee-stack` (scale 0.7, x 720) + Hindi "पैसे के source का documentary proof" 52 px (x 960, y 330), sub "ग्राहक से लिया जाता है" 44 px grey (y 410); row 2 (y 540–860): "Foreign Politically Exposed Persons" Inter Bold 56 px (x 720, y 620, two lines if needed), Hindi "विदेशी राजनीतिक रूप से प्रभावशाली व्यक्ति" 44 px beneath (y 730), "विदेश में रहने वाले" 44 px grey (y 800). Ink arrow (drawn next scene) from row 2 back to the stamp.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | High risk stamp `stamp`; 0.50 Hindi `fade` |
| 1.72 | — | — | rupee-stack `pop` |
| 2.74 | — | — | row 1 text `words`; 3.38 "documentary proof" `highlight` |
| 4.86 | — | — | sub line `fade` |
| 5.58 | — | — | "विदेश में रहने वाले" `fade` |
| 6.89 | — | — | PEP term `words`; 7.40 Hindi `fade` (holds) |

## s060
Continues: s059
Section label: PART 3 · KYC AND PAN
In: cut · wide → list · foreign PEPs go straight to High; five situations for fresh due diligence.
Sub-shots: `#pep` 0.00 (carried), `#dd` 2.88.
`#pep`: ink arrow from PEP row to High stamp; `round-postmark` on the stamp's foot (centre 370, 800) "सीधे" 48 px.
`#dd` layout: key-term red pill top (x 160–1000, y 170–330): "Due diligence" Inter Bold 72 px white, "समुचित जाँच-पड़ताल" 46 px pale yellow; right of it Hindi "पाँच हालात में नई" 56 px (x 1060, y 270). Five white rows x 160–1760, y 370–970, each 110 tall, red number badge left, Hindi 52 px:
1 "पहचान पर शक" · 2 "कोई संदेह" · 3 "silent खाते का revival" · 4 "transfer" · 5 "signature न मिलना"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#pep` carried; arrow `draw` |
| 1.50 | — | — | postmark `stamp`; stamp `pulse` |
| 2.88 | — | — | `#dd` shot; pill `pop` |
| 3.22 | — | — | "पाँच हालात में नई" `words` |
| 5.12 | — | — | pill Hindi `fade` |
| 6.76 | — | — | row 1 `slide` from left; band on it |
| 8.30 | — | — | row 2; band moves |
| 10.00 | — | — | row 3; band moves |
| 12.58 | — | — | row 4; band moves |
| 13.92 | — | — | row 5; band moves (holds) |

