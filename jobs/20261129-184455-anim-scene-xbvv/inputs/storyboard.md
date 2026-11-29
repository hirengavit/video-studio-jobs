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

## s200
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · SSA family limit: extra accounts closed; usual limit 2 girls per family.
Layout: "SSA" Inter Bold 72 + "सुकन्या समृद्धि खाता" 40 header left (x 160, y 200–300). Main white card x 160–1760, y 360–960: left half "आम सीमा: एक परिवार में 2 बालिकाएँ" with two `person-icons` #child copies (scale 1.3, x 300–620, y 520–820); right half: slate box "सीमा से ज़्यादा खुले SSA खाते → बंद" (x 960–1700, y 440–640); rows for exceptions come in s201.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | header + card on |
| 0.30 | — | — | fade "परिवार की सीमा से ज़्यादा खुले SSA खाते" in slate box |
| 4.01 | — | — | fade "→ बंद"; slate cross |
| 6.32 | — | — | fade "आम सीमा" |
| 7.63 | — | — | pop two #child icons (stagger 0.25) |
| 9.05 | — | — | count "2"; fade "बालिकाएँ"; highlight |

## s201
Continues: s200
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · exception for twins/triplets in the first 2 birth orders; affidavit + birth certificates.
Layout: as s200; right half below slate box, green-edge box y 680–940: "छूट: जुड़वाँ या तीन बच्चे — पहले 2 birth orders में" 44; chips "Affidavit / शपथ-पत्र" and "Birth certificates / जन्म प्रमाण-पत्र" (Inter Bold 44, Hindi 34).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s200 screen |
| 0.00 | — | — | slide green box; words "जुड़वाँ या तीन बच्चे — छूट" |
| 2.06 | — | — | fade "पहले 2 birth orders में"; underline "पहले 2" |
| 5.22 | — | — | pop chip "Affidavit" (guardian का); 5.72 Hindi |
| 6.88 | — | — | pop chip "Birth certificates"; 7.38 Hindi |

## s202
Continues: s201
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · first birth already 2+ girls → no extra account for the second birth's girl; then (sub-shot) the part's trap: NSS ≠ NSC.
Sub-shots: `#ssa` 0.00, `#trap` 8.14.
#ssa: s201 layout plus a slate line in the left half under the icons (x 200–920, y 840–950, two lines, 40 px): "पहले जन्म में ही 2+ बालिकाएँ" / "→ दूसरे जन्म की बालिका: extra खाता नहीं".
#trap: exam-trap component: banner y 170–380 "NSS ≠ NSC"; two cards (x 160–940, 980–1760, y 440–860): left "NSS" Inter Bold 96 / "National Savings Scheme" 44 / "राष्ट्रीय बचत योजना" 36 (this part); right (yellow border) "NSC" / "National Savings Certificate" / "राष्ट्रीय बचत पत्र" (s203). No remember bar.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s201 screen |
| 0.01 | — | — | fade slate line part 1 "पहले जन्म में ही 2+ बालिकाएँ" |
| 4.19 | — | — | fade part 2 "दूसरे जन्म की बालिका: extra खाता नहीं"; slate cross |
| 8.14 | — | — | shot #trap: banner on |
| 9.10 | — | — | words "NSS ≠ NSC" |
| 10.58 | — | — | slide left card "NSS" |
| 12.36 | — | — | words "National Savings Scheme"; 12.86 Hindi |

