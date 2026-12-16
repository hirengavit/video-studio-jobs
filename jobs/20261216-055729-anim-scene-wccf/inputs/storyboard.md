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

