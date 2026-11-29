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

## s300
Continues: s299
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · block 2 (rows 6–10) swaps into the same strips; then "tell counter work from automatic work".
Layout: as s299. Rows swap in place (`swap`, same positions):
6 "NEFT / RTGS" / "counter के बाहर के"
7 "Standing instructions" / "स्थायी निर्देश"
8 "NACH" / "NACH से लेनदेन"
9 "Cheque clearing" / "चेक क्लियरिंग"
10 "PLI – POSB" / "PLI और POSB के बीच लेनदेन"
Bottom surface strip x 120–1800, y 890–1000: "counter का काम" · "≠ automatic काम (CPRC)" · "— अलग पहचानिए", Hindi 48.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried rows 1–5 |
| 1.70 | | — | row 1 swap → row 6; band row 6 |
| 2.60 | | — | row 2 swap → 7 |
| 3.20 | | — | row 3 swap → 8 |
| 3.80 | | — | row 4 swap → 9 |
| 4.40 | | — | row 5 swap → 10; strip fade |
| 4.72 | | — | "counter का काम" words |
| 6.34 | | — | "≠ automatic काम (CPRC)" words |
| 7.38 | | — | "अलग पहचानिए" words; underline "अलग" |

## s301
Continues: no
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · three more points; point 1: entries from account transfer, SOL merger or closure show in Finacle, not necessarily in the PO/CPRC DTR.
Layout: title "तीन और बातें" Hindi 56 red (960, 195). Three row cards x 120–1800: #r1 y 240–470, #r2 y 490–720, #r3 y 740–970, dashed outline until used, red badges 1–3 at x 190. Text from x 260: line A at row top +85 (46 px, terms Inter Bold), line B at +165 (44). `finacle-screen` (scale 0.3) at x 1480–1750, y 260–430 in #r1.
Row 1 A: "Account transfer" · "SOL merger" · "SOL closure" · "से बनी entries"; B: "Finacle में दिखती हैं ✓" · "post office / CPRC के DTR में:" · "ज़रूरी नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | title typed; dashed rows + badges |
| 1.36 | | — | #r1 color white; 1.86 "Account transfer" fade |
| 3.76 | | — | "SOL merger" fade |
| 6.00 | | — | "SOL closure" fade; 6.80 "से बनी entries" words |
| 8.00 | | — | finacle-screen pop; "Finacle में दिखती हैं" words; green tick draw 9.40 |
| 10.18 | | — | "post office / CPRC के DTR में:" words |
| 13.61 | | — | "ज़रूरी नहीं" stamp (ink bold) |

