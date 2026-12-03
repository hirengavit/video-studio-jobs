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

## s018
Continues: no
Section label: PART 1 · HEAD POSTMAN
Idea: Accountable item: only two delivery attempts; if both fail, no third trip. In: cut. Framing: wide.
Layout: stamp-term-card 0.75 at x 130–805, y 190–460 ("Accountable item" 60px / "लेखा-योग्य वस्तु" 40px); insured-envelope-emblem 0.8 at x 260–676, y 560–848. Right: heading #h-att "Delivery के प्रयास" red 52px centred x 1360, y 230; attempt cards 240×300, y 320–620, at x 960 / 1240 / 1520: numeral 120px ink + "प्रयास" 40px; card 3 dashed slate outline. "दोनों असफल" grey 48px y 720; "→ फिर delivery पर नहीं" slate 48px y 800 (x 960–1760).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 1.18 | — | — | `pop` cards 1, 2 {stagger: 0.15} on "दो" |
| 3.14 | — | — | `pop` term card; 3.64 `fade` Hindi; 4.04 `pop` emblem |
| 6.28 | — | — | `pulse` cards 1–2 on "दो ही" |
| 8.88 | — | — | `fade` "दोनों असफल" |
| 11.26 | — | — | `pop` card 3; 11.86 `pop` slate cross over it + `fade` "फिर delivery पर नहीं" |

## s019
Continues: s018
Section label: PART 1 · HEAD POSTMAN
Idea: His re-issue counts inside those two attempts; it's not a third. Then a refused article: cut to addressee and envelope. In: cut. Framing: wide.
Layout: shot #att = s018; #h-new (swap target) "Head Postman का दोबारा ले जाना" red 48px. Yellow rounded outline round cards 1–2 (x 940–1500, y 300–640). Shot #refused: sand card x 160–560, y 440–640 ("Sender" 56px bold / "प्रेषक" 40px); envelope-icon 1.5 at x 1000–1360, y 480–720; drawn ink house x 1480–1760, y 400–720, "Addressee" 48px bold / "पाने वाला" 36px (y 790/840); grey stamp on envelope "Refused" 40px / "लेने से मना" 36px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#att'],[8.32,'#refused']]; s018 carried |
| 0.32 | — | — | `swap` #h-att {to: '#h-new'} |
| 3.48 | — | — | `draw` yellow outline on "दो प्रयासों" |
| 5.74 | — | — | `pulse` card 3 on "तीसरा" |
| 8.32 | — | — | #refused: house + envelope on screen |
| 9.12 | — | — | `fade` addressee label |
| 11.06 | — | — | `stamp` refused mark on "मना"; sender card waits for s020 |

## s020
Continues: s019
Section label: PART 1 · HEAD POSTMAN
Idea: The refused article goes straight back to the sender (right → left); then the table again: group 3, जाँच, when he is free. In: cut. Framing: wide.
Layout: shot #refused as s019 (sender card waits hidden); yellow pill #fde9a6 "तुरंत" #8a5d00 48px at x 640–940, y 470; arrow x 980→580, y 600. Shot #table = s014 table, cols 1–2 full and grey: col 2 "absent Postman की जगह" · "NDC (Head Office)" · "unclaimed या refused दोबारा (Rule 86)" · sand note 38px "Accountable item: दोबारा ले जाना = 2 प्रयासों में, तीसरा नहीं" (y 700–900). Header 3 gets "(फुर्सत में)" #fde9a6 36px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#refused'],[4.74,'#table']]; s019 carried |
| 1.20 | — | — | `pop` "तुरंत" pill |
| 2.10 | — | — | `pop` sender card; 3.14 `draw` ← arrow on "लौटता" |
| 4.74 | — | — | #table on screen |
| 5.90 | — | — | `underline` header 3 {color: '#f2b705'} on "जाँच" |
| 9.44 | — | — | `pop` "(फुर्सत में)" on "फुर्सत" |

