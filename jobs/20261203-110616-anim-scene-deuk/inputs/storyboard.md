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

## s162
Continues: s161
Section label: PART 6 · OFFICE DUTIES
Idea: also revenue stamps from treasury or sub-treasury; then a new picture: he helps the Treasurer sort currency notes by denomination. In: cut. Framing: wide.
Shots: `#lanes` 0.00 · `#notes` 6.72.
Layout: #lanes adds lane 2 y 700–940: treasury-bank-icon (scale 0.8) x 150–360; stamp-sheet-icon (scale 0.8) x 600–820; arrow curving up to the main post office. #notes: Hindi heading "Treasurer की मदद" (56 px red) y 220; three loose rupee-notes-bundles (scale 1.3) overlapped at centre x 700–1220, y 450–650; three empty grey dashed slots x 260–620, 780–1140, 1300–1660, y 720–900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lane 1 held, cash at the main post office |
| 1.90 | — | — | treasury-bank-icon `pop`; "Treasury / Sub-treasury" (44 px bold) + "कोषागार / उप-कोषागार" (36 px) |
| 4.34 | — | — | stamp-sheet-icon `pop`; "Revenue stamps" / "राजस्व टिकट" beneath |
| 5.98 | — | — | lane 2 arrow `draw` to the main post office |
| 6.72 | — | — | shot #notes: heading `fade`; "Treasurer" (64 px bold) + "खजांची" (40 px) at top right x 1300–1800 |
| 8.70 | — | — | three note bundles `pop` stagger 0.12, loose at centre |
| 10.04 | — | — | three dashed slots `draw`; "denomination-wise" / "मूल्य के हिसाब से" (40 px) `fade` above them |

## s163
Continues: s162
Section label: PART 6 · OFFICE DUTIES
Idea: notes sorted into bundles; then the escort: with the Treasurer when cash is drawn from or deposited in a bank or treasury. In: cut. Framing: wide.
Shots: `#notes` 0.00 · `#escort` 2.36.
Layout: #notes as s162. #escort: treasury-bank-icon x 160–480, y 400–700 (sign strip "Bank / Treasury"); two-way ink arrow x 540–1160 at y 520 (→ upper) and 600 (← lower) with a rupee-notes-bundle above; right card x 1240–1800, y 380–720 holding "Treasurer" and "Postman" pills; stamp-term-card (scale 0.6) centred x 690–1230, y 770–990.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bundles `move` into their three slots (stagger 0.15) |
| 1.30 | — | — | red bands on each bundle `pulse`; "गड्डियाँ बनाना" (44 px) `fade` |
| 2.36 | — | — | shot #escort: bank/treasury `pop` 2.90 |
| 4.92 | — | — | rupee-notes-bundle `pop` on the arrows; upper arrow `draw` 5.36 ("निकालना"); lower arrow `draw` 6.84 ("जमा") |
| 8.02 | — | — | right card `pop` with "Treasurer" / "खजांची"; "Postman" pill `slide` in beside it 9.00, "के साथ" (40 px) |
| 9.36 | — | — | stamp-term-card `stamp`: "Escort" (white bold) / "अनुरक्षण" (pale yellow) |

## s164
Continues: no
Section label: PART 6 · OFFICE DUTIES
Idea: two escort rules kept apart, side by side; left: Head Postman goes with a Postman carrying insured articles or eMOs, on the Postmaster's order. In: cut. Framing: wide.
Layout: Hindi heading "Escort के दो नियम" (56 px red) centred y 220. Two white cards x 120–900 and 1020–1800, y 290–960, red header bands (both red), VS disc at x 960. Each card: grey line under band, then two labelled rows "मकसद" (top) and "किसके साथ" (below) (label 36 px grey, value 44 px ink).
Component: compare-cards — drop the question; both bands red; facts become "मकसद" and "किसके साथ"; takeaway in s165.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading shown; left card `pop` with empty band |
| 1.34 | — | — | band text "Head Postman" (56 px white) + "प्रधान डाकिया" (36 px pale yellow) `fade` |
| 2.64 | — | — | grey "Postmaster के आदेश पर" (36 px) `fade` |
| 4.82 | — | — | row 1 "मकसद: insured articles या eMOs" `fade` |
| 7.86 | — | — | row 2 "किसके साथ: Postman के साथ" `fade` |

