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

## s035
Continues: no
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: the four things a Postman must know (Rule 87), and only today's rate. In: cut. Framing: wide.
Layout: red heading "Postman का ज्ञान" (y 200) with grey "Rule 87" beneath (y 255). 2×2 white cards (red left bar): x 120–940 / 1000–1820, y 300–500 and 530–730; English term 64 px, Hindi 40 px beneath. Bottom strip y 780–950, two halves: left x 120–940, right x 1000–1820 (right half used in s036).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + "Rule 87" on screen; `pop` card 1 "Inland postage rates / देशी डाक दरें" |
| 1.84 | — | — | `pop` card 2 "eMO commission / eMO कमीशन" |
| 3.74 | — | — | `pop` card 3 "Insurance charges / बीमा शुल्क" |
| 6.00 | — | — | `pop` card 4 "Registration fees / रजिस्ट्री शुल्क" |
| 8.14 | — | — | `reveal` left strip half (from left): "आज लागू rate" |
| 9.86 | — | — | `draw` green tick beside it on "लागू"; hold to cut |

## s036
Continues: s035
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: not a rate memorised from an old paper; then Registration = Speed Post's value added service since 1 Oct 2025. In: cut. Framing: wide.
Layout: shot #rates = s035 exactly. Shot #reg: stamp-term-card centred x 510–1410, y 180–540 (scale 1) "Registration" (white 80 px) / "रजिस्ट्री" (pale yellow 48 px); red round postmark "1 Oct 2025 से" at its top-right corner (x 1330–1530, y 150–350); white card x 260–1660, y 610–900.
Sub-shots: [[0, '#rates'], [3.32, '#reg']].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #rates as s035 ended (4 cards, green-ticked left strip) |
| 0.38 | — | — | `fade` right strip half, slate: "पुराने paper से याद किया rate" |
| 2.44 | — | — | `strike` it (slate) + `draw` slate cross on "नहीं" |
| 3.32 | — | — | cut to #reg: `pop` stamp-term-card with "Registration / रजिस्ट्री" on "Registration" |
| 4.84 | — | — | `stamp` postmark "1 Oct 2025 से" on "October" |
| 6.70 | — | — | `reveal` white card: "Speed Post की" + "value added service" (64 px) / "मूल्य वर्धित सेवा" (40 px) on "Speed" |
| 7.82 | — | — | `highlight` "value added service"; hold to cut |

## s037
Continues: no
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: Speed Post documents and parcels, delivered addressee-specific; so the registration fee = this service's fee. In: cut. Framing: wide.
Layout: red heading "Speed Post" (y 200) with grey "Registration = value added service" beneath (y 255). Left: envelope-icon x 180–420, y 310–470, label "documents / दस्तावेज़" beneath; parcel-icon x 180–420, y 560–760, label "parcels / पार्सल". Two ink arrows x 470–780. Right sand card x 820–1800, y 320–700: "Addressee-specific delivery" (64 px, two lines) / "सिर्फ़ पाने वाले को ही delivery" (40 px). Bottom soft-yellow band x 120–1800, y 800–940.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + grey line on screen |
| 1.56 | — | — | `pop` envelope + label on "documents" |
| 2.88 | — | — | `pop` parcel + label on "parcels" |
| 4.42 | — | — | `draw` both arrows (0.6) then `pop` right card on "addressee-specific" |
| 6.70 | — | — | `reveal` band "registration fee जानना = इसी service की fee जानना" (44 px) on "registration" |
| 9.42 | — | — | `highlight` "इसी service की fee" on "service"; hold |

