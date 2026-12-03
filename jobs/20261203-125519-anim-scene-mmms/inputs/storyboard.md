# Storyboard: Head Postman और Postman के कर्तव्य और मनाही (Postal Exams)

No character anywhere: no rig, no person drawn. Every scene is an animated lecture slide on the cream canvas (#fbf7ee), app frame on top (section label top-left, series pill top-right; never drawn by the scene). Content area: x 100–1820, y 150–1000.

## Shared

**Series tag:** DELIVERY DUTIES (every scene).

**Section labels** (English, fixed per part): s001–s007 `OVERVIEW` · s008–s033 `PART 1 · HEAD POSTMAN` · s034–s057 `PART 2 · KNOWLEDGE AND STAMPS` · s058–s060 `RECAP` · s061–s091 `PART 3 · CORRECT DELIVERY` · s092–s112 `PART 4 · PROHIBITIONS` · s113–s116 `RECAP` · s117–s151 `PART 5 · RETURNS AND ACCOUNTS` · s152–s172 `PART 6 · OFFICE DUTIES` · s173–s175 `RECAP` · s176–s201 `PART 7 · PMA AND APT` · s202–s215 `RECAP`.

Places: none (no sets; the canvas is the place). Recurring library items, each made once:

| id | new/reuse | looks like | size | anchors |
|---|---|---|---|---|
| `beat-day-line` | new | The lecture's recurring picture: thin grey (#6f6a63) dashed beat line, 1600×300: a small ink post-office icon at left (x 120), the line runs right to a row of three ink houses (x 1250–1550) and loops back under itself to the post office; three sand discs on the line (#dot-1 x 420, #dot-2 x 800, #dot-3 x 1180, r 34) each with a hidden yellow #dot-N-lit disc (#f2b705) to show the current stage; blank space under each dot for the scene's words (तैयारी · Beat · हिसाब). No text. | 1600×300 | base, top, dot-1, dot-2, dot-3 |
| `stamp-term-card` | new | Blank postal-red (#9e1b1b) card with a white perforated stamp edge and a thin #b8403a inner line; the scene writes the English term (white, bold) and Hindi beneath (pale yellow #fde9a6). | 900×360 (scale 0.6–1.4) | base, top |
| `postmans-book` | reuse | Postman's Book open from above; cover tag for "MS-27". | 900×520 | base, top, tag, head-1..4 |
| `form-register` | reuse | Open ledger, two blank header strips: used as Treasurer's cash book A.C.G. 2, and R.P. 53 receipt book. | 560×380 | base, top |
| `rupee-notes-bundle` | new | Small stack of three flat sand-green notes with an ink ₹ on the top note and a red paper band; 3 px ink. | 260×160 | base, grip, top |
| `postman-bag-icon` | new | Postal-red canvas satchel with ink outline, strap loop and flap with a small cream envelope peeking out. | 300×300 | base, grip, top |
| `envelope-icon` | new | White envelope, front, ink outline, flap V, small dashed stamp square top right. | 240×160 | base, top |
| `parcel-icon` | new | Sand (#f3ead6) box, ink outline, ink string cross, small white label. | 240×200 | base, top |
| `stamp-sheet-icon` | new | Sheet of 4×3 small perforated stamps (alternating red and sand windows), white margins, ink outline. | 280×220 | base, top |
| `mobile-phone-icon` | new | Ink smartphone, sand bezel, blank cream screen (anchor screen) for the scene to fill (PMA, Dak Sewa). | 220×400 | base, screen |
| `post-office-icon` | new | Small ink building with red roof band and a red letter box at its door; blank sign strip. | 260×240 | base, top |
| `treasury-bank-icon` | new | Ink columned building with a pediment and a blank sign strip, sand fill (treasury / bank). | 260×240 | base, top |
| `id-card-icon` | new | Generic photo-ID card: white card, ink outline, a grey blank head-and-shoulders silhouette box, three grey rule lines, blank red top band (the scene writes Passport / PAN / DL beneath; never a real document). | 320×200 | base, top |
| `duty-hours-bar` | new | Long rounded bar 1500×120: cream fill, ink outline, two blank segments at its ends (#seg-start 0–420 and #seg-end 1220–1500, each with a hidden soft-yellow fill) and a plain middle; ticks above. | 1500×160 | base, top, seg-start, seg-end |
| `insured-envelope-emblem` | reuse | Envelope with three red wax seals and ₹ tag = an insured article. | 520×360 | base, top |
| `intimation-slip` | reuse | Small sand slip = an intimation / notice. | 300×180 | base |
| `receipt-slip` | reuse | Booking/delivery receipt slip with barcode band. | 260×380 | base, grip |
| `registered-list-sheet` | reuse | List sheet with red header band = delivery slip / beat list. | 320×420 | base, top |
| `system-screen-icon` | reuse | Monitor with blank screen = office system / Postman module / SAP. | 400×400 | base, screen |
| `postage-due-mark` | reuse | Slate handstamp with blank amount box (postage due on an article). | 400×400 | base |

Real photos already in the library, used where the real thing helps (each scene also works drawn): `photo:postman-delivering-parcel(-cutout)`, `photo:india-post-letter-box(-cutout)`, `photo:return-to-sender-envelope`, `photo:speed-post-barcode-label(-cutout)`, `photo:parcel-sorting-hub`, `photo:india-post-delivery-van(-cutout)`, `photo:dead-letter-office-racks`. New ones requested: `photo:post-office-counter-india`, `photo:postman-mail-bag-india`, `photo:indian-postage-stamps-sheet`.

Components used as starting points: key-term, quote-card, compare-cards, step-list, cycle, timeline, mail-flow, recap-card, chapter-title, exam-trap, glossary-list.

## Continuity

- No character, so continuity is layout: a scene that keeps the previous scene's card(s) on screen says `Continues: sNNN` and cuts; the same card keeps the same position, size and colours.
- Each Part opens with a chapter-title stamp after a `fade` (0.5 s); each Recap opens with a `wipe` from the right. Inside a part: `cut` between screens; `fade` only for a clear change of topic.
- Screen direction: processes and money flow run left → right (office/bank at left, Treasurer/addressee at right); the return of an article runs right → left.
- The beat-day line (`beat-day-line`) sits at the same place whenever it appears (centre x 960, y 620, scale 1): dot 1 तैयारी, dot 2 Beat, dot 3 हिसाब; Parts 1–2 light dot 1, Parts 3–4 dot 2, Parts 5–7 dot 3 (except s195–s197, where the voice walks the whole day and the lit dot follows it 1 → 2 → 3, ending on 3).
- Key-term stamp cards always sit top-left of the content area (x 120–1020, y 170–530) when beside an explanation, or centred when alone.
- `state.json` is `{}`: nothing physical changes across scenes.

## s001
Continues: no
Section label: OVERVIEW
Idea: The topic is already readable at frame one: a big red stamp card "Head Postman · Postman" beside a real postman cut-out; then "कर्तव्य" and "मनाही" land as pills, and a line sets up "पहली ज़िम्मेदारी". In: cut (video start). Framing: wide, no camera move.
Layout: stamp-term-card scale 1.18 at x 120–1182, y 190–615: "Head Postman · Postman" white Inter bold 70px (y 370), "प्रधान डाकिया · डाकिया" #fde9a6 52px (y 455). Photo x 1240–1800, y 300–900. Pills y 700–810: #pill-duty x 160–560 (sand, ink "कर्तव्य" 56px); #pill-no x 620–1020 (sand, slate "मनाही" 56px + small slate cross). #first-line x 160, y 910: "Postman की पहली ज़िम्मेदारी" red 52px.
Component: key-term — only the stamp card; drop the meaning card and chain.
Photo: postman-delivering-parcel-cutout — paper cut-out (vs-cutout), tilted 1.5°, grey credit beneath; drawn fallback: postman-bag-icon scale 1.6 in the same place.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card (both lines) and cut-out already on screen: the hook |
| 1.54 | — | — | `pulse` #title-card {amount: 0.06} on "Head" |
| 3.96 | — | — | `pop` #pill-duty on "कर्तव्य" |
| 5.58 | — | — | `pop` #pill-no on "मनाही" |
| 7.12 | — | — | `words` #first-line {gap: 0.2} on "पहली"; all holds to the cut |

## s002
Continues: no
Section label: OVERVIEW
Idea: The Postman's first duty, literally: articles delivered right, eMOs paid right; then a cut to Head Postman and his three areas. In: cut. Framing: wide.
Layout: shot #first: heading "Postman की पहली ज़िम्मेदारी" red 56px centred y 220; two white cards (#ead9a8 border) x 160–900 and x 1020–1760, y 300–880. Left: envelope-icon (1.2) + parcel-icon (1.0) y 360–600, "सौंपे गए articles" / "की सही delivery" 48px y 700/770. Right: rupee-notes-bundle 1.4 y 380–600, "eMOs का सही payment" 48px y 735. Shot #hp: stamp-term-card top-left x 120–1020, y 170–530 ("Head Postman" 96px, "प्रधान डाकिया" 52px); "बड़े offices में" 56px ink x 1100, y 330; three chips 480×280 at x 160 / 720 / 1280, y 640–920: #chip-cash (rupee-notes-bundle 0.6 + "Cash" 56px bold), #chip-del (envelope-icon 0.6 + "Delivery"), #chip-check (drawn magnifier + "जाँच").
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#first'],[5.74,'#hp']]; heading on screen |
| 1.08 | — | — | `pop` envelope, parcel {stagger: 0.15} on "articles" |
| 1.98 | — | — | `fade` left lines on "सही" |
| 3.82 | — | — | `pop` rupee bundle on "eMOs"; 4.58 `fade` right line |
| 5.74 | — | — | #hp: Head Postman card already there |
| 6.62 | — | — | `fade` "बड़े offices में" |
| 8.02 | — | — | `pop` #chip-cash on "cash" |

## s003
Continues: s002
Section label: OVERVIEW
Idea: The last two chips land; then "the whole picture in one line": the beat-day line draws on and its three dots pulse. In: cut. Framing: wide.
Layout: shot #hp as s002. Shot #line: heading #h-pic "पूरी तस्वीर, एक line में" red 56px centred y 230; beat-day-line at centre (960, 620), scale 1 (x 160–1760, y 470–770; dots at x 580 / 960 / 1340). #h-day (hidden swap target): "Postman का दिन: तीन हिस्से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#hp'],[4.06,'#line']]; card + Cash chip carried; `pop` #chip-del on "delivery" |
| 1.42 | — | — | `pop` #chip-check on "जाँच" |
| 2.08 | — | — | `pulse` three chips {stagger: 0.12} on "खास काम" |
| 4.06 | — | — | #line: heading on screen |
| 5.40 | — | — | `draw` #beat-line {dur: 1.0} on "line" |
| 6.28 | — | — | `swap` #h-pic {to: '#h-day'} on "Postman का दिन" |
| 7.52 | — | — | `pulse` #dot-1, #dot-2, #dot-3 {stagger: 0.15} on "तीन" |

