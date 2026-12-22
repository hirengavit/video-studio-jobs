# Storyboard: Foreign delivery, redirection and undeliverable articles (Postal Exams · RULES)

No character, no rigs. Calm annotated slides in the kit: cream canvas #fbf7ee, ink #2b2622, postal red #9e1b1b for cards and headings, yellow #f2b705 / #fde9a6 only for highlights, green #2e7d4f only for allowed / ticked recap keywords, slate #4b4f58 strike for rejected ideas. Postal terms in English (Inter, bold, large) with the Hindi translation directly beneath (Noto Sans Devanagari, ≥36 px, lighter); everything else in Hindi only. Document cards: white, #ead9a8 border, Georgia text, grey source line beneath. Moves allowed: draw, write, pop, fade, slide, type, count, grow, move, pulse, color, out, words, reveal, tracking, stamp, highlight, underline, strike, swap. Never: smear, ticker, scatter, spin, float, wiggle, shake, bounce, flip, letters. Content area below the frame header: x 100–1820, y 150–1000.

## Shared

**Frame.** The app draws the header. `Series tag: RULES · FOREIGN POST` (every scene). Section labels (English only), by scene range:
- s001–s011 `TOPIC · BIG PICTURE`
- s012–s030 `PART 1 · DELIVERY`; s031–s032 `RECAP · PART 1`
- s033–s054 `PART 2 · CUSTOMS AND POSTAGE DUE`; s055–s057 `RECAP · PART 2`
- s058–s079 `PART 3 · DEMURRAGE`; s080–s082 `RECAP · PART 3`
- s083–s099 `PART 4 · RECALL AND REDIRECTION`
- s100–s124 `PART 5 · REDIRECTION CHARGES`; s125–s127 `RECAP · PARTS 4 AND 5`
- s128–s153 `PART 6 · UNDELIVERABLE ARTICLES`; s154–s156 `RECAP · PART 6`
- s157–s184 `PART 7 · PARCEL INSTRUCTIONS`; s185–s188 `RECAP · PART 7`
- s189–s207 `PART 8 · INSURANCE AND AD`
- s208–s231 `PART 9 · INQUIRIES AND COMPLAINTS`; s232–s234 `RECAP · PARTS 8 AND 9`
- s235–s259 `PART 10 · COMPENSATION`
- s260–s278 `PART 11 · SUSPENSION AND REFUND`
- s279–s290 `KEY POINTS`

Scene numbers below are the main stretches each piece serves; out/shared.json holds the exact scene list per piece.

**Pieces (library, reused).** `foreign-route-strip` (place, 1600×420; anchors post-left, post-right, mid-air, mid-sea): the recurring route picture, shown at scale 1 centred at (960, 600). `office-of-exchange` (place): s027, s084–s099. `customs-declaration-form` (prop): s036–s038, s183–s184. `t-stamp-mark` (symbol): s042–s050 postage due. `dispatch-note-form` (prop): s157–s184. `ad-card-cn07` (prop): s197–s204, s224. `complaint-channel-icons` (symbol 1500×240): s215–s218. `complaint-form-sheet` (prop): s219–s224. `sdr-token` (symbol): s248–s256. `airmail-plane-icon` (symbol): s011, s100–s124 (air routes), s260–s268. `parcel-damaged-icon` (prop): s025, s030. `inventory-sheet` (prop): s024. `notification-sheet` (prop): s083–s085, s260–s278 notices. `inland-letter-card` (prop): s138, s146. `receipt-slip` (prop): s017–s018, s225–s226. `booking-counter` (place): s039–s041 window delivery, s098–s099 counter cancellation. `ipo-card` (prop): s220. `icon-claim-cheque` (symbol): s217.

