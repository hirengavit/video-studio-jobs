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

## s001
Continues: no
Section label: INTRODUCTION
In: cut · wide · real 2025 orders already on the page; the topic "SB Orders" lands, then what it is.
Layout: left, three `sb-order-card`s scale 0.5 (700×280) fanned −4°/0°/+4° in x 120–860, y 330–850: "SB ORDER 01/2025" (postmark "1 JAN 2025"), "SB ORDER 05/2025" ("3 APR 2025"), "SB ORDER 17/2025" ("31 DEC 2025"), keyword lines blank. Right x 960–1800: key-term stamp y 170–520; term pair y 580–760; sand chip y 800–980.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | order-card stack on screen (hook: big red postmarks, readable numbers) |
| 1.12 | | — | stamp key-term card, "SB Orders" Inter Bold 120 px white |
| 1.62 | | — | fade "बचत बैंक आदेश" 56 px pale yellow |
| 3.32 | | — | words "Post Office Savings Bank" 60 px bold ink |
| 5.76 | | — | fade "डाकघर बचत बैंक के आदेश" 46 px |
| 8.14 | | — | slide up sand chip "Postal Directorate" 56 px bold |
| 8.64 | | — | fade "डाक निदेशालय" 44 px |
| 9.60 | | — | draw red arrow stamp → chip; fade "का निर्देश" 44 px beside chip |

## s002
Continues: s001
Section label: INTRODUCTION
In: cut · wide · what orders are about, then who gives the power to issue them. Sub-shots: `#scope` 0, `#authority` 5.48.
Layout: `#scope` = s001 frame; the right panel's lower half (y 580–980) is rebuilt. `#authority`: left red perforated stamp card x 120–860, y 200–940 (top half for the number, bottom for the regulation name); right x 1040–1800 the same three order cards fanned at scale 0.45, y 330–800, Hindi label above y 220.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s001 frame carried |
| 0.86 | | — | out the POSB pair, chip, arrow (0.3 s) |
| 1.14 | | — | words "Savings Schemes" 64 px bold (y 640) |
| 1.64 | | — | fade "बचत योजनाएँ" 46 px |
| 2.14 | | — | pop sand chip "चलाना" 52 px (x 960–1340, y 820–940) |
| 3.36 | | — | pop chip "प्रशासन" 52 px (x 1400–1800) |
| 5.48 | | — | shot `#authority`: order stack on screen |
| 5.84 | | — | fade "जारी करने का अधिकार" 52 px above stack |
| 7.80 | | — | slide from left stamp card; words "Post Office Regulations, 2024" 50 px white (y 760) |
| 8.30 | | — | fade "डाकघर विनियम, 2024" 44 px pale yellow |

## s003
Continues: s002
Section label: INTRODUCTION
In: cut · wide · the power comes from Regulation 180; then "the whole picture in two lines". Sub-shots: `#authority` 0, `#twolines` 3.91.
Layout: `#twolines`: heading y 150–220; full-width white card x 120–1800, y 250–900, two rows (y 270–530, y 600–860), each: red badge x 150, term box x 230–820, arrow x 840–960, Hindi box x 980–1780.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | `#authority` carried |
| 0.78 | | — | type "Regulation" 56 px + "180" 170 px white, top of stamp |
| 1.28 | | — | fade "विनियम 180" 48 px pale yellow |
| 2.38 | | — | draw red arrow stamp → order stack |
| 3.91 | | — | shot `#twolines`: card + heading "पूरी तस्वीर, दो lines में" 56 px red |
| 4.81 | | — | pop badges "1", "2" (stagger 0.2) |
| 6.07 | | — | slide row 1 term "Scheme Rules" 60 px bold |
| 6.57 | | — | fade "योजना के नियम" 44 px |
| 7.23 | | — | draw arrow; fade "जमाकर्ता का हक़" 56 px |

## s004
Continues: s003
Section label: INTRODUCTION
In: cut · wide · row 2 completes the pair; then the syllabus cut-off date as a key term. Sub-shots: `#twolines` 0, `#cutoff` 8.35.
Layout: `#cutoff`: Hindi line y 170–230; key-term stamp x 300–1620, y 290–600; rule line y 660–760; example row y 820–980 (filled in s005).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | two-lines card carried |
| 0.22 | | — | fade "तय करते हैं" 52 px (row 1, second line) |
| 2.06 | | — | slide row 2 term "SB Order" 60 px bold |
| 2.56 | | — | fade "बचत बैंक आदेश" 44 px |
| 4.12 | | — | draw arrow; words "staff, उस हक़ को counter पर" 50 px |
| 6.86 | | — | fade "कैसे लागू करे" 50 px |
| 7.30 | | — | highlight words "लागू" (soft yellow) |
| 8.35 | | — | shot `#cutoff`: fade "Syllabus में SB Orders की एक…" 50 px |
| 11.03 | | — | stamp key-term "Cut-off Date" 110 px white |
| 11.53 | | — | fade "कट-ऑफ़ तिथि" 56 px pale yellow |

## s005
Continues: s004
Section label: INTRODUCTION
In: cut · wide · the cut-off rule, then the 2026 example (date left, exam right; time flows left → right).
Layout: rule line centred y 700; example row y 820–980: left postmark chip x 220–900 (`round-postmark` r 70 + date text), arrow x 920–1080, right chip x 1100–1700 "2026 का exam".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | key term "Cut-off Date" carried |
| 0.10 | | — | fade "exam वाले साल से पहले वाले साल की" 50 px |
| 2.66 | | — | type "31 December" 72 px bold red |
| 3.24 | | — | highlight "31 December" |
| 3.80 | | — | slide from right chip "2026 का exam" 56 px |
| 6.96 | | — | draw arrow (left chip slot → exam chip) |
| 8.10 | | — | pop left chip: stamp postmark; type "31 December" 52 px |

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

## s009
Continues: no
Section label: PART 1 · READING AN ORDER
In: wipe (from right) · wide · what an SB Order can do: five jobs, built one by one.
Layout: heading y 150–230; left `sb-order-card` scale 0.55 (770×308) x 120–890, y 380–688, number line "SB ORDER" only (no number), postmark empty; right x 960–1800 five rows 136 tall from y 270: ink icon tile 96 px + Hindi 46 px. Thin ink connectors card → each row.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | order card on screen |
| 1.14 | | — | words heading "एक SB Order क्या-क्या कर सकता है" 56 px |
| 4.02 | | — | pop envelope-fan icon; words "Government notification सबको भेजना"; draw connector; highlight row |
| 7.78 | | — | pop gear-arrow icon; words "procedure में बदलाव"; draw connector; highlight moves to row 2 |

## s010
Continues: s009
Section label: PART 1 · READING AN ORDER
In: cut · wide · rows 3–5 complete the list.
Layout: as s009.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card + rows 1–2 carried |
| 0.24 | | — | pop plus-star icon; words "नई सेवा शुरू करना"; connector; highlight row 3 |
| 2.92 | | — | pop magnifier-page icon; words "मौजूदा नियम को साफ़ करना"; highlight row 4 |
| 6.54 | | — | pop ledger-₹ icon; words "accounting का तरीका तय करना"; highlight row 5 |
| 8.08 | | — | underline words "तय" (row 5) |

## s011
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · the key difference: scheme rules give the right, the order gives the method; MSSC example.
Component: compare-cards — drop the two labelled facts; one big Hindi body line per card (a second line slot for s012); replace the takeaway with a sand example strip split under the two cards.
Layout: heading y 150–220; left card x 120–900, right card x 1020–1800, y 250–640 (red band left, yellow band right, VS disc at 960); example strip x 120–1800, y 670–990 (chip "उदाहरण" + "MSSC" at left x 140–520; halves x 560–1160 and x 1200–1780).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.16 | static | — | fade heading "सबसे ज़रूरी फर्क" 60 px red |
| 1.92 | | — | slide up left card "Scheme Rules"; 2.42 "योजना के नियम" |
| 3.28 | | — | words "हक़ देते हैं" 60 px |
| 4.22 | | — | slide up right card "SB Order"; 4.72 "बचत बैंक आदेश"; pop VS |
| 5.88 | | — | words "लागू करने का तरीका" 56 px; 6.36 highlight "लागू" |
| 7.80 | | — | reveal strip; fade chip "उदाहरण" 40 px |
| 8.82 | | — | type "MSSC" 64 px bold; 9.32 "महिला सम्मान बचत पत्र" 38 px |
| 11.04 | | — | fade "Partial Withdrawal" 52 px bold (left half); 11.54 "आंशिक निकासी" |
| 12.44 | | — | fade "की इजाज़त" 44 px; draw green tick |

## s012
Continues: s011
Section label: PART 1 · READING AN ORDER
In: cut · wide · the order adds the Finacle method; it creates no new right.
Layout: as s011; right half of strip x 1200–1780 gets a small `finacle-screen` (scale 0.2) + text; second body lines in both cards at y 600.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | compare cards + MSSC example carried |
| 2.66 | | — | draw finacle-screen icon; fade "Finacle Procedure" 52 px bold |
| 3.16 | | — | fade "फिनैकल में काम का तरीका" 44 px |
| 6.68 | | — | fade "नया हक़" 48 px, right card line 2 |
| 7.12 | | — | strike "नया हक़" (slate); slate cross |
| 8.22 | | — | pulse "हक़ देते हैं" (left card) |
| 8.52 | | — | fade "पहले से scheme में" 48 px, left line 2; draw green tick |

## s013
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · Regulation 180's exact words, highlighted phrase by phrase.
Component: quote-card — source label "Regulation 180 · Post Office Regulations, 2024"; three Georgia lines; postmark "REG. 180"; sand gist panel.
Layout: card x 160–1760, y 150–780: source label y 190 (red Inter 40); Georgia 48 px lines y 300/370/440 (x 220–1480): "The Director General issues procedural guidelines" / "and administrative instructions for savings schemes" / "in accordance with Central Government instructions."; postmark centre (1620, 330) r 110; gist panel y 560–760. Exam strip y 820–990 (s014).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card with source label on screen |
| 0.28 | | — | stamp postmark "REG. 180" |
| 1.60 | | — | fade the three Georgia lines |
| 1.76 | | — | highlight words "savings schemes" |
| 3.12 | | — | highlight words "Director General" |
| 4.46 | | — | highlight words "procedural guidelines" |
| 6.80 | | — | highlight words "administrative instructions" |

## s014
Continues: s013
Section label: PART 1 · READING AN ORDER
In: cut · wide · last phrase, Hindi gist, then the one exam line.
Layout: as s013; exam strip x 160–1760, y 820–990: amber label "Exam के लिए एक line" 40 px left, line 50 px right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | quote card carried |
| 0.32 | | — | highlight words "Central Government instructions" |
| 3.34 | | — | fade gist label "सार (gist) · आधिकारिक पाठ नहीं" 34 px + gist "महानिदेशक, केंद्र सरकार के निर्देशों के अनुसार, बचत योजनाओं के लिए procedure के guidelines और प्रशासनिक निर्देश देते हैं।" 42 px, two lines |
| 4.06 | | — | slide up exam strip with its label |
| 5.96 | | — | words "Regulation 180 = financial services के administrative instructions" 48 px |
| 9.34 | | — | underline words "administrative instructions" |

## s015
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · the legal framework of the schemes, layer by layer.
Layout: heading y 150–220; three full-width white cards x 120–1800, 140 tall, y 250 / 410 / 570, each: red number badge x 150, English term 50 px bold, Hindi 40 px beneath; sand band x 120–1800, y 760–980 (s016); green pill slot x 1400–1800, y 155–215 (s017).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | fade heading "बचत योजनाओं का कानूनी ढाँचा" 60 px red |
| 3.70 | | — | slide card 1: "Government Savings Promotion Act, 1873" |
| 4.20 | | — | fade "सरकारी बचत संवर्धन अधिनियम, 1873" |
| 5.42 | | — | highlight words "1873" |
| 7.90 | | — | slide card 2: "Government Savings Promotion General Rules, 2018" |
| 8.40 | | — | fade "सरकारी बचत संवर्धन सामान्य नियम, 2018" |
| 10.24 | | — | highlight words "2018" |

## s016
Continues: s015
Section label: PART 1 · READING AN ORDER
In: cut · wide · third layer (scheme rules), then the Post Office Act set apart below.
Layout: as s015.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | heading + cards 1–2 carried |
| 0.44 | | — | slide card 3: "Scheme Rules" 50 px bold |
| 0.94 | | — | fade "हर योजना के अपने नियम" 40 px |
| 2.02 | | — | fade ", संशोधनों के साथ" 40 px (same line, after) |
| 4.06 | | — | reveal sand band; words "Post Office Act, 2023" 52 px bold (x 160) |
| 4.56 | | — | fade "डाकघर अधिनियम, 2023" 40 px |
| 7.14 | | — | fade "+ डाक के rules" 44 px (x 900) |

## s017
Continues: s016
Section label: PART 1 · READING AN ORDER
In: cut · wide · the Act does not replace scheme provisions; the rules that apply get green ticks.
Layout: as s016; arrow from band (x 1500, y 760) up to the cards (y 710); slate cross on it.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | framework carried |
| 0.24 | | — | draw ink arrow band → cards |
| 1.42 | | — | draw slate cross on the arrow |
| 1.74 | | — | fade "इनकी जगह नहीं लेते" 44 px slate, beside arrow |
| 2.95 | | — | pop green pill "लागू नियम" 44 px |
| 4.17 | | — | draw green tick on card 2; color card 2 stroke #2e7d4f |
| 7.69 | | — | draw green tick on card 3; color stroke |
| 8.31 | | — | highlight words "संशोधनों के साथ" (card 3) |

## s018
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · before 2018: Rule 25 keeps the old rules, and what was done under them stays safe.
Layout: timeline card x 120–1800, y 200–540: track x 220–1700 at y 400, tick at x 960 with "2018" 72 px red above; left segment x 220–960 fills sand. Below: red stamp "Rule 25" x 120–600, y 600–980; two rows x 680–1800 (y 620–780, y 820–980).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | track drawn; "2018" tick on screen |
| 1.26 | | — | grow left fill (axis x, origin right) |
| 1.86 | | — | fade "2018 से पहले की अवधि के सवाल" 46 px above left segment |
| 3.64 | → zoom 1.04 by 11.8 (no return; next scene is a fresh cut) | — | stamp "Rule 25" 96 px white |
| 4.14 | | — | fade "नियम 25" 52 px pale yellow |
| 5.64 | | — | draw arrow stamp → row 1; words "पुराने rules बने रहते हैं" 48 px |
| 7.42 | | — | words row 2 "पुराने rules के तहत हुए काम" 48 px |
| 9.90 | | — | pop green pill "सुरक्षित" 52 px; draw green tick |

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

## s022
Continues: s021
Section label: PART 1 · READING AN ORDER
In: cut · wide · step 4: Gazette notification gives the legal amendment; SOP gives the working steps.
Layout: as s021 (step 4 detail).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | step 4 row + doc icons carried |
| 0.00 | | — | fade "Gazette Notification" 52 px bold (row A) |
| 0.50 | | — | fade "राजपत्र अधिसूचना" 40 px |
| 1.68 | | — | words "कानूनी संशोधन" 48 px; 2.30 highlight it |
| 4.06 | | — | fade "SOP" 64 px bold (row B) |
| 4.56 | | — | fade "मानक संचालन प्रक्रिया" 40 px |
| 5.78 | | — | fade "Standard Operating Procedure" 40 px grey |
| 7.68 | | — | words "काम के कदम" 48 px; 8.72 highlight it |

