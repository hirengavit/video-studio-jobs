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

## s180
Continues: s179
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · the order card moves left; NSS-92 rate strip: 7.5% before the date.
Layout: order card to left column (x 120–820, scale 0.55, centre y 330). Right panel x 880–1800: two rate strips, NSS-92 (y 460–640) and NSS-87 (y 700–880, s181). Each strip: label "NSS-92" Inter Bold 56 at x 880; bar x 1100–1800 split at x 1450 (left "1 Oct 2024 से पहले", right "उसके बाद"). Keyword under card y 640 "कानूनी बदलाव" 50.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | order card full centre |
| 0.00 | — | — | move order card to left column (spring soft) |
| 0.88 | — | — | fade keyword "कानूनी बदलाव" under it |
| 2.52 | — | — | fade label "NSS-92"; draw bar outline |
| 4.78 | — | — | grow left segment (sand); count "7.5% सालाना" inside |
| 7.10 | — | — | fade caption "1 Oct 2024 से पहले की अवधि" above segment; highlight "पहले" |

## s181
Continues: s180
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · after that zero; NSS-87 too; not just the second irregular account.
Layout: as s180; note line at y 940 x 880–1800: "सिर्फ दूसरे अनियमित खाते की बात" 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s180 screen |
| 1.06 | — | — | grow right segment (slate); fade "0%" Inter Bold 56 |
| 2.12 | — | — | fade "NSS-87" label; draw its bar |
| 5.72 | — | — | grow NSS-87 bar full (slate) "0%" — (no pre-date segment) |
| 7.92 | — | — | fade note line |
| 11.12 | — | — | strike note (slate); hold to cut |

## s182
Continues: s181
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · every NSS balance 0%; then (sub-shot) the temporary arrangement for several NSS-87 accounts.
Sub-shots: `#rates` 0.00, `#table` 3.73.
#table: table card x 120–1800, y 170–960. Title row y 170–270: "एक से ज़्यादा NSS-87 खाते · अस्थायी व्यवस्था" 48 + `round-postmark` at right (1690, 220, scale 0.55) "30 SEP 2024 तक" (s183). Red header y 270–370: "Case / स्थिति" · "पहला खाता" · "दूसरा खाता / आगे", columns x 120–760 / 760–1180 / 1180–1800. Grey line under header y 400 "हर साल की अनुमति वाली combined जमा के अधीन" 34. Rows 170 px from y 430.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | rates screen; big chip "हर NSS balance = 0%" stamps at y 940 over the struck note area (note goes out at 0.00) |
| 1.86 | — | — | pulse "0%" chip |
| 3.73 | — | — | shot #table: card + title on |
| 4.77 | — | — | highlight "NSS-87" in title |
| 8.15 | — | — | underline "अस्थायी" |
| 8.87 | — | — | draw header row |

