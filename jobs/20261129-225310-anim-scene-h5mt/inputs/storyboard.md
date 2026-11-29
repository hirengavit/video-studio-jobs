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

## s186
Continues: s185
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · case 3: third onward no interest, principal back; 200 bps = 2 percentage points.
Layout: as s185. The 200 bps meaning is shown in place: row 1 col 3 "+ 200 basis points" (#r1c3) swaps to "+ 2 percentage points", with a camera focus on that cell.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | table rows 1–3 labels |
| 0.00 | — | — | words row 3 col 3 "तीसरे और आगे: ब्याज नहीं" |
| 3.64 | — | — | fade "principal वापस" beneath; draw green tick by "वापस" |
| 5.30 | {on:'#r1c3', zoom 1.08} | — | band to row 1; highlight "200 basis points" |
| 6.96 | — | — | swap "+ 200 basis points" → "+ 2 percentage points" |
| 8.96 | return to 1.00 by 9.50 | — | hold |

## s187
Continues: s186
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · extra deposits refunded without interest; from the same date, accounts 1 and 2 too get no interest.
Layout: as s186; amber strip replaces grey "combined" line row (y 380–420): "Extra जमा: बिना ब्याज लौटाई" 40; postmark stamp over cols 2–3 (centre 1480, 690, scale 0.9) "1 OCT 2024 से 0%".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | full table |
| 0.00 | — | — | swap grey line → "Extra जमा: बिना ब्याज लौटाई जाती थी" |
| 1.40 | — | — | highlight "बिना ब्याज" |
| 4.42 | — | — | band off; strike rate cells rows 1–2 cols 2–3 (slate, stagger 0.15) |
| 5.42 | — | — | stamp round-postmark "1 OCT 2024 से 0%" |
| 8.50 | — | — | hold |

## s188
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · PPF: three situations; case 1: minor's account opened without a guardian.
Layout: left column x 120–600: "PPF" Inter Bold 96 + "लोक भविष्य निधि" 44 (y 200–330); three tabs (y 400, 560, 720; 480×130): "1 · guardian के बिना minor" · "2 · एक से ज़्यादा खाते" · "3 · NRI extension". Right card x 660–1800, y 200–940: case 1 age strip: track x 720–1740, y 520; segments "18 साल तक: POSA ब्याज" (sand, x 720–1200) → "फिर: PPF दर" (green-ink outline, x 1200–1740); tick "18" at 1200; caption below segments.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | "PPF" head on |
| 1.10 | — | — | fade three tabs (stagger 0.3) |
| 4.50 | — | — | tab 1 soft-yellow band; right card fades |
| 5.44 | — | — | words card head "guardian के बिना खुला minor का खाता" 48 |
| 8.40 | — | — | draw track; pop "18" |
| 9.80 | — | — | grow segment 1 "POSA ब्याज" |
| 11.60 | — | — | grow segment 2 "PPF दर" |

