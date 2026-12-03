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

## s085
Continues: s084
Section label: PART 3 · CORRECT DELIVERY
Idea: "and since when"; then the identifier's duties: payee's permanent address on the eMO, his own address below his signature in the Identifier's Certificate. In: cut. Framing: wide.
Shots: #table 0, #identifier 1.68.
Layout #identifier: heading "पहचान करने वाला" 60 px red (160, 210). Left: drawn eMO form (white, ink, red header "eMO", grey rows) x 160–860, y 290–940; highlighted row "payee (पाने वाला) का स्थायी पता" 44 px. Right: stamp-term-card scale 0.85 x 980–1745, y 180–486: "Identifier's Certificate" / "पहचानकर्ता का प्रमाणपत्र"; drawn certificate (white, #ead9a8 border) x 1020–1720, y 540–960 with grey rows, signature line y 780 and address lines under it.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, #r3 highlighted |
| 0.60 | — | — | `words` "और कब से"; `underline` "कब से" |
| 1.68 | — | — | shot #identifier: heading; eMO form `draw` |
| 3.10 | — | — | `pulse` eMO header; 4.56 `words` row "payee का स्थायी पता" |
| 5.52 | — | — | `highlight` "स्थायी पता" |
| 7.78 | — | — | `stamp` term card; Hindi `fade` 8.30; certificate `draw` 9.82 |
| 10.38 | — | — | `write` signature scribble; 11.72 `write` grey address lines under it + label "अपना पता" |

## s086
Continues: s085
Section label: PART 3 · CORRECT DELIVERY
Idea: if the identifier refuses these details, extra caution; if identification is not complete and clear… (stop screen begins). In: cut. Framing: wide.
Shots: #identifier 0, #stop 7.26.
Layout #identifier: as s085, plus a slate note strip over the certificate's foot x 1020–1720, y 860–960. #stop: condition card (white, ink) x 160–1760, y 190–330: Hindi 56 px "पहचान पूरी और साफ़ न हो"; below y 420–900: right house (drawn, x 1500–1720), left post-office-icon scale 1.2 (x 200–512); envelope-icon + rupee-notes-bundle at the house (x 1260).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s085 screen |
| 1.60 | — | — | `strike` (slate) over the certificate's address lines + "मना करे" slate tag |
| 2.92 | — | — | `fade` slate strip: "→ Postman और ज़्यादा सावधान" |
| 5.12 | — | — | `highlight` "और ज़्यादा सावधान" |
| 7.26 | — | — | shot #stop: house, office, envelope + notes on; `words` condition |
| 7.81 | — | — | `highlight` "पूरी और साफ़" |
| 8.81 | — | — | `underline` "न" |

## s087
Continues: s086
Section label: PART 3 · CORRECT DELIVERY
Idea: delivery/payment is stopped; the article or eMO goes back to the office and the claimant is called to the office. In: cut. Framing: wide.
Layout: as s086 #stop. Round red postmark "रोक" (r 110) at (1260, 520). Labels y 820: under the moving items "Article / eMO → office वापस"; intimation-slip scale 1 at the house (x 1460, y 720) with Hindi "दावेदार: office आएँ".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | condition card, house, office, envelope + notes |
| 0.46 | — | — | `fade` grey "delivery / payment" over the items |
| 1.96 | — | — | `stamp` postmark "रोक" |
| 3.82 | — | — | `move` envelope + notes right → left to the office (by [-760, 0], soft) |
| 6.13 | — | — | `words` label "office वापस" |
| 7.86 | — | — | `pop` intimation-slip at house; `words` "दावेदार: office आएँ" 9.36 |

