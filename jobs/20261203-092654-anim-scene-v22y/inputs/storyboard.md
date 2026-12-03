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

## s124
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: A refused VP intimation: the refusal is written on the intimation itself, with dated initials and number. In: cut. Framing: wide, still.
Layout: term top-left x 160: "VP intimation" 64 px bold (y 250), "VP की सूचना-पर्ची" 40 px grey-red (y 305). `intimation-slip` scale 2.4 at x 160–880, y 360–792; slip lines written in ink 44 px: "लेने से मना" / "तारीख · initials" / "Number". Right x 1000–1800: statement 52 px two lines "मना भी intimation पर ही लिखी जाती है", y 480/560.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term + blank slip on screen |
| 2.06 | — | — | slip line 1 "लेने से मना" `reveal` from left |
| 3.96 | — | — | statement `fade`; `highlight` "intimation पर" at 4.76 |
| 7.54 | — | — | slip line 2 "तारीख · initials" `reveal` |
| 9.02 | — | — | slip line 3 "Number" `reveal` |

## s125
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Delivery attempts in short: attempt 1, one more for an accountable item, no third. In: cut. Framing: wide, still.
Layout: red heading "Delivery के प्रयास" 56 px at x 120, y 230. Three cards y 300–620: card 1 x 120–640 (red disc "1", "पहला प्रयास" 48 px, grey "न हो सका" 40 px); card 2 x 700–1220 (disc "2", "accountable item" 48 px bold, "एक बार और" 44 px); card 3 x 1280–1800 slate (#4b4f58 disc "3", "तीसरा प्रयास" 48 px). Source grey 32 px y 670: "Post Office Regulations 2024, Reg. 42". y 720–990 kept for s126.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 2.32 | — | — | card 1 `slide` from left; "न हो सका" `fade` at 3.16 |
| 4.32 | — | — | card 2 `slide` with "accountable item"; "एक बार और" `fade` at 5.46 |
| 7.88 | — | — | `underline` under cards 1–2 (one drawn line); source `fade` |
| 9.92 | — | — | card 3 `pop` |
| 10.36 | — | — | "तीसरा प्रयास" `strike` + slate cross `draw` |

## s126
Continues: s125
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: After two failed attempts a notice of arrival goes; the addressee collects from the post office. Then the official mark starts. In: cut. Framing: wide.
Shots: `#main` 0 (s125 screen + bottom row), `#mark` 8.10.
Layout #main bottom row y 750–980: `intimation-slip` 1.0 at x 160–460; "Notice of arrival" 52 px bold + "आगमन की सूचना" 36 px at x 490 (y 820/870); arrow to `post-office-icon` 0.75 at x 1000–1195; text x 1260–1800: "addressee या authorised person" 44 px (y 820), "post office से लेता है" 40 px grey (y 880).
Layout #mark: `postage-due-mark` 1.1 at x 160–600, y 300–740; "Official mark" 72 px bold x 700, y 300; "आधिकारिक निशान" 44 px y 365. Rows area y 430–980 kept for s127.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s125 screen |
| 0.30 | — | — | slip `pop` + "Notice of arrival" `fade`; Hindi `fade` at 0.80 |
| 2.94 | — | — | "addressee या authorised person" `fade` |
| 5.44 | — | — | arrow `draw`; post office `pop` |
| 7.04 | — | — | "post office से लेता है" `fade` |
| 8.10 | — | — | shot #mark: mark `stamp`; 8.44 term `fade`; Hindi 8.90 |

