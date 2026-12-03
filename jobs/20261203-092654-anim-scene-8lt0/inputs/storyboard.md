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

## s144
Continues: s143
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: All eMOs, paid or unpaid, return with acknowledgements to the eMO Assistant before the office closes. In: cut. Framing: wide, still.
Layout: as s143 #emo. Chip A line 2 (y 580): "paid" / "या unpaid" 48 px bold. Chip B x 140–860, y 680–820: "acknowledgements" 52 px bold + "पावतियाँ" 36 px, small "+" before it. Arrow → card x 1180–1800, y 470–700: "eMO Assistant" 56 px bold + "eMO सहायक" 36 px. Pill (soft yellow) x 1180–1800, y 760–850: "office बंद होने से पहले" 44 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card + chip A; "paid" `fade` |
| 0.88 | — | — | "या unpaid" `fade` |
| 1.88 | — | — | chip B `slide` from left |
| 3.44 | — | — | arrow `draw`; card `pop` |
| 6.94 | — | — | pill `fade`; `highlight` "बंद" at 7.68 |

## s145
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: Unpaid money to the Treasurer; the Postman, Treasurer and eMO Assistant accounts are matched before closing. In: cut. Framing: wide, still.
Layout: three sand discs r 110: Postman (360, 640) with `postman-bag-icon` 0.4; Treasurer (960, 300) with `treasury-bank-icon` 0.4; eMO Assistant (1560, 640) with `envelope-icon` 0.5. Labels under each 48 px bold (+ Hindi 36 px under Treasurer "खजांची"). Chip "न बँटा पैसा" with `rupee-notes-bundle` 0.4 starts beside Postman (x 300, y 800). Triangle lines between disc edges; centre label "हिसाब मिलान" 52 px at (960, 640); pill "office बंद होने से पहले" 44 px centred y 920.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Postman disc + label on screen |
| 0.26 | — | — | chip `pop` |
| 1.62 | — | — | Treasurer disc `pop`; chip `move` by [560, -360] to its side |
| 2.50 | — | — | Postman `pulse`; Treasurer `pulse` at 3.74 |
| 5.14 | — | — | eMO Assistant disc `pop` |
| 6.76 | — | — | triangle lines `draw` (stagger 0.2) |
| 7.98 | — | — | pill `fade`; centre label `pop` at 9.58 |

## s146
Continues: no
Section label: PART 5 · RETURNS AND ACCOUNTS
Idea: In a Sub Office the unpaid eMO cash goes to the eMO Assistant; exception for eMOs to Government officers and boards. In: cut. Framing: wide, still.
Layout: top y 190–520: `post-office-icon` 0.9 at x 140–374, y 200–416; "Sub Office" 48 px bold + "उप डाकघर" 36 px (y 460/505). `rupee-notes-bundle` 0.8 at x 500–708, y 250–378 + "unpaid eMOs का cash" 44 px (y 440). Arrow → card x 1180–1800, y 230–430: "eMO Assistant" 56 px + "eMO सहायक" 36 px. Exception card x 140–1800, y 570–990, #f2b705 border: red pill "अपवाद" + grey "इनके नाम कुछ eMOs:" 40 px (y 625); chips y 670–800 (English 44 px bold + Hindi 36 px): "Government officers" / "सरकारी अधिकारी" x 180–700; "District Local Boards" / "ज़िला स्थानीय बोर्ड" x 740–1260; "Municipal Boards" / "नगरपालिका बोर्ड" x 1300–1760. y 830–985 kept for s147.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | post office + labels on screen |
| 1.42 | — | — | notes `pop`; text `fade` |
| 3.64 | — | — | arrow `draw`; card `pop` |
| 7.07 | — | — | exception card + pill `pop` |
| 8.53 | — | — | chip 1 `slide` up |
| 10.79 | — | — | chip 2 `slide` up |
| 12.55 | — | — | chip 3 `slide` up; grey line `fade` at 14.09 |

