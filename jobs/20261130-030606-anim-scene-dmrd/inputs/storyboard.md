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

## s284
Continues: s283
Section label: PART 12 · DECEASED CLAIMS
In: cut → sub-shots · rest of the ₹5 lakh documents; above ₹5 lakh, one of four (July 2023 amendment).
Layout: shot `#rest` (0.00): heading "₹5 lakh तक · बाकी documents"; grey chip "+ Forms 11, 13, 14, 15" y 250; three rows y 340–920 x 200–1720 (icon + text 52). Shot `#above` (3.74): heading "₹5 lakh से ऊपर: चार में से एक" y 180, grey line "साथ में: claim form, original खाता प्रमाण, मृत्यु प्रमाणपत्र, पहचान प्रमाण" (36) y 250; four rows y 320–860 (English bold 48 + Hindi 36); `round-postmark` x 1650 y 200.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | shot #rest: rows "Death certificate · मृत्यु प्रमाणपत्र", "original passbook / receipt / statement", "वारिस का पहचान प्रमाण" (stagger 0.3) |
| 3.74 | — | — | shot #above: heading, grey line; rows "Probate · प्रोबेट", "Letters of administration · प्रशासन पत्र", "Succession certificate (court) · उत्तराधिकार प्रमाणपत्र", "Legal heir certificate · विधिक वारिस प्रमाणपत्र" (stagger 0.3) |
| 7.10 | — | — | stamp postmark "JULY 2023 संशोधन" |
| 9.92 | — | — | hold |

## s285
Continues: s284
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · legal heir certificate from revenue authority not below Tahsildar; dispute → only court succession certificate.
Layout: #above; strip y 890–990 x 120–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.44 | — | — | band on row 4 |
| 3.86 | — | — | words row 4 note "revenue authority · Tahsildar से नीचे नहीं"; underline "Tahsildar" |
| 5.86 | — | — | strip: words "भुगतान से पहले dispute →" |
| 9.12 | — | — | band moves to row 3; rows 1, 2, 4 color supporting |
| 9.86 | — | — | strip: words "सिर्फ court का succession certificate"; green tick row 3 |
| 12.11 | — | — | hold |

## s286
Continues: no
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · SB Order 01/2023 for quick settlement; its steps on screen (rows 1–3).
Layout: order card centred (960, 560) to 8.48, then left column (scale 0.55, x 120–890, y 360–668). Right list card x 940–1800 y 190–970: five rows 150 tall, red number badges, Hindi 40 (two lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card base on |
| 1.44 | — | — | type "SB ORDER 01/2023" |
| 2.92 | — | — | stamp postmark "9 JAN 2023" |
| 5.66 | — | — | keyword "claim का जल्दी निपटान" |
| 8.48 | — | — | move card to left column; list card on |
| 9.08 | — | — | rows 1–3 (stagger 0.5): "KYC copies, originals से मिलाएँ" · "KYC copies पर signatures हों तो गवाहों की हाज़िरी नहीं" · "पहली visit पर payment details और acquittance" |
| 11.32 | — | — | hold |

