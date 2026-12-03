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

## s075
Continues: no
Section label: PART 3 · CORRECT DELIVERY
Idea: exam trap: refusing the acknowledgement ≠ refusing the delivery receipt; then a new point: an accountable item suspected of tampering. In: cut. Framing: wide.
Shots: #trap 0, #tamper 7.66.
Layout #trap: red banner x 120–1800, y 170–420 (yellow warning triangle, "परीक्षा का जाल" pale yellow, white line "यहीं confusion"); two white cards y 470–820: left (yellow border) "Acknowledgement पर मना" / "article फिर भी deliver", right "Delivery receipt से मना"; big slate "≠" between (960, 640). #tamper: title band x 160–1760, y 170–280 with parcel-icon scale 0.4 left and Hindi 56 px "छेड़छाड़ के शक वाला accountable item"; grey tag "छोटे में".
Component: exam-trap — drop stamps/numbers and the remember bar; two term cards with ≠.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner on; `words` "Exam में यहीं confusion" 0.42 |
| 2.88 | — | — | `slide` left card (yellow border) |
| 4.78 | — | — | `slide` right card |
| 6.32 | — | — | `stamp` slate "≠"; `underline` "मना" on both cards (6.68) |
| 7.66 | — | — | shot #tamper: title band `words` |
| 10.97 | — | — | `fade` grey tag "छोटे में" |

## s076
Continues: s075
Section label: PART 3 · CORRECT DELIVERY
Idea: tampered item: opened at the post office before the Postmaster; inventory in two copies; addressee signs. In: cut. Framing: wide.
Layout: #tamper title band as s075. Step-list cards (white, red badge, Hindi 46 px) x 160–1760: #t1 y 300–460, #t2 480–640, #t3 660–820, #t4 840–1000 (s077). #t2 icon: two drawn overlapping sheets (white over sand, grey rows) at its right end (x 1560).
Component: step-list — 4 cards, no closing chip; last card plain.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title band + "छोटे में" tag |
| 0.67 | — | — | `pop` #t1 badge "1"; `words` "Post office में खोला जाता है" |
| 2.09 | — | — | `words` "Postmaster की मौजूदगी में"; 3.37 `highlight` "मौजूदगी" |
| 5.67 | — | — | `pop` #t2 badge "2"; `words` "सामान की inventory" |
| 6.85 | — | — | `pop` two sheets; `words` "दो copies में"; 7.93 `pulse` sheets |
| 9.67 | — | — | `pop` #t3 badge "3"; `words` "addressee का signature"; 11.45 `write` scribble beside |

## s077
Continues: s076
Section label: PART 3 · CORRECT DELIVERY
Idea: one signed copy goes to the sender with the unsigned POD; then the turn: the most important part, the right person. In: cut. Framing: wide.
Shots: #tamper 0, #person 6.28.
Layout #tamper: #t4 card y 840–1000: "signed copy → sender, साथ में बिना signature वाला POD"; small envelope-icon at its right sliding right → left (return direction). #person: centred, id-card-icon scale 1.6 (512×320) at (960, 470); Hindi 88 px "सबसे ज़रूरी: सही व्यक्ति" at y 800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–3 on; steps 1–2 grey |
| 0.33 | — | — | `pop` #t4 badge "4"; `words` "एक signed copy → sender" |
| 1.15 | — | — | `slide` envelope-icon from right (from: right) |
| 3.33 | — | — | `words` "साथ में बिना signature वाला POD"; 5.29 `highlight` "POD" |
| 6.28 | — | — | shot #person: id-card-icon `pop` |
| 7.00 | — | — | `words` "सबसे ज़रूरी:" |
| 8.32 | — | — | `words` "सही व्यक्ति"; `underline` yellow (0.6), holds to cut |

