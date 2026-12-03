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

## s014
Continues: s013
Section label: PART 1 · HEAD POSTMAN
Idea: "अपने आप नहीं" struck under the order; then back to the table: group 2, delivery, covering for an absent Postman. In: cut. Framing: wide.
Layout: shot #escort = s013 layout, plus slate "अपने आप" 48px under #order-label (x 336, y 700). Shot #table = s011 table at the same place: col 1 now full and grey #6f6a63 (rupee + arrows, 4 lines, plus "Postmaster के आदेश पर escort" 40px y 800–850); col 2 entry 1 y 380.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#escort'],[1.98,'#table']]; s013 carried |
| 0.30 | — | — | `fade` "अपने आप"; 0.50 `strike` it {color: '#4b4f58'} on "नहीं" |
| 1.98 | — | — | #table on screen, col 1 grey |
| 2.54 | — | — | `underline` header 2 {color: '#f2b705'} on "delivery" |
| 5.98 | — | — | `fade` "absent Postman की जगह" 44px on "absent" |
| 8.82 | — | — | `pulse` that entry on "काम सँभाल"; holds |

## s015
Continues: no
Section label: PART 1 · HEAD POSTMAN
Idea: Key term NDC: where a Head Office has a Nodal Delivery Centre, the Head Postman's services can be used there too. In: cut. Framing: wide.
Layout: stamp-term-card top-left x 120–1020, y 170–530: "Nodal Delivery Centre" white 56px (y 300), "नोडल वितरण केंद्र" #fde9a6 44px (y 370), #ndc-pill (#7d1414) "NDC" 64px bold, x 160–400, y 410–500. post-office-icon 1.3 at x 1290–1628, y 190–502; "Head Office" 52px bold / "प्रधान डाकघर" 36px (y 580/630). Bottom: stamp-term-card 0.5 "Head Postman" at x 200–650, y 730–910; arrow x 690–980, y 820; "यहाँ भी उसकी services" / "ली जा सकती हैं" 48px at x 1020, y 800/870.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Head Office icon + label on screen |
| 0.86 | — | — | `pop` NDC card (English line) on "Nodal"; 1.36 `fade` Hindi |
| 3.20 | — | — | `stamp` #ndc-pill on "NDC" |
| 5.64 | — | — | `slide` HP card {from: 'left'} on "उसकी"; 6.10 `draw` arrow |
| 6.56 | — | — | `fade` services lines; holds |

## s016
Continues: no
Section label: PART 1 · HEAD POSTMAN
Idea: Rule 86(1) as a document card (gist, not quoted); below, unclaimed and refused articles come back to the office. In: cut. Framing: wide.
Layout: white document card x 160–1760, y 180–580 (#ead9a8 border, red top edge): kicker "एक काम और" red 44px y 250; "Rule 86(1)" Georgia bold red 72px y 340; "सार (gist)" grey 36px y 415; gist 1 Hindi 44px y 470 "दूसरे Postmen के unclaimed या refused लिखकर लौटाए articles"; gist 2 slot y 535 (s017). Source grey Georgia 36px y 625: "Postal Manual Vol. VI Part III, Rule 86(1)". Bottom: post-office-icon 0.9 at x 180–414, y 690–906; envelope-icons at x 860–1100 and 1340–1580, y 700–860; tags "unclaimed" / "refused" 48px bold (y 905) with "किसी ने नहीं लिया" / "लेने से मना" 36px (y 950); grey ← arrow x 820→450, y 760.
Component: quote-card — gist only, no quoted English, no postmark.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card frame + kicker on screen |
| 1.25 | — | — | `pop` "Rule 86(1)"; 1.81 `fade` source |
| 2.81 | — | — | `fade` "सार (gist)"; `reveal` gist 1 {from: 'left', dur: 4.0} |
| 3.31 | — | — | `pop` post-office icon on "Postmen" |
| 4.66 | — | — | `pop` envelopes {stagger: 0.2} |
| 5.28 | — | — | `stamp` tag "unclaimed"; 6.82 `stamp` tag "refused" |
| 7.72 | — | — | `draw` ← arrow {dur: 0.6} on "लौटाते" |

