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

## s046
Continues: s045
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: on handing over charge they go to the successor; then stamp sales: the Treasurer gives the Postman low-value stamps. In: cut. Framing: wide.
Layout: #books: #books-all moves left by 300 (books end x 120–500, 820–1200); grey label + ink arrow x 1220–1320; sand card x 1340–1800, y 300–650. #stamps: heading "stamps की बिक्री" (y 200); left: postman-bag-icon x 230–530, y 300–600, "Postman / डाकिया" beneath; right: stamp-term-card scale 0.7 (x 1180–1810, y 330–580) "Treasurer / खजांची"; stamp-sheet-icon x 830–1110, y 370–590; label y 650–720 under it.
Sub-shots: [[0, '#books'], [6.33, '#stamps']].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | books screen as s045 ended |
| 0.29 | — | — | `move` #books-all by [-300, 0] (soft) on "charge" |
| 0.75 | — | — | `draw` arrow + `fade` grey "charge सौंपते समय" above it |
| 2.46 | — | — | `pop` card "अपनी जगह आने वाले official को" (44 px) on "अपनी" |
| 6.33 | — | — | cut to #stamps; `type` heading at 6.51 |
| 7.93 | — | — | `pop` Treasurer card on "Treasurer" |
| 9.15 | — | — | `pop` bag + "Postman / डाकिया" |
| 9.93 | — | — | `fade` label "कम मूल्य के postage stamps" on "कम" |
| 11.07 | — | — | `slide` stamp sheet from right (dist 300) on "postage"; hold |

## s047
Continues: no
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: so he can sell stamps to the public while delivering; the Postmaster fixes the stock's value. In: cut. Framing: wide.
Layout: left: photo x 140–840, y 190–700 tilted −2°, caption "postage stamps" grey; line y 770–900 (44 px). Right: grey question (44 px, y 230); stamp-term-card scale 0.85 (x 1000–1765, y 300–606); s048's option chip goes y 690–830.
Photo: indian-postage-stamps-sheet — paper cut-out, white border, soft shadow; if missing, stamp-sheet-icon scale 2 in the same box.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo on screen |
| 2.20 | — | — | `words` "delivery करते हुए → जनता को बिक्री" on "जनता" |
| 4.60 | — | — | `fade` question "कितने मूल्य का stock?" on "कितने" |
| 7.36 | — | — | `pop` stamp-term-card "Postmaster" (white 72 px) / "stock का मूल्य तय करता है" (pale yellow 40 px) on "Postmaster"; hold |

## s048
Continues: s047
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: a fixed rupee limit for everyone is wrong; then the four-step stamp-stock cycle. In: cut. Framing: wide.
Layout: #sale = s047. #cycle (holds to s052): centre red perforated disc r 130 at (960, 500): "Stamp stock" (52 px) / "स्टाम्प स्टॉक" (36 px); white cards 520×160: top (700–1220, 165–325), right (1280–1800, 420–580), bottom (700–1220, 690–850), left (120–640, 420–580); red curved clockwise arrows between. Each card: Hindi step 40 px (line 1), line 2 for grey notes/chips.
Component: cycle — stage 4 card yellow.
Sub-shots: [[0, '#sale'], [5.35, '#cycle']].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #sale as s047 ended |
| 0.30 | — | — | `pop` slate chip "विकल्प: सबके लिए एक तय रुपये की limit" |
| 4.46 | — | — | `strike` chip + slate cross on "गलत" |
| 5.35 | — | — | cut to #cycle; `pop` centre disc at 5.55 on "चक्र" |
| 6.31 | — | — | `draw` four arrows (stagger 0.2) on "steps" |
| 8.67 | — | — | `pop` top card "1 · Treasurer से stock" + grey "मूल्य: Postmaster" on "Treasurer"; hold |

