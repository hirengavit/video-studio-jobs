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

## s133
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: End of day the slip is filed in the delivery department; the Assistant or Treasurer gives the receipt for what came back. In: cut. Framing: wide, still.
Layout: left: red heading "दिन के आखिर में" 52 px x 140, y 230; `registered-list-sheet` 0.8 at x 160–416, y 300–636 (band "Delivery slip" white 36 px); arrow to drawn sand folder x 520–860, y 400–620 with label "delivery department में file" 44 px (y 680). Right: photo (framed cut-out, white border, tilt 1.5°) x 1080–1720, y 190–616, grey caption 32 px; `receipt-slip` 0.6 at x 1040, y 700–928; text x 1230: "लौटे documents, articles या पैसे की पावती" 44 px (y 760), "देता है: संबंधित Assistant या Treasurer" 48 px bold (y 850, two lines to y 920).
Photo: post-office-counter-india — the counter where returns are handed in; drawn fallback: `post-office-icon` 1.4 in the same box.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + sheet on screen |
| 1.36 | — | — | arrow `draw` |
| 3.46 | — | — | folder `pop` + label `fade` |
| 4.88 | — | — | photo `pop`; receipt-slip `slide` up; text line 1 `fade` |
| 8.86 | — | — | "संबंधित Assistant" `fade`; "या Treasurer" `fade` at 10.88 |

## s134
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Postage accounts: a returned unpaid letter's due postage is written in the postage account by the Postmaster. In: fade (0.4). Framing: wide, still.
Layout: red heading "Postage का हिसाब" 60 px x 140, y 230. Top row y 300–680: `envelope-icon` 1.4 at x 140–476, y 320–544 with `postage-due-mark` 0.35 on it; label under 40 px (y 610) "बिना चुकाए postage वाली letter mail"; arrow → chip "due postage" (soft yellow, 48 px) x 620–940, y 400–480; arrow → `form-register` 0.7 at x 1180–1572, y 300–566; label under 48 px "Postage account" + 40 px "Postmaster लिखता है" (y 620/670). y 740–980 kept for s135.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 1.90 | — | — | envelope `slide` from right (dist 160) |
| 2.62 | — | — | due mark `stamp` on envelope; label `fade` at 4.12 |
| 6.30 | — | — | arrow `draw`; chip `pop` at 6.54 |
| 7.58 | — | — | arrow 2 `draw`; register `pop`; labels `fade` at 8.42 |
| 9.96 | — | — | ink scribble line `draw` on the register's page |

## s135
Continues: s134
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: The Delivery Assistant subtracts it from the postage charged to the Postman; the balance goes in cash to the Treasurer at once. In: cut. Framing: wide, still.
Layout: label "Delivery Assistant:" 44 px bold x 140, y 770. Equation row y 830–960 (sand boxes, 40 px): [Postman के नाम postage] x 140–600, "−" x 630, [due postage] x 680–960, "=" x 990, [बाकी रकम] x 1040–1300; arrow + `rupee-notes-bundle` 0.6 x 1340–1500 with pill "तुरंत नकद" above (y 760); card "Treasurer" 52 px bold + "खजांची" 36 px x 1540–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s134 screen |
| 0.44 | — | — | label `fade` |
| 3.46 | — | — | box 1 `pop` |
| 5.04 | — | — | "−" + box 2 `pop` |
| 6.52 | — | — | "=" + box 3 `pop` |
| 7.66 | — | — | notes `slide` from left; pill `pop` at 8.24 |
| 8.84 | — | — | Treasurer card `pop` |

