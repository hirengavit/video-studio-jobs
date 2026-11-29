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

## s035
Continues: s034
Section label: PART 2 · FEES
In: cut · wide · ₹50, including GST, on the last working day of the financial year.
Layout: as s034 `#amc`; right card: "₹50" y 460–640 with `rupee-stack` scale 0.5 at x 1560; GST chip y 660–780; FY lines y 800–960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | stamp + condition carried |
| 0.56 | | — | slide right card; pop "₹50" 160 px red bold; draw rupee-stack |
| 1.12 | | — | fade "कटते हैं" 48 px |
| 3.64 | | — | pop chip "GST समेत" 52 px (GST bold) |
| 4.14 | | — | fade "(वस्तु एवं सेवा कर)" 36 px |
| 6.32 | | — | fade "Financial Year" 48 px bold; 6.82 "वित्तीय वर्ष" 36 px |
| 7.52 | | — | fade "का आख़िरी working day" 48 px |
| 8.52 | | — | highlight words "आख़िरी working day" |

## s036
Continues: no
Section label: PART 2 · FEES
In: cut · wide · also on silent accounts; the chain charge → zero balance → closed → notice.
Component: cause-chain — four cards (4th yellow, lands in s037); icons rupee-stack, empty balance bar, closed `passbook`, envelope; bottom note strip reused in s037.
Layout: top row y 150–270: chip "Maintenance Charge ₹50" x 120–700 (anchor) + term chip x 760–1800; four cards 380×440 x 120–1800 (gap 60, red arrows), y 310–750; note strip y 790–990.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | anchor chip "Maintenance Charge ₹50" on screen |
| 0.60 | | — | slide term chip "Silent Accounts पर भी लागू" 52 px (term bold) |
| 1.10 | | — | fade "निष्क्रिय खाते" 38 px |
| 3.04 | | — | slide up card 1: rupee icon, "₹50 कटा" 52 px |
| 4.08 | | — | draw arrow 1 |
| 4.54 | | — | slide up card 2: "Balance शून्य"; count "₹0" from 50 to 0 (dur 0.8) |
| 5.92 | | — | draw arrow 2 |
| 6.86 | | — | slide up card 3: passbook, "खाता अपने-आप बंद" |
| 7.82 | | — | pulse card 3 |

## s037
Continues: s036
Section label: PART 2 · FEES
In: cut · wide · the holder is told; not on the Basic Savings Account; different from the ATM card charge. Sub-shots: `#chain` 0, `#atm` 7.84.
Layout: `#atm`: left card x 120–860, y 300–800 (term + "₹50"); "≠" 120 px at x 960; right x 1060–1800: `atm-card` scale 0.9 (540×342) y 300–640, labels y 680–800; bottom line y 870–960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | chain carried |
| 0.68 | | — | draw arrow 3 |
| 2.20 | | — | slide up card 4 (yellow): envelope, "खाताधारक को सूचना" |
| 4.76 | | — | reveal note strip: "Basic Savings Account पर ये charge नहीं लगता" 48 px |
| 6.50 | | — | underline words "नहीं" |
| 7.84 | | — | shot `#atm`: left card "Account Maintenance Charge" 48 px bold / "खाता रखरखाव शुल्क" 40 px / "₹50" |
| 8.32 | | — | slide from right atm-card; fade "ATM Card Maintenance Charge" 46 px bold; pop "≠" |
| 8.82 | | — | fade "एटीएम कार्ड रखरखाव शुल्क" 40 px |
| 10.94 | | — | fade "दोनों अलग-अलग charge हैं" 48 px |

