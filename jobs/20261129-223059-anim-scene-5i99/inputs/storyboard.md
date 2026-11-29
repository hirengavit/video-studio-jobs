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

## s048
Continues: s047
Section label: PART 2 · FEES
In: cut · wide · in force from the notification date, not the order date; then "the fee went, the work did not". Sub-shots: `#gazette` 0, `#form` 7.96.
Layout: `#form`: label y 160–210; `consent-form-sheet` scale 1.25 (525×700) x 160–685, y 230–930, header band blank until s049; caption y 940–990. Right x 800–1800: row 1 y 220–400, row 2 y 440–600, row 3 y 640–960 (two ticked lines + pill).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | Gazette + order carried |
| 2.04 | | — | pop pill "सबको भेजा" + envelope (x 1380–1760, y 780–860) |
| 4.92 | | — | fade "लागू" 44 px green under the Gazette postmark; draw green tick |
| 6.42 | | — | fade "लागू" 44 px beside the order postmark |
| 7.06 | | — | strike that "लागू" (slate); slate cross |
| 7.96 | | — | shot `#form`: draw form sheet; fade row 1 "Nomination Fee" 52 px bold |
| 8.24 | | — | strike "Nomination Fee" (slate); fade "हटी" 48 px |
| 8.96 | | — | words row 2 "काम नहीं हटा" 52 px; 9.36 underline "नहीं" |
| 10.01 | | — | fade row 3 "Nomination की request लेना" 46 px; draw green tick |
| 12.51 | | — | fade "उसे दर्ज करना" 46 px; draw green tick |

## s049
Continues: s048
Section label: PART 2 · FEES
In: cut · wide · still required; the General Rules form is GSPR-10.
Layout: as s048 `#form`.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | form screen carried |
| 0.61 | | — | pop green pill "अब भी ज़रूरी" 46 px (row 3) |
| 1.76 | | — | fade label "General Rules का form" 44 px above sheet |
| 3.40 | | — | fade caption "nomination करना · बदलना · cancel करना" 40 px |
| 7.25 | | — | type "GSPR-10" 72 px white bold on the header band |
| 7.75 | | — | fade "नामांकन का form" 36 px pale yellow under it |
| 9.97 | | — | pulse form sheet |

## s050
Continues: no
Section label: RECAP · PARTS 1–2
In: fade · wide · recap envelope, screen A (points 1–3).
Component: recap-card — seal "5"; flap title "भाग 1–2"; rows: English term bold 54 px + Hindi 40 px (x 220–900), yellow pill with the fact in Hindi 44 px (x 960–1640), green tick x 1700. Before the rows, the body holds the line "ज़रूरी बातें, एक बार फिर" centred.
Layout: envelope x 160–1760, y 140–990; flap y 140–360 (kicker "RECAP · दोहराव" 40 px amber, title 56 px red), seal at (960, 360); rows 190 tall from y 400.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | envelope with flap, kicker, title, seal |
| 2.92 | | — | fade "ज़रूरी बातें, एक बार फिर" 56 px (body centre) |
| 6.00 | | — | out that line |
| 6.22 | | — | row 1 "SB Order"; 6.72 "बचत बैंक आदेश" |
| 7.56 | | — | pop pill "scheme के हक़ को लागू करने का निर्देश" |
| 10.32 | | — | draw green tick row 1 |

