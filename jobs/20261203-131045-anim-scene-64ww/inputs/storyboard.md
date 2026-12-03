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

## s054
Continues: no
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: field financial services: the Postman's services can be used to give the public mobile banking. In: cut. Framing: wide.
Layout: mobile-phone-icon scale 1.6 at x 230–582, y 240–880, a big ink ₹ on its screen. Right x 760–1800: heading "field की financial services" (52 px red, y 210); white card y 300–560: "Mobile banking" (64 px) / "मोबाइल बैंकिंग" (40 px) + line 3 "Postman की services ली जा सकती हैं" (40 px); card 2 (s055) y 600–960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | phone with ₹ on screen |
| 0.70 | — | — | `type` heading on "field" |
| 3.90 | — | — | `pop` card 1 with "Mobile banking / मोबाइल बैंकिंग" on "mobile" |
| 5.70 | — | — | `fade` line 3 on "Postman" |
| 6.68 | — | — | `highlight` "Postman की services"; hold |

## s055
Continues: s054
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: IPPB transactions and doorstep banking are extra duties; then the exam angle opens: Rule 87. In: cut. Framing: wide.
Layout: #bank = s054; card 2 x 760–1800, y 600–960: grey title "अतिरिक्त काम" (40 px), rows "IPPB / इंडिया पोस्ट पेमेंट्स बैंक के लेनदेन" and "Doorstep banking / घर पर बैंकिंग" (terms 60 px). #exam (holds to s057): red heading "परीक्षा के लिए" with yellow bar (y 200); five white rows x 120–1800, y 270–970 (130 tall, 10 gap): English key 60 px bold red at left (x 150–620), Hindi 44 px at right (x 660–1780).
Sub-shots: [[0, '#bank'], [6.21, '#exam']].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #bank; `pop` card 2 with IPPB row on "IPPB" |
| 2.32 | — | — | `fade` Doorstep banking row |
| 4.44 | — | — | `fade` title "अतिरिक्त काम" on "अतिरिक्त" |
| 6.21 | — | — | cut to #exam: heading |
| 7.21 | — | — | `slide` row 1 "Rule 87 · डाक services का ज्ञान" from left on "Rule"; hold |

## s056
Continues: s055
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: exam points: Rule 88; stock value by the Postmaster; Treasurer gives stamps and takes the money. In: cut. Framing: wide.
Layout: #exam as s055 ended.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + row 1; `slide` row 2 "Rule 88 · beat पर forms" |
| 3.08 | — | — | `slide` row 3 "Stamp stock · मूल्य Postmaster तय करता है" on "Stamp" |
| 4.92 | — | — | `highlight` "Postmaster" on "Postmaster" |
| 6.96 | — | — | `slide` row 4 "Stamps · Treasurer देता है, बिक्री की रकम भी Treasurer लेता है" |
| 10.60 | — | — | `highlight` the second "Treasurer" on "Treasurer"; hold |

