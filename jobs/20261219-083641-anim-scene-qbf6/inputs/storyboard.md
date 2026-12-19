# Storyboard · International registration, insurance, AD and compensation (Postal Exams)

No character in any scene (no host rig). Every scene is an animated lecture slide on the cream canvas #fbf7ee, built word by word, then held. The app draws the fixed frame; each scene gives only its `Section label`.

## Shared

**Series tag:** INTERNATIONAL MAIL (red pill, top right, every scene).

**Section labels** (English, top left; they change only with the section):
- s001–s007 INTRODUCTION · LECTURE MAP
- s008–s022 PART 1 · THREE SERVICES
- s023–s039 PART 2 · INTERNATIONAL REGISTRATION
- s040–s042 RECAP · PARTS 1–2
- s043–s060 PART 3 · UNPAID ITEMS AND POSTAGE DUE
- s061–s084 PART 4 · INSURANCE AND VALUABLES
- s085–s087 RECAP · PARTS 3–4
- s088–s113 PART 5 · PREPARING AN INSURED ARTICLE
- s114–s116 RECAP · PART 5
- s117–s139 PART 6 · CUSTOMS DOCUMENTS AND FEES
- s140–s155 PART 7 · INWARD UNINSURED VALUABLES
- s156–s158 RECAP · PARTS 6–7
- s159–s177 PART 8 · ADVICE OF DELIVERY
- s178–s201 PART 9 · COMPENSATION IN SDR
- s202–s204 RECAP · PARTS 8–9
- s205–s227 PART 10 · INSURED COMPENSATION
- s228–s248 PART 11 · DAMAGE, COMPLAINTS, SETTLEMENT
- s249–s252 RECAP · PARTS 10–11
- s253–s278 PART 12 · EXCLUSIONS
- s279–s280 RECAP · PART 12
- s281–s304 PART 13 · RECOVERY, RECALL, DISTINCTIONS
- s305–s312 FINAL RECAP
- s313–s314 CLOSE

**Safe area:** header band y 0–130 belongs to the frame; content lives in x 100–1820, y 160–1000.

**Library items reused** (reuse: true):
- `insured-envelope-emblem` — the lecture's recurring picture (white envelope back, three red wax seals, sand ₹ tag), 520×360 native; shown at scale 1.2–1.6 on every Part divider (s008, s023, s043, s061, s088, s117, s140, s159, s178, s205, s228, s253, s281) on a perforated stamp-edged card, and small (scale 0.5) on the recap envelope's seal. Anchors base, top.
- `t-stamp-mark` — slate T handstamp (s043–s060 unpaid items). Anchor base.
- `jewellery-box` — open box with necklace (Part 4, Part 7 valuables). Anchors base, top.
- `receipt-slip` — booking receipt (Part 2, Part 8, Part 13 distinctions). Anchors base, grip.
- `speed-post-article` — generic EMS / International Speed Post item (Parts 6, 9). Anchors base, top, grip.
- `parcel-damaged-icon` — damaged parcel (Part 11). Anchors base, top.
- `complaint-form-sheet` — complaint / enquiry form (Part 11). Anchors base, top.
- `complaint-channel-icons` — five channel icons (Part 11 complaint, if named). Anchor base.
- `authority-letter` — written authority / sender's letter (Parts 10, 13 recall). Anchors base, top.
- `foreign-route-strip` — origin land · sea · destination land with dashed route (Parts 1, 3, 7, 13 recall). Anchors post-left, post-right, mid-air.
- `by-air-mail-label` — blue airmail label (Part 5 envelope face). Anchors base, top.
- `declaration-tag` — form-tag used as a CN 22 style label drawing when no photo (Part 6). Anchors base, top, grip.
- `inventory-sheet` — list sheet (Part 5 contents list if named). Anchors base, top.

