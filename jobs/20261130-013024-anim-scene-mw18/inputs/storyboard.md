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

## s011
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · the key difference: scheme rules give the right, the order gives the method; MSSC example.
Component: compare-cards — drop the two labelled facts; one big Hindi body line per card (a second line slot for s012); replace the takeaway with a sand example strip split under the two cards.
Layout: heading y 150–220; left card x 120–900, right card x 1020–1800, y 250–640 (red band left, yellow band right, VS disc at 960); example strip x 120–1800, y 670–990 (chip "उदाहरण" + "MSSC" at left x 140–520; halves x 560–1160 and x 1200–1780).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.16 | static | — | fade heading "सबसे ज़रूरी फर्क" 60 px red |
| 1.92 | | — | slide up left card "Scheme Rules"; 2.42 "योजना के नियम" |
| 3.28 | | — | words "हक़ देते हैं" 60 px |
| 4.22 | | — | slide up right card "SB Order"; 4.72 "बचत बैंक आदेश"; pop VS |
| 5.88 | | — | words "लागू करने का तरीका" 56 px; 6.36 highlight "लागू" |
| 7.80 | | — | reveal strip; fade chip "उदाहरण" 40 px |
| 8.82 | | — | type "MSSC" 64 px bold; 9.32 "महिला सम्मान बचत पत्र" 38 px |
| 11.04 | | — | fade "Partial Withdrawal" 52 px bold (left half); 11.54 "आंशिक निकासी" |
| 12.44 | | — | fade "की इजाज़त" 44 px; draw green tick |

## s012
Continues: s011
Section label: PART 1 · READING AN ORDER
In: cut · wide · the order adds the Finacle method; it creates no new right.
Layout: as s011; right half of strip x 1200–1780 gets a small `finacle-screen` (scale 0.2) + text; second body lines in both cards at y 600.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | compare cards + MSSC example carried |
| 2.66 | | — | draw finacle-screen icon; fade "Finacle Procedure" 52 px bold |
| 3.16 | | — | fade "फिनैकल में काम का तरीका" 44 px |
| 6.68 | | — | fade "नया हक़" 48 px, right card line 2 |
| 7.12 | | — | strike "नया हक़" (slate); slate cross |
| 8.22 | | — | pulse "हक़ देते हैं" (left card) |
| 8.52 | | — | fade "पहले से scheme में" 48 px, left line 2; draw green tick |

## s013
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · Regulation 180's exact words, highlighted phrase by phrase.
Component: quote-card — source label "Regulation 180 · Post Office Regulations, 2024"; three Georgia lines; postmark "REG. 180"; sand gist panel.
Layout: card x 160–1760, y 150–780: source label y 190 (red Inter 40); Georgia 48 px lines y 300/370/440 (x 220–1480): "The Director General issues procedural guidelines" / "and administrative instructions for savings schemes" / "in accordance with Central Government instructions."; postmark centre (1620, 330) r 110; gist panel y 560–760. Exam strip y 820–990 (s014).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card with source label on screen |
| 0.28 | | — | stamp postmark "REG. 180" |
| 1.60 | | — | fade the three Georgia lines |
| 1.76 | | — | highlight words "savings schemes" |
| 3.12 | | — | highlight words "Director General" |
| 4.46 | | — | highlight words "procedural guidelines" |
| 6.80 | | — | highlight words "administrative instructions" |