**Pieces (new, drawn once for the library).**
- `globe-icon` (symbol, 220×220): flat ink globe, pale blue #cfe0f2 sea, sand #f3ead6 land blobs, 3 px ink outline and two meridian lines, no lettering. Anchors: base, top. Used on the route strip's post-left spot in s001, s004–s006, s012–s015, s028, s031, s033, s058, s083, s100, s128, s157, s189, s208, s235, s260, s279.
- `post-office-icon` (symbol, 240×220): flat ink post-office building, red gabled roof, sand front, door and two windows, blank white sign band, no lettering. Anchors: base, top, sign. Used on post-right in the same scenes as globe-icon, and in s022–s027, s130–s137.
- `parcel-icon` (prop, 200×170): kraft #f3ead6 box, ink string cross, blank white label. Anchors: base, top, grip. The "where is the article" marker on the route strip (placed on the strip's spots, moved only by `place`); also on cards throughout.
- `envelope-icon` (symbol, 220×150): white envelope, ink V flap, blank stamp square. Anchors: base, top.
- `calendar-icon` (symbol, 200×200): red header band, white grid page with blank date cells. Anchors: base, top. s026, s060–s075, s145, s225–s231.
- `rupee-coin-icon` (symbol, 160×160): sand coin with ink ₹ drawn as lines. Anchors: base. s033–s054, s066–s075, s105–s124, s190–s196.
- `scales-icon` (symbol, 220×200): ink balance scales, sand pans. Anchors: base. s235–s259.
- `wax-seal-box-icon` (prop, 240×200): small white insured box with ink string and two red round wax seals. Anchors: base, top. s189–s196.
- `recap-envelope-card` (prop, 1400×760): the recap card the channel reuses: white envelope card with a soft V flap (#ead9a8 line), a red title strip on the flap, a small red seal circle at the V tip, four blank keyword rows divided by thin lines with an empty tick circle at each row's right. No lettering. Anchors: base, top, seal, row-1..row-4. Scenes: s031–s032, s055–s057, s080–s082, s125–s127, s154–s156, s185–s188, s232–s234, s279–s290.
- `rule-table-card` (prop, 1640×760): white table card with #ead9a8 border, a postal-red header row (y 0–96) and up to 6 blank body rows (alternating cream #fbf7ee / white) on 108 px pitch, a grey source strip at the bottom. No lettering; the scene writes heads and cells and draws column rules. Anchors: base, top, row-1..row-6, source. Used for every table: s036–s038, s052–s053, s061–s064, s088–s093, s104–s119, s142–s145, s211–s213, s229, s247–s253, s266–s275 (and for the 12-row exclusions s239–s246 as two cards of 6 rows).
- `doc-quote-card` (prop, 1600×560): white document card, #ead9a8 border, thin postal-red top edge, blank source line area at the bottom left and a dashed round postmark spot at the right. No lettering. Anchors: base, top, stamp, source. For exact-text cards: s002–s003, s013, s047, s086, s131, s139, s272.
- `key-term-stamp` (prop, 760×360): postal-red card with a perforated stamp edge, a blank white inner window. No lettering. Anchors: base, top. For each key term (English big, Hindi beneath): s004–s006, s016, s019, s027, s058–s059, s078–s079, s101, s132–s134, s160, s237–s238, s248.

**Real photos.** From inputs/materials.md: `return-to-sender-envelope` (s047–s049), `customs-declaration-label-cutout` (s036, s183), `dead-letter-office-racks` (s133), `post-office-counter-scale` (s034), `change-of-address-card-cutout` (s101), `mail-bags-heap-cutout` (s019), `inland-letter-card-real-cutout` (s138), `india-post-postcard-cutout` (s138), `postman-delivering-parcel-cutout` (s022), `indian-passport-cover-cutout` (s023), `railway-track-flood-damage` (s236). New (out/materials.json): `refused-cover-stamp`, `insured-parcel-wax-seals`, `ad-card-cn07-real`, `upu-international-bureau-bern`. Every photo scene also works drawn (the drawn piece stands in at the same place) if a photo is missing. Photos sit as paper cut-outs (`filter url(#vs-cutout)`, white border, tilted 1–2°, small grey caption + credit beneath).

**Components used** (as starting points): key-term, quote-card, rule-card, compare-table, compare-cards, recap-card, chapter-title, timeline, step-list, mail-flow, exam-trap, mind-map, glossary-list, formula-card.

## Continuity

- No character anywhere. Scenes on the same card (a table that stays through a stretch, a running list) **cut** with `Continues:`; a new part opens with a `chapter-title` stamp on `wipe` (from right); a new idea inside a part comes in on `fade` (0.4 s); recaps open on `fade` after a one-second breath.
- The route strip keeps one layout everywhere: globe (abroad) on the left, post office (India) on the right, route arcing left→right = inward mail; outward mail travels right→left. The parcel-icon marker shows where the article is in each part: abroad (post-left) in Part 1, at the Foreign Post Office (mid-sea) in Part 2, at the delivery office (post-right) in Parts 3–5, at the RLO / returning in Parts 6–7.
- Tables stay up through the whole stretch that covers them; the row being spoken gets the yellow band; spoken rows tick or brighten, nothing is removed until the cut.
- Exam-angle scenes use one fixed look: a sand panel with a yellow bar at left and the label `Exam angle · परीक्षा की नज़र` in red caps, the points building as numbered lines in Hindi with English terms inline.
## s001
Continues: no
Section label: TOPIC · BIG PICTURE
Idea: the lecture's three subjects, over the recurring route picture. Hook: the three terms are already on screen at 0.00.
Transition in: cut (first scene). Framing: wide, camera still; slow push to zoom 1.04 from 5.6 to 10.4 (s002 continues from it).
Layout: three white term cards with red top edge, each 520×190, at x 110 / 700 / 1290, y 200: "Foreign delivery / विदेशी delivery", "Redirection / पुनः प्रेषण", "Undeliverable articles / अवितरणीय डाक". `foreign-route-strip` scale 0.95 centred (960, 720); `globe-icon` on post-left, `post-office-icon` on post-right, `parcel-icon` on mid-air.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards + strip already shown; card 1 at full colour, cards 2–3 pale |
| 1.12 | — | — | highlight band behind "Foreign delivery" |
| 2.52 | — | — | card 2 color to full, highlight "Redirection" |
| 3.80 | — | — | card 3 full, highlight "Undeliverable articles" |
| 5.66 | push to 1.04 | — | route draws over (draw #route, dur 1.2) |
| 7.58 | — | — | pulse parcel-icon ("deliver कैसे") |

## s002
Continues: s001
Section label: TOPIC · BIG PICTURE
Idea: the three questions, then the foundation: Post Office Rules 2024, Rule 12.
Transition in: cut. Framing: holds zoom 1.04, eases back to 1.0 by 4.4.
Layout: as s001. At 4.5 the strip leaves; a `doc-quote-card` scale 0.95 (x 200–1720, y 470–1000) holds a red stamp badge left "RULE 12" (white, 120 px) and on the right "Post Office Rules 2024" (Inter 64, bold) with "डाक घर नियम 2024 · नींव" (44) beneath; source line "Post Office Rules 2024, Rule 12".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | 1.04 → 1.0 | — | cards and strip hold; highlight card 2 again ("बदलता है") |
| 1.34 | — | — | highlight card 3 ("deliver न हो") |
| 4.50 | — | — | strip, icons out (0.3) |
| 4.60 | — | — | doc-quote-card reveal from left |
| 5.40 | — | — | "Post Office Rules 2024" words |
| 8.22 | — | — | badge "RULE 12" stamp |

## s003
Continues: s002
Section label: TOPIC · BIG PICTURE
Idea: Rule 12 runs international cooperation by the UPU Convention and Regulations, plus international agreements and laws.
Transition in: cut. Framing: wide, still.
Layout: the three term cards fade out at 0.0 (out 0.3); the rule card slides up to y 170–700 (move by [0, -300]). Below, three ink chips y 760–960: "UPU Convention" / "UPU की Regulations" / "अंतरराष्ट्रीय समझौते और कानून". Photo: `upu-international-bureau-bern` as a paper cut-out (420×300, tilted 2°) at right of the rule card (x 1340–1760, y 300–600), caption "UPU, Bern" + credit; drawn fallback: a `globe-icon` there.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term cards out; rule card move up; line "international postal cooperation" types under the title (Inter 48) |
| 2.58 | — | — | chip 1 pop; photo pop |
| 5.14 | — | — | chip 2 pop |
| 8.32 | — | — | chip 3 pop |
| 10.82 | — | — | underline chip 3 ("कानून") |

## s004
Continues: no
Section label: TOPIC · BIG PICTURE
Idea: the first four words; outward and inward foreign mail on the route.
Transition in: fade 0.4. Framing: wide, still.
Layout: heading "पहले चार शब्द" (red, 56) at (960, 200). `foreign-route-strip` scale 0.85 centred (960, 440); globe left, post office right. Four `key-term-stamp` cards scale 0.5 (380×180) in a row at y 720, x 120 / 540 / 960 / 1380 (left edges): Outward foreign mail / जावक विदेशी डाक; Inward foreign mail / आवक विदेशी डाक; Country of origin / मूल देश; Country of destination / गंतव्य देश. English 40 bold white, Hindi 36 pale yellow.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + strip + icons shown; four stamp outlines shown blank |
| 1.48 | — | — | stamp 1 words "Outward foreign mail"; red arrow draws right→left along route (India → abroad) |
| 2.90 | — | — | Hindi line 1 fade; pulse post-office-icon ("भारत से") |
| 5.32 | — | — | pulse globe ("territory को") |
| 6.94 | — | — | stamp 2 words "Inward foreign mail"; second arrow draws left→right |
| 8.22 | — | — | Hindi line 2 fade |

## s005
Continues: s004
Section label: TOPIC · BIG PICTURE
Idea: inward is for delivery in India; country of origin = where it was posted.
Transition in: cut. Framing: wide, still.
Layout: as s004. Small ink tags appear on the strip: "origin" pin under the posting side, "destination" pin under the other.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all of s004 holds; highlight stamp 2 |
| 1.10 | — | — | pulse post-office-icon ("भारत में delivery") |
| 2.34 | — | — | `parcel-icon` place on post-left (where posted) |
| 3.40 | — | — | pulse parcel |
| 5.38 | — | — | stamp 3 words "Country of origin"; ink pin "मूल देश" draws under globe |
| 6.02 | — | — | Hindi line 3 fade |
| 7.12 | — | — | arrow on route draws again lightly (dashed) toward right |

## s006
Continues: s005
Section label: TOPIC · BIG PICTURE
Idea: country of destination; then the whole picture in two lines.
Transition in: cut. Sub-shots: `#terms` from 0, `#two-lines` from 2.35.
Layout `#terms`: as s005. Layout `#two-lines`: two wide white cards (1640×260) at y 260 and y 600. Card A: globe-icon at left, "विदेश में delivery → उस देश का कानून" (Hindi 52). Card B: post-office-icon at left, "भारत में delivery → हमारी Regulations" (52), "Regulations" on yellow band.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #terms: stamp 4 words "Country of destination", parcel place on post-right |
| 0.74 | — | — | Hindi line 4 fade; "destination" pin draws under post office |
| 2.35 | cut to #two-lines | — | heading "पूरी तस्वीर" (red 56, y 180) shown |
| 4.35 | — | — | card A slide from left; words "विदेश में delivery" |
| 6.67 | — | — | "उस देश का कानून" words; underline "कानून" |
| 8.11 | — | — | card B slide from left |
| 9.77 | — | — | highlight "Regulations" |

## s007
Continues: s006
Section label: TOPIC · BIG PICTURE
Idea: every amount, period and request has its own rule; then the lecture has eleven parts.
Transition in: cut. Sub-shots: `#two-lines` from 0, `#part-map` from 6.55.
Layout `#two-lines`: cards A and B; a third sand card C (1640×200) at y 860 with three icons (rupee-coin-icon, calendar-icon, envelope-icon) and "हर रकम · हर अवधि · हर request → अलग नियम" (48). `#part-map`: heading "इस lecture के 11 हिस्से" (red 56, y 190) left; two columns of numbered rows (red round number badge 64 px, Hindi 40 with English terms inline, up to two lines), column 1 parts 1–6 at x 130, column 2 parts 7–11 at x 1000, row pitch 125 from y 290; rows blank until said.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | card C fade; rupee icon pop |
| 0.60 | — | — | words "हर रकम" |
| 1.60 | — | — | calendar pop, "हर अवधि" |
| 3.10 | — | — | envelope pop, "हर request" |
| 4.80 | — | — | highlight "अलग नियम" |
| 6.55 | cut #part-map | — | heading shown |
| 7.45 | — | — | "11" in heading pulse |

## s008
Continues: s007
Section label: TOPIC · BIG PICTURE
Idea: part map, parts 1–3 (built one per line; the current one on a yellow band, earlier ones turn to grey #6f6a63).
Transition in: cut. Framing: wide, still.
Rows: 1 "विदेश में और भारत में delivery"; 2 "customs duty, postage due और refusal"; 3 "poste restante और demurrage".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading holds; badge 1 pop + row 1 words, highlight row 1 |
| 3.12 | — | — | row 1 color to grey; badge 2 pop + row 2 words |
| 4.06 | — | — | highlight row 2 |
| 7.28 | — | — | row 2 grey; badge 3 pop + row 3 words |
| 8.30 | — | — | highlight row 3 |

## s009
Continues: s008
Section label: TOPIC · BIG PICTURE
Idea: part map, parts 4–6.
Transition in: cut. Framing: wide.
Rows: 4 "international recall, redirection और cancellation" (two lines); 5 "redirection के रास्ते और charges"; 6 "undeliverable articles और वापसी".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 grey; badge 4 pop + row 4 words |
| 0.96 | — | — | highlight row 4 |
| 4.64 | — | — | row 4 grey; badge 5 pop + row 5 words, highlight |
| 8.20 | — | — | row 5 grey; badge 6 pop + row 6 words, highlight |

## s010
Continues: s009
Section label: TOPIC · BIG PICTURE
Idea: part map, parts 7–8 (column 2 starts).
Transition in: cut. Framing: wide.
Rows: 7 "विदेशी parcel deliver न हो: sender के निर्देश" (two lines); 8 "insurance fee और advice of delivery".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 6 grey; badge 7 pop + row 7 words |
| 1.50 | — | — | highlight row 7 |
| 4.94 | — | — | row 7 grey; badge 8 pop + row 8 words |
| 5.82 | — | — | highlight row 8 |

## s011
Continues: s010
Section label: TOPIC · BIG PICTURE
Idea: part map, parts 9–11; the whole list then holds, all eleven readable.
Transition in: cut. Framing: wide; slow pull to zoom 0.98 at 9.0–12.4 (whole list breathes; the next scene is a fresh wipe).
Rows: 9 "inquiries और complaints"; 10 "compensation और force majeure"; 11 "service suspension, recall और postage refund" (two lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 8 grey; badge 9 pop + row 9 words, highlight |
| 3.26 | — | — | row 9 grey; badge 10 pop + row 10 words, highlight |
| 7.06 | — | — | row 10 grey; badge 11 pop + row 11 words |
| 8.04 | — | — | highlight row 11 |
| 11.28 | — | — | all rows color back to ink (stagger 0.04) so the full list reads |

## s012
Continues: no
Section label: PART 1 · DELIVERY
Idea: Part 1 opener and its question.
Transition in: wipe from right, 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 1 · भाग 1", title "Delivery abroad and in India" (two lines, ink 84), Hindi "विदेश में delivery, और भारत में delivery" in red with yellow underline; progress "भाग 1 / 11"; stamp icon a `globe-icon`, value "01". Drop the subtitle; in its place a sand question band (1640×150, y 840): "भारत से गया article, विदेश में कैसे deliver होगा?" (Hindi 50).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, title, stamp shown |
| 0.44 | — | — | Hindi title fade; underline draws |
| 1.52 | — | — | question band slide up; words of the question |
| 4.68 | — | — | underline "कैसे deliver होगा?" |

## s013
Continues: no
Section label: PART 1 · DELIVERY
Idea: Regulation 122: delivery abroad goes by the destination country's own laws; holding time too.
Transition in: fade 0.4. Framing: wide, still.
Layout: `doc-quote-card` scale 1.0 (x 160–1760, y 160–540): source label "Post Office Regulations 2024, Regulation 122"; postmark spot "REG 122"; gist panel "सार: destination देश या territory के अपने कानून और internal regulations से delivery" (Hindi 46). `foreign-route-strip` scale 0.8 centred (960, 790), globe left, post office right; `parcel-icon` on post-left (abroad). `calendar-icon` scale 0.6 beside the globe at (330, 640) for the holding period.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, strip, parcel shown |
| 0.78 | — | — | postmark "REG 122" stamp |
| 2.86 | — | — | gist words |
| 5.76 | — | — | highlight "अपने कानून" |
| 6.60 | — | — | highlight "internal regulations" |
| 8.24 | — | — | calendar pop; "कितने दिन?" (Hindi 44) words beside it |

## s014
Continues: s013
Section label: PART 1 · DELIVERY
Idea: the holding period is set there too; India's Post Office is not responsible for how a foreign administration acts under its law.
Transition in: cut. Framing: wide; push to zoom 1.06 on the card from 3.0 to 8.6, returns to 1.0 by 9.9.
Layout: as s013. Calendar label swaps to "उस देश के नियम". A second gist line appears in the card under the first: "विदेशी administration अपने कानून से काम करे → भारतीय Post Office ज़िम्मेदार नहीं" (46), with a round ink postmark "ज़िम्मेदार नहीं" stamped at the right of the strip over post-right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all holds |
| 0.84 | — | — | swap "कितने दिन?" → "उस देश के नियम" |
| 3.03 | push 1.06 | — | line 2 words |
| 7.39 | — | — | pulse post-office-icon |
| 8.67 | — | — | postmark stamp |
| 9.37 | back to 1.0 | — | underline "ज़िम्मेदार नहीं" |

## s015
Continues: s014
Section label: PART 1 · DELIVERY
Idea: not responsible for the delivery method nor the return-as-undeliverable method; so don't apply India's delivery periods abroad.
Transition in: cut. Framing: wide.
Layout: as s014, plus two short chips under the card's line 2 at y 560 (x 160 and x 980, 800×90): "delivery का तरीका" and "लौटाने का तरीका". At 5.44 a slate rule appears across the strip's sand band (y 960): "विदेश में पड़े article पर भारत की अवधि या तरीका" (44), struck in slate.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chip 1 pop |
| 1.84 | — | — | chip 2 pop |
| 5.44 | — | — | pulse parcel on globe |
| 7.50 | — | — | slate line words |
| 10.74 | — | — | strike the slate line ("मत लगाइए") |

## s016
Continues: no
Section label: PART 1 · DELIVERY
Idea: key term Accountable item; what it means; international examples begin.
Transition in: fade 0.4. Framing: wide, still.
Component: key-term — red stamp "Accountable item" / "जवाबदेह डाक वस्तु" left (x 110–870, y 170–530, `key-term-stamp`); meaning card right (x 920–1810, y 170–530) with two lines: `receipt-slip` icon + "booking पर receipt"; signature squiggle + "लेते समय signature". Drop exam pill and chain. Below: label "International examples" grey (y 620); five white chips row y 690–890 (each 316×200, gap 20, x 110 onward): international air parcel, EMS, ITPS, registered letter items, insured items (English 44 bold, two lines max).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp shown, English term types (from 0.22) |
| 1.40 | — | — | Hindi term fade |
| 3.30 | — | — | receipt line words, receipt-slip pop |
| 5.42 | — | — | signature line words, squiggle write |
| 7.12 | — | — | label fade; five chip outlines shown |
| 9.26 | — | — | chip 1 text "International air parcel" fade |

## s017
Continues: s016
Section label: PART 1 · DELIVERY
Idea: the rest of the examples; then three things tied to accountable items.
Transition in: cut. Sub-shots: `#examples` 0, `#three` 6.72.
Layout `#three`: heading "Accountable item: 3 बातें" (red 56, y 190). Three white point rows (1640×220) at y 260 / 510 / 760, each with a red number badge left. Row 1 "Outward accountable item → post office में पेश करना"; rows 2–3 blank until their words.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | chip 2 "EMS" fade |
| 1.10 | — | — | chip 3 "ITPS" |
| 2.66 | — | — | chip 4 "Registered letter items" |
| 4.96 | — | — | chip 5 "Insured items"; all chips pulse stagger 0.1 |
| 6.72 | cut #three | — | heading shown |
| 8.86 | — | — | badge 1 pop; row 1 words "Outward accountable item" |

## s018
Continues: s017
Section label: PART 1 · DELIVERY
Idea: presented at the post office, receipt to the presenter; tracking by electronic data exchange at three levels.
Transition in: cut. Framing: wide, still.
Layout: as `#three`. A `receipt-slip` scale 0.5 sits at the right end of row 1 (x 1640, y 270). Row 2: "Tracking → electronic data exchange" with three empty chip outlines at its right (x 1100–1780) for the levels.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 continues: "post office में पेश करना" words |
| 2.52 | — | — | line under row 1 "पेश करने वाले को receipt" fade |
| 4.90 | — | — | receipt-slip pop |
| 6.26 | — | — | badge 2 pop; "Tracking" words |
| 7.04 | — | — | "electronic data exchange" words; highlight |
| 10.00 | — | — | three chip outlines draw |

## s019
Continues: s018
Section label: PART 1 · DELIVERY
Idea: the three tracking levels; key term Receptacle = the bag or mail container holding articles.
Transition in: cut. Sub-shots: `#three` 0, `#receptacle` 3.02.
Layout `#receptacle`: `key-term-stamp` left (x 110–870, y 220–580): "Receptacle" / "डाक पात्र"; meaning line under it (y 680): "वो bag या mail container, जिसमें articles रखे होते हैं" (Hindi 46, two lines). Right: Photo: `mail-bags-heap-cutout` as paper cut-out (x 1000–1780, y 220–800, tilt -1.5°), caption "Mail bags" + credit; drawn fallback: three ink mail bags.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | chip "Item" fade |
| 0.94 | — | — | chip "Receptacle" fade |
| 2.08 | — | — | chip "Airline" fade |
| 3.02 | cut #receptacle | — | stamp + "Receptacle" shown |
| 3.84 | — | — | Hindi "डाक पात्र" fade |
| 5.14 | — | — | photo pop; meaning words |
| 6.42 | — | — | highlight "mail container" |

## s020
Continues: no
Section label: PART 1 · DELIVERY
Idea: for some destinations, registered letters get no tracking, because of those countries' internal regulations.
Transition in: fade 0.4. Framing: wide, still.
Layout: white card (1640×700, x 140, y 200) titled "Registered letters की tracking" (red 56). Left: `envelope-icon` scale 1.2 at (520, 560) with a small tracking dots line drawn to the right ending at a slate cross. Right text block (x 1000): "कुछ destinations: tracking नहीं" (Hindi 50); below "वजह: उन देशों के internal regulations" (46) with "internal regulations" highlighted.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, title, envelope shown |
| 0.54 | — | — | dots line draw (dur 1.2) |
| 1.98 | — | — | pulse envelope |
| 3.30 | — | — | slate cross draw; text 1 words |
| 4.82 | — | — | text 2 words |
| 6.86 | — | — | highlight "internal regulations" |

## s021
Continues: no
Section label: PART 1 · DELIVERY
Idea: point 3: inward accountable item is never delivered without a signed receipt, signed by the addressee or a duly authorised person.
Transition in: fade 0.4. Framing: wide, still.
Layout: the `#three` list as in s018–s019 (heading, rows 1–2 with receipt-slip and level chips), rows 1–2 in grey #6f6a63. Row 3 (y 760): badge 3, "Inward accountable item → signed receipt के बिना delivery नहीं" (Hindi 46), and under it (y 900) a signature line with "addressee · या विधिवत authorised व्यक्ति" (44).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 shown grey, heading |
| 0.32 | — | — | badge 3 pop; row 3 words |
| 2.46 | — | — | highlight "signed receipt" |
| 4.54 | — | — | underline "नहीं" |
| 5.86 | — | — | signature line draw |
| 6.82 | — | — | "addressee" words |
| 8.66 | — | — | "विधिवत authorised व्यक्ति" words |

## s022
Continues: no
Section label: PART 1 · DELIVERY
Idea: the remaining India delivery rules, briefly: a four-row card that shows every row at once on "छोटे में", then highlights each as spoken.
Transition in: fade 0.4. Framing: wide, still.
Layout: heading "भारत में delivery · छोटे में" (red 52, y 180). White card (1680×790, x 120, y 210) with four rows of ~190 px, an icon slot left (x 160–340) and Hindi text (40, up to two lines) at x 380:
1 `envelope-icon` + "2×": "2 कोशिशें असफल → घर पर फिर नहीं; arrival notice"
2 Photo: `indian-passport-cover-cutout` (130×190): "पहचान: Passport, PAN card, driving licence वाले items और administrative instructions वाले items"
3 `inventory-sheet` scale 0.4: "छेड़छाड़ का शक: Postmaster के सामने खोलें · inventory 2 copies · signed copy + बिना sign वाला POD sender को"
4 `parcel-damaged-icon` scale 0.5: "Damaged accountable item का notice: International 15 दिन · Domestic 7 दिन"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + card frame shown |
| 2.28 | — | — | all four rows reveal from left (stagger 0.15) |
| 4.04 | — | — | highlight row 1 |
| 8.08 | — | — | underline "arrival notice" |
| 9.92 | — | — | row 1 band fades; pulse row 2 icon |

## s023
Continues: s022
Section label: PART 1 · DELIVERY
Idea: identity: may be asked of an unknown person; required for passport, PAN card, driving licence items and items under administrative instructions.
Transition in: cut. Framing: wide; push to zoom 1.08 on row 2 (`{on: '#row-2'}`) 0.2–1.8, back to 1.0 by 10.8.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push on row 2 | — | highlight row 2 "पहचान" |
| 2.26 | — | — | highlight words "Passport" |
| 3.06 | — | — | highlight words "PAN card" |
| 3.80 | — | — | highlight words "driving licence" |
| 6.40 | — | — | highlight words "administrative instructions" |
| 10.20 | back to 1.0 | — | underline "पहचान" |

## s024
Continues: s023
Section label: PART 1 · DELIVERY
Idea: tampered cover: open before the Postmaster, inventory in 2 copies, signed copy to the sender.
Transition in: cut. Framing: wide; push to zoom 1.08 on row 3 at 0.0–1.4, holds (s025 continues from it).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push on row 3 | — | highlight words "छेड़छाड़ का शक" |
| 3.06 | — | — | highlight words "Postmaster के सामने खोलें" |
| 5.30 | — | — | highlight words "inventory 2 copies"; pulse inventory-sheet |
| 7.42 | — | — | highlight words "signed copy" |

## s025
Continues: s024
Section label: PART 1 · DELIVERY
Idea: unsigned proof of delivery goes with it; then the damaged accountable item's notice gives a time to come.
Transition in: cut. Framing: starts at zoom 1.08 on row 3, moves to row 4 at 3.4 (`{on: '#row-4', zoom: 1.08}`), holds.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | on row 3 | — | highlight words "बिना sign वाला POD sender को" |
| 3.52 | move to row 4 | — | highlight words "Damaged accountable item का notice"; pulse parcel-damaged-icon |
| 8.96 | — | — | underline "notice" |

## s026
Continues: s025
Section label: PART 1 · DELIVERY
Idea: 15 days international, 7 domestic; then one last facility: delivery at the office of exchange.
Transition in: cut. Sub-shots: `#rules` 0, `#exchange` 4.89. Camera: on row 4 at 1.08, returns to 1.0 at 4.5.
Layout `#exchange`: heading "एक आखिरी सुविधा" (red 52, y 180). `office-of-exchange` scale 1.6 left (base at (560, 900)); sign anchor lettered "OFFICE OF EXCHANGE" (Inter 32 bold). Right column (x 1060): "Inward addressee आए:" (46), then two chips (y 520, 680): "customs जाँच के लिए", "documents देने".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | on row 4 | — | — |
| 1.36 | — | — | highlight words "International 15 दिन" |
| 3.68 | — | — | highlight words "Domestic 7 दिन" |
| 4.89 | cut #exchange, wide | — | heading + building shown |
| 6.51 | — | — | right line words |
| 7.97 | — | — | chip 1 pop |
| 9.71 | — | — | chip 2 pop |

## s027
Continues: s026
Section label: PART 1 · DELIVERY
Idea: Office of Exchange key term; at the addressee's request delivery can be made there, with identity acceptable to the officer in charge.
Transition in: cut. Framing: wide; slow push 1.0→1.05 over the scene, returns before the cut.
Layout: as `#exchange`; a `key-term-stamp` scale 0.6 at the top of the right column (x 1060–1516, y 210–426; the chips move down by 120 to make room): "Office of Exchange" / "विनिमय कार्यालय". `parcel-icon` scale 0.6 placed at the gate anchor. ID chip (y 840): "पहचान का सबूत → officer in charge को मंज़ूर".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push | — | key-term stamp pop, English term |
| 0.80 | — | — | Hindi term fade |
| 3.26 | — | — | parcel place at the gate; line "delivery वहीं" fade (y 760) |
| 5.64 | — | — | ID chip pop, words |
| 8.16 | — | — | highlight "officer in charge" |
| 9.74 | back to 1.0 | — | underline "मंज़ूर" |

## s028
Continues: no
Section label: PART 1 · DELIVERY
Idea: Exam angle opens; point 1 begins.
Transition in: fade 0.4. Framing: wide, still.
Layout: sand panel (1680×820, x 120, y 180) with yellow bar at left; label "Exam angle · परीक्षा की नज़र" (red caps 44, y 240). Five numbered lines at y 340 / 470 / 600 / 730 / 860 (Hindi 44, English terms inline), red number at left.
Line 1: "विदेश में delivery और रोकने की अवधि → destination देश का कानून".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | panel + label shown |
| 0.34 | — | — | label pulse |
| 1.14 | — | — | number 1 pop; line 1 words up to "अवधि" |

## s029
Continues: s028
Section label: PART 1 · DELIVERY
Idea: Exam angle points 1–3.
Transition in: cut. Framing: wide.
Line 2: "Inward accountable item → signed receipt ज़रूरी". Line 3: "Tracking → item · receptacle · airline levels".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 "→ destination देश का कानून" words; highlight "destination देश का कानून" |
| 2.20 | — | — | number 2 pop; line 2 words |
| 4.16 | — | — | highlight "signed receipt" |
| 5.84 | — | — | number 3 pop; line 3 words |
| 6.56 | — | — | highlight words item, receptacle, airline as said (6.56 / 7.28 / 8.46) |

## s030
Continues: s029
Section label: PART 1 · DELIVERY
Idea: Exam angle points 4–5; the panel holds complete.
Transition in: cut. Framing: wide.
Line 4: "2 कोशिशें → arrival notice". Line 5: "Damaged international accountable item → notice के बाद 15 दिन".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | number 4 pop; line 4 words |
| 1.44 | — | — | highlight "arrival notice" |
| 3.10 | — | — | number 5 pop; line 5 words |
| 7.72 | — | — | highlight "15 दिन" |

## s031
Continues: no
Section label: RECAP · PART 1
Idea: recap envelope for Part 1, keyword 1.
Transition in: fade 0.4 (the one-second breath sits in the narration's start). Framing: wide, still.
Component: recap-card on `recap-envelope-card` (x 260–1660, y 200–960): flap title "RECAP · दोहराव" + "Part 1 · Delivery" in red; seal "4". Rows (English term bold 44, Hindi line 38 beneath, yellow pill right):
1 "Delivery abroad" / "विदेश में delivery और रोकना" · pill "उस देश का कानून"
2 "Inward accountable item" / "जवाबदेह आवक डाक" · pill "signed receipt"
3 "Tracking" / "तीन levels" · pill "item · receptacle · airline"
4 "Arrival notice" / "2 कोशिशें, फिर notice" · pill "damaged int'l: 15 दिन"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, flap title, seal shown; rows blank |
| 5.58 | — | — | row 1 reveal from left |
| 8.58 | — | — | row 1 pill pop; green tick draw |

## s032
Continues: s031
Section label: RECAP · PART 1
Idea: recap rows 2–4, each ticking green as said; the card holds full.
Transition in: cut. Framing: wide; slow push 1.0→1.03 from 10 s to end (the next scene is a fresh wipe).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 reveal |
| 2.10 | — | — | row 2 pill pop; tick draw |
| 3.36 | — | — | row 3 reveal |
| 6.38 | — | — | row 3 pill pop; tick draw |
| 7.38 | — | — | row 4 reveal |
| 9.18 | — | — | row 4 pill "2 कोशिशें → notice" part highlight |
| 12.56 | push | — | pill "15 दिन" pulse; tick draw |
## s033
Continues: no
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: an article from abroad can carry several separate amounts. Literal: the parcel at the Foreign Post Office, with the amounts listing beside it.
Transition: wipe from right (0.5 s). Framing: wide, static.
Layout: left, `foreign-route-strip` at scale 0.5 centred (430, 600) with `globe-icon` on post-left, `post-office-icon` on post-right, `parcel-icon` resting on mid-sea (Foreign Post Office) and a grey Hindi label "Foreign Post Office" under it (44 px). Right, white list card (#ead9a8 border) x 860–1820, y 170–990, red heading "कई अलग रकमें" (56 px); five rows on 150 px pitch from y 330, each English term (Inter bold 50) with Hindi beneath (38 px), a `rupee-coin-icon` (scale 0.45) at the row's left.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route strip, icons and parcel already shown; list card already up with heading hidden |
| 0.82 | — | — | `pulse` parcel |
| 1.60 | — | — | `words` heading |
| 4.04 | — | — | `fade` row 1 "Customs duty / सीमा शुल्क" |
| 5.10 | — | — | `fade` row 2 "Postal customs-clearance fee / डाक सीमा-शुल्क निकासी शुल्क" |
| 7.44 | — | — | `fade` row 3 "Postage due / देय डाक शुल्क" |
| 8.80 | — | — | `fade` row 4 "Demurrage / विलंब शुल्क" |

## s034
Continues: s033
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: each amount has its own reason and rule; customs duty comes from customs law.
Transition: cut. Framing: wide, then push in on the list card.
Layout: as s033. Row 5 at y 930: "कोई और वसूली" (Hindi only, 40 px). A small sand note chip right of row 1 (x 1460–1800): "customs कानून से" (38 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s033's screen as it ended |
| 0.50 | — | — | `fade` row 5 "कोई और वसूली" |
| 1.90 | — | — | `type` grey line under heading "हर रकम: अपनी वजह, अपना नियम" (40 px) |
| 5.22 | {on: '#list-card', zoom: 1.08} slow | — | `highlight` row 1 (yellow band) |
| 6.52 | — | — | `pop` note chip "customs कानून से" |

## s035
Continues: no
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: duty vs postal fee — two different things; inward items stay under customs control.
Transition: fade 0.4 s. Framing: wide, static.
Component: compare-cards — two cards only, no VS question line; left card red band "Customs duty / सीमा शुल्क", fact "customs कानून से"; right card yellow band "Postal fee / डाक शुल्क", fact "डाक सेवा या handling का पैसा"; drop the second facts; the takeaway band becomes the customs-control line.
Layout: cards x 140–900 and 1020–1780, y 170–720; sand band y 790–960 with a slate customs barrier icon (drawn: a post and arm) at left and text "Inward international items: customs control + लागू कानून के नीचे" (44 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown (from s034's row 1) |
| 0.00 | — | — | `slide` right card from right |
| 1.04 | — | — | `fade` right fact "डाक सेवा या handling का पैसा" |
| 2.68 | — | — | `highlight` words 'handling' |
| 5.06 | — | — | `reveal` bottom band from left |
| 7.20 | — | — | `draw` barrier icon |
| 7.20 | — | — | `underline` words 'customs control' |

## s036
Continues: no
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: duty and postal fee are collected from the addressee at delivery; the Post Office may recover them from sender or addressee.
Transition: fade 0.4 s. Framing: wide; slow 5% push-in over the scene.
Photo: customs-declaration-label-cutout — paper cut-out, tilted −2°, standing left x 140–700, y 220–880, caption "Customs declaration (CN 22/23)" + credit beneath (32 px grey). Drawn fallback: `customs-declaration-form` at scale 0.85 same place.
Layout: right flow card x 820–1800: three rows top to bottom joined by ink arrows: "Customs Department → duty" (y 260), "+ postal fee" (y 470), "delivery पर addressee से वसूली" (y 680) with an `envelope-icon`-sized house-door drawn icon; bottom chip y 860 (see s037).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide → zoom 1.05 by 11 s | — | photo shown; row 1 shown |
| 2.70 | — | — | `fade` row 2 "+ postal fee / डाक शुल्क" |
| 4.14 | — | — | `draw` arrow, `fade` row 3 |
| 5.12 | — | — | `highlight` words 'addressee' |
| 7.42 | — | — | `pop` red chip at y 860 "Post Office का अधिकार" |

## s037
Continues: s036
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: recovery from sender or addressee as applicable; then a question: when does the customs-clearance fee apply?
Transition: cut. Framing: holds s036's end zoom (1.05), then sub-shot.
Shots: [[0, '#recover'], [4.81, '#when']].
Layout: #recover = s036's screen; under the red chip a line "sender या addressee से, जैसा लागू हो" (40 px). #when = full card x 160–1760, y 200–940: red question "Customs-clearance fee कब?" (64 px, English term bold), beneath a `parcel-icon` (scale 1.2) at (560, 700) with a drawn slate customs stamp mark, and an answer line right "duty लगने के बाद, article छोड़ा जाए" (52 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.05 | — | #recover as s036 ended |
| 0.00 | — | — | `type` line "sender या addressee से…" |
| 4.81 | zoom 1 (cut) | — | #when: question `words` |
| 6.59 | — | — | `pop` parcel; `stamp` customs mark at 7.29 |
| 8.09 | — | — | `reveal` answer line |
| 8.83 | — | — | `highlight` words 'छोड़ा जाए' |

## s038
Continues: no
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: the customs-clearance fee table (both rows on screen).
Transition: fade 0.4 s. Framing: wide, static.
Layout: `rule-table-card` scale 1 at (140, 180) to (1780, 740) using 2 body rows + source. Header: "Article · डाक वस्तु" | "Fee · शुल्क". Row 1: "Each foreign letter packet or insured box" | "₹30". Row 2: "Each foreign parcel or printed-matter bulk bag over 500 g" | "₹30". Source strip: "Post Office Regulations 2024 · Schedule III, Table XII". Fee cells 64 px bold red; row text Inter 44.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card, header and source shown; both rows already written in grey-ink (the screen-note rows readable from the start) |
| 1.34 | — | — | `highlight` row 1 text |
| 4.62 | — | — | `stamp` "₹30" row 1 (fee cell turns from blank) |
| 5.46 | — | — | `highlight` row 2 words 'over 500 g' |
| 8.12 | — | — | `pulse` row 2 |

## s039
Continues: s038
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: row 2 fee lands; then "the rest, in short": the foreign-taxing card starts with heavy duty → window delivery.
Transition: cut; sub-shot at 3.87.
Shots: [[0, '#fee-table'], [3.87, '#taxing']].
Layout: #fee-table = s038. #taxing = white card x 140–1780, y 170–990, red heading "बाकी नियम · छोटे में" (52 px); four rows on 190 px pitch from y 300 (rows 2–4 written by later scenes), each a red number badge, Hindi line 42 px with English terms inline; row 1 icon at right: `booking-counter` scale 0.32.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #fee-table as s038 ended |
| 2.76 | — | — | `stamp` "₹30" row 2 |
| 3.87 | cut | — | #taxing: card + heading shown |
| 5.95 | — | — | `fade` row 1 "तय रकम से ज़्यादा duty → आम तौर पर window पर delivery" |
| 9.79 | — | — | `draw` booking-counter icon |
| 9.79 | — | — | `highlight` words 'window' |

## s040
Continues: s039
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: the limit comes from administrative instructions, no ₹ figure in the Regulation; duty may be paid by cash, cheque or another set mode.
Transition: cut. Framing: wide, static.
Layout: #taxing card from s039. Row 1 gets a grey sub-line "रकम: administrative instructions से · Regulation में ₹ सीमा नहीं" (38 px). Row 2 (y 490): "Duty: cash · cheque · या कोई और तय तरीका", with three small chips at right (₹ note, cheque, dots) drawn as ink icons.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #taxing with row 1 |
| 0.64 | — | — | `type` row 1 sub-line (first half) |
| 3.54 | — | — | `underline` words 'Regulation में ₹ सीमा नहीं' |
| 6.54 | — | — | `fade` row 2 |
| 7.26 | — | — | `pop` cash chip; 7.92 `pop` cheque chip; 9.62 `pop` other chip |

## s041
Continues: s040
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: only the Foreign Post Office the article passes through charges postage due; an untaxed unpaid article sent on by mistake goes back.
Transition: cut. Framing: wide, then gentle push on row 3.
Layout: #taxing card. Row 3 (y 680): "Postage due: सिर्फ वो Foreign Post Office, जिससे article गुज़रा" with `t-stamp-mark` scale 0.42 at right (x 1560). Row 4 (y 870) starts: "बिना T-stamp, बिना tax आया unpaid article →".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 shown; rows dim to supporting grey |
| 1.50 | — | — | `fade` row 3 |
| 2.70 | — | — | `underline` words 'सिर्फ' |
| 3.38 | {on: '#row3', zoom: 1.06} | — | `highlight` words 'Foreign Post Office' |
| 9.82 | — | — | `stamp` t-stamp-mark |
| 9.82 | — | — | `fade` row 4 first half; `strike` on T-stamp at 10.36 (slate, shows it missing) |

## s042
Continues: s041
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: it returns to that office for taxing; a printed "postage paid" / "charge collected" impression from the origin country counts as full prepayment.
Transition: cut. Framing: returns to wide by 0.6 s.
Layout: row 4 completes "→ उसी office को tax के लिए वापस". Rows 1–3 fade to grey. Below row 4: a white `envelope-icon` (scale 1) at (1520, 900) with a drawn rectangular ink impression "POSTAGE PAID" (Inter 30, English as printed) and beside it the line "छपी छाप = पूरा prepayment" (44 px) at x 300, y 960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | {zoom 1} over 0.6 s | — | rows 1–4 (row 4 half) |
| 0.92 | — | — | `type` row 4 end "→ उसी office को tax के लिए वापस" |
| 3.58 | — | — | `pop` envelope; `draw` impression "POSTAGE PAID" |
| 4.86 | — | — | `fade` second impression line "CHARGE COLLECTED" under it |
| 7.70 | — | — | `fade` line "छपी छाप = पूरा prepayment" |
| 8.88 | — | — | `highlight` words 'पूरा prepayment' |

## s043
Continues: s042
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: neither the office of exchange nor the delivery office taxes such an item; then the inward-charges table arrives.
Transition: cut; sub-shot at 5.57.
Shots: [[0, '#taxing'], [5.57, '#charges']].
Layout: #taxing + two slate chips beside the envelope: "office of exchange" and "delivery office". #charges = `rule-table-card` (140,180)–(1780,760), header "Inward item · आवक डाक" | "Charge · शुल्क"; rows: "Wholly unpaid / बिल्कुल नहीं दिया" | "double the prepaid rate"; "Insufficiently paid / कम दिया" | "double the deficiency"; "Minimum charged / कम से कम" | "₹1". Source: "Post Office Regulations 2024 · Regulation 72". All rows written from the start, charge cells empty until spoken.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #taxing as s042 ended |
| 0.54 | — | — | `pop` chip "office of exchange", `strike` it at 1.92 |
| 3.78 | — | — | `pop` chip "delivery office", `strike` at 4.42 |
| 5.57 | cut | — | #charges table with row labels |
| 9.33 | — | — | `highlight` row 1 label |

## s044
Continues: s043
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: the three charges land; then an example begins.
Transition: cut; sub-shot at 7.04.
Shots: [[0, '#charges'], [7.04, '#example']].
Component: formula-card — as the worked example only: drop the formula/key; the right card holds the working lines in Georgia: "Postage due: ₹120" / "Paid: ₹80" / "Deficiency: ₹40" / "Charge: 2 × ₹40 = ₹80"; green answer pill; cream follow-on box "Nothing paid: 2 × ₹120 = ₹240". Left stamp card says "Example · उदाहरण".
Layout: #example card x 140–1780, y 170–990; working lines 56 px from y 300 on 110 px pitch.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #charges |
| 0.00 | — | — | `type` row 1 charge "double the prepaid rate" |
| 1.94 | — | — | `highlight` row 2; 2.80 `type` "double the deficiency" |
| 4.40 | — | — | `highlight` row 3; 5.40 `pop` "₹1" |
| 7.04 | cut | — | #example: stamp card + empty working card |
| 8.14 | — | — | `fade` "Postage due: ₹120" |
| 10.92 | — | — | `fade` "Paid: ₹80" |

## s045
Continues: s044
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: deficiency ₹40, charge double = ₹80; if nothing were paid, double ₹120.
Transition: cut. Framing: wide, static.
Layout: #example from s044.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #example with first two lines |
| 0.32 | — | — | `fade` "Deficiency: ₹40" |
| 1.28 | — | — | `fade` "Charge: 2 × ₹40 =" |
| 3.78 | — | — | `pop` green pill "₹80" |
| 4.78 | — | — | `reveal` cream box "Nothing paid: 2 × ₹120 =" (no result yet) |
| 7.36 | — | — | `highlight` words '₹120' |

## s046
Continues: s045
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: ₹240 lands; then the outward rule: unpaid or short-paid items leaving India go back to the sender free.
Transition: cut; sub-shot at 1.96.
Shots: [[0, '#example'], [1.96, '#outward']].
Layout: #outward = `foreign-route-strip` scale 1 at (160, 380) with `globe-icon` post-left, `post-office-icon` post-right; heading at top "Outward · जावक" (red, 56 px); `envelope-icon` placed at post-right with a slate "कम postage" tag; a slate cross on the route at mid-sea; a curved green arrow from the envelope back to a small drawn house labelled "sender" (44 px) below the post office; bottom line y 900: "आगे नहीं जाता → sender को बिना charge वापस".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #example; `pop` "₹240" in the cream box |
| 1.96 | cut | — | #outward: strip, icons, heading |
| 5.52 | — | — | `pop` envelope tag "unpaid / कम postage" |
| 8.36 | — | — | `draw` slate cross on route |
| 10.34 | — | — | `draw` return arrow to sender |
| 11.42 | — | — | `fade` bottom line; `highlight` words 'बिना charge' at 11.80 |

## s047
Continues: s046
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: the outward rule is in force from 16 December 2024; then refusal begins.
Transition: cut; sub-shot at 3.95.
Shots: [[0, '#outward'], [3.95, '#refusal']].
Photo: refused-cover-stamp (fallback `return-to-sender-envelope`; if neither, a drawn `envelope-icon` at scale 2.4) — paper cut-out tilted 1.5°, left x 140–960, y 200–860, caption + credit beneath.
Layout: #outward plus a red round postmark (r 120) at (1640, 300): "16 December 2024". #refusal right: heading "Refusal · इनकार" (56 px), rule line "मना करे → due रकम देना ज़रूरी नहीं" (46 px) at y 520.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #outward as s046 ended |
| 0.58 | — | — | `stamp` postmark "16 December 2024" |
| 3.95 | cut | — | #refusal: photo shown, heading `words` |
| 6.15 | — | — | `fade` rule line first half "addressee मना करे →" |
| 8.27 | — | — | `fade` "due रकम देना ज़रूरी नहीं" |
| 9.51 | — | — | `underline` words 'ज़रूरी नहीं' |

## s048
Continues: s047
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: the postman writes "Refused" across the cover; whoever accepts pays the due amount; refused/unclaimed international items go back to the Foreign Post Office.
Transition: cut. Framing: push in on the photo at 0.5, back to wide at 3.2.
Layout: #refusal. Over the photo, a drawn ink diagonal word "Refused" (Caveat 90, slate) across the cover. Right column adds: y 660 "ले लिया → लिखी due रकम देनी होगी" (green tick at left); y 820 "refused / unclaimed (international) → Foreign Post Office को वापस" with a small arrow icon.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #refusal as s047 ended |
| 0.50 | {on: '#photo', zoom: 1.12} | — | — |
| 1.76 | — | — | `write` "Refused" across the cover |
| 3.20 | zoom 1 | — | — |
| 3.26 | — | — | `fade` line "ले लिया → …" ; `draw` tick at 3.84 |
| 8.02 | — | — | `fade` last line |
| 11.02 | — | — | `highlight` words 'Foreign Post Office' |

## s049
Continues: s048
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: "for further disposal" — then the question: what about customs duty?
Transition: cut. Framing: wide.
Layout: #refusal; the last line gets "आगे के निपटान के लिए" (grey, 38 px). A red question chip at the bottom centre y 940: "और customs duty?" (50 px) with `rupee-coin-icon` scale 0.4.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #refusal as s048 ended |
| 0.54 | — | — | `type` "आगे के निपटान के लिए" |
| 2.08 | — | — | `pop` question chip |
| 3.66 | — | — | `pulse` chip |

## s050
Continues: no
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: if an inward article goes back to its origin country or is redirected out of India, its customs duty is cancelled.
Transition: fade 0.4 s. Framing: wide, static.
Layout: `foreign-route-strip` scale 1 at (160, 300) with `globe-icon` left (label "origin देश") and `post-office-icon` right (label "भारत"); `parcel-icon` on post-right. Two arrows leave the parcel: one back to the globe (green) labelled "origin देश को वापस", one curving up off the top-right labelled "भारत से बाहर redirect". Bottom: a sand duty slip x 560–1360, y 800–960 "Customs duty" (50 px) that gets struck and a stamp "रद्द" (red ring, 50 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip, icons, parcel, duty slip shown |
| 1.52 | — | — | `draw` arrow to globe; `fade` its label at 2.44 |
| 4.12 | — | — | `draw` redirect arrow; `fade` label at 5.14 |
| 7.10 | — | — | `highlight` duty slip |
| 8.02 | — | — | `strike` "Customs duty"; `stamp` "रद्द" |

## s051
Continues: no
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: warehousing charges on a returned parcel can still be recovered; then the Exam-angle panel opens.
Transition: cut (same strip) then sub-shot at 5.05.
Shots: [[0, '#warehouse'], [5.05, '#exam']].
Layout: #warehouse = s050's strip with the struck duty slip, plus a second slip beside it x 1400–1800: "Warehousing charges" (green outline, "फिर भी वसूल" under it). #exam = sand panel x 140–1780, y 170–990, yellow bar at left, red caps label "EXAM ANGLE · परीक्षा की नज़र" (44 px); four numbered lines from y 320 on 160 px pitch, 44 px Hindi with English inline.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s050's end state |
| 0.00 | — | — | `pop` warehousing slip |
| 2.66 | — | — | `fade` "फिर भी वसूल"; `draw` green tick at 3.22 |
| 5.05 | cut | — | #exam: panel + label |
| 6.03 | — | — | `fade` line 1 "विदेशी postage: Foreign Post Office तय करता है" |
| 7.59 | — | — | `highlight` words 'Foreign Post Office' |

## s052
Continues: s051
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: exam points 2 and 3.
Transition: cut. Framing: wide.
Layout: #exam.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 shown, dims to grey |
| 0.00 | — | — | `fade` line 2 "भूल से बिना tax आया article → उसी office को tax के लिए वापस" |
| 5.18 | — | — | `fade` line 3 "Inward unpaid: prepaid rate × 2 ·" |
| 7.50 | — | — | `highlight` words '× 2' |
| 8.22 | — | — | `type` line 3 continues "Inward कम:" |

## s053
Continues: s052
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: rest of point 3, and point 4: outward unpaid returns to sender free.
Transition: cut. Framing: wide.
Layout: #exam. Line 3 completes "कमी × 2 · minimum ₹1". Line 4 at y 800: "Outward unpaid या कम → sender को, बिना charge वापस".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–3 (3 partial) |
| 0.00 | — | — | `type` "कमी × 2" |
| 1.62 | — | — | `type` "· minimum ₹1" |
| 2.92 | — | — | `fade` line 4; earlier lines grey |
| 6.92 | — | — | `highlight` words 'बिना charge' |

## s054
Continues: no
Section label: PART 2 · CUSTOMS AND POSTAGE DUE
Idea: the trap: refusing means no payment; accepting means paying the due amount.
Transition: fade 0.4 s. Framing: wide, static.
Component: exam-trap — banner "Exam में यहीं confusion" (Hindi only, drop English line); two cards: left "Refused · इनकार" with stamp "₹0", closing line "पैसा नहीं देना"; right (yellow border, the tricky one) "Accepted · स्वीकार" with stamp "DUE", line "due रकम देनी होगी"; drop the remember bar.
Layout: banner y 170–330; cards x 160–920 and 1000–1760, y 390–960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner shown |
| 2.50 | — | — | `slide` left card from left |
| 3.32 | — | — | `stamp` "₹0" |
| 4.86 | — | — | `slide` right card from right |
| 5.90 | — | — | `stamp` "DUE"; `underline` words 'due रकम' at 6.30 |

## s055
Continues: no
Section label: RECAP · PART 2
Idea: recap envelope for Part 2, four keywords ticking green as said.
Transition: fade 0.5 s after a one-second hold. Framing: wide, static.
Component: recap-card — title "Customs और postage due", seal "4"; rows: 1 "Postage due · देय डाक शुल्क" pill "सिर्फ Foreign Post Office"; 2 "Inward · आवक" pill "unpaid ×2 · कम: कमी ×2 · min ₹1"; 3 "Outward · जावक" pill "sender को, बिना charge"; 4 "Refused · इनकार" pill "कोई payment नहीं".
Layout: `recap-envelope-card` scale 1 at (260, 200)–(1660, 960); rows on its row anchors; all four rows written from the start in grey, ink when spoken.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card, title, seal, rows (grey) |
| 0.00 | — | — | `draw` flap line |
| 5.46 | — | — | row 1 `color` to ink; `pop` pill |
| 8.16 | — | — | `draw` green tick row 1 |

## s056
Continues: s055
Section label: RECAP · PART 2
Idea: rows 2 and 3 tick.
Transition: cut. Framing: wide.
Layout: as s055.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked |
| 0.00 | — | — | row 2 `color` ink; `pop` pill |
| 5.66 | — | — | `draw` tick row 2 |
| 7.06 | — | — | row 3 `color` ink; `pop` pill |
| 10.98 | — | — | `draw` tick row 3 |

## s057
Continues: s056
Section label: RECAP · PART 2
Idea: row 4 ticks.
Transition: cut. Framing: wide.
Layout: as s055.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked |
| 0.00 | — | — | row 4 `color` ink; `pop` pill "कोई payment नहीं" |
| 2.00 | — | — | `draw` tick row 4 |

## s058
Continues: no
Section label: PART 3 · DEMURRAGE
Idea: two key terms: poste restante and demurrage.
Transition: wipe from right 0.5 s. Framing: wide, static.
Component: key-term — two red stamp cards side by side instead of one with a meaning card; no chain panel, no exam pill.
Layout: `key-term-stamp` left at (140, 200) scale 1 (760×360) "Poste restante" / "डाकघर से स्वयं प्राप्त करने वाली डाक" (Hindi 38 px, two lines); `key-term-stamp` right at (1020, 200) "Demurrage" / "विलंब शुल्क". Under each, white meaning card y 620–960: left "तय post office से लेने के लिए भेजा article" with `post-office-icon` scale 0.5; right "aka warehousing / storage charge" lines in Hindi: "warehousing या storage charge भी".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left stamp card shown with "Poste restante" |
| 0.86 | — | — | `fade` Hindi under it |
| 1.50 | — | — | `fade` left meaning card; `pop` icon at 3.18 |
| 5.70 | — | — | `pop` right stamp "Demurrage"; `fade` Hindi at 6.20 |
| 7.18 | — | — | `fade` right meaning line |

## s059
Continues: s058
Section label: PART 3 · DEMURRAGE
Idea: demurrage = charge for keeping after the free period; then: keep three questions apart.
Transition: cut; sub-shot at 2.58.
Shots: [[0, '#terms'], [2.58, '#questions']].
Layout: #terms = s058 with right meaning card adding "free अवधि के बाद रखने का charge". #questions = heading "तीन सवाल अलग रखिए" (red, 56 px); four white cards in a row x 140–1780 (each 380×520, gap 40) at y 320: 1 "कौन सा article?" (`parcel-icon`), 2 "गिनती किस घटना से?" (`calendar-icon`), 3 "कौन सी दर?" (`rupee-coin-icon`), 4 (sand, dashed border) "ज़्यादा से ज़्यादा कितने दिन?" — Hindi 44 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #terms; `type` new meaning line |
| 1.72 | — | — | `highlight` words 'free अवधि के बाद' |
| 2.58 | cut | — | #questions heading |
| 4.72 | — | — | `pop` card 1 |
| 6.08 | — | — | `pop` card 2 |
| 8.30 | — | — | `pop` card 3 |
| 9.48 | — | — | `fade` card 4 |

## s060
Continues: s059
Section label: PART 3 · DEMURRAGE
Idea: the fourth is a separate question; then the framework: international air parcel, no weight condition.
Transition: cut; sub-shot at 2.35.
Shots: [[0, '#questions'], [2.35, '#which']].
Layout: #questions with a dashed ink divider drawn between card 3 and card 4. #which = white card x 140–1780, y 170–990, heading "कौन सा article? · Demurrage" (52 px); row 1 at y 320: `airmail-plane-icon` scale 0.4 + `parcel-icon` scale 0.5, "International air parcel" (50 bold) + "कोई वज़न शर्त नहीं" (green chip). Rows 2–4 reserved below (s061–s062).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #questions |
| 0.48 | — | — | `draw` divider; `pulse` card 4 |
| 2.35 | cut | — | #which card + heading |
| 5.91 | — | — | `fade` row 1 with icons |
| 7.63 | — | — | `pop` chip "कोई वज़न शर्त नहीं" |

## s061
Continues: s060
Section label: PART 3 · DEMURRAGE
Idea: three more inward articles, only above 500 g.
Transition: cut. Framing: wide.
Layout: #which. A yellow-bordered bracket group under row 1, label "500 g से ज़्यादा हो तभी" (yellow chip, amber text) at y 470; rows 2–4 at y 560/700/840: "Printed papers packet / bag · मुद्रित कागज़", "Small packet · छोटा पैकेट", "Insured letter / box · बीमित पत्र / डिब्बा" (English 48 bold, Hindi 38 beside).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 shown |
| 0.86 | — | — | `draw` bracket |
| 2.46 | — | — | `pop` chip "500 g से ज़्यादा हो तभी" |
| 5.36 | — | — | `fade` row 2 |
| 8.06 | — | — | `fade` row 3 |

## s062
Continues: s061
Section label: PART 3 · DEMURRAGE
Idea: insured letter/box completes the list; exactly 500 g is outside the condition; then the counting event begins.
Transition: cut; sub-shot at 7.85.
Shots: [[0, '#which'], [7.85, '#count']].
Layout: #which + slate note at bottom right "ठीक 500 g → शर्त में नहीं" with a slate cross. #count = two white columns x 140–920 and 1000–1780, y 200–760: left head "आम delivery" (red 50), right head "Poste restante" + "डाकघर से स्वयं प्राप्त करने वाली डाक" (36); `calendar-icon` scale 0.6 in each; bottom sand band y 800–960 for s063.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 |
| 0.42 | — | — | `fade` row 4 |
| 3.22 | — | — | `pop` slate note; `draw` cross at 6.68 |
| 7.85 | cut | — | #count heads and calendars |
| 9.23 | — | — | `highlight` left head |
| 10.47 | — | — | `fade` left line "पहली बार पेश करना" |

## s063
Continues: s062
Section label: PART 3 · DEMURRAGE
Idea: ordinary: presentation or arrival intimation; poste restante: arrival at the delivery office; both: 7 free days, charge from the 8th day.
Transition: cut. Framing: wide.
Layout: #count. Left second line "या arrival intimation मिलना"; right line "delivery office में पहुँचना"; bottom band: a strip of 8 small day boxes (1–7 green outline "free", 8 yellow fill "charge") + text "दोनों: 7 दिन free · demurrage 8वें दिन से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left line 1 |
| 0.40 | — | — | `fade` left line 2 |
| 2.46 | — | — | `highlight` right head; 3.90 `fade` right line |
| 5.90 | — | — | `reveal` bottom band |
| 7.94 | — | — | boxes 1–7 `pop` stagger 0.06 |
| 10.12 | — | — | `pop` box 8 (yellow); `highlight` words '8वें दिन' |

## s064
Continues: s063
Section label: PART 3 · DEMURRAGE
Idea: collected at delivery; on an alternate-address parcel the second addressee also pays the demurrage built up at the first address.
Transition: fade 0.4 s. Framing: wide.
Layout: top line y 230 "रकम: delivery के समय वसूल" with `rupee-coin-icon`. Below, two drawn houses (ink, sand) at x 520 and 1400, y 720, labels "पहला पता" and "दूसरा पता (alternate)"; `parcel-icon` at house 1; a yellow demurrage tag "demurrage" on the parcel; dashed arrow house 1 → house 2.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top line + coin shown |
| 3.50 | — | — | `draw` both houses; labels `fade` |
| 4.82 | — | — | `pop` parcel at house 1 |
| 5.74 | — | — | `draw` dashed arrow; parcel `move` by [880, 0] |
| 8.90 | — | — | `pop` demurrage tag on parcel; `highlight` words 'भी' in caption "दूसरा addressee पहले पते का demurrage भी देता है" (fade 7.62) |

## s065
Continues: no
Section label: PART 3 · DEMURRAGE
Idea: the demurrage rates table, all four rows readable.
Transition: fade 0.4 s. Framing: wide, static.
Layout: `rule-table-card` (140,170)–(1780,990), 4 body rows on 150 px pitch. Header: "Article · डाक वस्तु" | "Rate · दर" | "Ceiling · अधिकतम". Rows: "Ordinary international air parcel" | "₹1 a day" | "₹24.50"; "Poste restante air parcel" | "₹1 a day" | "₹40"; "Listed packets, printed papers, small packets, insured letters or boxes above 500 g" (44 px, two lines) | "₹10 a day" | "no ceiling stated"; "Same, poste restante" | "₹10 a day" | "no ceiling stated". Source: "Post Office Regulations 2024 · Schedule III, Table XI". Rate/ceiling cells 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with all row labels and cells (grey ink) |
| 1.66 | — | — | `highlight` rows 1–2 labels |
| 2.44 | — | — | `color` "₹1 a day" cells to ink red |
| 5.58 | — | — | `pulse` "₹24.50" |
| 8.82 | — | — | `pulse` "₹40" |

## s066
Continues: s065
Section label: PART 3 · DEMURRAGE
Idea: the other three articles: ₹10 a day, poste restante too; no ceiling in the table.
Transition: cut. Framing: wide.
Layout: s065 table.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 highlighted; band moves off |
| 0.80 | — | — | `highlight` rows 3–4 labels |
| 1.60 | — | — | `color` "₹10 a day" cells red |
| 3.50 | — | — | `pulse` row 4 |
| 8.44 | — | — | `underline` both "no ceiling stated" cells |

## s067
Continues: no
Section label: PART 3 · DEMURRAGE
Idea: count the days: presented 1 October 2026; free days 2–8 October.
Transition: fade 0.4 s. Framing: wide, static.
Layout: big calendar card (drawn on `calendar-icon` style) x 160–1760, y 180–820: red band "October 2026", a single row of 12 day cells (1–12, 120 px wide) at y 420–620. Below, legend chips y 880: "पेश: 1 Oct", "free: 2–8", "charge: 9–12".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | calendar card, band, day numbers shown |
| 2.59 | — | — | cell 1 `color` red outline; `pop` "पेश" chip |
| 5.87 | — | — | `pop` `parcel-icon` scale 0.35 above cell 1 |
| 7.69 | — | — | cells 2–8 `color` green fill (stagger 0.15) |
| 8.59 | — | — | `fade` "free: 2–8" chip |

## s068
Continues: s067
Section label: PART 3 · DEMURRAGE
Idea: charge from 9 October; delivered 12 October; 4 days × ₹1 = ₹4.
Transition: cut. Framing: wide, then push to the sum.
Layout: calendar from s067; under it a Georgia line at y 760 "4 days × ₹1 = ₹4" (60 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | calendar as s067 ended |
| 0.88 | — | — | cell 9 `color` yellow |
| 2.23 | — | — | cells 10–12 `color` yellow (stagger 0.15); `pop` tick "delivery" over 12 at 2.71 |
| 4.52 | — | — | `fade` "charge: 9–12" chip |
| 5.52 | {on: '#sum', zoom: 1.08} | — | `type` "4 days × ₹1 =" |
| 8.25 | — | — | `pop` green pill "₹4" |

## s069
Continues: no
Section label: PART 3 · DEMURRAGE
Idea: two more points; first: the actual detention before and after customs reassessment both count.
Transition: fade 0.4 s. Framing: wide.
Layout: heading "दो बातें और" (red, 52 px) y 220. Point 1 card x 160–1760, y 300–600: a timeline bar with a mid marker "Customs reassessment" (Inter 44), segments left "पहले" and right "बाद" both yellow, bracket over both "warehousing charges में गिना"; point 2 card below y 650–950 (s070).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading shown |
| 1.34 | — | — | `draw` bar + marker |
| 2.92 | — | — | `grow` left segment (origin left) |
| 3.74 | — | — | `grow` right segment |
| 5.26 | — | — | `draw` bracket; `fade` label at 6.28 |

## s070
Continues: s069
Section label: PART 3 · DEMURRAGE
Idea: non-delivery alone doesn't cancel these charges; on return they're recovered from the sender.
Transition: cut. Framing: wide.
Layout: point 2 card: `parcel-icon` with a slate "deliver नहीं" tag; a charge slip "charges" that stays (not struck); a slate struck word "रद्द"; an arrow back to a small house "sender".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | point 1 shown |
| 0.22 | — | — | `fade` point 2 card with parcel |
| 1.46 | — | — | `pop` "deliver नहीं" tag |
| 3.60 | — | — | `fade` "रद्द?" then `strike` at 4.16 |
| 5.10 | — | — | `draw` arrow to sender; `fade` "वापसी पर sender से वसूल" |

## s071
Continues: no
Section label: PART 3 · DEMURRAGE
Idea: the longest retention: foreign poste restante, at most 1 month.
Transition: fade 0.4 s. Framing: wide, static.
Layout: retention card x 160–1760, y 180–980, heading "रोकने की सबसे लंबी अवधि" (52). Row 1 y 320–520: "Poste restante (विदेश से)" bold 50 + `calendar-icon` scale 0.5 + big red value "1 महीना" (72) at right. Rows 2–4 reserved.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading |
| 2.64 | — | — | `fade` row 1 label |
| 3.74 | — | — | `highlight` words 'Poste restante' |
| 6.96 | — | — | `pop` "1 महीना" |

## s072
Continues: s071
Section label: PART 3 · DEMURRAGE
Idea: value-payable: 7 days; this limit is not in the demurrage provisions, and differs from the 7 free days.
Transition: cut. Framing: wide.
Layout: row 2 y 560: "Value-payable article" + value "7 दिन". Note strip y 720–820 (sand): "ये सीमा demurrage नियमों में नहीं · अलग". Slate chip y 880 "≠ 7 free दिन (demurrage)".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 |
| 0.00 | — | — | `fade` row 2 label; `pop` "7 दिन" at 0.84 |
| 2.64 | — | — | `reveal` note strip |
| 5.30 | — | — | `underline` words 'नहीं' |
| 7.76 | — | — | `pop` slate chip |
| 11.14 | — | — | `pulse` chip |

## s073
Continues: s072
Section label: PART 3 · DEMURRAGE
Idea: the domestic poste restante 15-day rule is separate; ordinary and on-request deposits follow their own rules.
Transition: cut; sub-shot at 5.84.
Shots: [[0, '#retention'], [5.84, '#other']].
Layout: #retention; the domestic line sits as a side chip at top right of the card y 220: "देश के अंदर: 15 दिन · अलग नियम" (sand, 40). #other = three white cards in a row x 140–1780, y 260–860: "आम deposit", "addressee के कहने पर deposit", "विदेश में रोकना" each with an icon.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #retention |
| 1.10 | — | — | `pop` side chip; `highlight` words '15 दिन' at 2.98 |
| 5.84 | cut | — | #other: card 1 shown |
| 6.92 | — | — | `fade` card 2 |

## s074
Continues: s073
Section label: PART 3 · DEMURRAGE
Idea: deposits follow their own deposit rules; retention abroad follows the destination's law; then a note on small packets.
Transition: cut; sub-shot at 7.07.
Shots: [[0, '#other'], [7.07, '#small']].
Layout: #other: under cards 1–2 a shared line "अपने deposit नियम"; card 3 gets `globe-icon` + "destination देश का कानून". #small = card x 260–1660, y 220–940: heading "Small packet · छोटा पैकेट" (red), two rows: "Outward" (left) and "Inward" (right) columns.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards 1–2 |
| 0.84 | — | — | `fade` "अपने deposit नियम" |
| 2.94 | — | — | `fade` card 3; `pop` globe at 4.16 |
| 7.07 | cut | — | #small heading |
| 9.49 | — | — | `fade` "Outward" column head |

## s075
Continues: s074
Section label: PART 3 · DEMURRAGE
Idea: outward small packet is not a product (not in the product or registration lists); yet the inward demurrage rule names inward small packets.
Transition: cut. Framing: wide.
Layout: #small: left column a slate list card "Products / Registration lists" with "small packet" struck; right column "Inward" with the demurrage rule chip "inward small packets ✓" (green tick).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + Outward head |
| 0.58 | — | — | `fade` "कोई product नहीं" |
| 2.12 | — | — | `fade` slate list card |
| 3.92 | — | — | `strike` "small packet" in it |
| 5.26 | — | — | `fade` Inward head + chip |
| 9.38 | — | — | `draw` green tick |

## s076
Continues: s075
Section label: PART 3 · DEMURRAGE
Idea: that doesn't mean an outward small packet can be booked; Exam angle opens.
Transition: cut; sub-shot at 4.73.
Shots: [[0, '#small'], [4.73, '#exam']].
Layout: #small + slate chip bottom "outward small packet book नहीं" with slate cross. #exam = sand Exam-angle panel (as s051), lines on 140 px pitch.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #small |
| 1.74 | — | — | `pop` slate chip; `draw` cross at 3.12 |
| 4.73 | cut | — | #exam panel + label |
| 5.65 | — | — | `fade` line 1 "आम delivery: गिनती पेश करने / intimation से" |

## s077
Continues: s076
Section label: PART 3 · DEMURRAGE
Idea: exam points 2–4.
Transition: cut. Framing: wide.
Layout: #exam, lines 2–4 at y 460/600/740.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 (dims grey) |
| 0.00 | — | — | `fade` line 2 "Poste restante: delivery office में पहुँचने से" |
| 4.00 | — | — | `fade` line 3 "7 free दिन · demurrage 8वें दिन से" |
| 7.58 | — | — | `fade` line 4 "Air parcel: ₹1 रोज़ · ceiling ₹24.50 · poste restante ₹40" |
| 11.18 | — | — | `highlight` words '₹24.50' |
| 14.12 | — | — | `highlight` words '₹40' |

## s078
Continues: s077
Section label: PART 3 · DEMURRAGE
Idea: point 5, then the trap: free period vs longest retention.
Transition: cut; sub-shot at 5.08.
Shots: [[0, '#exam'], [5.08, '#trap']].
Component: exam-trap — banner "Exam में यहीं confusion"; cards: left "Free अवधि" stamp "7" line "दिन, फिर demurrage"; right (yellow border) "सबसे लंबी अवधि" stamp "1 M" line "poste restante (विदेश) · VP 7 दिन"; drop remember bar.
Layout: #exam line 5 y 880 "बाकी तीन (500 g से ज़्यादा): ₹10 रोज़". #trap banner y 170–330, cards y 390–960.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–4 |
| 0.00 | — | — | `fade` line 5; `highlight` '₹10' at 3.48 |
| 5.08 | cut | — | #trap banner |
| 7.42 | — | — | `slide` left card |
| 8.48 | — | — | `slide` right card |

## s079
Continues: s078
Section label: PART 3 · DEMURRAGE
Idea: they are two different things.
Transition: cut. Framing: wide.
Layout: #trap; a red "≠" disc (r 70) between the cards at (960, 680).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 0.58 | — | — | `stamp` "≠" disc |
| 0.98 | — | — | `underline` both card heads |

## s080
Continues: no
Section label: RECAP · PART 3
Idea: recap envelope for Part 3.
Transition: fade 0.5 s. Framing: wide, static.
Component: recap-card — title "Poste restante और demurrage", seal "4"; rows: 1 "Free days · मुक्त दिन" pill "7 दिन · charge 8वें से"; 2 "Count · गिनती" pill "आम: पेश करने से · PR: पहुँचने से"; 3 "Air parcel · हवाई पार्सल" pill "₹1/दिन · ₹24.50 · PR ₹40"; 4 "Poste restante (विदेश) · डाकघर से स्वयं प्राप्त करने वाली डाक" pill "अधिकतम 1 महीना".
Layout: `recap-envelope-card` (260,200)–(1660,960); rows grey until spoken.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, title, seal, rows grey |
| 5.60 | — | — | row 1 `color` ink; `pop` pill |
| 8.72 | — | — | `draw` tick row 1 |

## s081
Continues: s080
Section label: RECAP · PART 3
Idea: rows 2 and 3 tick.
Transition: cut. Framing: wide.
Layout: as s080.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked |
| 0.00 | — | — | row 2 `color` ink; `pop` pill |
| 4.22 | — | — | `draw` tick row 2 |
| 4.78 | — | — | row 3 `color` ink; `pop` pill |
| 10.86 | — | — | `draw` tick row 3 |

## s082
Continues: s081
Section label: RECAP · PART 3
Idea: row 4 ticks.
Transition: cut. Framing: wide.
Layout: as s080.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked |
| 0.00 | — | — | row 4 `color` ink; `pop` pill |
| 4.64 | — | — | `draw` tick row 4; `pulse` seal |
## s083
Continues: no
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Part 4 opens; two key terms: Recall (वापस मँगवाना) and Redirection (पुनः प्रेषण), shown on the route strip.
Transition in: wipe (from right, 0.5 s). Framing: wide, still.
Component: chapter-title (kicker only: a red `PART 4 · भाग 4` pill at top left of content, no big stamp; the two key-term cards carry the screen).
Layout: pill (140, 190). `key-term-stamp` left at (140–900, 260–620): "Recall" 96 px white, beneath "article वापस मँगवाना" 44 px pale yellow. Second stamp right (1020–1780, 260–620): "Redirection" / "पुनः प्रेषण". Below, `foreign-route-strip` scaled 0.7 at (960, 830) with `globe-icon` on post-left, `post-office-icon` on post-right, `parcel-icon` on mid-sea. Yellow chip (960, 990) "Accountable international items".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill, route strip + icons + parcel shown; recall stamp pop |
| 1.26 | — | — | recall meaning words |
| 2.66 | — | — | dashed arrow draws parcel → globe-side back toward right (return) |
| 3.60 | — | — | redirection stamp pop; Hindi fades 0.5 s later |
| 7.54 | — | — | second dashed arrow draws from post-office to a small new house dot |
| 10.60 | slow push 1.04 | — | chip slides up |

## s084
Continues: no
Section label: PART 4 · RECALL AND REDIRECTION
Idea: The special framework is Regulation 119A, by notification S.O. 3891(E) of 15 July 2026.
Transition in: fade 0.4 s. Framing: wide.
Component: rule-card (label REGULATION · विनियम, number 119A, name "Post Office Regulations 2024" / Hindi "डाकघर विनियम 2024"; right card heading "International recall & redirection", no Georgia quote beyond the heading; postmark "S.O. 3891(E) · 15 JULY 2026"; drop the chips).
Layout: stamp badge (120–720, 200–960); white document card (780–1800, 200–960); postmark spot at card lower right (1560, 820).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp badge and empty white card shown |
| 1.76 | — | — | "Regulation" types on badge |
| 2.40 | — | — | "119A" pops huge; pulse |
| 4.20 | — | — | card heading reveals from left |
| 4.92 | — | — | postmark stamps in (date) |
| 7.08 | — | — | grey line "S.O. 3891(E) · notification" fades under heading |

## s085
Continues: s084
Section label: PART 4 · RECALL AND REDIRECTION
Idea: In force on publication in the Official Gazette; then the three situations go into a table.
Transition in: cut. Sub-shots: `#rule` 0, `#table` 3.49.
Layout `#table`: `rule-table-card` (140–1780, 180–940), header "Situation · स्थिति | Who · कौन | Where · कहाँ | Fee / charge · शुल्क"; 3 body rows (row height 200, two lines each); source strip "Regulation 119A · S.O. 3891(E), 15 July 2026".
Row 1: Outward accountable recall | Sender | Office of booking | no request fee.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s084 layout holds |
| 0.78 | — | — | green line "Official Gazette में छपते ही लागू" writes under the heading |
| 3.49 | wide | — | cut to `#table`: card, header and source shown |
| 6.97 | — | — | row-1 label words in; yellow band sweeps row 1 |
| 8.51 | — | — | "Sender" fades |
| 9.37 | — | — | "Office of booking" fades |
| 10.65 | — | — | "no request fee · कोई request fee नहीं" pops |

## s086
Continues: s085
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Row 2: inward accountable redirection — addressee, office of delivery; free in the same post office's delivery area, else ₹6 per item.
Transition in: cut. Framing: wide, `#table` only.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 1 complete; row 1 band fades to soft |
| 0.00 | — | — | row-2 label "Inward accountable redirection" words in; band sweeps row 2 |
| 1.74 | — | — | "Addressee" fades |
| 2.60 | — | — | "Office of delivery" fades |
| 4.06 | — | — | cell line 1 "Same PO delivery area: free" fades, "free" green |
| 7.96 | — | — | line 2 "else ₹6 per item" fades; underline under ₹6 |

## s087
Continues: s086
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Same city or district is not enough for the free rule; row 3: from a foreign destination — that administration's policy.
Transition in: cut.
Layout: slate note chip under row 2 cell, inside the card (1180, 640): "एक ही शहर / district: काफ़ी नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, rows 1–2 shown |
| 0.58 | — | — | slate chip fades; at 3.42 a slate cross draws beside it |
| 4.50 | — | — | row-3 label "From a foreign destination" words in; band sweeps row 3 |
| 6.22 | — | — | "Sender" fades |
| 8.14 | — | — | "That administration's policy" fades |
| 10.82 | — | — | "per its instructions and policy" fades; underline "policy" |

## s088
Continues: no
Section label: PART 4 · RECALL AND REDIRECTION
Idea: The request is written, for any reason, per administrative instructions; the refund word is "may".
Transition in: fade 0.4 s. Framing: wide.
Component: quote-card (source label "Regulation 119(2)", Georgia line "… may be refunded …" with "may" on the yellow band; postmark "REG. 119(2)"; Hindi gist panel "सार: refund हो सकता है, पक्का नहीं").
Layout: left column chips (140–640): three stacked sand chips "लिखित request" (y 260), "कोई भी कारण" (y 400), "administrative instructions" (y 540). Quote card (700–1800, 220–760). Below card, three ink pills (y 860): Postage · Special fee · Air surcharge.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | empty quote card frame and first chip shown |
| 0.74 | — | — | "लिखित" underline on chip 1 |
| 2.34 | — | — | chip 2 slides up |
| 4.00 | — | — | chip 3 slides up |
| 7.18 | — | — | quote line reveals |
| 8.46 | — | — | highlight "may"; postmark stamps |
| 9.30 | — | — | Postage pill pops; 10.36 Special fee; 12.02 Air surcharge |

## s089
Continues: s088
Section label: PART 4 · RECALL AND REDIRECTION
Idea: These may come back by administrative instructions; no request fee is not a full refund; then two separate rights.
Transition in: cut. Sub-shots: `#quote` 0, `#rights` 7.72.
Layout `#quote`: s088 screen, plus a slate line under the pills (960, 960) "कोई request fee नहीं ≠ पूरा refund".
`#rights` Component: compare-cards (no question line): left red band "Recall · Sender" (Hindi "sender का अधिकार"), right yellow band "Redirection · Addressee" (Hindi "addressee का अधिकार"), each card one fact row "Outward · office of booking" / "Inward · office of delivery".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | quote card, pills shown |
| 2.12 | — | — | green tick draws by pills ("वापस हो सकते") |
| 3.60 | — | — | slate line types |
| 6.38 | — | — | strike "पूरा refund" |
| 7.72 | wide | — | cut to `#rights`: two empty cards with VS disc |
| 7.92 | — | — | left band text pops |
| 9.56 | — | — | right band text pops |

## s090
Continues: s089
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Two different rights (the cards' facts land); cancellation is separate from recall — the cancellation card starts.
Transition in: cut. Sub-shots: `#rights` 0, `#cancel` 2.38.
Layout `#cancel`: title "Cancellation · रद्द करना" (red, 140, 220) with slate "≠ Recall" beside; `rule-table-card` 3 rows (140–1780, 300–900): Booking | Until when · कब तक. Rows: "Portal / app booking" | "Post Office के स्वीकार करने से पहले"; "Counter booking" | "उसी दिन"; "Wrong data entry (by PO)" | "PO भी उसी दिन cancel". Source strip: "Refund: Departmental administrative instructions".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rights cards shown |
| 0.60 | — | — | both fact rows fade; takeaway "दो अलग अधिकार" pops under disc |
| 2.38 | wide | — | cut to `#cancel`: title and empty table shown |
| 3.32 | — | — | "≠ Recall" fades slate |
| 5.14 | — | — | row 1 left words in; band sweeps |
| 8.42 | — | — | row 1 right fades |

## s091
Continues: s090
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Counter booking same day; wrong data entry, the PO can also cancel the same day; refund per administrative instructions.
Transition in: cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, row 1 shown; row 2 left words in; band moves to row 2 |
| 1.22 | — | — | "उसी दिन" fades; underline |
| 2.34 | — | — | row 3 left words in; band moves |
| 4.70 | — | — | row 3 right fades |
| 7.74 | — | — | source strip text reveals; highlight "administrative instructions" |
| 9.5–12.4 | push 1.04 on table | — | hold |

## s092
Continues: no
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Conditions of withdrawal: sender may recall without the addressee's consent, if the article is not delivered, not lawfully stopped, not confiscated, not destroyed.
Transition in: fade 0.4 s. Framing: wide.
Component: step-list (as a checklist, no numbers: green tick badges; title "Withdrawal · वापस लेना" with Hindi line "शर्तें").
Layout: top card (140–1780, 210–360) "Sender → recall · addressee की सहमति के बिना". Below, four condition rows (y 420, 560, 700, 840; x 200–1720), each a white card with an empty tick circle: "deliver न हुआ हो" · "कानूनन रोका न गया हो" · "confiscate न हुआ हो" · "नष्ट न हुआ हो".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 1.40 | — | — | top card words in |
| 2.44 | — | — | "सहमति के बिना" highlight |
| 6.04 | — | — | row 1 slides up, tick draws |
| 8.12 | — | — | row 2 slides up, tick |
| 10.42 | — | — | row 3 slides up, tick |

## s093
Continues: s092
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Not destroyed; showing the registered receipt helps identify the article; the office acts only once satisfied the request is genuine.
Transition in: cut.
Layout: s092's checklist unchanged (rows x 200–1240); a `receipt-slip` (scale 1.1) slides into the clear right column, base (1520, 780); under it the note "पहचान में मदद" (1520, 850). Bottom band (140–1780, 930–990) "Office: request असली है — तसल्ली के बाद ही".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three rows shown; row 4 slides up, tick draws at 0.14 |
| 0.76 | — | — | receipt-slip slides from right |
| 3.38 | — | — | note fades |
| 5.42 | — | — | bottom band reveals |
| 6.74 | — | — | highlight "असली" |
(Write s092's rows at x 200–1240 so the receipt fits at right.)

## s094
Continues: no
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Recall or change of address is no guarantee; if the new address makes an onward air journey, the addressee pays the air surcharge, kept by the delivering administration.
Transition in: fade 0.4 s. Framing: wide.
Layout: top slate statement (960, 230) "Recall / पता बदलना ≠ guarantee" with "guarantee" struck. `foreign-route-strip` (160–1760, 380–800): `post-office-icon` on post-right (old address), `globe-icon` on post-left (new address abroad), `parcel-icon` at post-right; `airmail-plane-icon` at mid-air. Two pills under the strip (y 900): left "Air surcharge → addressee देता है", right (added s095) "रखती है: delivering administration".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route strip with icons shown |
| 0.00 | — | — | statement words in |
| 3.30 | — | — | strike "guarantee" (slate) |
| 4.40 | — | — | route dashed line redraws right→left |
| 6.10 | — | — | plane slides along from right (by [-400, 0]) |
| 8.10 | — | — | left pill pops; "addressee" highlight at 9.36 |

## s095
Continues: s094
Section label: PART 4 · RECALL AND REDIRECTION
Idea: The surcharge is kept by the delivering administration; then one office difference begins: a foreign sender recalling an inward article.
Transition in: cut. Sub-shots: `#route` 0, `#offices` 4.71.
Layout `#offices`: title "Office का फ़र्क" (red, 960, 220). Two columns: left `office-of-exchange` (scale 1.1, base (560, 700)), sign "OFFICE OF EXCHANGE", under it "विनिमय कार्यालय"; label above (560, 330) "विदेशी sender · inward recall". Right `post-office-icon` (scale 1.4, base (1360, 700)), label "Inward addressee · redirection", under it "Office of delivery".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route screen holds |
| 0.92 | — | — | right pill pops "रखती है: delivering administration" |
| 4.71 | wide | — | cut to `#offices`: title, both buildings shown, labels hidden |
| 6.45 | — | — | left label words in |
| 8.79 | — | — | "recall" highlight |

## s096
Continues: s095
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Foreign sender's request comes to the office of exchange; inward redirection to the office of delivery. Then the Exam angle panel opens with point 1.
Transition in: cut. Sub-shots: `#offices` 0, `#exam` 7.64.
Layout `#exam`: sand panel (120–1800, 190–990), yellow bar at left, red caps "EXAM ANGLE · परीक्षा की नज़र" (180, 260). Four numbered lines at y 380, 520, 660, 800 (Hindi 44 px with English terms): 1 "Outward recall: sender · booking office · कोई request fee नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | offices shown |
| 0.66 | — | — | arrow draws into office-of-exchange gate; barrier lifts (move) |
| 3.20 | — | — | right label words in |
| 5.62 | — | — | "Office of delivery" fades; arrow into right icon |
| 7.64 | wide | — | cut to `#exam`: panel and label shown |
| 8.82 | — | — | line 1 words in |
| 12.06 | — | — | highlight "कोई request fee नहीं" |

## s097
Continues: s096
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Point 2: inward redirection — addressee, delivery office, written request; same PO area free, else ₹6 per item.
Transition in: cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 shown, highlight fades soft; line 2 words in: "Inward redirection: addressee · delivery office · लिखित request" |
| 3.96 | — | — | underline "लिखित request" |
| 5.14 | — | — | second half of line 2 (own text, y 580) fades: "Same PO area: free · नहीं तो ₹6 per item" |
| 8.48 | — | — | pulse "₹6" |
(Line 2 takes two rows; lines 3 and 4 shift to y 720 and 860.)

## s098
Continues: s097
Section label: PART 4 · RECALL AND REDIRECTION
Idea: Point 3: from abroad — that administration's policy. Exam confusion: refund is a separate question.
Transition in: cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–2 shown; line 3 words in: "विदेश से recall / redirection: वहाँ की administration की policy" |
| 4.82 | — | — | highlight "policy" |
| 5.58 | — | — | small yellow warning triangle pops at panel's top right with "confusion" |
| 8.14 | — | — | line 4 begins: "Refund: अलग सवाल" words in |

## s099
Continues: s098
Section label: PART 4 · RECALL AND REDIRECTION
Idea: The refund is "may", by administrative instructions.
Transition in: cut. Framing: holds, slow push 1.03.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide → push 1.03 | — | panel with 4 lines' start shown |
| 0.26 | — | — | "\"may\" · administrative instructions" fades at end of line 4; highlight "may" |
| 1.8–3.4 | — | — | hold |

## s100
Continues: no
Section label: PART 5 · REDIRECTION CHARGES
Idea: Part 5 opens: redirection changes the address and may make an onward journey; keep three charges apart, first the request fee.
Transition in: wipe (from right, 0.5 s). Framing: wide.
Component: chapter-title (kicker `PART 5 · भाग 5`, title "Redirection: routes and charges", Hindi "redirection के रास्ते और charges"; stamp icon: envelope with arrow; value "05"). Compact top half only.
Layout: chapter title block (140–1780, 190–470). Below, three charge cards (x 160–660, 710–1210, 1260–1760; y 560–940), empty sand cards numbered 1–3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, title, stamp shown |
| 1.04 | — | — | Hindi title writes, yellow underline draws |
| 3.38 | — | — | dashed ink arrow draws from the stamp toward the right, small grey label "आगे का सफ़र" fades at its tip |
| 7.02 | — | — | three empty cards slide up, stagger 0.12 |
| 8.90 | — | — | card 1 "Request fee" pops |

## s101
Continues: s100
Section label: PART 5 · REDIRECTION CHARGES
Idea: Card 2 onward postage, card 3 insurance or other charges; reminder of the request fee rule.
Transition in: cut.
Layout: reminder chip under card 1 (410, 1000 — inside card bottom at y 880): "Accountable inward international".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards, card 1 lettered |
| 0.52 | — | — | card 2 "आगे के सफ़र का postage" fades |
| 2.48 | — | — | card 3 "Insurance / दूसरे charges" fades |
| 5.02 | camera {on: card 1, zoom 1.25} | — | card 1 second line "Accountable inward international item" fades |
| 8.04 | — | — | highlight "Request fee" |

## s102
Continues: s101
Section label: PART 5 · REDIRECTION CHARGES
Idea: Request fee: same PO delivery area free, else ₹6 per item; then letter-post routes: surface, airmail, reduced postage.
Transition in: cut. Sub-shots: `#charges` 0, `#routes` 5.74.
Layout `#routes`: title "Letter post के रास्ते" (960, 230). Three tall white cards (x 160–660, 710–1210, 1260–1760; y 330–900): Surface (ship ink icon drawn simple), Airmail (`airmail-plane-icon`), Reduced postage · कम postage (envelope-icon with a small "−" rupee-coin-icon).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.25 on card 1 (from s101) | — | card 1 lines "free" fades green under it |
| 2.94 | — | — | "नहीं तो ₹6 per item" fades |
| 4.70 | returns to wide by 5.6 | — | — |
| 5.74 | wide | — | cut to `#routes`: title, empty cards |
| 7.82 | — | — | Surface card content pops |
| 8.88 | — | — | Airmail card pops |
| 10.18 | — | — | Reduced postage card pops |

## s103
Continues: s102
Section label: PART 5 · REDIRECTION CHARGES
Idea: The three have different conditions; six situations in the table; all subject to available services, written request and foreign policy.
Transition in: cut. Sub-shots: `#routes` 0, `#table` 2.46.
Layout `#table` (stays to s115): `rule-table-card` (100–1820, 170–900), header "Mail · डाक | Redirected to · कहाँ | What applies · क्या लागू"; columns at x 100–520, 520–860, 860–1820; 6 rows of 108 px, cells in two lines (44 px English, Hindi 36 px). Groups: rows 1–3 "SURFACE" (sand left tag), rows 4–6 "AIRMAIL" (blue-grey tag). Rows lettered as each is spoken. Under the card, a condition band (100–1820, 920–1000): "उपलब्ध services · लिखित request · विदेशी policy".
Row texts: see s105–s115.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three route cards shown |
| 1.44 | — | — | "शर्तें अलग" chip pops under cards |
| 2.46 | wide | — | cut to `#table`: card, header, group tags shown |
| 5.04 | — | — | condition band reveals; three phrases fade at 5.78, 7.48, 9.24 |

## s104
Continues: s103
Section label: PART 5 · REDIRECTION CHARGES
Idea: No service is created that isn't available; surface mail, three situations; row 1 begins.
Transition in: cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, band shown |
| 0.46 | — | — | grey tail "· जो service उपलब्ध नहीं, वो नहीं बनती" fades at the band's right end |
| 4.53 | — | — | SURFACE tag pulses; yellow band sweeps rows 1–3 tag |
| 6.97 | push 1.06 on rows 1–3 | — | row 1 col 1 "Surface · within India" words in |
| 8.05 | — | — | row 1 col 2 "भारत में कहीं भी" begins fading |

## s105
Continues: s104
Section label: PART 5 · REDIRECTION CHARGES
Idea: Row 1: anywhere in India; letters, aerogrammes and postcards go free by air, whether or not air surcharge was paid.
Transition in: cut.
Row 1 col 3 line 1: "Letters, aerogrammes, postcards: हवा से free".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | push held 1.06 | — | row 1 cols 1–2 shown; band on row 1 |
| 1.66 | — | — | col 3 line 1 words in |
| 6.48 | — | — | "free" color to green |
| 8.20 | — | — | tiny grey suffix "(air surcharge हो या नहीं)" fades after line 1 |

## s106
Continues: s105
Section label: PART 5 · REDIRECTION CHARGES
Idea: Row 1 line 2: printed papers, newspapers and small packets go by surface; by air only with the addressee's written instructions…
Transition in: cut.
Row 1 col 3 line 2: "Printed papers, newspapers, small packets: surface · हवा = लिखित निर्देश + जमा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | row 1 line 1 shown; line 2 first half words in |
| 4.02 | — | — | ": surface" fades |
| 5.62 | — | — | "· हवा = लिखित निर्देश" fades |

## s107
Continues: s106
Section label: PART 5 · REDIRECTION CHARGES
Idea: …and the money deposited. Row 2: surface mail from a country without reduced charges for India.
Transition in: cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | "+ जमा" fades, row 1 complete |
| 2.57 | — | — | band moves to row 2 |
| 3.37 | — | — | row 2 col 1 "Surface · from a country without reduced charges for India" words in (two lines) |
| 7.09 | — | — | underline "without reduced charges" |

## s108
Continues: s107
Section label: PART 5 · REDIRECTION CHARGES
Idea: Row 2: to another country by surface, free; by air someone must undertake the air surcharge or combined charge.
Transition in: cut.
Row 2 col 2 "दूसरा देश"; col 3 line 1 "Surface: free · Air: air surcharge / combined charge".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | row 2 col 1 shown; col 2 fades |
| 1.16 | — | — | col 3 "Surface: free" fades, "free" green at 4.64 |
| 5.12 | — | — | "· Air: air surcharge / combined charge" words in |
| 9.92 | — | — | highlight "air surcharge" |

## s109
Continues: s108
Section label: PART 5 · REDIRECTION CHARGES
Idea: Undertaken by the sender, addressee or a third person; an addressee arranging it from India gives written instructions…
Transition in: cut.
Row 2 col 3 line 2: "कौन: sender / addressee / तीसरा व्यक्ति · भारत से addressee: लिखित निर्देश + पहले जमा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | row 2 line 1 shown |
| 1.04 | — | — | "कौन: sender / addressee / तीसरा व्यक्ति" words in, gap 0.3 |
| 4.42 | — | — | "· भारत से addressee: लिखित निर्देश" fades |

## s110
Continues: s109
Section label: PART 5 · REDIRECTION CHARGES
Idea: …and deposits in advance. Row 3: surface mail sent at reduced charges: onward by surface, a difference is payable.
Transition in: cut.
Row 3 col 1 "Surface · sent at reduced charges"; col 2 "surface से आगे"; col 3 line 1 "अंतर देना होता है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | "+ पहले जमा" fades; row 2 complete |
| 2.86 | — | — | band to row 3; col 1 words in |
| 6.26 | — | — | col 2 fades |
| 8.06 | — | — | col 3 line 1 fades; highlight "अंतर" |

## s111
Continues: s110
Section label: PART 5 · REDIRECTION CHARGES
Idea: The difference = postage paid vs postage straight to the new destination; if unpaid, taxed only for the difference.
Transition in: cut.
Row 3 col 3 line 2: "(दिया postage ↔ सीधे नए destination का postage) · न दिया: tax सिर्फ अंतर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | row 3 line 1 shown |
| 0.00 | — | — | "(दिया postage ↔" fades |
| 1.80 | — | — | "सीधे नए destination का postage)" fades |
| 6.18 | — | — | "· न दिया: tax सिर्फ अंतर" words in |
| 9.70 | — | — | underline "सिर्फ अंतर" |

## s112
Continues: s111
Section label: PART 5 · REDIRECTION CHARGES
Idea: Not double the difference. Airmail: three situations; row 4: within India, any place served by inland post.
Transition in: cut.
Row 3 tail: "— दोगुना नहीं". Row 4: "Airmail · within India" | "inland post वाली कोई भी जगह" | "inland post से जुड़ी किसी भी जगह redirect".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | "दोगुना नहीं" fades slate after row 3 line 2; strike "दोगुना" |
| 2.02 | camera eases to push 1.06 on rows 4–6 | — | AIRMAIL tag pulses |
| 4.52 | — | — | band to row 4; col 1 words in |
| 6.40 | — | — | col 2 and col 3 fade |

## s113
Continues: s112
Section label: PART 5 · REDIRECTION CHARGES
Idea: Row 5: airmail to another country; onward by air — air surcharge or combined charge from India to the new destination.
Transition in: cut.
Row 5: "Airmail · to another country" | "दूसरा देश" | line 1 "Air: भारत → नया destination, air surcharge / combined charge".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 rows 4–6 | — | rows 1–4 shown; band to row 5; col 1 words in |
| 0.98 | — | — | col 2 fades |
| 1.88 | — | — | col 3 line 1 words in |
| 5.98 | — | — | highlight "air surcharge / combined charge" |

## s114
Continues: s113
Section label: PART 5 · REDIRECTION CHARGES
Idea: Row 5 line 2: onward by surface is free, subject to the reduced-postage condition. Row 6: airmail sent at reduced charges; by surface, pay the difference: original postage…
Transition in: cut.
Row 5 line 2: "Surface: free (कम postage वाली शर्त)". Row 6: "Airmail · sent at reduced charges" | "redirect" | line 1 "Surface: अंतर — original postage (air surcharge छोड़कर) ↔ सीधे नया postage".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | row 5 line 2 words in; "free" green at 1.86 |
| 5.22 | — | — | band to row 6; col 1 words in |
| 8.20 | — | — | col 2 fades; col 3 "Surface: अंतर —" fades |
| 11.64 | — | — | "original postage" fades |

## s115
Continues: s114
Section label: PART 5 · REDIRECTION CHARGES
Idea: Excluding air surcharge, against the new destination's direct postage; by air, also the air surcharge or combined charge from India. Table complete.
Transition in: cut.
Row 6 line 2: "Air: + भारत → नया destination, air surcharge / combined charge".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.06 | — | "(air surcharge छोड़कर)" fades; strike-free underline under "छोड़कर" |
| 1.94 | — | — | "↔ सीधे नया postage" fades |
| 4.28 | — | — | row 6 line 2 words in |
| 9.08 | camera returns to wide by 10.1 | — | whole 6-row table holds, band soft on row 6 |

## s116
Continues: no
Section label: PART 5 · REDIRECTION CHARGES
Idea: Limits of services: international parcel post includes international air parcels.
Transition in: fade 0.4 s. Framing: wide.
Layout: title "Services की सीमा" (red, 140, 220). Left green-edged card (140–900, 300–900): `parcel-icon` + `airmail-plane-icon` small; "International parcel post" bold, beneath "⊃ international air parcels" with green tick. Right card (980–1780, 300–900): red header "उपलब्ध नहीं · Not available" (lines arrive s117).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title and both empty cards shown |
| 2.53 | — | — | "सीमा" underline |
| 5.09 | — | — | left card lettering words in; icons pop |
| 8.49 | — | — | green tick draws; "शामिल" chip fades |

## s117
Continues: s116
Section label: PART 5 · REDIRECTION CHARGES
Idea: Outward small-packet product, surface-airlift service and air-surcharge service are not available; every request must meet three tests.
Transition in: cut. Sub-shots: `#limits` 0, `#tests` 7.34.
Right card rows (y 420, 560, 700): "Outward small packet", "Surface airlift (SAL)", "Air surcharge service" — slate, each with a slate cross.
`#tests` layout: centre statement "हर redirection request" (960, 260); three big check tiles (x 160–660, 710–1210, 1260–1760; y 380–800): "उपलब्ध service", "लिखित request", "विदेशी policy", empty tick circles.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | limits cards shown; row 1 fades, cross draws |
| 2.40 | — | — | row 2 fades, cross |
| 4.64 | — | — | row 3 fades, cross |
| 7.34 | wide | — | cut to `#tests`: statement, tiles shown |
| 9.02 | — | — | tile 1 text pops |

## s118
Continues: s117
Section label: PART 5 · REDIRECTION CHARGES
Idea: Written request and foreign policy — all three must pass. Free air redirection is a group of only three.
Transition in: cut. Sub-shots: `#tests` 0, `#group` 4.61.
`#group` layout: title "Free हवाई redirection · सिर्फ 3" (960, 230). Three white tiles in a row (x 160–660, 710–1210, 1260–1760; y 330–680) each with `envelope-icon` variants. Below (y 760–960) a sand strip reserved for s119's slate items.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tiles shown, tile 1 lettered; tile 2 text pops |
| 1.42 | — | — | tile 3 text pops |
| 2.58 | — | — | three green ticks draw, stagger 0.2 |
| 4.61 | wide | — | cut to `#group`: title and three empty tiles |
| 7.53 | — | — | "3" pulses |

## s119
Continues: s118
Section label: PART 5 · REDIRECTION CHARGES
Idea: Letters, aerogrammes, postcards. An air parcel or small packet may fly, but that alone doesn't put it in the group.
Transition in: cut.
Sand strip: two slate items "Air parcel" and "Small packet", label "हवा से जा सकता है — group में नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tile 1 "Letters" pops |
| 0.92 | — | — | tile 2 "Aerogrammes" pops |
| 2.60 | — | — | tile 3 "Postcards" pops |
| 3.72 | — | — | sand strip slides up with "Air parcel", "Small packet" |
| 5.80 | — | — | label line fades |
| 8.70 | — | — | slate strike through both items; slate cross |

## s120
Continues: no
Section label: PART 5 · REDIRECTION CHARGES
Idea: Two charges differ: short-paid at first → inward rule usually takes double the deficiency.
Transition in: fade 0.4 s. Framing: wide.
Component: compare-cards (question "दो charges का फ़र्क"; left red band "Inward short-paid · कम postage", fact "कमी का दोगुना"; right yellow band "Redirection adjustment", fact "सिर्फ ज़रूरी अंतर" — right lands in s121).
Layout: question (960, 220); left card (140–900, 300–900), right card (1020–1780, 300–900), VS disc (960, 600).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question and both empty cards shown |
| 2.18 | — | — | left band text pops |
| 4.72 | — | — | "Inward नियम (आम तौर पर)" line fades |
| 6.70 | — | — | "कमी का दोगुना" pops big; underline "दोगुना" |

## s121
Continues: s120
Section label: PART 5 · REDIRECTION CHARGES
Idea: Redirection adjustment is only the needed difference. Exam angle begins: accountable international request — the special recall & redirection framework.
Transition in: cut. Sub-shots: `#compare` 0, `#exam` 5.76.
`#exam`: same Exam-angle panel look as s096 (sand, yellow bar, red caps label); four numbered lines y 360, 500, 640, 780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown; right band text pops |
| 1.60 | — | — | "सिर्फ ज़रूरी अंतर" pops big; highlight "ज़रूरी अंतर" at 3.94 |
| 5.76 | wide | — | cut to `#exam`: panel, label |
| 7.00 | — | — | line 1 "Accountable international request: खास recall + redirection ढाँचा (Reg. 119A)" words in |

## s122
Continues: s121
Section label: PART 5 · REDIRECTION CHARGES
Idea: Points 2 and 3: free air redirection — letters, aerogrammes, postcards; reduced-postage redirection — only the needed difference.
Transition in: cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 shown; line 2 "Free हवाई redirection:" words in |
| 1.82 | — | — | "letters · aerogrammes · postcards" fades in, gap 0.9 per word group (1.82, 2.72, 4.08) |
| 5.16 | — | — | line 3 "कम postage वाली redirection:" words in |
| 7.40 | — | — | "सिर्फ ज़रूरी अंतर" fades; highlight |

## s123
Continues: s122
Section label: PART 5 · REDIRECTION CHARGES
Idea: Point 4: international parcel post includes air parcels. Exam confusion: request fee vs cost of the onward international journey.
Transition in: cut. Sub-shots: `#exam` 0, `#trap` 3.84.
Component: exam-trap (`#trap`): banner "EXAM TRAP · परीक्षा का जाल" with line "दो अलग charges"; two cards: "Request fee" (stamp "₹6", Hindi "redirection का शुल्क") and "Onward postage" (stamp "✈", Hindi "आगे के international सफ़र का खर्च", yellow border = tricky one); remember bar in s124.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–3 shown; line 4 "International parcel post ⊃ air parcels" words in |
| 2.14 | — | — | highlight "air parcels" |
| 3.84 | wide | — | cut to `#trap`: banner shown |
| 6.28 | — | — | left card slides up |
| 7.72 | — | — | right card slides up |

## s124
Continues: s123
Section label: PART 5 · REDIRECTION CHARGES
Idea: Two separate charges.
Transition in: cut. Framing: holds.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap cards shown; remember bar slides up: "Request fee ≠ आगे का postage" |
| 0.78 | — | — | underline "≠" |
| 1.2–2.08 | — | — | hold |

## s125
Continues: no
Section label: RECAP · PARTS 4 AND 5
Idea: Recap envelope with four keywords; row 1 ticks: outward recall from the booking office, no request fee.
Transition in: fade 0.5 s (after a one-second breath carried by the cut point).
Component: recap-card (title "Recall & redirection", seal "4").
Layout: `recap-envelope-card` (260–1660, 200–960). Rows (English term bold, Hindi beneath, yellow fact pill right):
1 "Outward recall" / "बाहर जाने वाली डाक की वापसी" — pill "Booking office · बिना request fee".
2 "Inward redirection" / "पुनः प्रेषण" — pill "Same area free · नहीं तो ₹6".
3 "Free air redirection" / "मुफ़्त हवाई" — pill "Letters · aerogrammes · postcards".
4 "Reduced-postage redirection" / "कम postage वाली" — pill "सिर्फ ज़रूरी अंतर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card, flap title, seal shown; rows empty |
| 1.56 | — | — | four row terms fade, stagger 0.15 (pills still hidden) |
| 5.78 | — | — | row 1 pill pops |
| 9.00 | — | — | row 1 green tick draws |

## s126
Continues: s125
Section label: RECAP · PARTS 4 AND 5
Idea: Rows 2 and 3 tick.
Transition in: cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked; row 2 band sweeps |
| 1.58 | — | — | row 2 pill pops |
| 4.30 | — | — | row 2 tick draws |
| 5.06 | — | — | row 3 pill pops |
| 9.12 | — | — | row 3 tick draws |

## s127
Continues: s126
Section label: RECAP · PARTS 4 AND 5
Idea: Row 4 ticks; the full recap holds.
Transition in: cut. Framing: slow push 1.03.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide → 1.03 | — | rows 1–3 ticked; row 4 pill pops |
| 3.14 | — | — | row 4 tick draws; seal pulses |
## s128
Continues: no
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: the term "Undeliverable", then its reasons built one by one.
In: wipe from right (new part). Framing: wide, still camera.
Layout: small red kicker `PART 6 · भाग 6` at (140, 200). Left: key-term-stamp at x 120–880, y 230–590: "Undeliverable" (Inter bold 84, white) with "अवितरणीय" (Hindi 48, pale yellow) beneath; under it at y 680 a grey Hindi line "लागू शर्तों में deliver न हो सके" (40). Right: white card x 960–1800, y 230–960, red heading "वजहें" (48); four numbered rows on 160 px pitch from y 360 (Hindi 44, English terms inline), parcel-icon (scale 0.5) at the card's top-right corner.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, key-term-stamp + term already on (pop at 0.0); right card frame on |
| 0.80 | — | — | fade meaning line |
| 5.12 | — | — | fade heading "वजहें" |
| 6.00 | — | — | slide row 1 "मना करना" from left |
| 7.18 | — | — | slide row 2 "notice के बाद भी न लेना" |

## s129
Continues: s128
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: the last two reasons, then the staff's standard remark as an official mark.
In: cut. Framing: wide.
Layout: as s128. Rows 3 and 4 fill the right card. Under the meaning line on the left, a round red postmark (r 120, centre 500, 850) holding "Standard remark" (Inter 36 bold) with "मानक टिप्पणी" (Hindi 34) beneath.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s128 layout holds, rows 1–2 on |
| 0.00 | — | — | slide row 3 "अनजान या अधूरा पता" |
| 1.86 | — | — | slide row 4 "redirection के निर्देश दिए बिना चले जाना" |
| 6.44 | — | — | rows 1–4 colour to supporting grey |
| 10.02 | — | — | stamp postmark "Standard remark · मानक टिप्पणी" |
| 10.74 | — | — | underline "Standard remark" (yellow) |

## s130
Continues: s129
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: the official mark is proof until proved otherwise; then the deposit-and-return card (all six rows) begins.
In: cut. Framing: wide.
Sub-shots: `#mark` 0–5.2 (s129 layout); `#deposit` from 5.2.
Layout `#deposit`: rule-table-card x 140–1780, y 180–960, red header "Deposit और वापसी · छोटे में" (white, Hindi 44). Six rows (108 px): 1 "आम deposit: 7 दिन, पूछताछ असफल होने के बाद" · 2 "Addressee ने माँगा: अवधि administrative instructions से" · 3 "मना / न लेना / बिना बताए पता छोड़ना → तुरंत वापसी" · 4 "Sender साफ़ → sender, नहीं तो RLO" · 5 "Proof of delivery: रोककर नष्ट" · 6 "मृत addressee: sender, नहीं तो RLO". Hindi 40, English terms inline. Rows 2–6 shown in supporting grey at entry, turning ink as spoken.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#mark` on; fade line "उल्टा साबित न हो, तब तक सबूत" under postmark (y 960, Hindi 40) |
| 2.72 | — | — | highlight that line |
| 5.22 | cut to `#deposit` | — | card + header + all six rows (grey) on with stagger 0.08 |
| 8.38 | — | — | row 1 colour ink; highlight "7 दिन" (9.16) |

## s131
Continues: s130
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: addressee-requested deposit; the three cases that return at once.
In: cut. Framing: wide, slow push to 1.04 on rows 2–3 by 6.0, held.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | deposit card holds, row 1 ink + highlighted |
| 0.00 | — | — | row 2 colour ink; move yellow band to row 2 |
| 3.28 | — | — | highlight "administrative instructions" in row 2 |
| 5.14 | push 1.04 {on: row 3} | — | row 3 colour ink; highlight "मना" (5.14), "न लेना" (6.72), "पता छोड़ना" (9.02) |

## s132
Continues: s131
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: no holding: prompt return to sender, else RLO.
In: cut. Framing: holds the push, returns to wide by 2.3.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.04 | — | row 3 on; highlight "तुरंत वापसी" |
| 2.32 | back to wide (0.8 s) | — | row 4 colour ink; highlight "sender" (5.72) |
| 7.38 | — | — | highlight "RLO" in row 4; pop small red tag "Returned Letter Office" (Inter 36) right of row 4, inside the card |

## s133
Continues: s132
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: returned article to sender; POD withheld and destroyed; deceased addressee.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 on |
| 0.00 | — | — | row 5 colour ink |
| 3.22 | — | — | highlight "Proof of delivery" |
| 5.14 | — | — | underline "रोककर नष्ट" (yellow) |
| 6.08 | — | — | row 6 colour ink; highlight "sender" (8.02) |

## s134
Continues: s133
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: deceased-addressee rule in force 17 August 2026; then the foreign rule: refused or unclaimed goes to the Foreign Post Office.
In: cut. Framing: wide.
Sub-shots: `#deposit` 0–7.7; `#route` from 7.76.
Layout `#route`: foreign-route-strip centred (960, 620); globe-icon on post-left, post-office-icon on post-right (label "Delivery office · वितरण डाकघर" under it); parcel-icon resting on post-right. Red heading at y 230: "International refused / unclaimed item".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all six rows on; highlight "RLO" in row 6 |
| 3.52 | — | — | stamp round red postmark at row 6 right: "17 August 2026" + "S.O. 4537(E)" (Inter 32) |
| 7.76 | cut to `#route` | — | strip, icons, parcel on |
| 10.36 | — | — | words heading "International refused / unclaimed item" |

## s135
Continues: s134
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: it goes back to the Foreign Post Office; deceased international too; the delivery office doesn't break this route.
In: cut. Framing: wide.
Layout: as `#route`. A white tag over mid-sea: "Foreign Post Office" (Inter 44 bold) / "विदेश डाकघर" (Hindi 38). Bottom band (y 880–980): sand strip.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route on, parcel at post-right |
| 0.00 | — | — | pop tag "Foreign Post Office" at mid-sea |
| 1.42 | — | — | place parcel-icon at mid-sea (lifts and sets down on the strip) |
| 4.14 | — | — | fade band line "मृत addressee वाला international article: यही शर्त" |
| 8.22 | — | — | draw dashed slate arrow delivery office → its own route, strike it (10.70) |

## s136
Continues: no
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: RLO as a key term and what it handles.
In: fade 0.4. Framing: wide.
Layout: key-term-stamp left x 120–880, y 200–560: "Returned Letter Office (RLO)" (Inter 56 bold, two lines) / "लौटाई गई डाक का कार्यालय" (Hindi 40). Right card x 960–1800, y 200–600: heading "क्या संभालता है" and three rows (Hindi 42): unclaimed · refused · गायब / अधूरा / न पढ़ा जाने वाला पता. Bottom half y 640–960 left empty for s137's two figures (grey dashed outlines shown faintly from 0).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | key-term stamp with term on; right card frame on |
| 1.44 | — | — | slide row "unclaimed" |
| 2.68 | — | — | slide row "refused" |
| 5.32 | — | — | slide row "गायब, अधूरा या न पढ़ा जाने वाला पता" |

## s137
Continues: s136
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: RLO detention: unaccountable 15 days, accountable 30 days.
In: cut. Framing: wide.
Layout: lower half two perforated stamp cards (red) x 160–900 and x 1020–1760, y 650–980: "Unaccountable item" (Inter 40) + big "15 दिन" (white 96); "Accountable item" + "30 दिन". Grey source under the right card: "Regulation 67".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s136 holds |
| 0.00 | — | — | fade Hindi line across top of lower half "Addressee और sender, दोनों को delivery न हो" (y 630, 38) |
| 6.16 | — | — | pop left stamp card "Unaccountable item"; count "15" at 7.28 |
| 8.62 | — | — | pop right stamp card "Accountable item"; count "30" at 9.62; fade source |

## s138
Continues: no
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: the five disposal rules, all on screen, highlighted as spoken.
In: fade 0.4. Framing: wide.
Layout: rule-table-card x 140–1780, y 170–960, red header "निपटान · पाँच नियम" + source strip "Regulation 68". Two columns (article | निपटान), five rows: 1 Intrinsic value वाले articles → नीलामी · 2 बिना value वाले कागज़ → रद्दी में बिक्री या नष्ट · 3 Magazines, periodicals, newspapers → public काम, Regional Head की मर्ज़ी से · 4 Unpaid postcards और letter cards → तुरंत नष्ट · 5 कोई भी article, public भलाई में ज़रूरी हो → तुरंत नष्ट. Hindi 40.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + header on |
| 1.02 | — | — | slide rows 1–5 up, stagger 0.25 |
| 3.16 | — | — | highlight row 1 (yellow band) |
| 5.62 | — | — | underline "नीलामी" |
| 6.32 | — | — | move band to row 2 |

## s139
Continues: s138
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: waste paper or destroyed; anything destroyed at once for public good; then disposal by the Head's chosen way.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds, band on row 2 |
| 0.00 | — | — | highlight "रद्दी में बिक्री या नष्ट" |
| 2.34 | — | — | move band to row 5; highlight "तुरंत नष्ट" (5.82) |
| 7.06 | — | — | slide sand strip under table (y 880–960, inside card bottom): "अवधि के बाद निपटान: Circle Head / Regional Head के तरीके से" (Hindi 38) |

## s140
Continues: s139
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: the Head's discretion; then foreign letter post returns to its origin country.
In: cut. Framing: wide.
Sub-shots: `#table` 0–3.9; `#route` from 3.92: foreign-route-strip centred (960, 620), globe-icon post-left with tag "Origin देश · मूल देश", post-office-icon post-right "भारत"; envelope-icon resting on post-right; heading y 240 "Undeliverable letter post (विदेश से)".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table + strip on |
| 0.00 | — | — | highlight "Circle Head / Regional Head" |
| 3.92 | cut to `#route` | — | strip, icons, envelope on; words heading (4.10) |
| 7.56 | — | — | pulse globe tag "मूल देश" |
| 8.56 | — | — | place envelope-icon at post-left (travels right→left) |

## s141
Continues: s140
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: there due charges are recovered and it goes to the sender; then four exceptions (table), first: postcard without sender's address.
In: cut. Framing: wide.
Sub-shots: `#route` 0–3.9; `#except` from 3.92: rule-table-card x 140–1780, y 170–960, header "चार अपवाद · वापसी", source strip "foreign letter post". Rows (Hindi 40, English terms inline): 1 बिना sender पते वाला postcard: नहीं लौटता; registered postcard लौटता है · 2 बिना registration, बिना कीमत printed papers (books नहीं): नहीं लौटते, जब तक sender का note न हो · 3 Undelivered insured letters: जितनी जल्दी हो सके वापस · 4 Inland article विदेश redirect: तभी, जब international शर्तें पूरी करे.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route on, envelope at post-left |
| 0.40 | — | — | pop chip under globe "due charges वसूलकर → sender" |
| 3.92 | cut to `#except` | — | card + header on; rows 1–4 in grey, stagger 0.2 |
| 5.86 | — | — | row 1 ink; highlight "नहीं लौटता" |
| 10.06 | — | — | highlight "registered postcard लौटता है" in green text colour (allowed) |

## s142
Continues: s141
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: unregistered valueless printed papers don't return unless the sender's note asks.
In: cut. Framing: wide, push 1.05 on row 2 by 1.0, held.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds, row 1 ink |
| 0.00 | push 1.05 {on: row 2} | — | row 2 ink; band on row 2 |
| 4.28 | — | — | underline "books नहीं" |
| 7.92 | — | — | highlight "sender का note" |
| 11.22 | — | — | fade small grey note under row 2 inside card: "destination देश की भाषा में" (Hindi 38) |

## s143
Continues: s142
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: insured letters return as soon as possible; inland article redirected abroad only if fit.
In: cut. Framing: returns to wide by 0.8.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | to wide | — | rows 1–2 on |
| 0.00 | — | — | row 3 ink; band to row 3; highlight "जितनी जल्दी हो सके" (2.26) |
| 4.64 | — | — | row 4 ink; band to row 4 |
| 9.48 | — | — | highlight "redirect" in row 4 |

## s144
Continues: s143
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: the condition lands; then: in which dispatch does it return?
In: cut. Framing: wide.
Sub-shots: `#except` 0–4.7; `#dispatch` from 4.71: question "वापसी किस dispatch में?" (red heading 56) at y 230; three white chips in a row (x 180–1740, y 380–560): "Priority items", "Airmail letters", "Airmail postcards" (Inter 44 bold); an arrow down to a red pill at y 760 "Priority dispatches" with airmail-plane-icon (scale 1.2) beside it.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds; highlight "international शर्तें पूरी करे" (3.28) |
| 4.71 | cut to `#dispatch` | — | words question |
| 6.65 | — | — | pop chip "Priority items" |
| 8.27 | — | — | pop chip "Airmail letters" |
| 9.97 | — | — | pop chip "Airmail postcards" |

## s145
Continues: s144
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: they return in priority dispatches; special rule; where surface isn't available, the best available means.
In: cut. Framing: wide.
Layout: as `#dispatch`; sand band at y 860–980: "Surface उपलब्ध नहीं → सबसे सही उपलब्ध साधन" (Hindi 40).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chips on |
| 0.00 | — | — | draw arrow; pop pill "Priority dispatches" + plane icon (slide from left) |
| 2.36 | — | — | fade grey tag beside pill "खास नियम: priority + airmail" (Hindi 38) |
| 6.26 | — | — | slide up sand band; highlight "सबसे सही उपलब्ध साधन" (9.36) |

## s146
Continues: no
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: a written change-of-address notice is valid at most 3 months; redirection charging still applies.
In: fade 0.4. Framing: wide.
Photo: change-of-address-card-cutout as a paper cut-out (tilt −2°) at x 160–900, y 260–760 with caption "Change-of-address card · उदाहरण" and credit (drawn fallback: inland-letter-card at the same place).
Layout right: perforated red stamp card x 1000–1760, y 240–620: "पता बदलने की लिखित सूचना" (Hindi 40, white) and big "3 महीने" (white 110) with "max · ज़्यादा से ज़्यादा" above it. Below at y 700–860 a sand chip "Redirection की charging शर्त भी" (Hindi 40).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo cut-out on (pop) |
| 0.32 | — | — | slide stamp card with its heading |
| 3.56 | — | — | count "3" with suffix " महीने"; stamp postmark "valid" (4.36) |
| 5.80 | — | — | slide chip "Redirection की charging शर्त भी" |

## s147
Continues: no
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: undeliverable foreign money orders: inward → origin country; outward → remitter.
In: fade 0.4. Framing: wide.
Layout: red heading y 220 "Undeliverable foreign money orders" (Inter 56) with "अवितरित विदेशी money orders" beneath (Hindi 40). Three white rows x 160–1760, y 360–960, 190 px each: icon (rupee-coin-icon in an envelope-icon) left, the case, a red arrow, the destination pill. Row 3 is for s148.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 2.98 | — | — | slide row 1 "Inward foreign MO, deliver न हो" |
| 6.28 | — | — | draw arrow; pop pill "Origin देश" |
| 8.26 | — | — | slide row 2 "Outward foreign MO, undeliverable होकर लौटे" |
| 11.92 | — | — | draw arrow; pop pill "Remitter" |

## s148
Continues: s147
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: if not even returnable to the remitter, the issuing office treats it as void, on a condition.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 on |
| 0.00 | — | — | slide row 3 "Remitter को भी न लौट सके" |
| 2.48 | — | — | draw arrow; pop pill "Issuing office" |
| 4.30 | — | — | stamp slate-ringed tag "void" beside pill |
| 5.56 | — | — | fade grey condition line inside row 3: "शर्त: payee और remitter, दोनों को payment न हुआ हो" (Hindi 38) |

## s149
Continues: s148
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: void after the end of the second month after issue (January → end of March); after 3 years unpaid amount is forfeited.
In: cut. Framing: wide.
Sub-shots: `#mo` 0–3.8; `#months` from 3.82: three calendar-icons in a row (scale 1.3) at x 320, 960, 1600, y 420, labelled "January" (issue), "February", "March · अंत" (yellow ring); track line beneath. Lower panel y 720–960: red stamp card "3 साल के बाद" for s149–s150.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#mo` on; highlight "दूसरे महीने के अंत तक" in a line typed under row 3 |
| 3.82 | cut to `#months` | — | three calendars on; label "January · issue" pops at 4.30 |
| 6.10 | — | — | grow track to March; draw yellow ring on "March · अंत" |
| 7.76 | — | — | slide lower card "Booking से 3 साल बाद भी unpaid रकम" (Hindi 40) |

## s150
Continues: s149
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: forfeited to Government revenue; then Exam angle point 1: deposit 7 days.
In: cut. Framing: wide.
Sub-shots: `#months` 0–3.6; `#exam` from 3.70: Exam-angle look (sand panel x 120–1800, y 190–980, yellow bar at left, red caps label "EXAM ANGLE · परीक्षा की नज़र"); five numbered lines on 150 px pitch from y 320 (Hindi 42, terms inline).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | calendars + lower card on |
| 1.20 | — | — | stamp red postmark "Government revenue" on the lower card |
| 3.70 | cut to `#exam` | — | panel + label on (one-second breath before it, as cut lands) |
| 4.92 | — | — | slide line 1 "आम deposit: पूछताछ असफल होने के बाद 7 दिन"; highlight "7 दिन" (8.14) |

## s151
Continues: s150
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: points 2 and 3.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 on |
| 0.00 | — | — | slide line 2 "International refused / unclaimed → Foreign Post Office" |
| 2.70 | — | — | highlight "Foreign Post Office" |
| 4.42 | — | — | slide line 3 "RLO: unaccountable 15 दिन · accountable 30 दिन"; highlight "15" (6.04), "30" (7.98) |

## s152
Continues: s151
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: points 4 and 5; then the exam trap.
In: cut. Framing: wide.
Sub-shots: `#exam` 0–8.2; `#trap` from 8.26: exam-trap look: full-width red banner x 120–1800, y 200–420 with yellow warning triangle, "EXAM TRAP · परीक्षा का जाल" (pale yellow caps) and "Exam में यहीं confusion होता है" (white Hindi 44). Below, two white cards side by side (y 480–900): left "Postcard, बिना sender पता" → "नहीं लौटता"; right (yellow border) "Registered postcard" → "लौटता है" (s153).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–3 on |
| 0.00 | — | — | slide line 4 "मृत addressee: sender की जानकारी हो → sender" |
| 3.84 | — | — | slide line 5 "पता बदलने की सूचना: max 3 महीने"; highlight "3 महीने" (7.12) |
| 8.26 | cut to `#trap` | — | banner on; words trap line (8.68) |
| 9.48 | — | — | pop left card "Postcard, बिना sender पता · नहीं लौटता" |

## s153
Continues: s152
Section label: PART 6 · UNDELIVERABLE ARTICLES
Idea: the twist: a registered postcard returns even without the sender's address.
In: cut. Framing: wide, push 1.06 on the right card by 2.0, held.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner + left card on |
| 0.00 | — | — | pop right card (yellow border) "Registered postcard" |
| 1.78 | push 1.06 {on: right card} | — | fade line "sender का पता न हो, तब भी" |
| 3.88 | — | — | words "लौटता है" in green; draw green tick |

## s154
Continues: no
Section label: RECAP · PART 6
Idea: recap envelope, four keywords ticking green as said.
In: fade 0.5 (after a one-second breath). Framing: wide.
Component: recap-card — four rows, title "Undeliverable articles" on the flap, seal "4"; no pills beyond the fact on each row.
Layout: recap-envelope-card x 260–1660, y 200–960. Rows: 1 "Deposit" / "जमा" · pill "7 दिन, पूछताछ के बाद" · 2 "Foreign Post Office" / "विदेश डाकघर" · pill "refused / unclaimed" · 3 "Returned Letter Office (RLO)" / "लौटाई गई डाक का कार्यालय" · pill "15 / 30 दिन" · 4 "Registered postcard" / "रजिस्टर्ड पोस्टकार्ड" · pill "बिना पते भी लौटता".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card, flap title "RECAP · दोहराव", seal on |
| 0.34 | — | — | rows 1–4 terms fade in (stagger 0.15), pills hidden |
| 5.58 | — | — | pop pill row 1 |
| 9.30 | — | — | draw green tick row 1 |

## s155
Continues: s154
Section label: RECAP · PART 6
Idea: rows 2 and 3 tick.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, row 1 ticked |
| 0.00 | — | — | pop pill row 2 |
| 3.40 | — | — | draw green tick row 2 |
| 3.76 | — | — | pop pill row 3; highlight "15" (6.08), "30" (7.62) |
| 8.36 | — | — | draw green tick row 3 |

## s156
Continues: s155
Section label: RECAP · PART 6
Idea: row 4 ticks; the card holds.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked |
| 0.00 | — | — | pop pill row 4 |
| 3.68 | — | — | draw green tick row 4; pulse seal |

## s157
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: Part 7 opener: abroad, the destination's law decides; the sender's instructions guide the foreign administration but can't extend its period.
In: wipe from right (new part). Framing: wide.
Layout: top strip y 180–330: red kicker "PART 7 · भाग 7", title "Parcel instructions" (Inter 64 bold) with "विदेशी parcel: sender के निर्देश" (Hindi 42, red) beneath. foreign-route-strip centred (960, 660); globe-icon on post-left with tag "Destination देश का कानून", post-office-icon on post-right "भारत · sender"; parcel-icon on post-left.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title strip, route, icons, parcel on |
| 0.60 | — | — | pop tag "Destination देश का कानून" over globe |
| 3.78 | — | — | draw dashed red arrow from post-right toward globe; pop envelope-icon note "निर्देश" on it (5.14) |
| 9.60 | — | — | pop chip under globe "तय अवधि"; at 10.62 strike line "उससे ज़्यादा रोकना" (slate) |

## s158
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: on an outward article the sender writes instructions on the address side, in a language the destination understands.
In: fade 0.4. Framing: wide.
Layout: envelope-icon scaled 4 (880×600) at x 160–1040, y 260–860, address side up; a yellow-edged instruction strip on its lower-left (scene draws) for s159's lines. Right column x 1120–1780: heading "Outward foreign article" (Inter 48) + "पते वाली तरफ़ निर्देश" (Hindi 40); chip at y 620 "destination देश की भाषा में".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + right heading on |
| 2.10 | — | — | fade sub-line "Sender लिख सकता है" |
| 3.64 | — | — | draw arrow to address side; reveal instruction strip (empty, ruled) |
| 5.70 | — | — | slide chip "destination देश की भाषा में" |

## s159
Continues: s158
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: two instructions written on the strip.
In: cut. Framing: wide, push 1.05 on the envelope by 1.4, held.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, chip on |
| 0.32 | push 1.05 {on: envelope} | — | fade red label "दो निर्देश" on the strip |
| 1.44 | — | — | type line 1 "1 · Redirect न किया जाए" (Hindi 42) |
| 4.02 | — | — | type line 2 "2 · Deliver न हो → तय अवधि के बाद लौटाएँ" |

## s160
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: if the destination's period is shorter than the sender's, the article returns earlier; the sender's instruction can't extend the legal period.
In: fade 0.4. Framing: wide.
Layout: two horizontal bars on a white card x 160–1760, y 220–720 (relative, no numbers): "Destination देश की अवधि" (shorter, red) and "Sender की अवधि" (longer, sand); a vertical dashed line at the red bar's end with a parcel-icon (scale 0.6) and label "यहीं वापसी". Bottom band y 800–960: "Sender का निर्देश, कानूनी अवधि नहीं बढ़ाता" (Hindi 44).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + both labels on |
| 0.32 | — | — | grow red bar (origin left) |
| 1.68 | — | — | grow sand bar, longer |
| 4.22 | — | — | draw dashed line; pop parcel + "यहीं वापसी" (4.62) |
| 6.24 | — | — | slide band; underline "नहीं बढ़ाता" (8.84) |

## s161
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: a foreign parcel's disposal instruction goes on the parcel and on the dispatch note, on its back.
In: fade 0.4. Framing: wide.
Layout: parcel-icon (scale 2.6) at x 160–680, y 400–840; dispatch-note-form (scale 1.4) at x 900–1740, y 300–890. Red heading y 210 "Foreign parcel · disposal का निर्देश". Yellow instruction tags (scene-drawn, "निर्देश") on each.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, parcel, dispatch note on |
| 3.20 | — | — | pop tag "निर्देश" on the parcel |
| 4.36 | — | — | pop tag on dispatch note; fade grey line "जहाँ dispatch note इस्तेमाल हो" under it (5.70) |
| 9.70 | — | — | draw ink arrow curling behind the note; fade label "पीठ पर · back" |

## s162
Continues: s161
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: only 1 instruction; for USA also on the customs declaration; then seven options in four groups.
In: cut. Framing: wide.
Sub-shots: `#note` 0–7.9; `#options` from 7.99: white card x 140–1780, y 180–980, header "Disposal के 7 विकल्प · 4 groups"; seven rows (80 px, Hindi 40) under four colour-banded group labels at left: A Advice of non-delivery (sender को · destination देश में किसी और को) · B Return (तुरंत, तय रास्ते से · तय अवधि के बाद, destination की अवधि के अंदर) · C Delivery (किसी और को, redirection + charges वसूलकर · मूल addressee को redirect) · D Abandoned मानना.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#note` on |
| 0.54 | — | — | stamp red perforated chip "1 निर्देश" on the note |
| 2.62 | — | — | slide customs-declaration-form (scale 0.5) in at bottom-centre with tag "USA" and its own "निर्देश" tag (4.86) |
| 7.99 | cut to `#options` | — | card + header on |
| 10.11 | — | — | group labels A–D and all 7 rows fade in grey, stagger 0.08 |

## s163
Continues: s162
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: the four groups brighten as spoken; the chosen return period stays within the destination's.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all 7 rows on, grey |
| 0.00 | — | — | group A rows colour ink; band on A |
| 2.06 | — | — | group B ink; band to B |
| 3.46 | — | — | group C ink; band to C |
| 6.48 | — | — | group D ink; band to D |
| 7.80 | — | — | highlight B row 2 "तय अवधि के बाद" |

## s164
Continues: s163
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: within the destination's period; the instruction must be clear; "Do not redirect" means no automatic redirection.
In: cut. Framing: wide.
Sub-shots: `#options` 0–6.8; `#noredirect` from 6.84: tag "Redirect न करें" (yellow-edged, Hindi 48) at top-left x 180–900, y 220–330; parcel-icon (scale 1.6) on a ground line at x 300, y 760, post-office-icon "पहला पता" at x 780; dashed arrow to a second post-office-icon "दूसरा पता" at x 1500.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | options on, band on B |
| 0.00 | — | — | underline "destination की अवधि के अंदर" in B row 2 |
| 3.74 | — | — | fade sand strip at card bottom "निर्देश साफ़ हो: क्या करना है" |
| 6.84 | cut to `#noredirect` | — | tag, parcel, first address on |
| 8.62 | — | — | pop slate cross on first address ("delivery असफल") |
| 11.80 | — | — | draw dashed arrow to second address; pop it (12.36) |

## s165
Continues: s164
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: it won't go there; with no instruction the parcel returns automatically, no advice of non-delivery, return charges from the sender.
In: cut. Framing: wide.
Sub-shots: `#noredirect` 0–1.2; `#none` from 1.22: foreign-route-strip centred (960, 620), globe post-left, post-office-icon post-right "भारत · sender"; parcel on post-left. Heading y 220 "कोई निर्देश नहीं?" (Hindi 52 red).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#noredirect` on |
| 0.22 | — | — | strike dashed arrow + second address (slate) |
| 1.22 | cut to `#none` | — | route, parcel, heading on |
| 2.92 | — | — | place parcel at post-right ("अपने आप वापसी") |
| 4.98 | — | — | pop chip "Advice of non-delivery" with slate strike (5.62) |
| 7.94 | — | — | pop chip with rupee-coin-icon "वापसी charges: sender" |

## s166
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: an abandoned parcel may be sold or destroyed by the destination; who pays for onward travel?
In: fade 0.4. Framing: wide.
Layout: key-term-stamp left x 120–880, y 220–580: "Abandoned parcel" / "परित्यक्त parcel" with parcel-icon (scale 0.6) at its corner. Right white card x 960–1800, y 220–580: "Destination administration, अपने नियमों से" and two chips "बेचना" · "नष्ट करना". Bottom band y 700–960 (sand): question "आगे के सफ़र का पैसा कौन दे?" (Hindi 52) with rupee-coin-icon.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | key-term stamp on |
| 1.44 | — | — | slide right card heading |
| 4.46 | — | — | pop chip "बेचना" |
| 5.36 | — | — | pop chip "नष्ट करना" |
| 7.17 | — | — | slide band; words question; pop rupee coin (9.31) |

## s167
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: a foreign parcel's postage covers only up to the original destination office; return or redirection can bring new postage and handling charges.
In: fade 0.4. Framing: wide.
Layout: foreign-route-strip centred (960, 560): post-office-icon "भारत · booking" on post-right, globe-icon with a small post-office-icon "मूल destination office" on post-left. Green-free: a sand bar over the route labelled "Postage: यहाँ तक". Beyond the left end, a dashed red arrow curving down to y 860 into two chips: "नया postage" · "handling charges".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route + icons on, parcel on post-right |
| 1.36 | — | — | place parcel at post-left |
| 1.92 | — | — | grow sand bar along route; fade "Postage: सिर्फ यहाँ तक" (2.70) |
| 5.28 | — | — | draw dashed arrow (वापसी / redirection) |
| 7.82 | — | — | pop chip "नया postage"; pop chip "handling charges" (9.00) |

## s168
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: five conditions on charges, built one by one (first two).
In: fade 0.4. Framing: wide.
Layout: white card x 160–1760, y 190–990, red heading "पाँच शर्तें" (52); five numbered rows (red number badges) on 150 px pitch from y 300, Hindi 40 with English terms inline, one row each.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading on |
| 0.98 | — | — | slide row 1 "वापसी के charges: sender से" |
| 3.60 | — | — | slide row 2 "Redirection (देश के अंदर या बाहर): आगे की शर्तें पूरी हों तभी" |
| 7.68 | — | — | highlight "तभी" |

## s169
Continues: s168
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: who may ask for redirection; extra journey charges of an undelivered redirected parcel.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 on |
| 0.38 | — | — | rows 1–2 colour supporting grey; slide row 3 "माँग: sender (posting के समय) या addressee (extra charges की ज़िम्मेदारी लेकर)" |
| 7.84 | — | — | slide row 4 "Redirect parcel भी deliver न हो: extra सफ़र के charges, sender" |
| 10.86 | — | — | highlight "extra सफ़र के charges" |

## s170
Continues: s169
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: outside India, extra postage usually from the addressee; an agent in India may pay it in advance.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 on |
| 0.00 | — | — | highlight "sender" in row 4 |
| 1.32 | — | — | rows 3–4 to grey; slide row 5 "भारत से बाहर redirection: extra postage आम तौर पर addressee से" |
| 8.00 | — | — | fade grey sub-line under row 5 "भारत में agent, पहले भी दे सकता है" |
| 10.94 | — | — | highlight "agent" |

## s171
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: customs duty abroad is usually cancelled on return; warehousing, repacking and other uncancelled charges may be recovered.
In: fade 0.4. Framing: wide.
Layout: two white cards side by side, x 160–920 and x 1000–1760, y 220–900. Left: header sand "वापसी पर रद्द", big "Customs duty" (Inter 52) + "विदेश में लगी" (Hindi 40), parcel-icon returning arrow. Right: header red "फिर भी वसूले जा सकते", three rows "Warehousing" · "Repacking" · "दूसरे रद्द न हुए charges" with rupee-coin-icon.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both card frames + headers on |
| 0.90 | — | — | fade "Customs duty" + Hindi |
| 3.96 | — | — | stamp postmark "आम तौर पर रद्द" on left card |
| 4.84 | — | — | slide "Warehousing"; "Repacking" (5.90); "दूसरे charges" (7.28) |

## s172
Continues: s171
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: recoverable; letter post differs: a fully prepaid letter returns without new basic postage.
In: cut. Framing: wide.
Sub-shots: `#charges` 0–1.7; `#letter` from 1.78: envelope-icon (scale 3) centre-left x 200–860, y 360–810 with a green tick-free chip "पूरा prepaid"; right text block x 980–1760: heading "Letter post · नियम अलग" (Hindi 48 red) and line "बिना नए basic postage के वापसी" (Hindi 44).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards on |
| 0.00 | — | — | highlight right card's header "वसूले जा सकते" |
| 1.78 | cut to `#letter` | — | envelope + heading on |
| 4.34 | — | — | pop chip "पूरा prepaid" on envelope |
| 6.00 | — | — | words line "बिना नए basic postage के वापसी"; underline "बिना" (6.62) |

## s173
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: the repacking charge: when the Post Office repacks to save the contents, charged once on the whole journey.
In: fade 0.4. Framing: wide.
Layout: key-term-stamp left x 120–880, y 220–580: "Repacking charge" / "दोबारा pack करने का charge". Right: parcel-icon (scale 2) x 1060–1460, y 300–640 with yellow tape strips (scene-drawn, two strips) and a caption "सामान बचाने के लिए, रास्ते में". Bottom: perforated red stamp chip centred y 760–940: "पूरे सफ़र में" (Hindi 40) + "सिर्फ 1 बार" (white 72).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | key-term stamp on |
| 1.48 | — | — | pop parcel; draw tape strips (4.60, dur 0.6) |
| 2.30 | — | — | fade caption |
| 7.36 | — | — | pop bottom stamp; count "1" at 9.10 |

## s174
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: advice of non-delivery tells the sender (or chosen person) the parcel wasn't delivered, so new instructions can be given; next to it, advice of delivery.
In: fade 0.4. Framing: wide.
Component: compare-cards — two white cards, red band left "Advice of non-delivery" / "अवितरण की सूचना", yellow band right "Advice of delivery" / "वितरण की सूचना"; no VS disc numbers; facts as single Hindi lines; drop the question line.
Layout: cards x 140–920 and x 1000–1780, y 200–820; right card stays grey until s175.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both card frames on, right one supporting grey |
| 0.22 | — | — | left band text pops |
| 2.76 | — | — | fade fact 1 "किसे: sender या चुना गया व्यक्ति" |
| 5.70 | — | — | fade fact 2 "parcel deliver नहीं हुआ" |
| 7.40 | — | — | fade fact 3 "ताकि नए निर्देश दे सके"; highlight "नए निर्देश" |

## s175
Continues: s174
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: advice of delivery is the opposite: it reports delivery done; then the question of what can be instructed.
In: cut. Framing: wide.
Layout: ad-card-cn07 (scale 0.5) on the right card with band lettered "CN 07"; bottom band y 860–980: question.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card full |
| 0.00 | — | — | right card colour ink; band text pops |
| 2.06 | — | — | fade fact "उल्टा: delivery हो जाने की खबर"; pop ad-card-cn07 (3.08) |
| 5.38 | — | — | slide band "Advice मिलने के बाद, निर्देश क्या?" (Hindi 44) |

## s176
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: the new instructions that can be given, in two groups.
In: fade 0.4. Framing: wide.
Layout: red heading y 220 "नए निर्देश" (52). Row 1 four white tiles x 140–1780 (each 390 wide), y 330–560: "वापसी", "Redirection", "किसी और को delivery", "Abandonment" (Inter/Hindi 44). Row 2 two sand tiles, y 640–870, centred: "Addressee को फिर सूचना", "पता सुधारना या पूरा करना".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on; pop tile "वापसी" |
| 1.00 | — | — | pop "Redirection" |
| 2.18 | — | — | pop "किसी और को delivery" |
| 4.18 | — | — | pop "Abandonment" |
| 5.38 | — | — | row 1 to supporting grey; pop "Addressee को फिर सूचना"; pop "पता सुधारना या पूरा करना" (7.92) |

## s177
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: for a COD parcel: deliver to someone else after collecting the COD amount; new instructions carry one charge.
In: fade 0.4. Framing: wide.
Layout: left white card x 160–1000, y 220–760: "COD parcel" (Inter 60 bold) with parcel-icon (scale 1.2) and a red tag "COD", line "COD रकम वसूलकर → किसी और को delivery" (Hindi 42). Right x 1080–1760: rupee-coin-icon (scale 1.5) and chip "नए निर्देश पर: एक charge" (Hindi 44). Bottom y 820–960 left clear for s178's route line.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | COD card + parcel on |
| 1.84 | — | — | words line "COD रकम वसूलकर" |
| 3.64 | — | — | words "→ किसी और को delivery" |
| 5.77 | — | — | pop coin; slide chip "नए निर्देश पर: एक charge" |

## s178
Continues: s177
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: instructions travel by the fastest available air or surface route, no extra transmission charge.
In: cut. Framing: wide.
Layout: bottom band y 800–980: airmail-plane-icon (scale 0.8) at left, envelope-icon "निर्देश" riding a dashed line, label "सबसे तेज़ air या surface रास्ता" and slate-struck chip "extra transmission charge".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s177 holds |
| 0.84 | — | — | draw dashed line; slide plane from left |
| 1.80 | — | — | fade label "सबसे तेज़ air या surface रास्ता" |
| 5.62 | — | — | pop chip "extra transmission charge"; strike it (6.48, slate) |

## s179
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: the question: many parcels at once, same office, same sender, same addressee.
In: fade 0.4. Framing: wide.
Layout: three white chips in a row x 160–1760, y 240–400: "एक ही office", "एक ही sender", "एक ही addressee" (Hindi 44). Below, three parcel-icons (scale 1.1) side by side at y 560–760, centred; question mark tag "कई parcels?" (Hindi 48 red) at y 860.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop chip "एक ही office" |
| 1.26 | — | — | pop chip "एक ही sender" |
| 2.52 | — | — | pop chip "एक ही addressee" |
| 3.90 | — | — | pop three parcels, stagger 0.12; fade "कई parcels?" |

## s180
Continues: s179
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: one advice-of-non-delivery charge; then every step must fit the destination's law and the written-request framework.
In: cut. Framing: wide.
Sub-shots: `#many` 0–3.3; `#check` from 3.38: white card x 200–1720, y 220–940, heading "हर कदम खरा उतरे" (Hindi 52 red); three tick rows (150 px): "Destination देश का कानून" · "लिखित request वाला ढाँचा" · "Surface रास्ते, उपलब्ध services".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#many` on |
| 0.24 | — | — | swap "कई parcels?" for "Advice of non-delivery: एक ही charge" with rupee coin (2.24) |
| 3.38 | cut to `#check` | — | card + heading on |
| 4.56 | — | — | slide row 1; draw tick (green) at 5.78 |
| 6.96 | — | — | slide row 2; tick at 8.82 |

## s181
Continues: s180
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: surface routes on available services; and don't guess this advice's fee from the advice-of-delivery fee.
In: cut. Framing: wide.
Layout: under the card a sand strip y 820–960 (inside the card's bottom): "इस advice की fee ≠ advice of delivery की fee से अंदाज़ा" (Hindi 40).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked |
| 0.00 | — | — | slide row 3; tick at 2.12 |
| 3.04 | — | — | slide sand strip |
| 7.36 | — | — | strike "अंदाज़ा" (slate) and pop slate cross at the strip's right |

## s182
Continues: no
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: Exam angle: parcel disposal instruction on the parcel and dispatch note; on the back, 1 instruction.
In: fade 0.5 (one-second breath). Framing: wide.
Layout: Exam-angle look (sand panel x 120–1800, y 190–980, yellow bar left, red caps "EXAM ANGLE · परीक्षा की नज़र"); five numbered lines on 150 px pitch from y 320, Hindi 42 with terms inline. Small dispatch-note-form (scale 0.35) at the panel's top-right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | panel + label on |
| 1.04 | — | — | slide line 1 "Disposal निर्देश: parcel पर + dispatch note पर" |
| 7.58 | — | — | slide line 2 "Dispatch note की पीठ पर: 1 निर्देश" |
| 9.46 | — | — | highlight "1 निर्देश" |

## s183
Continues: s182
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: points 3–5: USA also on the customs declaration; chosen period not longer than the destination's; non-delivery asks, delivery tells.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–2 on |
| 0.00 | — | — | slide line 3 "USA parcel: customs declaration पर भी" |
| 3.52 | — | — | slide line 4 "Sender की चुनी अवधि ≤ destination देश की अवधि" |
| 8.42 | — | — | slide line 5 "Advice of non-delivery: निर्देश माँगता है · advice of delivery: बताता है" |
| 10.10 | — | — | highlight "निर्देश माँगता" |

## s184
Continues: s183
Section label: PART 7 · PARCEL INSTRUCTIONS
Idea: the exam trap: a foreign parcel's return doesn't cancel warehousing or return charges.
In: cut. Framing: wide.
Sub-shots: `#exam` 0–1.3; `#trap` from 1.40: red banner x 120–1800, y 200–420, yellow triangle, "EXAM TRAP · परीक्षा का जाल", white line "Exam में यहीं confusion". Below a white card y 480–940: parcel-icon returning (arrow), and the line "Foreign parcel की वापसी ≠ charges रद्द" (Hindi 48); chips "Warehousing" · "वापसी के charges".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#exam` lines 1–5 on; highlight "बताता" in line 5 |
| 1.40 | cut to `#trap` | — | banner on; words trap line (1.76) |
| 3.80 | — | — | slide card with parcel + line |
| 6.44 | — | — | pop chips "Warehousing", "वापसी के charges" (7.14) |
| 9.16 | — | — | underline "रद्द नहीं" (yellow) |

## s185
Continues: no
Section label: RECAP · PART 7
Idea: recap envelope, four keywords ticking green as said.
In: fade 0.5 (after a one-second breath). Framing: wide.
Component: recap-card — four rows, flap title "Parcel instructions", seal "4".
Layout: recap-envelope-card x 260–1660, y 200–960. Rows: 1 "Sender's instruction" / "sender का निर्देश" · pill "अवधि नहीं बढ़ाता" · 2 "Dispatch note" / "प्रेषण पत्र" · pill "पीठ पर 1 · USA: customs declaration भी" · 3 "No instruction" / "कोई निर्देश नहीं" · pill "अपने आप वापसी, charges sender" · 4 "Advice of non-delivery" / "अवितरण की सूचना" · pill "निर्देश माँगता है".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card, flap "RECAP · दोहराव", seal on |
| 0.34 | — | — | rows 1–4 terms fade in (stagger 0.15), pills hidden |
| 5.70 | — | — | pop pill row 1 |
| 9.96 | — | — | draw green tick row 1 |

## s186
Continues: s185
Section label: RECAP · PART 7
Idea: row 2 ticks; row 3 begins.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked |
| 0.00 | — | — | pop pill row 2 |
| 4.84 | — | — | highlight "USA" in pill 2 |
| 7.16 | — | — | draw green tick row 2 |
| 7.38 | — | — | pop pill row 3 |

## s187
Continues: s186
Section label: RECAP · PART 7
Idea: row 3 ticks; row 4.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked, pill 3 on |
| 3.13 | — | — | draw green tick row 3 |
| 3.62 | — | — | pop pill row 4 |
| 7.20 | — | — | fade grey tag under pill 4 "advice of delivery: बताता है" |

## s188
Continues: s187
Section label: RECAP · PART 7
Idea: the last tick; the card holds to the cut.
In: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all rows on |
| 0.44 | — | — | draw green tick row 4; pulse seal (1.24) |
## s189
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: Part 8 opens: a redirected or returned insured parcel can carry an insurance charge; advice of delivery is a separate service.
Transition: wipe from right. Framing: wide, still; slow push 1.0→1.04 ends; s190 continues from it.
Component: chapter-title — kicker `PART 8 · भाग 8`, English title "Insurance fee and advice of delivery", Hindi "बीमा शुल्क और डिलीवरी की सूचना" in red with yellow underline, dots "Part 8 of 11 · भाग 8 / 11"; stamp icon = `wax-seal-box-icon`, value `08`.
Layout: title block x 140–1040, y 300–760; red stamp x 1180–1700, y 250–830. Under the title (y 820) two grey chips: "insurance charge" and "advice of delivery" (English, they are terms).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, title and stamp already on |
| 0.30 | push to 1.04 over 8 s | — | Hindi title `fade`; underline `draw` |
| 3.44 | — | — | stamp icon `draw` (insured box); chip 1 `pop` "Insurance charge" |
| 6.08 | — | — | chip 2 `pop` "Advice of delivery" |
| 7.76 | — | — | chip 2 `underline` on "अलग" (Hindi line under it: "अलग service") |

## s190
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: AD gives the sender sure news of delivery; then: fresh insurance fee on an insured international parcel after redirection.
Transition: fade 0.4. Framing: wide.
Photo: insured-parcel-wax-seals — paper cut-out, tilted -2°, x 1100–1700, y 240–760, caption "Insured packet with wax seals" + credit (fallback: `wax-seal-box-icon` scale 2 at same spot).
Layout: left half: sand panel x 120–980, y 200–420 with envelope-icon + green tick and "sender को पक्की खबर: delivery हो गई" (44 px). Below (y 480–900) a key-term-stamp: "Fresh insurance fee" / "नया बीमा शुल्क".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sand panel with envelope-icon on |
| 0.40 | — | — | Hindi line `words` |
| 2.50 | — | — | green tick `draw` over envelope |
| 4.46 | — | — | key-term-stamp `pop`; "Fresh insurance fee" `type` |
| 5.38 | — | — | Hindi beneath `fade` |
| 6.00 | — | — | photo `slide` from right |
| 8.02 | — | — | caption line "redirection के बाद" `fade` under photo |

## s191
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: the insured parcel's extra journey (redirection or return to India) creates a new insurance fee, recovered on delivery like postage due.
Transition: fade 0.4. Framing: wide, then push 1.0→1.06 on the right card at 7.82.
Layout: `foreign-route-strip` scale 0.8 at top (x 320–1600, y 170–506), globe-icon on post-left, post-office-icon on post-right; `wax-seal-box-icon` (insured parcel) placed at post-left. Below, a three-step strip y 600–960: "extra सफ़र" → "नई insurance fee" → "delivery पर वसूली, postage due की तरह" (third card yellow border; `t-stamp-mark` small at its right).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip, icons, box at post-left visible |
| 0.32 | — | — | route `draw` with return arrow (right→left→right) |
| 2.26 | — | — | `place` box at post-right (India) |
| 4.00 | — | — | card 1 `pop` "extra सफ़र" |
| 6.12 | — | — | card 2 `pop` "नई insurance fee" |
| 7.82 | push 1.06 on card 3 | — | card 3 `slide` up |
| 9.90 | — | — | `highlight` "postage due"; t-stamp-mark `stamp` |

## s192
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: each country-to-country redirection can create a new insurance fee for the onward insured journey; it is not the ₹6 address-change request fee.
Transition: fade 0.4. Framing: wide.
Component: compare-cards (adapted) — two white cards side by side, no VS disc. Left (red band): "Fresh insurance fee" / "नया बीमा शुल्क", fact "आगे के insured सफ़र की fee". Right (sand band): "₹6 request fee" / "पता बदलने की request fee", struck later.
Layout: cards x 140–900 and x 1020–1780, y 220–860. Takeaway band y 900–960: "दोनों अलग हैं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shell + "Fresh insurance fee" on |
| 1.92 | — | — | "हर redirection, देश से देश" line `words` |
| 3.28 | — | — | Hindi name `fade` |
| 5.76 | — | — | fact line `type` "आगे के insured सफ़र की fee" |
| 8.04 | — | — | right card `slide` from right with "₹6 request fee" |
| 10.70 | — | — | right card `strike` (slate) + slate cross `draw`; takeaway `fade` |

## s193
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: an insured air parcel returned by surface has a lower insurance limit on the way back; compensation for loss there is capped by that lower cover.
Transition: fade 0.4. Framing: wide.
Layout: route strip (`foreign-route-strip` scale 0.85, x 280–1640, y 170–530): airmail-plane-icon over mid-air (outward), a sea line arrow back right→left at mid-sea for the surface return; parcel-icon at post-right. Below: two bars x 300–1620, y 640–900 — "जाते समय cover" (full red bar) and "वापसी surface पर cover" (short slate bar, yellow outline). Line under: "compensation = कम cover तक".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip, plane, parcel at post-right on |
| 1.64 | — | — | surface return arrow `draw` along sea |
| 2.74 | — | — | "surface" label `pop` |
| 4.92 | — | — | bar 1 `grow` x (no numbers) |
| 7.00 | — | — | bar 2 `grow` x to 0.45 |
| 9.54 | — | — | bar 2 `highlight` outline |
| 11.72 | push 1.04 on bars | — | bottom line `words`; "कम cover" `underline` |

## s194
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: valuables sent uninsured; all eight listed valuables on screen, three spoken ones highlighted.
Transition: fade 0.4. Framing: wide, still (card holds into s195–s196).
Layout: heading y 200 "बिना insurance आए कीमती सामान · Valuables". White card x 140–1780, y 270–960, 2 columns × 4 rows of chips (English term bold 48 px, Hindi 36 px under): Precious metals / कीमती धातुएँ · Precious stones / कीमती पत्थर · Jewellery / आभूषण · Coins / सिक्के · Bank notes / बैंक नोट · Currency notes / करेंसी नोट · Bearer securities / धारक प्रतिभूतियाँ · Travellers' cheques / ट्रैवलर्स चेक.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 1.78 | — | — | card `fade` |
| 3.40 | — | — | 8 chips `pop` stagger 0.12 |
| 4.16 | — | — | small red badge "8" `stamp` top-right of card |
| 7.14 | — | — | Jewellery `highlight` |
| 8.04 | — | — | Coins `highlight` |
| 9.16 | — | — | Currency notes `highlight` |
| 10.90 | — | — | heading `color` to supporting grey |

## s195
Continues: s194
Section label: PART 8 · INSURANCE AND AD
Idea: an uninsured inward article declared or seen to contain valuables still goes to destination, but delivery only on payment of insurance fee.
Transition: cut. Framing: wide, still.
Layout: the valuables card stays; in s194 its chip grid is sized to end at y 700, leaving the card's lower strip y 740–940 for this band. Band: three steps "declaration या साफ़ दिखे" → "destination तक भेजा" → "delivery, insurance fee देने पर" (last with rupee-coin-icon).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | valuables card as s194 ends |
| 0.00 | — | — | band shell `fade` |
| 1.32 | — | — | step 1 `pop` |
| 4.38 | — | — | arrow `draw`; step 2 `pop` |
| 6.74 | — | — | arrow `draw`; step 3 `pop`; rupee-coin-icon `pop` |
| 7.38 | — | — | "insurance fee" `highlight` |

## s196
Continues: s195
Section label: PART 8 · INSURANCE AND AD
Idea: fee base = declared value or customs-assessed value, whichever is higher; if addressee refuses, the article returns to the origin country.
Transition: cut. Framing: wide.
Layout: chip grid dims to grey; the s195 band leaves and its strip holds a compare: two value pills "Declared value / घोषित मूल्य" and "Customs value / customs की आँकी value" (x 260–900 and 1020–1660, y 760–880), a ">" between, "जो ज़्यादा" yellow tag. Refusal line y 940: globe-icon small + "मना करे → origin देश को वापस".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s195 layout on |
| 0.20 | — | — | s195 steps band `out` (0.3) |
| 0.50 | — | — | grid chips `color` supporting |
| 1.26 | — | — | pill 1 `pop` |
| 2.84 | — | — | pill 2 `pop` |
| 4.88 | — | — | "जो ज़्यादा" tag `stamp`; higher pill `highlight` |
| 5.70 | — | — | refusal line `words`; globe-icon `pop` |
| 8.28 | — | — | return arrow `draw` |

## s197
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: advice of delivery, Form CN 07 — the sender asks at posting, for four kinds of article, to any country.
Transition: fade 0.4. Framing: wide.
Photo: ad-card-cn07-real — cut-out tilted 2°, x 140–800, y 260–700, caption "Advice of delivery card" + credit (fallback: `ad-card-cn07` scale 1.25 with band lettered "CN 07").
Layout: right white card x 900–1780, y 220–960: key term "Advice of delivery (CN 07)" / "डिलीवरी की सूचना"; under it "posting के समय माँगें · किसी भी देश के लिए"; then list of 4 rows (y 520–920): Registered letter-post item · International air parcel · Insured item · EMS item (English, Hindi under each).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo/card on |
| 0.22 | — | — | key term `type` |
| 2.26 | — | — | "(CN 07)" `stamp` (postmark style) |
| 4.64 | — | — | posting line `words` |
| 6.50 | — | — | red "4" badge `pop` |
| 9.92 | — | — | row 1 `slide` up "Registered letter-post item" |

## s198
Continues: s197
Section label: PART 8 · INSURANCE AND AD
Idea: rest of the four articles; AD fee over postage: Bhutan or Nepal ₹10, other foreign countries ₹20.
Transition: cut. Framing: wide, then camera `{on: '#fee', zoom 1.06}` at 4.98, held to cut (s199 starts fresh).
Layout: same as s197; fee table added under the photo x 140–800, y 740–960: two rows "Bhutan / Nepal — ₹10", "अन्य विदेशी देश — ₹20", source grey "Schedule IV, Table VIII".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s197 layout, row 1 on |
| 0.00 | — | — | row 2 `slide` "International air parcel" |
| 2.00 | — | — | row 3 `slide` "Insured item" |
| 3.56 | — | — | row 4 `slide` "EMS item" |
| 4.98 | zoom 1.06 on fee table | — | fee table `fade`; "postage के ऊपर" label |
| 7.62 | — | — | "₹10" `pop` |
| 10.08 | — | — | "₹20" `pop`; source `fade` |

## s199
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: the completed advice returns by the fastest way (electronic exchange too); if it doesn't arrive in time, inquiry is free; disposal inquiry for covered articles from a UPU member is free too.
Transition: fade 0.4. Framing: wide.
Layout: top row y 200–480: `ad-card-cn07` (scale 0.8) at x 200 with airmail-plane-icon and an arrow to post-office-icon at x 1500; tag "सबसे तेज़ तरीका · electronic exchange भी". Below, two green "free" cards x 140–900 and 1020–1780, y 560–900: "माँगा advice समय पर नहीं → inquiry free"; "UPU member देश, covered article का निपटान → inquiry free".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | AD card + post office on |
| 0.66 | — | — | arrow `draw`; plane `slide` along |
| 3.78 | — | — | tag `fade` |
| 5.72 | — | — | card 1 `pop` |
| 8.42 | — | — | green "FREE" pill `stamp` on card 1 |
| 9.26 | — | — | card 2 `pop` |
| 13.62 | — | — | green "FREE" pill `stamp` on card 2 |

## s200
Continues: s199
Section label: PART 8 · INSURANCE AND AD
Idea: even if AD wasn't taken; then: protecting an insured claim — object at the time of delivery if contents look short or damaged.
Transition: cut for the first beat, then sub-shot. Framing: wide.
Sub-shots: `#free` 0 (s199 layout), `#claim` 3.27.
Layout #claim: heading "Insured claim बचाना" y 210; left `parcel-damaged-icon` scale 1.3 at x 260–730, y 340–700; right white card x 860–1780, y 300–900 with step 1 "सामान कम या खराब लगे" and step 2 "delivery लेते समय ही आपत्ति दर्ज" (yellow).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #free: card 2 note "AD न लिया हो, तब भी" `fade` |
| 3.27 | wide | — | cut to #claim; heading on |
| 5.63 | — | — | parcel-damaged-icon `draw`; step 1 `pop` |
| 7.71 | — | — | step 2 `pop` |
| 9.13 | — | — | "आपत्ति" `highlight` |

## s201
Continues: s200
Section label: PART 8 · INSURANCE AND AD
Idea: or complain to the delivery administration at once and prove the damage was before delivery; a receipt signed without objection can hurt the claim.
Transition: cut. Framing: wide.
Layout: #claim card grows: step 3 "या तुरंत complaint, delivery administration से" and step 4 "साबित: नुकसान delivery से पहले" (y 560–800). Then at left under the icon a `receipt-slip` (scale 0.6, x 300–456, y 720–948) with a slate warning line beside it: "बिना आपत्ति sign = claim पर असर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s200 #claim as it ended |
| 0.24 | — | — | step 3 `pop` |
| 3.24 | — | — | step 4 `pop` |
| 4.98 | — | — | "पहले" `underline` |
| 6.66 | — | — | receipt-slip `slide` up |
| 7.52 | — | — | sign squiggle `write` on slip |
| 9.10 | — | — | warning line `fade` (slate); slate `!` circle `draw` |

## s202
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: compensation = the lowest of three: actual value, insured value, amount of loss/damage; lost profit and other indirect loss excluded.
Transition: fade 0.4. Framing: wide.
Layout: heading y 210 "Compensation: तीनों में जो सबसे कम". Three white cards x 140–660, 700–1220, 1260–1780, y 290–640: "Actual value / असली मूल्य", "Insured value / बीमित मूल्य", "Loss or damage amount / नुकसान की रकम". Below y 720–900 a slate panel: "Lost profit, indirect loss" struck → "बाहर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 1.88 | — | — | "सबसे कम" `highlight` |
| 3.22 | — | — | card 1 `pop` |
| 4.52 | — | — | card 2 `pop` |
| 6.26 | — | — | card 3 `pop` |
| 7.54 | — | — | green down-arrow "min" `draw` under the three |
| 8.22 | — | — | slate panel `fade` "Lost profit, indirect loss" |
| 10.94 | — | — | `strike` it; "बाहर" `pop` (slate) |

## s203
Continues: no
Section label: PART 8 · INSURANCE AND AD
Idea: compensation on an insured item from a foreign administration is paid to the addressee only if an objection was recorded at delivery and there is proof…
Transition: fade 0.4. Framing: wide.
Layout: left: globe-icon → post-office-icon → small addressee card ("Addressee / पाने वाला") along y 300, x 200–1000. Right: white checklist card x 1040–1780, y 260–920 titled "addressee को तभी, जब:"; condition 1 "delivery पर आपत्ति दर्ज"; condition 2 (s204) "sender ने हक addressee के नाम छोड़ा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | globe → post office icons on |
| 0.64 | — | — | arrow `draw` globe→PO |
| 1.94 | — | — | `wax-seal-box-icon` small `pop` on arrow |
| 5.26 | — | — | addressee card `pop`; arrow `draw` |
| 6.32 | — | — | checklist card `fade`, title `words` |
| 8.70 | — | — | condition 1 `pop`; green tick `draw` |
| 10.36 | — | — | condition 2 row shell `fade` (empty line) |

## s204
Continues: s203
Section label: PART 8 · INSURANCE AND AD
Idea: …that the sender gave up the right to compensation in the addressee's favour. Then Exam angle: fresh insurance fee is collected on delivery like postage due.
Transition: cut, then sub-shot. Framing: wide.
Sub-shots: `#check` 0 (s203 layout), `#exam` 5.16.
Layout #exam: the fixed Exam-angle sand panel x 140–1780, y 220–940, label "Exam angle · परीक्षा की नज़र"; numbered line 1 "Fresh insurance fee: delivery पर, postage due की तरह" with t-stamp-mark small at right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #check: condition 2 text `type` |
| 2.12 | — | — | "हक" `highlight`; green tick `draw` |
| 5.16 | wide | — | cut to #exam; panel + label on |
| 6.22 | — | — | line 1 `words` |
| 8.94 | — | — | "postage due" `highlight`; t-stamp-mark `stamp` |

## s205
Continues: s204
Section label: PART 8 · INSURANCE AND AD
Idea: exam points 2 and 3: valuables without insurance — fee on the higher of declared and customs value; CN 07 AD fee…
Transition: cut. Framing: wide.
Layout: Exam panel; line 2 y 440 "बिना insurance valuables: declared / customs value में जो ज़्यादा, उस पर fee"; line 3 y 620 "CN 07 advice of delivery की fee:" with fee pills following in s206.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | panel with line 1 on |
| 0.00 | — | — | line 1 `color` supporting |
| 0.46 | — | — | line 2 `words` |
| 4.58 | — | — | "जो ज़्यादा" `highlight` |
| 6.40 | — | — | line 3 `words` |
| 6.84 | — | — | "CN 07" `underline` |

## s206
Continues: s205
Section label: PART 8 · INSURANCE AND AD
Idea: AD fee ₹10 Bhutan and Nepal, ₹20 others; listed disposal inquiries free; then the exam trap begins.
Transition: cut, then sub-shot. Framing: wide.
Sub-shots: `#exam` 0, `#trap` 7.52.
Layout #trap: Component: exam-trap — banner "Insured article पर भी AD अपने आप free नहीं" / Hindi; two cards: left "Disposal inquiry — FREE" (green stamp), right "Advice of delivery (CN 07) — ₹10 / ₹20" (yellow border, the trap). Cards y 420–860.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #exam lines 1–3 on |
| 1.20 | — | — | pill "Bhutan / Nepal ₹10" `pop` |
| 3.06 | — | — | pill "अन्य ₹20" `pop` |
| 3.88 | — | — | line 4 "बताई गई निपटान inquiries: free" `words` (green "free") |
| 7.52 | wide | — | cut to #trap; banner on |
| 10.04 | — | — | left card `slide` up (Insured article) |
| 11.10 | — | — | right card `slide` up |

## s207
Continues: s206
Section label: PART 8 · INSURANCE AND AD
Idea: advice of delivery is not automatically free, even on an insured article.
Transition: cut. Framing: push 1.0→1.06 on the right trap card.
Layout: #trap as s206.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap layout on |
| 0.30 | push `{on:'#ad-card', zoom 1.06}` | — | right card `pulse` |
| 2.64 | — | — | "free नहीं" bottom bar `fade`; "नहीं" `underline` (yellow) |
| 3.00 | — | — | fee "₹10 / ₹20" `highlight` |

## s208
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: Part 9 opens: inquiry vs complaint — an inquiry asks where the article is or what happened; a complaint reports a service failure…
Transition: wipe from right. Framing: wide.
Component: compare-cards (adapted, no VS disc question) — left red band "Inquiry / पूछताछ" with icon `magnifier` drawn simply over envelope-icon; right yellow band "Complaint / शिकायत" with complaint-form-sheet scale 0.45. Small kicker top y 190 "PART 9 · भाग 9".
Layout: cards x 140–900, 1020–1780, y 240–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker + left card band "Inquiry" on |
| 0.30 | — | — | Hindi "पूछताछ" `fade` |
| 0.98 | — | — | fact `words` "article कहाँ है, या उसका क्या हुआ?" |
| 4.74 | — | — | "जानकारी" `highlight` |
| 6.60 | — | — | right card `slide` from right; "Complaint" + Hindi |
| 7.42 | — | — | fact line 1 `words` "service की कमी" |

## s209
Continues: s208
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: complaint covers loss, damage, theft or other grievance; for compensation, a timely complaint and proof of booking are both needed.
Transition: cut. Framing: wide.
Layout: same cards; right card's list grows: "loss · damage · चोरी · और शिकायत" (chips). Bottom band y 860–960 across both: "Compensation = समय पर complaint + booking का सबूत" with receipt-slip small at left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chip "loss" `pop` |
| 0.90 | — | — | chip "damage" `pop` |
| 1.76 | — | — | chip "चोरी" `pop` |
| 2.40 | — | — | chip "और शिकायत" `pop` |
| 4.64 | — | — | bottom band `fade` "Compensation =" |
| 6.46 | — | — | "समय पर complaint" `pop` |
| 8.20 | — | — | "+ booking का सबूत" `pop`; receipt-slip `pop` |

## s210
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: both needed; sender or addressee may complain; then three time limits on screen (table appears with its heads).
Transition: fade 0.4. Framing: wide; table holds through s213.
Layout: top strip y 200–330: envelope-icon "Sender / भेजने वाला" + "Addressee / पाने वाला", both with green tick. `rule-table-card` x 140–1780, y 380–960 (3 body rows), heads: "Complaint · शिकायत" | "अवधि" | "कब से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried band line "दोनों ज़रूरी" in strip on |
| 1.77 | — | — | strip swaps: `out` band; sender chip `pop` |
| 2.77 | — | — | sender tick `draw` |
| 4.81 | — | — | addressee chip `pop`; tick `draw` |
| 6.09 | — | — | table card `fade` with red header |
| 6.43 | — | — | heads `words` |
| 7.33 | — | — | red "3" badge `pop` |

## s211
Continues: s210
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: rows 1 and 2: damage, partial loss or theft — 24 hours — from receipt; parcel, registered or insured — 6 months — from posting day.
Transition: cut. Framing: wide.
Layout: rows y 500, 610, 720 (108 px). Source strip "Regulation 79".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table heads on |
| 0.00 | — | — | row 1 label `type` "Damage, partial loss, theft" |
| 2.52 | — | — | "item मिलने से" `fade` |
| 3.44 | — | — | "24 घंटे" `pop` |
| 4.72 | — | — | row 2 label "Parcel, registered, insured" `type` |
| 7.94 | — | — | "posting के दिन से" `fade` |
| 9.06 | — | — | "6 महीने" `pop` |
| 9.34 | — | — | row 1 band `color` back; row 2 `highlight` |

## s212
Continues: s211
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: row 3: EMS — 4 months — from posting date; a late claim is out; the 24 hours count from receipt, not posting.
Transition: cut. Framing: wide, then `{on:'#row-1', zoom 1.08}` at 7.04, returns to 1.0 at 11.9 before the cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 on |
| 0.00 | — | — | row 3 "EMS item" `type` |
| 2.98 | — | — | "4 महीने" `pop`; "posting की तारीख से" `fade` |
| 4.30 | — | — | slate note under table "अवधि के बाद claim → बाहर" `fade` |
| 6.24 | — | — | slate cross `draw` beside note |
| 7.04 | zoom on row 1 | — | row 1 `highlight` |
| 9.02 | — | — | row 1 "item मिलने से" `underline` |
| 11.40 | return 1.0 | — | — |

## s213
Continues: s212
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: inquiries also need to be in time to keep the compensation right: ITPS, registered items and parcels — 6 months from posting.
Transition: cut. Framing: wide.
Layout: complaint table stays (rows end y 774); the slate note leaves and a sand strip y 830–960 takes its place: "Inquiry · पूछताछ:" with chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table on (complaint rows) |
| 0.20 | — | — | slate note `out` |
| 0.58 | — | — | sand strip `fade` "Inquiry भी समय पर" |
| 2.02 | — | — | "compensation का हक बचाने को" `words` |
| 4.48 | — | — | chip "ITPS" `pop` |
| 5.58 | — | — | chip "Registered" `pop` |
| 7.14 | — | — | chip "Parcels" `pop` |
| 9.16 | — | — | "6 महीने" `pop` (yellow) |

## s214
Continues: s213
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: inquiry for EMS 4 months; foreign money order is a separate service — its complaint within 1 year of issue.
Transition: cut. Framing: wide.
Layout: sand strip gains "EMS 4 महीने" chip. Then the complaint table leaves and a new card takes its place, x 140–1780, y 300–780: "Foreign money order / विदेशी मनी ऑर्डर" + rupee-coin-icon + "complaint: issue से 1 साल के अंदर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table + strip on |
| 0.88 | — | — | chip "EMS 4 महीने" `pop` |
| 2.20 | — | — | table `out` (strip stays) |
| 2.44 | — | — | MO card `fade`; term `type` |
| 3.44 | — | — | "अलग service" tag `stamp` |
| 5.02 | — | — | line `words`; "1 साल" `highlight` |

## s215
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: don't apply article periods to MOs; then complaint and claim rules in short; five ways to complain on screen.
Transition: fade 0.4. Framing: wide.
Sub-shots: `#mo` 0 (MO card with slate note), `#ways` 4.45.
Layout #mo: MO card + slate line "articles वाली अवधियाँ यहाँ नहीं". #ways: heading y 210 "Complaint और claim, छोटे में"; `complaint-channel-icons` scale 1.05 x 172–1748, y 330–582; labels under each (English 44 px, Hindi 36 px): Complaints book / शिकायत पुस्तिका · Web portal / वेब पोर्टल · Social media / सोशल मीडिया · Toll-free numbers / टोल-फ्री नंबर · Written complaint / लिखित शिकायत. A rule card (s216–s218) below y 740–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #mo card on; slate line `fade` |
| 3.02 | — | — | `underline` "मत लगाइए" |
| 4.45 | wide | — | cut to #ways; heading on |
| 8.36 | — | — | five icons `draw` stagger 0.2; labels `fade` stagger 0.2 |
| 10.93 | — | — | Web portal `highlight` |

## s216
Continues: s215
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: toll-free numbers and written complaint highlighted; DG may fix the officers for compensation complaints; disposal needs reasons and a fair hearing.
Transition: cut. Framing: wide.
Layout: below the icons, white card x 140–1780, y 720–960: two lines "Compensation complaints के officers: Director General तय करें" and "निपटान: कारण + सुनवाई का उचित मौका".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | icons + labels on, Web portal highlighted |
| 0.00 | — | — | Toll-free `highlight` |
| 1.00 | — | — | Written complaint `highlight` |
| 2.16 | — | — | card `fade`; line 1 `words` |
| 4.76 | — | — | "Director General" `underline` |
| 6.89 | — | — | line 2 `words` |

## s217
Continues: s216
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: claim card: valid booking proof + prescribed requisition; settled within 30 days of receiving the complaint or claim application.
Transition: cut. Framing: wide; icons row `color` supporting at 0.5.
Layout: icon row stays (dimmed); bottom card cleared and a claim card occupies y 640–960? Bottom card `out` at 0.5; claim card x 140–1780, y 660–960: left icon-claim-cheque; rows "Claim: booking का valid सबूत + prescribed requisition", "Settlement: 30 दिन में" with calendar-icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s216 end layout |
| 0.50 | — | — | icons `color` supporting; s216 card `out` |
| 0.99 | — | — | claim card `fade`; icon-claim-cheque `draw` |
| 1.86 | — | — | row 1 `words` |
| 5.97 | — | — | row 2 `words`; calendar-icon `pop` |
| 9.39 | — | — | "30 दिन" `highlight` |

## s218
Continues: s217
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: delay → reasons in writing, then administrative instructions; a good complaint gives full details (card follows in s219).
Transition: cut, sub-shot at 6.41. Framing: wide.
Sub-shots: `#claim` 0, `#good` 6.41.
Layout #good: `complaint-form-sheet` scale 1.4 at x 140–644, y 260–932 with five fields; right list x 760–1780, y 240–960 heading "अच्छी complaint में" and six rows: Article / वस्तु · Sender और addressee · Booking office · Booking date, posting time (अगर पता हो) · Tracking या receipt details · असली परेशानी, साफ़-साफ़.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | claim card row 3 `words` "देर हो: कारण लिखित में" |
| 3.05 | — | — | "→ administrative instructions" `fade` |
| 6.41 | wide | — | cut to #good; form + heading on |
| 8.03 | — | — | rows 1–2 `pop` stagger 0.4 |
| 8.79 | — | — | rows 3–5 `pop` stagger 0.3 |
| 9.75 | — | — | row 6 `pop`; `highlight` "असली परेशानी" |

## s219
Continues: s218
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: the full list holds to be read; for a delay complaint the wrapper shows dates and handling; MO inquiry needs the original postal receipt.
Transition: cut. Framing: wide.
Layout: the six-row list stays to be read; at 1.36 the form leaves and a two-item note column takes its place x 140–660, y 300–900: envelope-icon with postmark dots "Wrapper = तारीखें + handling का सबूत"; receipt-slip "MO inquiry: original postal receipt".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | six-row list holds |
| 1.36 | — | — | form `out` |
| 1.60 | — | — | envelope-icon `pop`; note 1 `words` |
| 4.64 | — | — | "तारीखों" `highlight` |
| 7.20 | — | — | receipt-slip `pop`; note 2 `words` |
| 9.96 | — | — | "original" `underline` |

## s220
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: a postal order buyer shows the counterfoil; then inquiry fee — the UPU Convention's general principle…
Transition: fade 0.4. Framing: wide.
Sub-shots: `#ipo` 0, `#fee` 4.15.
Layout #ipo: `ipo-card` scale 1.6 centred x 384–1536, y 260–836, counterfoil strip highlighted, label "Postal order: counterfoil दिखाएँ". #fee: doc-quote-card x 160–1760, y 260–820, source "UPU Convention · general principle"; heading "Inquiry fee"; principle text follows in s221.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ipo card on |
| 0.74 | — | — | label `words` |
| 2.04 | — | — | counterfoil `highlight`; arrow `draw` to it |
| 4.15 | wide | — | cut to #fee; card on |
| 4.37 | — | — | heading "Inquiry fee · पूछताछ शुल्क" `type` |
| 5.97 | — | — | source line `fade`; postmark "UPU" `stamp` |

## s221
Continues: s220
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: principle: inquiries free; but if the customer wants it sent by EMS, that extra cost is, in principle, the customer's.
Transition: cut. Framing: wide.
Layout: in the card: line 1 big green "Inquiries: free" (y 440); line 2 Hindi "EMS से भिजवाएँ → extra खर्च customer का" (y 600) with rupee-coin-icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with heading on |
| 0.00 | — | — | "Inquiries" `type` |
| 0.66 | — | — | "free" green pill `stamp` |
| 1.74 | — | — | line 2 `words` |
| 3.64 | — | — | "EMS" `underline` |
| 6.44 | — | — | rupee-coin-icon `pop`; "customer का" `highlight` |

## s222
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: the form pair: CN 08 = general international inquiry form; CN 07 = advice of delivery form.
Transition: fade 0.4. Framing: wide.
Layout: two document cards side by side x 180–900, 1020–1740, y 260–900. Left: `complaint-form-sheet` scale 1.1 with header lettered "CN 08", label below "Inquiry / पूछताछ". Right: `ad-card-cn07` scale 1.2 with band "CN 07", label "Advice of delivery / डिलीवरी की सूचना".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left sheet on, no lettering yet |
| 0.30 | — | — | "Inquiry" label `fade` |
| 2.74 | — | — | "CN 08" `stamp` on header |
| 4.92 | — | — | right card `slide` from right; label `fade` |
| 6.78 | — | — | "CN 07" `stamp` on band |

## s223
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: money order inquiry fee: on an outward MO sent without advice of payment, the inquiry fee equals the advice-of-payment fee.
Transition: fade 0.4. Framing: wide.
Layout: heading y 210 "Money order की inquiry fee". Equation row y 460–700: card A "Outward MO, advice of payment के बिना" → card B "Inquiry fee" "=" card C "Advice of payment की fee" (yellow border). No amounts (none in script).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on; rupee-coin-icon beside |
| 1.84 | — | — | card A `pop` |
| 3.38 | — | — | "के बिना" `underline` |
| 5.48 | — | — | arrow `draw`; card B `pop` |
| 6.70 | — | — | "=" `pop`; card C `pop` |
| 8.68 | — | — | "बराबर" tag `stamp` under "=" |

## s224
Continues: s223
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: several identical MOs, same time, place, remitter and payee → only one inquiry fee.
Transition: cut. Framing: wide.
Layout: equation row moves up (`move` [0,-120]) ; below y 640–960 four condition chips (एक समय · एक जगह · एक remitter · एक payee) on the left, a stack of 3 MO slips (white cards with rupee line) in the middle, and a green pill "inquiry fee: सिर्फ 1" at right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | equation row on; `move` by [0, -120] |
| 0.00 | — | — | chip "एक समय" `pop` |
| 0.94 | — | — | chip "एक जगह" `pop` |
| 2.20 | — | — | chip "एक remitter" `pop` |
| 3.36 | — | — | chip "एक payee" `pop` |
| 4.84 | — | — | slips `pop` stagger 0.15 |
| 7.92 | — | — | green pill `stamp` "सिर्फ 1" |

## s225
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: records: receipt/dispatch records of foreign articles kept 18 months; customs-assessment records… (card holds through s228).
Transition: fade 0.4. Framing: wide.
Layout: heading y 210 "Records कितने समय रखे जाते हैं". Card x 140–1780, y 280–960, rows on 130 px pitch with calendar-icon at left and a red "18 महीने" stamp chip at right: row 1 "Foreign articles पाने/भेजने के records"; row 2 "Customs assessment records" (s226); row 3 "Foreign account settlement" (s226); row 4 "Recall / पता बदलने की application" (s228).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + card + calendar-icon on |
| 1.20 | — | — | row 1 `words` |
| 4.24 | — | — | row 1 chip "18 महीने" `stamp` |
| 6.54 | — | — | row 2 label `words` |

## s226
Continues: s225
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: customs records: 18 months after final disposal of assessed or detained items; account-settlement records counted from the settlement date.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 on |
| 0.00 | — | — | row 2 sub-line "assessed / रोके गए items के अंतिम निपटान के बाद" `fade` |
| 3.68 | — | — | row 2 chip "18 महीने" `stamp` |
| 5.22 | — | — | row 3 label `words` |
| 7.92 | — | — | row 3 chip "settlement की तारीख से" `pop` |
| 8.68 | — | — | "तारीख से" `highlight` |

## s227
Continues: s226
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: if an inquiry or dispute is pending, records stay until it is settled, even past the period; recall/address-change applications too…
Transition: cut. Framing: wide.
Layout: a yellow-edged note band y 680–760 between row 3 and row 4: "inquiry / विवाद बाकी → settlement तक"; row 4 at y 820–920.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 on |
| 0.48 | — | — | note band `fade`; text `words` |
| 3.64 | — | — | "settlement तक" `highlight` |
| 5.52 | — | — | "चाहे अवधि निकल जाए" `fade` (grey) |
| 7.12 | — | — | row 4 label `words` |

## s228
Continues: s227
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: recall applications kept 18 months; complaint deadlines and record periods serve different purposes.
Transition: cut. Framing: wide.
Sub-shots: `#records` 0, `#purpose` 2.44.
Layout #purpose: two cards "Complaint की अंतिम तारीख" | "Records रखने की अवधि", "≠" between, line "मकसद अलग".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows on; row 4 chip "18 महीने" `stamp` |
| 2.44 | wide | — | cut to #purpose; left card on |
| 4.46 | — | — | right card `pop` |
| 6.68 | — | — | "≠" `pop` |
| 7.68 | — | — | "मकसद अलग" `words`; `underline` |

## s229
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: Exam angle: complaint periods — damage/partial loss/theft 24 hours from receipt; parcels, registered and insured items 6 months from posting.
Transition: fade 0.4 (one-second breath held by the panel's slow fade). Framing: wide.
Layout: Exam-angle sand panel x 140–1780, y 220–960; numbered lines y 380, 520, 660, 800 (four lines over s229–s230).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | panel + label "Exam angle · परीक्षा की नज़र" on |
| 1.06 | — | — | line 1 `words` "Damage, आंशिक loss, चोरी: item मिलने से" |
| 5.34 | — | — | "24 घंटे" yellow pill `pop` |
| 6.70 | — | — | line 2 `words` "Parcels, registered, insured: posting से" |
| 10.64 | — | — | "6 महीने" pill `pop` |

## s230
Continues: s229
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: EMS 4 months; sender and addressee both may complain; claim needs valid booking proof; settlement in 30 days.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–2 on |
| 0.00 | — | — | line 3 `words` "EMS: posting से" |
| 1.59 | — | — | "4 महीने" pill `pop` |
| 2.82 | — | — | lines 1–3 `color` supporting; line 4 `words` "Sender और addressee, दोनों" |
| 6.13 | — | — | line 5 (y 900) `words` "Claim: booking का valid सबूत" |
| 9.30 | — | — | "settlement 30 दिन" pill `pop` |

## s231
Continues: no
Section label: PART 9 · INQUIRIES AND COMPLAINTS
Idea: the exam confusion: CN 08 is the inquiry form; CN 07 is advice of delivery.
Transition: fade 0.4. Framing: wide.
Component: exam-trap — banner "CN 08 और CN 07 में confusion" (Hindi line under in pale yellow: "परीक्षा का जाल"); left card "Inquiry / पूछताछ" stamp "08"; right card "Advice of delivery / डिलीवरी की सूचना" stamp "07"; remember bar "08 = inquiry · 07 = advice of delivery".
Layout: banner y 200–380; cards x 140–900, 1020–1780, y 420–820; bar y 860–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner on |
| 2.51 | — | — | left card `slide` up; "08" `stamp` |
| 4.41 | — | — | "Inquiry" `highlight` |
| 5.97 | — | — | right card `slide` up; "07" `stamp` |
| 7.64 | — | — | "Advice of delivery" `highlight` |
| 9.14 | — | — | remember bar `fade` |

## s232
Continues: no
Section label: RECAP · PARTS 8 AND 9
Idea: recap of Parts 8 and 9: four keywords tick green as said.
Transition: fade 0.5. Framing: wide, still.
Component: recap-card on `recap-envelope-card` (x 260–1660, y 220–980), title "Insurance, AD, complaints", seal "4". Rows: 1 "Fresh insurance fee / नया बीमा शुल्क" pill "delivery पर, postage due की तरह"; 2 "CN 07 advice of delivery" pill "₹10 Bhutan-Nepal · ₹20 बाकी"; 3 "Damage complaint / नुकसान की शिकायत" pill "item मिलने से 24 घंटे"; 4 "CN 08" pill "inquiry का form".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card with flap title on |
| 0.89 | — | — | "RECAP · दोहराव" `fade`; seal `stamp` |
| 5.51 | — | — | row 1 term `slide` up |
| 6.93 | — | — | row 1 pill `pop` |
| 9.17 | — | — | row 1 green tick `draw` |

## s233
Continues: s232
Section label: RECAP · PARTS 8 AND 9
Idea: rows 2 and 3 tick: CN 07 fees; damage complaint within 24 hours of receipt.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked |
| 0.00 | — | — | row 2 term `slide` up |
| 2.78 | — | — | row 2 pill `pop` |
| 5.44 | — | — | row 2 tick `draw` |
| 6.64 | — | — | row 3 term `slide` up |
| 7.61 | — | — | row 3 pill `pop` |
| 9.82 | — | — | row 3 tick `draw` |

## s234
Continues: s233
Section label: RECAP · PARTS 8 AND 9
Idea: row 4 ticks: CN 08 is the inquiry form; the full card holds to the cut.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked |
| 0.00 | — | — | row 4 term "CN 08" `slide` up |
| 1.55 | — | — | row 4 pill "inquiry का form" `pop` |
| 2.53 | — | — | row 4 tick `draw` |
## s235
Continues: no
Section label: PART 10 · COMPENSATION
Idea: chapter opener for Part 10, then three look-alike situations side by side.
Transition in: wipe (from right, 0.5 s). Framing: wide, still.
Component: chapter-title — PART 10 · भाग 10, title "Compensation and force majeure", Hindi "मुआवज़ा और अप्रत्याशित परिस्थिति", progress "Part 10 of 11"; stamp icon = `scales-icon`, value "10". Shrink it to a top strip (y 160–330) so three cards fit below.
Layout: title strip top (x 120–1800, y 160–330); three white cards 500×480 at x 150 / 710 / 1270, y 420: card 1 `parcel-icon` + red cross-route line + "Delivery असफल"; card 2 an empty tracking list (three grey rows, blank) + "Tracking में event नहीं"; card 3 `rupee-coin-icon` + `scales-icon` + "compensation वाला loss".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title strip already on; stamp `scales-icon` draws (0.8) |
| 1.12 | — | — | small grey line "एक जैसे लगते हैं" fades under title |
| 3.18 | — | — | card 1 pops; text words |
| 4.92 | — | — | card 2 pops |
| 7.52 | — | — | card 3 pops; highlight "compensation" (8.6) |

## s236
Continues: s235
Section label: PART 10 · COMPENSATION
Idea: only card 3 gets the rule: international compensation only on accountable international items, with conditions; then the causes of non-delivery.
Transition in: cut. Framing: wide → slow push 6% toward card 3, held to the cut (s237 starts fresh at wide).
Layout: cards 1–2 dim to supporting grey; under card 3 a red pill "Accountable international items" (Hindi beneath "जवाबदेह अंतरराष्ट्रीय डाक") at (1520, 960). Left half below cards 1–2 (x 150–1210, y 920–1000) cause chips appear one by one: "वजह · पता · बर्ताव".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards from s235 |
| 0.22 | push 1.06 on card 3 (3 s) | — | cards 1–2 color to #6f6a63 (opacity dim) |
| 1.62 | — | — | pill pops under card 3; underline "सिर्फ" in a grey line above it |
| 4.68 | — | — | "तय शर्तों के साथ" fades under pill |
| 8.32 | — | — | chip "वजह" pops |
| 8.98 | — | — | chip "पता" pops |
| 10.36 | — | — | chip "लेने वाले का बर्ताव" pops |

## s237
Continues: no
Section label: PART 10 · COMPENSATION
Idea: the causes list finishes (customs law, events beyond control), then the legal basis: Post Office Act 2023, Section 10.
Transition in: fade 0.4. Framing: wide.
Component: rule-card — label SECTION · धारा, number 10, act "Post Office Act 2023 / डाकघर अधिनियम 2023"; right card filled in s238. Drop chips.
Layout: top strip (y 160–300): five cause chips in a row (वजह, पता, बर्ताव, customs कानून, डाक के काबू से बाहर की घटना). Below (y 340–980): rule-card, stamp badge left x 140–600, document card right x 660–1780 (empty heading for now).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | first three chips on (carried idea) |
| 0.00 | — | — | chip "customs कानून" pops |
| 1.78 | — | — | chip "डाक के काबू से बाहर की घटना" pops, highlight soft |
| 5.49 | — | — | grey kicker "कानूनी आधार" types above the rule card |
| 6.67 | — | — | stamp badge slides up; "Post Office Act 2023" types |
| 9.55 | — | — | "10" stamps in (big white) |

## s238
Continues: s237
Section label: PART 10 · COMPENSATION
Idea: Section 10's gist on the document card; then Rule 19 of Post Office Rules 2024 below.
Transition in: cut. Framing: wide.
Photo: none. Text is a gist (not quoted): Hindi line "Liability सिर्फ उतनी, जितनी services के लिए तय है" labelled "सार (gist)".
Layout: document card right: red heading "Section 10 · liability"; gist line 40 px at y 520; source grey "Post Office Act 2023, Section 10". Second white strip under it (x 660–1780, y 760–960): red "Post Office Rules 2024 · Rule 19" + Hindi "compensation, Regulations के हिसाब से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card from s237 |
| 0.00 | — | — | heading types |
| 1.06 | — | — | gist line words; highlight "सिर्फ उतनी" at 1.92 |
| 5.86 | — | — | Rule 19 strip slides up; title types |
| 9.90 | — | — | "compensation" line fades in |

## s239
Continues: no
Section label: PART 10 · COMPENSATION
Idea: compensation never more than the loss or damage; and three cases of none at all.
Transition in: fade 0.4. Framing: wide.
Layout: top band (x 140–1780, y 170–330) sand panel: "Compensation ≤ loss या damage" big, with `scales-icon` at right. Below, three white cards 520×520 at x 140 / 700 / 1260, y 420, each with a slate cross circle top-right: 1 "Prohibited items" / "प्रतिबंधित वस्तुएँ" with a crossed box icon; 2 "sender की गलती या लापरवाही" with `parcel-damaged-icon`; 3 "Force majeure" / "अप्रत्याशित परिस्थिति" (empty for now, filled s240).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top band on with "Regulations के हिसाब से" line |
| 1.84 | — | — | "Compensation ≤ loss या damage" words; underline "ज़्यादा नहीं" 4.82 |
| 6.10 | — | — | small red counter "3" pops beside "बिल्कुल नहीं" |
| 7.92 | — | — | card 1 pops |
| 9.46 | — | — | card 2 pops |

## s240
Continues: s239
Section label: PART 10 · COMPENSATION
Idea: card 3: Force majeure as a key term, its meaning.
Transition in: cut. Framing: wide → push 1.12 on card 3 over 2 s, holds (s241 returns to wide on its new layout).
Layout: card 3 gets `key-term-stamp` scaled 0.6 at its top: "Force majeure" (Inter bold 64) with "अप्रत्याशित परिस्थिति" beneath (40). Meaning below in Hindi, two lines: "काबू से बाहर हालात," / "जो service रोकें या बिगाड़ें".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards 1–2 on; card 3 pops |
| 0.48 | — | — | "Force majeure" tracking in |
| 1.00 | — | — | Hindi translation fades (0.5 s after) |
| 2.01 | push 1.12 on card 3 | — | — |
| 4.03 | — | — | meaning line 1 words |
| 7.29 | — | — | line 2 words; highlight "रोकें या बिगाड़ें" 8.15 |

## s241
Continues: no
Section label: PART 10 · COMPENSATION
Idea: the seven force-majeure examples (screen notes), three spoken ones highlighted; then the rule: delay by force majeure → no compensation.
Transition in: fade 0.3. Framing: wide.
Layout: white card x 140–1780, y 170–800, red heading "Force majeure · examples". Seven chips in two rows (4 + 3), 360×110, Hindi 40 px with tiny ink icons: बहुत खराब मौसम (cloud), आतंकवाद, तोड़फोड़, तूफ़ान, जहाज़ डूबना, भूकंप (cracked ground), युद्ध. Bottom band (y 840–980): sand "Force majeure से देर → compensation नहीं", slate cross.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading on; all seven chips pop staggered 0.08 |
| 1.94 | — | — | highlight chip "बहुत खराब मौसम" |
| 3.46 | — | — | highlight "भूकंप" |
| 4.46 | — | — | highlight "युद्ध" |
| 4.98 | — | — | bottom band reveals from left |
| 7.84 | — | — | slate cross draws by "compensation नहीं" |

## s242
Continues: s241
Section label: PART 10 · COMPENSATION
Idea: undelivered due to events beyond control → international claim excluded too; and the destination country decides whether it was beyond control.
Transition in: cut. Framing: wide.
Layout: bottom band of s241 gains a second line "International claim भी बाहर". Right of band a small `globe-icon` (scale 0.5) with a red round postmark "destination देश का कानून" stamped over the chip card's lower-right corner (x 1500, y 700).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s241 layout held |
| 3.60 | — | — | line "International claim भी बाहर" words into band |
| 5.10 | — | — | pulse slate cross |
| 9.58 | — | — | `globe-icon` pops |
| 10.64 | — | — | postmark stamps "destination देश · अपना कानून" |

## s243
Continues: no
Section label: PART 10 · COMPENSATION
Idea: postage refund is a separate thing: on suspension, the Department may allow refund even when compensation is out.
Transition in: fade 0.4. Framing: wide.
Component: compare-cards — two white cards: left (red band) "Compensation" / "मुआवज़ा" — "रुकावट पर: बाहर" with slate cross; right (yellow band) "Postage refund" / "डाक शुल्क वापसी" — "Service suspend: Department इजाज़त दे सकता है" with green tick. VS disc between. No question line.
Layout: cards 760×620 at x 140 and 1020, y 220.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card on (carried idea: compensation, cross) |
| 1.74 | — | — | right card slides from right; title types |
| 3.04 | — | — | VS disc pops "अलग" |
| 4.28 | — | — | right line words |
| 7.36 | — | — | green tick draws |
| 9.62 | — | — | underline "बाहर" on left card |

## s244
Continues: no
Section label: PART 10 · COMPENSATION
Idea: the 12 exclusions (screen notes), in three groups, two table cards side by side, up through s246.
Transition in: fade 0.4. Framing: wide.
Layout: kicker "12 exclusions · बारह अपवाद" at y 190. Left `rule-table-card` scaled 0.5 (820×380 shown as two cards 820 wide, rows 104 tall, Hindi 34 px): x 140–960, y 250–1000, rows 1–6; right card x 1000–1820, rows 7–12. Each row has a group colour tab at left: A (addressee/पता: rows 1–2), B (सामान/sender: rows 3–5, 8), C (खास हालात: 6, 7, 9–12). Rows: 1 holding period में नहीं लिया; 2 पता अधूरा/गलत/असुरक्षित, delivery से खतरा; 3 service शर्तें या postage पूरी नहीं; 4 prohibited/restricted article ज़ब्त, या Customs ने रोका; 5 inherent defect, खराबी, sender की गलती; 6 registered M-Bag; 7 records नष्ट, disposal untraceable; 8 insurance असली value से ज़्यादा (धोखा); 9 6 या 4 महीने में inquiry नहीं; 10 prisoner-of-war / civilian-internee parcels; 11 private mailbox में delivered, addressee मना करे; 12 air transit में ज़ब्त (air-prohibited).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker + both cards with all 12 rows on |
| 1.60 | — | — | count "12" pops in kicker |
| 4.18 | — | — | three group tabs colour in (stagger 0.2) |
| 5.32 | — | — | highlight rows 1–2 (group A) |
| 7.24 | — | — | highlight rows 3–5, 8 (group B); A dims |

## s245
Continues: s244
Section label: PART 10 · COMPENSATION
Idea: group C highlighted; "exam में ये दो" — rows 6 and 9 get a yellow outline.
Transition in: cut. Framing: wide.
Layout: same two cards.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; group B band holding |
| 0.62 | — | — | highlight rows 6, 7, 9–12 (group C) |
| 1.66 | — | — | small red pill "Exam" pops at right edge of right card |
| 3.18 | — | — | rows 6 and 9: yellow outline draws (stagger 0.3) |

## s246
Continues: s245
Section label: PART 10 · COMPENSATION
Idea: M-Bag and 6/4-month rows pulse; then fraud suspicion → full inquiry in 30 days.
Transition in: cut. Framing: wide, push 1.08 toward right card at 0.00, returns at 5.0.
Layout: same; at 5.57 a sand strip slides up over the kicker area (x 140–1820, y 170–240 → replaced): no — a red postmark "30 दिन · पूरी जाँच" stamps at top-right (x 1650, y 200), clear of rows.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.08 on right card | — | pulse row 6 "registered M-Bag" |
| 2.12 | — | — | pulse row 9; underline "6 या 4 महीने" |
| 5.00 | back to wide (0.8) | — | — |
| 5.57 | — | — | highlight row 8 (धोखा) |
| 9.05 | — | — | postmark stamps "पूरी जाँच · 30 दिन" |

## s247
Continues: no
Section label: PART 10 · COMPENSATION
Idea: bad faith proved → no compensation; inquiry period ≠ claim settlement period; intro to the limits table.
Transition in: fade 0.4. Framing: wide.
Layout: left half: postmark "30 दिन · जाँच" (from s246) big at (520, 420) with slate cross pill below "बुरी नीयत → compensation नहीं". Right half: compare chip pair "जाँच की अवधि" vs "claim settlement की अवधि" with a ≠ sign. Bottom band (y 860–980): "Compensation की सीमाएँ →" title in red, with `sdr-token` small.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | postmark on; pill types "बुरी नीयत" |
| 1.87 | — | — | slate cross draws on pill |
| 3.43 | — | — | chip "जाँच की अवधि" pops |
| 5.12 | — | — | chip "claim settlement" pops; ≠ draws 7.1 |
| 8.18 | — | — | bottom band reveals; `sdr-token` pops (SDR written) |

## s248
Continues: no
Section label: PART 10 · COMPENSATION
Idea: SDR warning + the compensation limits table (Schedule III, Table IX), 5 rows, up through s252; row 1 Registered spoken.
Transition in: fade 0.3. Framing: wide.
Layout: top strip y 160–250: `sdr-token` (scale 0.4) + "SDR · Special Drawing Rights" + Hindi "बिना conversion rate के रुपये में मत बदलिए" (strike on a tiny "SDR = ₹?" chip). `rule-table-card` x 140–1780, y 280–980, head: Item · Limit · Postage. Rows: Registered item — declared value या 30 SDR, जो कम + postage; International parcel — 40 SDR/item + 4.5 SDR/kg, या declared value (कम); ceiling 130 SDR; + postage; EMS merchandise — declared value या 130 SDR (कम) + postage; EMS document — सिर्फ postage; ITPS — ₹1,000 या declared value (कम). Source: "Schedule III, Table IX". Partial-damage row added in s251.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | SDR strip + table with all 5 rows on |
| 1.38 | — | — | chip "SDR = ₹?" pops, strike 4.68 |
| 5.72 | — | — | highlight row 1 |
| 8.18 | — | — | pulse "30 SDR" |
| 10.26 | — | — | underline "जो कम" |

## s249
Continues: s248
Section label: PART 10 · COMPENSATION
Idea: "+ postage" on row 1; row 2 International parcel highlighted.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held, row 1 band |
| 0.92 | — | — | pulse "+ postage" in row 1 |
| 1.74 | — | — | highlight row 2 (row 1 band stays soft) |
| 2.80 | — | — | pulse "40 SDR" |
| 6.60 | — | — | pulse "4.5 SDR/kg" |
| 9.04 | — | — | underline "declared value" |

## s250
Continues: s249
Section label: PART 10 · COMPENSATION
Idea: ceiling 130 SDR; EMS rows.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 band held |
| 1.56 | — | — | circle (one annotation) around "ceiling 130 SDR" draws |
| 5.90 | — | — | highlight row 3 EMS merchandise |
| 9.58 | — | — | highlight row 4 EMS document; underline "सिर्फ postage" 10.86 |

## s251
Continues: s250
Section label: PART 10 · COMPENSATION
Idea: ITPS row; then the partial-damage row joins under the table.
Transition in: cut. Framing: wide. The table (planned in s248 to end at y 880) leaves y 900–990 free for the partial-damage strip.
Layout: sand strip "Damage / आंशिक damage: खराब सामान की declared value तक" (40 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held |
| 0.52 | — | — | highlight row 5 ITPS; pulse "₹1,000" 1.40 |
| 5.20 | — | — | sand strip reveals from left |
| 8.50 | — | — | highlight "declared value तक" in strip |

## s252
Continues: s251
Section label: PART 10 · COMPENSATION
Idea: within the full-loss limit; no postage refund in partial damage; EMS document still postage.
Transition in: cut. Framing: wide.
Layout: strip gains "· पूरी loss की सीमा के अंदर · postage वापस नहीं"; row 4 gets a green tick by "postage".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip held |
| 0.00 | — | — | "पूरी loss की सीमा के अंदर" words |
| 3.76 | — | — | "postage वापस नहीं" words with slate strike on a small "postage" chip |
| 5.80 | — | — | pulse row 4; green tick draws by "सिर्फ postage" |

## s253
Continues: no
Section label: PART 10 · COMPENSATION
Idea: worked example: 2 kg international parcel.
Transition in: fade 0.4. Framing: wide.
Component: formula-card — left stamp: "International parcel" + formula "40 SDR + 4.5 SDR × kg" (Georgia), key "kg = वज़न". Right white card: question "2 kg का international parcel", working lines in Georgia, answer pill. `parcel-icon` with a "2 kg" tag sits on the stamp's base.
Layout: stamp x 140–760, y 200–960; working card x 820–1780.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card with formula on; "Example · उदाहरण" kicker |
| 1.12 | — | — | `parcel-icon` places on stamp base; "2 kg" tag pops |
| 2.08 | — | — | question line types |
| 4.88 | — | — | working line 1 "40 SDR" types |
| 6.36 | — | — | line 2 "+ 4.5 × 2" types |

## s254
Continues: s253
Section label: PART 10 · COMPENSATION
Idea: = 9, total 49 SDR; declared 35 SDR → compensation 35 SDR.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | working held |
| 0.38 | — | — | "= 40 + 9" types under line 2 |
| 2.12 | — | — | "= 49 SDR" types |
| 3.96 | — | — | sand box "Declared value: 35 SDR" slides up |
| 6.90 | — | — | "49" strike (slate) |
| 8.20 | — | — | green answer pill "35 SDR" pops |

## s255
Continues: s254
Section label: PART 10 · COMPENSATION
Idea: postage paid listed separately if the claim meets every condition; insured articles add insured-claim conditions.
Transition in: cut. Framing: wide.
Layout: under answer pill: chip "+ postage paid (हर शर्त पूरी हो)"; then chip "Insured: insured claim की शर्तें भी" with `wax-seal-box-icon` small.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | answer pill held |
| 0.00 | — | — | chip "+ postage paid" pops |
| 3.04 | — | — | "हर शर्त पूरी हो" fades under it |
| 5.80 | — | — | `wax-seal-box-icon` pops; insured chip types |

## s256
Continues: no
Section label: PART 10 · COMPENSATION
Idea: Exam angle 1–2.
Transition in: fade 0.4 (after a beat). Framing: wide.
Layout: exam-angle panel (sand, yellow bar left, red caps "Exam angle · परीक्षा की नज़र" at y 210), x 140–1780, y 170–980; numbered Hindi lines at y 380 / 520 / 660 / 800, 46 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | panel + label on |
| 1.26 | — | — | 1 "International compensation: accountable items पर, शर्तों के साथ" words |
| 6.28 | — | — | 2 "Force majeure से देर → compensation नहीं" words |
| 8.14 | — | — | slate cross by line 2 |

## s257
Continues: s256
Section label: PART 10 · COMPENSATION
Idea: Exam angle 3: registered loss.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–2 held, dim to supporting grey |
| 0.00 | — | — | 3 "Registered loss: 30 SDR या declared value (कम) + postage" words |
| 2.10 | — | — | highlight "30 SDR" |
| 7.66 | — | — | 4 "Parcel: 40 SDR +" begins typing |

## s258
Continues: s257
Section label: PART 10 · COMPENSATION
Idea: Exam angle 4–5: parcel formula with ceiling; EMS document postage only.
Transition in: cut. Framing: wide.
Layout: line 4 completes; line 5 at y 920 (panel lines respaced at 0.00 to 120 px pitch: 360/480/600/720/840 — move all up together before new text).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 4 continues: "4.5 SDR/kg; declared value, 130 SDR ceiling" types |
| 3.44 | — | — | highlight "130 SDR ceiling" |
| 6.74 | — | — | 5 "EMS document: सिर्फ postage" words |

## s259
Continues: no
Section label: PART 10 · COMPENSATION
Idea: the classic confusion: postage refund and compensation are two separate rights.
Transition in: fade 0.3. Framing: wide.
Component: exam-trap — banner "Exam में यहीं confusion"; two cards: "Postage refund / डाक शुल्क वापसी" and "Compensation / मुआवज़ा", stamps "1" and "2"; remember bar "दो अलग हक".
Layout: banner y 170–330; cards 780×420 at x 140 and 1000, y 380; bar y 860–980.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner on |
| 2.38 | — | — | card 1 slides up |
| 3.90 | — | — | card 2 slides up |
| 4.78 | — | — | remember bar reveals "दो अलग हक"; underline "अलग" 5.22 |

## s260
Continues: no
Section label: PART 11 · SUSPENSION AND REFUND
Idea: Part 11 opener: a country can be legally open yet its transport link broken; three kinds of notice.
Transition in: wipe (from right, 0.5). Framing: wide.
Component: chapter-title strip (top, y 160–320): PART 11 · भाग 11, "Service suspension, recall and postage refund", Hindi "सेवा निलंबन, वापसी और डाक शुल्क वापसी", "Part 11 of 11"; stamp icon `notification-sheet` mini, value "11".
Layout: below: `foreign-route-strip` at (960, 620) scale 0.9; `post-office-icon` on post-left (India, outward), `globe-icon` on post-right; `airmail-plane-icon` at mid-air. Three `notification-sheet` minis (scale 0.28) along the bottom y 900–1000 labelled "Delay", "Suspension", "Resumption".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title strip + route strip with icons on |
| 2.96 | — | — | green "खुला" pill pops by globe |
| 5.80 | — | — | route line: a slate break cross draws at mid-sea; plane dims |
| 8.30 | — | — | sheet "Delay notice" pops |
| 9.60 | — | — | sheet "Booking suspension" pops |
| 11.10 | — | — | sheet "Resumption notice" pops |

## s261
Continues: no
Section label: PART 11 · SUSPENSION AND REFUND
Idea: three different effects; staff apply only the countries and mail categories written in the notice.
Transition in: fade 0.3. Framing: wide.
Layout: `notification-sheet` scale 1 at x 200–720, y 200–900, red band "NOTICE"; its rules lines carry two written rows: "देश: …" and "Mail categories: …" (placeholders as grey bars, no invented names). Right: three effect chips stacked (x 860–1780): Delay → "देर की चेतावनी"; Suspension → "booking बंद"; Resumption → "booking फिर शुरू". Bottom line: "Staff: सिर्फ notice में लिखे देश और categories".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sheet + three chips on |
| 1.04 | — | — | underline "अलग" across chips (a single bracket line) |
| 2.22 | — | — | bottom line words |
| 4.56 | — | — | highlight the sheet's two rows |
| 8.36 | — | — | pulse "Suspension" chip |

## s262
Continues: no
Section label: PART 11 · SUSPENSION AND REFUND
Idea: on suspension: postage, special fee and air surcharge may be refunded to the sender; "may"; via administrative instructions.
Transition in: fade 0.3. Framing: wide.
Component: quote-card — source "Regulation 119(2)", Georgia line "… may be refunded" with "may" on the yellow band; gist panel "सार: sender को वापसी हो सकती है, administrative instructions से".
Layout: top row three chips with `rupee-coin-icon`: "Postage", "Special fee", "Air surcharge" (y 200–330); quote card x 140–1780, y 380–980.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | quote card frame on; source line on |
| 0.47 | — | — | chip "Postage" pops |
| 1.41 | — | — | chip "Special fee" pops |
| 3.11 | — | — | chip "Air surcharge" pops |
| 4.57 | — | — | Georgia line types |
| 7.75 | — | — | highlight "may" |
| 9.27 | — | — | gist panel fades |

## s263
Continues: no
Section label: PART 11 · SUSPENSION AND REFUND
Idea: keep refund apart from delay/loss compensation at the counter; then the 5-step recall procedure (built s264–s265).
Transition in: fade 0.3. Framing: wide.
Component: step-list — five steps (widened to 5, two-line Hindi each, 120 px pitch): 1 Sender → booking PO को लिखित recall application; 2 शर्त: article भारत में, विदेश नहीं गया; 3 Office of exchange पर पड़ा: तय channel से booking office लौटता है; 4 Customer postage refund माँग सकता है; 5 Department की और ज़िम्मेदारी नहीं.
Layout: top strip y 160–300: `booking-counter` mini at left + "Refund ≠ compensation" chip. Step list x 140–1780, y 330–1000, red title "Recall procedure · 5 कदम".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | counter mini on; chip types "Refund" |
| 2.79 | — | — | "≠ compensation" types |
| 5.27 | — | — | step list title types |
| 8.11 | — | — | five numbered badges pop (stagger 0.1), lines empty |

## s264
Continues: s263
Section label: PART 11 · SUSPENSION AND REFUND
Idea: steps 1 and 2.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list held |
| 0.00 | — | — | step 1 words |
| 2.16 | — | — | highlight "लिखित" |
| 4.90 | — | — | step 2 words |
| 6.54 | — | — | underline "भारत में" |

## s265
Continues: s264
Section label: PART 11 · SUSPENSION AND REFUND
Idea: steps 3 and 4 (step 5 lands at s266's opening words).
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–2 held |
| 0.00 | — | — | step 3 words |
| 2.54 | — | — | highlight "तय channel" |
| 6.90 | — | — | step 4 words |
| 8.24 | — | — | `rupee-coin-icon` pops at step 4's right |

## s266
Continues: s265
Section label: PART 11 · SUSPENSION AND REFUND
Idea: step 5; then the 2026 notices table appears (new sub-shot).
Transition in: cut. Framing: wide.
Sub-shots: #steps 0.00; #notices 3.37.
Layout (#notices): `rule-table-card` x 140–1780, y 170–990, head "2026 · Date · Notice". Rows with group tabs (Transit/delay yellow-soft, Suspension slate, Resumption green): 2 Jan — airmail transit दूसरे designated operators से; 29 Jan — USA delays, Winter Storm Fern; 2 Mar — 10 देशों के लिए सभी categories suspend (Bahrain, Israel, Kuwait, Morocco, Oman, Qatar, Saudi Arabia, South Africa, Turkey, UAE) + Middle East delay; 29 Apr — Morocco, Oman, Qatar, Saudi Arabia, South Africa, Turkey, UAE फिर शुरू; भारत में पड़े articles: recall + refund; 22 Jul — Annexure A resumed, Annexure B suspended (recall/refund); 21 Aug — Iraq, Kuwait, Lebanon resumed, 7 suspended. Hindi ≥34 px; row 3 two lines.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #steps: step 5 words |
| 3.37 | — | — | #notices: table with all six rows on |
| 5.13 | — | — | count "6" pops in head |
| 9.51 | — | — | group tabs colour in |
| 11.19 | — | — | highlight row 1 (2 Jan) |

## s267
Continues: s266
Section label: PART 11 · SUSPENSION AND REFUND
Idea: rows 2 and 3.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held, row 1 band |
| 2.02 | — | — | highlight row 2 (29 Jan) |
| 4.60 | — | — | underline "Winter Storm Fern" |
| 7.10 | — | — | highlight row 3 (2 Mar) |
| 7.96 | — | — | pulse "10 देश" |

## s268
Continues: s267
Section label: PART 11 · SUSPENSION AND REFUND
Idea: Middle East delay warning on row 3; resumption rows 4–6 dated.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 band held |
| 1.58 | — | — | highlight "Middle East delay" in row 3 |
| 4.54 | — | — | pulse "29 Apr" date cell |
| 6.00 | — | — | pulse "22 Jul" |
| 7.62 | — | — | pulse "21 Aug" |

## s269
Continues: s268
Section label: PART 11 · SUSPENSION AND REFUND
Idea: resumption group lights; first two resumption notices carried recall + refund.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held |
| 0.00 | — | — | highlight rows 4–6 |
| 4.34 | — | — | yellow outline draws round rows 4–5 |
| 8.50 | — | — | highlight "recall + refund" in rows 4 and 5 |

## s270
Continues: no
Section label: PART 11 · SUSPENSION AND REFUND
Idea: the last notice (21 Aug): resumption table + still suspended list.
Transition in: fade 0.3. Framing: wide.
Layout: left `rule-table-card` x 140–1100, y 200–720, head "Resumed · 21 Aug 2026": Iraq — letter, air parcel, ITPS; Kuwait — EMS, letter, air parcel, ITPS; Lebanon — letter, air parcel. Right card (slate band) x 1160–1780, y 200–960, "Still suspended · 7": Guatemala, Honduras, Iran, Israel, Kiribati, Nicaragua, Palestine (44 px each). Left bottom strip (y 760–960) kept for s271.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card head on |
| 3.34 | — | — | row Iraq slides |
| 4.28 | — | — | row Kuwait slides |
| 5.22 | — | — | row Lebanon slides |
| 8.86 | — | — | right card with 7 names fades |
| 12.10 | — | — | highlight "Iran"; 13.04 "Israel" |

## s271
Continues: s270
Section label: PART 11 · SUSPENSION AND REFUND
Idea: resumed services still carried a delay warning; the same notice let articles stuck at the office of exchange since March go back.
Transition in: cut. Framing: wide.
Layout: sand strip x 140–1100, y 760–960: line 1 "Resumed: फिर भी देर की चेतावनी"; line 2 with `office-of-exchange` mini (scale 0.3) at left: "March से अटके articles →".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tables held |
| 0.00 | — | — | strip reveals; line 1 words |
| 3.34 | — | — | `office-of-exchange` mini pops |
| 4.66 | — | — | line 2 words |

## s272
Continues: s271
Section label: PART 11 · SUSPENSION AND REFUND
Idea: return to sender allowed; postage refund on request, no further liability; later changes follow that country's next notice.
Transition in: cut. Framing: wide.
Layout: strip line 2 completes "→ sender को"; right card fades slightly; a red postmark "आगे: बाद वाला notice" stamps at (1470, 880) clear of names (right card names end at y 820).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "→ sender को" types |
| 2.14 | — | — | `rupee-coin-icon` pops + "postage refund" chip |
| 5.64 | — | — | "कोई और ज़िम्मेदारी नहीं" fades under chip |
| 8.22 | — | — | postmark stamps "आगे · बाद वाला notice" |

## s273
Continues: no
Section label: PART 11 · SUSPENSION AND REFUND
Idea: "the whole journey together": the route strip with the parcel travelling through the parts as each is named.
Transition in: fade 0.4. Framing: wide.
Layout: `foreign-route-strip` at (960, 560) scale 1, `globe-icon` post-left, `post-office-icon` post-right, `parcel-icon` on post-left. Under the strip, a row of five small labelled pins (y 860–980) filled across s273–s275.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip, icons and parcel on |
| 0.64 | — | — | route line draws over in red (1.2 s) |
| 2.58 | — | — | pin 1 by globe: "विदेश: वहाँ का कानून" |
| 6.62 | — | — | parcel `place`s at post-right |
| 7.16 | — | — | pin 2: "Inward accountable: receipt" |

## s274
Continues: s273
Section label: PART 11 · SUSPENSION AND REFUND
Idea: demurrage counts from different events; accountable recall/redirection by written request.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `calendar-icon` pops above post-right; pin 3 "Demurrage: गिनती अलग" |
| 2.98 | — | — | small chip "poste restante" under pin 3 |
| 5.60 | — | — | pin 4 "Recall/redirection: लिखित request" |
| 9.08 | — | — | highlight "लिखित" |

## s275
Continues: s274
Section label: PART 11 · SUSPENSION AND REFUND
Idea: redirected/returned parcel → fresh insurance fee; complaint time limits; force majeure delay.
Transition in: cut. Framing: wide.
Layout: parcel `place`s back at post-left (returning); pin 5 "Redirect/लौटा: नई insurance fee"; two chips over the strip at top (y 200–300): "Complaint: तय समय" with `calendar-icon` mini, "Force majeure देर" (cross added s276).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel places at post-left |
| 0.94 | — | — | pin 5 pops with `wax-seal-box-icon` mini |
| 4.82 | — | — | chip "Complaint: तय समय" pops |
| 7.58 | — | — | chip "Force majeure देर" pops |

## s276
Continues: no
Section label: PART 11 · SUSPENSION AND REFUND
Idea: "no compensation" closes the chip; then Exam angle for Part 11.
Transition in: cut; sub-shots #route 0.00, #exam 2.13.
Layout (#exam): exam-angle panel x 140–1780, y 170–980; numbered lines (46 px) at y 370/500/630/760/890.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #route: slate cross on "Force majeure देर" chip + "→ compensation नहीं" |
| 2.13 | — | — | #exam: panel + label on |
| 3.19 | — | — | 1 "Suspension refund: administrative instructions से" words |
| 7.19 | — | — | 2 "2026 recall + refund: सिर्फ भारत में पड़े," types |

## s277
Continues: s276
Section label: PART 11 · SUSPENSION AND REFUND
Idea: line 2 completes; office-of-exchange return; resumption may be partial with delay warning.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 2 continues "विदेश न भेजे articles" |
| 2.44 | — | — | 3 "Office of exchange पर पड़ा: तय channel से booking office" words |
| 8.08 | — | — | 4 "Resumption: कुछ products, साथ में delay चेतावनी" words |
| 9.34 | — | — | highlight "कुछ products" |

## s278
Continues: s277
Section label: PART 11 · SUSPENSION AND REFUND
Idea: the trap: delay notice ≠ stop on every booking category.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–4 held, dim to grey |
| 0.00 | — | — | 5 "Delay notice ≠ हर booking पर रोक" words |
| 2.64 | — | — | underline "Delay notice" |
| 5.44 | — | — | slate strike on "हर booking पर रोक" |

## s279
Continues: no
Section label: KEY POINTS
Idea: final recap opens; envelope card 1 (delivery).
Transition in: fade 0.5 after a beat. Framing: wide.
Component: recap-card on `recap-envelope-card` (x 260–1660, y 200–960); title "Key points · याद रखें", seal "1". Rows: 1 "Delivery abroad / विदेश में delivery" — pill "destination देश का कानून"; 2 "Inward accountable" — "signed receipt"; 3 "Arrival notice" — "2 कोशिशें"; 4 "Postage due" — "सिर्फ Foreign Post Office".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card with title on; rows empty |
| 4.44 | — | — | row 1 term + translation fade |
| 7.58 | — | — | row 1 pill pops |
| 9.38 | — | — | row 1 tick draws green |

## s280
Continues: s279
Section label: KEY POINTS
Idea: rows 2–4.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 fades; pill 2.06; tick 2.80 |
| 3.20 | — | — | row 3 fades; tick 5.50 |
| 6.54 | — | — | row 4 fades |
| 8.14 | — | — | row 4 pill; tick 9.38 |

## s281
Continues: no
Section label: KEY POINTS
Idea: envelope 2: charges.
Transition in: cut (new envelope slides up over the old: fade 0.3). Framing: wide.
Component: recap-card, seal "2". Rows: 1 "Wholly unpaid / पूरा बिना डाक शुल्क" — "prepaid rate × 2"; 2 "Insufficiently paid" — "कमी × 2"; 3 "Minimum" — "₹1"; 4 "Outward unpaid" — "बिना charge sender को".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope 2 on; row 1 fades |
| 2.56 | — | — | row 1 pill; tick |
| 3.34 | — | — | row 2; tick 4.44 |
| 5.38 | — | — | row 3; tick 5.68 |
| 6.64 | — | — | row 4 term fades |

## s282
Continues: no
Section label: KEY POINTS
Idea: finish envelope 2 row 4; envelope 3 (refusal + demurrage).
Transition in: cut; sub-shots #env2 0.00, #env3 2.42.
Component: recap-card, seal "3". Rows: 1 "Refused / अस्वीकृत" — "payment नहीं"; 2 "Accepted / ले लिया" — "due रकम देनी"; 3 "Demurrage / विलंब शुल्क" — "8वें दिन से"; 4 "Poste restante" — "delivery office पहुँचने से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #env2: row 4 pill pops; tick 1.72 |
| 2.42 | — | — | #env3 on; row 1 fades; tick 4.50 |
| 4.84 | — | — | row 2; tick 7.06 |
| 7.60 | — | — | row 3; pill 8.68; tick 9.88 |
| 10.10 | — | — | row 4; tick 13.02 |

## s283
Continues: no
Section label: KEY POINTS
Idea: envelope 4 (demurrage rates + recall).
Transition in: fade 0.3. Framing: wide.
Component: recap-card, seal "4". Rows: 1 "Air parcel" — "₹1/दिन · ceiling ₹24.50"; 2 "Poste restante" — "ceiling ₹40"; 3 "Outward recall" — "booking office · request fee नहीं"; 4 "Inward redirection / पुनः प्रेषण" — "same area free · वरना ₹6".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope 4 on; row 1 fades |
| 0.94 | — | — | row 1 pill; tick 2.94 |
| 5.14 | — | — | row 2; tick 6.48 |
| 7.50 | — | — | row 3; tick 11.10 |

## s284
Continues: s283
Section label: KEY POINTS
Idea: row 4 of envelope 4; then the air-redirection rule.
Transition in: cut; sub-shots #env4 0.00, #air 4.80.
Layout (#air): white card x 260–1660, y 260–900: `airmail-plane-icon` top; "Free हवाई redirection" red; three chips with `envelope-icon`/postcard minis: Letters, Aerogrammes, Postcards; "सिर्फ" underlined.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #env4: row 4 fades; pill 2.96; tick 4.16 |
| 4.80 | — | — | #air: card + plane on; title types |
| 6.80 | — | — | underline "सिर्फ" |
| 7.22 | — | — | chip Letters pops; 8.12 Aerogrammes; 9.18 Postcards |

## s285
Continues: no
Section label: KEY POINTS
Idea: envelope 5 (RLO and return).
Transition in: fade 0.3. Framing: wide.
Component: recap-card, seal "5". Rows: 1 "RLO · unaccountable" — "15 दिन"; 2 "RLO · accountable" — "30 दिन"; 3 "Registered postcard" — "बिना sender पते के भी लौटता"; row 4 filled in s286.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope 5 on; "RLO / लौटाई गई डाक का कार्यालय" in title |
| 1.26 | — | — | row 1; pill 2.08; tick 2.32 |
| 3.30 | — | — | row 2; pill 3.88; tick 4.24 |
| 5.06 | — | — | row 3; tick 8.08 |

## s286
Continues: s285
Section label: KEY POINTS
Idea: row 4 (disposal instruction); then envelope 6 begins (AD and inquiry forms).
Transition in: cut; sub-shots #env5 0.00, #env6 5.40.
Component (#env6): recap-card, seal "6". Rows: 1 "Advice of delivery · CN 07" — "₹10 (Bhutan/Nepal) · ₹20"; 2 "Inquiry · CN 08" — "form"; 3 "Damage complaint" — "24 घंटे"; 4 "Parcel / registered · EMS" — "6 महीने · 4 महीने".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #env5 row 4 "Parcel disposal" fades; pill "dispatch note की पीठ · 1 निर्देश" 2.44; tick 4.82 |
| 5.40 | — | — | #env6 on; row 1 fades |
| 8.46 | — | — | row 1 pill; tick 9.64 |
| 10.26 | — | — | row 2 fades; tick 12.0 |

## s287
Continues: s286
Section label: KEY POINTS
Idea: rows 3–4 of envelope 6; then force majeure line.
Transition in: cut; sub-shots #env6 0.00, #fm 8.48.
Layout (#fm): compare chips (two white cards, 760×520 at x 140 and 1020, y 300): "Force majeure देर" → "Compensation नहीं" (slate cross) | "Postage refund" (yellow band) → "अलग हक" (filled s288).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 fades; pill 2.92; tick 3.78 |
| 4.14 | — | — | row 4 fades; pill 5.70; tick 8.04 |
| 8.48 | — | — | #fm: left card on; cross draws 10.28 |
| 11.70 | — | — | right card slides up |

## s288
Continues: s287
Section label: KEY POINTS
Idea: postage refund is a separate right; suspension refund by administrative instructions; 2026 facility only for articles still in India.
Transition in: cut. Framing: wide.
Layout: right card body "अलग हक"; a sand strip under both cards (y 860–980): "Suspension refund: administrative instructions से · 2026: सिर्फ भारत में पड़े, विदेश न भेजे articles".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "अलग हक" words in right card; green tick 1.16 |
| 1.40 | — | — | strip reveals; first clause words |
| 6.10 | — | — | second clause types |
| 8.74 | — | — | highlight "भारत में" |

## s289
Continues: s288
Section label: KEY POINTS
Idea: the clause ends: "विदेश न भेजे articles".
Transition in: cut. Framing: wide, push 1.05 onto the strip.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.05 on strip (2 s) | — | strip held; "विदेश न भेजे" highlighted |
| 1.38 | — | — | pulse "articles" |

## s290
Continues: no
Section label: KEY POINTS
Idea: closing image: a foreign parcel marked "Refused" back at the counter; where it goes and why.
Transition in: fade 0.6. Framing: wide, slow push 1.06 over the scene, holds to the end.
Photo: refused-cover-stamp — a paper cut-out tilted -2°, x 1060–1720, y 260–760, caption "Refused · असली cover (credit)". If missing, `parcel-icon` scale 2 with a slate "REFUSED" stamp drawn.
Layout: left: `booking-counter` scale 1.2 at (520, 640); `parcel-icon` places on its ledge. Under the photo, a dashed route arrow to two small labels: "कहाँ?" and "क्यों?" (Hindi 56 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide, push begins | — | counter on; parcel on ledge |
| 2.20 | — | — | photo slides from right |
| 3.38 | — | — | pulse parcel |
| 6.92 | — | — | "कहाँ?" pops |
| 8.34 | — | — | "क्यों?" pops; underline |
