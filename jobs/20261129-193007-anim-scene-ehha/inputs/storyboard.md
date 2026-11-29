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

## s019
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · six reading steps (block 1: steps 1–3 on the left), detail on the right; step 1 = number and year.
Layout: left column x 120–780: heading y 150–220; three step rows 220 tall from y 260 (red badge 80 px + Hindi 46 px, terms bold); right detail x 860–1800. Step 1 detail: two `sb-order-card`s scale 0.6 (840×336) x 900–1740, y 200–536 and y 616–952.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.44 | static | — | fade heading "order पढ़ने के छह कदम" 54 px red |
| 3.62 | | — | slide row 1: badge "1", "पूरा number और साल"; highlight row |
| 6.77 | | — | pop card A "SB ORDER 05/2024", postmark "2024" |
| 9.33 | | — | highlight words "05" (card A) |
| 10.78 | | — | pop card B "SB ORDER 05/2025", postmark "3 APR 2025", keyword "nomination fee हटी" |
| 13.11 | | — | highlight words "05" (card B) |
(The material gives no date or subject for 05/2024; its postmark shows the year only.)

## s020
Continues: s019
Section label: PART 1 · READING AN ORDER
In: cut · wide · same number, different subjects; step 2: subject and paragraphs.
Layout: as s019; step 2 detail: ink page icon x 870–1180, y 260–700 (ruled lines, two paragraph blocks); three question chips x 1240–1800 at y 260 / 480 / 700 (180 tall).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | step 1 + both cards carried |
| 0.81 | | — | pop big red "≠" between cards (x 1320, y 576); fade keyword "अलग विषय" on card A |
| 1.78 | | — | slide row 2: badge "2", "विषय और लागू paragraphs"; highlight moves |
| 2.91 | | — | out both cards + ≠; draw page icon |
| 5.19 | | — | highlight two paragraph blocks on the page |
| 6.28 | | — | pop chip "कौन सी scheme?" 54 px |
| 7.98 | | — | pop chip "कौन सा खाता?" |
| 9.06 | | — | pop chip "कौन सा लेनदेन?" |

## s021
Continues: s020
Section label: PART 1 · READING AN ORDER
In: cut · wide · step 3 effective date vs issue date; then block 2 (steps 4–6) begins with attachments.
Layout: as s020. Step 3 detail: two `round-postmark`s r 150 at (1080, 470) and (1620, 470), centre words, labels beneath y 680. Block 2: steps 1–3 collapse to a green chip "1–3 ✓" under the heading; rows 4–6 take the same slots. Step 4 detail: two doc-sheet icons x 870–1040 at rows y 220–560 / 600–940, text x 1080–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | steps 1–2 + chips carried |
| 1.01 | | — | slide row 3: "Effective Date" 50 px bold; out chips + page; stamp right postmark "लागू" |
| 1.51 | | — | fade "प्रभावी तिथि" 40 px (row 3) |
| 2.81 | | — | stamp left postmark "जारी"; fade label "जारी होने की तारीख" 40 px |
| 4.53 | | — | pop "≠" between postmarks; 4.97 fade "अलग हो सकती है" 46 px |
| 6.16 | | — | out rows 1–3; pop chip "1–3 ✓"; slide row 4: badge "4", "साथ लगे documents" |
| 8.36 | | — | out postmarks; draw both doc-sheet icons |

