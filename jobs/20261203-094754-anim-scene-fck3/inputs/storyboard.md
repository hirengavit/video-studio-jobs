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

## s176
Continues: no
Section label: PART 7 · PMA AND APT
Idea: Part 7 opens, then PMA lands as the key term with its full name. In: fade (0.5). Framing: wide, no camera move.
Layout: shot #open = chapter title (left x 120–1100, stamp x 1260–1760, y 220–900). Shot #pma: stamp card x 120–1020, y 170–530; grey pill y 570–640; phone x 1380–1776, y 220–940 (scale 1.8).
Component: chapter-title: kicker "PART 7 · भाग 7", English title "PMA, APT and Dak Sewa App", Hindi title "delivery का digital हिस्सा", progress "Part 7 of 7 · भाग 7 / 7"; stamp value "07", icon a phone outline.
Sub-shots: [0 '#open'], [1.98 '#pma'].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title on screen (fades in with the scene) |
| 0.84 | — | — | `underline` Hindi title on "digital" |
| 1.98 | — | — | cut to #pma: `pop` stamp-term-card, "PMA" white 140 px; `draw` mobile-phone-icon |
| 3.58 | — | — | `words` "Postman Mobile Application" (white 52) on the card |
| 5.24 | — | — | `fade` "डाकिया मोबाइल अनुप्रयोग" (pale yellow 40) |
| 6.60 | — | — | `type` grey pill "= Postman Mobile App" |

## s177
Continues: s176
Section label: PART 7 · PMA AND APT
Idea: what PMA is and its two jobs. In: cut. Framing: wide.
Layout: as s176 #pma; meaning line x 120–1240, y 680–790 (44 px, two lines); "इसका काम" grey label y 840; two sand chips y 870–970: x 120–600 and x 640–1240. Phone screen gets two tick lines.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | PMA card, pill, phone carried over |
| 0.92 | — | — | `words` "delivery की जानकारी दर्ज और update करने वाला mobile app" |
| 4.52 | — | — | `fade` label "इसका काम:"; pill `color` to grey |
| 6.56 | — | — | `pop` chip 1 "articles की delivery"; on the phone screen `draw` an envelope line |
| 9.24 | — | — | `pop` chip 2 "delivery या payment का नतीजा दर्ज" |
| 10.14 | — | — | `draw` green tick on the phone screen |

## s178
Continues: no
Section label: PART 7 · PMA AND APT
Idea: PMA fact card, row 1: CEPT, Mysuru made it. In: cut. Framing: wide.
Layout: phone left x 150–502, y 240–880 (scale 1.6), screen reads "PMA" (red 64). White fact card x 620–1800, y 200–960, title "PMA के बारे में" red 52 at y 250; row 1 y 300–540; rows 2 and 3 reserved below (y 570–730, 760–940).
Component: key-term — only the white meaning-card idea: rows of facts beside the phone, no exam pill or chain.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | phone with "PMA" and empty-titled card already on screen |
| 0.94 | — | — | `pop` "CEPT, Mysuru" (red bold 72) |
| 3.14 | — | — | `fade` grey "ने बनाया" beside it; `draw` ink arrow card → phone |
| 5.32 | — | — | `words` "Centre for Excellence in Postal Technology" (Inter 44) |
| 9.10 | — | — | `fade` "डाक प्रौद्योगिकी उत्कृष्टता केंद्र" (grey 36) |

