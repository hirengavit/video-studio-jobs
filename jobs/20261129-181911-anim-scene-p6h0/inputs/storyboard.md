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

## s210
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · the order that started the interest-certificate download.
Layout: `sb-order-card` at scale 0.8 centred top (x 400–1520, y 150–598): "SB ORDER 08/2025", postmark "7 MAY 2025", keyword (64 px) "Internet Banking से certificate download". Bottom band y 660–990: `system-screen-icon` (x 420–700), ink arrow x 740–1100, drawn certificate sheet (white, red seal, ₹) x 1140–1400 with term beside it x 1440–1800: "Interest Certificate" Inter Bold 56 / "ब्याज प्रमाणपत्र" 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | blank order card + certificate sheet present |
| 0.84 | — | — | type "Interest Certificate"; 1.34 fade Hindi |
| 3.66 | — | — | type "SB ORDER 08/2025" |
| 5.64 | — | — | stamp postmark "7 MAY 2025" |
| 8.06 | — | — | fade keyword line |
| 8.68 | — | — | pop screen icon |
| 11.52 | — | — | draw arrow screen → certificate; pulse certificate |

## s211
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · deployed a week before the order; current or previous financial year.
Layout: top y 180–540: ink track x 240–1680 (y 380); pin right x 1420 "7 May 2025" Inter Bold 56 + "SB Order 08/2025" grey 40; pin left x 500 "30 April 2025" + "deploy" grey; amber bracket between pins (y 320) "एक हफ़्ता पहले" Hindi 48. Bottom y 620–960: two white cards x 160–900 and x 1020–1760, Hindi 56, green ticks.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | track + right pin (7 May 2025 · SB Order 08/2025) present |
| 1.12 | — | — | pop left pin "30 April 2025" |
| 1.90 | — | — | draw bracket; fade "एक हफ़्ता पहले" |
| 3.32 | — | — | fade "deploy" under left pin |
| 4.98 | — | — | left card "चालू financial year" |
| 7.62 | — | — | right card "पिछला financial year" |
| 9.32 | — | — | draw both ticks (stagger 0.2) |

## s212
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · where to find it; then ATM charges and the circular.
Layout: left x 120–900, y 200–900: drawn browser panel (white, ink frame, sand menu bar with tabs "Accounts" and two blank tabs), dropdown below "Accounts" listing "Interest Certificate" (Inter 48). Right x 980–1800: `atm-card` scale 0.9 (y 220–560), title "ATM Charges" Inter Bold 72 / "ATM शुल्क" 48 (y 640–720), `round-postmark` (centre 1540, 860) "30 OCT 2025" with label "Directorate circular" Inter 44 / "निदेशालय का परिपत्र" 36 left of it.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | browser panel present; highlight "Accounts" tab |
| 1.70 | — | — | slide dropdown down; type "Interest Certificate" |
| 2.82 | — | — | highlight option |
| 5.33 | — | — | pop `atm-card`; type "ATM Charges"; 5.83 fade Hindi |
| 6.97 | — | — | fade "Directorate circular"; 7.47 Hindi |
| 8.85 | — | — | stamp postmark "30 OCT 2025" |

