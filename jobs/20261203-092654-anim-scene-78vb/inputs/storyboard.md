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

## s141
Continues: s140
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Two steps: money to the Treasurer with his receipt, then receipts to the Parcel Assistant without delay; a VP rule waits. In: cut. Framing: wide, still.
Layout: as s140 #seq. Step 1 (red badge 1): "पैसा Treasurer को" 52 px + "और उसकी पावती" 44 px, `receipt-slip` 0.3 at right (x 1560). Step 2 (badge 2): "receipts, बिना देर" 52 px + "Parcel Assistant को" 48 px bold. Note strip (sand, yellow bar left) x 200–1720: "VP का एक खास नियम अलग" 44 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 0.72 | — | — | step 1 card `slide` from left with line 1 |
| 2.86 | — | — | line 2 `fade`; receipt-slip `pop` |
| 4.02 | — | — | step 2 card `slide` with "receipts, बिना देर"; `highlight` "बिना देर" at 5.86 |
| 6.14 | — | — | "Parcel Assistant को" `fade` |
| 8.44 | — | — | note strip `pop`; `underline` "अलग" at 10.00 |

## s142
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: VP money goes to the Registration or Parcel Assistant who issued the articles; receipt in the Postman's book. In: cut. Framing: wide, still.
Layout: `parcel-icon` 1.3 at x 140–452, y 240–500; "VP articles" 56 px bold + "वी.पी. वस्तुएँ" 36 px (y 560/600). Arrow x 500–960 y 370 with `rupee-notes-bundle` 0.7 above it + "रकम" 40 px. Card x 1000–1800, y 240–560: grey "जारी करने वाला" 40 px, "Registration या" / "Parcel Assistant" 52 px bold. Middle y 640–770: `postmans-book` 0.25 at x 140–365; "receipt: Postman's book में" 48 px x 400, y 720. y 790–985 kept for s143.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel + "VP articles" on screen |
| 1.12 | — | — | arrow `draw`; notes `pop` + "रकम" `fade` |
| 2.48 | — | — | card `slide` from right with "जारी करने वाला" |
| 3.62 | — | — | "Registration या" `fade`; "Parcel Assistant" `fade` at 4.86 |
| 8.28 | — | — | book `slide` up; label `fade` at 8.74 |

## s143
Continues: s142
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: This is a VP instruction only — not the general rule, not the COD account. Then eMO accounts begin. In: cut. Framing: wide.
Shots: `#vp` 0, `#emo` 8.48.
Layout #vp: yellow-band strip "सिर्फ VP का निर्देश" 48 px x 140–900, y 800–870; two slate chips 44 px y 900–980: "सारी वसूली का आम नियम" x 140–900, "COD का हिसाब" x 960–1600, each with slate cross.
Layout #emo: `stamp-term-card` 0.5 at x 140–590, y 200–380: "eMO" white 72 px, "इलेक्ट्रॉनिक मनीऑर्डर" pale yellow 36 px; red "का हिसाब" 60 px at x 640, y 310. Chip A (sand) x 140–860, y 440–620: "Payment के लिए मिले सारे eMOs" 44 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s142 screen |
| 0.60 | — | — | strip `pop` |
| 2.50 | — | — | chip 1 `fade`; `strike` + cross at 4.40 |
| 5.48 | — | — | chip 2 `fade`; `strike` + cross at 7.60 |
| 8.48 | — | — | shot #emo: term card `stamp`; "का हिसाब" `fade` at 9.96 |
| 10.72 | — | — | chip A `slide` from left |

