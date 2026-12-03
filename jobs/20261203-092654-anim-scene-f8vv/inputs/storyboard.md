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

## s011
Continues: no
Section label: PART 1 · HEAD POSTMAN
Idea: The three-group duties table (the screen-notes table); group 1 Cash और सुरक्षा fills: money both ways, and where to. In: cut. Framing: wide.
Layout: white table card x 120–1800, y 170–960; red header row y 170–290 with three headers white 44px: "Cash और सुरक्षा" (x 120–680), "Delivery" (680–1240), "जाँच" (1240–1800). Col 1: rupee-notes-bundle 0.6 at (400, 380); → arrow and ← arrow beside it with grey 36px "ले जाना" / "लाना"; lines 44px y 540 / 596 / 652 / 708. Cols 2–3: a faint grey envelope-icon / magnifier centred until they fill.
Component: compare-table — three columns, header row only, body entries as lines.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with all three headers on screen |
| 1.08 | — | — | `underline` header 1 {color: '#f2b705'} on "cash" |
| 3.92 | — | — | `pop` rupee bundle; 4.50 `draw` → arrow; 6.32 `draw` ← arrow |
| 8.06 | — | — | `fade` "Treasury" |
| 9.18 | — | — | `fade` "sub-treasury"; 10.18 `fade` "bank" |
| 11.32 | — | — | `fade` "town Sub Offices तक"; holds |

## s012
Continues: no
Section label: PART 1 · HEAD POSTMAN
Idea: The security case, literal: a Postman carrying many insured articles, or eMOs worth a large total. In: cut. Framing: wide.
Layout: heading "सुरक्षा का काम" red 56px x 160, y 230. Photo x 160–620, y 330–790 with "Postman" 52px bold / "डाकिया" 36px below (y 860/905). insured-envelope-emblem 0.9 at x 770–1238, y 360–684; "Insured articles" 48px bold / "बीमित वस्तुएँ" 36px (y 760/810). rupee-notes-bundle 1.5 at x 1365–1755, y 400–640; "eMOs" 52px bold / "ई-मनीऑर्डर" 36px (y 760/810); "कुल रकम: काफ़ी बड़ी" 44px on #fde9a6 band, y 905.
Photo: postman-mail-bag-india — framed white-border paper photo, tilted -1.5°, slice crop, grey credit; drawn fallback: postman-bag-icon scale 1.4.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 3.18 | — | — | `pop` photo group on "Postman" |
| 4.74 | — | — | `pop` emblem on "insured"; 5.42 `fade` its label |
| 7.74 | — | — | `pop` rupee bundle + label on "eMOs" |
| 10.36 | — | — | `fade` "कुल रकम: काफ़ी बड़ी" |
| 11.28 | — | — | `pulse` rupee bundle on "बड़ी"; holds |

## s013
Continues: no
Section label: PART 1 · HEAD POSTMAN
Idea: The Postmaster may order the Head Postman to go with that Postman: for more security, and only on the order. In: cut. Framing: wide.
Layout: post-office-icon 1.2 at x 180–492, y 260–548; #order-label "Postmaster का आदेश" 48px centred x 336, y 640. stamp-term-card 0.6 at x 720–1260, y 300–516 ("Head Postman" 60px / "प्रधान डाकिया" 36px). postman-bag-icon 0.8 at x 1400–1640, y 290–530, "Postman" 48px bold / "डाकिया" 36px (y 590/635). Sand bracket x 720–1700, y 680 under both; "साथ जाए" 52px y 740. Bottom: ink shield + "मकसद: ज़्यादा सुरक्षा" red 56px centred y 890.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | post-office icon on screen |
| 0.26 | — | — | `fade` #order-label on "Postmaster" |
| 2.92 | — | — | `slide` HP card {from: 'left', dist: 120} on "Head Postman" |
| 3.80 | — | — | `pop` bag + label on "उसके" |
| 4.54 | — | — | `draw` bracket; `fade` "साथ जाए" |
| 6.68 | — | — | `draw` shield; `fade` bottom line |
| 10.64 | — | — | `highlight` #order-label {color: '#fde9a6', opacity: 1} on "Postmaster के आदेश" |

