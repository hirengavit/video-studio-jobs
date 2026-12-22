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

