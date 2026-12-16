# Storyboard: DIGIPIN and digital addressing (Postal Exams, Hindi)

No character in this video: no rig and no person on screen (no photos of people either). Every scene is an animated lecture slide in the kit palette, built on the cream canvas #fbf7ee with ink #2b2622.

## Shared

**Series tag: ADDRESSING** (red pill at top right, the same on every scene). The app draws the frame. Section labels (English, top left) by part:
s001–s008 DIGITAL ADDRESSING · OVERVIEW · s009–s029 PART 1 · LAW AND PARTNERS · s030–s041 PART 2 · THE CODE · s042–s045 REVISION · s046–s063 PART 3 · PIN CODE AND ADDRESS · s064–s084 PART 4 · KNOW YOUR DIGIPIN · s085–s087 REVISION · s088–s104 PART 5 · DHRUVA · s105–s124 PART 6 · USES AND TRAINING · s125–s141 REVISION.

**Content area:** below the header, x 100–1820, y 170–1000. Hindi text 44–64 px, English terms 56–120 px bold Inter, document text in Georgia. At most 5 items on screen; older items fade to #6f6a63.

**Library pieces (new unless marked reuse):**
- `digipin-grid-map` (place, 1400×800): the recurring picture. A white map card with a #ead9a8 border, faint sand blocks and grey street lines, and an ink grid of square cells over it (3 px ink, about 100 px cells). One cell `#lit-cell` is a hidden soft-yellow (#fde9a6) fill with a #f2b705 outline, faded in by the scene; `#cell-ring` is an empty ink ring around it for a highlight. Optional `#area-outline`, a hidden dashed red outline round a big group of cells (a PIN code area). Anchors: base, top, cell (centre of the lit cell), pin (top of the lit cell). Scenes: s001–s003, s010, s014, s032, s034–s036, s047, s050–s055, s057, s058, s114, s141.
- `digipin-code-stamp` (prop, 820×260): a perforated postal-red stamp card with a white window (720×150) for the code; no lettering, so the scene types "39J-49L-L8T4" in big Inter (96 px). Anchors: base, top, window. Scenes: s001–s004, s010, s014, s033, s036, s039, s052, s055, s096, s100, s141.
- `date-postmark` (prop, 320×320): a round postal-red postmark: a double ring, wavy cancel lines to its right, a blank centre for a date (the scene letters it in Inter 34–44 px). Anchors: base, centre. Scenes: s026, s027, s030, s031, s066, s067, s089, s096, s098, s115, s120.
- `village-lane-strip` (place, 1640×460): a flat ink village lane: a dusty sand lane along the bottom, six small houses with tiled roofs and no numbers, a small white temple with a red flag (#temple), and five neem trees (#tree-1…#tree-5) among the houses; #neem-house is the house behind the temple with a neem tree beside it. Anchors: base, temple, neem-house, tree-1…tree-5. Scenes: s011–s014, s141.
- `apartment-floors-building` (prop, 520×760): a three-storey building in sand with ink outlines, a door on the ground floor and two windows per floor; anchors at the floor fronts. Anchors: base, top, floor-1, floor-2, floor-3. Scenes: s055–s057.
- `globe-lat-long` (prop, 640×640): a flat globe: cream disc, ink outline, a red Equator line (#equator), a red Prime Meridian line (#meridian), faint grey grid lines, and a small yellow dot `#point` at one place in the north-east. Anchors: centre, point. Scenes: s031–s033.
- `phone-map-screen` (prop, 440×860): an upright smartphone: sand bezel, a cream screen showing a flat map (grey streets), a red map pin (#pin), a blank white bar at the bottom of the screen (#code-bar, 360×90) for a code, and a blank top bar. Anchors: base, screen, pin, code-bar. Scenes: s064, s065, s069–s076, s080–s081.
- `dhruva-layer-stack` (prop, 1200×640): two flat slabs drawn in perspective, one above the other: bottom slab postal red (#layer-bottom), top slab white with a #ead9a8 edge (#layer-top), each with a blank face for two lines of text. Anchors: base, top, bottom-face, top-face. Scenes: s091–s096, s137.
- `digipin-use-icons` (symbol, 1200×240): four flat ink icons on 300 px centres, each its own group: #van (a delivery van), #ambulance, #gov (a government building with columns), #layers (three stacked map layers). Anchors: base. Scenes: s105–s108, s138.
- `accuracy-icons` (symbol, 1500×240): five flat ink icons on 300 px centres: #satellite (satellite with signal arcs), #atmosphere (a cloud), #hardware (a chip), #obstruction (tall buildings blocking an arc), #wrong-point (a map pin with a small slate cross). Anchors: base. Scenes: s070–s071 (#satellite only), s078–s079.
- `consent-icons` (symbol, 1500×240): five flat ink icons on 300 px centres: #create (a plus on a card), #view (an eye), #share (a share arrow), #update (a pencil), #withdraw (a hand with a curved back arrow). Anchors: base. Scene: s095.
- Reuse: `domestic-envelope` (s003, s011, s013, s141: the written address), `table-card` (s047–s050: PIN vs DIGIPIN table), `regulations-book` (s058), `system-screen-icon` (s060, s133: DoP systems), `browser-window-icon` (s064, s081).

**Components used** (each part opens straight on its first fact, so no chapter-title): key-term (DIGIPIN, Geo-coded, Alphanumeric, NRSC, PIN, GNSS, DHRUVA, AaaS, Interoperable, GIS, ULPIN, Land parcel, NIUA, API), rule-card shape for the law key-fact cards, exam-trap (s017–s018, s024, s040–s041, s062–s063, s100, s119), compare-table (s047–s050), timeline (s066–s068), step-list (s069–s072), compare-cards (s114), glossary-list (s105–s108), recap-card (s042–s045, s085–s087, s125–s140).

**Real photos** (paper cut-outs with a white border, a 1–2° tilt and a small credit; every scene still works drawn): `india-post-office-front-cutout` (s002), `indian-village-lane` (new, s011–s012), `apartment-building-india` (new, s056), `phone-gps-map-pin` (new, s069), `india-post-letter-box-cutout` (s141).

## Continuity

No character, so continuity is about layout. Scenes marked `Continues` keep the previous scene's cards exactly where they were, with a cut and no change of layout during a reading hold. A new card set arrives with a cut (inside a part) or a wipe from the right (a new part or recap). The grid map always keeps the lit cell in the same place (x 960 of the map card's width centre, one cell right of centre) and the same yellow, and the sample code is always 39J-49L-L8T4. Left-to-right reading: what comes first sits left or top. Nothing leaves before the cut.

## s001
Continues: no · In: cut · Section label: DIGITAL ADDRESSING · OVERVIEW
Idea (hook): a map with one tiny lit square and its code. The first frame already reads: grid map left with the cell lit, code stamp right with "39J-49L-L8T4".
Layout: `digipin-grid-map` at x 100–1000, y 190–990 (scale 0.64). Right column x 1080–1820: `digipin-code-stamp` at y 230–490; under it the key term "DIGIPIN" (120 px bold ink) at y 640, then "Digital Postal Index Number" (56 px) at y 740, Hindi gloss "डिजिटल डाक सूचकांक संख्या" (48 px grey) at y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | map, lit cell and stamp with its code already shown |
| 0.40 | slow push to 1.04 over the scene | — | `pulse` #lit-cell |
| 1.26 | | — | "DIGIPIN" `pop` (DIGIPIN) |
| 4.28 | | — | small grey line "digital addressing" `fade` under the stamp |
| 8.62 | | — | "Digital Postal Index Number" `words` (gap 0.3) |
| 9.80 | | — | Hindi gloss `fade` |

## s002
Continues: s001 · In: cut · Section label: DIGITAL ADDRESSING · OVERVIEW
Idea: who made it, how long, how small. Photo: india-post-office-front-cutout, a paper cut-out tilted 1.5°, 420 wide, standing at bottom-right of the map card with a caption "Department of Posts" (44 px).
Layout: as s001; the key-term lines from s001 stay. A yellow chip "10 characters" appears on the stamp's lower edge.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.04 | — | s001 frame held |
| 0.42 | | — | photo cut-out `slide` from right with caption (Department) |
| 3.18 | | — | chip "10 characters" `pop`; `underline` code text |
| 5.40 | {on: '#lit-cell', zoom 1.5} slow, ends 7.0 | — | |
| 6.52 | | — | labels "≈ 4 m" along the cell's top and "≈ 4 m" down its side `draw` (second at 7.70) |
| 8.84 | | — | `pulse` #lit-cell; camera stays zoomed to the cut |

## s003
Continues: no · In: fade · Section label: DIGITAL ADDRESSING · OVERVIEW
Idea: the whole picture in one line: the written address plus one exact mark.
Layout: `domestic-envelope` scale 1.2 at x 160–1070, y 300–780; its address lines lettered in Hindi on the words: "नाम", "मकान", "गली", "इलाका" (48 px, one per line, four lines). Right: a "+" in ink at x 1180, then `digipin-code-stamp` scale 0.7 at x 1260–1830, y 420–600.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | envelope shown with blank lines; heading "पूरी तस्वीर" (56 px red) at top |
| 4.18 | | — | "नाम" `type` |
| 4.92 | | — | "मकान" `type` |
| 5.70 | | — | "गली" `type` |
| 6.50 | | — | "इलाका" `type` |
| 7.68 | | — | "+" `draw`; stamp `slide` from right with code |
| 10.90 | | — | small grid cell icon above the stamp, lit yellow, `pop` (जगह) |

## s004
Continues: s003 · Section label: DIGITAL ADDRESSING · OVERVIEW
Idea: "...adds a mark", then the lecture's route. Sub-shots: #addr (0) holds s003; #route (1.20).
Layout #route: a horizontal route of five postal-stamp chips joined by an ink line at y 560, x 200–1720 (each chip 260×150, red edge, white window): "कानून", "code", "portal", "DHRUVA", "उपयोग"; title "इस lecture में" (56 px red) at y 260. Tiny lit cell icon at the start of the line.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #addr: `pulse` the stamp (निशान) |
| 1.20 | | — | cut to #route: title and route line shown |
| 4.06 | | — | chip "कानून" `pop` |
| 5.24 | | — | chip "code" `pop` |
| 6.56 | | — | chip "portal" `pop` |
| 7.50 | | — | chip "DHRUVA" `pop` |
| 8.68 | | — | chip "उपयोग" `pop` |

## s005
Continues: s004 · Section label: DIGITAL ADDRESSING · OVERVIEW
Idea: "तक चलेंगे" closes the route.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #route held |
| 0.22 | | — | the route line `draw` an arrowhead after "उपयोग"; all five chips stay |

## s006
Continues: no · In: wipe from right · Section label: DIGITAL ADDRESSING · OVERVIEW
Idea: the six parts, one per beat (the screen notes' map card).
Layout: heading "इस lecture के छह हिस्से" (60 px red) at y 220. A 3×2 grid of white stamp-edged cards, each 500×300, x 140–1780, y 300–960: a red number badge "1"…"6" top-left and the part in Hindi (48 px, two lines max, English terms as they are). Card texts: 1 "DIGIPIN क्या है · कानून · बनाने वाले"; 2 "Code और उसकी जगह"; 3 "DIGIPIN, PIN code और पूरा पता"; 4 "Know Your DIGIPIN portal"; 5 "DHRUVA और Digital Address"; 6 "उपयोग · ULPIN · नए MTS की training".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | heading shown, six empty card outlines (light #ead9a8) |
| 3.16 | | — | card 1 fills, text `fade` (Part 1) |
| 10.46 | | — | card 2 fills, text `fade` (Part 2) |

## s007
Continues: s006 · Section label: DIGITAL ADDRESSING · OVERVIEW
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | cards 1–2 held |
| 2.74 | | — | card 3 fills, text `fade`; card 1 text to grey |
| 7.80 | | — | card 4 fills, text `fade`; card 2 text to grey |

## s008
Continues: s007 · Section label: DIGITAL ADDRESSING · OVERVIEW
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | cards 1–4 held |
| 0.36 | | — | card 5 fills, text `fade`; card 3 text to grey |
| 4.20 | | — | card 6 fills, text `fade`; card 4 text to grey |
| 7.38 | | — | `highlight` "ULPIN" in card 6 |
| 8.90 | | — | `underline` "MTS"; all held to the cut |

## s009
Continues: no · In: wipe from right · Section label: PART 1 · LAW AND PARTNERS
Idea: what DIGIPIN is, then the term Geo-coded. Component: key-term (left stamp card + right meaning card; drop the exam pill and the chain panel).
Layout: left red stamp card x 120–820, y 200–940 with "DIGIPIN" (110 px white) and three stacked chips under it (white, 48 px): "national", "open-source", "geo-coded addressing reference". Right white card x 880–1800, y 200–940: key term "Geo-coded" (88 px bold), "भू-कोडित" (52 px grey) under it, a rule, meaning "किसी जगह को उसकी geographical position से दिखाना" (48 px, two lines), and a small ink globe-pin icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left stamp card with "DIGIPIN" shown |
| 1.86 | | — | chip "national" `slide` up |
| 3.08 | | — | chip "open-source" `slide` up |
| 4.36 | | — | chip "geo-coded addressing reference" `slide` up |
| 7.10 | | — | right card `fade`; "Geo-coded" `pop`, Hindi at 7.60 |
| 9.48 | | — | meaning `words`; `highlight` "geographical position" at 9.94 |

## s010
Continues: no · In: cut · Section label: PART 1 · LAW AND PARTNERS
Idea: 10 alphanumeric characters = letters + digits; about 4 m × 4 m.
Layout: top half: `digipin-code-stamp` x 300–1120, y 200–460 with the code; right of it a key-term block: "Alphanumeric characters" (60 px bold) and "अक्षरांकीय वर्ण" (46 px grey) at x 1180–1800. Two small brackets under the code: letters "J L L T" marked "अक्षर", digits marked "अंक". Bottom half: a strip of `digipin-grid-map` (cropped, x 300–1620, y 560–980) with the lit cell and ≈4 m labels.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | code stamp shown; map strip shown dim |
| 0.82 | | — | chip "10" on the stamp `pop`; key term `fade` at 0.98, Hindi 1.6 |
| 3.98 | | — | letters bracket `draw` + "अक्षर" |
| 4.96 | | — | digits bracket `draw` + "अंक" |
| 7.58 | | — | map strip brightens; #lit-cell `fade`; "≈ 4 m" `draw` top |
| 8.98 | | — | "≈ 4 m" side `draw` |

## s011
Continues: no · In: fade · Section label: PART 1 · LAW AND PARTNERS
Idea: where it helps: the written address tells name, building, lane, area; but many places have no house number. Photo: indian-village-lane, a framed cut-out at right, x 1000–1800, y 260–860, tilted −1.5°, credit beneath.
Layout: left: `domestic-envelope` scale 1.05, x 120–920, y 300–720; its lines lettered "नाम", "building", "गली", "इलाका". Question at top "ये काम कहाँ आता है?" (56 px red, y 220).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | question and envelope shown |
| 4.54 | | — | "नाम" `type` |
| 5.28 | | — | "building" `type` |
| 5.96 | | — | "गली" `type` |
| 6.68 | | — | "इलाका" `type` |
| 8.30 | | — | photo `slide` from right; caption "मकान नंबर नहीं" (48 px) under it at 9.44 |
If the photo is missing: `village-lane-strip` at the right instead.

## s012
Continues: s011 · Section label: PART 1 · LAW AND PARTNERS
Idea: three everyday problems, one per sentence, as Hindi chips stacked over the envelope area (the envelope fades to grey 30%).
Layout: three white chips with a slate warning icon, x 120–940, y 300 / 480 / 660 (each 160 tall): "एक गली का नाम, दो जगह", "पता पढ़कर समझना मुश्किल", "गाँव और दूर के इलाके: रोज़ की बात". Photo stays right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | s011 held; envelope dims |
| 0.38 | | — | chip 1 `slide` from left |
| 3.42 | | — | chip 2 `slide` from left |
| 6.04 | | — | chip 3 `slide` from left |
| 6.04 | slow push 1.04 toward photo | — | |

## s013
Continues: no · In: cut · Section label: PART 1 · LAW AND PARTNERS
Idea: "behind the temple, the neem house": a new postman counts neem trees. Drawn (no person): the address as a handwritten card and the lane with numbered trees.
Layout: top: a white note card x 360–1560, y 190–330 with "मंदिर के पीछे, नीम वाला घर" (56 px, Caveat-like ink). Below: `village-lane-strip` x 140–1780, y 420–880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | lane shown, note card empty |
| 1.62 | | — | note text `type` (cps 14) |
| 4.70 | | — | small grey label "नया postman" with a parcel icon at the lane's left end `pop` |
| 7.00 | | — | number badges "1"…"5" `pop` over #tree-1…#tree-5 (stagger 0.25) |
| 8.20 | | — | a slate "?" `pop` above the lane |

## s014
Continues: s013 · Section label: PART 1 · LAW AND PARTNERS
Idea: DIGIPIN gives that place an exact mark; then "now, the law". Sub-shots: #lane (0), #law (6.80).
#lane: the s013 frame; a grid of cells draws over the lane and one cell over #neem-house lights yellow with the code stamp (scale 0.55) above it.
#law: a red perforated stamp card centred, x 560–1360, y 300–820: "Post Office Act, 2023" (64 px white), "डाकघर अधिनियम, 2023" (44 px pale yellow), then "Section 5" (110 px white).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #lane: badges and "?" `out` 0.3 s, grid `draw` (dur 1.2) |
| 3.50 | | — | lit cell over the neem house `fade`; code stamp `pop` (सटीक) |
| 6.80 | | — | cut to #law: card shown with its Act lines |
| 7.96 | | — | Act name `highlight` |
| 10.54 | | — | "Section 5" `stamp` |

## s015
Continues: no · In: cut · Section label: PART 1 · LAW AND PARTNERS
Idea: Section 5(1): the Central Government sets addressing standards. Law key-fact card (rule-card component moulded: left stamp badge "SECTION · धारा 5(1)", right white document card with a list instead of quoted text).
Layout: left stamp x 120–620, y 200–860 ("5(1)" 120 px). Right document card x 680–1800, y 200–860: heading "Central Government" (64 px red) with "को power" (48 px), then three keyword rows (52 px) "addressing standards", "address identifiers", "postcodes"; source grey at y 900 "Post Office Act, 2023 · Section 5(1)"; gist line at y 960 "सार (gist): पता लिखने के मानक केंद्र सरकार तय करती है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | stamp badge and empty document card shown |
| 0.00 | | — | heading `fade` (Central Government) |
| 3.82 | | — | row "addressing standards" `slide` up; `highlight` at 5.04 |
| 7.46 | | — | small grey note "item पर पता कैसे लिखें" `fade` under row 1 |
| 10.00 | | — | row "address identifiers" `slide` up |

## s016
Continues: s015 · Section label: PART 1 · LAW AND PARTNERS
Idea: third row; then Section 5(2): what a postcode can be made of. Sub-shots: #s51 (0), #s52 (3.34).
#s52: stamp badge now "5(2)"; document card heading "Postcode / पोस्टकोड"; four chips in a 2×2 grid (white, 56 px): "digits", "letters", "digital code", "इनका मेल".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #s51 held |
| 0.54 | | — | row "postcodes" `slide` up |
| 3.34 | | — | cut to #s52: badge and heading shown; source "Section 5(2)" |
| 7.16 | | — | chip "digits" `pop` |
| 7.96 | | — | chip "letters" `pop`; `highlight` it |
| 9.08 | | — | chip "digital code" `pop` |
| 10.54 | | — | chip "इनका मेल" `pop` |

## s017
Continues: s016 · Section label: PART 1 · LAW AND PARTNERS
Idea: what a postcode does; then the first exam trap. Sub-shots: #s52 (0), #trap (8.02). Component: exam-trap (banner + one card; drop the second card and stamps).
#s52 adds two lines under the chips: "geographical area या location पहचानता है" and "sorting, delivery में मदद".
#trap: red banner y 200–420 "EXAM TRAP · परीक्षा का जाल"; white card below x 260–1660, y 480–880 with the option text "postcode केवल अंकों का होता है" (60 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | line 1 `fade` (geographical area) |
| 4.52 | | — | line 2 `fade` (sorting) |
| 8.02 | | — | cut to #trap: banner shown |
| 10.52 | | — | option card `slide` up, text `type` from 11.16 |

## s018
Continues: s017 · Section label: PART 1 · LAW AND PARTNERS
Idea: "...then wrong." Then Post Office Rules 2024. Sub-shots: #trap (0), #rules (2.60).
#rules: left stamp "Post Office Rules, 2024" / "डाकघर नियम, 2024" (x 120–720); right white card x 780–1800 headed "Post Office की सेवाएँ" with a list of four grey placeholder bars (a list, unlabelled) and room for a highlighted row.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | `strike` (slate) "केवल अंकों" in the option |
| 1.66 | | — | slate cross `draw` beside it, label "गलत" (slate) |
| 2.60 | | — | cut to #rules: stamp shown |
| 5.54 | | — | right card `fade`; heading `type` |
| 7.26 | | — | grey list bars `reveal` from top |

## s019
Continues: s018 · Section label: PART 1 · LAW AND PARTNERS
Idea: addressing identifiers and postcodes are in that list (Rule 3(h)); then Rule 11 and the Director General. Sub-shots: #rules (0), #r11 (4.90).
#rules: a fifth row "addressing identifiers और postcodes" (52 px) on a yellow band; source "Post Office Rules, 2024 · Rule 3(h)".
#r11: left stamp badge "RULE · नियम 11"; right card heading "Director General" (72 px red), "महानिदेशक" (48 px grey).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row text `type`; `highlight` row at 1.78 |
| 2.62 | | — | source line `fade` |
| 4.90 | | — | cut to #r11: badge `stamp` |
| 6.10 | | — | "Director General" `pop`; Hindi at 6.70 |

## s020
Continues: s019 · Section label: PART 1 · LAW AND PARTNERS
Idea: Rule 11(1), 11(2): the DG's work, as verb rows.
Layout (#r11): under the heading, rows (52 px) with small ink icons: "regulations से addressing standards बताते हैं"; "addressing identifiers और postcodes को manage करते हैं"; "allot करते हैं". Source "Post Office Rules, 2024 · Rule 11(1), 11(2)".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #r11 held |
| 1.26 | | — | row 1 `slide` up; `highlight` "addressing standards" at 2.62 |
| 5.06 | | — | row 2 `slide` up |
| 9.64 | | — | row 3 `slide` up; source `fade` |

## s021
Continues: s020 · Section label: PART 1 · LAW AND PARTNERS
Idea: publish; then the clear difference. Sub-shots: #r11 (0), #split (3.66).
#split: two white cards side by side, x 120–940 and 980–1800, y 240–900, a dark "≠" disc between. Left header band red "Act · Section 5"; right header band yellow "Rules · Rule 11".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 4 "postcodes / PIN codes publish करते हैं" `slide` up |
| 3.66 | | — | cut to #split: both header bands shown |
| 5.90 | | — | left card: "Central Government" (60 px) `pop` |
| 8.04 | | — | left: "standards तय करने की power" (48 px) `fade`; `highlight` "power" at 9.62 |

## s022
Continues: s021 · Section label: PART 1 · LAW AND PARTNERS
Idea: payoff "Power: Central Government · काम: Director General"; then who made DIGIPIN. Sub-shots: #split (0), #makers (8.38).
#makers: centre top a red stamp card "Department of Posts" (64 px) at y 220–420; two empty white partner cards below at x 160–900 and 1020–1760, y 560–900 joined to it by ink lines.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | right card: "Director General" `pop` |
| 2.20 | | — | right: "काम बताते हैं" `fade` |
| 3.44 | | — | payoff bar under both cards `slide` up: "Power: Central Government · काम: Director General" (52 px); `highlight` "Power" 3.44, "काम" 5.66 |
| 8.38 | | — | cut to #makers: heading "DIGIPIN किसने बनाया?" (56 px red) |
| 11.08 | | — | DoP card `pop` |

## s023
Continues: s022 · Section label: PART 1 · LAW AND PARTNERS
Idea: the two partner institutions. Key terms: NRSC (ISRO) / राष्ट्रीय सुदूर संवेदन केंद्र.
Layout (#makers): left card: "IIT Hyderabad" (64 px bold), "Indian Institute of Technology Hyderabad" (44 px grey, two lines). Right card: "NRSC" (88 px bold), "National Remote Sensing Centre" (44 px), "राष्ट्रीय सुदूर संवेदन केंद्र" (44 px grey).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | links from DoP `draw` to both cards (दो संस्थाओं) |
| 2.58 | | — | "IIT Hyderabad" `pop` |
| 4.52 | | — | full name `words` |
| 8.80 | | — | right: "National Remote Sensing Centre" `words` |
| 11.72 | | — | "NRSC" `pop`; Hindi `fade` at 12.4 |

## s024
Continues: s023 · Section label: PART 1 · LAW AND PARTNERS
Idea: NRSC is a centre of ISRO; trap: don't count them as two partners.
Layout: around the right card an outer sand panel draws (x 990–1790, y 520–960) labelled "ISRO" at its top (56 px), so NRSC sits inside it. A red trap ribbon "EXAM TRAP · परीक्षा का जाल" slides over the heading at y 180–260; the wrong count sits as a line in the left half, under the IIT card, y 920–990.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | `pulse` NRSC |
| 1.78 | | — | ISRO panel `draw`, label `fade` |
| 3.62 | | — | trap ribbon `slide` down over the heading |
| 5.82 | | — | the wrong-count line "NRSC + ISRO = 2 partners" (52 px) `fade` |
| 8.10 | | — | `strike` it (slate), slate cross `draw` at 10.0 |

## s025
Continues: no · In: cut · Section label: PART 1 · LAW AND PARTNERS
Idea: the partners are two; the beta announcement names IIT Hyderabad.
Layout: heading "Partners: दो" (64 px red) at y 230. Two stamp-edged chips side by side, x 260–900 and 1020–1660, y 330–560: "IIT Hyderabad" and "ISRO का NRSC". Below at y 640–960: a small white notice card "Beta version की announcement" with "IIT Hyderabad" highlighted inside.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | heading shown |
| 1.80 | | — | chip 1 `pop` |
| 3.66 | | — | chip 2 `pop` |
| 5.78 | | — | notice card `slide` up with its title |
| 7.84 | | — | "IIT Hyderabad" in it `fade`; `highlight` at 8.38 |

## s026
Continues: s025 · Section label: PART 1 · LAW AND PARTNERS
Idea: NRSC and ISRO named from March 2025; on 29 August 2025, another partnership.
Layout: a `date-postmark` "March 2025" stamps on chip 2's corner; a second `date-postmark` "29 August 2025" at right x 1460–1780, y 640–960 beside a new empty dashed chip "+ partnership".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | `pulse` chip 2 |
| 2.18 | | — | postmark "March 2025" `stamp` on chip 2 |
| 4.94 | | — | postmark "29 August 2025" `stamp` |
| 8.74 | | — | dashed chip "+ partnership" `draw` |

## s027
Continues: no · In: cut · Section label: PART 1 · LAW AND PARTNERS
Idea: MapmyIndia Mappls: mapping and application; base maps for Know Your DIGIPIN.
Layout: left a sand stamp card x 120–760, y 220–880: "MapmyIndia" (64 px bold), "Mappls" (56 px), small `date-postmark` "29 August 2025" at its foot (carried). Right: a role list x 840–1800: chips "mapping", "application"; then a strip "Know Your DIGIPIN → base maps" with a small map-tile icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left card with "MapmyIndia" shown |
| 1.38 | | — | "Mappls" `pop` |
| 3.50 | | — | chip "mapping" `pop` |
| 4.40 | | — | chip "application" `pop` |
| 5.86 | | — | strip `slide` from right; map tile `pop` at 8.34 |

## s028
Continues: s027 · Section label: PART 1 · LAW AND PARTNERS
Idea: two more roles: DIGIPIN search and navigation in the Mappls app; DIGIPINs for its database addresses.
Layout: two more rows under the strip (52 px) with icons: a magnifier + arrow "Mappls app: DIGIPIN से search, navigation"; a stacked-database icon "database के पतों को DIGIPIN".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | s027 held; earlier chips fade to grey |
| 3.08 | | — | row 1 `slide` up |
| 6.00 | | — | row 2 `slide` up |
| 7.54 | | — | small code tag "39J-49L-L8T4" `pop` beside the database icon |

## s029
Continues: no · In: cut · Section label: PART 1 · LAW AND PARTNERS
Idea: MapmyIndia is not a partner that made DIGIPIN; it is a maps-and-app partner. Two columns.
Layout: left white card x 120–940, y 220–900 "DIGIPIN बनाने वाले" listing "Department of Posts", "IIT Hyderabad", "ISRO का NRSC" (green ticks). Right card x 980–1800 "maps और app का साथी" with "MapmyIndia Mappls".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left card with its three names shown |
| 0.28 | | — | "MapmyIndia" chip appears at the bottom of the left card `pop` |
| 4.62 | | — | `strike` it (slate) + slate cross |
| 5.34 | | — | right card `fade`; "MapmyIndia Mappls" `slide` in; `highlight` "maps" 5.68, "app" 6.58 |

## s030
Continues: no · In: wipe from right · Section label: PART 2 · THE CODE
Idea: the code's format and meaning are in the DIGIPIN Technical Document; beta on 19 July 2024.
Layout: a white document card x 160–1100, y 220–900 with a red top edge: "DIGIPIN Technical Document" (60 px Georgia), two grey lines "format", "geographical मतलब" (48 px). Right: `date-postmark` x 1260–1620, y 260–620 for "Beta · 19 July 2024"; space below it for the second postmark.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | document card shown, its title faint |
| 0.48 | | — | line "format" `fade` |
| 1.68 | | — | line "geographical मतलब" `fade` |
| 4.58 | | — | title darkens; `underline` |
| 7.84 | | — | postmark "Beta · 19 July 2024" `stamp` |

## s031
Continues: s030 · Section label: PART 2 · THE CODE
Idea: final version March 2025 (Sub-shot #doc 0); then latitude (Sub-shot #globe 3.38).
#doc: second `date-postmark` "Final · March 2025" at x 1300–1660, y 640–960.
#globe: `globe-lat-long` x 160–800, y 230–870. Right: two key-term rows x 900–1800: "Latitude" (72 px bold) / "अक्षांश" (48 px grey) at y 320–460; "Longitude" / "देशांतर" at y 560–700 (later). Meaning lines under each (46 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #doc held |
| 1.26 | | — | postmark "Final · March 2025" `stamp` |
| 3.38 | | — | cut to #globe: globe shown |
| 4.04 | | — | "Latitude" `pop`, Hindi `fade` |
| 5.16 | | — | "Longitude" `pop`, Hindi `fade` |
| 7.68 | | — | #equator `draw`; meaning "Equator से उत्तर या दक्षिण" `fade` under Latitude at 8.48 |

## s032
Continues: s031 · Section label: PART 2 · THE CODE
Idea: longitude from the Prime Meridian; every small area has its own 10-character reference.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #globe held |
| 0.98 | | — | #meridian `draw`; meaning "Prime Meridian से पूरब या पश्चिम" `fade` at 2.12 |
| 4.82 | {on: '#point', zoom 1.3} slow | — | #point `pulse` |
| 5.62 | | — | small grid cell (lit) `pop` beside the point with tag "10 character reference" (44 px) at 6.76 |

## s033
Continues: no · In: cut · Section label: PART 2 · THE CODE
Idea: coordinates → code and code → place: two ways to name one small place.
Layout: left card "Coordinates" (64 px) with two grey placeholder rows "latitude", "longitude" (no invented numbers), x 120–760, y 300–760. Right: `digipin-code-stamp` scale 0.8 at x 1140–1800, y 380–590. Between: a red arrow top (left → right) and an ink arrow bottom (right → left). Under them a small lit grid cell icon at x 960, y 840.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | coordinates card shown |
| 1.00 | | — | top arrow `draw`; stamp `pop` |
| 2.64 | | — | bottom arrow `draw` back; lit cell icon `pop` at 4.08 (जगह) |
| 5.70 | | — | caption bar at y 900: "एक ही छोटी जगह, दो तरीके" (52 px) `fade` at 9.30 |

## s034
Continues: no · In: cut · Section label: PART 2 · THE CODE
Idea: size: a Level-10 cell is about 3.8 m × 3.8 m.
Layout: `digipin-grid-map` cropped and zoomed so one cell is large: the lit cell x 560–1100, y 300–840, its neighbours faint. Right: a white stamp-edged size card x 1200–1800, y 300–760: "Level-10 cell" (56 px bold), "≈ 3.8 m × 3.8 m" (72 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | heading "size" (56 px red) at y 220; cell shown |
| 1.22 | | — | size card `fade`, "Level-10 cell" `type` |
| 2.98 | | — | dimension line on the cell's top `draw` + "3.8 m" |
| 5.06 | | — | dimension line down the side `draw` + "3.8 m"; card value "≈ 3.8 m × 3.8 m" `fade` |
| 7.96 | | — | small arrow "round" `draw` downward under the value |

## s035
Continues: s034 · Section label: PART 2 · THE CODE
Idea: rounded to about 4 m × 4 m; approximate; the area's size, not a promise of phone accuracy.
Layout: under the card value: "→ ≈ 4 m × 4 m" (80 px, amber band). Bottom strip y 860–980: a small phone icon with the line "phone की accuracy का वादा" (48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | "≈ 4 m × 4 m" `pop`, `highlight` (yellow) |
| 4.08 | | — | grey pill "approximate" `pop` |
| 6.54 | | — | `pulse` #lit-cell (area का size) |
| 8.12 | | — | phone strip `fade`; at 9.62 `strike` (slate) the whole line, slate cross `draw` |

## s036
Continues: no · In: cut · Section label: PART 2 · THE CODE
Idea: DIGIPIN tells only the place: no name, phone number or personal data, so many people at one place can share one DIGIPIN.
Layout: left: code stamp (scale 0.7) x 120–700, y 260–440, with "सिर्फ जगह" (56 px) under it. Middle column x 760–1240: three slate chips "नाम", "phone number", "personal जानकारी", each crossed. Right: `digipin-grid-map` crop x 1300–1800, y 260–900 with the lit cell and three small envelope icons (each "एक घर") with lines all pointing to it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | stamp shown |
| 1.60 | | — | "सिर्फ जगह" `fade`; `underline` |
| 4.28 | | — | chip "नाम" `pop`; 4.84 "phone number"; 6.14 "personal जानकारी" |
| 7.26 | | — | slate crosses `draw` over the three (stagger 0.15) |
| 9.94 | | — | three envelope icons `pop` (stagger 0.2), lines `draw` to the cell |
| 12.30 | | — | label "एक DIGIPIN" `pop` over the cell |

## s037
Continues: no · In: cut · Section label: PART 2 · THE CODE
Idea: the approved set: 16 symbols in two rows.
Layout: heading "Approved set: 16 symbols" (60 px red) at y 230. Two rows of 8 white stamp tiles (each 160×160, 96 px Inter), x 250–1670: row 1 y 360 "2 3 4 5 6 7 8 9"; row 2 y 600 "C F J K L M P T". Row labels at left: "digits" / "letters" (44 px grey). Count badge "16" at right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | heading shown; 16 empty tile outlines |
| 2.50 | | — | badge "16" `pop` |
| 5.42 | | — | row 1 tiles fill and letter (stagger 0.12); label "digits" |
| 6.16 | | — | `highlight` "2", 6.86 `highlight` "9" (2 से 9) |
| 8.64 | | — | row 2 tiles fill and letter (stagger 0.12); label "letters" |

## s038
Continues: s037 · Section label: PART 2 · THE CODE
Idea: exactly 10 characters from this set, shown in groups of 3, 3, 4.
Layout: under the rows at y 800–960: ten empty slots in a row, grouped 3 · 3 · 4 with gaps, x 330–1590.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | s037 held |
| 2.30 | | — | ten slots `pop` (stagger 0.06); "10" tag `pop` at 2.82 |
| 4.96 | | — | bracket under first 3 slots `draw` + "3" |
| 5.56 | | — | bracket under next 3 `draw` + "3" |
| 6.28 | | — | bracket under last 4 `draw` + "4" |

## s039
Continues: no · In: cut · Section label: PART 2 · THE CODE
Idea: the sample 39J-49L-L8T4; the sample encoder puts a hyphen after the 3rd and 6th character.
Layout: `digipin-code-stamp` scale 1.6 centred, x 300–1620, y 300–720, code at 150 px built group by group. Brackets "3 · 3 · 4" under it at y 780. Caption at y 900: "Sample encoder: तीसरे और छठे character के बाद hyphen" (48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | stamp shown, window empty |
| 0.52 | | — | "39J" `fade` |
| 1.90 | | — | "49L" `fade` |
| 3.40 | | — | "L8T4" `fade` |
| 5.36 | | — | caption `fade` |
| 8.80 | | — | both hyphens `highlight` (yellow, stagger 0.3); brackets `draw` |

## s040
Continues: no · In: wipe from right · Section label: PART 2 · THE CODE
Idea: the part's biggest trap. Component: exam-trap (banner, two cards: the tricky one with a yellow border).
Layout: banner y 190–380 "EXAM TRAP · परीक्षा का जाल" and "इस part का सबसे बड़ा trap". Two cards y 440–900: left "DIGIPIN = अक्षर + अंक" with the code "39J-49L-L8T4" (letters underlined amber); right (yellow border) option card "\"10 अंकों का code\"".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | banner shown |
| 2.44 | | — | left card `slide` up |
| 4.32 | | — | `underline` letters ("अक्षर") |
| 5.46 | | — | `highlight` digits ("अंक") |
| 7.00 | | — | right card `slide` up, text `type` |

## s041
Continues: s040 · Section label: PART 2 · THE CODE
Idea: "...then wrong": "10 alphanumeric ≠ 10 digits".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | `strike` (slate) the right card's text; slate cross `draw` |
| 0.14 | | — | bar at the bottom y 930 "10 alphanumeric ≠ 10 digits" `fade` (held to the cut) |

## s042
Continues: no · In: wipe from right · Section label: REVISION
Idea: recap of Parts 1 and 2. Component: recap-card (envelope with V flap, five rows: grow it to five rows of 120 px).
Layout: envelope card x 260–1660, y 190–1000; flap title "RECAP · दोहराव" and "Part 1 और 2"; wax seal "5". Rows (English term bold 52 px, Hindi 40→44 px beneath where needed, yellow fact pill right): 1 "DIGIPIN" pill "10 alphanumeric · ≈ 4 m × 4 m"; 2 "IIT Hyderabad + NRSC" pill "partners"; 3 "Central Government vs Director General" pill "power · काम"; 4 "latitude + longitude" pill "16 symbols · 3-3-4"; 5 "personal data" pill "नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope and flap shown |
| 5.60 | | — | row 1 term `fade` |
| 7.72 | | — | sub-line "Digital Postal Index Number" `words` |
| 10.12 | | — | pill "10 alphanumeric" part `pop` |

## s043
Continues: s042 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | pill completes "≈ 4 m × 4 m" `fade` |
| 1.78 | | — | row 1 green tick `draw` |
| 3.48 | | — | row 2 "Department of Posts" small grey line, then "IIT Hyderabad + NRSC" `fade` at 5.10 |
| 7.84 | | — | pill "ISRO का NRSC" `pop`; green tick `draw` |

## s044
Continues: s043 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 3 term `fade` (Central Government) |
| 4.18 | | — | "vs Director General" part `fade`; pill `pop`; tick `draw` at 5.10 |
| 5.98 | | — | row 4 "latitude + longitude" `fade` |
| 8.26 | | — | pill "16 symbols" `pop` |

## s045
Continues: s044 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | pill adds "3-3-4" `fade`; row 4 tick `draw` at 1.30 |
| 2.94 | | — | row 5 "personal data" `fade`, pill "नहीं" `pop` at 3.70 |
| 3.90 | | — | row 5 tick `draw`; envelope held to the cut |

## s046
Continues: no · In: wipe from right · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: PIN = Postal Index Number; 6 digits; started 1972; a postal area; sorting and routing. Component: pin-code (keep the six digit tiles; drop the four cards; keep the 1972 band).
Layout: key term top: "PIN = Postal Index Number" (72 px bold) and "डाक सूचकांक संख्या" (48 px grey), y 210–330. Six digit tiles (sample "110001" as in the component) y 400–620, x 400–1520. Below: two chips "postal area" and "sorting · routing" (52 px) y 700–820; cream band y 880–970 "PIN code · 1972".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | "PIN" shown |
| 0.98 | | — | "Postal Index Number" `words`; Hindi `fade` 2.2 |
| 3.10 | | — | six tiles `pop` (stagger 0.08) |
| 4.28 | | — | band "PIN code · 1972" `slide` up |
| 7.38 | | — | chip "postal area" `pop` |
| 9.74 | | — | chip "sorting · routing" `pop` |

## s047
Continues: no · In: cut · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: DIGIPIN is a very small place inside that area; then the table intro. Sub-shots: #area (0), #table (6.82).
#area: `digipin-grid-map` x 260–1660, y 190–990 with #area-outline (dashed red) round most cells, tag "PIN code area"; the lit cell inside.
#table: `table-card` x 140–1780, y 200–900 (drawn shorter: header + 4 rows of 150 px), header "" | "PIN code" | "DIGIPIN" (60 px white). Row labels column x 160–560.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #area: map shown; #area-outline `draw` with tag |
| 2.92 | {on: '#lit-cell', zoom 1.35} | — | |
| 4.42 | | — | #lit-cell `fade`, `pulse` at 4.88 (बहुत छोटी जगह) |
| 6.82 | | — | cut to #table: card with header shown |
| 9.66 | | — | four empty row label slots with numbers 1–4 `fade` |

## s048
Continues: s047 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: row 1 रूप, row 2 पहचान (left cell). Text: row labels Hindi 48 px; values 46–52 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 1 label "रूप" `fade` |
| 1.30 | | — | PIN cell "6 numerical digits" `fade` |
| 4.20 | | — | DIGIPIN cell "10 alphanumeric characters" `fade` |
| 6.90 | | — | row 2 label "पहचान" `fade` |
| 8.90 | | — | PIN cell "a broader postal area" `fade` |

## s049
Continues: s048 · Section label: PART 3 · PIN CODE AND ADDRESS
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 DIGIPIN cell "an approx. 4 m × 4 m location area" `fade` |
| 4.36 | | — | row 3 label "मुख्य काम" `fade` |
| 6.02 | | — | PIN cell "postal sorting and routing" `fade` |
| 9.16 | | — | DIGIPIN cell "precise geographical identification" `fade` |

## s050
Continues: s049 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: row 4; one-second still hold; then houses in one mohalla share a PIN code. Sub-shots: #table (0), #mohalla (7.62).
#mohalla: `digipin-grid-map` x 160–1760, y 190–990 with #area-outline and five small house icons on five different cells; a red tag "PIN code: एक" over the outline.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 4 label "पूरे पते से रिश्ता" `fade` |
| 2.52 | | — | PIN cell "identifies the postal area" `fade` |
| 5.14 | | — | DIGIPIN cell "adds geographical precision" `fade`; footer "PIN code · 1972"; still hold to 7.62 |
| 7.62 | | — | cut to #mohalla: map with outline shown |
| 9.00 | | — | five house icons `pop` (stagger 0.15) |
| 10.20 | | — | tag "PIN code: एक" `pop` |

## s051
Continues: s050 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: but their DIGIPINs can differ; DIGIPIN is a companion of the PIN code and written address, not a replacement; then "an important property".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | each house's cell lights yellow (stagger 0.12); small code tags (grey placeholder bars, no invented codes) `pop` |
| 1.74 | | — | label "DIGIPIN: अलग-अलग" `pop` |
| 3.48 | | — | bottom bar y 900–990 `slide` up: "DIGIPIN = PIN code + लिखे पते का साथी" (52 px) |
| 7.98 | | — | second line in the bar `fade`: "जगह नहीं लेता"; `underline` "नहीं" at 8.74 |

## s052
Continues: no · In: cut · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: the reference doesn't change; it doesn't depend on land use or buildings; names may change.
Layout: `digipin-grid-map` x 120–1100, y 200–980 with the lit cell and the code stamp (scale 0.5) pinned above it. Right column x 1160–1800: a heading "reference बदलता नहीं" (60 px red); below, four name tags (white, 48 px) stacked: "सड़क", "मोहल्ला", "शहर", "State", each with a grey name bar.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | map, cell and stamp shown; heading `fade` |
| 3.80 | | — | grey strip "ज़मीन का इस्तेमाल, buildings: निर्भर नहीं" `fade` at y 940 |
| 8.02 | | — | tag "सड़क" `pop` |
| 8.92 | | — | tag "मोहल्ला" `pop` |
| 9.80 | | — | tag "शहर" `pop` |
| 10.90 | | — | tag "State" `pop`; 11.72 each tag's name bar `swap` to a new bar (stagger 0.1) |

## s053
Continues: s052 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: the same place keeps its DIGIPIN; even if the roads change or a new building comes up.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | `pulse` the code stamp; green tick `draw` beside the heading at 3.52 ("वही") |
| 4.78 | | — | two new road lines `draw` across the map (sand, dashed) |
| 7.46 | | — | a small new building icon `pop` on the lit cell's neighbour |

## s054
Continues: s053 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: still unchanged; but someone who moves uses the new place's DIGIPIN. Drawn as a parcel tag moving between cells (no person).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | green tick `pulse` |
| 2.04 | | — | a small house icon on the lit cell; a dashed ink arrow `draw` from it to another cell far right (दूसरी जगह) |
| 5.28 | | — | the far cell lights yellow; a second code tag "नई जगह का DIGIPIN" (44 px) `pop` above it |

## s055
Continues: no · In: cut · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: the code belongs to the place, not the person; floors don't change it.
Layout: top line y 220: "Code जगह का है, व्यक्ति का नहीं" (60 px; "जगह" green-ticked, "व्यक्ति" slate). Left: `apartment-floors-building` x 300–820, y 300–980 standing on a ground strip that shows one lit cell under it. Right x 1000–1800: code stamp scale 0.6 and labels.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | top line `fade` (Code) |
| 1.40 | | — | `strike` (slate) "व्यक्ति का" |
| 3.24 | | — | building `pop`; ground cell lit `fade` |
| 4.00 | | — | code stamp `slide` from right; line to the cell `draw` |
| 7.42 | | — | `pulse` the lit cell (ठीक ऊपर) |

## s056
Continues: s055 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: families on floors 2 and 3 above the same place have the same DIGIPIN. Photo: apartment-building-india, a small cut-out (x 1460–1800, y 560–960, tilted 1.5°) beside the code, credit beneath; if missing, nothing replaces it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | tag "Floor 2" `pop` at #floor-2 |
| 0.98 | | — | tag "Floor 3" `pop` at #floor-3 |
| 3.68 | | — | arrows from both tags `draw` to the one code stamp |
| 5.56 | | — | photo `slide` from right |
| 7.62 | | — | caption at y 960 "एक जगह, एक DIGIPIN; पता अलग" `fade` |

## s057
Continues: s056 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: names, flat number and floor make the written addresses differ; the reverse: one big campus can span several DIGIPINs. Sub-shots: #floors (0), #campus (6.08).
#floors adds two small envelope cards beside the floor tags with lines "नाम · flat number · floor".
#campus: `digipin-grid-map` x 160–1760, y 190–990 with a big campus outline (green-grey) covering six cells and three campus buildings.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | two envelope cards `pop`; lines `type` from 0.56 |
| 4.74 | | — | `highlight` "flat number · floor" on both |
| 6.08 | | — | cut to #campus: map with campus outline shown; heading "उल्टा भी सच" (56 px red) |
| 8.14 | | — | campus buildings `pop` (stagger 0.2) |
| 9.26 | | — | their three cells light yellow (stagger 0.2) |

## s058
Continues: s057 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: different DIGIPINs; so the full address stays necessary; then Post Office Regulations 2024. Sub-shots: #campus (0), #reg (6.00).
#reg: left `regulations-book` scale 1.4 at x 160–580, y 300–860, title panel lettered "Post Office Regulations, 2024". Right white document card x 680–1800, y 220–900: heading "Domestic address" (64 px red), four empty rows.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | three grey code tags `pop` on the campus cells |
| 3.38 | | — | bottom bar "पूरा पता ज़रूरी" (56 px) `slide` up |
| 6.00 | | — | cut to #reg: book shown |
| 7.16 | | — | `pulse` the book |
| 8.88 | | — | document card `fade`; heading `type` |

## s059
Continues: s058 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: the parts of a domestic address; DIGIPIN doesn't tell the resident or floor.
Layout: rows (52 px) with icons: "house / building", "apartment", "floor", "+ PIN code / postcode"; source grey "Post Office Regulations, 2024 · Reg. 18(2)"; gist "सार (gist): पते में मकान, apartment, floor और PIN code".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | rows region shown |
| 1.76 | | — | row "house / building" `slide` up |
| 3.22 | | — | row "apartment" `slide` up |
| 4.24 | | — | row "floor" `slide` up |
| 6.42 | | — | row "+ PIN code / postcode" `slide` up; source and gist `fade` 7.6 |
| 8.44 | | — | small code stamp (scale 0.4) `pop` bottom-right of the card |

## s060
Continues: s059 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: DIGIPIN doesn't tell whose article it is or which floor; then booking needs two things. Sub-shots: #reg (0), #booking (4.31).
#booking: a white card x 260–1660, y 200–940: heading "Postal booking में DIGIPIN" (60 px red), "दो शर्तें"; two rows with empty tick boxes: 1 "DoP systems में जुड़ना" with `system-screen-icon` scale 0.4; 2 "official घोषणा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | beside the stamp, two slate chips "निवासी?" and "floor?" `pop` (0.66, 3.16) |
| 4.31 | | — | cut to #booking: heading shown |
| 8.25 | | — | "दो शर्तें" `fade` |
| 10.23 | | — | row 1 `slide` up; icon `pop` at 12.79 |

## s061
Continues: s060 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: second condition; release alone doesn't allow booking; nor does appearing in a navigation app.
Layout: under the rows: a red-ringed card "Release ≠ booking की इजाज़त" (56 px); a small phone-with-arrow icon chip "navigation app" to its right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 `slide` up (official घोषणा) |
| 3.06 | | — | "Release" `fade`; "≠ booking की इजाज़त" `fade` at 5.56 |
| 7.80 | | — | chip "navigation app" `pop`; slate cross `draw` at 9.82 |

## s062
Continues: s061 · Section label: PART 3 · PIN CODE AND ADDRESS
Idea: so keep giving the full postal address and PIN code; the trap: release and booking permission. 
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | green bar at the bottom `slide` up: "Booking: पूरा postal address + PIN code" (52 px) |
| 2.94 | | — | `highlight` "PIN code" |
| 4.16 | | — | red trap ribbon "EXAM TRAP · परीक्षा का जाल" `slide` down over the heading |
| 6.44 | | — | `underline` "Release" and, at 7.62, "booking की इजाज़त" in the ≠ card |

## s063
Continues: s062 · Section label: PART 3 · PIN CODE AND ADDRESS
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | `pulse` the "≠" sign |
| 1.04 | | — | label "दो अलग बातें" (52 px) `fade` under the card; held to the cut |

## s064
Continues: no · In: wipe from right · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: Know Your DIGIPIN is the Department of Posts' public web application: it gives a place's DIGIPIN.
Layout: left `phone-map-screen` x 200–640, y 180–1040 (scale 1). Right x 760–1800: "Know Your DIGIPIN" (80 px bold) at y 300; chips "Department of Posts" and "public web application" (48 px) at y 440–560; `browser-window-icon` scale 0.7 at x 1300–1660, y 640–890.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | phone shown with its map; title `fade` |
| 1.46 | | — | chip "Department of Posts" `pop` |
| 3.48 | | — | chip "public web application" `pop`; browser icon `pop` at 4.34 |
| 6.46 | | — | #pin on the phone `pop` |
| 7.02 | | — | the code bar's text "39J-49L-L8T4" `type` |

## s065
Continues: s064 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: and finds a code's place; the method is in the Operational Guide.
Layout: a white document card (Georgia) replaces the browser icon area at x 1000–1800, y 620–960: "Operational Guide on Know Your DIGIPIN Portal" (44 px Georgia, two lines).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | small ink arrow from the code bar back to #pin `draw` (code की जगह) |
| 1.14 | | — | `pulse` #pin |
| 3.60 | | — | browser icon `out`; document card `slide` up, title `fade` |

## s066
Continues: no · In: cut · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: two dates that confuse in exams: the DIGIPIN system launched 7 March 2025. Component: timeline (two events only, no caption band).
Layout: heading "दो तारीखें" (60 px red) y 220. A cream track y 560 x 200–1720. Event 1 at x 560: `date-postmark` "7 March 2025" above the track (y 280–520) and a white card below "DIGIPIN system" (52 px); event 2 slot at x 1360 empty.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | heading and empty track shown |
| 1.86 | | — | small slate "exam में उलझाती" tag `fade` beside the heading |
| 3.64 | | — | card "DIGIPIN system" `slide` up |
| 6.00 | | — | track fills red to event 1; postmark `stamp` |

## s067
Continues: s066 · Section label: PART 4 · KNOW YOUR DIGIPIN
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | card 2 `slide` up: "Know Your DIGIPIN" |
| 2.58 | | — | second line in card 2 "+ Know Your PIN Code" `fade` |
| 5.72 | | — | track fills to event 2; postmark "27 May 2025" `stamp` |
| 7.96 | | — | still hold (both dates) to the cut |

## s068
Continues: s067 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: system's date and portals' date differ; Know Your PIN Code gives a place's 6-digit PIN code. Sub-shots: #dates (0), #kypc (3.70).
#kypc: left `phone-map-screen` x 200–640 (as s064); right "Know Your PIN Code" (72 px bold); below an arrow "जगह → 6 digit PIN code" (52 px) and six empty digit tiles.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | label "अलग" under event 1 `pop` |
| 2.10 | | — | label "अलग" under event 2 `pop` |
| 3.70 | | — | cut to #kypc: phone and title shown |
| 5.28 | | — | arrow line `draw`, text `fade` |
| 6.50 | | — | six tiles `pop` (stagger 0.06) |

## s069
Continues: s068 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: it also takes accuracy feedback; then your current place's DIGIPIN in four steps. Component: step-list (four step cards; the last on cream with a green tick). Photo: phone-gps-map-pin, small cut-out at top right of #steps (x 1440–1800, y 200–460), credit beneath; if missing, drop it.
Sub-shots: #kypc (0), #steps (3.19).
#steps: title "अपनी जगह का DIGIPIN: 4 steps" (56 px red) y 220; four step cards x 160–1400, y 300 / 460 / 620 / 780 (each 140 tall), red badge numbers, Hindi 48 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | chip "feedback" `pop` under the tiles (1.38) |
| 3.19 | | — | cut to #steps: title shown, four empty card outlines |
| 4.95 | | — | photo `slide` from right |
| 8.65 | | — | step 1 card fills: "official India Post website से खोलें" `fade` |
| 11.83 | | — | `highlight` "official" |

## s070
Continues: s069 · Section label: PART 4 · KNOW YOUR DIGIPIN
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | step 2 card fills: "consent + location access" `fade`; step 1 text to grey |
| 1.38 | | — | `highlight` "consent" |
| 3.26 | | — | `highlight` "location access" |
| 6.78 | | — | small `accuracy-icons` #satellite (scale 0.5) `pop` at the card's right with "GNSS" (48 px bold) |

## s071
Continues: s070 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: GNSS = Global Navigation Satellite System (key term); step 3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | under "GNSS": "Global Navigation Satellite System" (44 px) `words` (from 1.18) |
| 3.76 | | — | step 3 card fills: "latitude, longitude → DIGIPIN + map"; step 2 text to grey |
| 5.46 | | — | `highlight` "latitude, longitude" |
| 8.74 | | — | `highlight` "DIGIPIN"; small map-pin icon `pop` at 10.14 |

## s072
Continues: s071 · Section label: PART 4 · KNOW YOUR DIGIPIN
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | step 4 card (cream, green tick badge) fills: "जगह और accuracy जाँचें"; step 3 text to grey |
| 1.60 | | — | `highlight` "जगह" |
| 4.24 | | — | chip "copy / share से पहले" `pop` at the card's right |
| 6.68 | | — | `highlight` "accuracy" |

## s073
Continues: no · In: cut · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: no login or sign-up needed to get a DIGIPIN; but location access is needed to get your place automatically.
Layout: left `phone-map-screen` x 200–640. Right: a big green pill "Login या sign-up नहीं" (60 px white on green) at y 300–420, x 760–1760; below, a white card y 560–860 "अपनी जगह अपने-आप पाने के लिए: location access" with a location-arrow icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | phone shown; code bar holds the code |
| 2.58 | | — | pill `pop`; green tick `draw` at 3.76 |
| 4.86 | | — | card `slide` up |
| 7.60 | | — | `highlight` "location access"; `pulse` #pin |

## s074
Continues: s073 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: no access → the automatic lookup can't take the device's coordinates; for another place, three ways.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | a slate cross `draw` on the location-arrow icon; line "automatic lookup: coordinates नहीं" (44 px slate) `fade` at 1.84 |
| 6.01 | | — | label "दूसरी जगह के लिए" (52 px red) `fade` under the card |
| 8.01 | | — | three numbered dots "1 2 3" `pop` (stagger 0.15) |

## s075
Continues: no · In: cut · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: three lookups, one per beat: Coordinates → DIGIPIN; DIGIPIN → place.
Layout: three wide white rows x 160–1760, y 240 / 480 / 720 (each 200 tall), each a flow "input → output" with an icon (coordinates card, code stamp mini, map pin). Row 1 "Coordinates → DIGIPIN"; row 2 "DIGIPIN → जगह"; row 3 "Map पर चुनी जगह → DIGIPIN".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 1 card `slide` up with "Coordinates" |
| 1.04 | | — | arrow `draw`, "DIGIPIN" `fade` |
| 3.90 | | — | grey sub-line "latitude + longitude डालिए → code" `fade` |
| 7.36 | | — | row 2 `slide` up "DIGIPIN"; arrow + "जगह" at 9.18 |
| 9.96 | | — | sub-line "सही code डालिए → जगह" `fade` |

## s076
Continues: s075 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: third lookup; the portal checks location and code format.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 3 `slide` up "Map पर चुनी जगह"; arrow + "DIGIPIN" at 3.66 |
| 2.58 | | — | sub-line "map पर mark कीजिए → code" `fade` |
| 5.00 | | — | strip at y 960 "Portal: location + code का format जाँचता है" (48 px) `fade` |
| 7.46 | | — | `highlight` "format" |

## s077
Continues: s076 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: a wrong entry: check it again; then seven more features in three groups. Sub-shots: #lookups (0), #features (3.14).
#features: heading "Operational Guide: 7 और सुविधाएँ" (56 px red); three group columns x 140–1780 (each 520 wide, cream panels y 320–960): group 1 "Save favourites", "Retrieve favourites"; group 2 "Read code aloud", "Generate QR code"; group 3 "Copy", "Share", "Submit feedback". Items 48 px bold English with small ink icons.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | slate chip "Entry गलत → दोबारा जाँचिए" `pop` over the strip |
| 3.14 | | — | cut to #features: heading and three empty panels shown |
| 5.00 | | — | badge "7" `pop` |
| 9.92 | | — | group 1 items `slide` up (stagger 0.3) |
| 11.38 | | — | group 2 items `slide` up (stagger 0.4) |

## s078
Continues: s077 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: group 3; then accuracy: the device reading's precision is separate; four causes. Sub-shots: #features (0), #accuracy (3.42).
#accuracy: heading "Device reading की सटीकता: अलग बात" (56 px red); `accuracy-icons` scale 1.1 across x 135–1785, y 400–664; label under each (44 px): "Satellite signal", "वातावरण", "hardware", "आस-पास की रुकावट", "गलत point".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | group 3 items `slide` up: Copy 0.50, Share 0.90, Submit feedback 2.24 |
| 3.42 | | — | cut to #accuracy: heading shown |
| 8.32 | | — | #satellite + label `pop` |
| 9.58 | | — | #atmosphere + label `pop` |
| 11.52 | | — | #hardware + label `pop` |

## s079
Continues: s078 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: surrounding obstructions; wrong map point → wrong place's code; then offline has two meanings. Sub-shots: #accuracy (0), #offline (7.87).
#offline: two cards side by side x 120–940 / 980–1800, y 260–920: left (sand header) "Offline", right (red header) "Internet"; heading "Offline: दो मतलब" (56 px red).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #obstruction + label `pop` |
| 3.48 | | — | #wrong-point + label `pop`; strip "गलत point → गलत जगह का code" (48 px) at 5.38 |
| 7.87 | | — | cut to #offline: heading and two headers shown |

## s080
Continues: s079 · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: the published method (conversion logic) can run offline when applied locally.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left card: small `phone-map-screen` (scale 0.35) `pop` |
| 3.78 | | — | row "conversion logic (local)" `slide` up; `highlight` "local" at 5.22 |
| 7.08 | | — | green tick `draw` by the row |

## s081
Continues: s080 · Section label: PART 4 · KNOW YOUR DIGIPIN
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left row 2 "code बताना" `slide` up; tick at 2.42 |
| 5.50 | | — | right card: `browser-window-icon` (scale 0.5) `pop`; row "portal खोलना" `slide` up |
| 7.20 | | — | right row 2 "online map" `slide` up |
| 9.24 | | — | `highlight` the "Internet" header |

## s082
Continues: no · In: cut · Section label: PART 4 · KNOW YOUR DIGIPIN
Idea: the part's last point: a DIGIPIN does not guarantee every postal service there.
Layout: a white closing card x 200–1720, y 240–900: heading "इस part की आख़िरी बात" (52 px grey) at top; main line "DIGIPIN ≠ हर postal service की guarantee" (64 px, two lines) in the middle; a lower slot for the maps line.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | card with heading shown |
| 2.78 | | — | "DIGIPIN" `fade` |
| 6.40 | | — | "≠ हर postal service की guarantee" `fade`; `underline` "guarantee" at 8.28 |

## s083
Continues: s082 · Section label: PART 4 · KNOW YOUR DIGIPIN
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | grey line under the main line "खास service: संबंधित postal authority से पक्का करें" (46 px) `fade` |
| 5.42 | | — | lower slot: small map icon + "Portal maps: सिर्फ जानकारी" (52 px) `slide` up |

## s084
Continues: s083 · Section label: PART 4 · KNOW YOUR DIGIPIN
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | beside the maps line, chip "legal reference" `pop` |
| 1.00 | | — | `strike` (slate) the chip; label "नहीं" (slate) `fade`; held to the cut |

## s085
Continues: no · In: wipe from right · Section label: REVISION
Idea: recap of Parts 3 and 4. Component: recap-card (as s042: same envelope, five rows).
Rows: 1 "PIN code" pill "6 digits · postal area"; 2 "सड़क का नाम · floor" pill "DIGIPIN नहीं बदलता"; 3 "Booking" pill "पूरा address + PIN code"; 4 "System vs portals" pill "अलग तारीख़ें" (no dates, as the brief says); 5 "GNSS" pill "Login नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope "RECAP · दोहराव · Part 3 और 4", seal "5" shown |
| 5.30 | | — | row 1 term `fade`; pill `pop` at 5.86 |
| 8.20 | | — | under row 1, grey line "DIGIPIN: साथी, …" `fade` |

## s086
Continues: s085 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 1 grey line completes "जगह नहीं लेता"; tick `draw` at 0.86 |
| 1.38 | | — | row 2 term `fade`; pill `pop` at 3.84; tick at 5.02 |
| 5.80 | | — | row 3 term `fade`; pill `pop` at 7.14; tick at 8.92 |

## s087
Continues: s086 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 4 term `fade`; pill `pop` at 3.04; tick at 5.06 |
| 5.58 | | — | row 5 pill "Login नहीं" `pop` |
| 6.88 | | — | row 5 term "GNSS" `fade`; grey "Global Navigation Satellite System" `words` at 8.88; tick at 10.98 |

## s088
Continues: no · In: wipe from right · Section label: PART 5 · DHRUVA
Idea: DHRUVA = Digital Hub for Reference and Unique Virtual Address; a DoP framework; national DPI for address management. Component: key-term (stamp card + meaning card; drop the chain).
Layout: left red stamp card x 120–820, y 200–940: "DHRUVA" (110 px white); full name (44 px white, four lines) under it; Hindi (44 px pale yellow, two lines) "संदर्भ और विशिष्ट आभासी पते के लिए डिजिटल केंद्र". Right white card x 880–1800: chip "Department of Posts का framework"; "Address management"; "national Digital Public Infrastructure".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | "DHRUVA" shown |
| 0.90 | | — | full name `words` (gap 0.35) |
| 4.00 | | — | Hindi `fade` |
| 5.18 | | — | right card `fade`; chip `pop` |
| 7.82 | | — | "Address management" `fade` |
| 9.48 | | — | "national Digital Public Infrastructure" `words` |

## s089
Continues: s088 · Section label: PART 5 · DHRUVA
Idea: = DPI; policy document 30 May 2025; then AaaS. Sub-shots: #dhruva (0), #aaas (6.31).
#aaas: key-term layout again: left stamp "AaaS" (120 px white), "Address as a Service", "सेवा के रूप में पता"; right meaning card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | "DPI" (72 px bold) + "डिजिटल सार्वजनिक अवसंरचना" (44 px grey) `pop` in the right card |
| 1.58 | | — | `date-postmark` "Policy document · 30 May 2025" `stamp` at the right card's foot |
| 6.31 | | — | cut to #aaas: left stamp shown, empty |
| 8.35 | | — | "Address as a Service" `words` |

## s090
Continues: s089 · Section label: PART 5 · DHRUVA
Idea: AaaS: services to manage address data, so people, government departments and private bodies can share and use it safely and easily.
Layout: right card: meaning "पते के data को manage करने की सेवाएँ" (48 px); three icon chips in a row: a person-outline icon (simple ink, no face) "लोग", a building "सरकारी विभाग", an office block "private संस्थाएँ"; a lock icon line "सुरक्षित · आसानी से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | s089 held |
| 2.36 | | — | "AaaS" `pop`; Hindi `fade` |
| 3.80 | | — | meaning `words` |
| 7.32 | | — | chip "लोग" `pop` |
| 8.76 | | — | chip "सरकारी विभाग" `pop` |
| 10.20 | | — | chip "private संस्थाएँ" `pop` |
| 12.32 | | — | lock line `fade` |

## s091
Continues: no · In: cut · Section label: PART 5 · DHRUVA
Idea: Interoperable: different systems work with one addressing framework; then DHRUVA's two layers. Sub-shots: #inter (0), #layers (9.37).
#inter: key term top "Interoperable" (80 px bold), "अंतरसंचालनीय" (48 px grey); below, three small `system-screen-icon` (scale 0.5) at x 400, 960, 1520, y 560–800, each joined by ink lines to one central framework bar (red, "एक addressing framework").
#layers: `dhruva-layer-stack` x 360–1560, y 260–900 with both faces blank; heading "DHRUVA: दो layers" (56 px red).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | key term card shown dim (the s090 sentence ends over it) |
| 2.22 | | — | key term darkens; Hindi `fade` |
| 4.38 | | — | three screens `pop` (stagger 0.2) |
| 6.16 | | — | framework bar `grow` (x); links `draw` |
| 9.37 | | — | cut to #layers: heading and the empty stack shown |

## s092
Continues: s091 · Section label: PART 5 · DHRUVA
Idea: layer 1: DIGIPIN layer, the foundation; layer 2: Digital Address layer.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #layer-bottom `pulse` |
| 0.82 | | — | bottom face: "DIGIPIN layer" (60 px white) `fade` |
| 3.96 | | — | tag "नींव" (48 px) `pop` at its left |
| 6.04 | | — | second line "10-character code" (44 px white) `fade`; mini code stamp `pop` |
| 9.52 | | — | top face: "Digital Address layer" (60 px) `fade` |

## s093
Continues: s092 · Section label: PART 5 · DHRUVA
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | tag "proposed" (grey pill) `pop` on the top layer |
| 2.12 | | — | tag "user-controlled" `pop` |
| 4.72 | | — | arrow from bottom layer up to top `draw` (DIGIPIN के साथ) |
| 6.80 | | — | top face second line placeholder bar `fade` |

## s094
Continues: s093 · Section label: PART 5 · DHRUVA
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | top face line "house · street · floor" (44 px) `swap` in for the bar: words at 0.36 / 1.08 / 1.70 via one `words` |
| 3.98 | | — | label chip "username@domain" (52 px, mono-like Inter) `pop` beside the top layer |
| 6.56 | | — | `highlight` the chip |

## s095
Continues: no · In: cut · Section label: PART 5 · DHRUVA
Idea: the user can create, view, share and update address info, and withdraw consent to share, as the law allows.
Layout: heading "User के हाथ में" (56 px red) y 220. `consent-icons` scale 1.1, x 135–1785, y 360–624; labels (48 px) under each: "बनाना", "देखना", "share", "update", "consent वापस". Footer y 900 grey: "लागू कानून के हिसाब से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | heading shown |
| 1.94 | | — | #create + label `pop` |
| 2.44 | | — | #view + label `pop` |
| 3.26 | | — | #share + label `pop` |
| 4.30 | | — | #update + label `pop` |
| 7.08 | | — | #withdraw + label `pop`; `highlight` "consent वापस" |
| 9.08 | | — | footer `fade` |

## s096
Continues: no · In: cut · Section label: PART 5 · DHRUVA
Idea: the virtual address label and DIGIPIN are two different things; then where the policy has reached: 4 December 2025. Sub-shots: #two (0), #status (6.54).
#two: two cards: left "username@domain" chip card "virtual address label"; right code stamp "39J-49L-L8T4" "DIGIPIN"; "≠" disc between.
#status: heading "Policy कहाँ तक?" (56 px red); `date-postmark` "4 Dec 2025" at x 200–520, y 300–620; a white card x 620–1780 "DHRUVA · Central Sector Scheme finalised".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left card shown |
| 2.08 | | — | right card `slide` from right |
| 4.38 | | — | "≠" `pop`; label "दो अलग चीज़ें" at 4.98 |
| 6.54 | | — | cut to #status: heading shown |
| 8.62 | | — | postmark `stamp` |
| 12.32 | | — | card "DHRUVA" `fade` |

## s097
Continues: s096 · Section label: PART 5 · DHRUVA
Idea: the Central Sector Scheme is final: a step beyond early consultation; but that doesn't prove every proposed service is live.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | card line "Central Sector Scheme finalised" `fade`; green tick at 1.86 |
| 3.14 | | — | small step arrow "consultation → आगे का कदम" (44 px) `draw` |
| 6.18 | | — | slate chip "हर proposed सेवा चालू?" `pop` |
| 10.48 | | — | `strike` (slate) "चालू?"; label "साबित नहीं" (slate) |

## s098
Continues: no · In: cut · Section label: PART 5 · DHRUVA
Idea: on 1 December 2025 the Department invited comments on draft amendments to the Post Office Act 2023.
Layout: `date-postmark` "1 Dec 2025" x 160–480, y 260–580. A white document card x 600–1780, y 220–900 headed "notice" (44 px grey): "Post Office Act, 2023" (60 px Georgia), "proposed amendments · draft" (48 px), "comments माँगे गए" (48 px) with a speech-bubble icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | postmark `stamp` |
| 3.42 | | — | document card `slide` up ("notice") |
| 5.48 | | — | "Post Office Act, 2023" `fade` |
| 7.72 | | — | "proposed amendments · draft" `fade`; `highlight` "draft" at 9.32 |
| 10.12 | | — | "comments माँगे गए" `fade` |

## s099
Continues: s098 · Section label: PART 5 · DHRUVA
Idea: a draft is not a passed amendment; its bodies, duties or penalties are not law in force.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | stamp-edged red card at the bottom y 880–990: "Draft ≠ law" (60 px white) `pop` |
| 1.40 | | — | `underline` "≠" |
| 3.88 | | — | three grey chips inside the document card: "संस्थाएँ", "duties", "penalties" (stagger 0.8) |
| 6.56 | | — | label "लागू कानून नहीं" (slate) `fade` beside them |

## s100
Continues: no · In: cut · Section label: PART 5 · DHRUVA
Idea: the trap: a policy design or draft is not proof of a rule in force; then data: the code holds no personal data. Sub-shots: #trap (0), #data (7.01). Component: exam-trap (banner + one line).
#trap: banner "EXAM TRAP · परीक्षा का जाल"; white card "policy design / draft ≠ लागू नियम का सबूत" (56 px).
#data: left half: code stamp x 140–900, y 300–540, below it "personal जानकारी: नहीं" (52 px) with a green tick. Right half empty for s101.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | banner shown |
| 1.44 | | — | card text `fade` "policy design / draft" |
| 4.04 | | — | "≠ लागू नियम का सबूत" `fade`; `highlight` "सबूत" at 5.40 |
| 7.01 | | — | cut to #data: heading "data" (56 px red) and the stamp shown |
| 11.23 | | — | "personal जानकारी: नहीं" `fade`; tick at 12.59 |

## s101
Continues: s100 · Section label: PART 5 · DHRUVA
Idea: the Know Your DIGIPIN app's Privacy Policy says more: coordinates are taken with consent.
Layout: right half x 1000–1800, y 260–960: a white card "Know Your DIGIPIN app · Privacy Policy" (48 px bold header), rows to come. Left half headed "Code" (sand), right headed "App" (red) — the privacy split.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left label "Code" `fade` above the stamp |
| 1.08 | | — | right card `slide` from right with header |
| 5.86 | | — | row "Location coordinates: consent से" `slide` up; `highlight` "consent" at 7.08 |

## s102
Continues: s101 · Section label: PART 5 · DHRUVA
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row "store नहीं होते" `slide` up |
| 2.50 | | — | row "personal identifiers से नहीं जुड़ते" `slide` up |
| 5.72 | | — | row "technical जानकारी:" `slide` up; chip "device type" `pop` at 9.16 |

## s103
Continues: s102 · Section label: PART 5 · DHRUVA
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | chip "browser" `pop` |
| 1.82 | | — | chip "IP address" `pop` |
| 3.48 | | — | row "cookies: human verification · security" `slide` up |
| 8.46 | | — | `pulse` the left "personal जानकारी: नहीं" line |

## s104
Continues: s103 · Section label: PART 5 · DHRUVA
Idea: that doesn't mean the app takes no information.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | slate line under the left half "app कोई जानकारी नहीं लेता" (48 px) `fade` |
| 2.12 | | — | `strike` (slate) it; arrow `draw` to the right card's technical chips at 3.60; held to the cut |

## s105
Continues: no · In: wipe from right · Section label: PART 6 · USES AND TRAINING
Idea: the Technical Document calls DIGIPIN an additional, durable geographical reference; four uses, one per beat. Component: glossary-list (2×2 grid; icons from `digipin-use-icons`; one Hindi line per card, no English meaning line).
Sub-shots: #ref (0), #uses (7.06).
#ref: white document card x 260–1660, y 240–860: "Technical Document" (52 px Georgia red), "DIGIPIN" (96 px bold), chips "अतिरिक्त" and "टिकाऊ" (56 px), "geographical reference" (52 px).
#uses: heading "चार उपयोग" (56 px red) y 220; four white cards x 140–940 / 980–1780, y 290–620 / 650–980, each with its icon on a stamp tile at left, the English use (52 px bold) and a Hindi line (44 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | #ref card with its title shown |
| 1.38 | | — | "DIGIPIN" `pop` |
| 3.04 | | — | chip "अतिरिक्त" `pop`; 4.16 chip "टिकाऊ" `pop` |
| 4.66 | | — | "geographical reference" `fade` |
| 7.06 | | — | cut to #uses: heading, four empty card outlines |
| 9.64 | | — | card 1: #van + "Postal + e-commerce delivery" `fade` |

## s106
Continues: s105 · Section label: PART 6 · USES AND TRAINING
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | card 1 Hindi line "अधूरे पते पर जगह साफ़ ढूँढना" `fade` |
| 5.38 | | — | card 2: #ambulance + "Emergency response" `fade` |
| 7.94 | | — | card 2 Hindi line "मदद आने वाली service को सटीक जगह" begins `fade` (finishes on screen by 9.36) |

## s107
Continues: s106 · Section label: PART 6 · USES AND TRAINING
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | `highlight` "सटीक" in card 2 |
| 1.06 | | — | card 3: #gov + "Public services" `fade` |
| 4.56 | | — | card 3 Hindi line "लाभार्थी, सरकारी दफ़्तर, संपत्तियाँ" `fade` |

## s108
Continues: s107 · Section label: PART 6 · USES AND TRAINING
Idea: card 3 finishes; card 4 Planning with GIS; GIS key term. Sub-shots: #uses (0), #gis (7.78).
#gis: key-term layout: left stamp "GIS" (140 px white), "Geographic Information System" (44 px), "भौगोलिक सूचना प्रणाली" (44 px pale yellow); right card with #layers icon large and meaning "जगह से जुड़ी जानकारी रखता और इस्तेमाल करता है" (48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | card 3 second Hindi line "service की माँग सही जगह" `fade` |
| 3.54 | | — | card 4: #layers + "Planning with GIS" `fade`; Hindi "Location को GIS से जोड़ना" at 5.10 |
| 7.78 | | — | cut to #gis: "GIS" shown |
| 10.02 | | — | full name `words`; Hindi at 11.4 |
| 12.02 | | — | right card meaning `words` |

## s109
Continues: no · In: cut · Section label: PART 6 · USES AND TRAINING
Idea: these uses happen only when the body concerned adds DIGIPIN to its service; documents and code are open-source.
Layout: top card x 160–1760, y 220–540: condition "तभी, जब संस्था अपनी service में DIGIPIN जोड़े" (56 px) with a plug-into-socket ink icon. Bottom: two chips y 660–860: "Technical documents" and "code", with a green "open-source" pill between them.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | top card shown, condition `fade` |
| 1.08 | | — | `highlight` "तभी" |
| 4.78 | | — | plug icon `draw` |
| 6.00 | | — | chip "Technical documents" `pop`; 7.50 chip "code" `pop` |
| 8.24 | | — | pill "open-source" `stamp` |

## s110
Continues: s109 · Section label: PART 6 · USES AND TRAINING
Idea: so others can apply the conversion and build apps; but the code alone gives no way to get there.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | the top card's condition fades to grey; a row of three small `phone-map-screen` (scale 0.25) `pop` at x 1300–1760, y 220–520 with label "दूसरी संस्थाएँ: conversion, apps" at 1.68 |
| 7.62 | | — | bottom strip y 900–990 white card: "सिर्फ code से:" `fade` |
| 9.58 | | — | chip "पहुँचने का साधन" `pop`; slate cross `draw` at 10.78 |

## s111
Continues: s110 · Section label: PART 6 · USES AND TRAINING
Idea: no identity check, no postal product's conditions met; then a look-alike name, ULPIN. Sub-shots: #code (0), #ulpin (6.14).
#ulpin: red stamp card centred x 560–1360, y 320–760: "ULPIN" (140 px white); heading above "मिलता-जुलता नाम" (52 px grey).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | chip "पहचान की जाँच" `pop` beside the first; slate cross at 1.30 |
| 1.88 | | — | chip "postal product की शर्तें" `pop`; slate cross at 5.00 |
| 6.14 | | — | cut to #ulpin: heading shown |
| 8.26 | | — | "ULPIN" `stamp` |

## s112
Continues: no · In: cut · Section label: PART 6 · USES AND TRAINING
Idea: ULPIN = Unique Land Parcel Identification Number: a unique digital ID for a land parcel. Component: key-term.
Layout: left stamp x 120–820, y 200–940: "ULPIN" (120 px white), full name (44 px white, three lines). Right card x 880–1800: a drawn land parcel (an irregular sand plot with ink boundary and corner pegs) x 1000–1680, y 260–700; under it "गाँव या शहर का एक land parcel → unique digital पहचान" (48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | "ULPIN" shown |
| 2.92 | | — | full name `words` |
| 6.34 | | — | right card `fade`; plot boundary `draw` at 7.82 |
| 9.48 | | — | ID tag on the plot `pop`; caption `fade` |

## s113
Continues: s112 · Section label: PART 6 · USES AND TRAINING
Idea: land parcel = a fixed piece of land; DIGIPIN identifies a geographical location.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | caption swaps to key term "Land parcel" (52 px bold) / "भूखंड" (44 px grey) |
| 1.44 | | — | "ज़मीन का एक तय टुकड़ा" (48 px) `fade`; `highlight` "तय" at 2.38 |
| 3.64 | | — | a small lit grid cell with a mini code stamp `pop` at the plot's corner; label "DIGIPIN: location" at 6.32 |

## s114
Continues: no · In: cut · Section label: PART 6 · USES AND TRAINING
Idea: the land piece and DIGIPIN's small place are not the same: ULPIN = land piece, DIGIPIN = place. Component: compare-cards (red band left ULPIN, yellow band right DIGIPIN; no right/wrong colours).
Layout: two cards x 140–920 / 1000–1780, y 220–900; "≠" disc between. Left: the plot drawing + "ULPIN — land parcel" / "ज़मीन का टुकड़ा". Right: a `digipin-grid-map` crop with the lit cell + "DIGIPIN — location" / "जगह".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | left card shown with the plot |
| 1.60 | | — | right card `slide` from right with the lit cell |
| 4.00 | | — | "≠" `pop`; label "एक चीज़ नहीं" at 4.60 |
| 6.72 | | — | left caption "ULPIN — land parcel" `fade` |
| 8.68 | | — | right caption "DIGIPIN — location" `fade` |

## s115
Continues: no · In: cut · Section label: PART 6 · USES AND TRAINING
Idea: an 8 July 2026 meeting on both, held by the Department of Land Resources, Ministry of Rural Development.
Layout: `date-postmark` "8 July 2026" x 160–480, y 240–560. Right: a meeting card x 600–1780, y 220–940: top "ULPIN + DIGIPIN" (60 px), then participant chips (48 px): "DoLR (MoRD)", later "NIUA", "DoP".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | postmark `stamp` |
| 2.38 | | — | card `slide` up with "ULPIN + DIGIPIN" |
| 4.02 | | — | grey line "Ministry of Rural Development" `fade` |
| 6.20 | | — | chip "DoLR (MoRD)" `pop` |

## s116
Continues: s115 · Section label: PART 6 · USES AND TRAINING
Idea: with NIUA and DoP; NIUA = National Institute of Urban Affairs.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | chip "NIUA" `pop` |
| 1.94 | | — | chip "DoP" `pop` |
| 3.84 | | — | under "NIUA": "National Institute of Urban Affairs" (44 px) `words` from 5.94; Hindi "राष्ट्रीय नगर कार्य संस्थान" (44 px grey) at 8.1 |

## s117
Continues: s116 · Section label: PART 6 · USES AND TRAINING
Idea: aim: strengthen ULPIN–DIGIPIN cooperation; agreement on pilot projects; and an open-standards API architecture.
Layout: a sand panel at the card's foot y 640–920 with three outcome rows (48 px, green ticks): "सहयोग मज़बूत", "Pilot projects", "open API".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | "मकसद:" label `fade` |
| 1.22 | | — | row "ULPIN + DIGIPIN सहयोग मज़बूत" `slide` up |
| 7.16 | | — | row "Pilot projects" `slide` up; tick at 8.90 |
| 10.46 | | — | row "open …" begins `slide` up |

## s118
Continues: s117 · Section label: PART 6 · USES AND TRAINING
Idea: the API row; API key term. Sub-shots: #meeting (0), #api (5.52).
#api: key term "API" (120 px bold) / "Application Programming Interface" (52 px); two `system-screen-icon` (scale 0.7) at x 300–580 and 1340–1620, y 560–840, a two-way ink arrow between them labelled "जानकारी बाँटना" (48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row text completes "open standards API architecture"; tick at 3.30 |
| 5.52 | | — | cut to #api: "API" shown |
| 6.80 | | — | full name `words` |
| 9.72 | | — | screens `pop` (stagger 0.2) |
| 11.22 | | — | arrow `draw`; label `fade` at 12.04 |

## s119
Continues: no · In: cut · Section label: PART 6 · USES AND TRAINING
Idea: trap: pilot and integration work; no announcement of nationwide integration. Component: exam-trap (banner + two lines).
Layout: banner y 190–380; white card y 440–900: green-ticked line "pilot + integration का काम" and slate line "देश भर में integration पूरा" with a struck "घोषणा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | banner shown |
| 1.68 | | — | line 1 `fade`; tick at 3.58 |
| 4.08 | | — | line 2 `fade` |
| 6.78 | | — | `strike` (slate) line 2; label "घोषणा नहीं" (slate) at 7.30 |

## s120
Continues: no · In: wipe from right · Section label: PART 6 · USES AND TRAINING
Idea: new MTS training: DoP letter of 21 January 2026 put in an induction programme. Training card (screen notes).
Layout: heading "नए MTS की training" (56 px red) y 220. `date-postmark` "21 Jan 2026" x 160–480, y 300–620. A white document card x 600–1780, y 290–960 with rows (48 px): "Letter 01-64(ii)/2009-Trg.", "induction programme", "new MTS".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | heading shown |
| 2.20 | | — | document card `slide` up |
| 3.80 | | — | postmark `stamp` |
| 6.14 | | — | row "Letter 01-64(ii)/2009-Trg." `fade` |
| 7.36 | | — | row "induction programme" `fade` |
| 9.74 | | — | row "new MTS" `fade` |

## s121
Continues: s120 · Section label: PART 6 · USES AND TRAINING
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | chip row: "Circle level" `pop` |
| 1.06 | | — | chip "2 weeks" `pop`; `highlight` |
| 2.84 | | — | chip "from Feb 2026" `pop` |
| 5.16 | | — | row "DIGIPIN + PIN code → Day 5" `slide` up; `highlight` "Day 5" at 7.86 |

## s122
Continues: s121 · Section label: PART 6 · USES AND TRAINING
Idea: Unit 2.2: DKY Portal DIGIPIN course 30 min; Know Your DIGIPIN current-location practice 10 min. Earlier rows fade to grey.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | sub-card "Unit 2.2" (52 px) `slide` up at the card's foot |
| 2.02 | | — | row "DKY Portal: DIGIPIN course" `fade`; pill "30 min" `pop` at 5.10 |
| 6.88 | | — | row "Know Your DIGIPIN: अपनी जगह" `fade`; pill "10 min" `pop` at 10.60 |

## s123
Continues: no · In: cut · Section label: PART 6 · USES AND TRAINING
Idea: induction training, not a competitive exam syllabus; the practical point: staff must know what the code really identifies.
Layout: two chips top y 220–380: green "induction training का हिस्सा", slate "Competitive exam syllabus" (struck). Below, a white card y 460–960 headed "Practical बात" (52 px red) with three rows to come (48 px): 1 "code असल में क्या पहचानता है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | green chip `pop` |
| 2.44 | | — | slate chip `pop`; `strike` at 4.28 |
| 5.35 | | — | card `slide` up with heading |
| 7.41 | | — | row 1 `fade` with a lit-cell icon |

## s124
Continues: s123 · Section label: PART 6 · USES AND TRAINING
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 "जगह ध्यान से ढूँढना" `fade` |
| 2.18 | | — | row 3 "location reference ≠ पूरा postal address, service के नियम" `fade` |
| 8.14 | | — | `underline` "≠"; held to the cut |

## s125
Continues: no · In: wipe from right · Section label: REVISION
Idea: the whole topic in short: point 1. Component: recap-card, one envelope per point with that point's keywords ticking green (screen holds 2–3 rows). Seal shows the point number (1 of 8).
Layout: envelope x 260–1660, y 190–990; flap "RECAP · दोहराव" and "पहली बात"; rows 140 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope shown, flap heading "पूरा topic, छोटे में" |
| 2.74 | | — | flap title "पहली बात" `fade`; seal "1" `pop` |
| 3.94 | | — | row 1 "DIGIPIN" `fade` |
| 6.31 | | — | its Hindi line "Digital Postal Index Number" `words`; tick at 8.48 |

## s126
Continues: s125 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 "10 alphanumeric characters" `fade`; pill "अक्षर + अंक" `pop` at 3.12; tick at 4.30 |
| 4.89 | | — | row 3 "16 symbols" `fade` |
| 6.86 | | — | row 3 pill "≈ 4 m × 4 m" `pop`; tick at 9.76 |

## s127
Continues: no · In: cut · Section label: REVISION
Idea: point 2: makers. Same envelope (seal "2"), rows: "Department of Posts", "IIT Hyderabad + ISRO का NRSC", "MapmyIndia Mappls" pill "maps + app".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope, flap "दूसरी बात · बनाने वाले", seal "2" |
| 2.38 | | — | row 1 `fade`; tick at 3.04 |
| 3.84 | | — | row 2 `fade`; tick at 6.34 |
| 7.74 | | — | row 3 `fade`; pill `pop` at 9.62; tick at 10.90 |

## s128
Continues: no · In: cut · Section label: REVISION
Idea: point 3: law. Rows: "Act → Central Government" pill "standards की power"; "Rules → Director General" pill "standards · postcodes"; "Postcode" (row 3 in s129).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope, flap "तीसरी बात · कानून", seal "3" |
| 1.86 | | — | row 1 pill `pop`; "Act → Central Government" `fade` at 3.44; tick at 4.96 |
| 5.44 | | — | row 2 pill `pop`; "Rules → Director General" `fade` at 9.16; tick at 10.98 |

## s129
Continues: s128 · Section label: REVISION
Idea: row 3 of the law point; then point 4 (new envelope at 4.13). Sub-shots: #law (0), #nature (4.13).
#nature: envelope, flap "चौथी बात · code का स्वभाव", seal "4"; rows "latitude + longitude", "personal data: नहीं", "4 m = reference area", "सड़क का नाम · floor".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 3 "Postcode" `fade`; pill "अक्षर + digital code भी" `pop` at 0.92; tick at 3.36 |
| 4.13 | | — | cut to #nature: envelope with flap shown |
| 6.73 | | — | row 1 "DIGIPIN ← latitude + longitude" `fade`; tick at 10.37 |

## s130
Continues: s129 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 "personal data" pill "नहीं" `pop` at 1.70; tick at 2.18 |
| 2.78 | | — | row 3 "4 m" pill "reference area का size" `pop` at 3.74; tick at 5.32 |
| 5.88 | | — | row 4 "सड़क का नाम · floor" pill "नहीं बदलता" `pop` at 8.78; tick at 9.04 |

## s131
Continues: no · In: cut · Section label: REVISION
Idea: point 5: relation to PIN code. Rows: "PIN code" pill "6 digits · postal area"; "DIGIPIN" pill "साथी, जगह नहीं लेता"; "Booking" (s132–s133).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope, flap "पाँचवीं बात · PIN code से रिश्ता", seal "5" |
| 2.46 | | — | row 1 `fade`; pill `pop` at 2.96; tick at 5.26 |
| 6.00 | | — | row 2 "DIGIPIN" `fade`; pill part "साथी" `pop` at 7.58 |

## s132
Continues: s131 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 pill completes "जगह नहीं लेता"; tick at 1.06 |
| 1.74 | | — | row 3 "Booking में DIGIPIN" `fade`; two empty tick boxes `pop` at 3.46 |

## s133
Continues: s132 · Section label: REVISION
Idea: the two conditions; keep giving the full address; then point 6: the portal. Sub-shots: #pin (0), #portal (7.74).
#portal: envelope, flap "छठी बात · portal", seal "6"; rows "System vs दोनों portals" pill "अलग तारीख़ें" (no dates); "coordinates ⇄ code"; "Login नहीं · GNSS".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | box 1 label "DoP systems में जुड़ना" + `system-screen-icon` mini `fade`; tick at 1.52 |
| 2.56 | | — | box 2 label "official घोषणा"; tick at 2.86 |
| 4.02 | | — | small green bar under the row "पूरा पता + PIN code" `slide` up |
| 7.74 | | — | cut to #portal: envelope shown |
| 9.91 | | — | row 1 `fade`; pill `pop` at 12.46; tick at 13.98 |

## s134
Continues: s133 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 "coordinates → code" `fade`; "code → जगह" at 2.52; tick at 4.30 |
| 5.22 | | — | row 3 "Login नहीं" `fade`; tick at 7.14 |

## s135
Continues: s134 · Section label: REVISION
Idea: GNSS full form completes point 6; then point 7: DHRUVA. Sub-shots: #portal (0), #dhruva (4.84).
#dhruva: envelope, flap "सातवीं बात · DHRUVA", seal "7"; row 1 "DHRUVA" with full name as grey sub-line; row 2 "DPI framework"; row 3 "AaaS"; row 4 "दो layers · draft".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 3 adds "GNSS = Global Navigation Satellite System" (44 px) `words` from 1.76 |
| 4.84 | | — | cut to #dhruva: envelope shown |
| 6.06 | | — | row 1 "DHRUVA" `fade` |
| 6.70 | | — | sub-line "Digital Hub for Reference and Unique Virtual Address" `words`; tick at 9.64 |

## s136
Continues: s135 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 "address management · DPI framework" `fade`; tick at 2.88 |
| 4.12 | | — | row 3 "AaaS" `fade`; pill "Address as a Service" `pop` at 6.56; tick at 7.54 |

## s137
Continues: s136 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 4 "दो layers" `fade`; mini `dhruva-layer-stack` (scale 0.15) `pop` at the row's right; pills "DIGIPIN" 1.60, "Digital Address" 2.52 |
| 4.10 | | — | small red bar under the envelope "लागू कानून = जो पास हो; draft = प्रस्ताव" (48 px) `slide` up; tick on row 4 at 8.56 |

## s138
Continues: no · In: cut · Section label: REVISION
Idea: last point: uses. Envelope, flap "आख़िरी बात · उपयोग", seal "8"; row 1 shows three icons from `digipin-use-icons` (#van, #ambulance, #gov) with labels.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope shown |
| 2.72 | | — | #van + "delivery" `pop` |
| 3.64 | | — | #ambulance + "emergency response" `pop` |
| 5.48 | | — | #gov + "public services" `pop`; tick at 7.70 |

## s139
Continues: s138 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 2 "ULPIN — ज़मीन का टुकड़ा" `fade`; "DIGIPIN — जगह" at 3.38; tick at 4.02 |
| 5.14 | | — | row 3 "ULPIN + DIGIPIN meeting" `fade`; pill "pilot projects" `pop` at 8.00; tick at 9.78 |

## s140
Continues: s139 · Section label: REVISION
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | row 4 "नए MTS · induction programme" `fade` |
| 2.50 | | — | pill "2 weeks" `pop`; tick at 3.56; held to the cut |

## s141
Continues: no · In: fade · Section label: REVISION
Idea: close: the address is written the same way; DIGIPIN just adds one exact mark, so the neem house is easy to find. Photo: india-post-letter-box-cutout, small cut-out at bottom-left (x 120–360, y 660–1000), tilted −2°, credit; if missing, drop it.
Layout: top: `domestic-envelope` scale 0.9 x 160–840, y 200–560 with lines "नाम", "मकान", "गली", "PIN code" (48 px). Right: `village-lane-strip` scale 0.62 x 800–1820, y 560–850 with a grid over #neem-house and its lit cell; `digipin-code-stamp` scale 0.55 at x 1040–1490, y 260–400 with a line down to the cell.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | | — | envelope (blank lines) and lane shown; letter box cut-out shown |
| 1.84 | | — | "नाम" `type`; 2.84 "मकान"; 3.54 "गली"; 4.58 "PIN code" |
| 5.62 | | — | code stamp `slide` down from above |
| 7.38 | | — | line to the cell `draw`; lit cell `fade` (सटीक निशान) |
| 9.68 | {on: '#neem-house', zoom 1.12} slow to the end | — | `pulse` the lit cell; small green tick `draw` at 11.16 |
