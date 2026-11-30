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

## s136
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · For a girl's account the guardian writes that the money is for her use and welfare, and she is alive.
Layout: left `person-icons` #guardian scale 2 at (420, 820) and `consent-form-sheet` 0.8 at (720, 640). Right white card x 900–1800, y 200–940: "Guardian" bold 60 + "अभिभावक" 44; "लिखकर देता है" 52; tick row 1 y 600 "पैसा बालिका के उपयोग और भलाई के लिए"; tick row 2 y 780 "बालिका जीवित है".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | guardian icon + right card shown with "बालिका के खाते में" 44 |
| 1.56 | — | — | "Guardian" pop; Hindi fade 2.0 |
| 1.84 | — | — | form sheet pop; "लिखकर देता है" words |
| 3.78 | — | — | row 1 words; tick draw 7.14 |
| 8.16 | — | — | row 2 words; tick draw 8.94 |

## s137
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · SB Order 02/2025 of 17 March 2025 gave this in Finacle from 7 March 2025.
Layout: `sb-order-card` scale 0.85 centred x 960, y 170–646; keyword "MSSC 40% निकासी". Lower strip x 120–1800, y 720–970: `finacle-screen` 0.35 at left (x 200–515), "Finacle में सुविधा" 56 x 600; `round-postmark` "7 Mar 2025 से" at (1580, 845).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | order card drawn |
| 1.56 | — | — | "SB ORDER 02/2025" type |
| 3.20 | — | — | postmark "17 Mar 2025" stamp; keyword 5.0 |
| 7.42 | — | — | Finacle icon pop; line words |
| 8.80 | — | — | "7 Mar 2025 से" stamp; hold |

## s138
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · The order gave no second withdrawal, changed no 1-year rule; the right is the scheme's.
Layout: top white card x 120–1800, y 180–520, two rows 56 px: "दूसरी निकासी" y 290, "1 साल की शर्त बदली" y 430 (both struck slate later). Bottom two cards y 580–960: left x 120–900 red header "हक़" + "Scheme (paragraph 7)" 56; right x 1020–1800 sand header "Order 02/2025" + "सिर्फ system में रास्ता" 52.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top card shown, "इस order ने नहीं दिया" grey 40 label |
| 0.54 | — | — | row 1 words; strike 1.64 |
| 2.12 | — | — | row 2 words; strike 3.84 |
| 4.64 | — | — | left card pop |
| 6.72 | — | — | right card pop; highlight "system" 7.42 |

