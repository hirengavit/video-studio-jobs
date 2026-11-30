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

## s308
Continues: s307
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · all POSB TDS centrally at CPRC from 1 Dec 2025; then the exact text of the four sections.
Layout: #order: keyword line "POSB का सारा TDS → centrally CPRC में"; label row "लागू: 1 December 2025 से" (amber bold).
Shot #doc: document card group #doc x 160–1760, y 300–640 (white, #ead9a8 border): Georgia 46 "TDS under Sections 194A, 194H, 194EE and 194N" (y 390) / "accounted at CPRC from 1 December 2025" (y 450); source Inter 34 grey "SB Order 16/2025" (y 520); Hindi 38 "सार (gist): 1 December 2025 से, इन चार sections का POSB TDS CPRC में दर्ज" (y 590).
shots: [[0,'#order'],[10.42,'#doc']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried card |
| 0.72 | | — | "POSB का सारा TDS," words |
| 4.18 | | — | "→ centrally CPRC में" words; 4.92 highlight "CPRC" |
| 8.12 | | — | label row stamp |
| 10.42 | | — | #doc card; Georgia line 1 reveal (from left, 0.8) |
| 11.82 | | — | line 2 reveal |
| 12.70 | | — | source fade; 13.20 gist fade |

## s309
Continues: s308
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · highlight the section numbers; counter and agent-commission TDS reverse out of local accounting.
Layout: #doc moves up by [0, −150] (to y 150–490). Shift diagram y 510–820: left white box x 120–760: header "local accounting" Inter Bold 48 (y 570); "Counter का TDS" 44 (y 660); "Agent commission का TDS" 44 (y 740). Red arrow x 790–1110 at y 665, label above "अपने-आप reverse" Hindi 44. Right box x 1130–1800 (s310). Bottom surface strip y 840–1000 (s310).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried document card |
| 0.34 | | — | highlight "194A, 194H, 194EE and 194N" (words) |
| 1.98 | | — | #doc move [0,−150] (soft); left box fade |
| 2.52 | | — | "Counter का TDS" words |
| 4.96 | | — | "Agent commission का TDS" words |
| 6.78 | | — | header "local accounting" fade |
| 8.52 | | — | arrow draw (0.9) |
| 9.40 | | — | "अपने-आप reverse" words |

## s310
Continues: s309
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · at CPRC they are recorded through RSAO-POSB IT TDS; only the place of accounting changes.
Layout: as s309. Right box (white, red border): "CPRC" Inter Bold 72 red (y 600); "RSAO-POSB IT TDS" Inter Bold 48 (y 690); "से दर्ज" Hindi 44 (y 760). Strip line 1 "सिर्फ accounting की जगह बदली" 46 (y 895); line 2 "न नया tax कटता" · "न depositor का tax हक़ बदलता" 46 (y 965).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried |
| 0.36 | | — | right box fade; "CPRC" pop |
| 2.18 | | — | "RSAO-POSB IT TDS" type |
| 5.86 | | — | "से दर्ज" fade |
| 7.08 | | — | strip fade; line 1 words |
| 8.92 | | — | highlight "जगह" |
| 9.66 | | — | "न नया tax कटता" words |

