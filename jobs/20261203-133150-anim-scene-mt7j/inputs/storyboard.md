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

## s104
Continues: s103
Section label: PART 4 · PROHIBITIONS
Idea: In force since 18 June 2024; no penalty provisions for detention / false return. In: cut. Framing: wide.
Layout: Act card top-left as s103. Round grey-ink postmark r 150 at (1450, 350): "लागू" + "18 June 2024". White document card x 120–1800, y 600–960, #ead9a8 border: grey label "सार (gist)" top-left, line "2023 के Act में:" 44 px; two term chips (English 48 bold / Hindi 36); slate line "… जैसे offences की penalty वाले प्रावधान: नहीं"; grey source beneath y 990 "Post Office Act 2023".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Act card on screen |
| 0.28 | — | — | `stamp` postmark "लागू · 18 June 2024" |
| 3.38 | — | — | `draw` document card; `fade` "सार (gist)" + "2023 के Act में:" |
| 5.54 | — | — | `pop` chip "detention / रोकना" |
| 6.74 | — | — | `pop` chip "false return / झूठी वापसी" |
| 8.14 | — | — | `fade` "जैसे offences की penalty वाले प्रावधान" |
| 10.60 | — | — | `fade` slate "नहीं" + `pop` slate cross; hold |

## s105
Continues: no
Section label: PART 4 · PROHIBITIONS
Idea: Exam trap: a 2023-Act penalty in an option is wrong; but the duties stay. In: cut. Framing: wide.
Layout: #trap: red banner x 120–1800, y 170–330 with yellow triangle, "परीक्षा का जाल" (pale yellow 44); option card white x 360–1560, y 440–640: "Option: ऐसी penalty · 2023 Act के नाम से" (48 px). Shot #duty (6.96–): heading "कर्तव्य वही" red 64 px y 220; four white rows 2×2 x 120–1800, y 330–960 (each ~820×290), slate cross + Hindi 52 px.
Component: exam-trap — banner and one card only; drop the two-card compare and remember bar.
Shots: [[0,'#trap'],[6.96,'#duty']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | red banner on screen |
| 0.46 | — | — | `slide` option card up |
| 1.60 | — | — | `highlight` "ऐसी penalty" |
| 3.36 | — | — | `highlight` "2023 Act" |
| 6.44 | — | — | `strike` option + `pop` slate cross "गलत" |
| 6.96 | — | — | cut to #duty: `fade` "कर्तव्य वही" |
| 8.98 | — | — | `pop` row "न रोकना" + slate cross |

## s106
Continues: s105
Section label: PART 4 · PROHIBITIONS
Idea: The four duties complete; the Act does not shield a fraudulent officer. In: cut. Framing: wide.
Layout: #duty as s105. Shot #shield (5.54–): white document card x 120–1800, y 190–720: grey source top "Post Office Act 2023 · Section 10(2)", grey "सार (gist)" label, gist "Act उस officer को नहीं बचाता, जो —" (Hindi 56 px), red round postmark "10(2)" r 110 at right (1640, 360); slate chip row y 790–960 (four chips, filled into s107).
Component: quote-card — gist only (no Georgia quote: narration gives no exact words).
Shots: [[0,'#duty'],[5.54,'#shield']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "कर्तव्य वही" + "न रोकना" carried |
| 0.70 | — | — | `pop` "न देर" + cross |
| 2.00 | — | — | `pop` "न झूठी वापसी" + cross |
| 3.84 | — | — | `pop` "न बाहर वाले से delivery" + cross |
| 5.54 | — | — | cut to #shield: card with source + "सार (gist)" |
| 6.02 | — | — | `words` gist line; 8.18 `underline` "नहीं बचाता"; `stamp` postmark |
| 9.60 | — | — | `pop` slate chip "धोखे से काम" |

