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

