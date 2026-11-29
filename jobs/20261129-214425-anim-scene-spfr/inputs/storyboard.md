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

## s303
Continues: s302
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · point 3 (MSSC quarterly interest at closure); then the daily check: where data reaches APT.
Layout: shot #three = s301 with #r3: "MSSC" (Inter Bold) · "का quarterly ब्याज" · "→ closure पर दर्ज".
Shot #daily: title "रोज़ की जाँच" Hindi 56 red (960, 195). Lane A y 260–560, lane B y 630–930; per lane box 1 x 120–640, box 2 x 720–1260 (white, red arrows between); shared red stamp box x 1340–1800, y 260–930: "APT" Inter Bold 140 white, Hindi pale yellow 44 "यहाँ data आता है". Lane A box 1: small ink building + "Departmental office" Inter Bold 48 / "का CBS data" 44; box 2: `finacle-screen` (scale 0.35) + "Finacle day-end के बाद" 44.
shots: [[0,'#three'],[5.38,'#daily']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried rows 1–2; #r3 color white |
| 0.57 | | — | "MSSC" pop; 1.88 "का quarterly ब्याज" words |
| 2.88 | | — | "→ closure पर दर्ज" words; 4.05 highlight "closure" |
| 5.38 | | — | #daily; title typed |
| 6.96 | | — | box A1 fade; building draw; "Departmental office" pop |
| 8.56 | | — | "का CBS data" fade |
| 9.60 | | — | arrow A1 draw (0.5) |

## s304
Continues: s303
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · Finacle day-end → APT; BO data after BO CBS end-of-day; then each PO's daily matching.
Layout: #daily = s303. Lane B box 1: small BO building + "BO" Inter Bold 64 / "का data" 44; box 2: "BO CBS end-of-day के बाद" 44.
Shot #po: title "हर post office · रोज़" Hindi 56 red (960, 195). Four white step cards y 260–660: x 120–510, 550–940, 980–1370, 1410–1800; red badges 1–4; icon y 290–420; English Inter Bold 44 y 490/540; Hindi 44 y 610; red arrows between. Surface SBCO strip x 120–1800, y 710–990 (from s306). Card 1: `rupee-stack` + "POSB receipts" / "+ payments" / "रोज़ मिलाना".
shots: [[0,'#daily'],[8.42,'#po']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | box A2 fade; finacle-screen pop; "Finacle day-end के बाद" words |
| 1.32 | | — | arrow A2 draw |
| 1.60 | | — | APT box pop; "APT" stamp; Hindi 2.48 |
| 3.80 | | — | box B1 fade; "BO" pop; 4.44 "का data" |
| 5.12 | | — | arrow B1; box B2; 5.92 "BO CBS end-of-day के बाद" words |
| 7.66 | | — | arrow B2 draw into APT |
| 8.42 | | — | #po; title typed; card 1 fade; rupee-stack pop |
| 10.04 | | — | "POSB receipts" fade; 11.70 "+ payments" |
| 11.96 | | — | "रोज़ मिलाना" words |

## s305
Continues: s304
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · look in the DTR, using three GLIT 2.0 reports.
Layout: #po as s304. Card 2: `registered-list-sheet` (scale 0.4, band "DTR") + "DTR" Inter Bold 56 / "में देखना" 44. Card 3: "GLIT 2.0" Inter Bold 56 / "की reports" 40; three sand chips stacked inside (y 520–650, Inter Bold 44): "consolidated", "detailed", "GL-wise" (card 3 icon zone holds "GLIT 2.0" instead of an icon).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | arrow 1→2 draw; card 2 fade |
| 0.60 | | — | sheet pop; "DTR" pop |
| 1.60 | | — | "में देखना" fade |
| 3.10 | | — | arrow 2→3; card 3 fade; "GLIT 2.0" type (to 4.6); "की reports" fade 5.1 |
| 5.62 | | — | chip "consolidated" pop |
| 6.72 | | — | chip "detailed" pop |
| 8.58 | | — | chip "GL-wise" pop |

