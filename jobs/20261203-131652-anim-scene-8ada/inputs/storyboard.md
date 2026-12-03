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

## s071
Continues: s070
Section label: PART 3 · CORRECT DELIVERY
Idea: last two examples; then who signs: addressee or authorised person signs the required receipt. In: cut. Framing: wide.
Shots: #examples 0, #sign 4.58.
Layout #sign: left two stacked cards x 140–860: "Addressee / पाने वाला" y 300–500, "Authorised person / अधिकृत व्यक्ति" y 560–760 (English bold 60, Hindi 36 grey), "या" between. Arrow x 900–1060, y 530. receipt-slip scale 1.4 at x 1100–1464, y 270–802, signature scribble on its last line. Space x 1520–1780 kept for POD (s072).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | examples card with 4 pills |
| 0.00 | — | — | `pop` "Insurance" |
| 1.02 | — | — | `pop` "COD"; card holds to 4.58 |
| 4.58 | — | — | shot #sign: receipt-slip on; `pop` "Addressee" card |
| 5.28 | — | — | `fade` "या"; 5.66 `pop` "Authorised person" card |
| 7.22 | — | — | `draw` arrow; `fade` label "ज़रूरी receipt" above slip |
| 8.60 | — | — | `write` signature scribble on slip (0.8) |

## s072
Continues: s071
Section label: PART 3 · CORRECT DELIVERY
Idea: signature on the POD too where it applies; the Postman never lets the article go without the signed receipt. In: cut. Framing: wide.
Layout: as s071, plus POD card (white, ink) x 1520–1780, y 300–700: "POD" bold 64, "Proof of Delivery" 28 grey, "वितरण का प्रमाण" 36, signature line; grey tag "जहाँ लागू हो" above (y 270). Rule bar (red) x 140–1780, y 840–980: white 52 px "Signed receipt हाथ में आए बिना, article नहीं छोड़ता".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s071 end screen |
| 1.04 | — | — | `fade` tag "जहाँ लागू हो" |
| 2.52 | — | — | `pop` POD card; 3.08 `write` signature on it |
| 3.44 | — | — | `slide` rule bar from down; `words` sentence |
| 4.34 | — | — | `highlight` "Signed receipt" (text to #fde9a6) |
| 7.34 | — | — | `underline` "नहीं" (pale yellow); holds to cut |

## s073
Continues: no
Section label: PART 3 · CORRECT DELIVERY
Idea: a fine difference: delivery receipt vs acknowledgement are two separate papers. In: cut. Framing: wide.
Layout: kicker "एक बारीक फ़र्क" 60 px red (960, 210, centred). Two white cards y 290–850: left x 140–900 (red band "Delivery receipt", Hindi "वितरण रसीद" under band), right x 1020–1780 (yellow #f2b705 band "Acknowledgement", Hindi "पावती"). Each card: receipt-slip scale 0.6 (left) / receipt-slip scale 0.6 (right, drawn "A" tag) at top, case line 48 px at y 700. Grey "अलग" disc between cards (960, 560). Bottom band y 880–980 for s074.
Component: compare-cards — drop question and labelled facts; one case line per card; takeaway band used in s074.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker on |
| 2.54 | — | — | `slide` left card from left: "Delivery receipt" + Hindi |
| 5.22 | — | — | `pop` "अलग" disc |
| 5.72 | — | — | `slide` right card from right: "Acknowledgement" + Hindi |
| 7.88 | — | — | `fade` grey line "मान लीजिए…" under kicker |
| 9.18 | — | — | left case line `words` "receipt पर signature" |
| 10.22 | — | — | `write` green tick + signature scribble on left slip |

