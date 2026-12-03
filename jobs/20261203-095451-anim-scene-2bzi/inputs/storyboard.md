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

## s128
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: The mark is proof of what it says; three kinds of people put it. In: cut. Framing: wide, still.
Layout: top band y 180–380: `postage-due-mark` 0.45 at x 140–320; text 56 px x 360, y 300: "ऐसा mark = उसमें लिखी बात का सबूत". Three white cards y 440–800 (x 120–640, 700–1220, 1280–1800), red badges 1–3: card 1 "Postmaster" 56 px bold + "डाकपाल" 36 px; card 2 "संबंधित supervisor" 44 px + "और delivery का काम पाए officials" 40 px; card 3 empty slot for s129. Strip y 830–990 kept for s129.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | mark icon on screen |
| 0.48 | — | — | text `fade`; `highlight` "सबूत" at 2.30 |
| 3.90 | — | — | badges 1–3 `pop` (stagger 0.15) on "तीन" |
| 5.80 | — | — | card 1 `slide` from below |
| 7.02 | — | — | card 2 `slide`; line 2 `fade` at 9.08 |

## s129
Continues: s128
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Third group, the Postman or authorised delivery person; in a Branch Office the GDS BPM and delivering GDS do it. In: cut. Framing: wide, still.
Layout: as s128. Card 3: "Postman" 56 px bold + "या authorised delivery person" 40 px. Sand strip x 120–1800, y 830–990: left "Branch Office" 52 px bold + "शाखा डाकघर" 36 px (x 160); right x 700: "GDS Branch Postmaster" 48 px bold (y 895), "+ delivery करने वाला GDS" 44 px (y 960).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s128 screen |
| 0.42 | — | — | card 3 `slide` with "Postman" |
| 2.18 | — | — | card 3 line 2 `fade` |
| 3.94 | — | — | strip `slide` from below with "Branch Office" + Hindi |
| 6.62 | — | — | "GDS Branch Postmaster" `fade` |
| 9.46 | — | — | "+ delivery करने वाला GDS" `fade` |

## s130
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: The records table, row 1: Postman's book, MS-27. In: fade (0.4). Framing: wide, still; the table holds through s132.
Layout: table card x 120–1800, y 180–870; red header y 180–260, white 40 px labels "रिकॉर्ड · फ़ॉर्म · किसकी पावती / क्या दर्ज" at x 160 / 640 / 900. Rows y 270–470, 470–670, 670–870 (cream/white). Col 1 x 140–600 (icon + term 52 px + Hindi 36 px), col 2 x 640–860 (form no. 64 px bold red), col 3 x 900–1780 (Hindi 40 px, two lines). Row 1 icon: `postmans-book` 0.14. Note strip y 890–980 kept for s132.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table frame + header on screen |
| 2.14 | — | — | row 1 col 1 icon `pop` + "Postman's book" / "डाकिए की पुस्तक" `fade` |
| 3.86 | — | — | "MS-27" `stamp` |
| 6.38 | — | — | col 3 "सौंपा गया काम" `fade` |
| 8.46 | — | — | "लौटाए items, documents और पैसे की पावती" `fade` |
| 11.72 | — | — | `highlight` "पावती" |

