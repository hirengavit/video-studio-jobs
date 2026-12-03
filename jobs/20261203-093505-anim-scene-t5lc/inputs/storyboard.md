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

## s066
Continues: no
Section label: PART 3 · CORRECT DELIVERY
Idea: dues on an article; the article is given only when the full amount is paid. In: cut. Framing: wide.
Layout: title "अब रकम: article पर बाकी" 60 px red (160, 210). Left: parcel-icon scale 1.5 (x 180–540, y 300–600); postage-due-mark scale 0.4 stamped on it. Right: 2×2 chip grid (white, ink outline, 470×120): (700,300) (1230,300) (700,450) (1230,450). Chips: "Postage / डाक शुल्क", "Customs duty / सीमा शुल्क", "कोई और रकम" (s066), 4th slot left for s067. Rule card (red) x 160–1760, y 680–900: white 56 px "पूरी रकम मिलने पर ही article".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + parcel already on |
| 1.68 | — | — | `stamp` postage-due-mark on parcel; `pop` chip "Postage", Hindi fades 0.5 later |
| 2.70 | — | — | `pop` chip "Customs duty" + Hindi |
| 4.10 | — | — | `pop` chip "कोई और रकम" |
| 6.46 | — | — | `slide` rule card from down (empty) |
| 6.72 | — | — | `words` "पूरी रकम मिलने पर ही article" |
| 7.56 | — | — | "पूरी रकम" (own `<text>`) `color` to #fde9a6 |

## s067
Continues: s066
Section label: PART 3 · CORRECT DELIVERY
Idea: the 4th due (collected on delivery) joins; then two rules side by side: no duty to give change; unreasonable delay → article back to office. In: cut. Framing: wide.
Shots: #dues 0 (s066 layout), #rules 3.96.
Layout #rules: two white cards y 260–900: left x 140–900 (rupee-notes-bundle scale 1.3 top, Hindi 52 px "छुट्टे पैसे देना" / "Postman बाध्य नहीं"), right x 1020–1780 (top: drawn house at right x 1640, post-office-icon scale 0.8 at left x 1100, envelope-icon scale 0.5 between; Hindi "बेवजह देर" / "article वापस office").
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s066 screen as it ended |
| 0.66 | — | — | `pop` 4th chip "Delivery पर वसूली रकम भी" |
| 3.96 | — | — | shot #rules: left card on with rupee bundle; 4.62 `words` "छुट्टे पैसे देना" |
| 6.62 | — | — | `words` "Postman बाध्य नहीं"; 7.12 `underline` "नहीं" |
| 7.92 | — | — | `pop` right card, house + office icons; `words` "Addressee बेवजह देर करे" |
| 10.88 | — | — | `move` envelope from house to office (by [-420, 0], right → left) |
| 12.12 | — | — | `words` "article वापस office"; `highlight` "वापस office" |

## s068
Continues: no
Section label: PART 3 · CORRECT DELIVERY
Idea: refused article: no duty to pay; the Postman writes "Refused" across the cover. In: cut. Framing: wide.
Layout: left text column x 140–900, Hindi 52 px at y 300, 420, 560. Right: envelope-icon scale 3 (720×480) x 1000–1720, y 260–740; label under it "Refused" bold 64 px + "अस्वीकृत" 36 px grey (y 830, 890).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | big envelope already on; line 1 `words` "Addressee article न लेना चाहे" |
| 3.08 | — | — | `words` line 2 "तो रकम देने को बाध्य नहीं"; 4.40 `underline` "बाध्य नहीं" |
| 5.30 | — | — | `words` line 3 "Postman cover पर आड़ा लिखता है:" |
| 6.82 | — | — | `reveal` (from left, dur 0.9) handwritten ink "Refused" rotated −20° across the envelope |
| 8.06 | — | — | `fade` label "Refused / अस्वीकृत" under envelope |

