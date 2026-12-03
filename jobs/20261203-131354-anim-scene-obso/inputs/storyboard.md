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

## s061
Continues: no
Section label: PART 3 · CORRECT DELIVERY
Idea: Part 3 opener, then the beat line: Postman stays on his beat and comes back only after delivering all. In: fade (0.5). Framing: wide, no camera move.
Shots: #title 0, #beat 4.42.
Layout: #title = chapter-title full frame. #beat: two Hindi lines 56 px centred at y 250 and y 350; `beat-day-line` centre (960, 620) scale 1, dot labels under dots (तैयारी · Beat · हिसाब, 40 px, grey), dot-2-lit shown; slate dashed side branch from dot-2 down-right to (1060, 900) ending in a slate cross; envelope-icon + parcel-icon scale 0.45 by the houses (x 1300–1520, y 470).
Component: chapter-title — kicker "PART 3 · भाग 3", title "Correct Delivery", Hindi "Beat पर सही delivery: रकम, receipt और पहचान", progress "Part 3 of 7 · भाग 3 / 7"; stamp icon = piece:envelope-icon, value "03". Grey subtitle becomes "Beat: Postmaster तय करता है".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, English title, stamp with envelope already on |
| 0.30 | — | — | `reveal` Hindi title; `draw` yellow underline (0.8) |
| 2.02 | — | — | `fade` subtitle "Beat: Postmaster तय करता है" on "Postmaster" |
| 4.42 | — | — | shot #beat: beat line + dot-2-lit on; `words` line 1 "Postman beat से हटकर नहीं जाता" |
| 6.02 | — | — | `draw` slate side branch; 6.54 `pop` slate cross, `underline` "नहीं" |
| 7.66 | — | — | `words` line 2 "हो सके तो, सारे articles deliver करके ही office वापस" |
| 9.73 | — | — | `pop` envelope + parcel at houses (stagger 0.15) |
| 12.02 | — | — | `draw` yellow arrow over the return loop to the post office (0.9) |

## s062
Continues: no
Section label: PART 3 · CORRECT DELIVERY
Idea: "निकलने से पहले: तीन सावधानियाँ" — a step list that builds one card per precaution (s062–s064). In: cut. Framing: wide, no camera move.
Layout: title 64 px red at (160, 220). Step cards white, x 160–1760, each 170 tall: #step-1 y 290–460, #step-2 y 490–660, (s064) #chip y 680–770 indented x 360–1760, #step-3 y 800–970. Each card: red numbered badge (x 200), icon tile (x 290–420), Hindi 44 px from x 460. Step 1 icon: envelope-icon with a grey scribble address.
Component: step-list — 3 cards plus one yellow chip under card 2; no closing green chip; cards Hindi only (postal terms inline in English).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title "निकलने से पहले" already on |
| 1.16 | — | — | `words` second title text ": तीन सावधानियाँ" (own `<text>` beside the first) |
| 2.70 | — | — | `pop` #step-1 card + badge "1" + envelope icon |
| 3.28 | — | — | `words` "पते की भाषा न पढ़ सके," |
| 5.64 | — | — | `words` line 2 "तो addressee का नाम article पर ऐसे लिखवाए" |
| 8.68 | — | — | `draw` a yellow ink line on the envelope (the name written in) |

## s063
Continues: s062
Section label: PART 3 · CORRECT DELIVERY
Idea: step 1 closes, step 2: never take another Postman's beat articles, with one exception. In: cut. Framing: wide.
Layout: as s062. Step 2 icon: postman-bag-icon. Exception chip (#chip, soft yellow #fde9a6, x 360–1760, y 680–770): "अपवाद: deposit में रखा article, पूछताछ के लिए निकाला गया" (second half lands in s064).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + step 1 as s062 end |
| 0.84 | — | — | `words` step 1 last line "कि वो पढ़ सके" |
| 2.06 | — | — | `pop` #step-2 card + badge "2" + bag icon; step 1 text `color` grey #6f6a63 |
| 2.58 | — | — | `words` "दूसरे Postman की beat के articles नहीं लेता" |
| 5.06 | — | — | `underline` "नहीं" (slate) |
| 6.34 | — | — | `slide` #chip from left: "अपवाद:" |
| 8.24 | — | — | `words` "deposit में रखा article," |

