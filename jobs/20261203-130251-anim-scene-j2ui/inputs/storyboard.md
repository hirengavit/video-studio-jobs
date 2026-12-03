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

## s028
Continues: s027
Section label: PART 1 · HEAD POSTMAN
Idea: Row 3: drawing vouchers are signed on the back of the lower office copy; then an example begins: day 1, money from the bank. In: cut. Framing: wide.
Layout: shot #table as s027; row 3: "Drawing voucher" 44px bold / "निकासी voucher" grey 36px (chain area); result "नीचे की office copy के पीछे signature". Shot #example: heading "उदाहरण" red 56px x 160, y 215; red pill "दिन 1" x 120–270, y 350–410; treasury-bank-icon 0.8 at x 320–528, y 290–482; stamp-term-card 0.5 "Head Postman" x 760–1210, y 290–470; sand card 420×180 x 1380–1800 "Treasurer" 52px / "खजांची" 36px; arrows x 545–745 and x 1225–1365 at y 380, rupee-notes-bundle 0.45 on each.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#table'],[8.06,'#example']]; carried |
| 1.28 | — | — | `pop` row 3 strip + "Drawing voucher" |
| 4.84 | — | — | `fade` result; 6.30 `underline` {words: 'पीछे', color: '#f2b705'} |
| 8.06 | — | — | #example: heading, "दिन 1", bank on screen |
| 9.13 | — | — | `pop` HP card; 10.45 `pulse` bank |
| 11.83 | — | — | `draw` bank → HP arrow + `pop` rupee on "निकालकर" |

## s029
Continues: s028
Section label: PART 1 · HEAD POSTMAN
Idea: Day 1 ends with the Treasurer's receipt in MS-27; day 2 the Treasurer hands money back for the bank. In: cut. Framing: wide.
Layout: as s028 #example. Line 1 "MS-27 में Treasurer की पावती" 44px centred y 540. Day 2: pill "दिन 2" x 120–270, y 660–720; bank x 320–528, y 600–792; HP card x 760–1210, y 600–780 (s030); Treasurer card x 1380–1800, y 600–780; arrows run ← (x 1365→1225 and, in s030, 745→545).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#example']]; day 1 carried |
| 0.75 | — | — | `pop` Treasurer card |
| 1.35 | — | — | `draw` HP → Treasurer arrow + `pop` rupee on "दी" |
| 2.82 | — | — | `fade` line 1; 6.35 `highlight` {words: 'पावती'} |
| 7.76 | — | — | `pop` "दिन 2" |
| 8.44 | — | — | `pop` day-2 Treasurer card; 9.29 `pop` day-2 bank |
| 10.73 | — | — | `draw` ← arrow from Treasurer + `pop` rupee on "रकम दी" |

## s030
Continues: s029
Section label: PART 1 · HEAD POSTMAN
Idea: Day 2: the Head Postman signs in A.C.G. 2. Then "Exam angle": a ticked list of his correct duties begins. In: cut. Framing: wide.
Layout: shot #example as s029; line 2 "A.C.G. 2 में signature" 44px centred y 850. Shot #exam: heading "परीक्षा के लिए: Head Postman के काम" red 52px x 160, y 230; four white strips x 140–1780, 130 tall, at y 290 / 450 / 610 / 770; green tick circle at x 200 (drawn when said), text 44px from x 280.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#example'],[4.68,'#exam']]; carried |
| 0.55 | — | — | `pop` day-2 HP card; 0.76 `draw` ← arrow to bank + `pop` rupee |
| 2.44 | — | — | `fade` line 2; 3.12 `highlight` {words: 'signature'} |
| 4.68 | — | — | #exam: heading on screen |
| 7.30 | — | — | `pop` strip 1; `reveal` "treasury, bank, town Sub Offices तक पैसा ले जाना और लाना" {from: 'left', dur: 4.4} |