## s023
Continues: s022
Section label: PART 1 · READING AN ORDER
In: cut · wide · step 5: corrigendum and addendum as two key terms.
Layout: as s022; step 5 detail: two red perforated stamps x 860–1300 at y 220–560 / 600–940 (term 64 px white, Hindi 40 px pale yellow); meaning text x 1340–1800 (44 px, up to two lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | rows + docs carried; slide row 5 badge "5" |
| 1.22 | | — | fade row 5 "Corrigendum या Addendum" 46 px bold |
| 1.72 | | — | fade "शुद्धिपत्र या अनुपूरक निर्देश" 36 px |
| 3.44 | | — | out doc rows; stamp "Corrigendum" |
| 3.94 | | — | fade "शुद्धिपत्र" |
| 4.94 | | — | words "= गलती का सुधार" |
| 6.36 | | — | stamp "Addendum" |
| 6.86 | | — | fade "अनुपूरक निर्देश" |
| 8.38 | | — | words "= जोड़े गए निर्देश या स्पष्टीकरण" |

## s024
Continues: s023
Section label: PART 1 · READING AN ORDER
In: cut · wide · step 6: what really changed; a new system facility often applies an old right.
Layout: as s023; step 6 detail: `finacle-screen` scale 0.6 (540×336) x 1000–1540, y 210–546; label y 590–650; white pill x 880–1800, y 700–800; second pill slot y 840–940 (s025).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | rows 4–5 + stamps carried; slide row 6: badge "6", "असल में क्या बदला"; highlight moves |
| 0.55 | | — | out stamps; draw finacle-screen |
| 2.64 | | — | words label "System में नई सुविधा" 48 px |
| 4.74 | | — | draw ink arrow screen → pill |
| 6.14 | | — | words pill "पुराने हक़ को ही लागू करती है" 48 px |
| 7.32 | | — | draw green tick on pill |

## s025
Continues: s024
Section label: PART 1 · READING AN ORDER
In: cut · wide · "no new right", then two date examples. Sub-shots: `#steps` 0, `#dates` 1.92.
Layout: `#dates`: heading y 150–210; row A y 230–580, row B y 620–970: red badge x 120–200, `sb-order-card` scale 0.6 (840×336) x 220–1060, notes x 1120–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | steps carried; fade "नया हक़" 48 px (second pill slot) |
| 0.58 | | — | strike "नया हक़" (slate) + slate cross |
| 1.92 | | — | shot `#dates`: words heading "तारीखों के दो उदाहरण" 54 px red |
| 2.70 | | — | pop badges "1", "2" (stagger 0.2) |
| 4.44 | | — | pop card A "SB ORDER 18A/2023" |
| 6.88 | | — | highlight words "2023" (card A) |
| 9.88 | | — | stamp card A postmark; type "8 APR 2024" |
| 10.82 | | — | highlight words "2024" (postmark) |
(The "नया हक़" strike holds 1.3 s; the whole step-6 screen has held since 0.00 of s024.)

## s026
Continues: s025
Section label: PART 1 · READING AN ORDER
In: cut · wide · the year in the name is not the issue date; example 2 issued on cut-off day.
Layout: as s025 `#dates`; note A three lines x 1120–1800: y 280 / 400 / 500.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card A carried |
| 1.34 | | — | fade note A "नाम का साल: 2023" 48 px |
| 3.90 | | — | fade "जारी: 8 April 2024" 48 px (line 3) |
| 4.32 | | — | pop "≠" 72 px red (line 2) |
| 5.54 | | — | pop card B "SB ORDER 17/2025" |
| 8.92 | | — | stamp card B postmark; type "31 DEC 2025" |
| 9.40 | | — | fade note B line 1 "जारी: 31 December 2025 = Cut-off" 44 px; highlight "Cut-off" |

## s027
Continues: s026
Section label: PART 1 · READING AN ORDER
In: cut · wide · 17/2025 applies to the quarter from 1 January 2026, so it is in the syllabus.
Layout: as s026; note B lines y 680 / 790 / 900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | both examples carried |
| 0.48 | | — | fade note B line 2 "लागू: 1 January 2026 से" 48 px bold |
| 1.44 | | — | highlight words "1 January 2026" |
| 3.96 | | — | fade card B keyword "ब्याज दरें · जनवरी–मार्च 2026 की तिमाही" 44 px |
| 6.50 | | — | pulse card B |
| 7.94 | | — | pop green pill "Syllabus में" (line 3); draw green tick |

## s028
Continues: no
Section label: PART 1 · READING AN ORDER
In: cut · wide · the part's trap: issue date ≠ effective date; then read the order together with its attachments.
Component: exam-trap — the banner line in English terms with Hindi beneath; the two cards are the two examples (stamps "18A", "17"; the right one is the tricky one, yellow border); the remember bar holds four chips.
Layout: banner x 80–1840, y 150–420; cards y 460–750 (x 120–930, x 990–1800): left "SB Order 18A/2023 · जारी 8 April 2024", right "SB Order 17/2025 · जारी 31 Dec 2025, लागू 1 Jan 2026" (44 px); remember bar y 790–990.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | red banner on screen |
| 1.22 | | — | stamp kicker "EXAM TRAP · परीक्षा का जाल" |
| 1.84 | | — | words "Issue Date" 64 px white bold |
| 3.08 | | — | slide up left card |
| 4.28 | | — | words "≠ Effective Date" 64 px |
| 5.22 | | — | slide up right card |
| 5.70 | | — | fade "जारी होने और लागू होने की तारीख, एक हो, ज़रूरी नहीं" 44 px pale yellow |
| 7.42 | | — | hold (trap line, +1 s) |
| 8.80 | | — | reveal remember bar: "हमेशा साथ पढ़िए" 44 px amber + chip "SB Order" |
| 9.68 | | — | pop chip "Notification" 48 px |

## s029
Continues: s028
Section label: PART 1 · READING AN ORDER
In: cut · wide · the remember bar completes.
Layout: as s028.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | trap carried; pop chip "SOP" 48 px |
| 2.34 | | — | pop chip "बाद के सुधार" 44 px |
| 3.32 | | — | draw green tick at bar end |

## s030
Continues: no
Section label: PART 2 · FEES
In: wipe (from right) · wide · two accounts; account 1: the ordinary POSA, its five limits.
Photo: posb-passbook-india — cut-out, white border, soft shadow, 2° tilt, caption "Passbook"; if missing, `passbook` piece scale 1.4.
Layout: left x 120–560: pill "1 / 2" y 170–230, passbook y 280–760; right white card x 640–1800, y 150–990: red header band y 150–280 (term 56 px white, Hindi 42 px pale yellow); five rows 140 tall from y 290: Hindi label 46 px (x 680) + value Inter Bold 64 px (x 1460).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | passbook on screen |
| 0.36 | | — | pop pill "1 / 2" |
| 2.68 | | — | slide card; header "Post Office Savings Account" |
| 3.18 | | — | fade "डाकघर बचत खाता" |
| 4.14 | | — | row 1 "खाता खोलने के लिए" + pop "₹500"; highlight row |
| 6.74 | | — | row 2 "Minimum Balance" bold; 7.24 "न्यूनतम शेष" |
| 7.78 | | — | pop "₹500"; highlight moves |

## s031
Continues: s030
Section label: PART 2 · FEES
In: cut · wide · rows 3–5.
Layout: as s030.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card rows 1–2 carried |
| 1.04 | | — | row 3 "बाद की हर जमा, कम से कम"; highlight |
| 2.64 | | — | pop "₹10" |
| 4.24 | | — | row 4 "निकासी, कम से कम"; highlight |
| 5.72 | | — | pop "₹50" |
| 7.44 | | — | row 5 "निकासी के बाद balance"; highlight |
| 9.06 | | — | pop "₹500" |
| 10.24 | | — | fade "से नीचे नहीं" 46 px; 10.64 underline "नहीं" |

## s032
Continues: s031
Section label: PART 2 · FEES
In: cut · wide · account 2: Basic Savings Account, same card slot.
Layout: as s031; rows rebuilt: 120 / 120 / 220 (two lines) / 120 / 120 from y 290; values right as Hindi 48 px where no number.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | out rows 1–5 (0.3 s); swap pill to "2 / 2" |
| 0.00 | | — | swap header to "Basic Savings Account" |
| 0.50 | | — | swap Hindi to "मूल बचत खाता" |
| 2.72 | | — | row 1 "शुरुआती जमा" + "ज़रूरी नहीं"; highlight |
| 6.14 | | — | row 2 "Minimum Balance" + "नहीं"; highlight |
| 7.96 | | — | row 3 "किसके लिए" label |
| 8.44 | | — | words "Government welfare scheme का registered वयस्क लाभार्थी" 44 px |

## s033
Continues: s032
Section label: PART 2 · FEES
In: cut · wide · minor via guardian; one account per beneficiary.
Layout: as s032.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | rows 1–3 carried |
| 0.24 | | — | words row 3 line 2 "या guardian के ज़रिए registered minor" 44 px |
| 5.52 | | — | row 4 "हर लाभार्थी का"; highlight |
| 7.36 | | — | fade "खाता" 48 px |
| 8.58 | | — | pop "सिर्फ 1" 64 px bold; pulse |

## s034
Continues: s033
Section label: PART 2 · FEES
In: cut · wide · row 5, then the account maintenance charge as a key term with its condition. Sub-shots: `#bsba` 0, `#amc` 5.57.
Layout: `#amc`: key-term stamp x 120–1800, y 150–400; condition card x 120–900, y 440–980; right fact card x 960–1800, y 440–980 (filled in s035).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | BSBA card carried |
| 0.90 | | — | row 5 "इसमें आ सकते हैं" + "Government benefits" 44 px; highlight |
| 3.78 | | — | fade "+ दूसरी जमा" 44 px |
| 5.57 | | — | shot `#amc`: stamp card |
| 5.73 | | — | words "Account Maintenance Charge" 92 px white bold |
| 6.23 | | — | fade "खाता रखरखाव शुल्क" 54 px pale yellow |
| 7.33 | | — | slide condition card; fade "कब कटता है?" 40 px grey + "साधारण खाते में" 52 px |
| 9.37 | | — | fade "minimum balance न रहे" 52 px |
| 10.33 | | — | underline words "न रहे" |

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

## s038
Continues: no
Section label: PART 2 · FEES
In: cut · wide · the ₹50 rule dates from the 9 April 2021 amendment; SB Order 08/2021 of 30 April 2021.
Layout: heading y 150–220; left `round-postmark` scale 1.8 (r ≈ 200) centred (400, 540), label y 800–860; arrow x 640–700; right `sb-order-card` scale 0.8 (1120×448) x 680–1800, y 300–748; pill slot y 790–870 (s039).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.20 | static | — | fade heading "₹50 वाला नियम" 56 px red |
| 1.84 | | — | stamp postmark; type "9 APR 2021" 52 px |
| 4.72 | | — | fade label "संशोधन की तारीख" 46 px |
| 6.52 | | — | draw arrow; pop order card "SB ORDER 08/2021" |
| 10.02 | | — | stamp card postmark; type "30 APR 2021" |
| 11.74 | | — | highlight words "30 APR 2021" |

## s039
Continues: s038
Section label: PART 2 · FEES
In: cut · wide · what 08/2021 sent; then the service-fee table (block 1 of 2). Sub-shots: `#order` 0, `#fees` 6.13.
Layout: `#fees`: title y 150–240 ("Service Fees" 60 px bold red, "सेवा शुल्क" 40 px beneath), badge "8" x 1060, tax chip slot x 1300–1800; table card x 120–1800, y 260–990: red header y 260–350 (cols "Service · सेवा" x 160, "Fee · शुल्क" x 1060, "ध्यान दें" x 1300), four rows 160 tall: English 40 px bold (≤2 lines) + Hindi 36 px; fee 60 px bold; note Hindi 40 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | dates + order card carried |
| 0.64 | | — | fade card keyword "₹50 का बदलाव" 44 px |
| 1.92 | | — | fade "+ Basic Savings Account के निर्देश" 44 px |
| 4.48 | | — | pop pill "सबको भेजे" with envelope icon |
| 6.13 | | — | shot `#fees`: fade title |
| 7.13 | | — | reveal table card + header row |
| 7.91 | | — | pop badge "8" + "पंक्तियाँ" 40 px |
| 9.27 | | — | row 1 "Duplicate Passbook / डुप्लीकेट पासबुक · ₹50 · service fee; minimum balance का charge नहीं" |
| 9.97 | | — | row 2 "Statement of Account or Deposit Receipt / खाता विवरण या जमा रसीद · ₹20 · हर बार जारी करने पर" |

## s040
Continues: s039
Section label: PART 2 · FEES
In: cut · wide · block 1 completes; duplicate passbook explained.
Layout: as s039.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | table rows 1–2 carried |
| 0.40 | | — | row 3 "Passbook for Lost or Mutilated Certificate / खोए या कटे-फटे प्रमाणपत्र के लिए passbook · ₹10 · प्रति registration" |
| 1.04 | | — | pop tax chip "ज़्यादातर पर tax अलग" 44 px |
| 1.92 | | — | row 4 "Dishonour of Cheque / चेक का अनादरण · ₹100 · cheque-book charges से अलग" |
| 3.24 | | — | highlight row 1 (band) |
| 4.50 | | — | pulse "₹50" |
| 6.62 | | — | highlight words "service fee" |
| 8.00 | | — | underline words "minimum balance का charge नहीं" |

## s041
Continues: s040
Section label: PART 2 · FEES
In: cut · wide · table block 2 (rows 5–8), same header and row slots; transfer and pledge.
Layout: as s040.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | out rows 1–4 (0.35 s); title, header, badge stay |
| 0.64 | | — | row 5 "Transfer of Account / खाते का स्थानांतरण · ₹100 · administrative transfers की छूट के अधीन"; band |
| 1.64 | | — | row 6 "Pledging / गिरवी रखना · ₹100 · अलग service"; band moves |
| 2.64 | | — | draw red bracket joining rows 5–6 (x 1020) |
| 5.28 | | — | pulse both "₹100" (stagger 0.15) |
| 6.58 | | — | row 7 "Cancellation or Change of Nomination / नामांकन रद्द करना या बदलना" (fee cell empty); band |

## s042
Continues: s041
Section label: PART 2 · FEES
In: cut · wide · nomination nil; cheque leaves: 10 free per calendar year, then ₹2 a leaf.
Layout: as s041.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | rows 5–7 carried; pop row 7 fee "Nil" 60 px bold |
| 0.40 | | — | fade row 7 note "2 April 2025 से" |
| 0.94 | | — | row 8 "Cheque Leaves / चेक के पन्ने"; band |
| 3.32 | | — | fade note "calendar year में पहले 10 free" 40 px |
| 3.72 | | — | highlight words "calendar year" |
| 4.98 | | — | pop fee "10 free" 48 px |
| 7.18 | | — | fade fee line 2 "फिर ₹2 / leaf" 48 px |
| 9.44 | | — | fade note line 2 "प्रति leaf, tax अलग" 40 px |

## s043
Continues: no
Section label: PART 2 · FEES
In: cut · wide · the big trap: maintenance charge runs on the financial year, free cheque leaves on the calendar year.
Component: exam-trap — banner line "Financial Year ≠ Calendar Year" with Hindi beneath; left card "Maintenance Charge" stamp "FY"; right (tricky, yellow border) "Free Cheque Leaves" stamp "CY"; remember bar = the wrong option (s044).
Layout: banner x 80–1840, y 150–400; cards y 440–760 (x 120–930, x 990–1800): term 52 px bold, Hindi 40 px, stamp at right; bar y 800–990.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | red banner on screen |
| 1.56 | | — | stamp kicker "EXAM TRAP · परीक्षा का जाल" |
| 2.76 | | — | slide up left card "Maintenance Charge"; 3.26 "खाता रखरखाव शुल्क" |
| 3.76 | | — | stamp "FY"; words banner "Financial Year" 64 px white |
| 6.52 | | — | slide up right card "Free Cheque Leaves"; 7.02 "मुफ़्त चेक पन्ने" |
| 7.88 | | — | stamp "CY"; words banner "≠ Calendar Year" |
| 8.38 | | — | fade "वित्तीय वर्ष ≠ कैलेंडर वर्ष" 44 px pale yellow |

## s044
Continues: s043
Section label: PART 2 · FEES
In: cut · wide · the wrong option struck; then SB Order 03/2020. Sub-shots: `#trap` 0, `#order` 6.23.
Layout: `#order`: `sb-order-card` standard place, centred (960, 560), 1400×560 (x 260–1660, y 280–840); term pair slot y 870–990 (s045).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | trap carried; reveal bar: "विकल्प:" 40 px amber |
| 0.28 | | — | words "दोनों के लिए एक ही साल" 54 px |
| 3.54 | | — | strike the line (slate) |
| 4.08 | | — | draw slate cross; fade "गलत" 48 px slate |
| 5.08 | | — | hold (trap line, +1 s) |
| 6.23 | | — | shot `#order`: pop card "SB ORDER 03/2020" |
| 8.05 | | — | stamp postmark; type "10 JAN 2020" |

## s045
Continues: s044
Section label: PART 2 · FEES
In: cut · wide · what 03/2020 did (Schedule II fees), then its transfer-fee exemptions. Sub-shots: `#order` 0, `#exempt` 7.16.
Layout: `#exempt`: left column order card scale 0.55 x 120–890, y 190–498 (same number, postmark, keyword), "Schedule II" pair y 540–660; right x 960–1800: header y 170–260, row 1 y 300–560, row 2 y 600–970 (s046).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | order card carried |
| 0.44 | | — | fade "General Rules · Schedule II" 48 px bold (y 900) |
| 0.94 | | — | fade "सामान्य नियम · अनुसूची II" 40 px |
| 2.64 | | — | fade card keyword "Schedule II की fees वसूलना" 44 px |
| 4.80 | | — | fade "+ उनका हिसाब रखना" 44 px |
| 7.16 | | — | shot `#exempt` (left column on screen) |
| 7.62 | | — | fade header "Transfer Fee" 52 px bold + "की छूट" 44 px |
| 9.80 | | — | slide row 1 "Army Postal Service" 52 px bold; 10.30 "सेना डाक सेवा" 40 px |
| 12.16 | | — | fade "से होने वाले transfers" 44 px |

## s046
Continues: s045
Section label: PART 2 · FEES
In: cut · wide · exemption 2; then nomination fee and the 2 April 2025 Gazette text. Sub-shots: `#exempt` 0, `#gazette` 7.60.
Layout: `#gazette`: term pill y 150–210 x 160–900; document card x 160–1760, y 220–640: red source label y 260, Georgia 50 px y 360/430 "deletes the Schedule II entry for cancellation" / "or change of nomination", postmark (1620, 360) r 100, gist panel y 500–630; order card slot (s047) scale 0.55 x 575–1345, y 670–978.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | exemptions carried |
| 0.28 | | — | slide row 2 chip "HO" bold + "प्रधान डाकघर पर" 40 px |
| 1.04 | | — | words "तय frozen या बंद schemes के खाते" 44 px |
| 5.42 | | — | fade "Administrative Transfer" 52 px bold |
| 5.92 | | — | fade "प्रशासनिक स्थानांतरण" 40 px |
| 7.60 | | — | shot `#gazette`: doc card; pill "Nomination Fee" 44 px bold |
| 8.10 | | — | fade "नामांकन शुल्क" 36 px |
| 9.06 | | — | type source "G.S.R. 214(E) · 2 April 2025" |
| 9.94 | | — | stamp postmark "2 APR 2025" |
| 11.28 | | — | fade the two Georgia lines |

## s047
Continues: s046
Section label: PART 2 · FEES
In: cut · wide · the fee leaves Schedule II; SB Order 05/2025 of 3 April 2025 below.
Layout: as s046 `#gazette`.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | Gazette card carried |
| 0.80 | | — | highlight words "cancellation" |
| 2.20 | | — | highlight words "change of nomination" |
| 4.80 | | — | highlight words "deletes the Schedule II entry" |
| 5.58 | | — | fade gist "सार (gist): nomination रद्द करने या बदलने की fee, Schedule II से हटाई गई" 42 px |
| 6.18 | | — | pop order card "SB ORDER 05/2025", keyword "nomination fee हटी" |
| 9.60 | | — | stamp card postmark; type "3 APR 2025" |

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

## s051
Continues: s050
Section label: RECAP · PARTS 1–2
In: cut · wide · points 2–3.
Layout: as s050.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | row 1 carried; row 2 "Cut-off Date" |
| 0.50 | | — | fade "कट-ऑफ़ तिथि" |
| 1.10 | | — | pop pill "exam से पहले वाले साल की 31 December" |
| 4.04 | | — | draw green tick row 2 |
| 5.06 | | — | row 3 "Issue Date ≠ Effective Date"; 5.56 "जारी होने की तारीख ≠ लागू होने की तारीख" |
| 7.98 | | — | pop pill "अलग हो सकती हैं" |
| 9.30 | | — | draw green tick row 3 |

## s052
Continues: s051
Section label: RECAP · PARTS 1–2
In: cut · wide · recap screen B (points 4–5) in the same envelope; seal stays.
Layout: as s051; row 4 is 330 tall (y 400–730) with three chips in two lines; row 5 y 760–960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | out rows 1–3 (0.3 s) |
| 0.30 | | — | row 4 "Account Maintenance Charge"; 0.80 "खाता रखरखाव शुल्क" |
| 1.26 | | — | pop chip "₹50" 56 px bold |
| 2.76 | | — | fade "GST समेत" into the chip |
| 4.40 | | — | pop chip "financial year का आख़िरी working day" |
| 7.72 | | — | pop chip "Basic Savings Account पर नहीं" |
| 9.40 | | — | draw green tick row 4; row 5 "Nomination Fee"; 9.90 "नामांकन शुल्क" |
| 10.82 | | — | pop pill "बदलने या cancel करने की fee हटी" |
| 13.18 | | — | draw green tick row 5 |
## s053
Continues: no
Section label: PART 3 · KYC AND PAN
In: wipe (from right) · wide · three abbreviations, each with its full form.
Layout: Hindi heading "KYC, risk category और PAN verification" (red, 52 px) at y 200, x 160. Three perforated red key-term stamps in a row, each 500×560: x 140–640, 710–1210, 1280–1780, y 320–880. Each: term Inter Bold 120 px white (y 470); full form Inter 44 px white (y 570, may wrap two lines); Hindi 48 px pale yellow (y 700).
- KYC · "Know Your Customer" · "अपने ग्राहक को जानिए"
- AML · "Anti Money Laundering" · "धन-शोधन निवारण"
- CFT · "Combating the Financing of Terrorism" · "आतंकवाद के वित्तपोषण का मुकाबला"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading visible; KYC stamp `stamp` |
| 1.16 | — | — | KYC full form `words` |
| 2.20 | — | — | KYC Hindi `fade` |
| 3.70 | — | — | AML stamp `stamp` |
| 5.32 | — | — | AML full form `words`; 6.24 Hindi `fade` |
| 7.58 | — | — | CFT stamp `stamp` |
| 8.84 | — | — | CFT full form `words`; 11.00 Hindi `fade` |

## s054
Continues: no
Section label: PART 3 · KYC AND PAN
In: cut · wide · the order card for SB Order 12/2023.
Layout: `sb-order-card` at standard place (960, 560), x 260–1660, y 280–840. Number line "SB ORDER 12/2023" Inter Bold 110 px (x 340, y 440). Postmark centre (1440, 510): "25 MAY 2023" Inter Bold 44 px red, two lines. Keyword line (y 690): "Master Circular No. 2" Inter Bold 60 px; Hindi "मास्टर परिपत्र सं. 2 जारी" 44 px beneath (y 760).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | empty order card `fade` (already on at frame 0) |
| 1.32 | — | — | number `type` |
| 2.84 | — | — | postmark date `stamp` |
| 5.96 | push to 1.04 by 9.5 | — | keyword `words` |
| 7.96 | — | — | Hindi line `fade` |

## s055
Continues: s054
Section label: PART 3 · KYC AND PAN
In: cut · wide · this circular drives KYC instructions and CBS Manual Appendix I; the risk table is next.
Layout: order card moves to the left column (x 120–820, scale 0.55, y 200–510). Right column x 900–1800: row A (y 240–420) Hindi "KYC के निर्देश" 56 px with ink arrow pointing left to the card; row B (y 480–700) "CBS Manual · Appendix I" Inter Bold 64 px, "सीबीएस मैनुअल · परिशिष्ट I" 44 px beneath, small arrow to card; row C (y 760–940) red pill "Risk category" Inter Bold 60 px white, "जोखिम श्रेणी" 44 px pale yellow beneath.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | return to zoom 1 by 0.6 | — | card carried; `move` to left column |
| 0.60 | — | — | row A text `words`; 1.88 arrow `draw` |
| 3.60 | — | — | row B term `words`; 4.10 Hindi `fade`; 5.84 arrow `draw` |
| 8.42 | — | — | row C pill `pop`; 8.92 Hindi `fade` |
| 9.68 | — | — | pill `pulse` |

## s056
Continues: no
Section label: PART 3 · KYC AND PAN
In: cut · wide · the full risk-category table.
Layout: table card x 120–1800, y 180–960. Header row (y 180–320, red): "Risk category / जोखिम श्रेणी" · "लेनदेन की रकम" · "कुल balance" · "Review / समीक्षा". Columns x 120–500, 500–1010, 1010–1500, 1500–1800. Three rows y 340–540, 560–760, 780–960 (Hindi 46 px, terms bold 56 px):
- Low / कम · "₹50,000 तक" · "₹50,000 से ज़्यादा नहीं" · "7 साल"
- Medium / मध्यम · "₹50,000 से ऊपर, ₹10 lakh तक" · "₹10 lakh से ज़्यादा नहीं" · "5 साल"
- High / उच्च · "₹10 lakh से ऊपर" · "₹10 lakh से ज़्यादा" · "2 साल"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card + header `fade`; Low row (label, amount, balance) `reveal` left |
| 0.68 | — | — | Medium row `reveal`; band moves to it |
| 2.00 | — | — | High row `reveal`; band moves |
| 3.24 | — | — | amount column `highlight` |
| 5.04 | — | — | balance column `highlight` |
| 8.30 | — | — | Review header `pulse` |
| 8.96 | — | — | "7 साल" `pop`; 9.48 "5 साल"; 10.20 "2 साल" |

## s057
Continues: s056
Section label: PART 3 · KYC AND PAN
In: cut · wide → document card · the one word in the High-risk line.
Sub-shots: `#table` 0.00, `#doc` 1.78.
Layout `#doc`: document card x 160–1760, y 200–700. Georgia 56 px, two lines (y 360, 450): "High risk — combined balance" / "exceeds ₹10 lakh". Under the card (y 590) a blank source line (filled next scene). Hindi "सार (gist): कुल balance ₹10 lakh से ज़्यादा" 44 px at y 650. Below (y 760–940): large word "exceeds" Inter Bold 110 px amber, centred at x 960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | table carried; High row `highlight` |
| 1.78 | — | — | `#doc` shot: card `fade`, Georgia lines `fade` |
| 4.00 | — | — | "combined balance" `highlight` |
| 4.76 | — | — | "₹10 lakh" `highlight` |
| 6.22 | — | — | gist line `fade` |
| 7.78 | `{on:'#exceeds-big', zoom:1.06}` | — | "exceeds" `highlight` in the Georgia line; big "exceeds" `pop` (holds to cut) |

## s058
Continues: s057
Section label: PART 3 · KYC AND PAN
In: cut · wide · a corrigendum fixed that word; one word can change the right answer.
Layout: document card carried (x 160–1760, y 200–700). Source line beneath the Georgia text (y 590, grey Inter 36 px): "Corrigendum dated 29 May 2023 to SB Order 12/2023". `round-postmark` at card's right (centre 1600, 330), "29 MAY 2023". Big "exceeds" stays (y 820, x 560). Right of it, key-term stamp (x 1060–1760, y 740–960): "Corrigendum" Inter Bold 80 px white, "शुद्धिपत्र" 52 px pale yellow. Takeaway sits left of the stamp under "exceeds" (x 160–1000, y 930), after "exceeds" moves up 60 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | return to zoom 1 by 0.8 | — | doc card + big "exceeds" carried |
| 0.92 | — | — | source line `type`; postmark `stamp` |
| 3.34 | — | — | Corrigendum stamp `stamp`; 3.84 Hindi `fade` |
| 6.80 | — | — | "exceeds" `move` up 60; Hindi "एक शब्द बदला → सही जवाब बदला" 48 px `words` at (160–1000, 930) |
| 9.10 | — | — | "सही जवाब" `underline` (holds to cut) |

## s059
Continues: no
Section label: PART 3 · KYC AND PAN
In: cut · wide · what High risk brings: proof of source of funds; foreign PEPs.
Layout: left: red key-term stamp x 120–620, y 220–700: "High risk" Inter Bold 96 px white, "उच्च जोखिम" 52 px pale yellow. Right x 700–1800, two rows: row 1 (y 220–480) `rupee-stack` (scale 0.7, x 720) + Hindi "पैसे के source का documentary proof" 52 px (x 960, y 330), sub "ग्राहक से लिया जाता है" 44 px grey (y 410); row 2 (y 540–860): "Foreign Politically Exposed Persons" Inter Bold 56 px (x 720, y 620, two lines if needed), Hindi "विदेशी राजनीतिक रूप से प्रभावशाली व्यक्ति" 44 px beneath (y 730), "विदेश में रहने वाले" 44 px grey (y 800). Ink arrow (drawn next scene) from row 2 back to the stamp.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | High risk stamp `stamp`; 0.50 Hindi `fade` |
| 1.72 | — | — | rupee-stack `pop` |
| 2.74 | — | — | row 1 text `words`; 3.38 "documentary proof" `highlight` |
| 4.86 | — | — | sub line `fade` |
| 5.58 | — | — | "विदेश में रहने वाले" `fade` |
| 6.89 | — | — | PEP term `words`; 7.40 Hindi `fade` (holds) |

## s060
Continues: s059
Section label: PART 3 · KYC AND PAN
In: cut · wide → list · foreign PEPs go straight to High; five situations for fresh due diligence.
Sub-shots: `#pep` 0.00 (carried), `#dd` 2.88.
`#pep`: ink arrow from PEP row to High stamp; `round-postmark` on the stamp's foot (centre 370, 800) "सीधे" 48 px.
`#dd` layout: key-term red pill top (x 160–1000, y 170–330): "Due diligence" Inter Bold 72 px white, "समुचित जाँच-पड़ताल" 46 px pale yellow; right of it Hindi "पाँच हालात में नई" 56 px (x 1060, y 270). Five white rows x 160–1760, y 370–970, each 110 tall, red number badge left, Hindi 52 px:
1 "पहचान पर शक" · 2 "कोई संदेह" · 3 "silent खाते का revival" · 4 "transfer" · 5 "signature न मिलना"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#pep` carried; arrow `draw` |
| 1.50 | — | — | postmark `stamp`; stamp `pulse` |
| 2.88 | — | — | `#dd` shot; pill `pop` |
| 3.22 | — | — | "पाँच हालात में नई" `words` |
| 5.12 | — | — | pill Hindi `fade` |
| 6.76 | — | — | row 1 `slide` from left; band on it |
| 8.30 | — | — | row 2; band moves |
| 10.00 | — | — | row 3; band moves |
| 12.58 | — | — | row 4; band moves |
| 13.92 | — | — | row 5; band moves (holds) |

## s061
Continues: no
Section label: PART 3 · KYC AND PAN
In: cut · wide · Aadhaar and PAN, two columns; Aadhaar rule first.
Layout: two white cards side by side, x 120–940 and 980–1800, y 180–960. Header bands (red): left "Aadhaar" Inter Bold 72 px white, "आधार" 48 px pale yellow; right "PAN" Inter Bold 72 px, "स्थायी खाता संख्या" 48 px. Left body (Hindi 48 px): line 1 (y 430) "Aadhaar number न मिला हो" → line 2 (y 540) "enrolment का proof" → line 3 (y 680) "खाता खुलने से 6 महीने में Aadhaar", with `round-postmark` (centre 780, 850) "6 महीने". Right body stays empty until next scene (header only).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | both cards + Aadhaar header `fade` |
| 1.30 | — | — | PAN header `fade` |
| 3.14 | — | — | line 1 `words` |
| 5.72 | — | — | ink arrow `draw`; line 2 `words`; "enrolment" `highlight` |
| 7.70 | — | — | line 3 `words` |
| 8.72 | — | — | postmark "6 महीने" `stamp` (holds) |

## s062
Continues: s061
Section label: PART 3 · KYC AND PAN
In: cut · wide → PAN triggers card · no PAN → Form 97; then the three triggers.
Sub-shots: `#cols` 0.00 (carried), `#trig` 6.52.
`#cols` right body: "PAN न हो" 48 px (y 430) → "Form 97" Inter Bold 72 px (y 560) + "फ़ॉर्म 97 · घोषणा" 44 px (y 630); `round-postmark` (centre 1640, 840) "1 APR 2026 से".
`#trig` layout: left column x 120–700, y 200–560: the PAN card shrunk (header "PAN / स्थायी खाता संख्या", "Form 97 · 1 April 2026 से"). Right: table card x 760–1800, y 200–800, red header "PAN triggers" Inter Bold 60 px, "PAN कब ज़रूरी" 44 px pale yellow; three rows y 340–480, 500–640, 660–800 (Hindi 46 px).
Row 1: "Balance कभी भी ₹50,000 से ज़्यादा".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#cols` carried; "PAN न हो" `words` |
| 1.34 | — | — | "Form 97" `pop`; 1.84 Hindi `fade` |
| 3.86 | — | — | postmark `stamp` |
| 6.52 | — | — | `#trig` shot; PAN mini card + table header `fade` |
| 7.00 | — | — | header Hindi `fade` |
| 8.28 | — | — | row 1 `reveal`; band on it |
| 9.00 | — | — | "₹50,000" `highlight` (holds) |

## s063
Continues: s062
Section label: PART 3 · KYC AND PAN
In: cut · wide · triggers 2 and 3.
Layout: as s062 `#trig`. Row 2 (y 500–640): "एक financial year में credits ₹1 lakh से ज़्यादा". Row 3 (y 660–800): "एक महीने में निकासी + transfer ₹10,000 से ज़्यादा". Band moves; earlier rows stay ink.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card carried with row 1 |
| 0.68 | — | — | row 2 `reveal`; band moves to row 2 |
| 2.34 | — | — | "₹1 lakh" `highlight` |
| 5.02 | — | — | row 3 `reveal`; band moves to row 3 |
| 7.34 | — | — | "₹10,000" `highlight` (holds) |

## s064
Continues: s063
Section label: PART 3 · KYC AND PAN
In: cut · wide · PAN within 2 months of the earliest event; the word is "ज़्यादा"; balance exactly ₹50,000.
Layout: as s063. Sand strip under the table x 760–1800, y 830–960: "सबसे पहली घटना से 2 महीने में PAN" 48 px, `round-postmark` small at its right (centre 1720, 895) "2 महीने". Left column under the PAN mini card (x 120–700, y 600–900): white chip "Balance = ठीक ₹50,000" Inter/Hindi 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | triggers card carried |
| 0.98 | — | — | strip `reveal`; text `words` |
| 1.88 | — | — | postmark `stamp` |
| 4.98 | — | — | "ज़्यादा" `highlight` in rows 1, 2, 3 `{stagger: 0.25}` |
| 6.40 | — | — | chip `pop` |
| 7.80 | — | — | "₹50,000" in chip `highlight` (holds) |

## s065
Continues: s064
Section label: PART 3 · KYC AND PAN
In: cut · wide → two new shots · exactly ₹50,000 is no trigger; late Aadhaar/PAN makes the account inoperative; these are not TDS limits.
Sub-shots: `#trig` 0.00 (carried), `#inop` 1.16, `#vs` 8.24.
`#trig`: slate cross + "trigger नहीं" 48 px slate beside the chip.
`#inop`: left x 160–760: two pills "Aadhaar" / "PAN" (Inter Bold 64 px) + Hindi "समय पर न मिले" 52 px; ink arrow → right: key-term stamp x 960–1760, y 280–640, "Inoperative account" Inter Bold 80 px, "निष्क्रिय खाता" 52 px pale yellow; below (y 760) Hindi "जब तक वो न मिले" 52 px.
`#vs`: two white cards x 160–900 and 1020–1760, y 260–760: left "PAN triggers" Inter Bold 60 px + "document वाले" 46 px; right "TDS" Inter Bold 72 px + "स्रोत पर कर कटौती" 44 px + "सालाना ब्याज की सीमाएँ" 46 px; "≠" Inter Bold 120 px between (x 960).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#trig` carried |
| 0.22 | — | — | slate cross `draw`; "trigger नहीं" `fade` |
| 1.16 | — | — | `#inop`; pills `pop` |
| 3.40 | — | — | "समय पर न मिले" `words` |
| 4.52 | — | — | arrow `draw`; 5.42 stamp `stamp`; 5.92 Hindi `fade` |
| 6.04 | — | — | "जब तक वो न मिले" `words` |
| 8.24 | — | — | `#vs`; left card `slide` from left |
| 11.12 | — | — | right card `slide` from right; 11.62 Hindi `fade` |
| 12.22 | — | — | "सालाना ब्याज" `highlight` (holds) |

## s066
Continues: s065
Section label: PART 3 · KYC AND PAN
In: cut · wide → order card · "completely separate"; then SB Order 02/2024 on online PAN verification.
Sub-shots: `#vs` 0.00 (carried), `#order` 1.91.
`#order`: `sb-order-card` at (960, 560). Keyword line (y 690) "Online PAN verification" Inter Bold 60 px, Hindi "ऑनलाइन PAN सत्यापन" 44 px (y 760). Number "SB ORDER 02/2024" Inter Bold 110 px (y 440). Postmark (1440, 510) "07 MAY 2024".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#vs` carried |
| 1.04 | — | — | "≠" `pulse`; `round-postmark` "बिल्कुल अलग" 44 px `stamp` under it (x 960, y 880) |
| 1.91 | — | — | `#order`; empty card `fade` |
| 2.15 | — | — | keyword `words`; 2.65 Hindi `fade` |
| 5.73 | — | — | number `type` |
| 7.01 | push to 1.04 by 9.6 | — | postmark date `stamp` (holds) |

## s067
Continues: s066
Section label: PART 3 · KYC AND PAN
In: cut · wide · changes from 1 May 2024: Finacle sends PAN with full name and DOB.
Layout: order card to left column (x 120–820, scale 0.55, y 200–510); under it (x 120–820, y 560–720) `round-postmark` with "1 MAY 2024 से" and Hindi "लागू बदलाव" 48 px beside. Right: `finacle-screen` scale 0.8 (x 940–1660, y 200–648); menu bar "Finacle"; three field rows typed: "PAN", "पूरा नाम", "जन्म तिथि" (Hindi 44 px, PAN Inter Bold 48 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | return to zoom 1 by 0.6 | — | card carried; `move` to left column |
| 0.74 | — | — | "1 MAY 2024 से" postmark `stamp` |
| 2.58 | — | — | "लागू बदलाव" `words` |
| 4.58 | — | — | finacle-screen `pop`; "Finacle" in bar `type` |
| 5.36 | — | — | field 1 "PAN" `type` |
| 7.30 | — | — | field 2 "पूरा नाम" `fade` |
| 8.70 | — | — | field 3 "जन्म तिथि" `fade` |

## s068
Continues: s067
Section label: PART 3 · KYC AND PAN
In: cut · wide → checks card · sent to Protean; the response checks; "Existing and Valid" alone is not enough.
Sub-shots: `#flow` 0.00 (carried), `#checks` 1.77.
`#flow`: ink arrow down from the screen to a white box "Protean" Inter Bold 60 px (x 1060–1540, y 760–900).
`#checks` layout: card x 160–1760, y 180–970. Title (y 240) "PAN response की जाँचें · SB Order 02/2024" Hindi/Inter 52 px red. Five rows y 300–970, ~130 each, red number badges (rows 2–5 come later). Row 1: "Existing and Valid" Inter Bold 56 px + Hindi "अकेले काफ़ी नहीं" 48 px right (x 1100) with slate cross.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#flow` carried; arrow `draw`; Protean box `pop` |
| 1.77 | — | — | `#checks`; card + title `fade` |
| 4.79 | — | — | row 1 badge `pop`; band on row 1 |
| 5.49 | — | — | "Existing and Valid" `words` |
| 7.12 | — | — | "अकेले काफ़ी नहीं" `words` |
| 8.15 | — | — | slate cross `draw` (holds) |

## s069
Continues: s068
Section label: PART 3 · KYC AND PAN
In: cut · wide · check 2 name/DOB match; check 3 no non-individual PAN.
Layout: as s068. Row 2 (y 430–560): "नाम या जन्म तिथि न मिले → matching PAN नहीं" 48 px. Row 3 (y 560–690): "Non-individual PAN" Inter Bold 52 px + "गैर-व्यक्तिगत PAN नहीं चलता" 44 px, slate cross; sub line (grey 40 px) "National Small Savings / राष्ट्रीय लघु बचत के खाते individuals के".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card carried with row 1 |
| 0.00 | — | — | row 2 `reveal`; band moves to row 2 |
| 3.35 | — | — | "matching PAN नहीं" `highlight` |
| 6.23 | — | — | row 3 `reveal`; band moves |
| 6.73 | — | — | row 3 Hindi `fade` |
| 7.83 | — | — | slate cross `draw` |
| 8.85 | — | — | sub line `words` (holds) |

## s070
Continues: s069
Section label: PART 3 · KYC AND PAN
In: cut · wide · check 4: Aadhaar–PAN linking with its three statuses; then "fill data carefully".
Layout: as s069. Row 4 (y 690–820): Hindi "Aadhaar–PAN linking अलग से देखें" 46 px (x 260), three chips at right x 1000–1740: "operative / सक्रिय", "inoperative / निष्क्रिय", "non-individual / गैर-व्यक्तिगत" (Inter Bold 40 px, Hindi 34 px). Row 5 (y 820–950): "data ध्यान से भरें" 48 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card carried, rows 1–3 |
| 0.00 | — | — | row 4 `reveal`; band moves to row 4 |
| 3.59 | — | — | chip 1 `pop` |
| 4.63 | — | — | chip 2 `pop` |
| 6.38 | — | — | chip 3 `pop` |
| 7.95 | — | — | row 5 `reveal`; band moves (holds) |

## s071
Continues: s070
Section label: PART 3 · KYC AND PAN
In: cut · wide → timeline · a typing error reports interest on someone else's PAN; take a valid PAN as soon as a trigger occurs.
Sub-shots: `#checks` 0.00 (carried), `#now` 6.49.
`#checks` row 5 gains: "typing गलती → ब्याज की जानकारी किसी और के PAN पर" 44 px (x 760).
`#now` layout: horizontal ink track x 200–1720 at y 600. Left end: red pill "Trigger" Inter Bold 60 px (x 200–500, y 520–680). At the same point, a green tick pin above (y 300–460): "valid PAN · तुरंत" 52 px. A bracket over the track from x 520 to 1700 (drawn next scene).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | checks card carried |
| 0.41 | — | — | row 5 consequence `words` |
| 2.74 | — | — | "किसी और के PAN" `highlight` |
| 6.49 | — | — | `#now`; track `draw` |
| 7.99 | — | — | Trigger pill `pop` |
| 9.01 | — | — | green pin + "valid PAN · तुरंत" `pop` (holds) |

## s072
Continues: s071
Section label: PART 3 · KYC AND PAN
In: cut · wide → compare · the 2-month window is not waiting time; then a fine difference.
Sub-shots: `#now` 0.00, `#fine` 4.90.
`#now`: bracket over the track x 520–1700, label "2 महीने की मोहलत" 52 px (y 470); under the track (y 760) "staff के लिए इंतज़ार का समय" 52 px, slate strike + slate cross.
`#fine` layout: Hindi title "एक बारीक फर्क" red 60 px (y 210, centred). Two cards x 160–900 and 1020–1760, y 290–900. Left: `consent-form-sheet` icon (scale 0.35, top-right corner); "SB-eKYC-AOF" Inter Bold 64 px, "e-KYC खाता खोलने का फ़ॉर्म" 44 px; "कुल balance या निवेश" 48 px; big "≥ ₹10 lakh" Inter Bold 88 px (y 760). Right card empty header until next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#now` carried; bracket `draw` |
| 0.88 | — | — | bracket label `words` |
| 1.70 | — | — | staff line `words` |
| 3.58 | — | — | slate strike `strike`; cross `draw` |
| 4.90 | — | — | `#fine`; title `words`; both cards `fade` |
| 7.14 | — | — | left term `words`; 7.64 Hindi `fade` |
| 11.08 | — | — | "कुल balance या निवेश" `words` |
| 13.44 | — | — | "≥ ₹10 lakh" `pop` (holds) |

## s073
Continues: s072
Section label: PART 3 · KYC AND PAN
In: cut · wide · AOF asks source of funds at ₹10 lakh and above; High risk boundary is above ₹10 lakh; two separate conditions.
Layout: as s072 `#fine`. Left card adds (y 840) "source of funds माँगता है" 44 px. Right card: "High risk" Inter Bold 64 px, "उच्च जोखिम की boundary" 44 px; big "> ₹10 lakh" Inter Bold 88 px (y 760); under it "₹10 lakh से ज़्यादा" 44 px. Bottom sand band x 160–1760, y 920–990: "दोनों शर्तें अलग" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | compare carried; "≥" `highlight` |
| 1.60 | — | — | left "source of funds माँगता है" `words` |
| 4.14 | — | — | right term `words`; 4.64 Hindi `fade` |
| 4.80 | — | — | "> ₹10 lakh" `pop` |
| 6.76 | — | — | "ज़्यादा" `highlight`; ">" `pulse` |
| 8.04 | — | — | bottom band `reveal`; text `words` (holds) |

## s074
Continues: no
Section label: PART 4 · PAPERLESS KYC
In: wipe (from right) · wide · two terms: e-KYC and CIF.
Layout: two rows, each a red key-term stamp left + white meaning card right. Row 1 y 180–540: stamp x 120–700 "e-KYC" Inter Bold 110 px white, "इलेक्ट्रॉनिक KYC" 52 px pale yellow; card x 760–1800: "Aadhaar authentication से customer की जानकारी electronically लेना" Hindi 48 px, two lines. Row 2 y 600–960: stamp "CIF" + "Customer Information File" Inter 40 px + "ग्राहक सूचना फ़ाइल" 48 px pale yellow; card: "Finacle में customer का record" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | e-KYC stamp `stamp` |
| 0.50 | — | — | Hindi `fade` |
| 1.30 | — | — | row 1 card `fade`; meaning `words` |
| 4.74 | — | — | "electronically" `highlight` |
| 6.38 | — | — | CIF stamp `stamp` |
| 7.60 | — | — | full form `words`; 8.72 Hindi `fade` |
| 9.66 | — | — | row 2 card `fade`; meaning `words` (holds) |

## s075
Continues: no
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → table · an account links to a CIF, a CIF is not an account; then three orders, three dates.
Sub-shots: `#link` 0.00, `#roll` 5.50.
`#link`: CIF box (white, red border) centre (960, 380), "CIF" Inter Bold 96 px; two `passbook` pieces (scale 0.8) at (560, 760) and (1360, 760), ink lines to the box. Right-bottom (x 1200–1760, y 900): "CIF ≠ खाता" 56 px.
`#roll`: table card x 120–1800, y 180–960. Red header (y 180–300): "Order" · "जारी" · "लागू" · "किसके लिए"; columns x 120–560, 560–860, 860–1200, 1200–1800. Three row slots y 320–520, 540–740, 760–960, empty.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | CIF box `pop` |
| 0.56 | — | — | passbooks `pop` `{stagger:0.2}`; lines `draw` |
| 2.98 | — | — | "CIF ≠ खाता" `words` |
| 4.44 | — | — | "≠" `pulse` |
| 5.50 | — | — | `#roll`; table card `fade` |
| 5.81 | — | — | header row `reveal` |
| 8.05 | — | — | empty rows `fade` (holds) |

## s076
Continues: s075
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → order card · SB Order 01/2025, issued 1 Jan, pan-India from 6 Jan 2025.
Sub-shots: `#roll` 0.00 (carried), `#o1` 1.63.
`#o1`: `sb-order-card` at (960, 560). Number "SB ORDER 01/2025" Inter Bold 110 px. Postmark "01 JAN 2025". Keyword line (y 690): "पूरे India में · 6 January 2025 से" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#roll` carried (empty rows) |
| 1.63 | — | — | `#o1`; card `fade`; number `type` |
| 3.27 | — | — | postmark `stamp` |
| 6.24 | — | — | keyword "पूरे India में" `words` |
| 7.70 | — | — | "6 January 2025 से" `words`; 8.53 `highlight` (holds) |

## s077
Continues: s076
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → table row 1 → order card 07/2025.
Sub-shots: `#roll` 0.00, `#o2` 8.50.
`#roll` row 1 (y 320–520): "SB Order 01/2025" Inter Bold 48 px · "1 Jan 2025" · "6 Jan 2025 · पूरे India" · "e-KYC CIF + single adult POSA · departmental offices" (Inter 40 px, Hindi 40 px, two lines).
`#o2`: `sb-order-card` at (960, 560), number "SB ORDER 07/2025" (postmark and keyword next scene).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#roll`; row 1 order, जारी, लागू cells `reveal` |
| 0.83 | — | — | covers cell: "e-KYC CIF" `words` |
| 3.71 | — | — | "+ single adult POSA" `words` |
| 6.57 | — | — | "departmental offices" `words`; band on row 1 |
| 8.50 | — | — | `#o2`; empty card `fade` |
| 10.17 | — | — | number `type` (holds) |

## s078
Continues: s077
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → table row 2 · issued 30 Apr, facility from 23 Apr 2025; single adult MIS, TD, KVP, NSC.
Sub-shots: `#o2` 0.00, `#roll` 6.37.
`#o2`: postmark "30 APR 2025"; keyword line "सुविधा 23 April 2025 से" 52 px.
`#roll` row 2 (y 540–740): "SB Order 07/2025" · "30 Apr 2025" · "23 Apr 2025" · "single adult: MIS · TD · KVP · NSC".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card carried; postmark `stamp` |
| 3.05 | — | — | keyword `words`; 3.69 "23 April 2025" `highlight` |
| 6.37 | — | — | `#roll`; row 2 order, जारी, लागू `reveal`; band moves to row 2 |
| 7.50 | — | — | "single adult:" `fade` |
| 8.95 | — | — | "MIS" `pop` |
| 10.17 | — | — | "TD" `pop` |
| 11.57 | — | — | "KVP" `pop` |
| 12.87 | — | — | "NSC" `pop` (holds) |

## s079
Continues: s078
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → order card 07A/2025, issued 7 July, facility from 27 June 2025.
Sub-shots: `#roll` 0.00, `#o3` 2.50.
`#o3`: `sb-order-card` at (960, 560): number "SB ORDER 07A/2025"; postmark "07 JUL 2025"; keyword "सुविधा 27 June 2025 से" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#roll` carried, rows 1–2 |
| 2.50 | — | — | `#o3`; card `fade` |
| 3.50 | — | — | number `type` |
| 4.98 | — | — | postmark `stamp` |
| 7.74 | — | — | keyword `words` |
| 8.50 | push to 1.04 by 11 | — | "27 June 2025" `highlight` (holds) |

## s080
Continues: s079
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → table full → CIF steps (block 1).
Sub-shots: `#roll` 0.00, `#cif1` 4.03.
`#roll` row 3 (y 760–960): "SB Order 07A/2025" · "7 Jul 2025" · "27 Jun 2025" · "RD · PPF के तय काम".
`#cif1`: Hindi title "CIF के कदम" red 60 px (y 210); three white step rows x 160–1760, y 290–970 (~220 each), red number badges. Step 1 (y 290–510): "तय PA, local भाषा में consent समझाकर" 48 px; chips "SB-eKYC-1" (Inter Bold 48) and later "+ SB-eKYC-AOF · खाता खोलने पर".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | return to zoom 1 by 0.5 | — | `#roll`; row 3 cells `reveal`; band moves to row 3 |
| 1.16 | — | — | "RD · PPF" `pop` |
| 2.90 | — | — | "के तय काम" `words` |
| 4.03 | — | — | `#cif1`; title `words`; card `fade` |
| 8.45 | — | — | step 1 badge `pop`; text `words` |
| 11.75 | — | — | "SB-eKYC-1" chip `pop` (holds) |

## s081
Continues: s080
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · AOF too when opening; step 2: the menu to create e-KYC CIF or re-KYC.
Layout: as `#cif1`. Step 1 adds chip "SB-eKYC-AOF" + Hindi "खाता खोलना हो तो" 40 px. Step 2 (y 530–750): "e-KYC CIF बनाना या re-KYC" 48 px; grey sub "Aadhaar, PAN, mobile से search" 40 px; space at right for menu chip (next scene).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | block carried |
| 0.94 | — | — | "खाता खोलना हो तो" `fade` |
| 2.92 | — | — | "SB-eKYC-AOF" chip `pop` |
| 6.76 | — | — | step 2 badge `pop`; band moves to step 2 |
| 7.82 | — | — | "e-KYC CIF बनाना" `words` |
| 10.08 | — | — | "या re-KYC" `words` |
| 11.30 | — | — | sub line `fade` (holds) |

## s082
Continues: s081
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → block 2 · ECCRC; ECMRC with customer present; UIDAI data not changed by hand.
Sub-shots: `#cif1` 0.00, `#cif2` 13.26.
`#cif1` step 2 right: red menu chips "ECCRC" (Inter Bold 56 px) and "ECMRC · बदलाव, customer मौजूद" (x 1180–1740). Step 3 (y 770–970): "UIDAI से आई जानकारी" 48 px; grey sub "नाम, जन्म तिथि, gender, पता, PIN, photo, care-of" 40 px; `fingerprint-scanner` (scale 0.45) at right.
`#cif2`: same card style, title "CIF के कदम (आगे)"; step 4 (y 290–510): "UIDAI data हाथ से नहीं बदलता" 48 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | ECCRC chip `stamp` |
| 1.74 | — | — | ECMRC chip `pop` |
| 4.00 | — | — | "बदलाव" `highlight` |
| 7.06 | — | — | "customer मौजूद" `highlight` |
| 9.56 | — | — | step 3 `reveal`; scanner `pop`; band moves |
| 12.10 | — | — | sub fields `words` |
| 13.26 | — | — | `#cif2`; card + step 4 `fade` (holds) |

## s083
Continues: s082
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · only a missing care-of may be filled; PAN and CIF number; supervisor checks and signs.
Layout: `#cif2`. Step 4 grows a sub line: "सिर्फ न आया care-of भर सकते हैं · कमी हो → Aadhaar correction या paper" 40 px. Step 5 (y 530–750): "PAN validate · CIF number consent form पर" 46 px. Step 6 (y 770–970): "Supervisor" Inter Bold 52 px + "पर्यवेक्षक" 40 px; "inquiry से CIF जाँचकर consent form पर sign" 46 px; `consent-form-sheet` (scale 0.3) at right with a signature line drawn.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | step 4 carried |
| 2.06 | — | — | step 4 sub `words`; "care-of" `highlight` |
| 3.20 | — | — | step 5 `reveal`; band moves |
| 3.72 | — | — | step 6 badge `pop`; term `words`; 4.22 Hindi `fade` |
| 5.38 | — | — | "inquiry से CIF जाँचकर" `words`; band moves |
| 8.68 | — | — | form sheet `pop` |
| 10.28 | — | — | signature line `draw` (holds) |

## s084
Continues: no
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · converting an old customer's CIF: signature check first, CIF number unchanged.
Layout: Hindi title "पुराने customer का CIF → e-KYC CIF" red 56 px (y 210). Checklist card x 160–1760, y 290–970, four rows (~165 each), red badges. Row 1: "पहले: consent form का signature, Finacle से मिलाएँ" 48 px with `finacle-screen` tiny icon (scale 0.25) right. Row 2: "CIF number वही रहता है" 48 px. Row 3: "ECMRC से बदलाव · customer मौजूद" (Inter Bold + Hindi 46 px). Row 4 (80% match) next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | title + card `fade` |
| 3.20 | — | — | row 1 `reveal`; band on row 1 |
| 4.82 | — | — | "signature" `highlight`; icon `pop` |
| 7.12 | — | — | row 2 `reveal`; band moves |
| 8.72 | — | — | "वही" `underline` |
| 9.04 | — | — | row 3 `reveal` (unvoiced here, named in s082; holds); band stays on row 2 |

## s085
Continues: s084
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → POSA screen · Phase I SOP: name and gender match above 80%; then POSA transactions.
Sub-shots: `#conv` 0.00, `#posa` 7.26.
`#conv` row 4: "Phase I SOP: नाम + gender मिलान" 46 px, big "> 80%" Inter Bold 64 px right.
`#posa` layout: key-term red pill top (x 160–1000, y 180–330) "POSA" Inter Bold 80 px, "डाकघर बचत खाता" 44 px pale yellow; right (x 1060–1760) Hindi "Phase I: single adult savings खाते" 48 px, then "Basic Savings Account / मूल बचत खाता समेत" (next scene). 2×2 menu grid below (y 440–960) arrives next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#conv` carried |
| 0.52 | — | — | row 4 `reveal`; band moves to row 4 |
| 4.94 | — | — | "> 80%" `pop` |
| 5.92 | — | — | "से ज़्यादा" `highlight` |
| 7.26 | — | — | `#posa`; pill `pop`; 7.76 Hindi `fade` |
| 9.16 | — | — | "Phase I: single adult savings खाते" `words` (holds) |

## s086
Continues: s085
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → Aadhaar deposit/withdrawal card · incl. Basic Savings Account; four menus; Aadhaar deposit needs no pay-in-slip.
Sub-shots: `#posa` 0.00, `#auth` 5.28.
`#posa`: line "Basic Savings Account" Inter Bold 48 px + "मूल बचत खाता समेत" 40 px (x 1060, y 360). Grid of four white menu cards (x 160–940 / 980–1760, y 440–690 / 710–960): "CASBAO · खाता खोलना", "CASBAM · बदलाव", "CTM · नकद लेनदेन", "CXFER · transfer" (code Inter Bold 72 px, Hindi 46 px).
`#auth`: left: Photo `biometric-fingerprint-scanner` cut-out (white border, 2° tilt, x 140–640, y 260–700, caption "Aadhaar authentication") — drawn fallback `fingerprint-scanner` scale 1.2. Right card x 720–1800, two rows: "जमा" 56 px (y 330) → "pay-in-slip नहीं" 52 px; "निकासी" (y 640) next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | Basic Savings line `words`; 0.50 Hindi `fade` |
| 2.88 | — | — | four menu cards `pop` `{stagger:0.3}` |
| 5.28 | — | — | `#auth`; photo `slide` from left |
| 6.36 | — | — | caption `fade` |
| 8.24 | — | — | "जमा" `fade`; band on row |
| 9.64 | — | — | "pay-in-slip नहीं" `words` (holds) |

## s087
Continues: s086
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → order card · any amount; withdrawal up to ₹20,000 without voucher; limit from SB Order 03/2026.
Sub-shots: `#auth` 0.00, `#o4` 9.20.
`#auth` row 1 adds "रकम कितनी भी हो" 44 px grey; row 2 (y 600–900): "निकासी" 56 px, "₹20,000 तक · voucher नहीं" 52 px; small "सीमा" tag.
`#o4`: `sb-order-card` at (960, 560): number "SB ORDER 03/2026"; keyword "Aadhaar से POSA निकासी · ₹20,000 तक voucher नहीं" 46 px. Postmark next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#auth` carried; "रकम कितनी भी हो" `words` |
| 1.62 | — | — | row 2 "निकासी" `fade`; band moves |
| 3.86 | — | — | "₹20,000 तक" `pop`; `highlight` |
| 5.32 | — | — | "voucher नहीं" `words` |
| 9.20 | — | — | `#o4`; card `fade`; number `type` |
| 10.16 | — | — | keyword `words` (holds) |

## s088
Continues: s087
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → paper-process card · 28 April 2026; big withdrawals and someone else's deposit go by paper; customer's choice.
Sub-shots: `#o4` 0.00, `#paper` 2.02.
`#paper` layout: key-term stamp left x 120–640, y 220–600: "Paper process" Inter Bold 72 px, "काग़ज़ी प्रक्रिया" 48 px pale yellow; `consent-form-sheet` below it (scale 0.6). Right card x 720–1800: two rows "बड़ी निकासी" (y 300) and "किसी दूसरे व्यक्ति की जमा" (y 460), 52 px; bottom sand band (x 720–1800, y 640–960): "e-KYC customer paper वाला लेनदेन चुने" 48 px (two lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#o4` carried; postmark "28 APR 2026" `stamp` |
| 2.02 | — | — | `#paper`; stamp `stamp`; row 1 `words` |
| 2.52 | — | — | stamp Hindi `fade` |
| 4.30 | — | — | row 2 `words`; band moves |
| 6.44 | — | — | form sheet `pop` |
| 8.12 | — | — | bottom band `reveal`; text `words` (holds) |

## s089
Continues: s088
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → posting screen · the PO cannot refuse; Aadhaar entries post directly, no separate checker.
Sub-shots: `#paper` 0.00, `#post` 2.68.
`#paper` band adds "post office मना नहीं कर सकता" with green tick.
`#post` layout: `finacle-screen` (scale 1, x 160–1060, y 240–800); menu bar "Finacle"; fields "Aadhaar entry", "सीधे post". Right x 1140–1760: Hindi "Aadhaar वाली entries सीधे post" 52 px (y 360); "अलग checker verification" Inter/Hindi 48 px (y 560) + "नहीं" with slate cross (y 640).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#paper` carried; "मना नहीं कर सकता" `words` |
| 1.98 | — | — | green tick `draw` |
| 2.68 | — | — | `#post`; screen `pop` |
| 3.58 | — | — | field "Aadhaar entry" `type` |
| 4.08 | — | — | "सीधे post" `round-postmark` `stamp` on screen; right line `words` |
| 7.44 | — | — | "checker verification" `words` |
| 8.56 | — | — | "नहीं" + slate cross `draw` (holds) |

## s090
Continues: s089
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → trap · supervisor checks still apply; the trap option.
Sub-shots: `#post` 0.00, `#trap` 5.22.
`#post` right adds (y 780–940) green tick + "Supervisor की inquiry + तय जाँचें · फिर भी लागू" 46 px.
`#trap`: Component: `exam-trap` — moulded: full-width red banner x 120–1800, y 200–400 with yellow triangle and label "परीक्षा का जाल" pale yellow 56 px (no English label). Drop the two number cards; one white card x 120–1800, y 460–760: "विकल्प:" grey 44 px, then "direct posting से supervisor की जाँच खत्म" 56 px (struck next scene). Remember bar (sand, y 800–960): "supervisor की जाँच लागू रहती है" 48 px (next scene).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#post` carried |
| 0.38 | — | — | supervisor line `words` |
| 4.64 | — | — | green tick `draw` |
| 5.22 | — | — | `#trap`; banner `reveal`; option card + "विकल्प:" `fade` |
| 6.22 | — | — | option text `words` |
| 8.92 | — | — | "जाँच खत्म" `highlight` (holds) |

## s091
Continues: s090
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → opening card · "wrong"; then MIS, TD, KVP, NSC opening; step 1 biometric consent.
Sub-shots: `#trap` 0.00, `#open` 1.60.
`#trap`: slate strike + slate cross on the option; "गलत" 60 px slate; remember bar.
`#open` layout: header row of four scheme chips y 170–330 across x 160–1760: "MIS / मासिक आय योजना", "TD / सावधि जमा", "KVP / किसान विकास पत्र", "NSC / राष्ट्रीय बचत पत्र" (Inter Bold 56, Hindi 34 px), plus Hindi "खोलना" 48 px at end. Step card x 160–1760, y 360–980, five rows ~124 each, red badges. Row 1: "Data entry से पहले biometric consent" 46 px, `fingerprint-scanner` scale 0.25 right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#trap` carried; option `strike` (slate) |
| 0.74 | — | — | slate cross `draw`; "गलत" `fade`; remember bar `reveal` |
| 1.60 | — | — | `#open`; step card `fade` |
| 1.80 | — | — | MIS `pop`; 3.26 TD; 4.18 KVP; 5.68 NSC |
| 6.46 | — | — | "खोलना" `fade` |
| 7.36 | — | — | row 1 `reveal`; band on row 1 |
| 9.06 | — | — | scanner icon `pop` (holds) |

## s092
Continues: s091
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · step 2 second biometric before submit; step 3 no deposit voucher, amount on SB-eKYC-AOF is the deposit.
Layout: as `#open`. Row 2: "submit से पहले दूसरा biometric authentication" 46 px + scanner icon. Row 3: "Deposit voucher नहीं · SB-eKYC-AOF में लिखी रकम = deposit" 44 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card carried, row 1 |
| 0.90 | — | — | row 2 `reveal`; band moves |
| 2.42 | — | — | "दूसरा" `highlight`; scanner icon `pop` |
| 5.46 | — | — | row 3 `reveal`; band moves |
| 6.96 | — | — | "voucher नहीं" `highlight` |
| 8.34 | — | — | "SB-eKYC-AOF में लिखी रकम" `words` |
| 12.60 | — | — | "= deposit" `pop` (holds) |

## s093
Continues: s092
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · step 4 money from depositor's POSA: Single or Joint B; Joint B operated by each separately.
Layout: as s092. Row 4: "पैसा depositor के POSA से → खाता Single या Joint B" 44 px; terms "Single / एकल" and "Joint B / संयुक्त B" as small bold chips right (x 1340–1740); grey sub line (36 px, within row) "Joint B: हर joint depositor अलग से चला सकता".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card carried, rows 1–3 |
| 0.00 | — | — | row 4 `reveal`; band moves |
| 3.68 | — | — | "Single" chip `pop`; 4.18 "एकल" `fade` |
| 5.04 | — | — | "Joint B" chip `pop`; 5.54 "संयुक्त B" `fade` |
| 6.72 | — | — | sub line `words` |
| 9.72 | — | — | "अलग से" `highlight` (holds) |

## s094
Continues: s093
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → RD/PPF card · step 5 no SB-7; then the RD/PPF order's six operations.
Sub-shots: `#open` 0.00, `#rd1` 5.08.
`#open` row 5: "SB-7 withdrawal form नहीं लिया जाता" 46 px, slate cross on a small "SB-7" chip.
`#rd1` layout: header (y 170–330): "RD · PPF" Inter Bold 72 px + "आवर्ती जमा · लोक भविष्य निधि" 40 px; right "SB Order 07A/2025 · छह काम" 48 px. Three white rows x 160–1760, y 380–960 (block 1 of 2), numbered 1–3, Hindi 56 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card carried, rows 1–4 |
| 0.00 | — | — | row 5 `reveal`; band moves |
| 1.42 | — | — | "SB-7" chip `pop` |
| 3.70 | — | — | slate cross `draw` on chip |
| 5.08 | — | — | `#rd1`; header `fade`; "RD · PPF" `pop` |
| 6.70 | — | — | "SB Order 07A/2025" `fade` |
| 7.44 | — | — | "छह काम" `words`; empty rows `fade` (holds) |

## s095
Continues: s094
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · the six operations in two blocks of three.
Sub-shots: `#rd1` 0.00, `#rd2` 5.22.
`#rd1` rows: 1 "खाता खोलना" · 2 "जमा" · 3 "loan खाता खोलना".
`#rd2`: same header, three rows numbered 4–6: 4 "loan देना" · 5 "loan चुकाना" · 6 "PPF निकासी". Rows 56 px Hindi.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#rd1` carried |
| 1.18 | — | — | row 1 `reveal`; band on it |
| 2.28 | — | — | row 2 `reveal`; band moves |
| 3.34 | — | — | row 3 `reveal`; band moves |
| 5.22 | — | — | `#rd2`; row 4 `reveal`; band |
| 6.62 | — | — | row 5 `reveal`; band moves |
| 8.44 | — | — | row 6 `reveal`; band moves (holds) |

## s096
Continues: s095
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → conditions card · no voucher at any amount; scheme conditions unchanged.
Sub-shots: `#rd2` 0.00, `#cond` 4.16.
`#rd2`: sand band under the rows (y 880–970 — rows compress up 40 px at 0) "voucher नहीं · रकम कितनी भी हो" 48 px.
`#cond` layout: Hindi title "scheme की शर्तें वैसी ही" red 60 px (y 220). Four white cards in a row x 160–1760 (each 370 wide, y 340–760): "पात्रता", "जमा", "loan", "निकासी" 60 px, each with a green tick beneath. Bottom (y 860) "शर्तें वैसी ही रहती हैं" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#rd2` carried; band `reveal`; "voucher नहीं" `words` |
| 2.28 | — | — | "रकम कितनी भी हो" `highlight` |
| 4.16 | — | — | `#cond`; title `words` |
| 4.94 | — | — | card "पात्रता" `pop` |
| 6.02 | — | — | "जमा" `pop`; 7.00 "loan" `pop`; 8.28 "निकासी" `pop` |
| 9.04 | — | — | bottom line `words`; ticks `draw` `{stagger:0.15}` (holds) |

## s097
Continues: s096
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → records table · don't apply the POSA ₹20,000 limit to RD and PPF; records next.
Sub-shots: `#cond` 0.00, `#rec1` 6.37.
`#cond`: chip "POSA ₹20,000 सीमा" 52 px (x 160–900, y 880–980) with ink arrow to "RD · PPF" (x 1100) and a slate strike + cross on the arrow.
`#rec1` layout: table card x 120–1800, y 180–960; red header "Records / अभिलेख" + "कितने समय" column (x 1350–1800). Four rows (block 1) y 320–960, 160 each: 1 "consent forms रोज़ CBS-CPC को · अलग bundle" · 2 "Physical consent forms · हमेशा" · 3 "scan · 7 साल" · 4 "DBT mandate forms · post office में · 10 साल".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#cond` carried; chip `pop` |
| 1.18 | — | — | "₹20,000" `highlight` |
| 2.88 | — | — | arrow `draw`; "RD · PPF" `fade` |
| 5.04 | — | — | slate strike on arrow `draw`; cross `draw` |
| 6.37 | — | — | `#rec1`; header `fade` |
| 7.33 | — | — | row 1 `reveal` (unvoiced; holds through next scene) |

## s098
Continues: s097
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · physical forms permanently; scans 7 years; DBT mandate forms 10 years.
Layout: as `#rec1`. Row 2 "Physical consent forms" (Inter Bold 48) + "हमेशा के लिए"; row 3 "scan" + "7 साल"; row 4 "DBT mandate forms" + "प्रत्यक्ष लाभ अंतरण" 34 px + "10 साल · post office में". Durations Inter Bold 64 px in the right column.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | table carried, row 1 |
| 0.00 | — | — | row 2 `reveal`; band moves |
| 1.56 | — | — | "हमेशा" `pop` |
| 3.12 | — | — | row 3 `reveal`; band moves |
| 3.78 | — | — | "7 साल" `pop` |
| 5.88 | — | — | row 4 `reveal`; band moves; 6.38 Hindi `fade` |
| 7.24 | — | — | "10 साल" `pop` (holds) |

## s099
Continues: s098
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → records block 2 · mask first 8 Aadhaar digits; SBCO matching.
Sub-shots: `#rec1` 0.00, `#rec2` 1.88.
`#rec2` layout: same table frame, block 2 rows y 320–960 (~210 each): 1 "हर form और copy पर Aadhaar के पहले 8 अंक छिपे" 46 px + visual "XXXX XXXX ▢▢▢▢" Inter Bold 64 px; 2 "SBCO" Inter Bold 52 + "बचत बैंक नियंत्रण संगठन" 34 px + "debit–credit मिलान में Aadhaar वाले लेनदेन भी" 44 px; 3 "EKYC Long Book Detailed Report · HFINRPT" Inter Bold 46 px + "रिपोर्ट" 40 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#rec1` carried, row 4 band |
| 1.88 | — | — | `#rec2`; row 1 `reveal`; band on it |
| 3.26 | — | — | "XXXX XXXX" `type`; "8 अंक" `highlight` |
| 5.82 | — | — | row 2 "SBCO" `pop`; 6.32 Hindi `fade`; band moves |
| 7.34 | — | — | "debit–credit मिलान" `words` |
| 8.56 | — | — | row 3 `reveal` (unvoiced) |

## s100
Continues: s099
Section label: PART 4 · PAPERLESS KYC
In: cut · wide · SBCO counts Aadhaar transactions too.
Layout: as `#rec2`, all three rows on.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | block 2 carried; band back on row 2 |
| 0.80 | — | — | "में Aadhaar वाले लेनदेन भी" `words` |
| 1.70 | — | — | "भी" `underline` (holds to cut) |

## s101
Continues: no
Section label: RECAP · PARTS 3–4
In: fade · wide · recap envelope opens; row 1 KYC.
Component: `recap-card` — moulded: one envelope x 160–1760, y 160–990; flap (y 160–320) "दोहराव · Part 3 और 4" red 52 px; wax seal with "5". Five rows (y 330–990, ~130 each): English term bold 52 px left, Hindi 36 px under, yellow fact pill right (x 980–1700), green tick at x 1730. No "RECAP" English label.
Row 1: "KYC / अपने ग्राहक को जानिए" · pill "Master Circular No. 2".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | envelope + flap `fade` |
| 1.48 | — | — | flap title `words`; seal `stamp` |
| 5.46 | — | — | row 1 term `words`; 5.96 Hindi `fade` |
| 6.64 | — | — | pill "Master Circular No. 2" `reveal` |

## s102
Continues: s101
Section label: RECAP · PARTS 3–4
In: cut · wide · corrigendum fixed "exceeds"; row 2 PAN triggers.
Layout: as s101. Row 1 gains a second pill "Corrigendum: exceeds" (smaller, under the first, x 980–1700). Row 2: "PAN triggers / PAN कब ज़रूरी" · pill holds "₹50,000 · ₹1 lakh · ₹10,000 · 2 महीने" built piece by piece.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | envelope carried |
| 0.78 | — | — | "Corrigendum: exceeds" pill `pop` |
| 2.58 | — | — | row 1 tick `draw` |
| 3.80 | — | — | row 2 term `words`; 4.30 Hindi `fade`; band moves |
| 5.36 | — | — | "₹50,000" `fade` in pill |
| 6.40 | — | — | "₹1 lakh" `fade` |

## s103
Continues: s102
Section label: RECAP · PARTS 3–4
In: cut · wide · ₹10,000 monthly, each "more than", 2 months; row 3 online PAN verification.
Layout: as s102. Row 3: "Online PAN verification / ऑनलाइन PAN सत्यापन" · pill "नाम + जन्म तिथि मिलान".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | envelope carried; "₹10,000" `fade` in row 2 pill |
| 1.76 | — | — | small "हर एक से ज़्यादा" 36 px `fade` under the pill |
| 3.28 | — | — | "2 महीने" `fade`; row 2 tick `draw` |
| 4.76 | — | — | row 3 term `words`; 5.26 Hindi `fade`; band moves |
| 6.98 | — | — | pill `reveal` |
| 8.80 | — | — | row 3 tick `draw` |

## s104
Continues: s103
Section label: RECAP · PARTS 3–4
In: cut · wide · ECCRC/ECMRC; the e-KYC rollout order.
Layout: as s103. Row 4: "ECCRC · ECMRC" / "बनाना · बदलाव" · pill "customer मौजूद". Row 5: "e-KYC" / "क्रम" · pill chain "POSA (पूरे India) → MIS · TD · KVP · NSC → RD · PPF".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | envelope carried; row 4 "ECCRC" `words`; band moves |
| 1.08 | — | — | "बनाना" `fade` |
| 1.90 | — | — | "ECMRC" `words`; 2.98 "बदलाव" `fade` |
| 3.40 | — | — | pill `reveal`; row 4 tick `draw` |
| 3.80 | push to 1.05 on row 5 by 15 | — | row 5 term `words`; band moves |
| 4.58 | — | — | "POSA (पूरे India)" `fade` |
| 7.38 | — | — | "→ MIS · TD · KVP · NSC" `reveal` |
| 12.94 | — | — | "→ RD · PPF" `reveal` |
| 15.02 | — | — | row 5 tick `draw` (holds; camera stays; next part wipes in) |
## s105
Continues: no
Section label: PART 5 · TDS
In: wipe (from right) · medium · TDS defined: money held back at payment/credit time under income-tax law.
Layout: key-term stamp card left x 120–820, y 200–900 ("TDS" Inter Bold 120 white, y 420; "Tax Deducted at Source" 52 white y 560; "स्रोत पर कर कटौती" 48 pale yellow y 640). Meaning card right (white, #ead9a8) x 900–1800, y 200–900, three Hindi rows 52 px at y 340 / 540 / 740 with small ink icons at x 960 (rupee-stack scale 0.35 on row 3).
Component: key-term — stamp card + meaning card only; no exam pill, no chain.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card drawn, "TDS" pop |
| 0.98 | — | — | "Tax Deducted at Source" words |
| 3.70 | — | — | "स्रोत पर कर कटौती" fade |
| 4.24 | — | — | meaning card fade; row 1 "भुगतान या credit के समय" words |
| 6.50 | — | — | row 2 "income-tax कानून के तहत" words |
| 8.78 | — | — | row 3 "रोकी गई रकम" words + rupee-stack pop; highlight row 3 at 9.52 |

## s106
Continues: no
Section label: PART 5 · TDS
In: cut · medium · TDS limit is not the tax-exemption limit; no TDS can still mean taxable interest.
Layout: two white cards side by side y 200–560: left x 120–860 "TDS की सीमा" 60 px; right x 1060–1800 "tax छूट की सीमा" 60 px; slate "≠" 120 px at (960, 380). Sand strip x 120–1800, y 640–940: line 1 "TDS न कटे," 56 px y 740; line 2 "तब भी ब्याज taxable हो सकता है" 56 px y 850.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card pop with text |
| 1.56 | — | — | right card pop with text |
| 3.08 | — | — | "≠" stamp (slate) |
| 3.86 | — | — | sand strip reveal from left; line 1 words |
| 5.44 | — | — | line 2 words; underline "taxable" at 6.70 |

## s107
Continues: no
Section label: PART 5 · TDS
In: cut · medium · Trap named, then the first old order: SB Order 37/2021.
Sub-shots: `#trap` 0.00, `#orders` 4.00.
Layout `#trap`: exam-trap banner x 80–1840, y 150–340 ("EXAM TRAP · परीक्षा का जाल", line "TDS की सीमा ≠ tax छूट की सीमा" white 56, Hindi only since no term); two cards below y 400–760 (left "TDS की सीमा", right with yellow border "tax छूट की सीमा"); sand remember bar y 810–960 "TDS न कटे, तब भी ब्याज taxable हो सकता है" amber 48.
Layout `#orders`: two `sb-order-card` at scale 0.55 (770×308): left x 120–890, y 300–608; right slot x 1030–1800 empty until s108. Keyword lines in Hindi 48 px beneath at y 680.
Component: exam-trap — drop stamps and closing lines.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#trap`: two cards + remember bar shown |
| 1.72 | — | — | banner stamp; trap line words |
| 4.00 | — | — | cut to `#orders` (trap held 2+ s) |
| 4.32 | — | — | left order card draw |
| 5.56 | — | — | "SB ORDER 37/2021" type |
| 7.66 | — | — | postmark "22 Nov 2021" stamp |

## s108
Continues: s107
Section label: PART 5 · TDS
In: cut · medium · 37/2021 = SCSS TDS deduct / not deduct; then SB Order 13/2023.
Layout: as s107 `#orders`; keyword under left card "SCSS: TDS काटना / न काटना" 48 px y 680–740; right card x 1030–1800, y 300–608.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card 37/2021 held |
| 0.50 | — | — | left keyword words; highlight "न काटना" at 4.32 |
| 6.64 | — | — | right order card draw |
| 7.86 | — | — | "SB ORDER 13/2023" type |
| 9.86 | — | — | postmark "31 May 2023" stamp |

## s109
Continues: s108
Section label: PART 5 · TDS
In: cut · medium · 13/2023 = TDS on SCSS and MSSC interest; then SB Order 06/2025.
Sub-shots: `#orders` 0.00, `#order06` 8.04.
Layout `#orders`: keyword under right card "SCSS और MSSC ब्याज पर TDS" 48 px y 680–740. `#order06`: `sb-order-card` standard, centred (960, 560), 1400×560.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both order cards held |
| 0.56 | — | — | right keyword words; highlight "TDS" at 5.22 |
| 8.04 | — | — | cut to `#order06`: card drawn |
| 9.64 | — | — | "SB ORDER 06/2025" type |
| 11.34 | — | — | postmark "4 Apr 2025" stamp |

## s110
Continues: s109
Section label: PART 5 · TDS
In: cut · medium · Changes from 1 April 2025; threshold table begins.
Sub-shots: `#order06` 0.00, `#limits` 3.50.
Layout `#order06`: keyword line "TDS के बदलाव" 52 px on card y 700; `round-postmark` "1 Apr 2025 से" at (1660, 880) scale 0.7. `#limits`: table card x 160–1760, y 190–820; red header y 190–290 "जमाकर्ता" | "सालाना ब्याज की सीमा"; row 1 y 300–520, row 2 y 530–700; value column x 1300–1720; source grey 34 px y 780 "SB Order 06/2025 · 1 April 2025 से"; sand footer band y 860–970 (empty till s111).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | order card 06/2025 held |
| 0.30 | — | — | keyword words |
| 0.80 | — | — | postmark stamp |
| 3.50 | — | — | cut to `#limits`: card + header + source drawn |
| 6.86 | — | — | row 1 "Resident individual" bold 52 type; "निवासी व्यक्ति" 44 fade 7.40 |
| 9.32 | — | — | row 1 grey line "FY में किसी भी समय 60 या ज़्यादा" words; highlight "60 या ज़्यादा" 11.54 |

## s111
Continues: s110
Section label: PART 5 · TDS
In: cut · medium · Limits ₹1,00,000 / ₹50,000; TDS only when the total exceeds.
Layout: as `#limits`; values Inter Bold 72 right column; footer band text "TDS: कुल ब्याज सीमा से ज़्यादा (exceeds) हो, तब" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 value "₹1,00,000" pop; row 1 band soft yellow |
| 0.38 | — | — | row 2 "बाकी depositors" words; band moves to row 2 |
| 2.94 | — | — | "₹50,000" pop |
| 3.72 | — | — | footer band reveal; text words |
| 6.20 | — | — | highlight "कुल ब्याज" |
| 8.10 | — | — | underline "exceeds" |

## s112
Continues: no
Section label: PART 5 · TDS
In: cut · medium · The 2021 and 2023 tables are read with these limits.
Layout: left column, two `sb-order-card` at scale 0.42: 37/2021 x 120–708, y 210–445 (postmark "22 Nov 2021"); 13/2023 x 120–708, y 520–755. Right white card x 860–1800, y 210–960: "SB Order 06/2025" bold 52 y 300; two value chips y 420–560 / 600–740 "₹1,00,000 · 60+" and "₹50,000 · बाकी"; Hindi line 52 px y 860 "इन्हीं सीमाओं के साथ पढ़ें". Two red arrows from left cards to right card.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 37/2021 card shown |
| 2.14 | — | — | 13/2023 card pop |
| 4.32 | — | — | right card + chips fade |
| 5.00 | — | — | arrows draw (stagger 0.2) |
| 6.68 | — | — | Hindi line words; highlight chips 7.52 |

## s113
Continues: no
Section label: PART 5 · TDS
In: cut · medium · Total interest = all SCSS + MSSC interest of one payee; no separate limit per account.
Layout: left `person-icons` #adult at (300, 760) scale 1.6; label "Payee" bold 56 y 830 + "भुगतान पाने वाला" 44 y 890. Middle cards x 600–1060: "SCSS" y 200–430, "MSSC" y 560–790, each with `rupee-stack` scale 0.4 and slate tag "अलग सीमा" beneath (y 450 / 810). Right sum card x 1300–1800, y 330–720 "कुल ब्याज" 64. Arrows draw from both cards to sum card, grey label "मिला या credit हुआ" 40 y 520.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sum card with "कुल ब्याज" shown |
| 1.28 | — | — | payee icon + labels pop |
| 2.86 | — | — | SCSS card pop |
| 4.70 | — | — | MSSC card pop |
| 6.10 | — | — | arrows draw; label fade |
| 8.22 | — | — | sum card pulse |
| 9.66 | — | — | both "अलग सीमा" tags fade |
| 11.70 | — | — | tags strike (slate) |

## s114
Continues: no
Section label: PART 5 · TDS
In: cut · medium · Example: senior gets exactly ₹1,00,000: not above the limit.
Layout: heading "उदाहरण" red 56 at (120, 210). Left white card x 120–860, y 280–760: "Resident senior citizen" bold 60, "निवासी वरिष्ठ नागरिक" 44, "कुल ब्याज" 48, value 96 bold. Right card x 1060–1800, y 280–760: "सीमा" 48 + "₹1,00,000" 96. Slate "=" 110 at (960, 520). `round-postmark` "ज़्यादा नहीं" at (1640, 640). Sand rule strip x 120–1800, y 820–960: "TDS: कुल ब्याज सीमा से ज़्यादा (exceeds) हो, तब".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule strip shown (carried rule) |
| 0.22 | — | — | "उदाहरण" type |
| 1.94 | — | — | left card + term words; Hindi fade 2.50 |
| 3.50 | — | — | "कुल ब्याज" fade |
| 4.74 | — | — | "₹1,00,000" count (en-IN) to 6.30 |
| 7.62 | — | — | right card + "=" pop |
| 8.62 | — | — | postmark stamp "ज़्यादा नहीं" |

## s115
Continues: s114
Section label: PART 5 · TDS
In: cut · medium · "Exceeds" decides it; then SCSS settings: valid PAN, right TDS status at CIF and account level.
Sub-shots: `#example` 0.00, `#settings` 3.91.
Layout `#settings`: `finacle-screen` x 120–1020, y 260–820; menu bar "CIF"; field rows "PAN: valid" and "TDS status: सही" 48. Right x 1100–1800: "SCSS" bold 96 y 330 + "वरिष्ठ नागरिक बचत योजना" 44 y 400 + "settings" grey 48 y 470; two chips y 600–720 "CIF level", y 760–880 "खाता level" with green ticks.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#example` held |
| 0.26 | — | — | underline "exceeds" + highlight (hold to 3.91) |
| 3.91 | — | — | cut to `#settings`: screen drawn |
| 4.11 | — | — | "SCSS" pop; Hindi fade 4.60 |
| 7.47 | — | — | field "PAN: valid" type |
| 9.31 | — | — | field "TDS status" type; "सही" green tick 10.33 |
| 11.55 | — | — | "CIF level" chip pop |
| 13.01 | — | — | "खाता level" chip pop; both ticks draw 13.57 |

## s116
Continues: no
Section label: PART 5 · TDS
In: cut · medium · Rate 10% with valid PAN; 20% without or invalid PAN (SCSS setting).
Layout: two white cards y 220–900: left x 120–900 red header "Valid PAN" bold 64 + "वैध PAN" 44; value "10%" Inter Bold 200 at y 680. Right x 1020–1800, header "No / Invalid PAN" 64 + "PAN नहीं या अमान्य" 44; small sand tag "SCSS setting" 44 y 520; value "20%" 200.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card + header pop |
| 2.70 | — | — | "10%" count |
| 4.12 | — | — | right card + header pop; Hindi fade 4.60 |
| 7.46 | — | — | "SCSS setting" tag fade |
| 11.24 | — | — | "20%" count; pulse 11.9 |

## s117
Continues: no
Section label: PART 5 · TDS
In: cut · medium · No-tax declaration on Form 121; valid one → CSCAM update same day.
Layout: left `consent-form-sheet` scale 1.2 at (360, 600) (x 110–610), header band text "Form 121" white bold 52. Right step card x 700–1800, y 200–960, 4 row slots 170 tall from y 240 with red number badges; rows 1–2 here.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form sheet + step card shown |
| 1.38 | — | — | row 1 "Tax न काटने की declaration" words |
| 2.32 | — | — | "Form 121" type on header band; row 1 sub "Form 121 में" fade 3.98 |
| 5.06 | — | — | row 2 "Valid declaration मिले" words |
| 7.26 | — | — | "उसी दिन" highlight chip |
| 7.98 | — | — | "CSCAM" bold 56 type; "Finacle मेनू" 40 fade 8.5; "update" fade 9.36 |

## s118
Continues: s117
Section label: PART 5 · TDS
In: cut · medium · Verify it shows in the account setting; tax category becomes No Tax.
Layout: as s117; row 3 y 580–750, row 4 y 770–940 with a field box "Tax category:" and value slot.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held |
| 0.88 | — | — | row 3 "Verification" bold + "सत्यापन" fade 1.4 |
| 2.02 | — | — | row 3 sub "declaration खाते की setting में दिखे" words |
| 7.02 | — | — | row 4 field "Tax category:" type |
| 9.86 | — | — | "No Tax" stamp (green) in field |
| 11.48 | — | — | row 4 highlight |

## s119
Continues: no
Section label: PART 5 · TDS
In: cut · medium · CIF codes grid: TDSNR (below 60), TDSNS (senior).
Layout: title "CIF codes" bold 60 + "CIF कोड" 44 at y 190/245. Grid card x 160–1760, y 300–960: column heads y 300–400 "60 से कम" (x 620–1170) and "Senior" + "वरिष्ठ नागरिक" (x 1190–1740); row heads x 180–600 "PAN के साथ" y 420–680, "बिना PAN" y 700–950. Codes Inter Bold 88 in cells.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + grid lines shown |
| 2.64 | — | — | col head "60 से कम" + row head "PAN के साथ" fade |
| 3.92 | — | — | "TDSNR" type; band on cell |
| 5.90 | — | — | col head "Senior" fade |
| 6.76 | — | — | "TDSNS" type; band moves |

## s120
Continues: s119
Section label: PART 5 · TDS
In: cut · medium · Without PAN: NOPAN and NOPNS.
Layout: as s119.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | grid with TDSNR, TDSNS held |
| 0.66 | — | — | row head "बिना PAN" fade |
| 2.68 | — | — | "NOPAN" type; band to cell |
| 4.18 | — | — | "NOPNS" type; band moves |
| 6.20 | — | — | highlight whole bottom row |

## s121
Continues: no
Section label: PART 5 · TDS
In: cut · medium · Staff don't put a general NOTAX on CIF instead of the SCSS setting.
Layout: heading "Staff" bold 60 + "कर्मचारी" 44 at (120, 200/255). `finacle-screen` x 120–1020, y 300–860, menu "CIF", field "SCSS की तय setting" 48 with green tick. Right chip x 1180–1760, y 380–600 "NOTAX" Inter Bold 110; slate cross beside; Hindi line 52 y 720 "CIF पर आम NOTAX नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + screen shown |
| 1.10 | — | — | field text type; tick draw 4.18 |
| 6.64 | — | — | NOTAX chip pop |
| 7.38 | — | — | strike (slate) + cross draw; Hindi line words 7.68 |

## s122
Continues: no
Section label: PART 5 · TDS
In: cut · medium · Agent commission: rate and limit from different orders; 09/2024 → 2%.
Layout: title "Agent commission" bold 64 + "एजेंट कमीशन" 44 at x 120, y 200/260. Two column cards y 330–970: left x 120–920 header "दर", right x 1000–1800 header "सीमा". Left: `sb-order-card` scale 0.5 (700×280) y 420–700, "SB ORDER 09/2024", postmark "1 Oct 2024 से"; "TDS दर 2%" bold 96 y 860.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 0.70 | — | — | Hindi fade |
| 2.00 | — | — | left card header "दर" pop |
| 2.82 | — | — | right card header "सीमा" pop |
| 5.48 | — | — | order card draw; number type 6.90 |
| 7.96 | — | — | postmark stamp |
| 10.96 | — | — | "2%" count |

## s123
Continues: s122
Section label: PART 5 · TDS
In: cut · medium · Limit ₹20,000 a year from the TDS order 06/2025; rate 2%, limit ₹20,000.
Layout: right column: `sb-order-card` 0.5 y 420–700 "SB ORDER 06/2025", postmark "1 Apr 2025 से"; "सालाना सीमा ₹20,000" bold 80 y 860.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left column held |
| 1.78 | — | — | "सालाना सीमा ₹20,000" words |
| 3.38 | — | — | order card 06/2025 draw; postmark 4.32 |
| 5.96 | — | — | highlight "2%" |
| 7.98 | — | — | highlight "₹20,000" |

## s124
Continues: s123
Section label: PART 5 · TDS
In: cut · medium · Changing the limit ≠ changing the rate; then NSS withdrawal tax relief.
Sub-shots: `#agent` 0.00, `#nss` 5.01.
Layout `#agent`: sand note x 1000–1800, y 170–300 "सीमा बदलना ≠ दर बदलना" 52. `#nss`: key-term stamp centred x 360–1560, y 200–720: "NSS" 120 + "National Savings Scheme" 52 + "राष्ट्रीय बचत योजना" 48; Hindi line 60 y 840 "निकासी पर tax राहत".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two columns held |
| 0.96 | — | — | sand note reveal; words |
| 2.74 | — | — | "≠" pulse |
| 5.01 | — | — | cut to `#nss`: stamp drawn |
| 5.31 | — | — | "NSS" pop; English words; Hindi fade 5.9 |
| 6.39 | — | — | Hindi line words; highlight "tax राहत" 7.81 |

## s125
Continues: no
Section label: PART 5 · TDS
In: cut · medium · Exact text: Section 80CCA(2) NSS relief, in SB Order 06/2025.
Layout: document card x 160–1760, y 180–720, Georgia 48: "Section 80CCA(2)" (bold) y 270; "specified NSS amount withdrawn" y 370; "by an individual on or after" y 450; "29 August 2024 — not charged to tax" y 530; source grey Inter 34 "SB Order 06/2025" y 640. Lower area (y 760–960) left for s126.
Component: quote-card — drop postmark and gist panel here.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with all lines shown |
| 1.08 | — | — | source line pulse |
| 2.68 | — | — | highlight "by an individual" |
| 3.80 | — | — | highlight "on or after 29 August 2024" |
| 7.74 | — | — | highlight "specified NSS amount withdrawn" |
| 11.84 | — | — | highlight "Section 80CCA(2)" |

## s126
Continues: s125
Section label: PART 5 · TDS
In: cut · medium · Not taxed; this date differs from the NSS interest-stop date.
Layout: सार line 44 y 790 "सार (gist): तय NSS रकम, 29 Aug 2024 को या बाद निकाली → tax नहीं"; sand strip x 160–1760, y 840–970: chip "29 Aug 2024" ≠ chip "NSS ब्याज बंद होने की तारीख".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | document card held |
| 0.72 | — | — | highlight "not charged to tax"; सार fade 1.20 |
| 2.28 | — | — | sand strip reveal; "29 Aug 2024" chip pop |
| 4.10 | — | — | second chip pop; slate "≠" pop 6.18 |

## s127
Continues: no
Section label: PART 6 · MSSC
In: wipe (from right) · medium · MSSC came by SB Order 05/2023 of 31 March 2023.
Layout: key-term stamp band x 120–1800, y 170–470: "Mahila Samman Savings Certificate, 2023" bold 64 white; "महिला सम्मान बचत पत्र, 2023" 48 pale yellow. `sb-order-card` scale 0.8 (1120×448), centred x 960, y 520–968; keyword "MSSC योजना" 52.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp band drawn; English words |
| 2.74 | — | — | Hindi fade |
| 3.42 | — | — | order card draw |
| 5.40 | — | — | "SB ORDER 05/2023" type |
| 7.90 | — | — | postmark "31 Mar 2023" stamp; keyword words 8.9 |

## s128
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · Account: a woman, single, or a minor girl via guardian; then SB Order 03/2025.
Sub-shots: `#who` 0.00, `#order03` 7.57.
Layout `#who`: two white cards y 200–940: left x 120–900 `person-icons` #adult scale 1.8; "महिला, अपने नाम" 56; "Single" bold 56 + "एकल" 44. Right x 1020–1800 #guardian scale 1.6; "Guardian" bold 56 + "अभिभावक" 44; "minor बालिका के नाम" 56. `#order03`: `sb-order-card` standard (960, 560); keyword "MSSC: नई जमा बंद".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card + adult icon shown |
| 0.68 | — | — | "महिला, अपने नाम" words; "Single" pop 2.28 |
| 4.02 | — | — | right card + guardian icon pop; labels 4.40 |
| 5.54 | — | — | "minor बालिका के नाम" words |
| 7.57 | — | — | cut to `#order03`: card draw |
| 8.99 | — | — | "SB ORDER 03/2025" type |
| 10.63 | — | — | postmark "28 Mar 2025" stamp; keyword 12.0 |

## s129
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · No new deposits after 31 March 2025; each valid deposit runs to its own rules.
Layout: left column `sb-order-card` 0.55 "SB ORDER 03/2025" x 120–890, y 220–528. Right x 980–1800: `round-postmark` "31 Mar 2025" at (1150, 330); slate card y 460–600 "इसके बाद नई जमा नहीं" 52 + slate cross; green card y 630–830 "हर valid deposit: अपनी maturity और निकासी के नियम" 48 two lines + green tick. Keep y 860–970 free (s130 strip).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | order card shown left |
| 1.78 | — | — | postmark stamp |
| 4.64 | — | — | slate card fade; text words; cross 6.26 |
| 6.94 | — | — | green card pop; words |
| 11.46 | — | — | tick draw |

## s130
Continues: s129
Section label: PART 6 · MSSC
In: cut · medium · Wrong option: closing the window cancels old certificates; then the scheme's main points.
Sub-shots: `#close` 0.00, `#facts` 7.46.
Layout `#close`: slate statement strip x 120–1800, y 860–970 under the cards: "deposit window बंद → पुराने certificates cancel" 48, below the s129 cards. `#facts`: hero stamp left x 120–620, y 200–960 ("MSSC" 120 white, "Mahila Samman Savings Certificate" 40, "महिला सम्मान बचत पत्र" 40); right white card x 700–1800, y 200–960, title "मुख्य बातें" red 56, three row slots 220 tall.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s129 cards held |
| 0.88 | — | — | statement strip reveal; words |
| 5.02 | — | — | strike (slate) + cross |
| 7.46 | — | — | cut to `#facts`: hero + card drawn, title type |

## s131
Continues: s130
Section label: PART 6 · MSSC
In: cut · medium · Minimum ₹1,000, multiples of ₹100, no later deposits; total across accounts…
Layout: as `#facts`; row 1 y 300–500, row 2 y 520–720, row 3 y 740–940; values Inter Bold 72, Hindi 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | hero + card held |
| 0.54 | — | — | row 1 label "कम से कम" fade |
| 1.70 | — | — | "₹1,000" pop |
| 2.66 | — | — | "फिर ₹100 के गुणकों में" words |
| 4.62 | — | — | "बाद में उस खाते में और जमा नहीं" words; slate cross at 7.66 |
| 8.26 | — | — | row 2 "एक व्यक्ति के सारे MSSC खाते मिलाकर" words |

## s132
Continues: s131
Section label: PART 6 · MSSC
In: cut · medium · Max ₹2 lakh; girl's limit separate; 3-month gap before another account.
Layout: as s131.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows held; "₹2 lakh तक" pop in row 2 |
| 2.06 | — | — | row 2 sub "बालिका की सीमा ≠ guardian की सीमा" words |
| 5.88 | — | — | row 3 "दूसरा खाता:" words |
| 8.06 | — | — | "पहले से 3 महीने का अंतर" words; highlight "3 महीने" 8.88 |

## s133
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · 7.5% compounded quarterly; maturity 2 years; not in SAS/MPKBY agents' system.
Layout: same as `#facts` (hero identical), right card title "मुख्य बातें" with four rows 160 tall from y 300.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | hero + card + title shown; row 4 label "ब्याज" |
| 1.90 | — | — | "7.5%" count |
| 3.06 | — | — | "सालाना, हर quarter जुड़ता" words |
| 6.38 | — | — | row 5 "Maturity" bold + "परिपक्वता" fade |
| 7.86 | — | — | "जमा से 2 साल" pop |
| 9.68 | — | — | row 6 "SAS, MPKBY agents" type; "एजेंट के system में" fade 13.40 |
| 14.32 | — | — | slate cross "नहीं" |

## s134
Continues: s133
Section label: PART 6 · MSSC
In: cut · medium · No 80C deduction, interest taxable; then partial withdrawal: paragraph 7, one withdrawal.
Sub-shots: `#facts2` 0.00, `#pw` 5.07.
Layout `#pw`: key-term stamp x 120–820, y 170–470 ("Partial withdrawal" 60 + "आंशिक निकासी" 48); right card x 900–1800, y 170–470, line 1 "Scheme paragraph 7: एक निकासी" 52 (line 2–3 slots for s135); `mssc-quarter-strip` scale 1, centred (960, 750) (x 140–1780, y 600–900).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 4–6 held; row 7 "80C tax deduction नहीं" words; slate cross 1.20 |
| 2.76 | — | — | "ब्याज taxable" words |
| 5.07 | — | — | cut to `#pw`: stamp pop; Hindi 5.6 |
| 6.81 | — | — | right card + "Scheme paragraph 7" type |
| 9.11 | — | — | "एक निकासी" words; strip draw 9.6 |

## s135
Continues: s134
Section label: PART 6 · MSSC
In: cut · medium · Up to 40% of eligible balance; after 1 year, before maturity; Form 3.
Layout: as `#pw`; right card line 2 y 330 "Eligible balance का 40% तक", line 3 y 420 "Application: Form 3"; strip pins labelled "1 साल" (mark-1y) and "Maturity" (mark-2y) 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#pw` held; line 2 words (highlight "40%" 1.24) |
| 2.78 | — | — | mark-1y pin pulse; label "1 साल" fade 4.08 |
| 4.88 | — | — | box-5..8 fills color #fde9a6 (stagger 0.1) |
| 6.88 | — | — | mark-2y label "Maturity से पहले" fade |
| 8.74 | — | — | line 3 "Application: Form 3" type |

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

## s139
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · Steps screen 1: Counter PA checks application, account age, earlier withdrawal.
Layout: title "Counter और Supervisor के कदम" red 56 y 200. Step rows x 120–1800 with red badges: row 1 y 280–480, row 2 y 510–710, row 3 y 740–960. Row 1: "Counter PA" bold 52 + "काउंटर डाक सहायक" 40; three chips at x 900/1200/1500: "आवेदन", "खाते की उम्र", "पहले की निकासी" 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title type |
| 3.10 | — | — | row 1 badge + "Counter PA" pop; Hindi 3.6 |
| 4.30 | — | — | chip "आवेदन" pop |
| 5.68 | — | — | chip "खाते की उम्र" pop |
| 7.70 | — | — | chip "पहले की निकासी" pop; band on row 1 |

## s140
Continues: s139
Section label: PART 6 · MSSC
In: cut · medium · Menu HCAACTD → MSSC account → withdrawal option.
Layout: row 2: "HCAACTD" Inter Bold 64 + "Finacle मेनू" 40; chips → arrows: "MSSC खाता", "निकासी option".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 held; band moves to row 2 |
| 0.74 | — | — | "HCAACTD" type; Hindi fade 1.3 |
| 4.42 | — | — | arrow draw; "MSSC खाता" chip pop |
| 6.98 | — | — | arrow draw; "निकासी option" chip pop |

## s141
Continues: s140
Section label: PART 6 · MSSC
In: cut · medium · Enter principal within 40% of original deposit; Finacle pays with interest.
Layout: row 3: "Original deposit" bold 52 + "मूल जमा" 40; line "के 40% के अंदर principal भरिए" 48; green sub-line "Finacle: ब्याज समेत रकम" 48.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held; band to row 3; "Original deposit" pop |
| 1.34 | — | — | line words; highlight "40%" 1.70 |
| 5.20 | — | — | green sub-line words |
| 7.36 | — | — | highlight "ब्याज समेत" |

## s142
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · Steps screen 2: closure value date stays; check amount, payment details; closure reason…
Layout: title "कदम (आगे)" red 56 y 200. Rows x 120–1440: row 4 y 260–440, row 5 y 460–620, row 6 y 640–800, row 7 y 820–970. Right column x 1500–1800 reserved for part-closure postmark (s143).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown; row 4 "Closure value date" bold 52 type |
| 0.96 | — | — | "समापन मूल्य तिथि" fade; "बंद field" lock icon pop 1.68 |
| 2.34 | — | — | "नहीं बदलते" words |
| 3.36 | — | — | grey line "System असली तारीख पर ब्याज खुद गिनता" words |
| 6.86 | — | — | row 5 "जाँचिए: रकम · भुगतान details" words |
| 9.98 | — | — | row 6 "Closure reason" bold + "समापन कारण" 10.4 |

## s143
Continues: s142
Section label: PART 6 · MSSC
In: cut · medium · Reason MSWD; Supervisor verifies by HCAACVTD; system treats it as part closure.
Layout: as s142; `round-postmark` scale 1.1 at (1650, 620) "Part closure / आंशिक समापन".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 4–6 held; "MSWD" stamp in row 6 |
| 1.62 | — | — | row 7 "Supervisor" bold + "पर्यवेक्षक" fade 2.1 |
| 2.86 | — | — | "HCAACVTD" type; "से verify" words 5.76 |
| 7.58 | — | — | postmark draw |
| 9.18 | — | — | "Part closure" type in postmark; Hindi fade 9.7 |

## s144
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · Example: original deposit ₹2,00,000, eligible balance ₹2,15,427; principal entry for max withdrawal.
Layout: heading "उदाहरण" red 56 y 200. Two given chips y 240–420: left x 120–900 "Original deposit" bold 48 + "मूल जमा" 40 + "₹2,00,000" 72; right x 1020–1800 "Eligible balance" + "पात्र शेष राशि" + "₹2,15,427". Working card (white) x 120–1800, y 460–980: heading y 530; Georgia lines y 630 / 750 / 870 (x 200–1400); tag column x 1460–1760.
Component: formula-card — drop the left formula stamp; working lines only.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading type |
| 1.36 | — | — | left chip pop; value count 3.16 |
| 4.54 | — | — | right chip pop; value count 6.78 |
| 9.18 | — | — | working card fade; heading "अधिकतम निकासी के लिए" words |
| 11.92 | — | — | tag "principal entry" type |

## s145
Continues: s144
Section label: PART 6 · MSSC
In: cut · medium · 40% of ₹2,00,000 = ₹80,000; payment also includes interest.
Layout: as s144; line 1 Georgia 56 "₹2,00,000 × 40 ÷ 100 = ₹80,000".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 left part "₹2,00,000 × 40 ÷ 100" type |
| 4.30 | — | — | "= ₹80,000" pop (green) |
| 5.62 | — | — | highlight right chip (eligible balance) |
| 6.94 | — | — | small amber note "ब्याज समेत" 44 under chip fade |

## s146
Continues: s145
Section label: PART 6 · MSSC
In: cut · medium · 40% of ₹2,15,427 = ₹86,170.80.
Layout: as s145; line 2 Georgia 56 at y 750.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 2 "₹2,15,427" type |
| 2.98 | — | — | "× 40" type |
| 4.16 | — | — | "÷ 100" type |
| 5.88 | — | — | "= ₹86,170.80" pop; hold |

## s147
Continues: s146
Section label: PART 6 · MSSC
In: cut · medium · Rounded ₹86,171; entry ₹80,000, payment ₹86,171.
Layout: as s146; line 3 y 870 "Round → ₹86,171" in green pill; tags right column: "Entry" beside line 1, "भुगतान" beside line 3.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–2 held; "Round" type |
| 2.08 | — | — | green pill "₹86,171" stamp; hold 2.5 s (extra second) |
| 5.38 | — | — | tag "Entry" pop; highlight "₹80,000" 6.80 |
| 8.76 | — | — | tag "भुगतान" pop |
| 9.66 | — | — | highlight pill; pulse; hold to cut (extra second) |

## s148
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · SB Order 2A/2025 of 12 June 2025 added ECS payment to another bank account.
Layout: heading "भुगतान का तरीका" red 52 at y 180; `sb-order-card` scale 0.78 centred x 960, y 240–677, keyword "MSSC निकासी: ECS भुगतान". Lower strip y 720–970: "ECS" bold 72 + "इलेक्ट्रॉनिक समाशोधन सेवा" 40 at x 160; red arrow x 700–1100; bank icon (ink, drawn) x 1150–1300 + "दूसरे bank खाते में" 52.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "भुगतान का तरीका" red 52 y 180 shown, card outline draws |
| 3.74 | — | — | "SB ORDER 2A/2025" type |
| 6.22 | — | — | postmark "12 Jun 2025" stamp; keyword 8.02 |
| 9.24 | — | — | "ECS" pop; Hindi fade 9.7 |
| 10.36 | — | — | arrow draw; bank icon + line pop 11.38 |

## s149
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · Payment ways: ECS, credit to POSA, Postmaster Cheque Account, or cash within authorised limit.
Layout: four white cards in a row y 260–900, each 390 wide, x 120 / 540 / 960 / 1380: 1 "ECS" (shown) ; 2 "POSA" + "डाकघर बचत खाता" + "में credit"; 3 "Postmaster Cheque Account" 44 (two lines) + "पोस्टमास्टर चेक खाता" + `cheque-leaf` 0.5; 4 "Cash" + "नकद" + `rupee-stack` 0.5 + "authorised cash-payment सीमा के अंदर" 40 (3 lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 1 ECS shown (carried idea) |
| 0.72 | — | — | card 2 pop; Hindi 1.2; "में credit" 1.50 |
| 2.88 | — | — | card 3 pop; Hindi 3.4 |
| 6.14 | — | — | card 4 pop; Hindi 6.6 |
| 6.96 | — | — | limit line words; highlight "सीमा के अंदर" 8.76 |

## s150
Continues: s149
Section label: PART 6 · MSSC
In: cut · medium · No new numerical cash limit; two orders, two jobs: 1 Finacle withdrawal.
Sub-shots: `#ways` 0.00, `#two` 4.73.
Layout `#ways`: grey chip under card 4 y 920–990 "नई numerical सीमा: नहीं" 40. `#two`: two cards y 220–940: left x 120–900 `sb-order-card` 0.5 "SB ORDER 02/2025" + "1. Finacle में निकासी" 56; right x 1020–1800 `sb-order-card` 0.5 "SB ORDER 2A/2025" + "2. भुगतान में ECS" (s151).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four cards held |
| 2.76 | — | — | grey chip fade; underline "नहीं" 3.80 |
| 4.73 | — | — | cut to `#two`: heading "दो orders, दो काम" red 56 type |
| 5.17 | — | — | both order cards pop (stagger 0.4) |
| 6.99 | — | — | left line words |

## s151
Continues: s150
Section label: PART 6 · MSSC
In: cut · medium · 2 ECS for payment; then the forms table: partial withdrawal Form 3 / SB-7C.
Sub-shots: `#two` 0.00, `#forms` 3.82.
Layout `#forms`: table card x 160–1760, y 200–900; red header y 200–300: "घटना" | "Form" | "Common form" (+ "विभाग का common form" 34 pale yellow); rows y 310–500 / 510–700 / 710–900; columns x 180–900 / 900–1300 / 1300–1740; values Inter Bold 64.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#two` held; right line "2. भुगतान में ECS" words |
| 3.82 | — | — | cut to `#forms`: card + header draw |
| 7.78 | — | — | row 1 "Partial withdrawal" type; "आंशिक निकासी" fade 8.3; band on row 1 |
| 9.34 | — | — | "Form 3" pop |
| 13.72 | — | — | "SB-7C" pop |

## s152
Continues: s151
Section label: PART 6 · MSSC
In: cut · medium · Maturity: Form 2 / SB-7A, 2 years after deposit; premature closure: Form 4 / SB-7B.
Layout: as `#forms`; row 2 sub-line grey 40 "जमा से 2 साल बाद".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 held; band to row 2; "Maturity payment" type; "परिपक्वता भुगतान" 0.6 |
| 1.44 | — | — | "Form 2" pop |
| 3.38 | — | — | "SB-7A" pop |
| 5.32 | — | — | sub-line words |
| 7.92 | — | — | band to row 3; "Premature closure" type; "समय से पहले खाता बंद" 8.5 |
| 9.40 | — | — | "Form 4" pop |
| 11.66 | — | — | "SB-7B" pop; hold |

## s153
Continues: no
Section label: PART 6 · MSSC
In: cut · medium · Premature closure rates: on death or documented extreme compassionate grounds, scheme rate for the time held.
Layout: title "Premature closure" bold 60 + "की दरें" 52 y 200; Hindi "समय से पहले खाता बंद" 44 y 255. Two cards y 320–960: left x 120–900 green-edged: "Death / मृत्यु" and "documented extreme compassionate grounds" 44 (2 lines) + "प्रमाणित अत्यधिक करुणामय आधार" 40; bottom "जितना समय रहा, उस पर scheme की दर" 48. Right card x 1020–1800 (s154).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title type; Hindi fade 0.5 |
| 2.10 | — | — | left card pop; "Death / मृत्यु" |
| 3.08 | — | — | grounds lines type; Hindi fade 5.6 |
| 6.18 | — | — | bottom line words; highlight "scheme की दर" 8.44 |

## s154
Continues: s153
Section label: PART 6 · MSSC
In: cut · medium · Any other reason: only after 6 months, and 2 points lower: 5.5% a year.
Layout: right card: "किसी और कारण से" 52 y 420; "6 महीने पूरे होने के बाद ही" 52 y 540; "ब्याज 2 points कम" 52 y 660; "7.5% − 2 = 5.5%" Inter Bold 88 y 820 (5.5% in amber highlight).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card held; right card pop with line 1 |
| 1.34 | — | — | line 2 words; underline "6 महीने" 2.02 |
| 4.06 | — | — | line 3 words |
| 6.84 | — | — | "7.5% − 2 = 5.5%" type; highlight "5.5%" 7.56; hold to cut |
## s155
Continues: no
Section label: PART 7 · PM CARES
In: wipe (from right) · medium · the order behind PM CARES: SB Order 33/2021.
Layout: `sb-order-card` centred (960, 560), 1400×560 (x 260–1660, y 280–840). Number line "SB ORDER 33/2021" Inter Bold 110 px at y 400; postmark (x 1440, y 510) "29 OCT 2021"; keyword lines: "PM CARES for Children Scheme, 2021" Inter Bold 56 px y 660; Hindi "post office में scheme चलाने की व्यवस्था" 46 px y 740.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card (empty) already on, arrives with the wipe |
| 1.48 | — | — | type "SB ORDER 33/2021" (cps 18) |
| 2.30 | — | — | stamp postmark date "29 OCT 2021" |
| 3.38 | — | — | words "PM CARES for Children Scheme, 2021" |
| 7.96 | — | — | fade Hindi line |
| 8.96 | push to 1.04 by 11.16 | — | highlight "PM CARES" (soft yellow) |

## s156
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · who is eligible: children who lost someone to COVID-19.
Layout: heading "पात्र बच्चे" red 64 px (x 160, y 200); sub "जिन्होंने COVID-19 से खोए —" 48 px (y 280). `person-icons` #child at left (x 160–420, y 420–860, scale 1.6). Four white loss cards 2×2 at right, x 560–1760, y 380–620 and 660–900, each 580×220: "दोनों माता-पिता" · "बचे हुए एक parent" · "Adoptive parents / दत्तक माता-पिता" · "अकेला legal guardian / कानूनी अभिभावक" (Hindi 48 px, English Inter Bold 48 + Hindi 36 beneath). Cards 3–4 come in s157.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | heading on; pop #child icon |
| 1.70 | — | — | fade sub line |
| 3.30 | — | — | highlight "COVID-19" |
| 5.44 | — | — | slide card 1 "दोनों माता-पिता" (from up) |
| 7.76 | — | — | slide card 2 "बचे हुए एक parent" |

## s157
Continues: s156
Section label: PART 7 · PM CARES
In: cut · medium · the last two losses, then the age condition.
Layout: as s156; red perforated chip under the child icon x 120–480, y 880–980 "18 साल से कम" white 52 px; Hindi caption above the icon "Death की तारीख पर उम्र" 40 px y 380.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s156 screen; slide card 3 "Adoptive parents" |
| 0.50 | — | — | fade "दत्तक माता-पिता" |
| 2.80 | — | — | slide card 4 "legal guardian"; 3.30 fade "कानूनी अभिभावक" |
| 4.62 | — | — | fade caption "Death की तारीख पर उम्र" |
| 6.66 | — | — | stamp chip "18 साल से कम" |
| 7.66 | — | — | underline "से कम" (yellow); holds to cut |

## s158
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · the death period was extended by MWCD; a letter of 20 Feb 2022.
Layout: term block left x 160–1100: "Ministry of Women and Child Development" Inter Bold 64 px two lines (y 300, 380), Hindi "महिला एवं बाल विकास मंत्रालय" 48 px y 460. Below (y 600–720) a cream track x 160–1100: solid ink segment "Death की अवधि" then dashed yellow extension with arrow and Hindi label "आगे बढ़ाई (guidelines में)" — no end date. `round-postmark` right (centre 1460, 520, scale 1.5) with "20 FEB 2022"; Hindi beneath "एक letter" 48 px y 760.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | track solid segment drawn, label "Death की अवधि" |
| 1.24 | — | — | words English ministry name |
| 1.74 | — | — | fade Hindi name |
| 6.02 | — | — | grow dashed extension (axis x, from left); fade "आगे बढ़ाई" |
| 8.02 | — | — | pop postmark ring |
| 8.76 | — | — | stamp "20 FEB 2022"; 10.90 fade "एक letter" |

## s159
Continues: no
Section label: PART 7 · PM CARES
In: cut · wide · table card: two accounts kept separate (block, 2 rows).
Layout: table card x 120–1320, y 170–900. Title row y 170–250 "दो खाते — अलग रखने हैं" 48 px. Red header y 250–340: "खाता" · "कहाँ" · "धारक" (pale-yellow Hindi, 40 px), columns x 120–560 / 560–940 / 940–1320. Row 1 y 340–620, row 2 y 620–900. Right panel x 1380–1800: icon/photo per scene (this scene `passbook` scale 1.2 at (1590, 620)).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card + title on |
| 2.84 | — | — | draw header row |
| 5.36 | — | — | row 1 band soft yellow; words "Basic Savings Account" (Inter Bold 46) |
| 6.74 | — | — | fade "बुनियादी बचत खाता" (36) beneath |
| 6.80 | — | — | pop passbook at right |
| 8.44 | — | — | type col 2 "तय जिला post office" (44) |

## s160
Continues: s159
Section label: PART 7 · PM CARES
In: cut · wide · row 1 holder; row 2 begins.
Layout: as s159. Right panel: passbook goes out at 6.32; `person-icons` #guardian (scale 1.4, centre 1590, 620) in its place for row 1's holder.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s159 screen |
| 1.04 | — | — | type row 1 col 3 "minor के नाम single" |
| 3.02 | — | — | fade "District Magistrate" Inter Bold 40 + "ज़िला मजिस्ट्रेट" 34 beneath; then "guardian" line "(guardian बनकर चलाता)" at 4.28 |
| 4.30 | — | — | pop #guardian icon beside passbook (passbook stays) |
| 6.32 | — | — | row band moves to row 2 (row 1 back to ink) |
| 7.60 | — | — | words "PM CARES scheme account" Inter Bold 44; 8.10 fade "PM CARES योजना खाता" |

## s161
Continues: s160
Section label: PART 7 · PM CARES
In: cut · wide · row 2: Chennai GPO nodal; minor + DM joint holders.
Photo: chennai-gpo-building — cut-out card, white border, soft shadow, tilt 1.5°, x 1380–1800, y 300–620, caption "Chennai GPO" 34 px; drawn fallback: ink building icon.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s160 screen (passbook + guardian at right) |
| 0.76 | — | — | passbook and guardian icon out (row 1 is complete) |
| 1.20 | — | — | type row 2 col 2 "nodal office" (Inter Bold 44), 1.70 fade "नोडल कार्यालय" |
| 2.20 | — | — | words "Chennai GPO" (Inter Bold 48); slide photo in from right |
| 5.06 | — | — | row 2 col 3: "minor लाभार्थी" fades |
| 6.98 | — | — | "+ District Magistrate" fades |
| 9.48 | — | — | "Joint holders" Inter Bold 44, 9.98 "संयुक्त धारक" beneath; highlight it |

## s162
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · Nov 2021 clarification: which office opens the Basic Savings Account.
Layout: header left x 160: "Basic Savings Account" Inter Bold 64 (y 230), "बुनियादी बचत खाता" 44 (y 300). `round-postmark` (1600, 260, scale 1.1) "NOV 2021" + Hindi "स्पष्टीकरण" 44 below at y 400. Choice ladder (step-list moulded, 3 cards, 1600×150 each, x 160–1760, y 460, 630, 800): badge 1 "GPO" / "जनरल पोस्ट ऑफिस"; 2 "Head Post Office" / "प्रधान डाकघर"; 3 "Sub Post Office" / "उप डाकघर" (s163). Line "Circles चुनें — जिला मुख्यालय पर" 46 px in the header's middle (x 900, y 300).
Component: step-list — 3 steps, no closing chip, badges 1–3, English + Hindi beneath.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | header term on |
| 0.34 | — | — | stamp postmark "NOV 2021"; 1.88 fade "स्पष्टीकरण" |
| 6.54 | — | — | fade "Circles चुनें — जिला मुख्यालय पर" |
| 9.02 | — | — | slide step 1 "GPO"; 9.52 Hindi |
| 10.36 | — | — | slide step 2 "Head Post Office"; 10.86 Hindi |

## s163
Continues: s162
Section label: PART 7 · PM CARES
In: cut · medium · fallback Sub Post Office; then (sub-shot) the addendum: DM is a public authority.
Sub-shots: `#ladder` 0.00 (s162 layout), `#addendum` 3.43.
Layout #addendum: key-term red stamp left x 120–820, y 260–720: "Addendum" Inter Bold 104 white, "अनुपूरक निर्देश" 56 pale yellow; postmark at its foot "NOV 2021". Right white card x 900–1800, y 260–900: "District Magistrate" Inter Bold 60, "ज़िला मजिस्ट्रेट" 44; "=" ; "Public authority" Inter Bold 60, "लोक प्राधिकारी" 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | ladder with steps 1–2 |
| 0.00 | — | — | fade grey tag "दोनों न हों तो" 40 px above step 3's place |
| 1.64 | — | — | slide step 3 "Sub Post Office"; 2.14 "उप डाकघर" |
| 3.43 | — | — | shot #addendum: right card frame with "District Magistrate" and Hindi already on; fade "के documents" grey 40 |
| 8.51 | — | — | stamp red key-term card "Addendum"; 9.01 fade Hindi |
| 9.20 | — | — | stamp postmark "NOV 2021" |
| 12.81 | — | — | words "Public authority"; 13.31 "लोक प्राधिकारी"; highlight; hold to cut |

## s164
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · what this means for documents: three rows.
Layout: white card x 160–1760, y 200–920, title "इसलिए —" red 56 (y 270). Three rows, 200 px each (y 330, 530, 730): text left x 220, mark right x 1640.
Row 1 "District Magistrate के KYC documents" (term bold 48, Hindi 46) → slate cross + "नहीं लिए जाते".
Row 2 "Valid mobile number" Inter Bold 52 / "मान्य मोबाइल नंबर" 40 → green tick + "ज़रूरी".
Row 3 "लाभार्थी के तय documents — application के साथ" → green tick + "लगते हैं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card + title on |
| 0.58 | — | — | words row 1 |
| 3.52 | — | — | draw slate cross; fade "नहीं लिए जाते" |
| 5.78 | — | — | words row 2 English; 6.28 Hindi |
| 7.56 | — | — | draw green tick; fade "ज़रूरी" |
| 8.72 | — | — | words row 3 |
| 11.04 | — | — | draw tick; "लगते हैं"; hold to cut |

## s165
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · the trap: KYC exemption removes neither the mobile rule nor beneficiary identity.
Component: exam-trap — banner y 170–380 ("EXAM TRAP · परीक्षा का जाल", line "KYC की छूट ≠ हर छूट"); two cards below (x 160–940, 980–1760, y 440–860): left "Mobile number" / "मोबाइल नंबर" stamp "✓" → "शर्त नहीं हटती"; right (yellow border) "लाभार्थी की पहचान" → "छूट नहीं". Drop the remember bar.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | banner on with label |
| 0.20 | — | — | stamp "EXAM TRAP" label pulse |
| 1.32 | — | — | words "KYC की छूट ≠ हर छूट" |
| 3.28 | — | — | slide left card; 4.60 underline "शर्त नहीं हटती" |
| 6.58 | — | — | slide right card "लाभार्थी की पहचान" |
| 9.78 | — | — | underline "छूट नहीं"; hold (1.27 s extra after the trap line) |

## s166
Continues: no
Section label: PART 7 · PM CARES
In: cut · wide · the money: an upfront contribution grows to a ₹10 lakh corpus at 18.
Component: timeline — moulded to an age track, 3 stops, no years above.
Layout: heading "अब पैसा" red 60 (x 160, y 220). Cream track x 200–1720, y 520–560. Stops: "शुरुआत" x 260, "18 साल" x 1100, "23 साल" x 1640 (labels 52 above track). Cards below track (y 620–900, 440 wide): stop 1 "Upfront contribution" Inter Bold 44 / "अग्रिम अंशदान" 36; stop 2 "₹10 lakh corpus" / "कोष बनता है".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | heading + empty track on |
| 0.78 | — | — | pop stop "शुरुआत" |
| 2.26 | — | — | words card 1; 2.76 Hindi |
| 6.86 | — | — | grow track fill red to 18 (x 1100); pop "18 साल" |
| 8.20 | — | — | count "₹10 lakh" in card 2; 10.56 fade "कोष बनता है" |

## s167
Continues: s166
Section label: PART 7 · PM CARES
In: cut · wide · 18 to 23 monthly support at MIS rate; corpus paid at 23.
Layout: as s166; between 18 and 23 a yellow band on the track. Card 3 above the track (x 1040–1760, y 280–470): "हर महीने मदद" 48, "Monthly Income Account Scheme" Inter Bold 44, "मासिक आय खाता योजना · की ब्याज दर पर" 36. Card 4 under stop 23 (x 1360–1800, y 620–900): "corpus मिलता है" 48.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s166 screen |
| 0.96 | — | — | pop stop "23 साल"; grow yellow band 18→23 |
| 2.22 | — | — | slide card 3 "हर महीने मदद" (from up) |
| 4.00 | — | — | words "Monthly Income Account Scheme"; 4.50 Hindi |
| 8.36 | — | — | slide card 4 "corpus मिलता है" |
| 9.14 | — | — | highlight "23 साल" stop label |

## s168
Continues: s167
Section label: PART 7 · PM CARES
In: cut · wide · ₹10 lakh at 18 is not unconditional cash; two separate stages.
Layout: as s167; note line left of card 3 (x 160–1000, y 300–400, two lines): "₹10 lakh = 18 पर बिना शर्त cash" 46. Red brackets under the cards (y 920–980): "पड़ाव 1" under 18–23, "पड़ाव 2" under 23.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s167 screen |
| 0.43 | — | — | pulse card 2 "₹10 lakh" |
| 3.46 | — | — | fade note line |
| 5.65 | — | — | strike note (slate) + slate cross |
| 6.28 | — | — | highlight card 3 "हर महीने मदद" |
| 9.32 | — | — | highlight card 4 "corpus" |
| 10.70 | — | — | draw two brackets, fade "पड़ाव 1" / "पड़ाव 2"; hold |

## s169
Continues: no
Section label: RECAP · PARTS 5–7
In: fade · medium · recap envelope 1: TDS and agent commission.
Component: recap-card — flap "RECAP · दोहराव", title "Parts 5–7", seal "3"; three rows; envelope x 160–1760, y 170–960, rows 220 px each from y 380.
Row 1 "TDS threshold" / "TDS की सीमा" · pill "60+ ₹1,00,000 · बाकी ₹50,000".
Row 2 "Interest" / "ब्याज" · pill "TDS कटे या न कटे — taxable".
Row 3 "Agent commission" / "एजेंट कमीशन" · pill "2% · सीमा ₹20,000".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | envelope + flap + title on |
| 1.50 | — | — | pop seal "3" |
| 5.50 | — | — | words row 1 term; 6.00 Hindi |
| 6.90 | — | — | slide pill "60+ ₹1,00,000"; 11.04 add "· बाकी ₹50,000" (own text) |
| 11.72 | — | — | draw green tick row 1 |
| 11.98 | — | — | words row 2 term + Hindi |

## s170
Continues: s169
Section label: RECAP · PARTS 5–7
In: cut · medium · interest stays taxable; agent commission 2% and ₹20,000 from separate orders.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s169 envelope |
| 0.60 | — | — | slide row 2 pill "TDS कटे या न कटे — taxable"; 1.90 tick |
| 2.32 | — | — | words row 3 term; 2.82 Hindi |
| 3.14 | — | — | slide pill "2%" |
| 6.50 | — | — | add "· सीमा ₹20,000" |
| 7.36 | — | — | fade grey note under pill "दो अलग orders" 40 px; 8.64 tick row 3 |

## s171
Continues: no
Section label: RECAP · PARTS 5–7
In: cut · medium · recap envelope 2: MSSC and PM CARES (same envelope position).
Component: recap-card — same envelope, seal "4", four rows 160 px each from y 360.
Row 1 "MSSC" / "महिला सम्मान बचत पत्र" · pill "नई जमा बंद".
Row 2 "Withdrawal" / "निकासी" · pill "Finacle में · भुगतान ECS से भी".
Row 3 "40%" / "एक बार" · pill "1 साल बाद, maturity से पहले · MSWD".
Row 4 "PM CARES" · pill "DM का KYC नहीं · mobile ज़रूरी" (s172).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | envelope with flap, seal "4" |
| 0.00 | — | — | words row 1 term; 0.50 Hindi |
| 1.78 | — | — | slide pill "नई जमा बंद"; 2.24 tick |
| 2.72 | — | — | words row 2; 3.66 pill "Finacle में" |
| 5.74 | — | — | add "· भुगतान ECS से भी"; 6.86 tick |
| 7.98 | — | — | words row 3 "40%" + "एक बार" |
| 10.50 | — | — | slide pill "1 साल बाद" |

## s172
Continues: s171
Section label: RECAP · PARTS 5–7
In: cut · medium · close row 3; row 4 PM CARES.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s171 envelope |
| 0.00 | — | — | add ", maturity से पहले" to row 3 pill |
| 2.18 | — | — | add "· MSWD" (Inter Bold); tick row 3 |
| 3.76 | — | — | words row 4 "PM CARES" |
| 5.34 | — | — | slide pill "DM का KYC नहीं" |
| 8.88 | — | — | add "· mobile ज़रूरी"; 9.44 tick row 4; hold |

## s173
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: wipe (from right) · medium · key term: Irregular Account and what it means.
Component: key-term — stamp left x 120–820, y 220–760: "Irregular Account" Inter Bold 96 (two lines), "अनियमित खाता" 56 pale yellow; drop chain and exam pill. Meaning card right x 900–1800, y 220–960: line 1 "scheme के नियमों के खिलाफ खुला या चला खाता" 48 (two lines, y 320–400); divider; line 2 "Post office खुद नियमित नहीं कर सकता" 48 (y 540) with slate cross; rows 3–4 come in s174.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | stamp card with "Irregular Account" already on |
| 0.50 | — | — | fade "अनियमित खाता" |
| 1.56 | — | — | words meaning line 1; 2.70 highlight "खिलाफ" |
| 5.46 | — | — | words line 2 |
| 7.50 | — | — | draw slate cross next to "खुद"; underline "नहीं" |

## s174
Continues: s173
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · medium · even if a guideline suggests a remedy; only Ministry of Finance can regularise.
Layout: as s173; meaning card adds line 3 (y 660) "guideline इलाज बताए, तब भी" grey 44; line 4 red band panel y 760–940: "नियमित करने का अधिकार:" 44 + "Ministry of Finance" Inter Bold 56 + "वित्त मंत्रालय" 40.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s173 screen |
| 0.78 | — | — | words line 3 |
| 4.34 | — | — | slide panel with "नियमित करने का अधिकार:" |
| 6.34 | — | — | fade "सिर्फ" chip |
| 7.04 | — | — | words "Ministry of Finance"; 7.54 Hindi |
| 8.40 | — | — | highlight "Ministry of Finance"; hold |

## s175
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · medium · SB Order 05/2024 of 21 Aug 2024: guidelines in 6 categories.
Layout: `sb-order-card` centred (960, 560). Number "SB ORDER 05/2024" Inter Bold 110 y 400; postmark "21 AUG 2024"; keyword "अनियमित खातों पर guidelines" 50 y 660; beside it a red perforated chip "6 categories" (Inter Bold 56) x 1200–1600, y 700–800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | empty order card |
| 1.46 | — | — | type "SB ORDER 05/2024" |
| 3.50 | — | — | stamp postmark "21 AUG 2024" |
| 6.68 | — | — | fade keyword line |
| 7.14 | — | — | count "6" in chip; 7.42 fade "categories" |
| 8.42 | push 1.00→1.03 | — | highlight "guidelines"; hold |

## s176
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · how such a case goes: chain of four stages.
Component: cause-chain — 4 cards 380×520 at x 120, 560, 1000, 1440 (y 260–780), red arrows between; title "अनियमित खाते का रास्ता" red 56 y 200. Cards: 1 icon magnifier "पहचान" (post office पहचानता); 2 icon form "अधूरे PAN, Aadhaar लेकर दर्ज"; 3 icon envelope "Department → Ministry of Finance" (Hindi "विभाग → वित्त मंत्रालय"); 4 (yellow) "Settlement" / "निपटारा" (s177). Bottom strip dropped.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | title + card 1 frame on |
| 0.54 | — | — | draw icon 1; 1.98 fade "पहचान" |
| 3.50 | — | — | draw arrow; slide card 2; 4.12 highlight "PAN", 4.86 "Aadhaar" |
| 7.14 | — | — | draw arrow; slide card 3 |
| 7.74 | — | — | words "Department"; 9.74 "→ Ministry of Finance"; 10.24 Hindi |

## s177
Continues: s176
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · settlement only with DEA Budget Division's consent; then (sub-shot) key term NSS.
Sub-shots: `#chain` 0.00, `#nss` 6.47.
#nss: key-term stamp centred x 460–1460, y 280–800: "NSS" Inter Bold 160, "National Savings Scheme" Inter Bold 60 white, "राष्ट्रीय बचत योजना" 56 pale yellow.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | chain with 3 cards |
| 0.54 | — | — | draw arrow; slide yellow card 4 "Settlement" + "निपटारा" |
| 1.72 | — | — | fade in card 4's lower half "Department of Economic Affairs" Inter Bold 44 (two lines), "आर्थिक कार्य विभाग" 34; 4.04 "Budget Division" / "बजट प्रभाग" |
| 4.84 | — | — | stamp green "सहमति" chip on card 4 |
| 6.47 | — | — | shot #nss: stamp card with "NSS" |
| 8.75 | — | — | words "National Savings Scheme"; 9.25 Hindi; hold |

## s178
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · medium · from 1 Oct 2024 no interest on any NSS-87 or NSS-92 account.
Layout: `round-postmark` left (centre 420, 470, scale 1.6) "1 OCT 2024 से". Right two account cards x 820–1280 and 1340–1800, y 260–640: "NSS-87" / "NSS-92" Inter Bold 80, under each "ब्याज: 0%" 52 (slate). Below, full width y 720–940: two chips x 160–940, 980–1760: "ठीक से खुले पुराने खाते" · "अनियमित खाते" (s179), each with a "भी" tag.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | postmark ring on |
| 0.62 | — | — | stamp "1 OCT 2024 से" |
| 3.50 | — | — | pop card "NSS-87" |
| 5.70 | — | — | pop card "NSS-92" |
| 7.66 | — | — | fade "ब्याज: 0%" on both (stagger 0.2) |
| 10.04 | — | — | slide chip 1 "ठीक से खुले पुराने खाते भी" |

## s179
Continues: s178
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · medium · irregular accounts too; then (sub-shot) SB Order 07/2024.
Sub-shots: `#nil` 0.00 (s178 layout), `#order` 2.90 (`sb-order-card` centred; number "SB ORDER 07/2024"; postmark "18 SEP 2024"; keyword "NSS-87 · NSS-92 ब्याज में कानूनी बदलाव" 46).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s178 screen |
| 1.30 | — | — | slide chip 2 "अनियमित खाते भी" |
| 2.36 | — | — | highlight both chips (stagger 0.1) |
| 2.90 | — | — | shot #order: empty order card |
| 4.70 | — | — | type "SB ORDER 07/2024" |
| 6.66 | — | — | stamp postmark "18 SEP 2024" |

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

## s183
Continues: s182
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · it ran only till NSS interest stopped; three cases; case 1 label.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | table: title + header |
| 0.66 | — | — | stamp postmark "30 SEP 2024 तक" |
| 3.44 | — | — | fade grey "combined जमा" line |
| 4.56 | — | — | fade three row number badges 1·2·3 (stagger 0.2) |
| 6.14 | — | — | row 1 band; words "2 खाते — 2 April 1990 के order से पहले" (44, two lines) |
| 9.24 | — | — | highlight "पहले" |

## s184
Continues: s183
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · case 1 rates; case 2 label and first rate.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | table, row 1 label |
| 0.82 | — | — | type row 1 col 2 "NSS दर" |
| 3.32 | — | — | type row 1 col 3 "POSA दर" |
| 4.94 | — | — | add "+ 200 basis points" Inter Bold 44 |
| 6.62 | — | — | band moves to row 2; words "2 खाते — उस order के बाद" |
| 10.38 | — | — | type row 2 col 2 "NSS दर" |

## s185
Continues: s184
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · case 2 second rate; case 3 label.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | table, rows 1–2 in progress |
| 0.84 | — | — | type row 2 col 3 "POSA दर" |
| 1.90 | — | — | band to row 3; words "2 से ज़्यादा खाते" |
| 2.74 | — | — | fade row 3 col 2 "पहले दो: ऊपर वाली व्यवस्था" (44, grey) |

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

## s189
Continues: s188
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · maturity from the date of majority; then (sub-shot) SB Order 05A/2024.
Sub-shots: `#case1` 0.00, `#order` 3.14 (`sb-order-card` centred; "SB ORDER 05A/2024"; postmark "11 OCT 2024"; keyword in s190).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | case 1 screen |
| 0.52 | — | — | fade flag at "18": "maturity: बालिग होने की तारीख से" 44 |
| 1.62 | — | — | highlight "बालिग होने की तारीख" |
| 3.14 | — | — | shot #order: empty card |
| 4.36 | — | — | type "SB ORDER 05A/2024" |
| 6.82 | — | — | stamp postmark "11 OCT 2024" |

## s190
Continues: s189
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · the clarification: a minor's PPF opened properly with a guardian keeps the PPF rate.
Layout: order card moves to left column (x 120–820, scale 0.55, y 200–510); keyword under it "एक बात साफ़" 50 (y 580). Right green-edge card x 900–1800, y 220–900: "Guardian के साथ ठीक से खुला minor का PPF खाता" 50 (two lines), divider, "PPF की दर पाता रहता है" 56 with green tick.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | order card centred |
| 0.00 | — | — | move card to left column |
| 0.90 | — | — | fade "एक बात साफ़" |
| 2.16 | — | — | slide right card; words line 1 |
| 6.02 | — | — | words "PPF की दर पाता रहता है" |
| 7.28 | — | — | draw green tick; highlight "PPF की दर"; hold |

## s191
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · case 2: several PPF accounts; the investor picks the primary.
Layout: PPF left column as s188 (tab 2 banded). Right card x 660–1800, y 200–940: three `passbook` pieces (scale 0.9) at x 820, 1160, 1500 (y 300–590), labels below y 640: "Primary account / प्राथमिक खाता" · "दूसरा" · "बाद के खाते"; note line y 820.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | PPF column with tabs; band on tab 2 |
| 0.98 | — | — | pop passbooks 1 and 2 (stagger 0.2) |
| 3.08 | — | — | fade note "Investor दो में से चुनता है" |
| 4.52 | — | — | green ring round passbook 1; words "Primary account"; 5.02 Hindi |
| 7.86 | — | — | fade "सबसे पुराना हो — ज़रूरी नहीं" under it |
| 9.52 | — | — | underline "ज़रूरी नहीं" |

## s192
Continues: s191
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · second account merged within the annual limit; extra refunded without interest.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s191 screen |
| 0.82 | — | — | draw curved arrow passbook 2 → 1; fade "merge" Inter Bold 44 |
| 1.94 | — | — | fade under arrow "सालाना सीमा के अंदर" 44 |
| 4.50 | — | — | `rupee-stack` (scale 0.5) pops below passbook 2 with "Extra: बिना ब्याज वापस" 40 |
| 6.66 | — | — | pop passbook 3 "बाद के खाते" |

## s193
Continues: s192
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · later accounts 0% from opening; annual limit ₹1.5 lakh incl. minor's account.
Layout: as s192; bottom yellow band in right card y 800–920 replaces note: "सालाना सीमा ₹1.5 lakh — अपना + minor की ओर से खोला खाता" 46.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s192 screen |
| 0.74 | — | — | stamp "0%" (slate) on passbook 3; 1.72 fade "खुलने की तारीख से" |
| 2.84 | — | — | note line out; slide bottom band with "सालाना सीमा" |
| 4.12 | — | — | count "₹1.5 lakh" |
| 6.00 | — | — | fade "अपना + minor की ओर से खोला खाता" |
| 9.62 | — | — | highlight "मिलाकर" phrase ("अपना + minor"); hold |

## s194
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · case 3: NRI irregular extension; who it covers.
Layout: PPF column (tab 3 banded). Right card x 660–1800, y 200–940: head "NRI" Inter Bold 72 + "अनिवासी भारतीय" 44, "अनियमित extension" 48 (y 260–400). Two condition rows with "और" between (y 470–600, 680–810): ① "PPF Scheme, 1968 के चालू खाते, holder बीच में NRI बना" ② "Form H में residential status नहीं पूछा" (s195).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | PPF column, tab 3 band |
| 0.68 | — | — | words "NRI"; 1.18 Hindi |
| 2.38 | — | — | fade "अनियमित extension" |
| 4.34 | — | — | words row ① "PPF Scheme, 1968" (Inter Bold 44) |
| 7.92 | — | — | fade "के चालू खाते" |
| 9.86 | — | — | fade "holder बीच में NRI बना"; highlight "बीच में" |

## s195
Continues: s194
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · second condition; POSA interest till 30 Sep 2024.
Layout: as s194; bottom strip y 840–930: "POSA ब्याज — 30 Sep 2024 तक" 46 with small round postmark.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s194 screen |
| 0.00 | — | — | pop "और" chip between rows |
| 0.46 | — | — | words row ② "Form H"; 1.72 "residential status" Inter Bold 44 + "आवासीय स्थिति" 34 |
| 2.92 | — | — | fade "नहीं पूछा"; underline |
| 4.80 | — | — | slide bottom strip "POSA ब्याज" |
| 6.34 | — | — | stamp "30 Sep 2024 तक" |

## s196
Continues: s195
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · after that nothing; and it doesn't apply to every account whose holder later became NRI.
Layout: as s195; slate note over the left tabs area? Keep right card: replace strip text.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s195 screen |
| 0.80 | — | — | fade "उसके बाद: 0%" after the strip (slate) |
| 2.76 | — | — | highlight both conditions ① ② (stagger 0.3): both needed |
| 3.16 | — | — | fade grey line under head: "हर खाता, जिसका holder बाद में NRI बना" 44 |
| 4.44 | — | — | strike it (slate) + slate cross |
| 7.36 | — | — | hold |

## s197
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · remaining minors and SSA: other schemes' irregular minor accounts.
Layout: two column cards: left x 160–940, y 220–900 "बाकी minors"; right x 980–1760 "SSA" Inter Bold 80 + "सुकन्या समृद्धि खाता" 44 (filled in s198–s202). Left card: "PPF", "SSA" chips with slate strike (x 220–860, y 380), then "बाकी schemes के अनियमित minor खाते" 48 (y 520–620).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | both card frames with heads "बाकी minors" / "SSA" |
| 2.08 | — | — | fade "सुकन्या समृद्धि खाता" |
| 3.74 | — | — | pop chips "PPF" "SSA" in left card |
| 7.42 | — | — | strike both chips ("के अलावा") |
| 8.20 | — | — | words "बाकी schemes के अनियमित minor खाते"; 10.68 highlight "minor" |

## s198
Continues: s197
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · regularised with simple interest at POSA rate; SSA opened by grandparents.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s197 screen |
| 0.54 | — | — | slide green box in left card y 680–860: "POSA दर पर" 48 |
| 1.86 | — | — | words "Simple interest" Inter Bold 48; 2.36 "साधारण ब्याज" 36 |
| 3.92 | — | — | green tick "नियमित"; fade word |
| 6.08 | — | — | right card: words "दादा-दादी ने खोला" 48 (y 380) |
| 9.44 | — | — | fade "legal guardian नहीं थे" 44; slate cross |

## s199
Continues: s198
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · guardianship goes to the natural guardian (surviving parent) or a legal guardian.
Layout: right card under row 1, arrow down then two options y 560–760 side by side (x 1010–1370, 1400–1740): "Natural guardian" / "प्राकृतिक अभिभावक" + grey "(जीवित parent)"; "Legal guardian" / "कानूनी अभिभावक".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s198 screen |
| 0.26 | — | — | draw arrow down; fade "guardianship →" 44 |
| 1.60 | — | — | pop option 1 "Natural guardian"; 2.10 Hindi |
| 3.80 | — | — | fade "(जीवित parent)" |
| 5.88 | — | — | pop option 2 "Legal guardian"; 6.38 Hindi |
| 7.16 | — | — | green ticks on both (stagger 0.2) |

## s200
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · SSA family limit: extra accounts closed; usual limit 2 girls per family.
Layout: "SSA" Inter Bold 72 + "सुकन्या समृद्धि खाता" 40 header left (x 160, y 200–300). Main white card x 160–1760, y 360–960: left half "आम सीमा: एक परिवार में 2 बालिकाएँ" with two `person-icons` #child copies (scale 1.3, x 300–620, y 520–820); right half: slate box "सीमा से ज़्यादा खुले SSA खाते → बंद" (x 960–1700, y 440–640); rows for exceptions come in s201.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | header + card on |
| 0.30 | — | — | fade "परिवार की सीमा से ज़्यादा खुले SSA खाते" in slate box |
| 4.01 | — | — | fade "→ बंद"; slate cross |
| 6.32 | — | — | fade "आम सीमा" |
| 7.63 | — | — | pop two #child icons (stagger 0.25) |
| 9.05 | — | — | count "2"; fade "बालिकाएँ"; highlight |

## s201
Continues: s200
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · exception for twins/triplets in the first 2 birth orders; affidavit + birth certificates.
Layout: as s200; right half below slate box, green-edge box y 680–940: "छूट: जुड़वाँ या तीन बच्चे — पहले 2 birth orders में" 44; chips "Affidavit / शपथ-पत्र" and "Birth certificates / जन्म प्रमाण-पत्र" (Inter Bold 44, Hindi 34).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s200 screen |
| 0.00 | — | — | slide green box; words "जुड़वाँ या तीन बच्चे — छूट" |
| 2.06 | — | — | fade "पहले 2 birth orders में"; underline "पहले 2" |
| 5.22 | — | — | pop chip "Affidavit" (guardian का); 5.72 Hindi |
| 6.88 | — | — | pop chip "Birth certificates"; 7.38 Hindi |

## s202
Continues: s201
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · first birth already 2+ girls → no extra account for the second birth's girl; then (sub-shot) the part's trap: NSS ≠ NSC.
Sub-shots: `#ssa` 0.00, `#trap` 8.14.
#ssa: s201 layout plus a slate line in the left half under the icons (x 200–920, y 840–950, two lines, 40 px): "पहले जन्म में ही 2+ बालिकाएँ" / "→ दूसरे जन्म की बालिका: extra खाता नहीं".
#trap: exam-trap component: banner y 170–380 "NSS ≠ NSC"; two cards (x 160–940, 980–1760, y 440–860): left "NSS" Inter Bold 96 / "National Savings Scheme" 44 / "राष्ट्रीय बचत योजना" 36 (this part); right (yellow border) "NSC" / "National Savings Certificate" / "राष्ट्रीय बचत पत्र" (s203). No remember bar.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | s201 screen |
| 0.01 | — | — | fade slate line part 1 "पहले जन्म में ही 2+ बालिकाएँ" |
| 4.19 | — | — | fade part 2 "दूसरे जन्म की बालिका: extra खाता नहीं"; slate cross |
| 8.14 | — | — | shot #trap: banner on |
| 9.10 | — | — | words "NSS ≠ NSC" |
| 10.58 | — | — | slide left card "NSS" |
| 12.36 | — | — | words "National Savings Scheme"; 12.86 Hindi |

## s203
Continues: s202
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · NSC is a different thing.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | trap screen, NSS card |
| 0.60 | — | — | slide right card "NSC" |
| 2.46 | — | — | words "National Savings Certificate"; 2.96 "राष्ट्रीय बचत पत्र" |
| 4.50 | — | — | pop "≠" disc (slate) in the gap between the cards; pulse the banner "NSS ≠ NSC" |
| 5.34 | — | — | hold to cut (scene ends 0.7 s after "है" — the extra trap second needs a 1 s pad at the end of s203) |
## s204
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: wipe (from right) · wide · Part 9 opens on the order that settled two online facilities.
Layout: `sb-order-card` at standard place (960,560), 1400×560: number line "SB ORDER 06/2024" Inter Bold 120; postmark ring (centre 1440,420) "27 AUG 2024"; keyword line (y 690) Hindi 56 "दो online सुविधाएँ · अलग-अलग तारीखों से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card already drawn (border, red strip, empty postmark ring) |
| 1.62 | — | — | type "SB ORDER 06/2024" |
| 3.39 | — | — | stamp postmark date "27 AUG 2024" |
| 6.59 | — | — | fade keyword "दो online सुविधाएँ" |
| 9.35 | slow push to 1.04 (ends 10.9) | — | fade "· अलग-अलग तारीखों से", highlight it (soft band) |
Camera holds at 1.04; s205 cuts fresh at 1.

## s205
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · the two facilities, each with its own start date.
Layout: left column x 120–820: `sb-order-card` at scale 0.55 (y 320–628) carrying "SB ORDER 06/2024" + "27 AUG 2024" (keyword written 64 px so it reads ≥ 35 px). Right x 900–1800, two white row cards (#ead9a8 border): row 1 y 200–520, row 2 y 580–900. Each: term left (Inter Bold 88) with Hindi 44 beneath, Hindi line right (52), red `round-postmark` pill with the date at far right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | small order card + row-1 card present; pop "MIS" |
| 0.50 | — | — | fade "मासिक आय योजना" |
| 0.71 | — | — | fade "online closure" (Hindi line: "online बंद करना") |
| 1.91 | — | — | stamp postmark "20 April 2024 से" |
| 5.01 | — | — | row-2 card draws; pop "SCSS"; 5.50 fade "वरिष्ठ नागरिक बचत योजना" |
| 6.38 | — | — | fade "closure और extension" |
| 8.51 | — | — | stamp postmark "17 August 2024 से" |

## s206
Continues: s205
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · read each scheme's online change separately; then the Internet Banking closure steps.
Sub-shots: `#dates` 0.00 (s205 layout), `#steps` 4.92.
Layout `#steps`: left `system-screen-icon` scale 1.4 at x 120–680, y 300–860 (screen shows "Internet Banking" Inter 40). Right x 760–1800: title "DOP Internet Banking" Inter Bold 72 (y 230), Hindi 48 "डाक विभाग इंटरनेट बैंकिंग" (y 300), then `step-list` frame (four empty numbered step cards, x 760–1800, y 360–980).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | s205 carried |
| 1.82 | — | — | underline both date postmarks (stagger 0.3); fade bottom line (y 960) "हर scheme की अपनी तारीख" Hindi 48 |
| 4.92 | cut to #steps | — | screen icon + 4 empty step cards present; type "DOP Internet Banking" |
| 5.42 | — | — | fade Hindi title |
| 7.26 | — | — | fade "closure के कदम" red Hindi 52 beside title (x 1380) |

## s207
Continues: s206
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · steps 1–2: pick the account, pick the linked POSA.
Component: `step-list` — 4 white step cards (x 760–1800, each 140 tall, from y 360, gap 16), red badge 1–4; one Hindi line each (52 px) with English terms inline; no closing chip.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | s206 #steps carried |
| 1.14 | — | — | step 1 fades "MIS या SCSS खाता चुनें"; highlight band on step 1; monitor screen text swaps to "MIS / SCSS" |
| 6.30 | — | — | step 2 fades "Credit के लिए जुड़ा POSA चुनें"; band moves to step 2 (step 1 ink) |
| 7.86 | — | — | screen swaps to "POSA"; pulse step-2 badge |

## s208
Continues: s207
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · steps 3–4; then SCSS extension adds its own checks.
Sub-shots: `#steps` 0.00, `#ext` 7.02.
Layout `#ext`: same monitor left; right x 760–1800 white card: header "SCSS Extension" Inter Bold 72 + "SCSS अवधि विस्तार" Hindi 48; four tick rows (y 420, 540, 660, 780; Hindi 52, green ticks at x 820).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | step 3 fades "Net रकम और penalty देखें"; band to step 3; screen swaps to "₹ Net" |
| 3.28 | — | — | step 4 fades "transaction password से request पक्की"; band to step 4 |
| 4.11 | — | — | screen swaps to "••••••" |
| 7.02 | cut to #ext | — | card + header present; 7.52 fade Hindi header |
| 9.66 | — | — | row 1 "शर्तें मानना", draw tick |
| 11.72 | — | — | row 2 "नई maturity date", draw tick |

## s209
Continues: s208
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · rate and quarterly interest shown; going online does not lift the scheme's conditions.
Layout: #ext carried; rule band (#f3ead6, yellow bar left) across x 120–1800, y 880–990, Hindi 52.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | #ext carried (2 rows ticked) |
| 0.47 | — | — | row 3 "दर", draw tick |
| 1.45 | — | — | row 4 "quarterly ब्याज", draw tick |
| 3.47 | — | — | band draws; fade "Online होने से, closure या extension की शर्तें नहीं हटतीं" |
| 8.03 | — | — | highlight words "नहीं हटतीं" |

## s210
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · the order that started the interest-certificate download.
Layout: `sb-order-card` at scale 0.8 centred top (x 400–1520, y 150–598): "SB ORDER 08/2025", postmark "7 MAY 2025", keyword (64 px) "Internet Banking से certificate download". Bottom band y 660–990: `system-screen-icon` (x 420–700), ink arrow x 740–1100, drawn certificate sheet (white, red seal, ₹) x 1140–1400 with term beside it x 1440–1800: "Interest Certificate" Inter Bold 56 / "ब्याज प्रमाणपत्र" 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | blank order card + certificate sheet present |
| 0.84 | — | — | type "Interest Certificate"; 1.34 fade Hindi |
| 3.66 | — | — | type "SB ORDER 08/2025" |
| 5.64 | — | — | stamp postmark "7 MAY 2025" |
| 8.06 | — | — | fade keyword line |
| 8.68 | — | — | pop screen icon |
| 11.52 | — | — | draw arrow screen → certificate; pulse certificate |

## s211
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · deployed a week before the order; current or previous financial year.
Layout: top y 180–540: ink track x 240–1680 (y 380); pin right x 1420 "7 May 2025" Inter Bold 56 + "SB Order 08/2025" grey 40; pin left x 500 "30 April 2025" + "deploy" grey; amber bracket between pins (y 320) "एक हफ़्ता पहले" Hindi 48. Bottom y 620–960: two white cards x 160–900 and x 1020–1760, Hindi 56, green ticks.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | track + right pin (7 May 2025 · SB Order 08/2025) present |
| 1.12 | — | — | pop left pin "30 April 2025" |
| 1.90 | — | — | draw bracket; fade "एक हफ़्ता पहले" |
| 3.32 | — | — | fade "deploy" under left pin |
| 4.98 | — | — | left card "चालू financial year" |
| 7.62 | — | — | right card "पिछला financial year" |
| 9.32 | — | — | draw both ticks (stagger 0.2) |

## s212
Continues: no
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · where to find it; then ATM charges and the circular.
Layout: left x 120–900, y 200–900: drawn browser panel (white, ink frame, sand menu bar with tabs "Accounts" and two blank tabs), dropdown below "Accounts" listing "Interest Certificate" (Inter 48). Right x 980–1800: `atm-card` scale 0.9 (y 220–560), title "ATM Charges" Inter Bold 72 / "ATM शुल्क" 48 (y 640–720), `round-postmark` (centre 1540, 860) "30 OCT 2025" with label "Directorate circular" Inter 44 / "निदेशालय का परिपत्र" 36 left of it.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | browser panel present; highlight "Accounts" tab |
| 1.70 | — | — | slide dropdown down; type "Interest Certificate" |
| 2.82 | — | — | highlight option |
| 5.33 | — | — | pop `atm-card`; type "ATM Charges"; 5.83 fade Hindi |
| 6.97 | — | — | fade "Directorate circular"; 7.47 Hindi |
| 8.85 | — | — | stamp postmark "30 OCT 2025" |

## s213
Continues: s212
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · other banks' ATMs from 1 Nov 2025; the table arrives.
Sub-shots: `#atm` 0.00 (s212 layout), `#table` 6.18.
Layout `#table`: table card x 120–1800, y 170–800. Red header y 170–290: col 1 x 140–760 "ATM" ; col 2 x 760–1100 "Free" / "मुफ़्त लेनदेन"; col 3 x 1100–1450 "Financial" / "वित्तीय"; col 4 x 1450–1780 "Non-financial" / "गैर-वित्तीय" (Inter Bold 44 white, Hindi 34 pale yellow). Rows 150 tall from y 300 (3 rows, empty). Note line y 770 grey Hindi 36.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | s212 carried |
| 0.76 | — | — | fade under postmark "दूसरे banks के ATM" Hindi 44 |
| 3.26 | — | — | fade amber pill "1 November 2025 से" |
| 6.18 | cut to #table | — | card + header present (Hindi lines fade 6.68) |
| 7.66 | — | — | note types "1 November 2025 से · free सीमा के बाद" |

## s214
Continues: s213
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · GST extra; row 1: other bank, metro.
Layout: #table carried. Row 1 y 300–450: label "दूसरे bank का ATM" Hindi 48, sub "metro शहर" grey 38.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | table carried; note adds "· GST अलग" |
| 0.56 | — | — | underline "GST अलग" |
| 1.36 | — | — | fade row-1 label; highlight band on row 1 |
| 3.80 | — | — | fade "metro शहर" |

## s215
Continues: s214
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · row 1 free count; row 2: other bank, non-metro.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | table carried; pop "3" (Inter Bold 72) in row 1, Free column |
| 2.06 | — | — | row 2 (y 450–600) fades "दूसरे bank का ATM"; band moves to row 2 |
| 3.64 | — | — | fade "non-metro" |

## s216
Continues: s215
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · charges for rows 1–2, then the DOP ATM row.
Row 3 y 600–750: label "DOP ATM" Inter Bold 52 / "डाक विभाग का ATM" 36.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | pop "5" row 2 Free |
| 1.72 | — | — | band spans rows 1–2 |
| 3.72 | — | — | pop "₹23" rows 1 and 2 Financial (stagger 0.15) |
| 6.68 | — | — | pop "₹11" rows 1 and 2 Non-financial (stagger 0.15) |
| 8.08 | — | — | row 3 label fades; band moves to row 3 |
| 9.64 | — | — | pop "5" row 3 |
| 11.34 | — | — | pop "₹10" |
| 12.76 | — | — | pop "₹5" |

## s217
Continues: s216
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · DOP ATM charges unchanged; cash withdrawal is financial.
Layout: table carried; bottom strip y 830–990: two chips x 120–940 and x 980–1800 (white, #ead9a8 border, Hindi 48).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | full table, band on row 3 |
| 2.24 | — | — | stamp amber pill "नहीं बदले" in row-3 label cell (x 560–750) |
| 4.42 | — | — | pulse pill |
| 5.30 | — | — | left chip with `rupee-stack` icon: "Cash निकालना = financial" |
| 6.41 | — | — | highlight Financial header column |

## s218
Continues: s217
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · balance check is non-financial; the trap: both count in the free limit.
Sub-shots: `#table` 0.00, `#trap` 3.07.
Component: `exam-trap` — banner x 120–1800, y 160–380 ("EXAM TRAP · परीक्षा का जाल", trap line Hindi 52 white); two white cards (x 160–700, x 800–1340, y 430–720) "Financial / वित्तीय" with `rupee-stack`, "Non-financial / गैर-वित्तीय" with `system-screen-icon`; "+" between; amber pill x 1420–1760 "एक ही free सीमा"; remember bar y 780–980 empty (s219 fills). No stamp numbers.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.01 | — | — | right chip "Balance देखना = non-financial" |
| 1.57 | — | — | highlight Non-financial header |
| 3.07 | cut to #trap | — | banner + two cards present |
| 4.57 | — | — | words trap line "Free सीमा में financial और non-financial दोनों साथ गिने जाते हैं" |
| 9.11 | — | — | draw bracket from both cards; pop pill "एक ही free सीमा" |

## s219
Continues: s218
Section label: PART 9 · E-BANKING AND ATM
In: cut · wide · an option that says balance inquiry is not counted is wrong.
Layout: #trap carried; remember bar holds the option line Hindi 48 (x 160–1600), slate cross at x 1700.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | trap screen carried (held a full second past the trap line) |
| 1.47 | — | — | fade "balance inquiry free सीमा में नहीं गिनी जाती" |
| 4.36 | — | — | strike line (slate); draw slate cross; fade "गलत" slate 52 |

## s220
Continues: no
Section label: PART 10 · FREEZING
In: wipe (from right) · wide · the order on matured but unclosed accounts.
Layout: `sb-order-card` at (960,560): "SB ORDER 10/2025", postmark "15 JUL 2025", keyword Hindi 56 "mature हो चुके, पर बंद न हुए खाते".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card drawn, empty postmark |
| 1.50 | — | — | type "SB ORDER 10/2025" |
| 3.02 | — | — | stamp "15 JUL 2025" |
| 6.00 | — | — | fade "mature हो चुके," |
| 7.64 | — | — | fade "पर बंद न हुए खाते"; underline "बंद न हुए" |
| 8.60 | slow push to 1.03 (ends 10.3) | — | — |

## s221
Continues: no
Section label: PART 10 · FREEZING
In: cut · wide · freezing is a half-yearly task; which accounts.
Layout: top y 150–420: left key-term stamp x 120–760 "Freeze" Inter Bold 110 / "खाते पर रोक" 56 pale yellow; right x 840–1800 two Hindi lines 52: "पहचानना + freeze करना" (y 230), "हर छह महीने · लगातार काम" (y 340) with two half-circle calendar ticks. Bottom card y 470–990: "कौन से खाते?" Hindi 52 (y 530); 3×2 chips (520×180, from x 160, gap 40; rows y 580, 790), term Inter Bold 64 + Hindi 36.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | stamp card present |
| 0.36 | — | — | fade line 1 "पहचानना + freeze करना" |
| 1.72 | — | — | type "Freeze" in stamp; 2.22 fade Hindi |
| 2.78 | — | — | fade line 2 |
| 6.15 | — | — | bottom card + title |
| 7.83 | — | — | pop "MIS / मासिक आय योजना" |
| 8.95 | — | — | "SCSS / वरिष्ठ नागरिक बचत योजना" |
| 10.89 | — | — | "TD / सावधि जमा" |
| 11.73 | — | — | "KVP / किसान विकास पत्र" |
| 13.07 | — | — | "NSC / राष्ट्रीय बचत पत्र" |
| 14.57 | — | — | "RD / आवर्ती जमा" |

## s222
Continues: no
Section label: PART 10 · FREEZING
In: cut · wide · PPF without extension too; the condition: 3 years after maturity, still not closed.
Layout: top row y 160–300: 7 compact chips (Inter Bold 52, 200×110, from x 120, gap 40): MIS SCSS TD KVP NSC RD + PPF slot; under PPF amber Hindi 36 "बिना extension के". Timeline y 420–900: ink track x 200–1720 (y 600); pin x 300 "maturity" Hindi 52; red bar grows x 300–1300 labelled "3 साल" Inter Bold 72 above; pin x 1300 "अब भी बंद नहीं" Hindi 48.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | six chips + empty track present |
| 0.62 | — | — | pop "PPF" chip (amber border); 1.12 fade "लोक भविष्य निधि" 36 below |
| 2.48 | — | — | fade "बिना extension के" |
| 5.10 | — | — | fade "शर्त:" red 52 (x 200, y 470) |
| 6.28 | — | — | pop maturity pin |
| 7.10 | — | — | grow bar (dur 1.0); fade "3 साल" |
| 8.24 | — | — | pop end pin "अब भी बंद नहीं" |

## s223
Continues: s222
Section label: PART 10 · FREEZING
In: cut · wide · the freeze reason INOP; counted from maturity, not from the last transaction.
Layout: key-term stamp at bar end x 1380–1800, y 380–620: "INOP" Inter Bold 110, "Inoperative more than 3 years" Inter 40, "3 साल से ज़्यादा निष्क्रिय" 40 pale yellow. Below track y 760–900: slate pin x 900 "आख़िरी लेनदेन" Hindi 48.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | s222 carried |
| 0.24 | — | — | stamp card (empty) at bar end |
| 2.02 | — | — | type "INOP" |
| 3.66 | — | — | fade "Inoperative more than 3 years"; 4.16 fade Hindi |
| 6.36 | — | — | pulse maturity pin; fade "गिनती यहीं से" green Hindi 44 under it |
| 7.78 | — | — | pop slate pin "आख़िरी लेनदेन" |
| 8.98 | — | — | strike it; slate cross |

## s224
Continues: no
Section label: PART 10 · FREEZING
In: cut · wide · twice a year: the table.
Layout: title "साल में दो बार" Hindi 56 (y 200). Table card x 120–1800, y 240–640: red header y 240–340, cols "maturity से 3 साल पूरे" (x 140–700) · "काम शुरू" (x 700–1240) · "पूरा" (x 1240–1780), Hindi 40 white; rows 150 tall (y 350, 500), values Inter Bold 64 (dates English). Bottom y 690–990 free for s225.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | title + table header present |
| 2.84 | — | — | row 1 "30 June"; band on row 1 |
| 9.12 | — | — | "1 July" with arrow from col 1 |
| 10.74 | — | — | row 2 "31 December"; band moves to row 2 |

## s225
Continues: s224
Section label: PART 10 · FREEZING
In: cut · wide · both rounds within 15 days; freeze is a protective hold, not confiscation.
Layout: bottom y 690–990: left fact card x 120–860 (green tick, Hindi 52 "Freeze = सुरक्षा वाली रोक"); right x 920–1800 two slate rows (Hindi 48) y 730 and 870.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.01 | — | — | "1 January" in row 2 |
| 2.89 | — | — | "15 दिन के अंदर" pops in both rows, col 3 (stagger 0.2); band spans both rows |
| 4.95 | — | — | fact card fades; 6.35 highlight "सुरक्षा वाली रोक" |
| 7.45 | — | — | fade row "पैसा ज़ब्त हो गया" |
| 9.65 | — | — | strike it (slate) |

## s226
Continues: s225
Section label: PART 10 · FREEZING
In: cut · wide · nor already paid; then unfreeze and payment, from the SOP of SB Order 25/2022.
Sub-shots: `#freeze` 0.00 (s225 layout), `#unfreeze` 3.33.
Layout `#unfreeze`: title Hindi 56 "Freeze हटाना और भुगतान" (y 200); `sb-order-card` at (960,580): "SB ORDER 25/2022", keyword "SOP · freeze हटाना और भुगतान", postmark empty.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | s225 carried; fade row 2 "भुगतान हो चुका" |
| 1.58 | — | — | strike it (slate) |
| 3.33 | cut to #unfreeze | — | blank order card present; fade title |
| 9.49 | — | — | type "SB ORDER 25/2022" |
| 11.81 | — | — | fade keyword: "SOP" Inter Bold 56 + "मानक संचालन प्रक्रिया" 40 |

## s227
Continues: s226
Section label: PART 10 · FREEZING
In: cut · wide · SOP date; the documents, block 1.
Sub-shots: `#unfreeze` 0.00, `#docs` 2.70.
Layout `#docs`: card x 120–1800, y 170–980, header "ज़रूरी documents" Hindi 56 + "1/2" grey; three rows 220 tall (y 280, 510, 740): icon left (x 180–400), text x 460: term Inter Bold 56 + Hindi 40.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | stamp postmark "SOP 16 DEC 2022" |
| 2.70 | cut to #docs | — | card + header |
| 4.72 | — | — | `passbook` icon; "Passbook या certificate" / "पासबुक या प्रमाणपत्र" |
| 7.44 | — | — | ID-card icon; "KYC documents (आज के)" / "केवाईसी दस्तावेज़" |
| 9.20 | — | — | phone icon; "Mobile number" / "मोबाइल नंबर" |

## s228
Continues: no
Section label: PART 10 · FREEZING
In: cut · wide · documents, block 2 (same card position).
Layout: same card; header "ज़रूरी documents" + "2/2"; grey summary line y 260 "Passbook/certificate · KYC · mobile ✓" Hindi/English 38; three rows (y 330, 540, 750), 200 tall.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | card, header, summary line present |
| 1.04 | — | — | `consent-form-sheet` icon; "SB-7A" Inter Bold 56 / "closure form (बंद करने का फ़ॉर्म)" 40 |
| 4.30 | — | — | signature icon; "Acquittance" / "खाताधारक की पावती" |
| 6.30 | — | — | `cheque-leaf` icon; "POSA या bank खाते की details" Hindi 48 |

## s229
Continues: s228
Section label: PART 10 · FREEZING
In: cut · wide · cheque/passbook copy where needed; then the checks chain begins.
Sub-shots: `#docs2` 0.00, `#chainA` 5.48.
Layout `#chainA`: three tall white cards x 120–620, 710–1210, 1300–1800, y 220–960, red arrows between; red number badge, header term Inter Bold 52 + Hindi 36, then Hindi lines 44 every 80 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | block 2 carried |
| 2.06 | — | — | fade under row 3 grey 40: "जहाँ ज़रूरी: cancelled cheque या passbook की copy" |
| 5.48 | cut to #chainA | — | card 1 present: "Counter PA / SPM" + "काउंटर डाक सहायक / उप डाकपाल" |
| 7.76 | — | — | line "पहचान" |
| 8.36 | — | — | line "खाते की details" |
| 10.42 | — | — | line "signatures" |

## s230
Continues: s229
Section label: PART 10 · FREEZING
In: cut · wide · match with Finacle and records; SO/BO cases go to HO.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | card 1 carried; line "Finacle + original records से मिलान" (amber band) |
| 3.89 | — | — | arrow 1→2 draws; card 2 header "SO / BO का खाता" + "उप डाकघर / शाखा डाकघर" |
| 7.31 | — | — | line "SPM case भेजता है" |
| 9.09 | — | — | line "→ HO" Inter Bold 56; band moves to card 2 |

## s231
Continues: s230
Section label: PART 10 · FREEZING
In: cut · wide · HO PA and APM SB verify; two HO Supervisors lift the freeze.
Sub-shots: `#chainA` 0.00, `#chainB` 7.80.
Layout `#chainB`: same three card slots; slot 1 a grey stub "HO PA + APM SB verify ✓" (Inter 40, grey); slot 2 card 4; slot 3 empty dashed (s232).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | arrow 2→3; card 3 header "HO" + "प्रधान डाकघर" |
| 0.96 | — | — | line "तय PA" |
| 3.18 | — | — | line "APM SB" Inter Bold 48 |
| 5.50 | — | — | line "case verify"; draw green tick |
| 7.80 | cut to #chainB | — | stub + card 4 header "2 HO Supervisors" / "2 HO पर्यवेक्षक" |
| 9.32 | — | — | pop "2" badge; 11.52 line "freeze हटाते हैं" |

## s232
Continues: s231
Section label: PART 10 · FREEZING
In: cut · wide · closure by Counter PA, verified by APM SB; entry in the INOP closure register.
Layout: slot 3 holds card 5 (y 220–560) and card 6 (y 620–960) stacked, joined by a down arrow; card 6 has `form-register` scale 0.4 with "INOP" on its left header.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | chainB carried |
| 0.48 | — | — | arrow 4→5; card 5 "Counter PA खाता बंद करता है" |
| 3.32 | — | — | line "APM SB closure verify"; tick |
| 6.90 | — | — | down arrow; card 6 "HO" |
| 9.00 | — | — | `form-register` pops; write "INOP" on its header; fade "INOP closure register" Inter Bold 44 + "अलग register" 36 |

## s233
Continues: no
Section label: PART 10 · FREEZING
In: cut · wide · don't confuse INOP freeze with a silent account.
Component: `compare-cards` — no question line; left card (red band) x 120–900, y 170–860 "INOP freeze" / "maturity के बाद रोक": facts "mature हो चुके खाते", "maturity से 3 साल"; right card (yellow band) x 1020–1800 "Silent Account" / "निष्क्रिय खाता": up to four Hindi facts (48). VS disc at (960, 500). Takeaway band y 890–990 (s235).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | left card full; right card empty band |
| 0.41 | — | — | type "Silent Account"; 0.91 fade Hindi |
| 1.54 | — | — | pop VS disc |
| 2.43 | — | — | fact 1 "साधारण savings खाता" |
| 4.91 | — | — | fact 2 "3 पूरे साल" Inter Bold |
| 7.38 | — | — | "· कोई जमा या निकासी नहीं" |

## s234
Continues: s233
Section label: PART 10 · FREEZING
In: cut · wide · interest credit doesn't count; revival needs application and identity process.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | compare cards carried |
| 0.59 | — | — | fact 3 "ब्याज credit = लेनदेन नहीं" |
| 2.81 | — | — | underline "नहीं" |
| 4.11 | — | — | fact 4 header "Revival" Inter Bold 48 / "फिर से चालू" 36 |
| 7.05 | — | — | "खाताधारक की application" |
| 9.53 | — | — | "+ पहचान की प्रक्रिया" |

## s235
Continues: s234
Section label: PART 10 · FREEZING
In: cut · wide · two rules, two events: each counted from its own event.
Layout: takeaway band (#f3ead6) x 120–1800, y 890–990, Hindi 52 "दो नियम, दो अलग घटनाएँ".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | compare cards carried |
| 1.43 | — | — | band draws; fade takeaway |
| 4.85 | slow push 1.03 on VS centre | — | highlight left fact "maturity से 3 साल" |
| 6.85 | — | — | highlight right fact "कोई जमा या निकासी नहीं" |
| 10.91 | — | — | hold (camera stays 1.03 to the fade) |

## s236
Continues: no
Section label: RECAP · PARTS 8–10
In: fade · wide · recap card 1: irregular accounts.
Component: `recap-card` — envelope x 200–1720, y 160–980; flap "RECAP · दोहराव", red title "Parts 8–10 · भाग 8–10", seal "1/2"; three rows (y 400, 590, 780): English term Inter Bold 56, Hindi 38 beneath, yellow fact pill at right (x 1080–1620, Hindi 44), green tick at x 1660.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | envelope, flap, title present |
| 5.32 | — | — | row 1 "Irregular Account" / "अनियमित खाता" |
| 6.84 | — | — | pill "सिर्फ Ministry of Finance नियमित करे" |
| 8.48 | — | — | draw tick 1 |

## s237
Continues: s236
Section label: RECAP · PARTS 8–10
In: cut · wide · six categories; NSS balances at 0%.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 2 "Guidelines" / "दिशानिर्देश" |
| 1.06 | — | — | pill "6 categories"; 1.26 tick 2 |
| 2.44 | — | — | row 3 "NSS-87 · NSS-92" / "सभी balances" |
| 7.52 | — | — | pill "ब्याज 0%" |
| 8.18 | — | — | tick 3 |

## s238
Continues: no
Section label: RECAP · PARTS 8–10
In: cut · wide · recap card 2 (same envelope, seal "2/2"): minor PPF, ATM.
Layout: identical envelope and rows to s236.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | envelope present; row 1 "Minor PPF" / "Guardian के साथ खुला" |
| 4.20 | — | — | pill "PPF की दर" |
| 5.42 | — | — | tick 1 |
| 5.94 | — | — | row 2 "ATM" / "एटीएम" |
| 6.26 | — | — | pill "free सीमा: दोनों तरह के transactions" |

## s239
Continues: s238
Section label: RECAP · PARTS 8–10
In: cut · wide · ATM charges; freeze of matured accounts.
Layout: row 2 gets a second pill line; row 3 two pills stacked (x 1080–1620, y 760 and 840).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | card 2 carried |
| 1.24 | — | — | second pill (y 650) with "फिर ₹23" |
| 2.88 | — | — | pop "· ₹11" beside it (own text); 3.30 tick 2 |
| 3.62 | — | — | row 3 "Freeze (mature खाते)" / "खाते पर रोक" |
| 5.78 | — | — | pill A "maturity से 3 साल" |
| 8.12 | — | — | pop "· INOP" (own text) in pill A |
| 8.98 | — | — | pill B "1 July" |
| 10.50 | — | — | pop "· 1 January" (own text) |
| 11.64 | — | — | pop "· 15 दिन" (own text); 12.32 tick 3 |
## s240
Continues: no
Section label: PART 11 · CORRECTIONS
In: wipe (from right) · medium · SB Order 03/2024 limits HIARM to interest adjustment only.
Layout: order card centred (960, 560), x 260–1660, y 280–840; number y 400–520; postmark (1440, 510); keyword line y 620–700, "HIARM" Inter Bold 64 left, Hindi beside.
Piece: `sb-order-card`, `round-postmark` inside its ring.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card base + red top strip on (draw 0.5) |
| 1.42 | — | — | type "SB ORDER 03/2024" (Inter Bold 110) |
| 3.00 | — | — | stamp postmark date "14 MAY 2024" |
| 6.14 | — | — | words "HIARM" (bold, ink) |
| 6.64 | — | — | fade "ब्याज adjustment menu" (44, grey) under it |
| 8.64 | — | — | words keyword "→ सिर्फ ब्याज की adjustment तक सीमित" (48) |
| 9.10 | push to 1.04 over 3 s | — | highlight words "सिर्फ ब्याज" (#fde9a6) |
| 12.30 | holds (no return) | — | hold to cut |

## s241
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · principal through HIARM goes to the wrong head; principal needs an authorised transaction.
Layout: two rows of three boxes joined by ink arrows. Top row (wrong path) y 170–430: "Principal / मूलधन" box x 120–560, "HIARM" box x 740–1180, "ब्याज head" box x 1360–1800. Bottom row (right path) y 470–720: "Principal का अंतर" x 120–560 → "Authorised transaction / अधिकृत लेनदेन" x 740–1500. Area y 760–990 kept free for s242.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | pop box "Principal" (Inter Bold 56); fade "मूलधन" 0.5 s later |
| 1.32 | — | — | draw arrow, pop "HIARM" box |
| 4.70 | — | — | draw arrow, pop "ब्याज head" box (Hindi "ब्याज के head में दर्ज") |
| 4.94 | — | — | slate cross on that box; strike arrow (slate) |
| 8.42 | — | — | pop "Principal का अंतर" box |
| 10.22 | — | — | draw arrow; pop "Authorised transaction" (bold 52) |
| 10.72 | — | — | fade "अधिकृत लेनदेन" beneath |
| 11.62 | — | — | green tick on it |

## s242
Continues: s241
Section label: PART 11 · CORRECTIONS
In: cut · wide · the authorised transaction comes with a back-value-date relaxation; what back-value date means.
Layout: as s241; chip right of the green box x 1520–1800 y 540–650; definition strip y 770–990 x 120–1800 (white card, #ead9a8 border): term left, small `round-postmark` (r 70) at x 1700 with a back-pointing ink arrow from a "आज की entry" tag.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | s241 carried (both rows, tick) |
| 0.96 | — | — | pop chip "+ ज़रूरी ढील" (soft yellow) |
| 2.30 | — | — | highlight chip |
| 3.98 | — | — | color top row to supporting grey; fade strip; words "Back-value date" (Inter Bold 56) |
| 4.48 | — | — | fade "पूर्व-मूल्य तिथि" beneath (44) |
| 4.96 | — | — | pop tag "entry" + draw arrow back to postmark |
| 6.20 | — | — | words "मंज़ूर हुई पुरानी तारीख का असर" (44) beside term; stamp postmark "पुरानी तारीख" |
| 8.52 | — | — | hold |

## s243
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · no licence to change balances; then two separate problems.
Layout: top strip y 170–330 x 120–1800 (white card): "बिना अधिकार balance बदलना" (56). Below heading "दो अलग समस्याएँ" y 400; two cards y 460–960: card 1 x 120–900 (`passbook` piece, scale 0.8, whole), card 2 x 1020–1800 (red badge "2", body empty until s244).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | top card on; "staff" tag (Hindi "कर्मचारी") left |
| 1.24 | — | — | words "बिना अधिकार balance बदलना" |
| 4.00 | — | — | strike (slate) + slate cross; fade "छूट नहीं" (amber) |
| 5.30 | — | — | words heading "दो अलग समस्याएँ"; pop both card frames with badges "1", "2" |
| 6.72 | — | — | "Migration" (bold 52) in card 1; "प्रवासन" 0.5 s later |
| 7.96 | — | — | draw passbook; words "से छूटा पूरा खाता" (48) |
| 9.48 | — | — | highlight "पूरा खाता" |
| 11.14 | — | — | hold |

## s244
Continues: s243
Section label: PART 11 · CORRECTIONS
In: cut · wide → sub-shot · second problem (missed transactions); SB Order 18A/2023 extends the non-migrated procedure to closed schemes.
Layout: shot `#problems` = s243 layout; card 2: `pda-passbook` scale 0.5 with two rows left blank-highlighted (gaps). Shot `#order` (from 2.30): order card centred (960, 560).
Pieces: `pda-passbook`, `sb-order-card`.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | shot #problems; card 2: words "छूटे लेनदेन" (52), draw pda-passbook |
| 1.28 | — | — | pulse two empty rows (soft yellow) |
| 2.30 | — | — | shot #order: card base on; type "SB ORDER 18A/2023" |
| 3.22 | — | — | stamp postmark "2023" |
| 7.16 | — | — | words keyword "non-migrated खाते" (bold) + "की procedure" |
| 9.48 | — | — | words second line "बंद हो चुकी schemes पर भी" |
| 11.30 | — | — | highlight "भी" |
| 12.20 | — | — | hold |

## s245
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · don't send extra balance from bad data to another bank account; first fix the entitlement and accounting.
Layout: order chip top-left x 120–520 y 150–220 ("SB ORDER 18A/2023"). Row y 280–620: "गलत migrated data" card x 120–600 → `rupee-stack` (scale 0.9) at x 760–1060 labelled "extra balance" → drawn bank-building box "दूसरा bank खाता" x 1260–1800. Bottom two step cards y 680–960: x 120–900 and 1020–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | order chip on |
| 1.70 | — | — | pop card "गलत migrated data" |
| 3.34 | — | — | draw arrow; pop rupee-stack; words "extra balance" |
| 5.14 | — | — | draw arrow; pop "दूसरा bank खाता" box |
| 7.34 | — | — | slate cross on the arrow; strike (slate) "भेजना" |
| 8.02 | — | — | pop step card "1 · असली हक़ तय करें" |
| 9.44 | — | — | green tick 1 |
| 11.10 | — | — | pop step card "2 · accounting ठीक करें"; green tick at 12.10 |
| 13.02 | — | — | hold |

## s246
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · medium · SB Order 15/2025 is for transactions missed before migration.
Layout: order card centred (960, 560); keyword two lines y 610–760 inside card.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card base + strip on |
| 1.44 | — | — | type "SB ORDER 15/2025" |
| 3.18 | — | — | stamp postmark "20 NOV 2025" |
| 6.16 | — | — | words keyword "pre-migration" (bold) |
| 6.66 | — | — | fade "migration से पहले के" beneath |
| 9.82 | — | — | words "छूटे लेनदेन"; highlight it at 10.70 |
| 11.88 | push to 1.03 | — | hold |

## s247
Continues: s246
Section label: PART 11 · CORRECTIONS
In: cut · wide · only when the customer wants to keep a POSA, PPF or SSA account running; not every scheme or closure.
Layout: card moves to left column (scale 0.55, x 120–890, y 300–608). Right column x 960–1800: line "customer चाहता है" y 250; three chips y 330–470 (POSA, PPF, SSA, each English bold 52 + Hindi 34 beneath: "डाकघर बचत खाता", "लोक भविष्य निधि", "सुकन्या समृद्धि खाता"); "खाता चालू रहे" y 560; bottom strip y 720–900 x 120–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | from 1.03 back to 1 over 0.6 | — | s246 card carried |
| 0.32 | — | — | move card to left column; words "customer चाहता है" |
| 1.72 | — | — | pop POSA chip |
| 2.60 | — | — | pop PPF chip |
| 4.20 | — | — | pop SSA chip |
| 5.34 | — | — | words "खाता चालू रहे" + green tick |
| 7.80 | — | — | fade strip; words "हर scheme · हर closure case" |
| 10.42 | — | — | strike (slate) + slate cross |
| 11.42 | — | — | hold |

## s248
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · approval chain block 1 (steps 1–4).
Layout: heading "मंज़ूरी के कदम · 1–4" y 170; 2×2 step cards (white, red number badge): 1 x 100–920 y 230–540; 2 x 1000–1820 y 230–540; 3 x 100–920 y 580–890; 4 x 1000–1820 y 580–890; red arrows 1→2, elbow 2→3, 3→4. Footer y 915–995.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading on |
| 2.92 | — | — | pop card 1: "Pre-migration office" (bold 48) |
| 3.42 | — | — | fade "migration से पहले वाला office" |
| 8.14 | — | — | words "records वहीं हैं" (amber) |
| 9.68 | — | — | draw arrow; pop card 2: "SO → HO" (bold 64) |
| 10.18 | — | — | fade "Sub Office से Head Office को case" |
| 13.12 | — | — | hold |

## s249
Continues: s248
Section label: PART 11 · CORRECTIONS
In: cut · wide · SBCO checks balance and computes principal and interest differences separately; HO/GPO cases start card 4.
Layout: as s248. Card 3: "SBCO" + "बचत बैंक नियंत्रण संगठन"; two chips "principal" | "ब्याज" with an ink divider. Card 4 top half: "HO / GPO".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | draw arrow 2→3; pop card 3 "SBCO" |
| 0.50 | — | — | fade Hindi name |
| 1.00 | — | — | words "balance जाँचता है" |
| 3.10 | — | — | pop chip "principal का अंतर" |
| 4.34 | — | — | pop chip "ब्याज का अंतर" |
| 5.98 | — | — | draw divider; words "अलग-अलग" (highlight) |
| 7.12 | — | — | draw arrow 3→4; pop card 4 top: "HO / GPO" |
| 9.40 | — | — | words "eligible cases" |
| 10.78 | — | — | hold |

## s250
Continues: s249
Section label: PART 11 · CORRECTIONS
In: cut · wide · who approves; the order states exact principal and interest amounts.
Layout: as s248. Card 4 top half "HO / GPO → Gazetted Postmaster"; bottom half "SO / non-Gazetted HO → Divisional Head". Footer strip.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.58 | — | — | words "→ Gazetted Postmaster" (bold 44) |
| 1.08 | — | — | fade "राजपत्रित पोस्टमास्टर" |
| 3.32 | — | — | words "SO / non-Gazetted HO" (bold) |
| 6.70 | — | — | words "→ Divisional Head"; fade "मंडल प्रमुख" at 7.20 |
| 7.86 | — | — | fade footer "मंज़ूरी order में: principal और ब्याज सुधार की सही रकम" (44) |
| 11.60 | — | — | highlight "सही रकम" |
| 13.95 | — | — | hold |

## s251
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · approval chain block 2 (steps 5–8): Circle Office, Director CPRC.
Layout: same grid as s248, heading "मंज़ूरी के कदम · 5–8"; cards 5–8 in the same four places, same arrows.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading on |
| 0.20 | — | — | pop card 5 badge; words "proposal" |
| 1.48 | — | — | "Circle Office" (bold 52) |
| 1.98 | — | — | fade "परिमंडल कार्यालय" |
| 2.68 | — | — | words "Head of Circle की साफ़ सिफ़ारिश" (44); highlight "साफ़ सिफ़ारिश" 3.96 |
| 5.80 | — | — | draw arrow; pop card 6 "Director, CPRC Chennai" |
| 6.30 | — | — | fade "निदेशक, CPRC चेन्नई" |
| 8.76 | — | — | words "parameter की ढील की मंज़ूरी" |
| 11.88 | — | — | hold |

## s252
Continues: s251
Section label: PART 11 · CORRECTIONS
In: cut · wide · after approval, transfer to HO if needed; no fee on administrative transfer.
Layout: as s251. Card 7 with small `passbook` (scale 0.4) + arrow to "HO"; `round-postmark` r 70 at card's right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | elbow arrow 6→7; pop card 7 "मंज़ूरी के बाद" |
| 1.28 | — | — | words "(ज़रूरत हो तो)" grey |
| 3.26 | — | — | pop passbook, draw arrow to "HO" |
| 4.78 | — | — | words "transfer" |
| 5.88 | — | — | "Administrative transfer" (bold 44) |
| 6.38 | — | — | fade "प्रशासनिक स्थानांतरण" |
| 7.86 | — | — | stamp postmark "transfer fee: नहीं" (green ink) |
| 10.14 | — | — | hold |

## s253
Continues: s252
Section label: PART 11 · CORRECTIONS
In: cut · wide · HO sets authorised users via CPC; CEPT gives system rights and date-bound relaxation.
Layout: as s251. Card 8 split in two lines: "HO → CPC" / "CEPT".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | draw arrow 7→8; pop card 8: "HO → CPC" (bold 52) |
| 0.98 | — | — | fade "केंद्रीकृत प्रसंस्करण केंद्र" (34) |
| 2.68 | — | — | words "authorised users तय" |
| 5.32 | — | — | "CEPT" (bold 52); fade "डाक प्रौद्योगिकी उत्कृष्टता केंद्र" 5.82 |
| 6.24 | — | — | words "system का अधिकार" |
| 9.32 | — | — | words "तय तारीख के लिए parameter में ढील" |
| 9.66 | push on '#card8' zoom 1.06 | — | highlight "तय तारीख" |
| 12.21 | holds | — | hold |

## s254
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · principal and interest post separately; menus table, row POSA.
Layout: top pills y 160–260: "Principal" x 300–800, "ब्याज → HIARM" x 1120–1620, "अलग-अलग" between. Table card x 120–1800 y 300–760: columns Scheme (x 120–520) | principal menu (520–1240) | office account (1240–1800); red header (Hindi only, pale yellow: "योजना", "principal का menu", "office account"); 3 rows 140 tall. Bottom strip y 800–990.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | pop pill "Principal" ("मूलधन" beneath) |
| 0.89 | — | — | pop pill "ब्याज → HIARM" |
| 2.36 | — | — | draw divider + words "अलग-अलग post" |
| 3.76 | — | — | table card + header on |
| 5.44 | — | — | row 1 "POSA" (bold), band on row |
| 7.08 | — | — | type "CXFER" (Inter Bold 56) |
| 9.85 | — | — | hold |

## s255
Continues: s254
Section label: PART 11 · CORRECTIONS
In: cut · wide · rows PPF and SSA: CPDTM or CPWTM, REVRS where needed.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 2 "PPF"; band moves to row 2 |
| 1.68 | — | — | row 3 "SSA"; band spans rows 2–3 |
| 3.42 | — | — | type "CPDTM" in rows 2 and 3 |
| 6.04 | — | — | type "या CPWTM" in rows 2 and 3 |
| 8.92 | — | — | words "+ REVRS (ज़रूरत पर)" small line in rows 2, 3 |
| 9.42 | — | — | underline "ज़रूरत पर" |
| 11.79 | — | — | hold |

## s256
Continues: s255
Section label: PART 11 · CORRECTIONS
In: cut · wide · office account column; authorised PA checks first-transaction date with HACLI.
Layout: as s254; bottom strip: "Authorised PA" + `finacle-screen` scale 0.25 with menu "HACLI".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | table carried |
| 0.78 | — | — | type "SOLID+MXSBP", "SOLID+MXPPP", "SOLID+MXSSP" (stagger 0.4); band on column |
| 3.37 | — | — | strip on: "Authorised PA" (bold 48), "अधिकृत PA" beneath 0.5 s later |
| 4.87 | — | — | pop finacle-screen; type "HACLI" in its menu bar |
| 6.89 | — | — | words "खाते के पहले लेनदेन की तारीख" (44); highlight "पहले लेनदेन" at 7.67 |
| 10.69 | — | — | hold |

## s257
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · principal correction value date = 1 April right after the migration financial year; Supervisor verifies.
Layout: heading "Value date" (bold 64) + "मूल्य तिथि" y 160–260. Timeline card x 160–1760 y 360–660: two FY blocks (x 200–960 "migration वाला financial year", x 960–1720 "अगला financial year"), boundary tick x 960 with `round-postmark` (r 90) above it. Bottom chip y 760–920.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading "Principal सुधार की" (Hindi) on |
| 1.28 | — | — | words "Value date"; fade "मूल्य तिथि" 1.78 |
| 2.34 | — | — | draw timeline; block 1 label |
| 5.30 | — | — | block 2 label; draw boundary tick |
| 6.16 | — | — | stamp postmark "1 APRIL" |
| 7.70 | — | — | pop chip "Authorised Supervisor" ("अधिकृत पर्यवेक्षक" 0.5 s later) |
| 9.52 | — | — | words "verify करता है" + green tick |
| 11.07 | — | — | hold |

## s258
Continues: s257
Section label: PART 11 · CORRECTIONS
In: cut · wide · worked example: migration 10 May 2020 → value date 1 April 2021.
Layout: as s257; tag "उदाहरण" (red pill) top-right x 1500–1800 y 160–230; migration pin in block 1 at x 300.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried; pop tag "उदाहरण" |
| 0.80 | — | — | draw pin in block 1; words "Migration" |
| 1.92 | — | — | type "10 May 2020" (Inter Bold 52) under pin |
| 5.24 | — | — | draw ink arrow pin → boundary |
| 7.40 | — | — | swap postmark text "1 APRIL" → "1 APRIL 2021" |
| 8.26 | — | — | pulse postmark; highlight |
| 9.90 | — | — | hold |

## s259
Continues: s258
Section label: PART 11 · CORRECTIONS
In: cut · wide → sub-shot · interest to 31 March 2021 via HIARM; dormant PPF / defaulted SSA revived first.
Layout: shot `#timeline` = s258; chip under block 1 y 700–860. Shot `#revive` (from 8.21): two cards x 120–920 / 1000–1800, y 200–960; header "PPF" / "SSA" (bold 80) + Hindi; rows below added in s260–s261.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | shot #timeline |
| 0.30 | — | — | type "31 March 2021" left of boundary |
| 3.62 | — | — | pop chip "ब्याज का अंतर (31 March 2021 तक)" |
| 5.94 | — | — | words "→ HIARM, अलग से" |
| 8.21 | — | — | shot #revive: PPF card "बंद पड़ा PPF" |
| 10.29 | — | — | SSA card "default वाला SSA" |
| 12.43 | — | — | stamp green round mark "पहले चालू" across both headers |
| 14.69 | — | — | hold |

## s260
Continues: s259
Section label: PART 11 · CORRECTIONS
In: cut · wide · annual minimum and ₹50 default fee per default year.
Layout: #revive; rows per card at y 420, 580, 740, 880.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.66 | — | — | row 1 label "सालाना minimum" both cards |
| 1.98 | — | — | pop "₹500" (Inter Bold 72) in PPF |
| 4.32 | — | — | pop "₹250" in SSA |
| 6.92 | — | — | row 2 "Default fee" (bold 44) both; "चूक शुल्क" 0.5 s later |
| 8.10 | — | — | pop "₹50 / हर default साल" in both |
| 9.20 | — | — | highlight row 2 |
| 10.28 | — | — | hold |

## s261
Continues: s260
Section label: PART 11 · CORRECTIONS
In: cut · wide · plus arrears; revival windows.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.50 | — | — | row 3 "+ बकाया" both cards |
| 2.08 | — | — | row 4 PPF "Revival" (bold); "पुनः चालू" beneath |
| 2.94 | — | — | words "maturity अवधि के अंदर"; highlight |
| 5.92 | — | — | row 4 SSA "Revival" + "पुनः चालू" |
| 7.48 | — | — | words "खुलने से 15 साल के अंदर"; highlight "15 साल" |
| 9.26 | — | — | hold |

## s262
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · SBCO posts only the interest difference by HIARM and enters it in the Interest Adjustment Register.
Layout: SBCO stamp card x 120–460 y 400–640; arrow; `finacle-screen` scale 0.75 x 600–1275 y 330–750 (menu bar "HIARM"); arrow; `form-register` scale 0.8 x 1340–1790 y 400–700, label beneath y 760–900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | pop SBCO stamp card |
| 0.78 | — | — | words "सिर्फ ब्याज का अंतर" over the arrow; highlight "सिर्फ" |
| 2.44 | — | — | draw finacle-screen; type "HIARM" in menu |
| 5.72 | — | — | words field row "post" ✓ |
| 7.22 | — | — | draw arrow; pop form-register |
| 7.44 | — | — | "Interest Adjustment Register" (bold 44) under it |
| 7.94 | — | — | fade "ब्याज समायोजन रजिस्टर" |
| 10.70 | — | — | hold |

## s263
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · after the work: CEPT closes the relaxation; recalculation (rows 1–2 of 5).
Layout: heading "काम पूरा होने के बाद" y 180; five step rows x 120–1800, y 230, 380, 530, 680, 830 (each 135 tall, red number badge left, English term bold, Hindi line).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading on |
| 2.02 | — | — | row 1 "CEPT" (bold) |
| 2.52 | — | — | fade "वो खास ढील बंद" |
| 5.50 | — | — | words chip "फिर दोबारा गणना" right of row 1 |
| 7.52 | — | — | row 2 "CBS-CPC" |
| 8.42 | — | — | words "पिछले साल की 31 March की तारीख से" |
| 12.00 | — | — | type "HACINT" (Inter Bold 52, red); highlight |
| 15.70 | — | — | hold |

## s264
Continues: s263
Section label: PART 11 · CORRECTIONS
In: cut · wide · rows 3–4: report by HPR; SBCO checks new interest, HAINTRPT if needed.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 3 "Report"; band moves to row 3 |
| 0.74 | — | — | type "HPR" (bold 52); "से भेजी जाती है" |
| 3.20 | — | — | row 4 "SBCO"; band moves |
| 4.14 | — | — | words "नया ब्याज जाँचता है" |
| 6.58 | — | — | words "ज़रूरत पर" (grey) |
| 7.36 | — | — | type "HAINTRPT" (bold 52) |
| 10.34 | — | — | hold |

## s265
Continues: s264
Section label: PART 11 · CORRECTIONS
In: cut · wide · row 4 records the further correction; row 5: CPC runs HACINT from current FY 1 April.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.48 | — | — | words row 4 second line "→ आगे का सुधार दर्ज" |
| 2.90 | — | — | row 5 "CPC"; band moves to row 5 |
| 4.46 | — | — | words "चालू financial year की 1 April से" |
| 6.36 | — | — | highlight "1 April" |
| 7.94 | — | — | type "HACINT" (red bold); underline compare with row 2's "31 March" at 9.42 (row 2 "31 March" highlight too) |
| 12.30 | — | — | hold |

## s266
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · post-transaction work within the day or next 2 working days; account returns to its original office.
Layout: left card x 120–900 y 220–940: `round-postmark` (r 140) centre (510, 520) with "2" and "working days" beneath; text below. Right card x 1020–1800: two drawn office-building icons "HO" → "original office", `passbook` travelling arrow.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | left card on, "बाद के काम" (52) |
| 1.30 | — | — | words "posting वाले दिन" |
| 3.28 | — | — | stamp postmark "2"; words "या अगले 2 working days" |
| 3.78 | — | — | fade "कार्य दिवस" under "working days" |
| 5.74 | — | — | right card on; "जहाँ लागू हो" grey |
| 7.18 | — | — | draw both buildings + arrow, pop passbook |
| 8.28 | — | — | words "original office" (bold) "मूल office" beneath; "वापस" green tick 9.20 |
| 10.29 | — | — | hold |

## s267
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · time per stage, table block 1 (SO, HO, Division).
Layout: Table card x 260–1660 y 200–960; red header (Hindi pale yellow: "चरण" | "समय · working days"); 5 rows 140 tall from y 290. Value column right (x 1260–1660), Inter Bold 72.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | title "हर stage का समय" y 160; card + header on |
| 2.72 | — | — | row 1 "SO" (bold), "उप डाकघर" beneath |
| 3.60 | — | — | count "3" |
| 5.28 | — | — | row 2 "HO", "प्रधान डाकघर"; band moves |
| 5.98 | — | — | count "5" |
| 6.86 | — | — | row 3 "Division", "मंडल"; band moves |
| 7.70 | — | — | count "5" |
| 8.80 | — | — | words "(जाँच हो तो 15)" amber; highlight "15" at 9.76 |
| 10.52 | — | — | hold |

## s268
Continues: s267
Section label: PART 11 · CORRECTIONS
In: cut · wide → sub-shot · rows 4–5 (Region, Circle); block 2 starts (CPRC 7, joint final work 4).
Layout: shot `#block1` = s267; shot `#block2` (from 3.48) same card, same header, title "हर stage का समय (2)".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 4 "Region", "क्षेत्र" |
| 1.20 | — | — | row 5 "Circle", "परिमंडल" |
| 2.44 | — | — | count "5" in rows 4 and 5 (stagger 0.2) |
| 3.48 | — | — | shot #block2: row 1 "CPRC की मंज़ूरी" |
| 5.22 | — | — | count "7" |
| 6.52 | — | — | row 2 "CEPT / CPC / HO" (bold), "आख़िरी साझा काम" beneath |
| 8.50 | — | — | count "4" |
| 9.52 | — | — | hold |

## s269
Continues: s268
Section label: PART 11 · CORRECTIONS
In: cut · wide · whole case in 45 working days; HO keeps the Register of Back-Value Dated Transactions.
Layout: #block2; row 3 full-width band soft yellow; row 4 term spans two lines.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | block 2 carried |
| 0.64 | — | — | row 3 "पूरा case: request या complaint मिलने से" |
| 3.68 | — | — | count "45" (Inter Bold 96, red); highlight row 3 |
| 5.90 | — | — | row 4 label "HO" |
| 7.30 | — | — | words "Register of Back-Value Dated Transactions" (bold 40, two lines) |
| 7.80 | — | — | fade "पूर्व-मूल्य-तिथि लेनदेन रजिस्टर" |
| 12.26 | — | — | hold |

## s270
Continues: s269
Section label: PART 11 · CORRECTIONS
In: cut · wide · Head Postmaster checks the report fortnightly; at least 4 cases in the annual inspection.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried; band to row 4 |
| 0.72 | — | — | row 4 value "Head Postmaster" small bold, "प्रधान डाकपाल" 0.5 s later |
| 3.02 | — | — | value "हर 15 दिन" (bold 56) |
| 5.10 | — | — | row 5 "सालाना inspection" ("निरीक्षण" beneath); band moves |
| 6.64 | — | — | words "कम से कम" |
| 7.80 | — | — | count "4 cases" (Inter Bold 72); highlight |
| 10.20 | — | — | hold |

## s271
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · the pair of this part: interest by HIARM, principal by authorised transaction.
Component: `compare-cards` — drop the question; heading "इस part की जोड़ी" (Hindi) y 180; left card (red band) "Interest" / "ब्याज", fact "HIARM"; right card (yellow band) "Principal" / "मूलधन", fact "Authorised transaction / अधिकृत लेनदेन"; cards x 120–900 / 1020–1800, y 260–860; no VS disc (s272 draws the divider); no takeaway yet.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading on |
| 1.58 | — | — | left card band "Interest"; "ब्याज" 0.5 s later |
| 2.82 | — | — | words "का सुधार" |
| 3.60 | — | — | type "HIARM" (bold 80) |
| 6.22 | — | — | right card band "Principal"; "मूलधन" 0.5 s later |
| 7.88 | — | — | words "Authorised transaction"; fade "अधिकृत लेनदेन" 8.38 |
| 10.44 | — | — | hold |

## s272
Continues: s271
Section label: PART 11 · CORRECTIONS
In: cut · wide · keep the two apart.
Layout: as s271; vertical ink divider x 960 y 260–860; band y 900–980 "दोनों को अलग रखिए" (52).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.64 | — | — | draw divider (dur 0.4); words band "दोनों को अलग रखिए"; highlight "अलग" |
| 2.03 | — | — | hold to cut |

## s273
Continues: no
Section label: PART 12 · DECEASED CLAIMS
In: wipe (from right) · medium · some old orders still matter; SB Order 08/2015, agents' cash-handling limit.
Layout: heading "पुराने orders · अब भी ज़रूरी" y 170; order card centred (960, 580), x 260–1660, y 300–860.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading on |
| 3.40 | — | — | words subline "हर एक अलग बदलाव से जुड़ा" (grey 40) right of heading |
| 5.50 | — | — | card base + strip on |
| 6.84 | — | — | type "SB ORDER 08/2015" |
| 7.98 | — | — | stamp postmark "2015" |
| 8.90 | — | — | "Authorised agents" (bold 48) keyword; "अधिकृत एजेंट" 0.5 s later |
| 10.30 | — | — | words "की cash संभालने की सीमा" |
| 12.58 | — | — | hold |

## s274
Continues: s273
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · ₹20,000 on the depositor's behalf; later clarified to cover SAS and MPKBY agents.
Layout: amount in card's bottom-left row. From 2.70 card to left column (scale 0.55, x 120–890, y 320–628); right x 960–1800: "बाद का स्पष्टीकरण" y 280, two chips y 380–560 / 600–780, "दोनों agents पर लागू" y 860.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | pop "₹20,000" (Inter Bold 80); words "depositor की ओर से" at 0.90 |
| 2.70 | — | — | move card to left column; words "बाद का स्पष्टीकरण" |
| 4.84 | — | — | pop chip "SAS"; "मानकीकृत एजेंसी प्रणाली" 0.5 s later |
| 6.86 | — | — | pop chip "MPKBY"; "महिला प्रधान क्षेत्रीय बचत योजना" 0.5 s later |
| 8.26 | — | — | green ticks on both; words "दोनों agents पर लागू" |
| 10.98 | — | — | hold |

## s275
Continues: no
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · same ₹20,000, two rules: agent's cash-handling limit vs BO withdrawal without Account Office approval.
Layout: two cards x 120–900 / 1020–1800, y 200–780; each a perforated red stamp "₹20,000" top (y 230–400). Left label "SB Order 08/2015", right "SB Order 02/2021" (grey 34). Band y 830–970 reserved for s276.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | left card on |
| 0.64 | — | — | stamp "₹20,000" left |
| 1.18 | — | — | words "agent की cash-handling सीमा"; green tick 3.48 |
| 4.24 | — | — | words grey line "depositor के निवेश की सीमा" |
| 6.14 | — | — | strike (slate) + slate cross |
| 7.10 | — | — | right card on: "BO" (bold), "शाखा डाकघर" 0.5 s later |
| 7.82 | — | — | words "Account Office की मंज़ूरी के बिना" |
| 10.72 | — | — | hold |

## s276
Continues: s275
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide → sub-shot · same amount, different rule and order; then SB Order 36/2020.
Layout: shot `#pair` = s275 + band; shot `#order` (from 7.39) order card centred (960, 560).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | shot #pair; stamp "₹20,000" right; words "तक की निकासी" |
| 1.66 | — | — | words "अलग नियम" |
| 3.36 | — | — | band: words "रकम एक जैसी · नियम और order अलग" |
| 5.14 | — | — | highlight "नियम और order अलग" |
| 7.39 | — | — | shot #order: card base on |
| 8.73 | — | — | type "SB ORDER 36/2020" |
| 10.93 | — | — | stamp postmark "6 NOV 2020" |
| 13.31 | — | — | hold |

## s277
Continues: s276
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide → sub-shot · sanction limits for claims without nomination or legal evidence; table row 1.
Layout: shot `#order` (s276). Shot `#table` (from 7.30): title "SB Order 36/2020 · sanction सीमाएँ" y 180; table card x 120–1800 y 230–830: red header (Hindi: "अधिकारी" | "sanction सीमा"), 3 rows 170 tall, amount column x 1380–1800 (Inter Bold 80). Footer y 860–990.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | order card carried |
| 1.80 | — | — | words keyword "Sanction सीमाएँ" ("मंज़ूरी") |
| 4.28 | — | — | words "बिना nomination या legal evidence वाले claims" |
| 7.30 | — | — | shot #table: title, card, header |
| 9.74 | — | — | row 1 "Time Scale departmental SO" (bold 44) |
| 12.56 | — | — | words "+ LSG SO" |
| 16.22 | — | — | fade "Postmasters · पोस्टमास्टर" |
| 18.00 | — | — | hold |

## s278
Continues: s277
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · row 1 ₹50,000; row 2 HSG non-Gazetted SO/HO Postmasters ₹1 lakh.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | pop "₹50,000" row 1 |
| 0.68 | — | — | row 2 "HSG non-Gazetted SO / HO" (bold 44); band moves |
| 1.18 | — | — | fade "गैर-राजपत्रित SO / HO" |
| 4.86 | — | — | words "Postmasters, या बराबर के अधिकारी" |
| 7.92 | — | — | pop "₹1 lakh" |
| 9.20 | — | — | hold |

## s279
Continues: s278
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · row 3: specified Gazetted Group B and A HPMs and Divisional Heads.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 3 band; words "तय" |
| 1.00 | — | — | "Gazetted Group B / Group A Head Postmasters" (bold 40) |
| 1.50 | — | — | fade "राजपत्रित प्रधान डाकपाल" |
| 4.98 | — | — | words "+ Divisional Heads" ("मंडल प्रमुख" beneath at 5.48) |
| 5.94 | — | — | words "(GPO के बराबर समेत)" grey |
| 8.52 | — | — | hold |

## s280
Continues: s279
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · row 3 ₹5 lakh; power follows office status; bigger case goes up.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | pop "₹5 lakh" row 3 |
| 1.40 | — | — | footer: words "Power = office का status" |
| 3.10 | — | — | highlight "status" |
| 4.62 | — | — | footer second half: "बड़ा case → सक्षम अधिकारी" with ink arrow |
| 6.38 | — | — | pulse amount column |
| 9.85 | — | — | hold |

## s281
Continues: no
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · Rule 15(6) in brief: the conditions.
Layout: document card x 160–1760 y 170–960 (white, #ead9a8 border). "General Rule 15(6)" Georgia bold 64 y 250, "सामान्य नियम 15(6)" 44 beneath; source grey Inter 34 y 360: "Government Savings Promotion General Rules, 2018 · substituted by G.S.R. 488(E), 3 July 2023"; three condition rows y 430/540/650 (Hindi 48, numbered); result band y 760–920.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card on |
| 0.16 | — | — | type title; fade Hindi 0.5 s later |
| 3.06 | — | — | fade source line |
| 4.22 | — | — | row 1 "Nomination नहीं" |
| 5.72 | — | — | row 2 "death से 6 महीने में legal evidence नहीं" |
| 6.58 | — | — | highlight "6 महीने" |
| 9.20 | — | — | hold |

## s282
Continues: s281
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · amount not over ₹5 lakh → competent authority pays on Form 11, recording reasons.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.54 | — | — | row 3 "रकम ₹5 lakh से ज़्यादा नहीं"; highlight "₹5 lakh" |
| 3.58 | — | — | result band (green edge) on: "सक्षम अधिकारी" |
| 5.18 | — | — | words "कारण लिखकर" |
| 6.40 | — | — | "Form 11" (Inter Bold 72) |
| 7.66 | — | — | words "पर भुगतान"; green tick |
| 9.18 | push to 1.03 | — | hold |

## s283
Continues: no
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · three special forms with Form 11.
Layout: heading "साथ में तीन खास forms" y 180; three `consent-form-sheet` pieces (scale 0.8, 336×448) centred x 400 / 960 / 1520, y 250–700, header bands written "Form 13/14/15" (white bold); labels beneath y 740–900: English bold 48 + Hindi 40.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | from 1.03 cut to 1 | — | heading on |
| 2.50 | — | — | pop form 13 |
| 3.46 | — | — | "Affidavit"; "शपथ-पत्र" 0.5 s later |
| 4.74 | — | — | pop form 14 |
| 5.56 | — | — | "Disclaimer"; "अस्वीकरण पत्र" |
| 7.10 | — | — | pop form 15 |
| 7.92 | — | — | "Indemnity bond"; "क्षतिपूर्ति बंधपत्र" |
| 9.28 | — | — | hold |

## s284
Continues: s283
Section label: PART 12 · DECEASED CLAIMS
In: cut → sub-shots · rest of the ₹5 lakh documents; above ₹5 lakh, one of four (July 2023 amendment).
Layout: shot `#rest` (0.00): heading "₹5 lakh तक · बाकी documents"; grey chip "+ Forms 11, 13, 14, 15" y 250; three rows y 340–920 x 200–1720 (icon + text 52). Shot `#above` (3.74): heading "₹5 lakh से ऊपर: चार में से एक" y 180, grey line "साथ में: claim form, original खाता प्रमाण, मृत्यु प्रमाणपत्र, पहचान प्रमाण" (36) y 250; four rows y 320–860 (English bold 48 + Hindi 36); `round-postmark` x 1650 y 200.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | shot #rest: rows "Death certificate · मृत्यु प्रमाणपत्र", "original passbook / receipt / statement", "वारिस का पहचान प्रमाण" (stagger 0.3) |
| 3.74 | — | — | shot #above: heading, grey line; rows "Probate · प्रोबेट", "Letters of administration · प्रशासन पत्र", "Succession certificate (court) · उत्तराधिकार प्रमाणपत्र", "Legal heir certificate · विधिक वारिस प्रमाणपत्र" (stagger 0.3) |
| 7.10 | — | — | stamp postmark "JULY 2023 संशोधन" |
| 9.92 | — | — | hold |

## s285
Continues: s284
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · legal heir certificate from revenue authority not below Tahsildar; dispute → only court succession certificate.
Layout: #above; strip y 890–990 x 120–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried |
| 0.44 | — | — | band on row 4 |
| 3.86 | — | — | words row 4 note "revenue authority · Tahsildar से नीचे नहीं"; underline "Tahsildar" |
| 5.86 | — | — | strip: words "भुगतान से पहले dispute →" |
| 9.12 | — | — | band moves to row 3; rows 1, 2, 4 color supporting |
| 9.86 | — | — | strip: words "सिर्फ court का succession certificate"; green tick row 3 |
| 12.11 | — | — | hold |

## s286
Continues: no
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · SB Order 01/2023 for quick settlement; its steps on screen (rows 1–3).
Layout: order card centred (960, 560) to 8.48, then left column (scale 0.55, x 120–890, y 360–668). Right list card x 940–1800 y 190–970: five rows 150 tall, red number badges, Hindi 40 (two lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card base on |
| 1.44 | — | — | type "SB ORDER 01/2023" |
| 2.92 | — | — | stamp postmark "9 JAN 2023" |
| 5.66 | — | — | keyword "claim का जल्दी निपटान" |
| 8.48 | — | — | move card to left column; list card on |
| 9.08 | — | — | rows 1–3 (stagger 0.5): "KYC copies, originals से मिलाएँ" · "KYC copies पर signatures हों तो गवाहों की हाज़िरी नहीं" · "पहली visit पर payment details और acquittance" |
| 11.32 | — | — | hold |

## s287
Continues: s286
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · two to remember: sanction only in Form 11 office-use part; no routine PRI(P)/SDI(P) verification.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | carried; rows 1–3 |
| 1.48 | — | — | row 4 "Sanction: Form 11 के office-use हिस्से में ही"; band on row 4 |
| 6.12 | — | — | words "अलग memo नहीं"; strike (slate) "memo" |
| 7.30 | — | — | row 5 "Routine PRI(P) / SDI(P) verification नहीं"; band moves |
| 9.34 | — | — | fade under codes "डाक निरीक्षक / उपमंडल निरीक्षक" (34) |
| 13.22 | — | — | slate cross on "routine verification" |
| 14.50 | — | — | hold |

## s288
Continues: no
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · settlement times: nomination 1 working day, others 7; out-of-power case to sanctioning authority same day.
Layout: two perforated red stamps x 160–900 / 1020–1760, y 190–560 (value Inter Bold 120 white, label above); strip 1 y 600–760; strip 2 y 790–950 (for s289).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading "Settlement" (bold 56) y 160, "निपटान" beneath 0.5 s |
| 1.24 | — | — | left stamp label "nomination हो" |
| 2.52 | — | — | count "1" + "working day" |
| 3.66 | — | — | right stamp label "बाकी" |
| 4.92 | — | — | count "7" + "working days" |
| 6.06 | — | — | strip 1: words "Power से बाहर का case →" |
| 7.94 | — | — | words "उसी दिन sanction करने वाले अधिकारी को"; highlight "उसी दिन" |
| 10.88 | — | — | hold |

## s289
Continues: s288
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide → sub-shot · Divisional Office 7 working days; then the trap.
Layout: shot `#times` = s288. Shot `#trap` (from 5.08): `exam-trap` component.
Component: `exam-trap` — banner y 160–360, kicker "परीक्षा का जाल" only, trap line Hindi; two cards y 420–900: left (yellow border) "बिना nomination · बिना legal evidence" with stamp "6 महीने"; right "Nomination या legal evidence वाला claim" with a green tick in place of its stamp (no number); drop the remember bar.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | strip 2: "Divisional Office" (bold), "मंडल कार्यालय" 0.5 s |
| 1.98 | — | — | words "मिलने से 7 working days"; highlight "7" |
| 5.08 | — | — | shot #trap: banner on |
| 5.94 | — | — | words trap line "6 महीने वाली शर्त सिर्फ आसान रास्ते पर" |
| 8.24 | — | — | left card on; stamp "6 महीने" at 9.66 |
| 12.42 | — | — | hold |

## s290
Continues: s289
Section label: PART 12 · DECEASED CLAIMS
In: cut · wide · with nomination or legal evidence, no 6-month wait.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | trap carried; underline left card "आसान रास्ता" at 0.66 |
| 1.90 | — | — | right card on: "Nomination या legal evidence वाला claim" |
| 4.72 | — | — | words "6 महीने का इंतज़ार" |
| 6.50 | — | — | words "नहीं" + green tick |
| 7.31 | — | — | hold to cut (trap hold; the recap's fade adds the extra second) |

## s291
Continues: no
Section label: RECAP · PARTS 11–12
In: fade · wide · recap Part 11 (envelope 1).
Component: `recap-card` — title "Part 11 · सुधार", seal "5"; five rows (English term bold 48 + Hindi 34, pill right): HIARM · "सिर्फ ब्याज"; Principal / मूलधन · "authorised transaction"; Director CPRC / निदेशक · "ढील"; Administrative transfer / प्रशासनिक स्थानांतरण · "fee नहीं"; Pre-migration case · "45 working days". Envelope x 160–1760 y 160–980, rows 130 tall.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | envelope + flap + title on |
| 6.26 | — | — | row 1 HIARM; pill at 8.24; tick 9.06 |
| 9.68 | — | — | row 2 Principal; pill 10.52; tick 11.92 |
| 12.50 | — | — | row 3 pill "ढील"; term "Director CPRC" 13.34; tick 15.20 |
| 15.78 | — | — | hold |

## s292
Continues: s291
Section label: RECAP · PARTS 11–12
In: cut · wide → sub-shot · rows 4–5; then envelope 2 (Part 12) with sanction limits.
Layout: shot `#env1` = s291. Shot `#env2` (from 7.04): same envelope, title "Part 12 · Deceased claims", seal "4"; rows 130 tall.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 4 Administrative transfer; pill "fee नहीं" 1.88; tick 2.12 |
| 2.98 | — | — | row 5; pill "45 working days" 3.74; tick 5.12 |
| 7.04 | — | — | shot #env2: row 1 "Sanction limits" / "मंज़ूरी सीमाएँ" |
| 8.40 | — | — | pill "₹50,000" |
| 9.78 | — | — | pill "₹1 lakh" |
| 11.48 | — | — | pill "₹5 lakh"; tick 11.82 |
| 12.56 | — | — | hold |

## s293
Continues: s292
Section label: RECAP · PARTS 11–12
In: cut · wide · forms, dispute rule, settlement times.
Layout: #env2 rows 2–4.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 2 "Forms" / "फ़ॉर्म" |
| 1.02 | — | — | pill "11 · 13 · 14 · 15" builds on words (1.02, 1.70, 2.78, 3.84); tick 3.84 |
| 4.20 | — | — | row 3 "Dispute" / "विवाद" |
| 6.72 | — | — | pill "court का succession certificate"; tick 7.32 |
| 8.12 | — | — | row 4 "Settlement" / "निपटान" |
| 11.14 | — | — | pill "nomination: 1 working day" |
| 13.36 | — | — | pill adds "बाकी: 7"; tick |
| 14.24 | — | — | hold |
## s294
Continues: no
Section label: PART 13 · ACCOUNTING AT CPRC
In: wipe (from right) · wide · "first, three words": three term cards, two fill now.
Layout: title "पहले तीन शब्द" Hindi 60 red at (960, 200). Three term cards y 260–960: #c1 x 110–640, #c2 x 695–1225, #c3 x 1280–1810, each a dashed cream outline at first, red number badge 1/2/3 (r 34) at card top-left +60. Inside: icon zone y 330–560, English term Inter Bold 84 at y 660, Hindi meaning 46 at y 770.
Pieces: `passbook` (scale 0.7) in #c1; `rupee-stack` (scale 0.8) in #c2.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | title typed; three dashed cards + badges shown |
| 0.34 | | — | pulse badges (stagger 0.15) on "तीन" |
| 1.42 | | — | #c1 color to #ffffff; passbook pop; "Account SOL" pop |
| 3.62 | | — | "वो office जहाँ खाता है" words |
| 6.18 | | — | highlight "खाता" |
| 7.52 | | — | #c2 color white; rupee-stack pop; "Transaction SOL" pop |
| 10.64 | | — | "वो office जहाँ लेनदेन हुआ" words |
| 12.80 | | — | highlight "लेनदेन" |

## s295
Continues: s294
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · DTR fills card 3; then SB Order 12/2025's order card.
Layout: shot #terms = s294. #c3: `registered-list-sheet` (scale 0.55) with "DTR" white in its band; "DTR" Inter Bold 84 y 660; "Daily Transaction Report" Inter Bold 44 y 735; Hindi "दैनिक लेनदेन रिपोर्ट" 44 y 810.
Shot #order (the standard order layout, reused below): `sb-order-card` translate(260 280) (x 260–1660, y 280–840); number Inter Bold 96 at (320, 500); postmark date at (1440, 510), two lines Inter Bold 44 red; keyword line Hindi 52 at (330, 650); label row 44 at (330, 790).
shots: [[0,'#terms'],[5.68,'#order']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #c3 color white; sheet pop; "DTR" pop |
| 1.82 | | — | "Daily Transaction Report" type (cps 26) |
| 3.70 | | — | Hindi fade |
| 5.68 | | — | #order shown (blank card); "SB ORDER 12/2025" type (cps 18) |
| 7.12 | | — | postmark "15 SEP / 2025" stamp |
| 8.84 | | — | pulse number |

## s296
Continues: s295
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · what the order did: a new accounting method from 15 May 2025; counter transactions go to the transaction SOL.
Layout: standard order layout (s295). Keyword line "accounting का नया तरीका". Label row "लागू: 15 May 2025 से" (amber #8a5d00 bold). Sand strip x 260–1660, y 870–990, radius 14: "Counter के लेनदेन → Transaction SOL पर दर्ज" 50 px, "Transaction SOL" Inter Bold.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried order card |
| 0.42 | | — | keyword words |
| 3.00 | | — | label row "15 May 2025 से" stamp; highlight it |
| 5.16 | push 1.00→1.03 by 9.9 | — | strip fade; "Counter के लेनदेन" words |
| 6.60 | | — | "→ Transaction SOL" reveal (from left) |
| 8.72 | | — | "पर दर्ज" fade; underline "Transaction SOL" |
Camera ends at 1.03; s297 starts fresh at zoom 1.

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

## s302
Continues: s301
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · point 2: cash certificates' accrued interest not accounted in Finacle; KVP/NSC payment with interest at the paying SOL.
Layout: as s301; #r2 A: "Cash certificates" (Inter Bold) · "accrual ब्याज की accounting" · "→ Finacle में नहीं"; B: "KVP" · "NSC" (Inter Bold) · "का भुगतान, ब्याज समेत" · "→ भुगतान करने वाले SOL पर दर्ज".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #r2 color white; "Cash certificates" pop |
| 1.73 | | — | "accrual ब्याज की accounting" words |
| 4.01 | | — | "→ Finacle में नहीं" words |
| 5.78 | | — | "KVP" pop; 7.21 "NSC" pop |
| 8.15 | | — | "का भुगतान, ब्याज समेत" words |
| 10.63 | | — | "→ भुगतान करने वाले SOL पर दर्ज" words |
| 12.67 | | — | highlight "भुगतान करने वाले SOL" |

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

## s306
Continues: s305
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · corrections by Support Desk ticket; SBCO matches HO Daily Cash Book CBS figures.
Layout: #po. Card 4: `complaint-form-sheet` (scale 0.3) + "सुधार चाहिए तो" Hindi 44 / "Support Desk" / "ticket" Inter Bold 44. SBCO strip: "SBCO" Inter Bold 96 red at (180, 880); line 1 "HO Daily Cash Book के CBS figures" 48 at (520, 820); line 2 "⇄ HO के लेनदेन से मिलाना" 48 at (520, 910).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | arrow 3→4; card 4 fade; "सुधार चाहिए तो" words |
| 1.72 | | — | form sheet pop; "Support Desk ticket" type |
| 3.12 | | — | SBCO strip fade |
| 3.98 | | — | "SBCO" stamp |
| 5.20 | | — | line 1 words (to 7.90) |

## s307
Continues: s306
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · SBCO line ends; then SB Order 16/2025's order card.
Layout: #po as s306; shot #order = standard order layout (s295).
shots: [[0,'#po'],[5.16,'#order']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | line 2 "⇄ HO के लेनदेन से मिलाना" words (to 2.68) |
| 2.10 | | — | highlight "मिलाना" |
| 5.16 | | — | #order (blank card); "SB ORDER 16/2025" type (cps 18) |
| 8.36 | | — | postmark "2 DEC / 2025" stamp |
| 10.02 | | — | pulse number |
(The "अब 2025 का" lead-in plays over the held SBCO screen.)

## s308
Continues: s307
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · all POSB TDS centrally at CPRC from 1 Dec 2025; then the exact text of the four sections.
Layout: #order: keyword line "POSB का सारा TDS → centrally CPRC में"; label row "लागू: 1 December 2025 से" (amber bold).
Shot #doc: document card group #doc x 160–1760, y 300–640 (white, #ead9a8 border): Georgia 46 "TDS under Sections 194A, 194H, 194EE and 194N" (y 390) / "accounted at CPRC from 1 December 2025" (y 450); source Inter 34 grey "SB Order 16/2025" (y 520); Hindi 38 "सार (gist): 1 December 2025 से, इन चार sections का POSB TDS CPRC में दर्ज" (y 590).
shots: [[0,'#order'],[10.42,'#doc']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried card |
| 0.72 | | — | "POSB का सारा TDS," words |
| 4.18 | | — | "→ centrally CPRC में" words; 4.92 highlight "CPRC" |
| 8.12 | | — | label row stamp |
| 10.42 | | — | #doc card; Georgia line 1 reveal (from left, 0.8) |
| 11.82 | | — | line 2 reveal |
| 12.70 | | — | source fade; 13.20 gist fade |

## s309
Continues: s308
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · highlight the section numbers; counter and agent-commission TDS reverse out of local accounting.
Layout: #doc moves up by [0, −150] (to y 150–490). Shift diagram y 510–820: left white box x 120–760: header "local accounting" Inter Bold 48 (y 570); "Counter का TDS" 44 (y 660); "Agent commission का TDS" 44 (y 740). Red arrow x 790–1110 at y 665, label above "अपने-आप reverse" Hindi 44. Right box x 1130–1800 (s310). Bottom surface strip y 840–1000 (s310).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried document card |
| 0.34 | | — | highlight "194A, 194H, 194EE and 194N" (words) |
| 1.98 | | — | #doc move [0,−150] (soft); left box fade |
| 2.52 | | — | "Counter का TDS" words |
| 4.96 | | — | "Agent commission का TDS" words |
| 6.78 | | — | header "local accounting" fade |
| 8.52 | | — | arrow draw (0.9) |
| 9.40 | | — | "अपने-आप reverse" words |

## s310
Continues: s309
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · at CPRC they are recorded through RSAO-POSB IT TDS; only the place of accounting changes.
Layout: as s309. Right box (white, red border): "CPRC" Inter Bold 72 red (y 600); "RSAO-POSB IT TDS" Inter Bold 48 (y 690); "से दर्ज" Hindi 44 (y 760). Strip line 1 "सिर्फ accounting की जगह बदली" 46 (y 895); line 2 "न नया tax कटता" · "न depositor का tax हक़ बदलता" 46 (y 965).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried |
| 0.36 | | — | right box fade; "CPRC" pop |
| 2.18 | | — | "RSAO-POSB IT TDS" type |
| 5.86 | | — | "से दर्ज" fade |
| 7.08 | | — | strip fade; line 1 words |
| 8.92 | | — | highlight "जगह" |
| 9.66 | | — | "न नया tax कटता" words |

## s311
Continues: s310
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · last "no"; then the return table header: who files the return.
Layout: shot #shift = s310. Shot #table: white card x 120–1800, y 160–990; red header y 160–280, Hindi bold white 44: "कहाँ दर्ज TDS" (x 150), "अवधि" (x 1060), "return कौन भरे" (x 1480). Rows 5 × 140 (y 290–990): col 1 x 150–1040 English Inter Bold 44 (+55) + Hindi 36 (+105); col 2 x 1060–1460 Inter 44, two lines; col 3 x 1480–1780 Inter Bold 56. Speaking row gets the #fde9a6 band.
shots: [[0,'#shift'],[4.01,'#table']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | "न depositor का tax हक़ बदलता" words (to 3.14) |
| 4.01 | | — | #table: header band reveal (from left); "return कौन भरे" fade |
| 5.21 | | — | "कहाँ दर्ज TDS", "अवधि" fade |
| 8.01 | | — | highlight "कहाँ दर्ज TDS" |
| 9.23 | | — | highlight "अवधि" |

## s312
Continues: s311
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · row 1: POSB TDS recorded up to 14 May 2025.
Layout: #table. Row 1: col 2 "14 May 2025 तक"; col 1 "POSB TDS · 194A, 194EE, 194N" / "दर्ज POSB TDS"; col 3 (s313).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried header |
| 0.96 | | — | row 1 strip reveal + band; "14 May 2025 तक" type |
| 3.52 | | — | col 1 English fade |
| 4.02 | | — | col 1 Hindi fade |

## s313
Continues: s312
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · row 1 → DDO; row 2 counter TDS → DDO; row 3 date.
Layout: #table. Row 1 col 3: "संबंधित" Hindi 36 above "DDO". Row 2: "15 May –" / "30 Nov 2025"; "Counter TDS · 194A, 194EE" / "counter वाला TDS"; "DDO". Row 3: "1 Apr –" / "30 Nov 2025".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried row 1 |
| 0.64 | | — | row 1 "संबंधित DDO" pop |
| 1.74 | | — | row 2 reveal; band moves; date type |
| 5.68 | | — | col 1 English fade; Hindi 6.18 |
| 7.32 | | — | "DDO" pop |
| 8.16 | | — | row 3 reveal; band moves; date type |

## s314
Continues: s313
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · row 3 agent commission → DDO; row 4 central TDS → CPRC.
Layout: #table. Row 3: "Agent commission TDS · 194H" / "agent commission का TDS"; "DDO". Row 4: "15 May –" / "30 Nov 2025"; "194N · periodic interest 194A" / "centrally दर्ज TDS"; "CPRC".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 3 col 1 English fade; Hindi 0.50 |
| 2.66 | | — | "DDO" pop |
| 3.66 | | — | row 4 reveal; band moves; date type |
| 5.96 | | — | col 1 Hindi "centrally दर्ज TDS" fade |
| 9.40 | | — | col 1 English fade |
| 10.92 | | — | "CPRC" pop |

## s315
Continues: s314
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · row 5: everything after, all specified POSB TDS.
Layout: #table. Row 5: "1 Dec 2025 से"; "All specified POSB TDS" / "सारा तय POSB TDS".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried rows 1–4 |
| 0.78 | | — | row 5 reveal; band moves; "1 Dec 2025 से" type |
| 2.04 | | — | col 1 English pop; Hindi 2.54 |

## s316
Continues: s315
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · row 5 → CPRC; then what the DDO files from.
Layout: shot #table = s315. Shot #ddo: title "DDO का return" (DDO Inter Bold) 60 red at (960, 200). Row A white card x 120–1800, y 260–520: three sand chips Inter Bold 56: "DTR" (x 160–620), "Cash Book" (660–1160), "Cash Account" (1200–1760) at y 330–420; Hindi 44 "में दिखी रकम के हिसाब से" at y 480; green tick at x 1720. Row B y 560–760 and row C y 800–990 (s317).
shots: [[0,'#table'],[3.24,'#ddo']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 5 "CPRC" stamp; amber outline draws round row 5 |
| 3.24 | | — | #ddo: title typed; row A card; "DTR" chip pop |
| 4.94 | | — | "Cash Book" pop |
| 6.04 | | — | "Cash Account" pop |
| 7.02 | | — | Hindi line words |

## s317
Continues: s316
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · not from Finacle's TDS report alone; no manual posting in APT or CSI-SAP.
Layout: #ddo. Row B card: `finacle-screen` (scale 0.32) at x 160–450 with "TDS report" Inter Bold 44 in its menu bar; "सिर्फ Finacle की TDS report से" 48 at x 520. Row C card: "APT / CSI-SAP में" (terms Inter Bold) "POSB लेनदेन हाथ से post" 48; slate cross + "नहीं" Inter Bold 52 slate at right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row A green tick draw |
| 2.06 | | — | row B fade; finacle-screen pop; text words |
| 4.88 | | — | strike row B text (slate); slate cross draw |
| 5.70 | | — | row C fade; 6.04 "APT" pop; 8.02 "/ CSI-SAP में" pop |
| 8.78 | | — | "POSB लेनदेन हाथ से post" words |
| 12.24 | | — | slate cross draw; "नहीं" pop |

## s318
Continues: no
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · if the DDO already filed CPRC's TDS, a correction; vendor/PLI-agent TDS follow their own instructions.
Layout: two white row cards x 120–1800: #a y 200–560, #b y 620–980. #a: left x 180–1000 "DDO" Inter Bold 56 + "ने CPRC वाले TDS का" / "return भर दिया हो" Hindi 48; red arrow x 1030–1180; right soft-yellow chip x 1200–1760 (#fde9a6, amber text) "correction return" Inter Bold 48 / "भरना होगा" 48. #b: left "Vendor payments · PLI agents" Inter Bold 56 / "वाला TDS" 44; arrow; sand chip "अपने निर्देशों से चलता है" 48 (s319).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #a card + "DDO" pop |
| 1.10 | | — | "ने CPRC वाले TDS का" words; 3.26 "return भर दिया हो" |
| 4.52 | | — | arrow draw |
| 5.20 | | — | chip fade; "correction return" type; 5.74 "भरना होगा" |
| 7.12 | | — | #b fade; "Vendor payments" pop |
| 8.86 | | — | "· PLI agents" pop |
| 10.54 | | — | "वाला TDS" fade |

## s319
Continues: s318
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · own instructions; then Form 16A: CPRC makes it, emails the HPO.
Layout: shot #rules = s318. Shot #f16: title "CPRC के भरे returns में" Hindi 52 red (960, 200). Three white stop cards y 300–880: #st1 x 120–600 (`system-screen-icon` scale 0.8; white sheet chip "Form 16A" Inter Bold 52; "CPRC" Inter Bold 64; "बनाता है" 44), #st2 x 720–1200 (ink building; "HPO" Inter Bold 64; "प्रधान डाकघर" 40; "email पाता है" 44), #st3 x 1320–1800 (s320). Red arrows x 610–710 and 1210–1310 at y 590; small ink envelope on arrow 1.
shots: [[0,'#rules'],[3.05,'#f16']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #b arrow draw; 1.10 chip fade + words |
| 3.05 | | — | #f16: title fade; #st1 + screen icon pop |
| 5.68 | | — | "Form 16A" chip pop |
| 6.78 | | — | "CPRC" pop; 7.72 "बनाता है" fade |
| 8.49 | | — | arrow 1 draw |
| 9.14 | | — | #st2 fade; building draw; "HPO" pop; 9.64 Hindi |
| 10.28 | | — | envelope pop; "email पाता है" words |

## s320
Continues: s319
Section label: PART 13 · ACCOUNTING AT CPRC
In: cut · wide · HPO passes it to the deductee.
Layout: #f16. #st3: `person-icons` #adult (scale 0.9); "deductee" Inter Bold 56; Hindi 40 "जिसका TDS कटा"; green tick.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | arrow 2 draw (0.6) |
| 0.43 | | — | #st3 fade; person icon pop |
| 1.01 | | — | "deductee" pop; Hindi 1.51 |
| 2.55 | | — | green tick draw |

## s321
Continues: no
Section label: PART 14 · FORMS AND TERMS
In: wipe (from right) · wide · SB Order 11/2025 of 10 Sep 2025: a term used in POSB forms, stationery and software.
Layout: standard order layout (s295): number "SB ORDER 11/2025"; postmark "10 SEP / 2025"; keyword line "POSB के forms, stationery और software में term" Hindi 50.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | order card shown (blank) |
| 0.70 | | — | "SB ORDER 11/2025" type (cps 9, ends ~2.5) |
| 3.38 | | — | postmark stamp |
| 6.36 | | — | keyword words (gap 0.35) |
| 8.32 | | — | highlight "forms, stationery और software" |
| 10.66 | | — | underline "term" |

## s322
Continues: no
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · the term; only a category name, same conditions.
Layout: key-term perforated red stamp x 120–1800, y 160–560: pale-yellow pill "SB Order 11/2025" Inter 34 top-left; "Persons with mental illness" (y 320) / "or intellectual disability" (y 410) Inter Bold 80 white; Hindi pale yellow 50 "मानसिक रोग या बौद्धिक दिव्यांगता वाले व्यक्ति" (y 500). Three panels y 610–990 (dashed until used): #p1 x 120–660, #p2 x 690–1230, #p3 x 1260–1800; Hindi 46, two lines each.
#p1 "सिर्फ category" / "का नाम"; #p2 "खाता खोलने, चलाने की" / "शर्तें: वही"; #p3 (s323).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | stamp + pill shown; line 1 words (gap 0.2) |
| 1.92 | | — | line 2 words |
| 3.70 | | — | Hindi fade |
| 4.50 | | — | #p1 color white; words; 5.66 highlight "category" |
| 7.04 | | — | #p2 color white; words |
| 9.84 | | — | green tick draw by "वही" |

## s323
Continues: s322
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · no new right without a guardian; then SB Order 13/2025.
Layout: shot #term = s322, #p3: "guardian के बिना चलाने का" / "नया हक़: नहीं". Shot #order = standard layout: "SB ORDER 13/2025", postmark "26 SEP / 2025".
shots: [[0,'#term'],[6.91,'#order']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #p3 color white; line 1 words |
| 2.78 | | — | "नया हक़:" words |
| 4.14 | | — | "नहीं" pop; strike "नया हक़" (slate); slate cross |
| 6.91 | | — | #order (blank card); number type |
| 8.93 | | — | postmark stamp |
| 11.07 | | — | pulse number |

## s324
Continues: s323
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · APY's revised registration form from 1 Oct 2025; Protean's CRA system.
Layout: #order: keyword "APY · revised Subscriber Registration Form" Inter Bold 46 (y 640), Hindi 40 "अटल पेंशन योजना का नया पंजीकरण form" (y 700); label row "लागू: 1 October 2025 से".
Shot #form: `consent-form-sheet` scale 1.3 at x 160–706, y 220–948, header band "APY" Inter Bold 56 white; right cards x 800–1800: #k1 y 220–560 ("Protean · CRA system" Inter Bold 56; Hindi 46 "सिर्फ revised form वाला" / "file format लेता है"), #k2 y 610–950 (s325).
shots: [[0,'#order'],[8.30,'#form']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | keyword English words (gap 0.3) |
| 3.82 | | — | Hindi keyword fade |
| 5.60 | | — | label row stamp |
| 8.30 | | — | #form: sheet pop; header text fade; #k1 fade; "Protean" pop |
| 9.42 | | — | "· CRA system" fade |

## s325
Continues: s324
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · CRA takes only the revised file format; FATCA and CRS declaration now required.
Layout: #form. #k2: "नए form में" Hindi 46 (y 680); "FATCA · CRS declaration" Inter Bold 56 (y 780); "ज़रूरी" amber Inter Bold 52 (y 870). On the sheet, field line 5 gets the #fde9a6 band.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #k1 Hindi line 1 words |
| 2.40 | | — | line 2 words |
| 3.96 | | — | #k2 fade; "नए form में" words |
| 5.44 | | — | "FATCA" pop; 6.22 "· CRS declaration" pop |
| 7.28 | | — | "ज़रूरी" stamp; field 5 highlight |

## s326
Continues: no
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · FATCA/CRS = foreign tax status; four cases.
Layout: red stamp x 120–1800, y 160–400: "FATCA · CRS" Inter Bold 100 white (y 290); Hindi pale yellow 48 "विदेशी tax status की declaration" (y 365). 2×2 white chips (x 120–940 / 980–1800; y 440–610 / 630–800), Hindi 50 ("US person" Inter Bold 56): "US person", "विदेश में जन्म", "विदेश की नागरिकता", "विदेश में tax residence". Bottom strip y 830–990 (s327).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | stamp + "FATCA · CRS" shown (named in s325) |
| 0.70 | | — | Hindi words |
| 2.22 | | — | chip 1 pop |
| 4.22 | | — | chip 2 pop |
| 5.48 | | — | chip 3 pop |
| 7.48 | | — | chip 4 pop |

## s327
Continues: s326
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · "Yes" → no APY enrolment through POSA; then General Rule 4.
Layout: shot #fatca = s326 + surface strip y 830–990: "FATCA / CRS: Yes" Inter Bold 52 (x 160); arrow; "POSA channel से APY enrolment" 48; slate cross + "नहीं".
Shot #rule4: red stamp x 120–700, y 180–940: "GENERAL RULE" Inter Bold 48 white (y 300), "सामान्य नियम" 40 pale yellow (y 360), "4" Inter Bold 320 white (y 720). White card x 760–1800, y 180–940: row 1 "POSB खाता खोलने की इजाज़त" (y 320) / "India के resident citizens को" (y 410), Hindi 50; row 2 (s328) y 680/780.
shots: [[0,'#fatca'],[7.89,'#rule4']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | strip fade |
| 2.36 | | — | "FATCA / CRS: Yes" pop |
| 3.34 | | — | arrow draw; 3.72 enrolment words |
| 6.89 | | — | slate cross draw; "नहीं" pop |
| 7.89 | | — | #rule4: "GENERAL RULE" type; Hindi 8.40 |
| 8.50 | | — | "4" stamp |
| 9.22 | | — | row 1 line 1 words |

## s328
Continues: s327
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · resident citizens; staff use only the set revised form; then "what does Aadhaar prove?"
Layout: shot #rule4 row 2: "staff: तय revised form ही" (y 680) + green tick; "कोई आम form नहीं" (y 780). Shot #aad: doc card x 160–1760, y 160–760 (white, #ead9a8): heading "Aadhaar क्या साबित करता है?" Hindi 52 red (220, 240); rest filled in s329–s331.
shots: [[0,'#rule4'],[9.49,'#aad']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | "India के resident citizens को" words |
| 2.06 | | — | green tick draw |
| 3.30 | | — | row 2 line 1 words; 5.82 tick draw |
| 7.16 | | — | "कोई आम form नहीं" words |
| 8.12 | | — | strike "आम form" (slate) |
| 9.49 | | — | #aad: card shown; heading words |

## s329
Continues: s328
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · Directorate clarification of 21 Oct 2025: Aadhaar proves identity.
Layout: #aad: source Inter 34 grey "Directorate clarification · 21 October 2025" (220, 300); `round-postmark` (scale 0.8) at (1620, 270) "21 OCT / 2025"; "सार (gist)" grey 34 at (1060, 350). Rows y 420/540/660: Georgia 56 at x 220; Hindi 44 at x 1060; mark at x 1680. Row 1: "identity: yes" / "पहचान: हाँ" + green tick; grey Hindi 34 sub-line (220, 468) "authentication या offline verification से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried heading |
| 0.82 | | — | source fade |
| 1.88 | | — | postmark stamp |
| 4.88 | | — | "सार (gist)" fade |
| 5.98 | | — | row 1 Georgia reveal (from left) |
| 7.16 | | — | sub-line words |
| 11.32 | | — | "पहचान: हाँ" fade; 12.10 green tick draw |

## s330
Continues: s329
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · not proof of citizenship or domicile; not conclusive proof of date of birth.
Layout: #aad rows 2–3: "citizenship or domicile: no" / "नागरिकता या domicile: नहीं"; "conclusive date of birth: no" / "पक्की जन्म तिथि: नहीं"; slate crosses at x 1680.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried row 1 |
| 1.24 | | — | row 2 Georgia reveal |
| 2.54 | | — | row 2 Hindi words |
| 4.90 | | — | slate cross draw |
| 5.78 | | — | row 3 Georgia reveal |
| 6.88 | | — | row 3 Hindi words |
| 8.66 | | — | slate cross draw |

## s331
Continues: s330
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · even an e-KYC date of birth doesn't count; take the scheme's own proof (SSA: girl's birth certificate).
Layout: #aad + sand panel x 160–1760, y 800–1000, split at x 960, Hindi 44: left "e-KYC में जन्म तिथि आ जाए," (y 870) / "तब भी नहीं" (y 945); right "जहाँ ज़रूरी: scheme का अपना proof" (y 870) / "SSA: बालिका का birth certificate" (y 945, "SSA" Inter Bold).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | panel fade; left line 1 words; underline row 3 Hindi |
| 2.64 | | — | "तब भी नहीं" words |
| 3.56 | | — | right line 1 words |
| 8.98 | | — | "SSA" pop |
| 10.16 | | — | "बालिका का birth certificate" words |
| 11.40 | | — | highlight "birth certificate" |

## s332
Continues: no
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · depositors' order on the account opening form must stay; swapping first and second.
Layout: white form card x 400–1520, y 170–760; red header y 170–290: "Account opening form" Inter Bold 52 white (y 230) / "खाता खोलने का form" pale yellow 38 (y 275). Rows #d1 y 330–520, #d2 y 550–740: red badge "1"/"2" (x 470); labels Hindi 50 "पहला depositor" / "दूसरा depositor" (x 560). Movable tiles #who1 / #who2 at x 1180–1460: `person-icons` #adult (scale 0.45) + "A" / "B" Inter Bold 56. Bottom chip y 800–990 (s333).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | form card + badges + labels shown |
| 1.08 | | — | #who1, #who2 pop (stagger 0.3) |
| 1.64 | | — | header English type; Hindi 2.20 |
| 4.10 | | — | pulse badges; highlight "पहला", "दूसरा" |
| 5.56 | | — | #who1 move [0,220], #who2 move [0,−220] (soft, land ~8.4) |
| 8.46 | | — | slate cross draw at (1600, 450) |

## s333
Continues: s332
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · interest may be reported on the wrong PAN; then a minor turning major.
Layout: shot #order = s332 + chip x 400–1520, y 800–990 (white, slate border): drawn PAN card (sand, ink lines, "PAN" Inter Bold 44) + "ब्याज गलत PAN पर report" Hindi 48; slate cross. Shot #minor: title "minor बालिग हो जाए तो" Hindi 56 red ("minor" Inter Bold) at (960, 200). Four white step cards x 120–1800, y 260–380, 400–520, 540–660, 680–800; red badges 1–4 at x 180; text 48 at x 260. Trap banner y 830–990 (s335).
Step 1 "Revised application" (Inter Bold) "+ ज़रूरी documents".
shots: [[0,'#order'],[4.43,'#minor']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | chip fade; "ब्याज गलत" words |
| 1.64 | | — | PAN icon pop |
| 2.18 | | — | "पर report" words; 2.72 slate cross |
| 4.43 | | — | #minor; title words |
| 6.55 | | — | step 1 card + badge; "Revised application" fade |
| 8.71 | | — | "+ ज़रूरी documents" words |

## s334
Continues: s333
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · steps 2–4: guardian attests, CMRC update, account-level change too.
Layout: #minor. Step 2 "Guardian:" (Inter Bold) "नए बालिग depositor के signature attest करता है"; step 3 "Customer record:" "CMRC से update"; step 4 "खाते के level पर भी बदलाव".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | step 2 card; "Guardian:" pop |
| 1.02 | | — | step 2 words |
| 5.66 | | — | step 3 card; "Customer record:" pop |
| 6.66 | | — | "CMRC से update" words; 8.06 highlight "CMRC" |
| 8.30 | | — | step 4 card |
| 9.40 | | — | step 4 words; 10.76 highlight "भी" |

## s335
Continues: s334
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · trap: changing only the CIF is not enough.
Layout: #minor. Component: exam-trap — banner only (drop the two cards and remember bar): red banner x 120–1800, y 830–990, yellow warning triangle at x 200, "EXAM TRAP · परीक्षा का जाल" pale-yellow caps 34 (y 870), trap line white Hindi 50 "सिर्फ CIF बदलना काफ़ी नहीं" ("CIF" Inter Bold) (y 945).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | banner slide (from down); triangle pop |
| 0.46 | | — | trap line words |
| 2.34 | | — | underline "काफ़ी नहीं" (yellow) |
| 3.12 | | — | pulse banner; pulse step 4 |
| 3.80 | | — | hold to the cut (extra hold continues under s336's 0.8 s fade) |

## s336
Continues: no
Section label: RECAP · PARTS 13–14
In: fade (0.8) · wide · recap envelope 1 (Part 13).
Component: recap-card — 3 rows; envelope x 160–1760, y 160–1000; flap y 160–380 ("RECAP · दोहराव", title "Part 13", seal "3"); rows y 400–580, 600–780, 800–980: English Inter Bold 56 (x 240) + Hindi 40 beneath; yellow pill x 1080–1620 Hindi 40; green tick x 1680.
Row 1: "Transaction SOL" / "यहीं दर्ज होते हैं"; pill "counter के लेनदेन".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | envelope + flap + "RECAP · दोहराव" shown |
| 1.58 | | — | title "Part 13" fade |
| 4.80 | | — | seal "3" pop |
| 6.10 | | — | row 1 pill words |
| 8.06 | | — | "Transaction SOL" pop |
| 10.50 | | — | Hindi fade |
| 11.24 | | — | green tick draw |

## s337
Continues: s336
Section label: RECAP · PARTS 13–14
In: cut · wide · row 2: all specified POSB TDS at CPRC; Form 16A via HPO.
Layout: as s336. Row 2: "POSB TDS" · "→ CPRC" (Inter Bold 56) / "सारा तय TDS, CPRC में दर्ज"; pill "Form 16A → HPO के ज़रिए".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried row 1 |
| 1.02 | | — | "POSB TDS" pop |
| 3.64 | | — | "→ CPRC" pop; Hindi 4.20 |
| 5.44 | | — | pill words |
| 8.00 | | — | green tick draw |

## s338
Continues: s337
Section label: RECAP · PARTS 13–14
In: cut · wide · row 3: DDO return from DTR and Cash Book, not Finacle report alone.
Layout: as s336. Row 3: "DDO return" (Inter Bold 56) / "DTR और Cash Book से"; pill "सिर्फ Finacle report से नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 3 "DDO return" pop |
| 2.04 | | — | Hindi words |
| 5.12 | | — | pill words |
| 7.18 | | — | green tick draw |
| 7.56 | | — | pulse seal; hold to cut |

## s339
Continues: no
Section label: RECAP · PARTS 13–14
In: cut · wide · recap envelope 2 (Part 14), same position and rows as s336.
Layout: recap-card as s336, title "Part 14", seal "3". Row 4: "SB Order 11/2025" / "शब्दावली वाला order"; pill "सिर्फ शब्द तय करता है". Row 5: "APY" / "अटल पेंशन योजना"; pill "revised form ही". Row 6: "Aadhaar" / "पहचान ✓"; pill texts "नागरिकता," (s339) · "domicile," · "पक्की जन्म तिथि: नहीं" (s340).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | envelope + flap + seal; row 4 term + Hindi shown |
| 0.78 | | — | row 4 pill words; 1.98 tick |
| 2.52 | | — | "APY" pop; Hindi 3.02 |
| 3.70 | | — | pill words; 4.66 tick |
| 5.00 | | — | "Aadhaar" pop |
| 5.88 | | — | "पहचान ✓" fade |
| 7.58 | | — | pill "नागरिकता," fade |

## s340
Continues: s339
Section label: RECAP · PARTS 13–14
In: cut · wide · row 6 completes: not domicile or a conclusive date of birth.
Layout: as s339.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried; pill "domicile," fade |
| 1.00 | | — | "पक्की जन्म तिथि: नहीं" words |
| 2.10 | | — | row 6 green tick draw; hold to cut |
## s341
Continues: no
Section label: PART 15 · REGISTER
In: wipe (from right) · wide · the whole 2025 register at a glance: 19 numbers, and the column layout.
Layout: left red perforated stamp card x 120–620, y 190–700: "2025" Inter Bold 150 white, "SB Orders" Inter Bold 60 white, "बचत बैंक आदेश" 44 pale yellow. Under it (y 760–960): "19" Inter Bold 160 ink + "orders और addenda" 46. Right grid x 700–1800, y 190–700: 19 cream number chips 140×130 (Inter Bold 56), rows 01–06 / 07 08 2A 09 07A 10 / 11–17; 2A and 07A soft-yellow fill, amber #8a5d00 border. Right bottom (y 780–960): red header strip x 700–1800 "SB Order · विषय · जारी · लागू" (white; Hindi pale yellow).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | stamp card shown |
| 2.02 | — | — | chips pop, stagger 0.06, in register order |
| 5.82 | — | — | count "19" |
| 7.44 | — | — | pulse 2A, 07A |
| 8.20 | — | — | header strip reveal from left |
| 8.90 | — | — | highlight "लागू" cell |
| 9.92 | — | — | fade amber note "जहाँ अलग हो" under "लागू"; holds |

## s342
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · register block 1 card, rows 01–03.
Layout (register card, kept identical in s343–s348): white card x 120–1800 from y 150, #ead9a8 border; red header y 150–260, columns "SB Order"/"बचत बैंक आदेश" x 150–470 · "विषय" 490–1180 · "जारी" 1200–1480 · "लागू" 1500–1780. Rows 165 tall from y 270 (270/445/620/795). Number Inter Bold 60 red ("01/2025"); subject 46 (English terms inline, Inter bold); dates 44. 3-row screens: card ends y 800; tab strip below y 850–950: "01–06 · 07–10 · 11–17", current tab soft yellow. Register rows carry number + year together with issue date (stand in for 19 order cards).
Rows: 01/2025 · Paperless KYC · 1 जनवरी · 6 जनवरी (पूरे भारत में) | 02/2025 · MSSC: 40% निकासी · 17 मार्च · 7 मार्च से | 03/2025 · MSSC नई जमा बंद · 28 मार्च · अंतिम तिथि 31 मार्च.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card, header, tab strip (tab 1 lit) |
| 2.56 | — | — | row 01 reveal from left + soft-yellow band |
| 4.84 | — | — | row 02 reveal; band moves to 02 |
| 7.58 | — | — | row 03 reveal; band moves to 03; holds |

## s343
Continues: s342 (same card; rows 04–06 in the three row slots at the cut)
Section label: PART 15 · REGISTER
In: cut · wide · block 1 continued.
Layout: as s342. Rows: 04/2025 · ब्याज दरें अप्रैल–जून: कोई बदलाव नहीं · 28 मार्च · (blank) | 05/2025 · Nomination fee हटी · 3 अप्रैल · 2 अप्रैल से | 06/2025 · Finance Act: TDS और NSS राहत · 4 अप्रैल · 1 अप्रैल से.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card, tab 1; row 04 shown with band |
| 3.26 | — | — | row 05 reveal; band to 05 |
| 5.20 | — | — | underline "2 अप्रैल से" (issue ≠ effective) |
| 6.10 | — | — | row 06 reveal; band to 06 |
| 9.70 | — | — | highlight "TDS" in row 06; holds to cut |

## s344
Continues: s343 (same card; block 2 rows, tab 2 lit)
Section label: PART 15 · REGISTER
In: cut · wide · block 2 begins: 07/2025.
Layout: as s342; tab strip "07–10" lit. Row 1: 07/2025 · e-KYC: MIS, TD, KVP, NSC · 30 अप्रैल · 23 अप्रैल से.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card, header, tab 2 pulse |
| 1.56 | — | — | row 07 number reveal + band |
| 1.92 | — | — | subject words in, gap 0.9 (MIS 1.92, TD 3.72, KVP 4.80, NSC 6.74) |
| 7.84 | — | — | dates "30 अप्रैल", "23 अप्रैल से" fade; holds |

## s345
Continues: s344
Section label: PART 15 · REGISTER
In: cut · wide · rows 08, 2A; then sub-shot to block 2b.
Sub-shots: #b2a 0.00 (card with 07, 08, 2A), #b2b 10.02 (same card, row 1 = 09; rows 2–3 empty slots not drawn).
Rows: 08/2025 · Interest certificate · 7 मई · 30 अप्रैल (deployed) | 2A/2025 · MSSC निकासी का ECS भुगतान · 12 जून · (blank) | 09/2025 · ब्याज दरें जुलाई–सितंबर: कोई बदलाव नहीं · 30 जून · (blank).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | 07 row held; "e-KYC" highlight |
| 0.84 | — | — | row 08 reveal; band to 08 |
| 3.78 | — | — | row 2A reveal (amber number, addendum); band to 2A |
| 8.04 | — | — | underline "ECS" |
| 10.02 | — | — | cut to #b2b: row 09 shown with band |
| 11.38 | — | — | highlight "जुलाई–सितंबर"; holds |

## s346
Continues: s345 (#b2b)
Section label: PART 15 · REGISTER
In: cut · wide · rows 07A and 10 complete block 2.
Rows: 07A/2025 · RD और PPF का e-KYC · 7 जुलाई · 27 जून से | 10/2025 · Mature खातों का freeze (हर छमाही) · 15 जुलाई · (blank).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card with 09; row 07A reveal (amber number) + band |
| 3.20 | — | — | underline "27 जून से" |
| 5.38 | — | — | row 10 reveal; band to 10 |
| 7.90 | — | — | highlight "freeze" |
| 9.01 | — | — | tab "11–17" pulse; holds |

## s347
Continues: s346 (same card; block 3)
Section label: PART 15 · REGISTER
In: cut · wide · block 3: 11–13, then 14–15.
Sub-shots: #b3a 0.00 (rows 11, 12, 13; tab 3 lit), #b3b 7.82 (4-row card to y 970, no tab strip; rows 14, 15 now, 16, 17 in s348).
Rows: 11/2025 · Account-holder शब्दावली · 10 सितंबर · (blank) | 12/2025 · APT accounting · 15 सितंबर · 15 मई से | 13/2025 · APY form · 26 सितंबर · 1 अक्टूबर से | 14/2025 · ब्याज दरें अक्टूबर–दिसंबर: कोई बदलाव नहीं · 30 सितंबर | 15/2025 · Migration से पहले के सुधार · 20 नवंबर.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 11 shown with band |
| 1.90 | — | — | row 12 reveal; band |
| 5.08 | — | — | row 13 reveal; band |
| 7.82 | — | — | cut to #b3b: row 14 shown with band |
| 11.40 | — | — | row 15 reveal; band; holds |

## s348
Continues: s347 (#b3b)
Section label: PART 15 · REGISTER
In: cut · wide · rows 16, 17 close the register.
Rows: 16/2025 · POSB TDS accounting CPRC में · 2 दिसंबर · 1 दिसंबर से | 17/2025 · ब्याज दरें जनवरी–मार्च 2026: कोई बदलाव नहीं · 31 दिसंबर 2025 · 1 जनवरी 2026 से.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | rows 14–15 held; row 16 reveal + band |
| 2.26 | — | — | highlight "CPRC" |
| 3.94 | — | — | row 17 reveal; band to 17 |
| 6.48 | — | — | underline "2026"; holds to cut |

## s349
Continues: no
Section label: PART 15 · REGISTER
In: cut · medium · a "revision" order need not raise rates.
Layout: key-term stamp card x 360–1560, y 170–520: "Revision of interest rates" Inter Bold 84 white, "ब्याज दरों का संशोधन" 56 pale yellow. White card x 360–1560, y 600–920: left "दरें ↑" 64 ink (x 480–900), right "ज़रूरी नहीं" 64 ink (x 1020–1440).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading "ब्याज दरों के orders" 52 red at y 140 shown |
| 2.03 | — | — | stamp card pop; English tracking in |
| 2.55 | — | — | Hindi fade |
| 5.71 | — | — | white card fade; "दरें ↑" words |
| 7.15 | — | — | slate strike on "दरें ↑"; "ज़रूरी नहीं" fade; holds |

## s350
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · 2025's four rate orders all kept the last quarter's rates.
Layout: heading "2025 के चारों ब्याज दर वाले orders" 52 red y 150–220. `calendar-quarters` piece scale 1.2 at x 120–1800, y 280–520: month labels "अप्रैल–जून", "जुलाई–सितंबर", "अक्टूबर–दिसंबर", "जनवरी–मार्च 2026" 44 at top; value slots: "04/2025 · 28 मार्च", "09/2025 · 30 जून", "14/2025 · 30 सितंबर", "17/2025 · 31 दिसंबर" (Inter Bold 44). Below each block y 560–640: green pill "दरें वही" 44. Sand band x 120–1800, y 760–920: "तिमाही की दर + उसकी notified अवधि: साथ याद रखें" 50.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading + strip with months |
| 1.32 | — | — | order labels fade, stagger 0.4 |
| 3.68 | — | — | green pills pop, stagger 0.3 |
| 6.86 | — | — | band reveal from left |
| 9.48 | — | — | highlight "notified अवधि"; holds |

## s351
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · a rate order doesn't change old accounts' terms; lead into the pairs.
Layout: left white card x 120–760, y 220–640: "दरें जारी रखने वाला order" 48 + small `round-postmark` "दरें" at right. Ink arrow x 790–1010, y 430. Right: `passbook` piece scale 1.2 at x 1080–1370, y 240–620; beside it (x 1420–1800) "पहले खुले खाते" 46 and "तय शर्तें वही" 46 with green tick. Bottom band x 120–1800, y 760–940, envelope #f3ead6: two overlapping mini order-card outlines (left) + "अब: उलझाने वाली जोड़ियाँ" 56 red.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | left card shown |
| 2.50 | — | — | arrow draw; passbook pop; "पहले खुले खाते" fade |
| 4.42 | — | — | "तय शर्तें वही" fade |
| 5.24 | — | — | green tick draw (नहीं बदलता) |
| 6.51 | — | — | bottom band slide from down |
| 8.55 | — | — | highlight "उलझाने"; holds |

## s352
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · pairs card, pairs 1–2 of 3 per screen.
Layout (pairs card, kept in s353–s355): heading "जोड़ियाँ जो उलझाती हैं" 52 red y 140–200. Three pair rows y 230–470 / 500–740 / 770–1000. Each: left mini order card x 160–860 (white, red top edge, small `round-postmark` with the year, number Inter Bold 72, Hindi keyword 46), centre disc at 960 ("vs" or "+", Inter Bold 48, dark red), right mini card x 1060–1760.
Pair 1: 03/2020 "fees वसूलता है" vs 05/2025 "एक fee हटाता है". Pair 2: 37/2021 "SCSS TDS चलाना" vs 06/2025 "उसकी सीमाएँ".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading shown; pair-1 left card pop |
| 2.22 | — | — | its keyword fade |
| 4.20 | — | — | "vs" disc pop; right card pop (05/2025) |
| 5.94 | — | — | keyword fade |
| 8.14 | — | — | pair-2 left card pop (37/2021) |
| 10.44 | — | — | keyword fade |
| 14.14 | — | — | disc + right card pop (06/2025) |

## s353
Continues: s352
Section label: PART 15 · REGISTER
In: cut · wide · pair 3; sub-shot to pairs 4–6 screen.
Sub-shots: #pa 0.00 (pairs 1–3), #pb 6.88 (same heading, pair slots empty; pair 4 in row 1).
Pair 3: 05/2024 + 05A/2024, shared line under the row "साथ पढ़िए". Pair 4: 02/2025 "निकासी" vs 2A/2025 "ECS".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | pairs 1–2; pair-2 right keyword "उसकी सीमाएँ" fade |
| 1.94 | — | — | pair-3 left card pop (05/2024) |
| 3.50 | — | — | "+" disc pop; right card pop (05A/2024) |
| 5.58 | — | — | "साथ पढ़िए" fade |
| 6.88 | — | — | cut to #pb; pair-4 left card pop (02/2025) |
| 9.28 | — | — | "vs" disc; right card pop (2A/2025) |
| 9.70 | — | — | left keyword "निकासी" fade |
| 11.30 | — | — | right keyword "ECS" fade; holds |

## s354
Continues: s353 (#pb)
Section label: PART 15 · REGISTER
In: cut · wide · pair 5.
Pair 4 gets a shared line "अलग बदलाव". Pair 5: 03/2024 vs 15/2025, shared line "ब्याज और principal: अलग".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | pair 4; "अलग बदलाव" fade under it |
| 1.52 | — | — | pair-5 left card pop (03/2024) |
| 4.80 | — | — | "vs" disc; right card pop (15/2025) |
| 6.34 | — | — | shared line fade |
| 8.78 | — | — | underline "अलग"; holds |

## s355
Continues: s354
Section label: PART 15 · REGISTER
In: cut · wide · pair 6 completes the card.
Pair 6: 12/2025 "आम accounting" + 16/2025 "बाद में सारा TDS centrally".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | pairs 4–5 held |
| 0.86 | — | — | pair-6 left card pop (12/2025) |
| 2.66 | — | — | "+" disc; right card pop (16/2025) |
| 3.06 | — | — | left keyword "आम accounting" fade |
| 5.80 | — | — | right keyword fade |
| 6.80 | — | — | highlight "TDS centrally"; holds |

## s356
Continues: no
Section label: PART 15 · REGISTER
In: cut · medium · don't answer by number alone.
Layout: white card x 160–1760, y 190–700. Row 1 (y 260–380): chip "05" Inter Bold 96 slate. Row 2 (y 440–640): chip "05/2025 · Nomination fee हटी" (number Inter Bold 80 ink + Hindi 48). Bottom band x 160–1760, y 780–940, envelope: "पुराने orders · 2015–2022" 56 red.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card with "05" chip |
| 1.82 | — | — | slate strike + slate cross on "05" |
| 2.46 | — | — | row 2 "/2025" (साल) fade |
| 3.98 | — | — | "Nomination fee हटी" (विषय) fade; green tick draw |
| 5.65 | — | — | bottom band slide from down |
| 6.97 | — | — | highlight "2015–2022"; holds |

## s357
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · older orders asked by number too; table in three parts; part 1 begins.
Sub-shots: #intro 0.00, #o1a 5.30.
#intro: three envelope tabs x 160–1760, y 400–680, "1", "2", "3" Inter Bold 120; heading "पुराने orders भी number से पूछे जाते हैं" 52 red y 180.
#o1a (older-orders card, kept to s363): white card x 120–1800 from y 150; red header y 150–260 "SB Order"/"बचत बैंक आदेश" x 150–600 · "विषय" x 620–1780; 4 rows 165 tall from y 270 (card to y 970). Number Inter Bold 60 red, date grey 36 under it where given; subject 46. Rows: 17/2017 (3 अक्टूबर 2017) · नए POSB खाते के लिए mobile number ज़रूरी | 12/2018 · Agent commission दरें; SCSS पर कोई नहीं | 01/2019 (3 जनवरी 2019) · Intra-operable net banking | 05/2019 · Deceased-claim अधिकार और समय-सीमा; nomination या evidence नहीं.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #intro heading |
| 3.92 | — | — | tabs pop, stagger 0.2 |
| 5.30 | — | — | cut to #o1a: card + header |
| 6.62 | — | — | four rows reveal, stagger 0.5 (ink); holds to read |

## s358
Continues: s357 (#o1a)
Section label: PART 15 · REGISTER
In: cut · wide · 17/2017; then part 1b with 13/2019.
Sub-shots: #o1a 0.00, #o1b 6.40 (same card; rows 08/2019 · SCWF Rules 2016 के तहत unclaimed खातों की SOP | 09/2019 · CBS–CSI GL integration के बाद SOP | 11/2019 · DoP Mobile Banking की SOP | 13/2019 (18 दिसंबर 2019) · National Savings Schemes (POSB) Rules 2019).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | four rows held; band on 17/2017 |
| 4.82 | — | — | highlight "mobile number ज़रूरी" |
| 6.40 | — | — | cut to #o1b: card + header; rows reveal, stagger 0.3 |
| 8.00 | — | — | band on 13/2019 |
| 8.32 | — | — | underline "18 दिसंबर 2019" |
| 11.56 | — | — | highlight "National Savings Schemes (POSB) Rules 2019"; holds |

## s359
Continues: s358 (same card; part 2 rows)
Section label: PART 15 · REGISTER
In: cut · wide · part 2a: 2020 orders.
Rows: 14/2020 · COVID-19: RD, PPF, SSA में default fee माफ़ | 17/2020 · CBS और non-CBS offices के लिए एक जैसे forms | 31/2020 · Deceased claims में गवाहों की physical presence | 35/2020 · संशोधित forms, हिंदी और अंग्रेज़ी; standing instructions के लिए SB-83.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card + header; grey tag "भाग 2 · 2020–2021" 40 in header right |
| 1.24 | — | — | four rows reveal, stagger 0.5 |
| 4.52 | — | — | band on 14/2020 |
| 6.64 | — | — | highlight "COVID-19" |
| 8.32 | — | — | underline "RD, PPF, SSA" |
| 12.52 | — | — | highlight "default fee माफ़"; holds |

## s360
Continues: s359 (same card; rows 01/2021, 02/2021, 20/2021 in slots 1–3)
Section label: PART 15 · REGISTER
In: cut · wide · part 2b: 2021 orders.
Rows: 01/2021 · Schedule II fees की Finacle प्रक्रिया | 02/2021 · BO में Account Office की मंज़ूरी के बिना निकासी ₹20,000 तक | 20/2021 · SB aptitude test ख़त्म. Card ends y 800 (3 rows).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card; three rows reveal, stagger 0.3 |
| 0.62 | — | — | band on 02/2021 |
| 5.60 | — | — | highlight "₹20,000 तक" |
| 8.28 | — | — | band to 20/2021 |
| 10.50 | — | — | highlight "ख़त्म"; holds |

## s361
Continues: s360 (same card; part 3a rows)
Section label: PART 15 · REGISTER
In: cut · wide · part 3a: rest of 2021 and 2022.
Rows: 09/2021 (30 अप्रैल 2021) · ब्याज और maturity रकम bank खाते में; ECS outward credit का nodal: Chennai GPO | 33/2021 (29 अक्टूबर 2021) · PM CARES for Children | 01/2022 (13 जनवरी 2022) · Fraud रोकना; CIF में PAN और mobile | 08/2022 · POSB के लिए NEFT/RTGS.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card + header; tag "भाग 3 · 2021–2022" |
| 1.14 | — | — | four rows reveal, stagger 0.5 |
| 4.94 | — | — | band on 09/2021 |
| 6.74 | — | — | highlight "ब्याज और maturity रकम" |
| 10.44 | — | — | underline "bank खाते में"; holds |

## s362
Continues: s361
Section label: PART 15 · REGISTER
In: cut · wide · Chennai GPO nodal; 01/2022.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | rows held; band on 09/2021 |
| 0.66 | — | — | highlight "ECS outward credit" |
| 3.24 | — | — | underline "Chennai GPO" |
| 4.58 | — | — | band to 01/2022 |
| 6.86 | — | — | highlight "Fraud रोकना" |
| 8.38 | — | — | underline "PAN और mobile"; holds |

## s363
Continues: s362 (same card; part 3b rows in slots 1–3, card ends y 800)
Section label: PART 15 · REGISTER
In: cut · wide · part 3b, 26/2022.
Rows: 13/2022 · Online NSC (VIII Issue) और KVP खोलना-बंद करना; 14/2022 · PPF के लिए वही | 25/2022 · 3 साल बाद freezing | 26/2022 (30 दिसंबर 2022) · 1 जनवरी 2023 से ब्याज दरें.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card; three rows reveal, stagger 0.4 |
| 2.04 | — | — | band on 26/2022 |
| 2.60 | — | — | underline "30 दिसंबर 2022" |
| 5.64 | — | — | highlight "1 जनवरी 2023 से"; holds |

## s364
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · fact 1 of four: transfer or pledge fee.
Layout: heading "चार और बातें" 52 red y 150–210 with four dots at right (dot 1 yellow). Upper tier y 260–640: left two term cards x 120–900: "Transfer of account" Inter Bold 56 / "खाते का स्थानांतरण" 40 (y 260–430); "Pledging" Inter Bold 56 / "गिरवी रखना" 40 (y 470–640). Right: red perforated stamp x 1000–1800, y 260–640: "₹100" Inter Bold 140 white, "+ 18% GST" 64 pale yellow; `rupee-stack` piece scale 0.6 at its lower left. Lower tier y 700–990 stays clear for s365.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading + dots |
| 4.02 | — | — | Transfer card pop; Hindi fade 4.50 |
| 5.34 | — | — | Pledging card pop; Hindi fade 5.84 |
| 6.18 | — | — | stamp card stamp; "₹100" shown |
| 7.94 | — | — | "+ 18% GST" fade; holds |

## s365
Continues: s364
Section label: PART 15 · REGISTER
In: cut · wide · asked together with two orders; a trap ahead.
Layout: lower tier: label "साथ पूछा जाता है" 44 grey at y 700; two order cards (`sb-order-card` scale 0.5, 700×280) at x 160–860 and x 1000–1700, y 730–1000: "SB ORDER 03/2020" keyword "fees"; "SB ORDER 01/2021" keyword "Schedule II fees · Finacle". Postmarks hold the year only (no date given). Trap pill on the heading row right, x 1360–1800, y 145–215: "EXAM TRAP · परीक्षा का जाल".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | upper tier held |
| 0.50 | — | — | label fade |
| 1.22 | — | — | 03/2020 card pop; number type |
| 4.26 | — | — | 01/2021 card pop; number type |
| 9.13 | — | — | trap pill stamp; holds to cut |

## s366
Continues: no
Section label: PART 15 · REGISTER
In: cut · wide · answer keys give the wrong number for the GL integration SOP; the index says 09/2019.
Component: exam-trap — banner x 120–1800, y 150–330: "EXAM TRAP · परीक्षा का जाल", line "कुछ answer keys में GL integration SOP का order number गलत" 48. Two cards y 380–760: left (slate) "Answer keys" with "गलत number" and slate cross, no number shown; right (yellow border) "SB Orders का index" with stamp "09/2019" and "GL integration की SOP". Remember bar y 800–990 with two slots: slot 1 "GL integration SOP = 09/2019"; slot 2 empty until s367.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | banner shown |
| 1.62 | — | — | trap line words |
| 4.98 | — | — | left card pop; slate cross draw |
| 7.08 | — | — | right card pop |
| 12.94 | — | — | stamp "09/2019"; green tick |
| 13.24 | — | — | remember slot 1 reveal; holds (trap hold carries into s367) |

## s367
Continues: s366 (to 4.86), then sub-shot
Section label: PART 15 · REGISTER
In: cut · wide · Mobile Banking SOP; then the passbook forms.
Sub-shots: #trap 0.00, #pb 4.86.
#pb (passbook card, kept to s370 3.78): heading "Passbook के forms" 52 red y 150–210. Three rows on white cards x 120–1800: row 1 y 240–490, row 2 y 510–760, row 3 y 780–990. Each: icon x 150–360, form number Inter Bold 88 at x 400, Hindi line 46 under, scheme chips x 960–1780 (Inter Bold 48, cream, 250×80, 3 per line). Row 1 icon: Photo `posb-passbook-india` cut-out (white border, shadow, 2° tilt, small caption "POSB passbook"), else `passbook` piece scale 0.7.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | trap card held |
| 1.70 | — | — | remember slot 2 reveal "Mobile Banking SOP = 11/2019" |
| 4.86 | — | — | cut to #pb: heading |
| 6.36 | — | — | row 1 card + icon pop; "SB-5" type |
| 8.04 | — | — | "लाल" fade |
| 9.50 | — | — | "· 12 pages + cover" fade; holds |

## s368
Continues: s367 (#pb)
Section label: PART 15 · REGISTER
In: cut · wide · SB-5's schemes.
Layout: row 1 chips in two lines (y 270–350, 380–460): SB, RD, MIS / SCSS, PPF, SSA.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 1 held |
| 0.34 | — | — | chip SB pop |
| 1.06 | — | — | chip RD pop |
| 2.16 | — | — | chip MIS pop |
| 3.86 | — | — | chip SCSS pop |
| 6.48 | — | — | chip PPF pop |
| 8.14 | — | — | chip SSA pop; holds |

## s369
Continues: s368
Section label: PART 15 · REGISTER
In: cut · wide · SB-5A.
Layout: row 2: icon a white passbook drawn in scene (white cover, ink outline, same size as row-1 piece); "SB-5A"; "सफ़ेद · 4 pages + cover"; chips TD, NSC, KVP (one line).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 1 held; row 2 card + icon pop; "SB-5A" type |
| 1.68 | — | — | "सफ़ेद" fade |
| 2.66 | — | — | "· 4 pages + cover" fade |
| 5.22 | — | — | chip TD pop |
| 6.06 | — | — | chip NSC pop |
| 7.24 | — | — | chip KVP pop; holds |

## s370
Continues: s369 (to 3.78), then sub-shot
Section label: PART 15 · REGISTER
In: cut · wide · SB-27; then the mobile-number rule.
Sub-shots: #pb 0.00, #mob 3.78.
#pb row 3: drawn white slip icon (small form strip); "SB-27"; "SB slip".
#mob (kept in s371): top tier y 160–520: left `sb-order-card` scale 0.55 x 120–890: "SB ORDER 01/2022", postmark "13.01.2022", keyword "Fraud रोकना". Right x 960–1800: `passbook` piece scale 0.9 + drawn phone icon, dashed slate link between them; chip "लेनदेन" 48 at right. Bottom tier y 580–990 clear for s371.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | rows 1–2 held |
| 0.32 | — | — | row 3 card + icon pop; "SB-27" type |
| 1.90 | — | — | "SB slip" fade |
| 3.78 | — | — | cut to #mob: heading "आख़िर में: mobile number" 48 red y 140 |
| 5.34 | — | — | order card pop; number type |
| 7.54 | — | — | passbook + phone pop; dashed link draw |
| 9.64 | — | — | slate strike on link |
| 10.98 | — | — | "लेनदेन" chip fade; slate cross 11.44; holds |

## s371
Continues: s370 (#mob)
Section label: PART 15 · REGISTER
In: cut · wide · from 1 Sep 2026 also BO DREAM transactions need the linked mobile.
Layout: bottom tier y 590–990: `round-postmark` x 140–380, y 620–860 "1 सितंबर 2026 से"; term card x 440–1100, y 600–840: "Branch Office" Inter Bold 56 / "शाखा डाकघर" 40, "DREAM से लेनदेन" 46; under it (y 870–960) "बिना जुड़े mobile number: नहीं" 46 with slate cross. Right x 1160–1800, y 600–900: `sb-order-card` scale 0.45 "SB ORDER 06/2026", keyword "BO · DREAM", postmark "1.9.2026 से" (the only date given).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | top tier held |
| 0.30 | — | — | postmark stamp; date type |
| 3.32 | — | — | term card pop; Hindi 3.82 |
| 4.32 | — | — | "DREAM से लेनदेन" fade |
| 5.90 | — | — | cross line fade; slate cross 7.36 |
| 8.34 | — | — | order card pop; "06/2026" type at 9.78; holds |

## s372
Continues: no
Section label: KEY POINTS
In: fade · wide · key points list, screen A (points 1–3).
Layout (key-point screens, s372–s383): heading "याद रखने वाली बातें" 52 red y 140–200. Three white slot cards x 120–1800: y 225–480 / 500–755 / 775–1000. Each: red perforated number badge x 150–330 (Inter Bold 80 white, "1"…); text x 380–1770: term line Inter Bold 54 (Hindi translation 38 pale-red beneath, 0.5 s later), detail line Hindi 46.
Slot 1: "SB Order" / "बचत बैंक आदेश"; detail "scheme के हक़ को counter पर लागू करने का निर्देश".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading shown |
| 3.58 | — | — | slot 1 card + badge "1" pop; term tracking in |
| 4.08 | — | — | Hindi fade |
| 4.90 | — | — | detail words |
| 5.96 | — | — | highlight "हक़"; holds |

## s373
Continues: s372
Section label: KEY POINTS
In: cut · wide · points 2 and 3.
Slot 2: "Post Office Regulations, 2024" / "डाकघर विनियम, 2024"; chip "Regulation 180"; detail "SB Order का अधिकार यहीं से". Slot 3: "Syllabus" / "पाठ्यक्रम"; detail "exam से पहले वाले साल की 31 दिसंबर तक के orders"; small `round-postmark` at right "31 दिसंबर".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | slot 1 held |
| 0.50 | — | — | slot 2 card + badge "2" pop |
| 1.20 | — | — | term in; Hindi 1.70; chip "Regulation 180" pop 2.70 |
| 4.46 | — | — | detail fade |
| 5.22 | — | — | slot 3 card + badge "3" pop; term in; Hindi 5.72 |
| 6.18 | — | — | detail words |
| 8.42 | — | — | postmark stamp "31 दिसंबर"; holds |

## s374
Continues: no
Section label: KEY POINTS
In: cut · wide · screen B: points 4, 5.
Layout: as s372 (heading, three slots).
Slot 4: detail big "Order number = number + साल + विषय" 52; example chip "05/2025 · Nomination fee हटी". Slot 5: "जारी होने की तारीख ≠ लागू होने की तारीख" 52; example chip "05/2025: जारी 3 अप्रैल · लागू 2 अप्रैल".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading; slot 4 card + badge "4" pop; line words |
| 1.94 | — | — | highlight "साल"; 2.60 highlight "विषय" |
| 3.16 | — | — | example chip fade |
| 4.68 | — | — | slot 5 card + badge "5" pop; line words |
| 8.38 | — | — | example chip fade; underline "≠"; holds |

## s375
Continues: s374
Section label: KEY POINTS
In: cut · wide · point 6: minimum balance and maintenance charge.
Slot 6, two halves: left "Minimum balance" / "न्यूनतम शेष" + pill "₹500"; right "Account Maintenance Charge" / "खाता रखरखाव शुल्क" + pill "₹50"; detail across "GST समेत · financial year का आख़िरी working day" 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | slots 4–5 held; slot 6 card + badge "6" pop |
| 1.86 | — | — | "Minimum balance" in; Hindi 2.36 |
| 2.62 | — | — | pill "₹500" pop |
| 3.56 | — | — | "Account Maintenance Charge" in; Hindi 4.06 |
| 5.16 | — | — | pill "₹50" pop |
| 6.24 | — | — | detail fade |
| 8.82 | — | — | highlight "आख़िरी working day"; holds |

## s376
Continues: no
Section label: KEY POINTS
In: cut · wide · screen C: points 7, 8.
Layout: as s372.
Slot 7: "Basic Savings Account" / "मूल बचत खाता"; detail "न minimum balance, न maintenance charge". Slot 8: "Nomination" / "नामांकन"; detail "बदलना या cancel करना: free" with green tick.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading; slot 7 card + badge "7" pop; term in |
| 0.50 | — | — | Hindi fade |
| 1.46 | — | — | detail words |
| 4.40 | — | — | slot 8 card + badge "8" pop; term in; Hindi 4.90 |
| 5.58 | — | — | detail words |
| 7.24 | — | — | green tick draw; holds |

## s377
Continues: s376
Section label: KEY POINTS
In: cut · wide · point 9: PAN triggers.
Slot 9: "PAN" / "स्थायी खाता संख्या"; detail "3 triggers · हर एक में शब्द: ज़्यादा"; pill "2 महीने · सबसे पहली घटना से" at right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | slots 7–8 held; slot 9 card + badge "9" pop; term in |
| 0.50 | — | — | Hindi fade |
| 0.60 | — | — | "3 triggers" fade |
| 3.00 | — | — | "हर एक में शब्द: ज़्यादा" fade |
| 3.88 | — | — | highlight "ज़्यादा" |
| 5.91 | — | — | pill pop; holds |

## s378
Continues: no
Section label: KEY POINTS
In: cut · wide · screen D: points 10, 11.
Layout: as s372.
Slot 10: "Online PAN" / "ऑनलाइन PAN जाँच"; detail "नाम और जन्म तिथि का मिलान ज़रूरी". Slot 11: "e-KYC" / "ई-केवाईसी"; chain of three chips left→right with ink arrows: "POSA" → "certificates और deposits" → "RD और PPF" (third chip comes in s379).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading; slot 10 card + badge "10" pop; term in |
| 0.50 | — | — | Hindi fade |
| 1.41 | — | — | detail words |
| 3.43 | — | — | highlight "मिलान" |
| 5.18 | — | — | slot 11 card + badge "11" pop; term in; Hindi 5.68 |
| 7.10 | — | — | chip "POSA" pop |
| 8.34 | — | — | arrow draw; chip "certificates और deposits" pop; holds |

## s379
Continues: s378 (to 8.27), then sub-shot
Section label: KEY POINTS
In: cut · wide · e-KYC chain ends; point 12; then screen E with point 13.
Sub-shots: #kd 0.00 (screen D), #ke 8.27 (screen E: heading, slots as s372).
Slot 12: "Direct posting" / "सीधी posting"; detail "तब भी supervisor की जाँच लागू". Slot 13 (#ke): "TDS" / "स्रोत पर कर कटौती"; two pills "senior: ₹1,00,000" · "बाकी: ₹50,000".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | slots 10–11 held |
| 0.36 | — | — | arrow draw; chip "RD और PPF" pop |
| 2.96 | — | — | slot 12 card + badge "12" pop; term in; Hindi 3.46 |
| 4.98 | — | — | detail words; highlight "supervisor की जाँच" 6.34 |
| 8.27 | — | — | cut to #ke: slot 13 card + badge "13" pop; term in; Hindi 8.77 |
| 10.81 | — | — | pill "senior: ₹1,00,000" pop; holds |

## s380
Continues: s379 (#ke)
Section label: KEY POINTS
In: cut · wide · points 13 (end), 14, 15.
Slot 14: detail only "TDS कटे या न कटे: ब्याज पर tax बन सकता है" 50. Slot 15: "MSSC" / "महिला सम्मान बचत प्रमाणपत्र"; detail "नई जमा बंद · पुराने खाते चलते रहते हैं" (slate strike on "नई जमा", green tick on "पुराने खाते").
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | pill "बाकी: ₹50,000" pop |
| 0.62 | — | — | slot 14 card + badge "14" pop; line words |
| 2.96 | — | — | highlight "tax बन सकता है" |
| 5.36 | — | — | slot 15 card + badge "15" pop; term in; Hindi 5.86 |
| 6.36 | — | — | "नई जमा बंद" fade; slate strike 6.98 |
| 8.20 | — | — | "पुराने खाते चलते रहते हैं" fade; green tick 9.24; holds |

## s381
Continues: no
Section label: KEY POINTS
In: cut · wide · screen F: points 16, 17.
Layout: as s372.
Slot 16: "MSSC" / "महिला सम्मान बचत प्रमाणपत्र"; three pills "एक बार" · "40% तक" · "1 साल बाद". Slot 17: "NSS-87 और NSS-92"; detail "सभी balances पर कोई ब्याज नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading; slot 16 card + badge "16" pop; term + Hindi shown |
| 0.60 | — | — | pill "एक बार" pop |
| 1.46 | — | — | pill "40% तक" pop |
| 2.90 | — | — | pill "1 साल बाद" pop |
| 4.68 | — | — | slot 17 card + badge "17" pop; "NSS-87" in 5.14, "NSS-92" 7.14 |
| 8.22 | — | — | detail words |
| 9.34 | — | — | highlight "कोई ब्याज नहीं"; holds |

## s382
Continues: s381 (to 7.58), then sub-shot
Section label: KEY POINTS
In: cut · wide · point 18; then screen G (points 19–20).
Sub-shots: #kf 0.00, #kg 7.58 (heading; two taller slots y 260–580 / 620–940, same style).
Slot 18: two halves: "INOP" → "गिनती maturity से"; "Silent account" / "निष्क्रिय खाता" → "लेनदेन न होने से". Slot 19 (#kg): "HIARM"; detail "सिर्फ ब्याज के लिए". Slot 20: "POSB TDS"; detail "सारा तय TDS: CPRC, Chennai में दर्ज" (finishes in s383).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | slots 16–17 held; slot 18 card + badge "18" pop; "INOP" in |
| 1.08 | — | — | "गिनती maturity से" fade |
| 2.78 | — | — | "Silent account" in; Hindi 3.28 |
| 4.30 | — | — | "लेनदेन न होने से" fade |
| 7.58 | — | — | cut to #kg: slot 19 card + badge "19" pop; "HIARM" in |
| 8.20 | — | — | detail fade; highlight "सिर्फ ब्याज" 8.64 |
| 10.52 | — | — | slot 20 card + badge "20" pop; "POSB TDS" in |
| 11.64 | — | — | "सारा तय TDS" fade; holds |

## s383
Continues: s382 (#kg)
Section label: KEY POINTS
In: cut · wide · last point lands: CPRC Chennai.
Layout: slot 20 right end: `round-postmark` "CPRC · Chennai" (Inter Bold 40) at x 1500–1760.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | slots 19–20 held; "CPRC" fade in slot 20 detail |
| 1.44 | — | — | postmark stamp "CPRC · Chennai" |
| 2.56 | — | — | "में दर्ज" fade; holds to cut |

## s384
Continues: no
Section label: CLOSE
In: fade · medium · behind every order is a depositor at the counter; the right order gets the job done first time.
Photo: `post-office-counter-scale` cut-out, white border, soft shadow, 1.5° tilt, x 120–980, y 200–845, small caption "डाकघर का counter" (drawn fallback: counter with `passbook` piece on it).
Layout: right x 1060–1800: `sb-order-card` scale 0.5 (y 220–500), "SB Order" on it, keyword "सही order"; below `passbook` piece scale 0.8 (x 1100–1300, y 560–820) with "depositor का काम" 46 beside it; green pill "पहली बार में" 52 at y 860–950.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push-in to 1.04 over the scene, centred; stays at cut (video ends) | — | photo shown |
| 0.22 | — | — | order card pop; "SB Order" type |
| 1.52 | — | — | highlight on counter area (soft yellow band under caption) |
| 3.06 | — | — | passbook pop; "depositor का काम" fade |
| 4.76 | — | — | keyword "सही order" fade |
| 7.82 | — | — | green pill pop; green tick draw 9.10; holds |
