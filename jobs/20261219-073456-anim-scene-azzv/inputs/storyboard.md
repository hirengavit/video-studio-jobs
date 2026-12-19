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

## s036
Continues: s035
Section label: PART 2 · INTERNATIONAL REGISTRATION
Idea: the booking office puts its date stamp on that same tape; check 5 counter and receipt: an accountable item is never put in an ordinary letter box.
Transition in: cut. Framing: wide.
Layout: a round slate date-stamp impression lands on the tape (anchor `tape`). Label 5 "Counter और receipt". Right panel lower area (y 760–940): letter box ink icon (or Photo: india-post-letter-box-cutout scale small) with slate cross and "आम letter box में नहीं".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with tape chips |
| 1.94 | — | — | `stamp` #date-stamp (on tape) |
| 3.16 | — | — | `pulse` #tape |
| 4.80 | — | — | `color` #label-4 to grey; `words` #label-5 |
| 7.34 | — | — | `pop` #letterbox |
| 9.16 | — | — | `words` #no-box-line |
| 10.08 | — | — | `draw` #cross-box |

## s037
Continues: s036
Section label: PART 2 · INTERNATIONAL REGISTRATION
Idea: it is handed over at the counter and a receipt is given; then the exam angle: ₹150 per article, ₹750 per M-Bag.
Transition in: cut. Framing: wide.
Sub-shots: #checks (0–4.30), #exam (4.30–end).
#checks: next to the crossed letter box, Photo: post-office-counter-scale-cutout (x 1300–1760, y 700–960) + `receipt-slip` scale 0.45 beside it with green tick.
#exam: heading "Exam angle · परीक्षा में" (red, y 200); white card x 120–1800, y 260–960 with five rows (y 280/415/550/685/820, 130 tall): term left, fact pill right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | checks layout |
| 0.26 | — | — | `pop` #counter-photo |
| 2.32 | — | — | `pop` #receipt; `draw` #tick-receipt |
| 4.30 | cut to #exam | — | heading + card shown |
| 5.48 | — | — | `words` #e1 "Letter-post article"; `pop` #e1-pill "₹150 per article" |
| 7.70 | — | — | `words` #e2 "M-Bag"; `pop` #e2-pill "₹750 per bag" (at 9.90) |

## s038
Continues: s037
Section label: PART 2 · INTERNATIONAL REGISTRATION
Idea: blind literature free; office date stamp on the closing tape; small packets not registered; then the trap: the booking receipt…
Transition in: cut. Framing: wide.
Sub-shots: #exam (0–8.30), #trap (8.30–end).
#exam rows: e3 "Literature for the blind" pill "free" (green); e4 "Date stamp" pill "बंद करने वाली tape पर"; e5 "Small packets" pill "registration में नहीं" (slate cross).
#trap: Component: exam-trap — red banner "TRAP · परीक्षा का जाल" (y 200–360); two white cards below: left `receipt-slip` "Booking receipt · बुकिंग रसीद", right `ad-card-cn07` "AD form · CN 07".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | e1, e2 shown |
| 0.00 | — | — | `words` #e3; 0.98 `pop` #e3-pill |
| 1.58 | — | — | `words` #e4; 3.24 `pop` #e4-pill |
| 5.36 | — | — | `words` #e5; 6.50 `pop` #e5-pill; 7.52 `draw` #e5-cross |
| 8.30 | cut to #trap | — | banner shown |
| 9.14 | — | — | `slide` #card-receipt {from: 'left'} |
| 10.40 | — | — | `slide` #card-ad {from: 'right'} |

