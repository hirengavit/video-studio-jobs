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

## s120
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Unregistered undelivered letter mail has its own rule: it goes to the Postmaster, or to the official given that work. In: cut. Framing: wide, still.
Layout: label top-left x 140, y 250 (48 px): "बिना registration वाली undelivered letter mail"; pill "नियम अलग" (soft yellow) x 1380–1780, y 200–290. `envelope-icon` scale 1.8 at x 140–572, y 400–688. Two arrows right: card 1 x 1100–1800, y 360–580 with `post-office-icon` 0.5 + "Postmaster" 56 px bold + "डाकपाल" 36 px; card 2 x 1100–1800, y 680–940: "ज़िम्मेदार official" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope on screen |
| 0.50 | — | — | label `fade`; `underline` "undelivered" at 1.66 |
| 3.52 | — | — | pill `pop`; `highlight` at 3.84 |
| 5.36 | — | — | arrow 1 `draw`; card 1 `slide` from right |
| 7.90 | — | — | arrow 2 `draw` (dashed) |
| 9.08 | — | — | card 2 `pop` |

## s121
Continues: s120
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Finish the official card; then the Postman's book entry returns and the four tasks are announced. In: cut. Framing: wide.
Shots: `#prev` 0 (s120 layout), `#four` 2.18.
Layout #four: `postmans-book` scale 0.6 at x 140–680, y 260–572; under it "Postman's book" 52 px + "डाकिए की पुस्तक" 36 px (y 620/665). `envelope-icon` 1.2 at x 160–448, y 720–912; chip "eMO" (sand, 52 px) x 500–680, y 780–860. Right: red title "वापसी पर Postman के 4 काम" 56 px at x 800, y 240; four white step cards x 900–1800, h 140, y 300/460/620/780, red badges 1–4 at x 840.
Component: step-list — four cards, no Hindi sublines under English; text arrives in s122–s123; closing chip dropped.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s120 screen |
| 0.84 | — | — | grey line "जिसे ये काम सौंपा गया" `fade` in card 2 |
| 2.18 | — | — | shot #four: book on screen; its label `fade` |
| 3.74 | — | — | envelope `pop`; 4.52 "eMO" chip `pop` |
| 6.94 | — | — | title `fade`; four step cards + badges `slide` from right (stagger 0.12) |

