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

## s039
Continues: no
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: he must explain services' main points and benefits: four examples. In: cut. Framing: wide.
Layout: red kicker "Postman का ज्ञान" (y 190); line (48 px, y 260) "services की मुख्य बातें और फ़ायदे समझाना". 2×2 white cards x 120–940 / 1000–1820, y 330–600 and 640–910; each: perforated red icon tile at left (180×180), English term 60 px, Hindi 40 px in red beneath.
Component: glossary-list — four cards, drop the meaning lines; icons from Shared.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker on screen |
| 0.40 | — | — | `words` the line on "services" (gap 0.3) |
| 2.82 | — | — | `highlight` "फ़ायदे" on "फ़ायदे" |
| 5.84 | — | — | `pop` card "Savings Bank / बचत बैंक" (treasury-bank-icon) |
| 7.14 | — | — | `pop` card "Post Office certificates / डाकघर प्रमाणपत्र" (drawn ink certificate, two-line term) |
| 9.40 | — | — | `pop` card "Money order / मनीऑर्डर" (rupee-notes-bundle) |
| 10.84 | — | — | `pop` card "Registration / रजिस्ट्री" (envelope-icon); hold |

## s040
Continues: no
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: on the beat, the bag carries a small stock of VP forms. In: cut. Framing: wide.
Layout: beat-day-line at its fixed place (centre 960, 620, scale 1), words "तैयारी · Beat · हिसाब" (40 px) under the dots. Heading top-right x 1100–1800: "अब beat पर forms" (56 px red, y 220) with grey "Rule 88" (y 280). Above dot 1: the bag x 330–730, y 160–450; VP forms stack (three drawn small sand forms with "VP" in red) x 770–1010, y 260–440. Pill bottom-centre y 850–930.
Photo: postman-mail-bag-india — cut-out, white border, tilted 2°, in the bag box; if missing, postman-bag-icon (scale 1) there.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | beat line with its three words on screen |
| 0.20 | — | — | `type` heading; `fade` "Rule 88" |
| 1.74 | — | — | `color` #dot-1-lit to #f2b705 on "Beat पर निकलते" |
| 4.74 | — | — | `pop` bag on "bag" |
| 5.50 | — | — | `slide` VP forms stack from left on "VP" |
| 7.48 | — | — | `pop` pill "bag में VP forms का छोटा stock"; `highlight` "छोटा stock" at 8.08; hold |

## s041
Continues: no
Section label: PART 2 · KNOWLEDGE AND STAMPS
Idea: Rule 88 gist (gives on demand; no form number, no fixed count), then the trap: COD is separate. In: cut. Framing: wide.
Layout: #rule: white document card (#ead9a8 border) x 160–1760, y 180–620: "Rule 88" Georgia 56 px red; "सार (gist)" grey label; gist lines 44 px; grey source "Rule 88" beneath. Two slate chips y 680–800 (x 260–900, x 1020–1660). #trap: exam-trap layout (fixed for s042–s043): red banner y 165–300; VP card x 120–900 and COD card x 1020–1800, y 330–790; bottom bar y 820–970.
Component: exam-trap — two cards, no stamp numbers; bottom bar used in s043.
Sub-shots: [[0, '#rule'], [7.59, '#trap']].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #rule card with gist 1 "beat पर: bag में VP forms का छोटा stock" |
| 0.46 | — | — | `fade` gist 2 "जनता माँगे, तो देना" |
| 4.12 | — | — | `pop` chip "form number: नहीं लिखा" + slate cross |
| 6.30 | — | — | `pop` chip "तय गिनती: नहीं" + slate cross |
| 7.59 | — | — | cut to #trap: banner "EXAM TRAP · परीक्षा का जाल" + VP card "Value Payable (VP) / मूल्य देय डाक · Rule 88: beat पर forms · bag में छोटा stock" |
| 8.07 | — | — | `pop` yellow warning triangle on "trap" |
| 8.41 | — | — | `slide` COD card from right: "COD" 80 px + "Cash on Delivery" / "डिलीवरी पर भुगतान" |
| 9.83 | — | — | `fade` banner line "COD का अपना ढाँचा" (white 44 px); hold |

