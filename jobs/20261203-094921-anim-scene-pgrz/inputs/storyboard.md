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

## s152
Continues: no
Section label: PART 6 · OFFICE DUTIES
Idea: Part 6 opens; then the day line shows the duty is also before and after the beat; then Rule 112 gives 80 minutes. In: fade (0.5). Framing: wide, no camera move.
Shots: `#title` 0.00 · `#day` 3.52 · `#rule` 9.56.
Layout: #title = chapter-title full frame. #day = beat-day-line at (960, 620); Hindi line above it at y 300. #rule = white document card x 120–1180, y 180–520 (kept into s153–s154), postmark right inside it.
Component: chapter-title — kicker "PART 6 · भाग 6"; English "Office Duties"; Hindi "Office का काम" with yellow underline; grey subtitle "Data entry के 80 minute और बाकी duties"; dots "Part 6 of 7 · भाग 6 / 7"; stamp icon post-office-icon, value "06".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title shown; `draw` underline 0.3, stamp icon `draw` 0.6 |
| 3.52 | — | — | shot #day: beat-day-line shown, dot-2 label "Beat"; Hindi "सिर्फ beat नहीं" (48 px) `fade` |
| 4.72 | — | — | `fade` #dot-1-lit, label "तैयारी" `pop` |
| 6.24 | — | — | `fade` #dot-3-lit, label "हिसाब · records" `pop` |
| 8.40 | — | — | "ये भी उसकी duty" (44 px, ink) `fade` under the line |
| 9.56 | — | — | shot #rule: document card `fade`; red source "Rule 112(a)" `type`; postmark "112(a)" `stamp` 9.80 |
| 10.78 | — | — | gist line "सार (gist): data entry के लिए हर working day" `fade` (Hindi 40 px, grey "सार (gist)" label) |
| 13.18 | — | — | "80 minute" (72 px, red) `count` to 80 on a yellow band `highlight` |

## s153
Continues: s152
Section label: PART 6 · OFFICE DUTIES
Idea: the 80 minutes are for filling data of all articles in software modules; the first 60 come before delivery hours. In: cut. Framing: wide.
Layout: rule card kept (x 120–1180, y 180–520). system-screen-icon at x 1330–1700, y 180–510 (scale 0.82). duty-hours-bar at scale 1.1, x 135–1785, y 640–816 (ticks above at y 610).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card with "80 minute" held |
| 1.84 | — | — | `pop` system-screen-icon; on its screen "Software modules" (44 px bold) + "सॉफ़्टवेयर मॉड्यूल" (36 px) `fade` 2.30 |
| 5.06 | — | — | small envelope-icon + parcel-icon (scale 0.45) `slide` from left into the screen; caption "सारे articles का data" (40 px) `fade` 5.94 under the monitor |
| 7.80 | — | — | `draw` duty-hours-bar (0.8 s); `fade` #seg-start fill; inside it "60 min" (52 px bold) `pop` |
| 8.74 | — | — | inside #seg-start "delivery से पहले" (36 px) `fade` |

## s154
Continues: s153
Section label: PART 6 · OFFICE DUTIES
Idea: 20 minutes after returning from the beat; all 80 inside duty hours; the 20-minute count starts on return. In: cut. Framing: wide.
Layout: as s153. Bracket under the bar y 840–880, label y 900–960. Marker arrow + label above #seg-end start (x 1477, y 560–620).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card, screen, bar with 60 min; `fade` #seg-end fill, "20 min" (52 px) `pop` inside it |
| 1.42 | — | — | "beat से लौटकर" (36 px) `fade` inside #seg-end |
| 3.66 | — | — | ink bracket under the full bar `draw` (0.7 s) |
| 4.46 | — | — | "कुल 80 min · duty hours के अंदर" (44 px) `fade` under the bracket |
| 5.68 | — | — | `highlight` words "अंदर" |
| 8.10 | — | — | ink down-arrow `draw` to the left edge of #seg-end; "beat से वापसी पर शुरू" (36 px) `fade` |
| 10.24 | — | — | `pulse` "20 min" |

