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

## s006
Continues: s005
Section label: INTRODUCTION
In: cut · wide · year completes; then the lecture map: 15 parts in five groups, one group at a time. Sub-shots: `#cutoff` 0, `#map` 3.37.
Layout: `#map`: red stamp "15 / भाग" x 80–300, y 150–290; five sand tabs x 340–1840 (280 wide, gap 20), y 160–280: "भाग 1–2", "भाग 3–5", "भाग 6–10", "भाग 11–13", "भाग 14–15" 40 px; part rows below as separate white row cards x 120–1800, 128 tall from y 330 (gap 14): red number tile 96 px, English term 52 px bold, Hindi 40 px beneath.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | cut-off screen carried |
| 0.62 | | — | type "2025" 52 px after "31 December" |
| 1.12 | | — | pulse date chip |
| 3.37 | | — | shot `#map`: pop stamp, count "15" |
| 5.35 | | — | pop five tabs (stagger 0.12) |
| 6.97 | | — | color tab 1 #fde9a6 |
| 7.67 | | — | slide row "1 · SB Order कैसे पढ़ें" 54 px Hindi (term inline) |
Group 1 row 2 lands in s007. Each group replaces the last; finished tabs get a green tick.

## s007
Continues: s006
Section label: INTRODUCTION
In: cut · wide · groups 2 and 3 of the map.
Layout: as s006; rows stack from y 330 each group.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | tabs, row 1 carried |
| 1.06 | | — | slide row "2 · Fees"; 1.56 fade "शुल्क" |
| 2.40 | | — | out rows 1–2; draw green tick tab 1; color tab 2 #fde9a6 |
| 2.60 | | — | slide "3 · KYC and PAN"; 3.10 "केवाईसी और पैन" |
| 4.38 | | — | slide "4 · Paperless KYC"; 4.88 "काग़ज़-रहित केवाईसी" |
| 5.90 | | — | slide "5 · TDS"; 6.40 "स्रोत पर कर कटौती" |
| 7.40 | | — | out rows 3–5; tick tab 2; color tab 3 |
| 7.46 | | — | slide "6 · MSSC"; 7.96 "महिला सम्मान बचत पत्र" |
| 9.04 | | — | slide "7 · PM CARES for Children"; 9.54 "पीएम केयर्स (बच्चों के लिए)" |
| 10.82 | | — | slide "8 · Irregular Accounts and NSS"; 11.32 "अनियमित खाते और NSS" |
Map rows are an overview; each group holds until the next group's first word.

## s008
Continues: s007
Section label: INTRODUCTION
In: cut · wide · groups 3 (end), 4 and 5; all five tabs ticked by the end.
Layout: as s007.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | rows 6–8 carried; slide "9 · Internet Banking and ATM" |
| 0.50 | | — | fade "इंटरनेट बैंकिंग और एटीएम" |
| 2.02 | | — | slide "10 · Freezing"; 2.52 "खाते फ़्रीज़ करना" |
| 3.40 | | — | out rows 6–10; tick tab 3; color tab 4; slide "11 · Interest and Migration Corrections" |
| 3.90 | | — | fade "ब्याज और माइग्रेशन सुधार" |
| 4.74 | | — | slide "12 · Deceased Claims"; 5.24 "मृतक दावे" |
| 7.04 | | — | slide "13 · Accounting and TDS at CPRC"; 7.54 "CPRC में लेखा और TDS" |
| 9.44 | | — | out rows 11–13; tick tab 4; color tab 5; slide "14 · Forms, Terms, Aadhaar" |
| 9.94 | | — | fade "फ़ॉर्म, शब्दावली, आधार" |
| 13.74 | | — | slide "15 · The 2025 Register"; 14.24 "2025 के आदेशों का रजिस्टर" |

