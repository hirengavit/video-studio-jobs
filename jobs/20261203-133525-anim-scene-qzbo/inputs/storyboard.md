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

## s117
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Part 5 opens; then the undelivered article goes back from the beat to the office. In: fade (0.5). Framing: wide, no camera move.
Shots: `#title` 0, `#beat` 3.78.
Layout: #title = chapter-title full frame. #beat: header text centred y 230 (52 px); `beat-day-line` at centre (960, 620), dot labels under dots y 720 (40 px grey: तैयारी · Beat · हिसाब); envelope at the houses (x 1400, y 560); pill "संबंधित Assistant" under post office (x 120–560, y 820–900); pill with drawn clock "Postmaster का तय घंटा" (x 120–760, y 330–420).
Component: chapter-title — kicker "PART 5 · भाग 5", English "Returns / and Accounts", Hindi "वापसी, और दिन का हिसाब", progress "Part 5 of 7 · भाग 5 / 7", subtitle dropped; stamp window holds piece:rupee-notes-bundle, value "05".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp, kicker and English title on screen; icon `draw` in the window |
| 0.30 | — | — | Hindi title `fade`; yellow underline `draw` (0.9) |
| 1.20 | — | — | progress dots `fade` |
| 3.78 | — | — | shot #beat: line, dot labels, envelope-icon at houses; #dot-3-lit `pop`; header `fade` "जो articles deliver नहीं हुए" |
| 5.54 | — | — | pill "संबंधित Assistant" `pop` at the post office |
| 6.18 | — | — | envelope `move` by [-1180, 0] (1.0 s, right → left) to the post office |
| 8.46 | — | — | clock pill `pop`; 9.50 `underline` words "तय घंटा" |

## s118
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Two limits side by side: the Postmaster's set hour, and 24 hours as the upper limit. In: cut. Framing: wide, still.
Layout: left white card x 120–900, y 190–540: drawn ink clock (r 80) + "Postmaster का तय घंटा" 52 px + grey "वापसी इसी घंटे पर" 40 px. Right `stamp-term-card` scale 0.86 at x 1030–1800, y 210–520: "24 घंटे" white 104 px, Hindi beneath "ऊपरी सीमा" pale yellow 48 px. Grey line centred y 640 (44 px): "Postman कोई article 24 घंटे से ज़्यादा अपने पास नहीं रखता". Space y 700–980 kept for s119.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card on screen |
| 2.22 | — | — | right card `stamp`, "24 घंटे" inside it |
| 4.00 | — | — | grey line `fade` |
| 6.03 | — | — | both cards `pulse` (stagger 0.3) on "दोनों" |
| 8.05 | — | — | `highlight` "24 घंटे" |
| 9.77 | — | — | "ऊपरी सीमा" `fade` under it |

## s119
Continues: s118
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: A time bar: the set hour comes first, so the return happens then; 24 hours gives no licence to wait. In: cut. Framing: wide, still.
Layout: cards and grey line stay. Bar y 780–820, x 200–1720 (grey track, ink ends); left label "लौटना" 40 px under x 200; marker A (yellow #f2b705 tick) at x 760 with label "तय घंटा" above (y 750); marker B (grey) at x 1700 label "24 घंटे"; green label "वापसी यहीं" under A (y 900); dashed slate arrow A → B with label "टालना" (y 900, x 1150).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s118 screen as it ended |
| 1.16 | — | — | track `draw` (0.8) + "लौटना" `fade` |
| 3.70 | — | — | marker A + "तय घंटा" `pop` |
| 5.66 | — | — | green tick `draw` at A + "वापसी यहीं" `fade` |
| 7.70 | — | — | marker B + "24 घंटे" `pop` |
| 10.36 | — | — | dashed arrow `draw` + "टालना" `fade` |
| 11.10 | — | — | "टालना" `strike` (slate) + slate cross `draw` at 11.56 |

