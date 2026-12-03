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

## s185
Continues: no
Section label: PART 7 · PMA AND APT
Idea: app entry does not replace handing over; four things must reach the right official. In: cut. Framing: wide.
Layout: top row y 180–420: mobile-phone-icon (scale 0.6) x 200, "App में entry" 52 at x 380; slate "≠" 120 at x 960; "हाथ से सौंपना" 52 at x 1150–1700. Bottom row y 480–880: envelope-icon x 260, intimation-slip with "eMO" x 560, registered-list-sheet (scale 0.5) x 860, rupee-notes-bundle x 1160, each with a 40 px label beneath (y 820); red arrow x 1300–1460; post-office-icon x 1500–1760 with label "सही official" y 820.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | phone and "App में entry" on screen |
| 1.00 | — | — | `fade` "हाथ से सौंपना" |
| 2.76 | — | — | `pop` slate "≠" |
| 3.90 | — | — | `pop` envelope + "Undelivered articles" |
| 5.62 | — | — | `pop` eMO slip + "unpaid eMOs" |
| 7.74 | — | — | `pop` list sheet + "documents"; 8.72 `pop` notes + "पैसा" |
| 9.48 | — | — | `draw` arrow; 10.16 `draw` post-office-icon, `fade` "सही official" |
| 11.74 | — | — | `underline` "सही official" |

## s186
Continues: s185
Section label: PART 7 · PMA AND APT
Idea: the entry must match what was handed over; then the CSI/SAP sequence opens. In: cut. Framing: wide.
Layout: #handover as s185 plus green-outlined chip x 560–1360, y 910–990. #seq: title "CSI · SAP से जुड़ा PMA" red 64 y 220, grey "एक क्रम" 44 y 290; right end: system-screen-icon (scale 0.45) x 1400–1580 with "SAP" on screen, mobile-phone-icon (scale 0.6) x 1660–1792, y 420–660; grey dashed line between them.
Sub-shots: [0 '#handover'], [4.85 '#seq'].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s185 screen |
| 0.98 | — | — | `fade` chip "mobile की entry = सौंपा गया सामान" |
| 3.40 | — | — | `draw` green tick in the chip |
| 4.85 | — | — | cut to #seq: `type` title (CSI at 5.01) |
| 6.15 | — | — | `draw` SAP monitor; 7.39 `draw` phone |
| 8.45 | — | — | `fade` "एक क्रम" |

## s187
Continues: s186
Section label: PART 7 · PMA AND APT
Idea: before eMO data goes to the mobile, three steps; step 1 invoicing. In: cut. Framing: wide.
Layout: as s186 #seq; three step cards (white, red number badge) x 120–480, 540–900, 960–1320, y 420–820, joined by red arrows; English 48 bold, Hindi 36 beneath.
Component: cause-chain — three cards plus the SAP→phone end node; no icons in the cards, no bottom strip until s189.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, SAP, phone |
| 1.08 | — | — | `fade` grey label "eMO data" over the dashed line |
| 3.16 | — | — | three numbered card frames `draw`, stagger 0.2 |
| 5.66 | — | — | card 1 `pop` "Invoicing" |
| 6.82 | — | — | `words` "articles और eMOs, Postman के नाम" (Hindi 36) |

