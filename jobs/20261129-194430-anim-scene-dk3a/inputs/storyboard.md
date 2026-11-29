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

## s297
Continues: no
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · example: account in Chennai GPO, cash deposited at New Delhi GPO, entry in New Delhi GPO's DTR.
Layout: title "उदाहरण" Hindi 56 red (960, 195). Two white office cards y 250–720: #left x 140–860, #right x 1060–1780. Each: flat ink building (sand walls, red roof band, 3 px ink, 300×220) at card top; name Inter Bold 64 at y 590; sand pill y 640–700 ("Account SOL" left, "Transaction SOL" right). `passbook` (scale 0.5) beside the left building; `rupee-stack` (scale 0.6) beside the right one. DTR card x 1060–1780, y 760–990: red band "DTR · New Delhi GPO" Inter Bold 44 white; row "जमा" Hindi 48 + green tick. No photo (both buildings drawn alike).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | title typed |
| 0.83 | | — | #left fade; building draw (0.8); passbook pop |
| 1.45 | | — | "Chennai GPO" pop |
| 2.86 | | — | pill "Account SOL" fade |
| 3.39 | | — | #right fade; building draw |
| 4.31 | | — | "New Delhi GPO" pop |
| 5.65 | | — | rupee-stack slide (from right) |
| 6.77 | | — | pill "Transaction SOL" fade |
| 8.15 | | — | DTR card pop |
| 10.21 | | — | "जमा" words; 11.13 tick draw |

## s298
Continues: s297
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · some transactions are recorded centrally at CPRC Chennai.
Layout: shot #ex = s297. Shot #cprc: left perforated red stamp card x 120–700, y 170–580: "CPRC" Inter Bold 120 white (y 340), "Chennai" Inter Bold 56 white (y 420), Hindi pale yellow 44 "केंद्रीय रूप से दर्ज" (y 510). `system-screen-icon` (scale 0.9) centred (410, 740). Right table: red header band x 760–1800, y 170–300: "centrally दर्ज लेनदेन" Hindi bold white 52 (y 230), pale-yellow 38 "Automatic और दूसरे channels" (y 280). Rows (s299) grow beneath, y 310–870; bottom strip y 890–1000 kept free.
shots: [[0,'#ex'],[2.02,'#cprc']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried example; highlight "Transaction SOL" pill |
| 1.21 | | — | pulse right building |
| 2.02 | | — | #cprc: stamp card shown |
| 3.82 | | — | "CPRC" stamp |
| 5.54 | | — | "Chennai" fade; 6.38 Hindi fade |
| 7.40 | | — | header band reveal (from left); header text fade |
| 9.84 | | — | sub-line words; system-screen-icon pop |

## s299
Continues: s298
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · the list, block 1 (rows 1–5).
Layout: as s298 #cprc. Each row a white strip x 760–1800, 112 tall from y 310 (thin #ead9a8 rules): grey number 40 at x 800; English Inter Bold 44 at x 870 (row top +48); Hindi 36 (+94). Speaking row: band rect color #fde9a6, previous band back to #ffffff.
1 "Internet and Mobile Banking" / "इंटरनेट और मोबाइल बैंकिंग"
2 "IPPB – POSB" / "IPPB और POSB के बीच लेनदेन"
3 "ATM + charges" / "ATM लेनदेन और उसके charges"
4 "Annual interest" / "सालाना ब्याज"
5 "Annual maintenance charges" / "सालाना खाता रखरखाव शुल्क"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried stamp, icon, header |
| 0.58 | | — | row 1 reveal (from up) + band; Hindi fade 1.08 |
| 3.22 | | — | row 2 + band; Hindi 3.72 |
| 6.68 | | — | row 3 + band; Hindi 7.18 |
| 9.26 | | — | row 4 + band; Hindi 9.76 |
| 10.52 | | — | row 5 + band; Hindi 11.02 |