**New pieces** (reuse: false), all 3 px ink #2b2622 outlines, rounded ends, kit palette, no lettering unless stated:
- `registration-label` — white rectangular label 360×140 with a postal-red left block holding a big white "R" (the only lettering) and a blank barcode band on the right. Anchors base, top. Scenes: Part 2 (s023–s039), recaps s040–s041, s281+.
- `registered-intl-envelope` — white envelope front 900×520: blue-red airmail chevron border, blank stamp spot top right, three grey address rules, a clear spot lower left for the registration-label (anchor `label`), and a sand sealing-tape strip across the flap edge on the back corner (part #tape, shown as a band across the top edge) with a clear centre (anchor `tape`) where the office date stamp lands. Anchors base, top, label, tape, stamp. Scenes: Part 2, Part 5 (address spacing), recap s041.
- `m-bag-sack` — canvas mail sack 320×420, sand #f3ead6 with ink seams, tied neck with string, a white address tag hanging at the neck (blank). Anchors base, top, grip. Scenes: Part 2 (M-Bag), s040–s041.
- `insured-wooden-box` — small wooden box 420×300, warm wood brown tint over sand, string crossing both ways, four red wax seals at string knots, blank white label on the lid. Anchors base, top. Scenes: Part 5 (box preparation), Part 4.
- `ad-card-cn07` — light-red (#f4c9c4) card 560×360 with ink outline, a blank header band, four grey field rules and a signature line bottom right; scenes letter "CN 07". Anchors base, top, grip. Scenes: Part 8 (s159–s177), recaps s202–s204, s281+ distinctions.
- `sdr-coin` — flat round token 260×260, pale gold #fde9a6 disc with amber #8a5d00 double rim, blank centre where scenes write "SDR". Anchors base, top. Scenes: Part 9 (s178–s201), Part 10, recaps.
- `wax-seal` — single red #9e1b1b wax seal 120×120 with an embossed device ring, no letters. Anchors base. Scenes: Part 5 sealing, Part 11 seals intact/broken.
- `calendar-clock-icon` — calendar page with a small clock at its lower right, 260×260, ink outline, red header strip, blank grid. Anchor base. Scenes: Part 11 complaint periods, settlement 30 days.
- `scales-icon` — balance scales 300×260 ink icon, red pans. Anchor base. Scenes: Part 10, Part 12 (liability), Part 13.
- `suspended-globe-icon` — simple ink globe 260×260 with a slate pause badge at lower right. Anchor base. Scenes: Part 12–13 suspended countries.

**Recurring layouts (drawn in each scene, not pieces):**
- *Part divider:* a perforated stamp-edged white card (1500×640, centred at 960,600) with the `insured-envelope-emblem` on the right half, "PART N · भाग N" kicker in red, the English title in big ink Inter, the Hindi title in red beneath with a yellow underline. Component: chapter-title as the starting point.
- *Rule document card:* white card, #ead9a8 border, Georgia exact text, source beneath in grey, "सार (gist)" Hindi line under it. Components: quote-card / rule-card.
- *Table card:* white card with a red header row, rows built one per spoken item. Component: compare-table.
- *Recap envelope:* Component: recap-card, four keyword rows (English term bold + Hindi beneath + fact pill), each ticking green as said.

**Materials:** library photos used by name: `wax-sealed-envelope` (insured letter, Part 4–5), `customs-declaration-label` (CN 22/23, Part 6), `aerogramme-real` (Part 2 list), `india-post-postcard` (Part 2 list), `india-post-parcel` (Parts 6, 9 parcel), `speed-post-barcode-label` (EMS, Part 9). New ones in materials.json: `m-bag-printed-matter`, `insured-box-sealed`, `ad-card-cn07-real`, `gold-coins`, `gold-jewellery-real`. Every scene that names a photo also works with the drawn piece if the photo isn't found.

**State:** none (`state.json` is `{}`): no level carries across scenes.

## Continuity

- No character: nobody is anywhere. Continuity is the card layout.
- Within a section, scenes that keep the same card (a table being built, a rule card being highlighted) use `Continues: sNNN` and `cut`; the card keeps its exact position and everything already shown stays.
- A new section or a new idea starts fresh with `fade` (0.5 s) for a Part divider, `wipe` (from right, 0.5 s) for a new card inside a Part, `cut` when the layout carries on.
- Screen direction: time and flow run left → right (origin country left, destination right on the route strip; sender left, addressee right).
- Colour meanings hold everywhere: yellow = highlight/added, green = allowed/correct/ticked, slate strike = wrong/excluded, red = brand/cards.
- Fixed recurring facts are always written the same way: "₹150 per article", "₹750 per bag", "1 SDR = ₹115.2060 (2026)", "Post Office Regulations 2024 · in force 16.12.2024".

## s003
Continues: s002
Section label: INTRODUCTION · LECTURE MAP
Idea: amendments and orders are read with the Regulations; then "the whole picture in three lines", line 1 Registration.
Transition in: cut. Framing: wide, still.
Sub-shots: #base (0–6.07, s002 layout), #three-lines (6.07–end).
Layout #base: s002 as it ended; the accountable pill `out` at 1.2 and a sand chip row takes its place (x 140–1000, y 860–960): "amendments" + "orders", with "इनके साथ पढ़े जाते हैं" in grey beneath.
#three-lines: title "पूरी तस्वीर · तीन lines" (y 200); three white rows x 140–1780, at y 300 / 500 / 700 (180 tall): English term left 64px (+Hindi beneath), meaning on right in Hindi 48px; dashed fourth box reserved y 880 (empty until s004).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #base: terms + Regulations card + accountable pill |
| 1.60 | — | — | `pop` #chip-amend ("amendments") |
| 2.70 | — | — | `pop` #chip-orders ("orders"); `fade` #chip-gist "इनके साथ पढ़े जाते हैं" |
| 6.07 | cut to #three-lines | — | title shown; three empty row frames `fade` stagger 0.1 |
| 8.45 | — | — | `words` #row1-term "Registration · रजिस्ट्री" |
| 10.27 | — | — | `words` #row1-meaning "जवाबदेह handling"; `highlight` it |

## s004
Continues: s003
Section label: INTRODUCTION · LECTURE MAP
Idea: line 2 Insurance protects against money loss; line 3 AD returns news of delivery to the sender; customs duty is a fourth, separate thing under customs law.
Transition in: cut. Framing: wide, still (the three-lines layout of s003).
Layout: as s003 #three-lines; the dashed fourth box at y 880 (x 140–1780) holds "Customs duty · सीमा शुल्क" + "अलग · customs law के नीचे" in grey, set apart by a dashed slate outline.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 shown; `words` #row2-term "Insurance · बीमा" |
| 0.84 | — | — | `words` #row2-meaning "पैसे के नुकसान से सुरक्षा" |
| 3.18 | — | — | `words` #row3-term "AD · Advice of delivery" |
| 3.90 | — | — | `draw` #row3-arrow (curved arrow back to a small sender envelope icon) |
| 5.14 | — | — | `words` #row3-meaning "sender को delivery की ख़बर" |
| 6.78 | — | — | `draw` #box4-outline; `fade` #box4-term |
| 9.38 | — | — | `fade` #box4-law "customs law के नीचे · अलग" |

## s005
Continues: s004
Section label: INTRODUCTION · LECTURE MAP
Idea: compensation rests on these services; then the 13-part lecture map, group 1 (items 1–3).
Transition in: cut. Framing: wide.
Sub-shots: #base (0–3.39), #map (3.39–end).
#base: s004 rows; box 4 `out` at 0.2 and a red bar "Compensation · मुआवज़ा" (white text, Hindi beneath) slides up into its place (x 140–1780, y 860–960), the three rows resting on it.
#map: title "इस lecture के 13 हिस्से" (y 190). Three rows of numbered stamp tiles: row A y 260–440 (items 1–3, tiles 540 wide), row B y 480–660 (items 4–9, tiles 270 wide), row C y 700–880 (items 10–13, tiles 410 wide). Each tile: red number disc + short label 34px (mixed Hindi/English as the section names).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 shown |
| 0.20 | — | — | `out` #box4 |
| 0.68 | — | — | `slide` #comp-bar {from: 'down'} |
| 2.16 | — | — | `pulse` #comp-bar ("टिका") |
| 3.39 | cut to #map | — | title + 13 empty tile outlines shown |
| 4.39 | — | — | `count` #map-13 (13) |
| 7.23 | — | — | `pop` #tile-1 "1 · तीन services, तीन काम" |
| 9.07 | — | — | `pop` #tile-2 "2 · International registration" |
| 10.57 | — | — | `pop` #tile-3 "3 · Unpaid items और postage due" |

