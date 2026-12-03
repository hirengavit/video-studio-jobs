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

## s092
Continues: no
Section label: PART 4 · PROHIBITIONS
Idea: Part 4 opens; then the bag that carries nothing for the public. In: fade (0.5). Framing: wide, no camera move.
Layout: shot #title (0–4.35): chapter-title full frame. Shot #ban (4.35–): heading y 200 centred; postman-bag-icon x 160–460, y 430–730 with dashed arrow right to x 600 (slate cross on it); four white paper chips in a 2×2 grid x 620–1780, y 320–960 (each ~560×290): English 56 px bold, Hindi 40 px beneath.
Component: chapter-title — "PART 4 · भाग 4", title "Prohibitions / and loss reports", Hindi "मनाही वाले काम, और article खोने की report", "Part 4 of 7 · भाग 4 / 7"; stamp window holds postman-bag-icon, value "04".
Shots: [[0,'#title'],[4.35,'#ban']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title on screen (fade in) |
| 0.60 | — | — | `underline` Hindi title (yellow); `draw` bag in stamp |
| 4.35 | — | — | cut to #ban: `fade` heading "Duty पर: जनता की ओर से कुछ नहीं बाँटना"; bag on screen |
| 5.00 | — | — | `draw` arrow; `pop` slate cross on it ("नहीं") |
| 6.41 | — | — | `pop` chip "advertisements / विज्ञापन"; 6.9 `strike` |
| 8.12 | — | — | `pop` "handbills / पर्चे"; 8.6 `strike` |
| 9.47 | — | — | `pop` "trade circulars / व्यापारिक परिपत्र"; 10.0 `strike` |
| 12.29 | — | — | `pop` "notice / सूचना"; 12.7 `strike`; hold |

## s093
Continues: no
Section label: PART 4 · PROHIBITIONS
Idea: Private request = not postal work; Direct Post is different. In: cut. Framing: wide.
Layout: left sand panel x 120–900, y 200–960: drawn shop awning (red/sand stripes) x 180–440 y 260–460 labelled "दुकानदार", small drawn house x 560–800 labelled "पड़ोसी"; postman-bag-icon (scale 0.7) x 400–610, y 560–770; slate line "डाक का काम नहीं" y 880 (48 px). Right white panel x 1020–1800: stamp-term-card scale 0.8 at x 1050–1770, y 220–508; green list below y 600–940.
Component: key-term — only the stamp card; drop the meaning card and chain.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left sand panel with postman-bag-icon already on screen |
| 0.33 | — | — | `draw` shop awning + label "दुकानदार" |
| 1.37 | — | — | `draw` house + "पड़ोसी"; dashed arrows to bag |
| 4.37 | — | — | `fade` slate "डाक का काम नहीं"; `pop` slate cross over bag |
| 5.86 | — | — | `stamp` card "Direct Post" (white bold 72) / "डायरेक्ट पोस्ट" (pale yellow 44) |
| 7.28 | — | — | `underline` "अलग" — grey note under card "अलग है" fades |
| 10.94 | — | — | `fade` line "ठीक से दिए गए pamphlets" (44 px) y 640 |

## s094
Continues: s093
Section label: PART 4 · PROHIBITIONS
Idea: Direct Post material is assigned work; promoting PLI/RPLI too. In: cut. Framing: wide.
Layout: shot #dp keeps s093 exactly. Shot #promo (5.82–): three red stamp chips in a row y 330–610 (each 500×280, x 120–620, 710–1210, 1300–1800): English 60 px bold, Hindi 40 px pale yellow; drawn ink megaphone x 860–1060 y 700–860 with label "प्रचार" 56 px beside it at x 1100.
Shots: [[0,'#dp'],[5.82,'#promo']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s093 layout carried (Direct Post card, "pamphlets" line) |
| 0.84 | — | — | `fade` "या brochures" beside pamphlets |
| 3.44 | — | — | `fade` green line "Postman को सौंपा गया काम" y 760 + green tick `draw` |
| 5.82 | — | — | cut to #promo: `pop` "PLI / डाक जीवन बीमा" |
| 6.62 | — | — | `pop` "RPLI / ग्रामीण डाक जीवन बीमा" |
| 9.46 | — | — | `pop` "Business Development products / व्यवसाय विकास उत्पाद" |
| 11.16 | — | — | `draw` megaphone; `fade` "प्रचार" |

