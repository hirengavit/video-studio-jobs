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

## s198
Continues: no
Section label: PART 7 · PMA AND APT
Idea: the Head Postman supports the whole day: cash, security, standing in, checking. In: cut. Framing: wide.
Layout: stamp card x 120–1020, y 170–530 ("Head Postman" white 80, "प्रधान डाकिया" pale yellow 44). Four sand chips at right x 1100–1800, 120 tall, y 190 / 330 / 470 / 610. Bottom band x 120–1800, y 790–960: three small grey dots on a short drawn line (तैयारी · Beat · हिसाब, 36) and "इस पूरे काम को सहारा" red 56.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card on screen; "Head Postman" `pop` at 0.26 |
| 0.76 | — | — | `fade` "प्रधान डाकिया" |
| 1.68 | — | — | chip `pop` "cash"; 2.44 "सुरक्षा" |
| 3.20 | — | — | chip `pop` "absent की जगह काम" |
| 6.08 | — | — | chip `pop` "जाँच" |
| 6.72 | — | — | band `slide` up; mini line `draw` |
| 8.32 | — | — | `fade` "सहारा" text in; `underline` it |

## s199
Continues: no
Section label: PART 7 · PMA AND APT
Idea: exam angle on PMA: name, maker, update rule, return. In: cut. Framing: wide.
Layout: title "Exam angle · परीक्षा की नज़र से" red 56, y 210. Left: stamp-term-card scale 0.6 x 120–660, y 280–496 ("PMA" white 96); under it "Postman Mobile Application" bold 44 (y 570), "डाकिया मोबाइल अनुप्रयोग" grey 36 (y 625). Right white card x 760–1800, y 280–980, three rows (red number badges), Hindi 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title and empty-faced stamp card |
| 1.26 | — | — | `pop` "PMA" |
| 2.84 | — | — | `words` full name; 4.40 `fade` Hindi |
| 5.18 | — | — | right card `slide` from right with row 1 "CEPT, Mysuru ने बनाया" |
| 7.60 | — | — | row 2 `fade` "App में update, delivery slip के साथ-साथ" |
| 10.56 | — | — | `highlight` "साथ-साथ" |

## s200
Continues: s199
Section label: PART 7 · PMA AND APT
Idea: row 3 (return); then the same layout for APT. In: cut. Framing: wide.
Layout: #pma-exam as s199, row 3 y 760–960. #apt-exam: same title; stamp card "APT" + "उन्नत डाक प्रौद्योगिकी" under it; right card x 760–1800, y 280–760, two rows, 52 px.
Sub-shots: [0 '#pma-exam'], [5.60 '#apt-exam'].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 |
| 0.00 | — | — | row 3 `words` "वापसी Delivery PA को" |
| 2.04 | — | — | `fade` "articles मिलाकर, remarks के साथ" (40) |
| 5.60 | — | — | cut to #apt-exam: stamp card with "APT" and Hindi already on |
| 6.36 | — | — | row 1 `pop` "IT 2.0 के तहत" |
| 8.86 | — | — | row 2 `words` "unaccountable mail की delivery" |

