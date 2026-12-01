# Storyboard: Indian Postal Orders and international remittances (Postal Exams)

Calm annotated slides on the cream canvas #fbf7ee. No character, no rig, no person on screen. Every screen keeps the
kit frame: grey uppercase section label top left (yellow bar before it) and the red series pill top right; both are
drawn by the app, never animated. Text: Hindi in 'Noto Sans Devanagari' (≥ 36 px body, ≥ 32 px minimum, 1.3 line
height), postal terms in Inter bold English with the Hindi translation directly beneath, smaller and lighter. Usable
area under the header: x 100–1820, y 170–1000. One idea per screen, at most five items. Allowed moves: draw, write,
pop, fade, slide, type, count, grow, move, pulse, color, out, words, tracking, reveal, stamp, highlight, underline,
strike, swap. Never: smear, ticker, scatter, spin, float, wiggle, shake, bounce, flip, letters. Transitions: cut, fade,
wipe only.

## Shared

**Series tag:** `POSTAL PRODUCTS` for s001–s109 (topic, Parts 1–5 and their recaps) and for s257–s268 (key points and
close); `REMITTANCES` for s110–s256 (Parts 6–11 and their recaps). It changes only at s110 and s257.

**Section labels** (each scene repeats its own):
- s001–s008 `TOPIC`
- s009–s026 `PART 1 · IPO BASICS`
- s027–s046 `PART 2 · FILLING AND PAYMENT`
- s047–s050 `RECAP · PARTS 1–2`
- s051–s065 `PART 3 · CURRENCY AND REPAYMENT`
- s066–s087 `PART 4 · LOST IPO AND RECORDS`
- s088–s091 `RECAP · PARTS 3–4`
- s092–s109 `PART 5 · eIPO`
- s110–s128 `PART 6 · FOREIGN MO FRAMEWORK`
- s129–s132 `RECAP · PARTS 5–6`
- s133–s159 `PART 7 · CHANGES AND RETURNS`
- s160–s180 `PART 8 · MTSS`
- s181–s185 `RECAP · PARTS 7–8`
- s186–s201 `PART 9 · PARTNER SERVICES`
- s202–s233 `PART 10 · IFS MONEY ORDER`
- s234–s237 `RECAP · PARTS 9–10`
- s238–s256 `PART 11 · POSTRANSFER UPI`
- s257–s268 `KEY POINTS`

**Recurring pieces** (made once for the library; scenes place them, scale with one number only):
- `ipo-card` (new, prop, viewBox 0 0 720 360): the paper Indian Postal Order as a stamp-edged card: white body with a
  perforated edge and 3 px ink outline, a postal-red top band (blank, the scene writes "INDIAN POSTAL ORDER"), a big
  blank value window top right (cream, scene writes ₹10/₹20/₹50/₹100), a blank "pay to" line (#name-line), a blank
  "payable at" line (#office-line), a small blank round postmaster-stamp ring lower right (#issue-stamp), a stamp-sized
  dashed box upper middle (#stamp-area) for affixed stamps; on the left a perforated **counterfoil** strip (x 0–170,
  #counterfoil) joined by a dotted tear line, with three blank grey lines. Anchors: base, top, grip, value (window
  centre), counterfoil (strip centre), name (name-line start), stamp-area, crossing (centre of the body for two drawn
  diagonal lines). Parts: #body, #band, #value-window, #name-line, #office-line, #issue-stamp, #stamp-area,
  #counterfoil, #tear-line. Scenes: s001–s004, s009–s026, s027–s046, s047–s050, s051–s065, s066–s075, s088–s091,
  s252, s257–s260.
- `postage-stamp-tile` (new, prop, viewBox 0 0 120 140): small perforated postage stamp, white paper, ink outline, a
  sand window with a blank value corner for ₹ amounts written by the scene. Anchors: base, top. Parts: #paper, #window,
  #value. Scenes: s020–s026, s049, s055.
- `globe-arrow` (new, symbol, viewBox 0 0 600 600): simple flat ink globe (cream sea, sand land masses, 3 px ink, a
  small red pin on India) with two separate curved arrow paths: #arrow-in (from the upper left edge into the India pin)
  and #arrow-out (from the India pin out to the right edge), drawn on separately. No lettering. Anchors: base, india,
  arrow-in-start, arrow-out-end. Parts: #globe, #land, #india-pin, #arrow-in, #arrow-out. Scenes: s004, s007–s008,
  s110–s112, s141–s142, s160–s165, s184, s199, s202–s204, s231, s238–s239, s253–s255, s263.
- `bank-icon` (new, symbol, viewBox 0 0 320 300): flat ink bank building: triangular roof with a small blank roundel,
  three columns, a blank white name band (#name-band, scene writes a bank name or "BANK"), steps; sand fill, 3 px ink.
  Anchors: base, top. Parts: #roof, #columns, #name-band, #steps. Scenes: s037–s042, s050, s173, s258.
- `post-office-icon` (new, symbol, viewBox 0 0 360 300): small flat ink post office: sand walls, postal-red roof band
  with a blank white sign strip (#sign, scene writes HO / SO / BO / Post Office), door, one window, a little red letter
  box beside the door. Anchors: base, top. Parts: #walls, #roof, #sign, #door, #letterbox. Scenes: s009–s010, s013,
  s018–s019, s030–s031, s060, s066–s069, s076–s084, s151–s152, s190–s191, s213–s215, s220–s227.
- `source-postmark` (new, symbol, viewBox 0 0 300 300): round postmark impression in postal red: double ring with two
  blank arc bands (top and bottom) for the scene's source words, a blank centre, wavy cancel lines to the right.
  Anchors: base. Parts: #rings, #arc-top, #arc-bottom, #centre, #cancel-lines. Scenes: every limits screen (s002–s003,
  s015–s017, s021–s022, s044, s052–s053, s112, s122, s143–s145, s169–s175, s207–s208, s216–s217, s245–s247).
- Reused from the library: `payee-house-icon` (the payee's address: s009–s013, s137–s139, s215, s222–s223),
  `receipt-slip` (booking receipt, MTCN receipt, IPO stock receipt: s075–s077, s121, s189, s191–s192),
  `cheque-leaf` (account-payee cheque: s019, s173, s208), `id-card` (identity documents: s179–s180, s191, s209–s212,
  s214), `phone-transfer` (UPI credit: s239, s243–s244, s249), `system-screen-icon` (e-Post Office, IFS software,
  CPIO record: s092, s096–s098, s101, s202–s204), `invoice-sheet` (S.O. slip, invoice "cash to SO", memo of IPOs sold:
  s077–s080, s083), `form-register` (IPO stock register, journals: s087), `registered-list-sheet` (sale lists, paid
  lists: s087), `written-request` (written request for change or refund, enquiry application: s067–s070, s133–s134,
  s156), `complaint-form-sheet` (the Guide's MO-8 / MO-7 / MO-9 forms and the TFP-2 booking form: s147–s153, s232).
- Components moulded in the scenes (not pieces): chapter-title (part openers), key-term, compare-table, compare-cards,
  exam-trap, myth-fact, timeline, step-list, quote-card, mind-map, mail-flow, cause-chain, recap-card.

**Real photos:** new (materials.json) `indian-postal-order`, `india-money-order-form`, `india-post-office-counter`;
from the library `india-post-office-front`, `india-post-office-front-cutout`, `mobile-payment-app`,
`return-to-sender-envelope`, `postman-delivering-parcel-cutout`, `printed-invoice-bill`. Always as a paper cut-out
with a white border and soft shadow, tilted 1–2°, a small grey caption and credit; every photo scene works with its
drawn stand-in (the ipo-card, the complaint-form-sheet, the post-office-icon) if the photo is missing.

## Continuity

- No character anywhere; screen direction is money flow: purchaser / remitter / abroad on the **left**, payee /
  India / beneficiary on the **right**; arrows run left to right. Inward = arrow into India from the left; outward =
  arrow out of India to the right. The ipo-card always faces us with its counterfoil on the left.
- One screen = one card; a new screen inside a part comes in on a **cut**; a held card that carries into the next scene
  is `Continues: sNNN` and starts exactly as the previous scene ended. A new part opens with a **wipe from right**
  (0.5 s) on a chapter-title sub-shot; recaps open with a **fade** (0.5 s) onto the recap envelope; the close fades.
- The ipo-card keeps its state inside a stretch: ₹10 value, the counterfoil attached until s031 tears it off (it stays
  off for s031–s032), crossing lines drawn from s037 to s042, "please pay cash" + initials at s063. Each fresh scene
  draws the card in the state its own idea needs and says so.
- Camera: mostly still. Push-ins of 5–12 % onto the phrase or number that matters (e.g. "may", "₹55", "16 महीने",
  "USD 2,500"); every push returns to wide before the cut unless the next scene is marked as continuing from it.
- Tables and lists from the screen notes are shown in full; long ones are held across `Continues` scenes rather than
  cut short.
## s001
Continues: no
Section label: TOPIC
Idea: the video's two subjects side by side, money flowing left to right: the paper IPO on the left, the globe on the right. In: none (first frame is the hook, fully readable at 0.00). Framing: wide, still.
Photo: indian-postal-order — small paper cut-out (white border, soft shadow, tilt 1.5°) tucked at the ipo-card's lower right, caption "Indian Postal Order" + credit; if missing, nothing replaces it (the drawn card carries the beat).
Layout: left column x 120–900: #title-l "Indian Postal Orders" Inter bold 64 red, y 200–280, "भारतीय पोस्टल ऑर्डर" 38 grey beneath (y 290–340); ipo-card scale 0.9 (₹10 in value window, band "INDIAN POSTAL ORDER", counterfoil attached) x 120–768, y 420–744. Right column x 1060–1800: #title-r "International Remittances" Inter bold 64 red, "अंतरराष्ट्रीय धन-प्रेषण" 38 grey; globe-arrow scale 0.8 x 1200–1680, y 400–880. Photo x 700–1040, y 640–900.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | both titles, ipo-card (₹10) and globe (arrows not yet drawn) on screen |
| 1.70 | — | — | highlight band sweeps behind "Indian Postal Orders" |
| 4.26 | — | — | draw #arrow-in, then draw #arrow-out at 4.78; highlight sweeps "International Remittances" |
| 6.44 | — | — | slide photo cut-out in at the card's lower right |
| 8.64 | — | — | pop red pill "IPO" right of the left English title |

## s002
Continues: no
Section label: TOPIC
Idea: IPO = an easy way to send a small sum; its rules sit in one document, in force from a date. In: cut. Framing: wide, still.
Layout: left: ipo-card scale 0.8 (₹10, counterfoil on) x 120–696, y 330–618; under it #easy "छोटी रकम भेजने का आसान साधन" 40 Hindi ink, x 120–760, y 660–720. Right: #doc white document card (#ead9a8 border) x 820–1800, y 200–700: "Post Office Regulations 2024" Inter bold 52 red, "डाकघर विनियम 2024" 36 grey beneath, row 1 (y 470–530) "Indian Postal Order के नियम" 38 Hindi; room left for a second row. source-postmark scale 0.93 overlapping the card's lower right, x 1500–1780, y 640–920: arc-top "16 DECEMBER 2024", centre "से लागू" (36).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | ipo-card on screen; words #easy "छोटी रकम भेजने का" with the voice |
| 1.12 | — | — | words continue "आसान साधन" (ends 1.72) |
| 3.20 | — | — | draw #doc card; type title at 3.66 "Post Office Regulations 2024" (done by 5.46); Hindi fades 6.00 |
| 6.20 | — | — | write row 1 "Indian Postal Order के नियम" |
| 7.70 | — | — | stamp source-postmark (16 DECEMBER 2024 · से लागू) |

## s003
Continues: s002
Section label: TOPIC
Idea: foreign money orders are in the same Regulations, Chapter X; then the whole topic in two lines. Framing: wide, still.
Shots: #regs 0.00, #two-lines 5.85
Layout: #regs as s002 end; row 2 (y 570–630) "विदेशी money orders के नियम भी" 38 Hindi, red pill "Chapter X" (Inter bold 40) at its right end x 1300–1480. #two-lines: two envelope (#f3ead6) strips x 120–1800: strip 1 y 220–560, strip 2 y 600–960. Strip 1: ipo-card scale 0.45 (₹10) x 160–484, y 300–462; grey "instrument" 34 under it; "खरीदार" 48 Hindi at x 620; arrow x 820–1180; "Payee" Inter bold 52 + "पाने वाला" 36 beneath at x 1240.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s002 end state (doc card, postmark, ipo-card) |
| 0.58 | — | — | write row 2 "विदेशी money orders के नियम भी" |
| 4.32 | — | — | stamp pill "Chapter X" |
| 5.85 | cut | — | #two-lines: both strips + ipo-card in strip 1 |
| 9.75 | — | — | fade grey "instrument" under the card |
| 11.83 | — | — | write "खरीदार" |

## s004
Continues: s003
Section label: TOPIC
Idea: line 1 completes (buyer → payee); line 2: remittance, money from one country to another, each service with its own limits. Framing: wide, still.
Layout: strip 1 as s003. Strip 2 (y 600–960): globe-arrow scale 0.45 x 160–430, y 645–915; "Remittance" Inter bold 52 + "धन-प्रेषण" 36 beneath at x 480–860; "एक देश" 48 at x 900, arrow x 1080–1300, "दूसरा देश" 48 at x 1340; red pill #limits "हर service की अपनी सीमाएँ" (38, white) x 900–1760, y 870–940.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s003 end; draw strip-1 arrow, pop "Payee" (Hindi fades 0.50) |
| 2.10 | — | — | pop globe-arrow in strip 2; write "Remittance" (Hindi fades 2.60) |
| 4.08 | — | — | write "एक देश"; draw globe #arrow-out at 4.98 |
| 5.60 | — | — | draw arrow, write "दूसरा देश" at 6.16 |
| 7.68 | — | — | pop pill #limits, words with the voice to "सीमाएँ" 8.94 |

## s005
Continues: s004
Section label: TOPIC
Idea: the lecture map: 11 parts in three groups. Framing: wide, still.
Shots: #lines 0.00, #map 0.97
Layout: #map: heading "इस lecture के 11 हिस्से · तीन groups" 44 Hindi ink, y 185–250. Three cards y 280–990: col 1 x 100–700, col 2 x 740–1180, col 3 x 1220–1820. Each card: red header band (y 280–420) with the English term Inter bold 44 white, Hindi 34 pale yellow beneath, and a grey chip with the parts; items below as Hindi 36 lines (English terms inline), ~85 px apart. Col 1 "Paper IPO" / "कागज़ी IPO", chip "भाग 1–4".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s004 end state (both lines, limits pill) |
| 0.97 | cut | — | #map: words heading "इस lecture के 11 हिस्से" through 2.19 |
| 3.81 | — | — | words "· तीन groups"; draw three card outlines |
| 5.69 | — | — | col 1 band "Paper IPO" (Hindi fades 6.19), chip "भाग 1–4" |
| 7.85 | — | — | write col 1 item 1 "मूल्यवर्ग और commission" |

## s006
Continues: s005
Section label: TOPIC
Idea: the rest of paper IPO's parts, then eIPO. Framing: wide, still.
Layout: as s005. Col 2 band "eIPO" / "इलेक्ट्रॉनिक IPO", chip "भाग 5"; item "RTI fee".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s005 end; write col 1 item 2 "भरना, crossing और payment" |
| 1.58 | — | — | write item 3 "currency period और repayment" |
| 4.20 | — | — | write item 4 "खोया IPO और records" |
| 7.20 | — | — | col 2 band "eIPO" (Hindi fades 7.70), chip "भाग 5" |
| 8.98 | — | — | write col 2 item "RTI fee" |

## s007
Continues: s006
Section label: TOPIC
Idea: the third group: money from abroad. Framing: wide, still.
Layout: as s006. Col 3 band "International remittances" (Inter bold 40) / "अंतरराष्ट्रीय धन-प्रेषण" (34 pale yellow), chip "भाग 6–11"; globe-arrow scale 0.18 in a cream disc at the band's right, x 1690–1798, y 296–404.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s006 end; col 1 and col 2 complete |
| 0.42 | — | — | pulse "RTI fee" once |
| 3.06 | — | — | col 3 band "International remittances" (Hindi fades 3.56), chip "भाग 6–11", pop mini globe |
| 3.84 | — | — | draw mini globe #arrow-in |

## s008
Continues: s007
Section label: TOPIC
Idea: the six remittance parts fill the third column; the whole map holds. Framing: wide, still.
Layout: as s007; col 3 items y 450–980, six rows ~85 px, Hindi/Inter 34–36; the partner row on two lines at 32.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s007 end; write col 3 item 1 "foreign MO ढाँचा" |
| 0.74 | — | — | write item 2 "बदलाव और वापसी" |
| 1.68 | — | — | write item 3 "MTSS" |
| 3.14 | — | — | write item 4 "Western Union, MoneyGram, IPPB–Ria" |
| 4.72 | — | — | write item 5 "IFS money order" |
| 6.10 | — | — | write item 6 "PosTransfer UPI"; whole map holds to the cut |

## s009
Continues: no
Section label: PART 1 · IPO BASICS
Idea: Part 1 opens; then how an IPO works: buyer → post office → payee. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 1 · भाग 1", English "IPO Basics", Hindi "IPO: मतलब, मूल्यवर्ग और commission" with yellow underline, progress "Part 1 of 11 · भाग 1 / 11"; stamp value "01", window icon a small ₹ note.
Component: mail-flow — moulded to 3 stops, no bottom note: "Purchaser / खरीदार" (ink ₹ coin icon), post-office-icon (#sign "Post Office") "Post Office / डाकघर", payee-house-icon "Payee / व्यक्ति या संस्था".
Shots: #title 0.00, #flow 2.10
Layout: #flow: heading "IPO का काम सीधा है" 48 red, y 190–260; stops centred y 560 at x 300, 960, 1620 (icons ~300 wide), labels y 740–830; ipo-card scale 0.4 (₹10) rides above the arrows at y 380–524.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #title readable as the wipe ends; underline draws 0.30 |
| 2.10 | cut | — | #flow: heading; pop stop 1 "Purchaser" (Hindi 2.60) |
| 2.82 | — | — | pop stop 2 Post Office; draw arrow 1 → 2, ipo-card pops above stop 2 at 4.02 |
| 6.22 | — | — | type "Payee" on the card's #name-line |
| 8.52 | — | — | move card toward stop 3 while arrow 2 draws; pop stop 3 at 9.30 |

## s010
Continues: s009
Section label: PART 1 · IPO BASICS
Idea: payee cashes it at the post office; then three terms to keep clear. Framing: wide, still.
Component: key-term — moulded to three red stamp-edged term cards in a row, each with a white meaning card beneath; no exam pill, no chain panel.
Shots: #flow 0.00, #terms 4.86
Layout: #terms: heading "तीन शब्द साफ़ रखिए" 44 Hindi ink y 185–250; term stamps x 100–640, 690–1230, 1280–1820, y 280–560 (term Inter bold 64 white, Hindi 40 pale yellow); meaning cards same x, y 600–980 (Hindi 38 ink).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s009 end; card reaches the payee house by 0.66 |
| 2.06 | — | — | draw dashed arrow under the row from Payee back to Post Office |
| 3.38 | — | — | pop green pill "पैसा" under Post Office |
| 4.86 | cut | — | #terms: words heading to 6.36; draw three stamp outlines at 5.20 |
| 7.34 | — | — | card 1 "Purchaser"; "खरीदार" fades 7.84 |

## s011
Continues: s010
Section label: PART 1 · IPO BASICS
Idea: the three terms' meanings, each on its words. Framing: wide, still.
Layout: as s010 #terms.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s010 end; words meaning 1 "जो IPO खरीदता है" |
| 2.52 | — | — | card 2 "Payee"; "पाने वाला" fades 3.02 |
| 4.04 | — | — | words meaning 2 "वो व्यक्ति या संस्था, जिसे रकम मिलनी है" to 7.76 |
| 8.82 | — | — | card 3 "Commission"; "कमीशन" fades 9.32 |
| 9.70 | — | — | words meaning 3 "IPO जारी करने का charge" to 12.30 |

## s012
Continues: s011
Section label: PART 1 · IPO BASICS
Idea: commission is separate from the payee's money; then the question: IPO vs money order. Framing: wide, still.
Component: compare-cards — question line only in Hindi, two white cards; both header bands red (no yellow band), right one envelope-coloured with red text.
Shots: #terms 0.00, #compare 4.22
Layout: #terms: in meaning card 3, a second line (y 860–930) "payee की रकम से अलग" on a soft yellow band. #compare: question "IPO और money order में फर्क?" 48 Hindi y 190–260; cards x 120–900 and 1020–1800, y 300–960; bands y 300–440: "IPO" / "Indian Postal Order", "Money Order" / "मनी ऑर्डर"; VS disc x 935–985.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s011 end; pulse card 3 "Commission" |
| 0.68 | — | — | words "payee की रकम से अलग" to 2.70; highlight band 2.70 |
| 4.22 | cut | — | #compare: words question; left card with "IPO" band |
| 5.22 | — | — | right card "Money Order" band (Hindi 5.72), VS disc |

## s013
Continues: s012
Section label: PART 1 · IPO BASICS
Idea: who moves the money: in an IPO the buyer sends it; in a money order the Post Office pays. Framing: wide, still.
Layout: as s012 #compare. Left card body: payee-house-icon scale 0.45 (x 360–500, y 470–600) and below it "खरीदार खुद instrument को payee तक भेजता है" 40 Hindi, x 160–860, y 640–900. Right card: post-office-icon scale 0.45 (#sign "Post Office") and "Post Office खुद रकम का payment करवाता है" 40 Hindi, x 1060–1760.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s012 end (question, two cards) |
| 1.32 | — | — | words left line to 4.92; pop payee-house-icon at 3.66 |
| 6.70 | — | — | pop post-office-icon; words right line to 10.38 |

## s014
Continues: no
Section label: PART 1 · IPO BASICS
Idea: no interest on an IPO (payment tool, not a deposit); then the four denominations. In: cut. Framing: wide, still.
Component: myth-fact — moulded to two rows, no pills: green tick row and slate struck row.
Component: compare-table — 3 columns, 4 rows, header "IPO मूल्य | Commission / कमीशन | कीमत"; rows empty until said.
Shots: #interest 0.00, #denoms 7.32
Layout: #interest: ipo-card scale 0.75 (₹10) x 120–660, y 280–550; "कोई ब्याज नहीं" Hindi bold 72 ink x 760–1800, y 340–440; row A (green) "✓ payment का साधन" 48, y 620–740; row B (slate) "जमा scheme" + slate cross, y 800–920. #denoms: title "Denominations" Inter bold 52 red + "मूल्यवर्ग" 36 grey, x 160, y 180–300; table x 160–1500, y 320–960 (header 110, rows ~130, values Inter 60); source-postmark (s015) x 1540–1800, y 700–960.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | ipo-card on screen |
| 1.30 | — | — | write "कोई ब्याज नहीं" |
| 3.30 | — | — | words row A, green tick draws 4.44 |
| 5.14 | — | — | write row B "जमा scheme"; strike + slate cross 6.40 |
| 7.32 | cut | — | #denoms: table card + header row; title "Denominations" 8.54, Hindi 9.04 |
| 10.62 | — | — | pop grey chip "4 मूल्यवर्ग" right of the title |

## s015
Continues: s014
Section label: PART 1 · IPO BASICS
Idea: the four values, then their commissions. Framing: wide, still.
Layout: as s014 #denoms. Postmark arc-top "PO REGULATIONS 2024", arc-bottom "SCHEDULE V".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s014 end; pop row 1 "₹10" |
| 1.10 | — | — | pop "₹20"; "₹50" 2.06; "₹100" 3.12 |
| 4.20 | — | — | stamp source-postmark |
| 6.10 | — | — | highlight header "Commission" |
| 6.78 | — | — | pop "₹1"; "₹2" 8.08; "₹5" 9.26; "₹10" 10.22 |

## s016
Continues: s015
Section label: PART 1 · IPO BASICS
Idea: commission = one tenth of the value, so ₹10 costs ₹11. Framing: wide, still.
Layout: as s015; #tenth yellow-band chip "Commission = मूल्य का 1/10" (Hindi 40) in the title row, x 760–1480, y 200–280.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s015 end: values and commissions filled |
| 4.18 | — | — | pop #tenth |
| 5.82 | — | — | highlight row 1 |
| 7.06 | — | — | write "₹11" in row 1 कीमत |

## s017
Continues: s016
Section label: PART 1 · IPO BASICS
Idea: ₹100 costs ₹110; the full table; then the trap: the ₹50 IPO pays ₹50. Framing: wide, still.
Layout: as s016; #trap green pill "Payee को: ₹50 ही" (Hindi 44 white on green) replaces #tenth in the title row.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s016 end, row 1 highlighted |
| 0.34 | — | — | highlight moves to row 4; write "₹110" 1.50 |
| 3.68 | — | — | write "₹22" then "₹55" (0.3 apart); highlight clears 4.52, full table holds |
| 9.35 | — | — | highlight row 3 |
| 12.27 | — | — | swap #tenth → #trap "Payee को: ₹50 ही" |

## s018
Continues: s017
Section label: PART 1 · IPO BASICS
Idea: not ₹55, because the buyer pays commission separately; then the offices that sell and pay IPOs. Framing: push-in 8 % on #trap at 0.00, returns to wide by 4.50.
Shots: #table 0.00, #offices 6.88
Layout: #table: slate "₹55" (Inter 48) right of #trap, x 1220–1360. #offices: heading "IPO बेचने और payment के regular offices" 44 Hindi y 185–250; post-office-icon #sign "HO" x 300–660, y 290–590 and #sign "SO" x 1260–1620; labels y 610–700 ("Head Post Office" / "प्रधान डाकघर", "Sub Post Office" / "उप डाकघर"); lower envelope band y 760–960.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | push-in 8 % on #trap | — | s017 end; write slate "₹55" |
| 0.44 | — | — | strike "₹55" + slate cross |
| 1.62 | — | — | highlight Commission cell "₹5" in row 3 |
| 4.50 | back to wide | — | hold |
| 6.88 | cut | — | #offices: words heading to 10.64 |

## s019
Continues: s018
Section label: PART 1 · IPO BASICS
Idea: HO and SO; bought with cash or cheque. Framing: wide, still.
Layout: as s018 #offices; band: left "cash से भी" 44 Hindi + green tick x 200–800; right cheque-leaf scale 0.6 x 1000–1300 and "cheque से भी" + green tick x 1340–1760.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen; pop HO icon + label (Hindi 0.50) |
| 1.70 | — | — | pop SO icon + label (Hindi 2.20) |
| 4.28 | — | — | write "cash से भी", tick 5.38 |
| 7.22 | — | — | pop cheque-leaf; write "cheque से भी", tick 7.74 |

## s020
Continues: no
Section label: PART 1 · IPO BASICS
Idea: broken amount: any sum between printed values, e.g. ₹18, made up with unused stamps. In: cut. Framing: wide, still.
Component: key-term — just the stamp card and meaning line.
Layout: left: red stamp card x 120–820, y 220–480: "Broken amount" Inter bold 64 white, "बीच की रकम" 40 pale yellow; meaning "छपे मूल्यवर्गों के बीच की कोई रकम" 40 Hindi x 120–820, y 520–640; yellow-band pill "जैसे ₹18" y 680–760. Right: ipo-card scale 0.8 (₹10) x 1120–1696, y 260–548; two postage-stamp-tiles scale 0.6 (blank values) on #stamp-area; caption "unused postage stamps लगाकर" 40 Hindi x 1000–1800, y 640–720.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card "Broken amount" + ipo-card on screen; Hindi fades 0.50 |
| 1.52 | — | — | words meaning line to 5.04 |
| 6.40 | — | — | pop "जैसे ₹18" |
| 11.94 | — | — | place tile 1, then tile 2 (0.3 later) on #stamp-area |
| 12.42 | — | — | words caption to 14.30 |

## s021
Continues: no
Section label: PART 1 · IPO BASICS
Idea: four conditions, all applying together; condition 1: at most 4 stamps. In: cut. Framing: wide, still.
Layout: white checklist card x 120–1360, y 190–990; title "चार शर्तें · चारों एक साथ" 48 Hindi red, y 220–300, postage-stamp-tile scale 0.6 at its left; four rows y 340–480, 500–640, 660–800, 820–960, each Hindi 44 with an empty tick circle at left. source-postmark scale 0.9 x 1440–1710, y 560–830, arc-top "PO REGULATIONS 2024", arc-bottom "SCHEDULE V".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | checklist card, stamp tile and four empty tick circles |
| 0.38 | — | — | write "चार शर्तें" |
| 2.18 | — | — | write "· चारों एक साथ"; highlight "एक साथ" 3.56 |
| 4.64 | — | — | stamp source-postmark |
| 7.64 | — | — | write row 1 "4 stamps तक"; green tick 8.06 |

## s022
Continues: s021
Section label: PART 1 · IPO BASICS
Idea: conditions 2 and 3: stamps up to ₹9; total up to ₹100. Framing: wide, still.
Layout: as s021.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s021 end, row 1 ticked |
| 1.82 | — | — | write row 2 "Stamps ₹9 तक"; green tick 3.60 |
| 5.32 | — | — | write row 3 "कुल ₹100 तक" (₹100 lands 6.60); green tick 8.14 |

## s023
Continues: s022
Section label: PART 1 · IPO BASICS
Idea: condition 4: front side; back only if space runs short. Framing: wide, still.
Layout: as s021; row 4 may wrap to two lines inside its row.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s022 end, rows 1–3 ticked |
| 1.92 | — | — | write row 4 "सामने लगाएँ;" |
| 3.92 | — | — | words "पीछे तभी जब जगह कम" to 7.38; green tick 7.38 |
| 9.27 | — | — | pulse all four ticks together |

## s024
Continues: no
Section label: PART 1 · IPO BASICS
Idea: three cases; case 1: ₹10 + ₹8 = ₹18 is allowed. In: cut. Framing: wide, still.
Layout: heading "तीन examples" 44 Hindi y 185–250. Left: ipo-card scale 0.75 (₹10) x 120–660, y 330–600; postage-stamp-tiles go on #stamp-area; #tag yellow-band tag under the card y 640–720 (Hindi 40). Right: three white case rows x 760–1800: y 280–480, 520–720, 760–960; amounts Inter bold 56, notes Hindi 36 grey beneath.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, ipo-card (₹10); write row 1 "₹10 +" |
| 2.00 | — | — | place tile 1 (value "₹8"); write "₹8" in row 1; #tag "Stamps: ₹8" |
| 5.22 | — | — | write "= ₹18" |
| 7.10 | — | — | green tick on row 1, row border turns green |
| 8.65 | — | — | write grey note "बशर्ते 4 stamps तक" under row 1 |

## s025
Continues: s024
Section label: PART 1 · IPO BASICS
Idea: case 2: ₹10 of stamps fails the ₹9 limit; case 3: ₹100 + ₹1 fails the ₹100 limit. Framing: wide, still.
Layout: as s024.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s024 end; write row 2 "₹10 के stamps" |
| 2.15 | — | — | place tile 2 (blank value); swap tile 1 value to blank; swap #tag → "Stamps: कुल ₹10" |
| 4.19 | — | — | strike row 2 text + slate cross; write "(₹9 सीमा)" 5.21, highlight "₹9" |
| 8.10 | — | — | swap card value ₹10 → ₹100; tile 2 out; write row 3 "₹100 +" |
| 9.71 | — | — | swap tile 1 value → "₹1", #tag → "Stamp: ₹1"; write "₹1" in row 3 |
| 11.54 | — | — | strike row 3 + slate cross |

## s026
Continues: s025
Section label: PART 1 · IPO BASICS
Idea: case 3 breaks the ₹100 total limit; all three cases hold. Framing: wide, still.
Layout: as s025.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s025 end: rows 1–3, row 3 struck |
| 0.81 | — | — | write "(₹100 सीमा)" in row 3, highlight "₹100" |
## s027
Continues: no
Section label: PART 2 · FILLING AND PAYMENT
Idea: Part 2 opens; then the payee's name must be written on the IPO, in English or any Eighth Schedule language. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 2 · भाग 2", title "Filling and Payment", Hindi "IPO भरना, crossing और payment" (yellow underline), progress "Part 2 of 11 · भाग 2 / 11", stamp value "02" with a small ipo-card outline drawn in its window.
Layout: #title fills x 120–1800, y 200–960. #card: ipo-card scale 1.8 (x 312–1608, y 190–838), counterfoil attached, band "INDIAN POSTAL ORDER", value "₹10"; pill row y 870–990: #eng x 312–760, #sched x 820–1608.
Shots: #title 0.00, #card 2.50
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter-title stamp, kicker, titles on screen |
| 0.40 | — | — | draw yellow underline under Hindi title |
| 2.50 | wide | — | cut to #card: ipo-card in place |
| 3.52 | — | — | highlight #name-line (yellow band); write "Payee का नाम" on it in grey |
| 5.88 | — | — | pop #eng "English" (Inter bold 44) |
| 10.10 | — | — | pop #sched "Eighth Schedule" bold 44, "आठवीं अनुसूची की कोई भी भाषा" (34) fades in beneath at 10.60 |

## s028
Continues: s027
Section label: PART 2 · FILLING AND PAYMENT
Idea: payee name vs payment office: name compulsory, office only recommended, as protection against loss or theft. In: cut. Framing: wide, still.
Layout: #namecard sub-shot: ipo-card scale 1.3 top centre (x 492–1428, y 180–648), name-line yellow, office-line plain; #payee card x 160–940, y 700–960 (white, green-edged); #office card x 980–1760, y 700–960 (white, grey-edged); #protect line inside #office card bottom.
Shots: #hold 0.00, #namecard 1.20
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s027 end state held (card, name line, pills) |
| 1.20 | wide | — | cut to #namecard: ipo-card; #payee card "Payee का नाम" (Hindi 40) with green pill "compulsory" (what s027 just said) |
| 1.30 | — | — | highlight #office-line (soft yellow); pop #office card "Payment office" (Inter bold 44) |
| 3.62 | — | — | grey pill "recommended" types in; "सलाह, ज़रूरी नहीं" (34, grey) fades in beneath at 5.00 |
| 7.62 | — | — | write #protect "खोने या चोरी से बचाव" (36, grey) |

## s029
Continues: s028
Section label: PART 2 · FILLING AND PAYMENT
Idea: fix the difference (compulsory vs recommended); then: what if the purchaser doesn't know the payee's office? In: cut. Framing: wide, still.
Layout: #town sub-shot: #q heading y 190–270 x 120–1800 (Hindi 48, red); ipo-card scale 1.2 left (x 120–984, y 300–732), office-line highlighted; right x 1060–1800 kept empty for s030's offices.
Shots: #diff 0.00, #town 7.40
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | Name card as s028 ended |
| 0.22 | — | — | pulse both #payee and #office cards |
| 3.42 | — | — | pulse green "compulsory" pill; underline it in green (one annotation) |
| 5.82 | — | — | pulse grey "recommended" pill |
| 7.40 | wide | — | cut to #town: ipo-card with #office-line highlighted soft yellow |
| 7.66 | — | — | write #q "Payee का office पक्का पता न हो?" |

## s030
Continues: s029
Section label: PART 2 · FILLING AND PAYMENT
Idea: write the town, village or district instead; then any Head or Sub Post Office there pays. In: cut. Framing: wide, still.
Layout: as s029 #town. On #office-line text in amber (added) Hindi 36. Right group #offices x 1060–1800: grey label "वहाँ का कोई भी" y 330–390; post-office-icon scale 0.8 "HO" (x 1080–1368, y 420–660) and "SO" (x 1480–1768, y 420–660), each with term beneath "Head Post Office / प्रधान डाकघर", "Sub Post Office / उप डाकघर" (Inter 32 / Hindi 32) y 680–780.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | question heading + ipo-card held |
| 0.70 | — | — | write "town" on #office-line |
| 1.46 | — | — | write " / गाँव" |
| 2.70 | — | — | write " / district" |
| 5.72 | — | — | fade in label "वहाँ का कोई भी" |
| 6.30 | — | — | pop post-office-icon, write "HO" on #sign; term beneath |
| 7.28 | — | — | pop second post-office-icon, write "SO" on #sign; term beneath |

## s031
Continues: s030
Section label: PART 2 · FILLING AND PAYMENT
Idea: that office pays; then the counterfoil: the purchaser fills it and tears it off. In: cut. Framing: wide, still.
Layout: #counterfoil sub-shot: ipo-card scale 1.6 (x 384–1536, y 190–766), counterfoil attached; term label #cf-term below the counterfoil x 120–600, y 800–990.
Shots: #pay 0.00, #counterfoil 2.30
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s030 end state (card, HO, SO) |
| 0.68 | — | — | draw green arrow from the card to the two offices; pop green pill "payment ✓" under the icons y 820–900 |
| 2.30 | wide | — | cut to #counterfoil: big ipo-card, ₹10, name line |
| 3.89 | — | — | highlight #counterfoil (yellow band); write #cf-term "Counterfoil" (Inter bold 44), "प्रतिपर्ण" (34) fades in beneath at 4.40 |
| 6.75 | — | — | the counterfoil's three grey lines draw darker, as if filled (no readable words) |
| 8.39 | — | — | draw #tear-line darker; move #counterfoil 180 px left (torn off, gap shows); #cf-term moves with it |

## s032
Continues: s031
Section label: PART 2 · FILLING AND PAYMENT
Idea: the purchaser keeps the counterfoil; it identifies the IPO in an enquiry, but holding it gives no right to compensation. In: cut. Framing: wide, still.
Layout: as s031 end (counterfoil off, x 204–476). Under #cf-term: grey "खरीदार के पास" (34). Right lines x 700–1800: #enq y 800–890, #comp y 900–990 (Hindi 40).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | card body + torn-off counterfoil + term |
| 0.90 | — | — | fade in "खरीदार के पास" under the term |
| 2.40 | — | — | write #enq "Enquiry:" (Inter bold) |
| 7.02 | — | — | type " counterfoil से IPO की पहचान" after it; pulse #counterfoil |
| 8.92 | — | — | write #comp "सिर्फ counterfoil → compensation" |
| 12.46 | — | — | strike #comp in slate, slate cross at its end; color line to slate |
| 13.20 | — | — | hold |

## s033
Continues: no
Section label: PART 2 · FILLING AND PAYMENT
Idea: paying an uncrossed IPO: the official checks three things. In: cut. Framing: wide, still.
Component: step-list — three numbered rows, each ticking green as said; no step icons.
Layout: #head y 190–330 x 120–1800: "Uncrossed IPO" (Inter bold 52), "बिना crossing वाला IPO" (36) beneath; grey "Payment से पहले, postal official तीन चीज़ें जाँचता है" (36) to its right. Left ipo-card scale 1.1, no crossing, counterfoil off (x 120–912, y 380–776). Right list x 1000–1800, rows y 380–540, 560–720, 740–900 (Hindi 44).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | ipo-card on screen |
| 0.24 | — | — | write "Uncrossed IPO"; Hindi fades in at 0.80 |
| 5.50 | — | — | fade in grey line "…तीन चीज़ें जाँचता है" |
| 8.34 | — | — | pop row "1  IPO के विवरण" + green tick |
| 9.72 | — | — | pop row "2  Currency period" (bold) with "चलन अवधि" beneath + green tick |
| 12.58 | — | — | pop row "3  ज़रूरी receipt" + green tick |

## s034
Continues: no
Section label: PART 2 · FILLING AND PAYMENT
Idea: the payee's name must be written; a blank name means no payment, whoever brings it. In: cut. Framing: wide; push-in 6 % on #name-line at 4.12, returns by 7.0.
Layout: ipo-card scale 1.6 (x 384–1536, y 190–766), name line empty. #need y 800–880 centre (Hindi 44); #no stamp slate ring right of card x 1560–1800, y 420–660; #anyone y 900–980 (grey 36).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | ipo-card with blank name line |
| 0.62 | — | — | highlight #name-line yellow; write #need "Payee का नाम IPO के अंदर लिखा हो" |
| 4.12 | push-in 6 % on #name-line | — | pulse empty #name-line; write grey "नाम खाली" on it |
| 5.80 | — | — | stamp #no: slate round stamp "payment नहीं" with slate cross |
| 7.00 | returns wide | — | — |
| 7.54 | — | — | fade in #anyone "चाहे कोई भी लेकर आए" |

## s035
Continues: no
Section label: PART 2 · FILLING AND PAYMENT
Idea: Government and semi-government offices receiving many IPOs may take payment by book adjustment, for crossed and uncrossed IPOs. In: cut. Framing: wide, still.
Component: key-term — red stamp-edged card "Book adjustment" / "खाता समायोजन"; drop exam pill and chain; meaning card used in s036.
Layout: left #who x 120–900, y 190–330: "Government / semi-government offices" (Inter bold 40), "सरकारी / अर्ध-सरकारी कार्यालय" (34). #stack: four ipo-cards scale 0.8 fanned, x 160–880, y 380–860. Right: #term x 1000–1780, y 190–430; #chips y 460–560 ("crossed ✓" x 1000–1370, "uncrossed ✓" x 1410–1780); y 600–960 left free for s036.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | one ipo-card on the left |
| 0.20 | — | — | write #who; Hindi fades in at 1.60 |
| 3.94 | — | — | pop three more ipo-cards fanned behind it (#stack) |
| 5.82 | — | — | pop #term "Book adjustment"; Hindi fades in at 6.30 |
| 8.64 | — | — | pop green chip "crossed IPO ✓" |
| 10.80 | — | — | pop green chip "uncrossed IPO ✓" |

## s036
Continues: s035
Section label: PART 2 · FILLING AND PAYMENT
Idea: book adjustment means no separate cash payment per IPO; the amount settles through set account entries. In: cut. Framing: wide, still.
Layout: as s035; #meaning white card x 1000–1780, y 600–960, two lines (Hindi 40).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s035 end state |
| 0.64 | — | — | pulse #term; #meaning card grows in |
| 3.54 | — | — | write line 1 "हर IPO का अलग cash payment नहीं"; "cash payment" struck in slate at 4.12 |
| 6.38 | — | — | write line 2 "रकम → तय accounts entries से settle" |
| 7.36 | — | — | highlight "settle" (yellow band) |

## s037
Continues: no
Section label: PART 2 · FILLING AND PAYMENT
Idea: crossing: the purchaser crosses the IPO so payment goes through a bank; the payee's name is still required. In: cut. Framing: wide, still.
Layout: #term x 120–520, y 200–330: "Crossing" (Inter bold 52), "रेखांकन" (36). bank-icon scale 0.9 x 160–448, y 480–750, "BANK" on #name-band. ipo-card scale 1.7 (x 556–1780, y 200–812), counterfoil off. #still green pill below card x 556–1780, y 860–970.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | ipo-card on screen |
| 0.16 | — | — | write #term "Crossing"; Hindi fades in at 0.70 |
| 2.64 | — | — | pop bank-icon, write "BANK" |
| 5.92 | — | — | draw two diagonal lines across the card at #crossing (0.8 s, ink) |
| 9.12 | — | — | highlight #name-line yellow |
| 10.54 | — | — | pop #still green pill "Crossed IPO पर भी payee का नाम ज़रूरी" |

## s038
Continues: no
Section label: PART 2 · FILLING AND PAYMENT
Idea: the three crossing rules, rule 1: crossed without a bank name → paid through any bank. In: cut. Framing: wide, still.
Layout: left: crossed ipo-card scale 0.9 (x 120–768, y 220–544); bank-icon scale 0.9 (x 300–588, y 620–890). Right #rules white table card x 860–1800, y 190–990: red header "Crossing के तीन नियम" y 190–280 (Hindi 44 white on red); rows y 300–520, 530–750, 760–980 (Hindi 40, two lines each).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | crossed ipo-card, bank-icon, empty #rules card with header frame |
| 0.00 | — | — | write header "Crossing के तीन नियम" |
| 2.08 | — | — | pop number "1"; highlight row 1 (soft yellow band) |
| 4.36 | — | — | write "बिना bank नाम" |
| 6.52 | — | — | write "→ किसी bank से" |

## s039
Continues: s038
Section label: PART 2 · FILLING AND PAYMENT
Idea: rule 2: a named bank → only that bank; rule 3 begins: a bank presents it with its name. In: cut. Framing: wide, still.
Layout: as s038.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 1 held |
| 1.00 | — | — | highlight moves to row 2; row 1 text holds in ink |
| 2.66 | — | — | write "Bank का नाम" in row 2 |
| 4.76 | — | — | write "→ सिर्फ उसी bank से" |
| 5.34 | — | — | pulse bank-icon |
| 6.94 | — | — | highlight moves to row 3; pop "3" |
| 10.14 | — | — | move bank-icon 60 px toward the ipo-card (the bank brings it) |
| 12.56 | — | — | write "Bank का नाम" in row 3 |

## s040
Continues: s039
Section label: PART 2 · FILLING AND PAYMENT
Idea: rule 3: the bank's name or stamp on it counts as enough receipt; no other receipt needed. In: cut. Framing: wide, still.
Layout: as s039; a small round "BANK" stamp impression (red ink) lands on the ipo-card lower left of the body.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table with rows 1–2, row 3 "Bank का नाम" |
| 1.10 | — | — | write " या stamp"; stamp "BANK" impression on the ipo-card |
| 4.28 | — | — | write "→ काफ़ी receipt" (green) |
| 5.30 | — | — | underline "receipt" in green (one annotation) |
| 8.62 | — | — | fade in grey line under row 3 "और receipt नहीं चाहिए" (32) |

## s041
Continues: no
Section label: PART 2 · FILLING AND PAYMENT
Idea: the biggest trap of the part: a crossed IPO, brought by a bank, with the payee's name blank. In: cut. Framing: wide, still.
Component: exam-trap — keep the red banner only; the two cards become a drawn scene (bank + IPO) and a two-row trap card (s042); the remember bar becomes the option line (s043).
Layout: #banner x 100–1820, y 180–350: "EXAM TRAP · परीक्षा का जाल" kicker, white line (Hindi 40). bank-icon scale 0.7 (x 120–344, y 520–730). ipo-card scale 1.0, crossed, BANK stamp, name line blank (x 380–1100, y 440–800). x 1160–1800 kept for s042; y 870–990 for s043.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | red banner with kicker |
| 1.80 | — | — | pulse warning triangle |
| 2.86 | — | — | pop crossed ipo-card; write banner line "Crossed IPO · bank लाया · payee का नाम खाली" phrase by phrase at 2.86 / 4.44 / 6.96 |
| 4.44 | — | — | slide bank-icon in from left |
| 7.96 | — | — | pulse empty #name-line; write grey "खाली" on it |

## s042
Continues: s041
Section label: PART 2 · FILLING AND PAYMENT
Idea: payment is refused until the name condition is met; a bank stamp can be a receipt, never the payee's name. In: cut. Framing: wide, still.
Layout: as s041; #trap card white x 1160–1800, y 420–840, rows y 440–620 and 650–830 (Inter bold 40 + Hindi 36).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s041 end state |
| 0.70 | — | — | slate cross annotation beside the blank #name-line; grey "payment मना" under the card |
| 4.36 | — | — | pop row 1 "Bank stamp = receipt" |
| 5.26 | — | — | green tick on row 1 |
| 7.18 | — | — | pop row 2 "Bank stamp = payee का नाम" |
| 8.18 | — | — | strike row 2 in slate, slate ✗ |

## s043
Continues: s042
Section label: PART 2 · FILLING AND PAYMENT
Idea: the option "crossing makes a blank-name IPO payable" is wrong; then damaged IPOs: erased or altered. In: cut. Framing: wide, still.
Layout: #option sand bar x 100–1820, y 870–990 (Hindi 40). #damage sub-shot: heading "खराब IPO" (red, Hindi 48) x 120–840, y 190–260; ipo-card scale 1.0 (x 120–840, y 290–650); #kinds chips below card x 120–840, y 690–980 (Hindi 40); right x 900–1800 left for s044's quote.
Shots: #option 0.00, #damage 6.10
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | trap screen as s042 ended |
| 0.58 | — | — | write #option "Option: crossing से blank नाम वाला IPO payable" |
| 5.38 | — | — | strike #option in slate; stamp slate "गलत" at its right |
| 6.10 | wide | — | cut to #damage: ipo-card ₹10, name line filled grey |
| 6.44 | — | — | write heading "खराब IPO" |
| 9.56 | — | — | draw grey eraser smudge over #name-line; pop chip "मिटाया" |
| 11.60 | — | — | swap value "₹10" → "₹50" in amber; pop chip "बदला" |

## s044
Continues: s043
Section label: PART 2 · FILLING AND PAYMENT
Idea: then payment may be refused, also if cut, defaced or torn; the word is "may". In: cut. Framing: wide; push-in 8 % on #may at 10.32, returns by 14.0.
Component: quote-card — narrowed to x 900–1800, y 190–620; one Georgia line "payment may be refused" (56); source "Post Office Regulations 2024, Reg. 164"; source-postmark at its right with "Reg. 164" on #arc-top, "2024" on #arc-bottom; सार panel y 640–780.
Layout: left as s043; chips row 2 y 840–980.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | damaged ipo-card + two chips |
| 0.58 | — | — | quote-card grows in; type "payment may be refused" |
| 2.52 | — | — | fade in source line; stamp source-postmark |
| 3.48 | — | — | draw a cut notch on the card corner; pop chip "कटा" |
| 4.96 | — | — | ink blot drawn on the body; pop chip "बिगाड़ा" |
| 6.98 | — | — | draw torn edge; pop chip "फटा" |
| 10.32 | push-in 8 % on #may | — | highlight "may" (yellow band) |
| 12.24 | — | — | write सार "सार (gist): भुगतान मना किया जा सकता है" (Hindi 36) |
| 14.00 | returns wide | — | — |

## s045
Continues: s044
Section label: PART 2 · FILLING AND PAYMENT
Idea: "may" means not forfeited automatically, nor payment guaranteed; then: no issuing postmaster's stamp or signature. In: cut. Framing: wide, still.
Layout: #may sub-shot = s044 layout + #mean line x 900–1800, y 810–980 (Hindi 40, two lines). #nostamp sub-shot: ipo-card scale 1.6 (x 384–1536, y 190–766), #issue-stamp ring empty; #what line y 800–880 centre (Hindi 40); y 900–990 free for s046.
Shots: #may 0.00, #nostamp 7.20
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | damage screen held |
| 2.64 | — | — | write #mean line 1 "अपने-आप जब्त नहीं" |
| 5.62 | — | — | write line 2 "payment पक्का भी नहीं" |
| 7.20 | wide | — | cut to #nostamp: clean ipo-card, empty #issue-stamp ring |
| 9.38 | — | — | highlight #issue-stamp (yellow ring); write #what "जारी करने वाले postmaster का stamp या signature" |
| 12.04 | — | — | slate cross annotation over the empty ring |

## s046
Continues: s045
Section label: PART 2 · FILLING AND PAYMENT
Idea: then too payment may be refused, and no refund is given. In: cut. Framing: wide, still.
Layout: as s045 #nostamp; pills y 900–990: #refuse x 384–940, #refund x 980–1536 (slate, Hindi 40).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | card with crossed-out empty stamp ring + #what line |
| 1.14 | — | — | pop slate pill "payment मना हो सकता है" |
| 4.48 | — | — | pop slate pill "refund"; strike it in slate, "नहीं" written after it at 5.14 |

## s047
Continues: no
Section label: RECAP · PARTS 1–2
Idea: recap of Parts 1–2: five keywords tick as said, starting with the four denominations. In: fade 0.5. Framing: wide, still.
Component: recap-card — five rows (not three), seal "5", flap title "Parts 1–2 · भाग 1–2"; each row: English term bold 44, Hindi 32 beneath, yellow fact pill right, green tick at far right.
Layout: envelope x 260–1660, y 180–990; flap y 180–300; rows 130 px each from y 320: R1 Denominations, R2 Commission, R3 Broken amount, R4 Payee name, R5 Crossing.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap, "RECAP · दोहराव", title, seal "5" |
| 6.00 | — | — | pop row 1 "Denominations" / "मूल्यवर्ग" |
| 8.72 | — | — | pill types "₹10 · ₹20 · ₹50 · ₹100" in step: ₹10 8.72, ₹20 9.48, ₹50 10.20, ₹100 11.18 |
| 11.60 | — | — | green tick on row 1 |

## s048
Continues: s047
Section label: RECAP · PARTS 1–2
Idea: commission ₹1 to ₹10; the payee gets only the value. In: cut. Framing: wide, still.
Layout: as s047.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, row 1 ticked |
| 0.16 | — | — | pop row 2 "Commission" / "कमीशन" |
| 1.46 | — | — | pill "₹1 – ₹10" |
| 3.42 | — | — | add to pill " · payee को सिर्फ value" (pill grows) |
| 6.58 | — | — | green tick on row 2 |

## s049
Continues: s048
Section label: RECAP · PARTS 1–2
Idea: broken amount limits; the payee's name is always compulsory. In: cut. Framing: wide, still.
Layout: as s047; a small postage-stamp-tile scale 0.5 sits inside row 3 before the term.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked |
| 0.00 | — | — | pop row 3 "Broken amount" / "टूटी रकम" with the stamp tile |
| 1.72 | — | — | pill "4 stamps" |
| 3.12 | — | — | pill adds " · ₹9" |
| 5.80 | — | — | pill adds " · कुल ₹100"; green tick at 6.40 |
| 6.98 | — | — | pop row 4 "Payee name" / "पाने वाले का नाम" |
| 8.32 | — | — | pill "हमेशा ज़रूरी" |

## s050
Continues: s049
Section label: RECAP · PARTS 1–2
Idea: even when a bank brings it; crossed IPO only through a bank, a named bank only through that bank. In: cut. Framing: wide, still.
Layout: as s047; a small bank-icon scale 0.3 inside row 5 before the term.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked, row 4 with pill |
| 1.20 | — | — | row 4 pill adds " · bank लाए तब भी"; green tick at 1.84 |
| 2.02 | — | — | pop row 5 "Crossing" / "रेखांकन" with the bank-icon |
| 3.82 | — | — | pill "सिर्फ bank से" |
| 5.40 | — | — | pill adds " · नाम वाला → उसी bank से" |
| 8.00 | — | — | green tick on row 5; everything holds to the cut |
## s051
Continues: no
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: Part 3 opens; then Currency period = the time inside which an IPO can be presented, and its count does not start from the purchase date. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 3 · भाग 3", title "Currency and Repayment", Hindi "Currency period और repayment" with yellow underline, dots "Part 3 of 11 · भाग 3 / 11"; stamp window: simple ink calendar icon, value "03".
Component: key-term — term card only plus one white meaning card; no exam pill, no chain.
Layout: #chapter: title block x 140–1100, stamp x 1260–1720, y 260–880. #define: red stamp-edged term card x 140–760, y 220–560 ("Currency period" Inter bold 60, "चलन अवधि" 38 beneath); meaning card x 820–1780, y 220–560 (Hindi 40); count row card x 140–1780, y 620–940.
Shots: #chapter 0.00, #define 3.56
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | wipe in on chapter title + stamp already set; underline writes 0.5 |
| 3.56 | wide | — | cut: term card already on; fade #meaning "वो समय, जिसके अंदर IPO payment के लिए दिया जा सकता है" |
| 7.14 | — | — | fade #count-label "इसकी गिनती:" |
| 8.12 | — | — | pop #from-purchase "खरीद की तारीख से" |
| 9.64 | — | — | strike #from-purchase (slate) + slate cross |

## s052
Continues: s051
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: the count starts from the last day of the month of issue; then the three-part currency table. In: cut (continues). Framing: wide, still.
Component: compare-table — two columns "समय | Payment", three rows from the screen notes, no source line (the postmark carries it in s054); yellow band moves row to row.
Layout: #define as s051; month-end line card x 140–1780, y 780–940 under the struck line. #table: heading "Currency period · तीन हिस्से" y 180–250; table card x 140–1340, y 280–820, rows 160 tall, Hindi 40, terms Inter bold 42.
Shots: #define 0.00, #table 5.25
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s051 end state: struck "खरीद की तारीख से" |
| 1.30 | — | — | pop #month-end "जारी होने वाले महीने के आखिरी दिन से" (green) |
| 3.60 | — | — | underline "आखिरी दिन" (yellow, hand-drawn) |
| 5.25 | wide | — | cut: heading + table card with header row "समय · Payment" |
| 7.67 | — | — | pop #r1 left "24 महीने तक"; highlight #r1 |
| 8.81 | — | — | fade #r1 right "बिना second commission" |

## s053
Continues: s052
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: rows two and three of the currency table: 24–36 months with second commission; after 36 months forfeited (जब्त). In: cut (continues). Framing: wide, still.
Layout: as s052 #table; rows 2–3 fill y 440–820.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table with heading, header row, #r1 highlighted |
| 0.00 | — | — | pop #r2 left "24 से 36 महीने"; highlight moves to #r2 |
| 3.77 | — | — | fade #r2 right "second commission के साथ" |
| 5.86 | — | — | pop #r3 left "36 महीने के बाद"; highlight moves to #r3 |
| 8.53 | — | — | pop #r3 right "Forfeited" (Inter bold) |
| 10.13 | — | — | fade "जब्त" beneath "Forfeited" |

## s054
Continues: s053
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: forfeited = no payment; second commission is at the Schedule rate, e.g. ₹5 on a ₹50 IPO. In: cut (continues). Framing: wide; push-in 6 % on #chip at 9.13, returns before the cut.
Layout: table x 140–1340 as before; source-postmark x 1420–1720, y 200–500; stamp-edged chip x 1380–1780, y 560–800.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | full table, #r3 highlighted |
| 0.67 | — | — | fade "· payment नहीं" after "जब्त" in #r3 |
| 3.81 | — | — | stamp source-postmark, arcs "POST OFFICE REGULATIONS 2024" / "SCHEDULE V" |
| 6.43 | — | — | pop #chip heading "Second commission" with "दूसरा commission" beneath |
| 7.19 | — | — | fade "₹50 के IPO पर" in #chip |
| 9.13 | push-in 6 % on #chip | — | pop "₹5" big in chip; pulse |
| 9.90 | return wide | — | hold |

## s055
Continues: no
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: second commission is paid by postage stamps on the back of the IPO, or by cash receipt; then "an example" opens the timeline. In: cut. Framing: wide, still.
Layout: #pay: heading "Second commission कैसे दें?" y 180–250; left card x 140–860, y 300–900: a plain white perforated panel drawn in the scene labelled "IPO का पिछला हिस्सा" with postage-stamp-tile (scale 1.4, value blank) placed on it; "या" centre x 960; right card x 1060–1780: a drawn white receipt slip "Cash receipt" (Inter bold) with "नकद रसीद" beneath. #example: heading "उदाहरण: गिनती" y 180–250, red-dotted cream track x 160–1760 at y 540.
Shots: #pay 0.00, #example 6.89
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on; left panel drawn |
| 1.50 | — | — | fade label "IPO के पीछे" under panel |
| 2.54 | — | — | pop postage-stamp-tile onto the panel; fade "postage stamp लगाकर" |
| 4.98 | — | — | pop "या" |
| 5.50 | — | — | slide receipt card from right |
| 6.89 | wide | — | cut: heading; draw #track 0.8 |

## s056
Continues: s055
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: IPO issued 10 Jan 2026; count starts 31 Jan 2026. In: cut (continues). Framing: wide, still.
Component: timeline — five points (not four), labels alternating: below track P1 (x 100–380), P3 (x 760–1080), P5 (x 1500–1800); above track P2 (x 400–720), P4 (x 1110–1470); dates Inter 36, Hindi 36; segments fill as reached; title only, no end band (that space y 870–980 waits for the s058 pin).
Layout: track x 160–1760 at y 540; dots P1 240, P2 560, P3 920, P4 1290, P5 1660; above labels y 300–490, below y 590–800.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + empty track |
| 2.10 | — | — | pop #p1 dot + date "10 Jan 2026" |
| 4.94 | — | — | fade "जारी" under the date |
| 5.68 | — | — | grow segment P1→P2; fade #p2 label "गिनती शुरू" |
| 7.16 | — | — | pop #p2 dot + date "31 Jan 2026"; highlight #p2 (yellow, key point) |

## s057
Continues: s056
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: to 31 Jan 2028 without second commission; 1 Feb 2028 to 31 Jan 2029 next. In: cut (continues). Framing: wide, still.
Layout: as s056.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | P1, P2 on; P2 yellow |
| 0.00 | — | — | grow segment P2→P3 (green); pop #p3 date "31 Jan 2028 तक" |
| 3.64 | — | — | fade #p3 line "बिना second commission" |
| 5.60 | — | — | grow segment P3→P4; pop #p4 date line 1 "1 Feb 2028 –" |
| 8.00 | — | — | fade #p4 date line 2 "31 Jan 2029" |

## s058
Continues: s057
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: second commission in that year; from 1 Feb 2029 forfeited; then a second IPO issued 25 Jan 2026. In: cut (continues). Framing: wide, still.
Layout: as s056; pin dot on the track at x 390 with a leader line down to band x 160–1760, y 870–980.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | P1–P4 dates on |
| 0.00 | — | — | fade #p4 line "second commission" |
| 2.66 | — | — | grow segment P4→P5; pop #p5 date "1 Feb 2029 से" |
| 4.74 | — | — | fade small grey "36 महीने पार" under the date |
| 7.28 | — | — | pop "Forfeited" (Inter bold) in #p5 |
| 7.80 | — | — | fade "जब्त" beneath |
| 11.06 | — | — | pop #pin (yellow) at x 390; draw leader; fade band text "25 Jan 2026 जारी" |

## s059
Continues: s058
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: that IPO's count also starts 31 Jan; then Encashment (payee is paid) vs Repayment (unused IPO's amount back to the buyer). In: cut (continues). Framing: wide, still.
Component: compare-cards — two cards, no VS disc, no takeaway; left red band "Encashment" / "भुनाना", right yellow band "Repayment" / "वापसी भुगतान"; one Hindi line each with a small ink arrow (left card arrow points right to "payee", right card arrow points left to "खरीदार").
Layout: #timeline as s058; #compare: heading "अब Repayment" y 180–250; cards x 140–900 and x 1020–1780, y 290–900; terms Inter bold 60, Hindi 40.
Shots: #timeline 0.00, #compare 3.78
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | full timeline + pin band |
| 1.60 | — | — | draw arrow pin→P2; fade "→ गिनती वही 31 Jan 2026" in band (amber) |
| 3.78 | wide | — | cut: heading "अब Repayment" |
| 5.11 | — | — | pop left card "Encashment" + "भुनाना" |
| 6.16 | — | — | fade "payee को पैसा मिलता है" + arrow right |
| 8.25 | — | — | pop right card "Repayment" + "वापसी भुगतान" |
| 9.26 | — | — | fade "बिना इस्तेमाल हुए IPO की रकम" |

## s060
Continues: s059
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: the amount returns to the buyer; for it the buyer brings the IPO and its counterfoil to the same post office. In: cut (continues). Framing: wide, still.
Layout: #compare as s059. #need: heading "Repayment के लिए" y 180–250; ipo-card (₹10, counterfoil attached, no crossing) scale 1.0 at x 140–860, y 330–690; labels under it y 720–800; arrow x 900–1260 at y 510; post-office-icon (sign "Post Office") x 1300–1660, y 360–660; office label group y 690–860.
Shots: #compare 0.00, #need 2.33
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards on |
| 0.51 | — | — | fade right card line 2 "→ खरीदार को लौटती है" + arrow left |
| 2.33 | wide | — | cut: heading; ipo-card already on |
| 3.77 | — | — | pulse #body; fade label "IPO" under body |
| 5.24 | — | — | pulse #counterfoil; fade "Counterfoil" + "प्रतिपर्ण" under strip |
| 6.31 | — | — | underline both labels (yellow, hand-drawn): "दोनों" |
| 8.33 | — | — | draw arrow; draw post-office-icon |
| 8.57 | — | — | pop office label "उसी post office" |

## s061
Continues: s060
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: the office it was bought from; repayment is also counted from month-end; within 24 months the full value. In: cut (continues). Framing: wide, still.
Component: compare-table — repayment table: header line, two rows, then a slate line (s062).
Layout: #need as s060. #repay: heading "Repayment" (Inter bold 52) y 180–250; count line y 270–330 (Hindi 38); table card x 140–1780, y 360–760, rows 180 tall; slate line card x 140–1780, y 800–960.
Shots: #need 0.00, #repay 2.61
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | card + arrow + office |
| 0.89 | — | — | fade "(जहाँ से IPO खरीदा था)" under "उसी post office" |
| 2.61 | wide | — | cut: heading "Repayment" |
| 4.32 | — | — | fade count line "गिनती: जारी होने वाले महीने का आखिरी दिन" |
| 6.44 | — | — | highlight "आखिरी दिन" |
| 8.40 | — | — | pop #r1 left "24 महीने के अंदर"; highlight #r1 |
| 10.35 | — | — | fade #r1 right "पूरी value" |

## s062
Continues: s061
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: without second commission; 24–36 months with second commission; the original commission never comes back. In: cut (continues). Framing: wide, still.
Layout: as s061 #repay.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, count line, #r1 |
| 0.00 | — | — | fade "· बिना second commission" after "पूरी value" |
| 2.12 | — | — | pop #r2 left "24 से 36 महीने"; highlight moves to #r2 |
| 5.54 | — | — | fade #r2 right "second commission देकर" |
| 7.49 | — | — | pop slate line card: "Original commission" (Inter bold) with "पहली बार दिया गया commission" beneath |
| 9.50 | — | — | fade "→ कभी वापस नहीं" (slate) |
| 10.57 | — | — | draw slate cross at the line's right end |

## s063
Continues: no
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: crossed IPO repayment: buyer cancels the crossing by writing "please pay cash" on the front with initials. In: cut. Framing: wide, still.
Component: step-list — three steps, no closing chip.
Layout: heading "Crossed IPO की repayment" y 180–250; ipo-card (₹10, counterfoil attached, two crossing lines already drawn) scale 1.1 at x 120–912, y 320–716; steps x 1000–1780, y 300–940, each 190 tall, Hindi 38.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + crossed ipo-card |
| 2.68 | — | — | fade grey "एक कदम और" under heading |
| 3.74 | — | — | pop #step1 "खरीदार: पहले crossing cancel" |
| 5.46 | — | — | color crossing lines → slate |
| 7.26 | — | — | pop #step2 "सामने लिखे: 'please pay cash'" |
| 8.14 | — | — | write "please pay cash" on #body between the lines (ink, dur 1.0) |
| 9.90 | — | — | pop #step3 "साथ में अपने initials" |
| 11.04 | — | — | write initials scribble beside the words (no real name) |

## s064
Continues: no
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: this is only the buyer's repayment step; a payee cannot take cash on a crossed IPO by writing the same words. In: cut. Framing: wide, still.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल", line "'please pay cash' सिर्फ खरीदार की repayment के लिए"; left card (buyer) green tick, right card (trap, yellow border) struck in slate; stamps carry no numbers (drop them); no remember bar.
Layout: banner x 120–1800, y 180–400; left card x 140–900, right card x 1020–1780, y 450–940; Hindi 40.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | banner with label on |
| 0.24 | — | — | fade banner line |
| 0.52 | — | — | pop left card "खरीदार" / "Repayment" |
| 2.30 | — | — | draw green tick on left card |
| 3.30 | — | — | pop right card "Payee" |
| 3.94 | — | — | fade "यही शब्द लिखकर crossed IPO का cash payment" |
| 7.66 | — | — | strike right card line (slate) + slate cross |

## s065
Continues: no
Section label: PART 3 · CURRENCY AND REPAYMENT
Idea: once the payee is paid, the Post Office is not responsible for any further claim on that IPO. In: cut. Framing: wide; push-in 6 % on #fact at 8.47, returns before the cut.
Layout: label "Payee को payment" y 200–260 over the card; ipo-card (₹10, counterfoil hidden, no crossing) scale 1.0 at x 140–860, y 300–660; green round tick mark on #issue-stamp area; fact card (white, stamp edge) x 960–1780, y 300–860, Hindi 44.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | ipo-card on |
| 0.97 | — | — | fade grey "और एक बात" above fact card area |
| 1.55 | — | — | pop label "Payee को payment" |
| 3.09 | — | — | draw green tick ring on the card + "हो गया" (green) |
| 5.45 | — | — | pop fact card "Post Office" (Inter bold) + "उस IPO पर आगे किसी claim के लिए" |
| 7.83 | — | — | fade "ज़िम्मेदार नहीं" (big) |
| 8.47 | push-in 6 % on #fact | — | highlight "ज़िम्मेदार नहीं"; return wide by 9.3 |

## s066
Continues: no
Section label: PART 4 · LOST IPO AND RECORDS
Idea: Part 4 opens; a lost, misdelivered or destroyed IPO is a separate matter, not repayment of an IPO in hand. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — "PART 4 · भाग 4", title "Lost IPO and Records", Hindi "खोया IPO और records", dots "Part 4 of 11 · भाग 4 / 11"; subtitle replaced by three chips; stamp icon: magnifier, value "04".
Layout: #chapter: title x 140–1100, chips row y 760–860, stamp x 1260–1720. #diff: left card x 140–860, right card x 1060–1780, y 240–900; "≠" slate at x 960, y 560; left card holds ipo-card scale 0.6 at 40 % (dashed outline), right card ipo-card scale 0.6 solid (counterfoil attached).
Shots: #chapter 0.00, #diff 5.41
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | wipe in on chapter title + stamp |
| 0.47 | — | — | pop chip "खोया" |
| 1.05 | — | — | pop chip "गलत जगह पहुँचा" |
| 3.59 | — | — | pop chip "नष्ट" |
| 5.41 | wide | — | cut: left card with faded IPO + "खोया · गलत जगह · नष्ट IPO" |
| 6.09 | — | — | fade "→ अलग मामला" |
| 8.05 | — | — | pop right card, "हाथ में मौजूद IPO" |
| 10.15 | — | — | fade "→ Repayment" |
| 10.86 | — | — | pop "≠" (slate) |

## s067
Continues: no
Section label: PART 4 · LOST IPO AND RECORDS
Idea: showing only the counterfoil does not get the buyer money at once; an enquiry is held. In: cut. Framing: wide, still.
Component: myth-fact — myth card "सिर्फ counterfoil दिखाकर → तुरंत पैसा", "तुरंत पैसा" struck; fact card "पहले enquiry होती है", "enquiry" on yellow band; no English reason lines; postmark "सही".
Layout: myth card x 140–1780, y 200–520; fact card x 140–1780, y 580–940; Hindi 44.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card with slate "MYTH · भ्रम" pill |
| 0.43 | — | — | fade "सिर्फ counterfoil दिखाकर" |
| 2.85 | — | — | fade "→ तुरंत पैसा" |
| 3.66 | — | — | strike "तुरंत पैसा" (slate) + slate cross |
| 4.69 | — | — | slide fact card from below with green "FACT · सही" pill |
| 5.45 | — | — | fade "पहले enquiry होती है"; highlight "enquiry" |
| 6.40 | — | — | stamp green postmark "सही" |

## s068
Continues: no
Section label: PART 4 · LOST IPO AND RECORDS
Idea: the enquiry application: within 12 months of the issue month's last day, to the Superintendent of Post Offices. In: cut. Framing: wide, still.
Layout: heading "Enquiry application" (Inter bold 52) + "जाँच का आवेदन" (36) y 180–290; written-request (scale to x 140–560, y 330–900); right rows x 640–1780: #when y 330–490, #whom y 520–820 (two terms + grey area line + small post-office-icon), #with y 850–970.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + written-request drawn |
| 0.00 | — | — | fade #when label "कब:" + "जारी होने वाले महीने के आखिरी दिन से" |
| 3.56 | — | — | pop "12 महीने के अंदर" in #when; highlight "12 महीने" |
| 5.56 | — | — | fade #whom label "किसे:" |
| 7.12 | — | — | pop "Superintendent of Post Offices" (Inter bold 40) |
| 7.66 | — | — | fade "डाकघर अधीक्षक" beneath |

## s069
Continues: s068
Section label: PART 4 · LOST IPO AND RECORDS
Idea: or the First-Class Postmaster, the officer in whose area the issuing office lies. In: cut (continues). Framing: wide, still.
Layout: as s068.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, written-request, #when, SPOs term |
| 0.70 | — | — | pop "या First-Class Postmaster" (Inter bold 40) |
| 1.74 | — | — | fade "प्रथम श्रेणी पोस्टमास्टर" beneath |
| 5.32 | — | — | fade grey line "जिसके area में IPO जारी करने वाला office है" |
| 8.66 | — | — | pop small post-office-icon (scale 0.35, sign "Post Office") at the line's end |

## s070
Continues: s069
Section label: PART 4 · LOST IPO AND RECORDS
Idea: the counterfoil goes with it; without it, three details must be written. In: cut (continues). Framing: wide, still.
Layout: as s068 first; #missing: heading "Counterfoil न हो" (Inter bold 52 + Hindi 40) y 180–260, sub "→ तीन बातें लिखें" y 270–330; three rows x 140–1780, y 360–790, each 140 tall (term Inter bold 44, Hindi 36 beneath); slate band y 830–960 (s071).
Shots: #enquiry 0.00, #missing 2.24
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | full enquiry screen |
| 0.68 | — | — | pop #with "साथ में: Counterfoil" |
| 2.24 | wide | — | cut: heading "Counterfoil न हो" |
| 4.10 | — | — | fade "→ तीन बातें लिखें" |
| 6.89 | — | — | pop #m1 "Serial number" + "क्रम संख्या" |
| 7.87 | — | — | pop #m2 "जारी करने वाला office" |
| 10.21 | — | — | pop #m3 "खरीद की तारीख" |

## s071
Continues: s070
Section label: PART 4 · LOST IPO AND RECORDS
Idea: without these three no claim is considered; the responsible office enquires; any refund comes not before 16 months. In: cut (continues). Framing: wide, still.
Layout: #missing as s070. #refund: two boxes joined by an arrow, x 140–860 and x 1060–1780, y 240–560; stamp-edged key fact x 360–1560, y 620–900 (Hindi 52, "16 महीने" Inter/Hindi 72).
Shots: #missing 0.00, #refund 4.04
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | three rows on |
| 1.78 | — | — | pop slate band "ये तीनों न हों → claim पर विचार नहीं" |
| 3.22 | — | — | draw slate cross at band end |
| 4.04 | wide | — | cut: left box "ज़िम्मेदार office" |
| 5.64 | — | — | fade "→ enquiry" in left box |
| 6.92 | — | — | draw arrow left→right |
| 8.08 | — | — | pop right box "Refund बने तो" |
| 9.98 | — | — | pop key fact "16 महीने"; pulse |
| 10.96 | — | — | fade "से पहले नहीं" |

## s072
Continues: s071
Section label: PART 4 · LOST IPO AND RECORDS
Idea: the 16 months also run from the issue month's last day; so there are three counts, each for a different question. In: cut (continues). Framing: wide, still.
Component: compare-table — three-numbers card: number tile column (red stamp tiles) + meaning column + grey tag; no header row; sand bar at the bottom (s074).
Layout: #refund as s071, count line inside key fact y 840–890. #three: heading "तीन गिनतियाँ" y 180–250, sub "तीनों अलग सवालों की" (grey 36) y 260–310; rows x 140–1780, y 340–820, 160 each; sand bar y 850–960.
Shots: #refund 0.00, #three 5.43
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | boxes + "16 महीने से पहले नहीं" |
| 1.56 | — | — | fade grey line "गिनती: जारी होने वाले महीने के आखिरी दिन से" |
| 3.80 | — | — | underline "आखिरी दिन" (yellow) |
| 5.43 | wide | — | cut: card frame + heading "तीन गिनतियाँ" |
| 8.47 | — | — | fade sub "तीनों अलग सवालों की" |

## s073
Continues: s072
Section label: PART 4 · LOST IPO AND RECORDS
Idea: 12 months: enquiry application; 16 months: refund not before. In: cut (continues). Framing: wide, still.
Layout: as s072 #three.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + sub |
| 0.00 | — | — | pop #n1 tile "12 महीने"; highlight #n1 |
| 1.38 | — | — | fade #n1 tag "खोया IPO" (grey pill) |
| 2.74 | — | — | fade #n1 text "enquiry application" |
| 4.60 | — | — | pop #n2 tile "16 महीने"; highlight moves to #n2 |
| 6.36 | — | — | fade #n2 tag "खोया IPO" |
| 7.50 | — | — | fade #n2 text "refund इससे पहले नहीं" |

## s074
Continues: s073
Section label: PART 4 · LOST IPO AND RECORDS
Idea: 24 and 36: payment and repayment of an IPO in hand; don't mix them, tie each to its question. In: cut (continues). Framing: wide, still.
Layout: as s072 #three.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, sub, #n1, #n2 |
| 0.00 | — | — | pop #n3 tile "24 और 36"; highlight moves to #n3 |
| 2.40 | — | — | fade #n3 tag "हाथ में मौजूद IPO" |
| 4.48 | — | — | fade #n3 text "payment और repayment" |
| 6.70 | — | — | highlight off; all three rows stay ink |
| 9.36 | — | — | slide sand bar from below: "हर गिनती → उसका सवाल" ("उसका सवाल" amber) |

## s075
Continues: no
Section label: PART 4 · LOST IPO AND RECORDS
Idea: a suspicious or incomplete IPO: doubt whether it is genuine or fully filled; the Postmaster gives a receipt. In: cut. Framing: wide, still.
Layout: heading "संदिग्ध या अधूरा IPO" y 180–250; ipo-card (₹10, counterfoil off, name-line blank) scale 1.0 at x 140–860, y 320–680; one hand-drawn "?" annotation over its top right; doubt chips x 960–1780, y 300–420 and y 450–570; receipt-slip x 1180–1560, y 620–960 with label above it.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + ipo-card |
| 1.87 | — | — | write "?" annotation (ink) |
| 3.40 | — | — | pop chip "असली है या नहीं?" |
| 5.62 | — | — | pop chip "पूरा भरा है या नहीं?" |
| 8.90 | — | — | slide receipt-slip from right; fade label "Postmaster" (Inter bold) |
| 10.28 | — | — | fade "Receipt देकर" on the slip |

## s076
Continues: s075
Section label: PART 4 · LOST IPO AND RECORDS
Idea: he may keep it for further check; keeping ≠ payment approved; then IPO stock records begin (Screen 1). In: cut (continues). Framing: wide, still.
Component: myth-fact — myth "रख लेना = payment मंज़ूर" ("payment मंज़ूर" struck); fact "रख लेना = सिर्फ आगे की जाँच"; no reasons, no postmark.
Layout: #keep as s075; #note: myth x 140–1780, y 220–540; fact y 600–920. #stock: heading "IPO stock के records" y 180–240; four rows x 140–1780, y 270–990, 175 each; icon column x 160–320, text x 360–1760 (terms Inter bold 40, Hindi 38).
Shots: #keep 0.00, #note 2.57, #stock 6.37
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s075 end state |
| 1.43 | — | — | fade "आगे की जाँच के लिए रख सकता है" on the slip |
| 2.57 | wide | — | cut: myth card "रख लेना = payment मंज़ूर" |
| 5.37 | — | — | strike "payment मंज़ूर" (slate) + cross |
| 5.69 | — | — | pop fact card "रख लेना = सिर्फ आगे की जाँच" (green pill) |
| 6.37 | wide | — | cut: heading "IPO stock के records" |
| 9.03 | — | — | pop #s1 "HO MO assistant" |

## s077
Continues: s076
Section label: PART 4 · LOST IPO AND RECORDS
Idea: Screen 1, rows 1–2: HO MO assistant hands IPOs to the sub-account assistant on receipt; the S.O. slip lists serial numbers and value. In: cut (continues). Framing: wide, still.
Layout: as s076 #stock; yellow band behind the current row.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + #s1 "HO MO assistant"; highlight #s1 |
| 1.82 | — | — | fade "→ sub-account assistant" |
| 3.06 | — | — | fade "(receipt पर)"; pop receipt-slip icon (scale 0.3) in #s1 |
| 5.34 | — | — | pop #s2 "S.O. slip:" + invoice-sheet icon (scale 0.3); highlight moves to #s2 |
| 8.66 | — | — | fade "serial numbers" |

## s078
Continues: s077
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 2 completes (value); row 3: SO official tallies denominations and count with the slip. In: cut (continues). Framing: wide, still.
Layout: as s076 #stock.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #s1, #s2 on; #s2 highlighted |
| 0.00 | — | — | fade "और value" in #s2 |
| 1.58 | — | — | pop #s3 "SO:" + post-office-icon (scale 0.3, sign "SO"); highlight moves to #s3 |
| 6.30 | — | — | fade "गिनती मिलाकर" |

## s079
Continues: s078
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 3 ends with acknowledgement; row 4: SO sales show in the daily report and the HO checks the memo. In: cut (continues). Framing: wide, still.
Layout: as s076 #stock.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #s1–#s3 on |
| 1.30 | — | — | fade "पावती" in #s3 |
| 2.66 | — | — | pop #s4 icon invoice-sheet (scale 0.3); highlight moves to #s4 |
| 6.48 | — | — | fade #s4 "SO की बिक्री" |

## s080
Continues: s079
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 4 ends "→ memo of IPOs sold" (बिके IPOs का memo); then Screen 2: how IPOs reach the Head Office, APT 2.0. In: cut (continues). Framing: wide, still.
Layout: #stock as s076. #screen2: heading "Head Office तक IPO कैसे?" y 180–235 (44); five rows x 140–1780, y 250–1000, 150 each (row term Inter bold 38, Hindi/grey gloss 34); icon column x 160–290.
Shots: #stock 0.00, #screen2 7.07
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | four rows; #s4 highlighted |
| 0.70 | — | — | fade "→ memo of IPOs sold" (Inter bold) |
| 4.32 | — | — | fade "बिके IPOs का memo" beneath (Hindi 36) |
| 7.07 | wide | — | cut: heading "Head Office तक IPO कैसे?" |
| 9.53 | — | — | pop #a1 "APT 2.0:" + post-office-icon (scale 0.28, sign "HO") |

## s081
Continues: s080
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 1: the HO Treasury sends the indent for stamps and IPOs to the PSD. In: cut (continues). Framing: wide, still.
Layout: as s080 #screen2.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + "APT 2.0:" |
| 0.96 | — | — | fade "Treasury" ; highlight #a1 |
| 3.90 | — | — | fade "→ PSD indent" |
| 4.88 | — | — | fade grey gloss "PSD = Postal Stores Depot" beneath |

## s082
Continues: s081
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 1 ends "HPM authorise"; row 2: a Non-CSI SO gets IPOs from its account office. In: cut (continues). Framing: wide, still.
Layout: as s080 #screen2.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #a1 so far |
| 1.96 | — | — | fade ", HPM authorise"; gloss extends "· HPM = Head Postmaster" |
| 6.44 | — | — | pop #a2 "Non-CSI SO:" + invoice-sheet icon (scale 0.28); highlight moves to #a2 |
| 10.26 | — | — | fade "account office से" |

## s083
Continues: s082
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 2 ends: invoice "cash to SO"; row 3 begins: in CSI, IPOs, stamps, stationery were "materials". In: cut (continues). Framing: wide, still.
Layout: as s080 #screen2; #a3 icon: small drawn ink box tile "CSI".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #a1, #a2 so far |
| 1.46 | — | — | fade ", invoice 'cash to SO'" |
| 5.19 | — | — | pop #a3 "CSI:" + CSI tile; highlight moves to #a3 |
| 9.39 | — | — | fade "materials" |

## s084
Continues: s083
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 3 ends: main stock in F&A module; Back Office → Point of Sale. In: cut (continues). Framing: wide, still.
Layout: as s080 #screen2.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #a1–#a2, #a3 "CSI: materials" |
| 1.98 | — | — | fade ", stock F&A module में" |
| 4.30 | — | — | fade ", Back Office" |
| 6.20 | — | — | fade "→ Point of Sale" |

## s085
Continues: s084
Section label: PART 4 · LOST IPO AND RECORDS
Idea: row 4: the three CSI labels MIGO, MB90, MB52 — just system names. In: cut (continues). Framing: wide, still.
Layout: as s080 #screen2; row 4 holds three sand chips side by side.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 |
| 1.46 | — | — | pop #a4 "CSI labels:"; highlight moves to #a4 |
| 2.86 | — | — | pop chip "MIGO (transfer)" |
| 3.86 | — | — | pop chip "MB90 (document)" |
| 5.24 | — | — | pop chip "MB52 (stock)" |
| 8.42 | — | — | fade grey "बस system के नाम" at the row's end |

## s086
Continues: no
Section label: PART 4 · LOST IPO AND RECORDS
Idea: the real need is one: genuine IPOs, their serial numbers and the accounts record must all match. In: cut. Framing: wide; push-in 6 % on #match at 10.52, holds to the cut (s087 is a fresh screen).
Layout: heading "असली ज़रूरत: एक" y 200–270 (Hindi 52); three white stamp-edged cards x 140–640, 710–1210, 1280–1780, y 360–720 (Hindi 44); "=" signs between at y 540; green band x 360–1560, y 790–920.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 2.42 | — | — | pop card 1 "असली IPOs" |
| 4.52 | — | — | pop card 2 "उनके serial numbers" |
| 7.46 | — | — | pop card 3 "accounts का record" |
| 8.72 | — | — | pop both "=" signs |
| 10.52 | push-in 6 % on #match | — | pop green band "तीनों आपस में मिलने चाहिए" + tick |

## s087
Continues: no
Section label: PART 4 · LOST IPO AND RECORDS
Idea: back to Screen 2 for row 5: preservation of sale lists, journals, paid lists and stock register: 18 months. In: cut. Framing: wide; push-in 6 % on #a5 at 9.66, returns before the fade out.
Layout: as s080 #screen2, redrawn in its s085 end state (rows 1–4 on, no highlight); #a5 icon: form-register + registered-list-sheet (scale 0.22 each).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | Screen 2 with rows 1–4 |
| 0.18 | — | — | swap heading → "Records कितने दिन रखें?" |
| 1.58 | — | — | pop #a5 "Preservation:" + icons; highlight #a5 |
| 3.46 | — | — | fade "sale lists" |
| 4.84 | — | — | fade ", journals" |
| 6.02 | — | — | fade ", paid lists" |
| 7.70 | — | — | fade ", stock register" |
| 9.66 | push-in 6 % on #a5 | — | pop yellow pill "18 महीने"; pulse |
| 10.90 | return wide | — | hold |

## s088
Continues: no
Section label: RECAP · PARTS 3–4
Idea: recap of Parts 3–4; row 1: every IPO count runs from the last day of the issue month. In: fade 0.5. Framing: wide, still.
Component: recap-card — five rows (not 3–4), title "Parts 3–4 · भाग 3–4", seal "5"; small ipo-card (scale 0.22) on the flap's left as emblem; rows: English term bold + Hindi beneath, yellow fact pill right, green tick at far right.
Layout: envelope x 220–1700, y 180–990; flap y 180–320; rows y 340–980, 128 each; terms Inter bold 38, Hindi 32, pills Hindi 34.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | fade in envelope with flap, title, seal, emblem |
| 9.50 | — | — | pop #k1 "Month-end" + "महीने का आखिरी दिन" |
| 9.90 | — | — | pop #k1 pill "IPO की हर गिनती" |
| 10.30 | — | — | draw green tick #k1 |

## s089
Continues: s088
Section label: RECAP · PARTS 3–4
Idea: row 2: 24 months without, up to 36 with second commission, then forfeited. In: cut (continues). Framing: wide, still.
Layout: as s088.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, #k1 ticked |
| 0.00 | — | — | pop #k2 "24 / 36 months" + "24 / 36 महीने" |
| 8.08 | — | — | pop #k2 pill "फिर forfeited" |
| 8.32 | — | — | draw green tick #k2 |

## s090
Continues: s089
Section label: RECAP · PARTS 3–4
Idea: row 3 Repayment (IPO + counterfoil at the buying office, original commission not back); row 4 lost IPO: application in 12 months, refund not before 16. In: cut (continues). Framing: wide, still.
Layout: as s088.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #k1, #k2 ticked |
| 0.00 | — | — | pop #k3 "Repayment" + "वापसी भुगतान" |
| 2.58 | — | — | pop #k3 pill "IPO + counterfoil" |
| 7.00 | — | — | fade "· commission वापस नहीं" into the pill |
| 7.46 | — | — | draw green tick #k3 |
| 8.36 | — | — | pop #k4 "12 / 16 months" + "खोया IPO: 12 / 16 महीने" |
| 10.06 | — | — | pop #k4 pill "application 12" |
| 12.54 | — | — | fade "· refund 16 से पहले नहीं" into the pill |
| 13.88 | — | — | draw green tick #k4 |

## s091
Continues: s090
Section label: RECAP · PARTS 3–4
Idea: row 5: a suspicious IPO, the Postmaster may keep it against a receipt. In: cut (continues). Framing: wide, still.
Layout: as s088.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #k1–#k4 ticked |
| 0.00 | — | — | pop #k5 "Retention" + "संदिग्ध IPO रखना" |
| 2.36 | — | — | pop #k5 pill "Postmaster receipt देकर" |
| 4.02 | — | — | draw green tick #k5; hold ~1 s to the cut |
## s092
Continues: no
Section label: PART 5 · eIPO
Idea: Part 5 opens; eIPO is bought online and pays the fee for an RTI Act 2005 request. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 5 · भाग 5", English title "Electronic Indian / Postal Order", Hindi title "eIPO: RTI fee के लिए" (red, yellow underline), subtitle "Part 5 of 11 · भाग 5 / 11"; stamp icon = system-screen-icon, value "05".
Layout: #title: text x 140–1080, stamp x 1200–1760, y 220–900. #use: system-screen-icon x 140–760, y 300–820; term block x 860–1780: "Right to Information Act 2005" Inter bold 60 px (two lines), "सूचना का अधिकार अधिनियम 2005" 40 px beneath; yellow chip y 700–800.
Shots: #title 0.00, #use 6.24
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | wipe lands; kicker, stamp with icon already on; type English title |
| 2.84 | — | — | pop pill "eIPO" beside the title |
| 4.02 | — | — | write Hindi title "eIPO: RTI fee के लिए"; draw yellow underline; fade subtitle |
| 6.24 | wide | — | cut #use: screen icon on, its screen reads "eIPO" |
| 7.94 | — | — | write "Right to Information Act 2005"; 8.50 fade Hindi beneath |
| 13.98 | — | — | pop yellow chip "information माँगने की fee" |

## s093
Continues: no
Section label: PART 5 · eIPO
Idea: when eIPO started: 22 March 2013 for Indian citizens abroad, 13 February 2014 for those in India. In: cut. Framing: wide, still.
Component: timeline — two events only; red title "eIPO किसके लिए"; no caption band yet (s094 adds it); event 2 is the key one in yellow.
Layout: title x 140–1780, y 190–280 (48 px). Track y 470, x 200–1720. Event 1 centred x 560: date "22 March 2013" red 56 px above the track, white card x 260–860, y 520–700 "विदेश में रहने वाले Indian citizens" 40 px. Event 2 centred x 1360, card x 1060–1660 same y.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | title and empty cream track on screen |
| 0.86 | — | — | pop date "22 March 2013"; track fills red to x 560 |
| 3.58 | — | — | card 1 slides up; write "विदेश में रहने वाले Indian citizens" |
| 6.76 | — | — | pop date "13 February 2014" (yellow); track fills to x 1360 |
| 9.62 | — | — | card 2 slides up; write "भारत में रहने वाले Indian citizens" |

## s094
Continues: s093
Section label: PART 5 · eIPO
Idea: living abroad doesn't change RTI's citizen condition; then the key fact: eIPO is ₹10. Cut to a key-fact stamp. Framing: wide, still.
Layout: #tl: as s093, plus sand caption band x 200–1720, y 780–900. #fact: perforated red stamp card x 560–1360, y 220–880: "eIPO" Inter bold 110 px white, "इलेक्ट्रॉनिक भारतीय पोस्टल ऑर्डर" 36 px pale yellow beneath, cream value window y 560–760 holding "₹10" 150 px; a line slot y 780–850 left empty for s095.
Shots: #tl 0.00, #fact 5.12
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline as s093 ended |
| 1.38 | — | — | band slides up; write "RTI: citizen होने की शर्त" |
| 3.82 | — | — | write "वही रहती है" on a yellow band |
| 5.12 | wide | — | cut #fact: stamp card with "eIPO" and its Hindi on screen |
| 7.28 | — | — | stamp "₹10" into the value window |

## s095
Continues: s094
Section label: PART 5 · eIPO
Idea: commission on the ₹10 order is ₹1; then the steps card opens. Framing: wide, still.
Layout: #fact as s094. #steps: white step card x 140–1240, y 190–980: red header band "eIPO: खरीदने और इस्तेमाल के कदम" 40 px white; five rows y 300, 435, 570, 705, 840 (each 120 tall), red number badge 1–5 at x 180, step text x 280–1220 at 42 px. system-screen-icon x 1330–1780, y 380–800, screen blank.
Shots: #fact 0.00, #steps 6.84
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card "eIPO ₹10" held |
| 2.46 | — | — | write "commission ₹1" in the line slot (stamp now reads "eIPO ₹10 · commission ₹1") |
| 6.84 | wide | — | cut #steps: card with header band and screen icon on |
| 7.30 | — | — | pop badges 1 to 5 down the card, rows still empty |

## s096
Continues: s095
Section label: PART 5 · eIPO
Idea: step 1 register on e-Post Office; step 2 choose the Ministry or Department. Framing: wide, still.
Layout: as s095 #steps. Icon screen text 36 px, centred.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | step card with badges 1–5, icon blank |
| 1.16 | — | — | write row 1 "e-Post Office पर register"; icon screen writes "e-Post Office" |
| 5.90 | — | — | write row 2 "Ministry या Department चुनें"; swap icon screen to "Ministry / Department" |
| 9.02 | — | — | highlight band sweeps "Ministry या Department" in row 2 |

## s097
Continues: s096
Section label: PART 5 · eIPO
Idea: step 3 buy by debit or credit card; step 4 first half, a printout with a paper application. Framing: wide, still.
Layout: as s095 #steps; the row 2 highlight moves on to row 3.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held |
| 1.98 | — | — | write row 3 "Debit या credit card से खरीदें"; swap icon screen to "eIPO ₹10" |
| 4.10 | — | — | highlight moves to "Debit या credit card" |
| 6.16 | — | — | write row 4 first half "Paper application:" |
| 10.68 | — | — | write "Printout लगाएँ," after it |

## s098
Continues: s097
Section label: PART 5 · eIPO
Idea: step 4 second half (online application: eIPO attaches itself); step 5 one use only, for the same Ministry. Framing: wide, still.
Layout: as s095 #steps. Row 4 now reads "4 Printout लगाएँ, या online जोड़ें" (the "Paper application:" lead-in shrinks to a grey 32 px prefix line above it if it doesn't fit).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 (first half) held |
| 1.50 | — | — | write "या online जोड़ें" to finish row 4; highlight moves to it |
| 7.08 | — | — | write row 5 "एक बार," |
| 7.26 | — | — | hand-drawn underline under "एक बार" |
| 9.04 | — | — | write "उसी Ministry के लिए" to finish row 5 |

## s099
Continues: s098
Section label: PART 5 · eIPO
Idea: buying the eIPO only pays the fee; it doesn't file the RTI application by itself. Cut to a myth-fact screen. Framing: wide, still.
Component: myth-fact — the fact card on top this time (said first), the myth below; no English reason lines.
Layout: #steps as s098. #myth: fact card (sand, green pill "FACT · सही") x 140–1780, y 190–450, sentence 52 px; myth card (white, slate pill "MYTH · भ्रम") y 480–720, 48 px, slate cross circle at x 1700. Strip y 750–980 kept empty for s100.
Shots: #steps 0.00, #myth 2.01
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | five-step card held |
| 1.14 | — | — | pulse row 5 |
| 2.01 | wide | — | cut #myth: both cards and their pills on, empty |
| 2.85 | — | — | write fact "eIPO खरीदना = fee भरना" |
| 4.77 | — | — | write "बस" on a yellow band after it |
| 6.53 | — | — | write myth "पूरी RTI application अपने-आप दाखिल" |
| 9.57 | — | — | strike the myth line in slate; draw the slate cross |

## s100
Continues: s099
Section label: PART 5 · eIPO
Idea: RTI Act's eligibility, exemption and time-limit conditions stay as they are; then the CPIO who receives the eIPO. Framing: wide, still.
Layout: #myth as s099, plus sand strip y 750–980: heading "RTI Act की शर्तें" 40 px left, three chips x 640–1780. #cpio: system-screen-icon x 140–700, y 280–800; term "Central Public Information Officer" Inter bold 56 px x 780–1780, y 230–400, Hindi "केंद्रीय जन सूचना अधिकारी" 40 px beneath.
Shots: #myth 0.00, #cpio 7.28
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | fact and struck myth held |
| 0.00 | — | — | strip slides up with "RTI Act की शर्तें" |
| 1.32 | — | — | pop chip "पात्रता"; 2.54 "छूट"; 3.60 "समय सीमा" |
| 5.56 | — | — | write "वैसी ही" on a yellow band after the chips |
| 7.28 | wide | — | cut #cpio: screen icon on; slide pill "eIPO" into its screen |
| 8.94 | — | — | write "Central Public Information Officer"; 9.50 fade Hindi beneath |

## s101
Continues: s100
Section label: PART 5 · eIPO
Idea: the CPIO keeps a record of eIPOs received, so one eIPO isn't used again; then the question of eIPO's currency period. Framing: wide, still.
Layout: #cpio as s100, plus two lines x 780–1780: y 520 and y 660, 44 px. #q: question line x 140–1780, y 200–300, 56 px ink, with "currency period" in Inter bold; the rest of the screen left for s102.
Shots: #cpio 0.00, #q 7.61
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | CPIO term and screen icon with "eIPO" held |
| 0.96 | — | — | draw three list lines on the screen icon |
| 2.26 | — | — | write "आए हुए eIPOs का record" |
| 4.14 | — | — | write "ताकि एक ही eIPO बार-बार न चले" |
| 6.26 | — | — | hand-drawn underline under "बार-बार न" |
| 7.61 | wide | — | cut #q: type "eIPO की currency period क्या है?" |

## s102
Continues: s101
Section label: PART 5 · eIPO
Idea: Regulation 165 applies some paper IPO rules to the electronic postal order too. Framing: wide, still.
Layout: question held at y 200–300. Red perforated badge x 140–620, y 340–620: "Regulation 165" Inter bold 52 px white, "विनियम 165" 36 px pale yellow. White panel x 700–1780, y 340–620: left box "paper IPO के कुछ नियम" → red arrow → right box "electronic postal order" (44 px). Line y 660–740 empty for s103.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | question held; badge pops with "Regulation 165" |
| 0.60 | — | — | fade "विनियम 165" beneath |
| 2.58 | — | — | panel slides in; write "paper IPO के कुछ नियम" |
| 5.16 | — | — | draw arrow; write "electronic postal order" |
| 7.22 | — | — | pop green tag "भी लागू" over the arrow |

## s103
Continues: s102
Section label: PART 5 · eIPO
Idea: with the changes needed for electronic form; then the rules carried over: ₹10, 24 months without second commission. Framing: wide, still.
Layout: #rule as s102 plus yellow note y 660–740. #list: white card x 140–1780, y 190–980: header "eIPO में भी" red 48 px with grey "Regulation 165" 32 px at right; four rows y 310, 470, 630, 790 (each 150 tall), 44 px.
Shots: #rule 0.00, #list 4.24
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | question, Reg 165 badge and panel held |
| 2.02 | — | — | write amber note "ज़रूरी बदलाव के साथ" under the arrow |
| 4.24 | wide | — | cut #list: card with header on |
| 6.04 | — | — | write row 1 "₹10 का मूल्यवर्ग" |
| 8.12 | — | — | write row 2 "24 महीने तक →" |
| 9.40 | — | — | write "बिना second commission" to finish row 2 |

## s104
Continues: s103
Section label: PART 5 · eIPO
Idea: forfeited after 36 months; counting from the last day of the month of issue. Then: not every paper process applies to eIPO. Framing: wide, still.
Layout: #list as s103. #notall: heading x 140–1780, y 200–320, 52 px; space y 360–980 left for s105.
Shots: #list 0.00, #notall 8.42
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | card with rows 1–2 held |
| 1.04 | — | — | write row 3 "36 महीने के बाद →" |
| 2.98 | — | — | write "forfeited" Inter bold; 3.50 fade "ज़ब्त" beneath |
| 3.92 | — | — | write row 4 "गिनती: जारी होने वाले महीने के आखिरी दिन से" |
| 7.04 | — | — | highlight band on "आखिरी दिन" |
| 8.42 | wide | — | cut #notall: write "paper IPO की हर प्रक्रिया" |
| 10.72 | — | — | write "eIPO पर अपने-आप लागू" after it |
| 13.00 | — | — | strike "अपने-आप लागू" in slate; write "नहीं" in ink beside it |

## s105
Continues: s104
Section label: PART 5 · eIPO
Idea: example: the paper counterfoil process is not eIPO's electronic cancellation; then the part's trap begins. Framing: wide, still.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल" with white line "2019 में क्या बंद हुआ?"; left card slate border (the closed pilot), right card green border (what runs); the sand remember bar becomes the option bar (s108).
Layout: #notall: heading held; two white cards y 420–760: left x 140–860 "paper counterfoil वाली प्रक्रिया", right x 1060–1780 "eIPO का electronic cancellation" (44 px); slate "=" 120 px at x 960. #trap: banner x 100–1820, y 180–300; left card x 120–1060, y 330–760; right card x 1110–1800, y 330–760; option bar y 790–980.
Shots: #notall 0.00, #trap 7.52
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading held |
| 0.74 | — | — | left card slides up; write its text |
| 4.50 | — | — | right card slides up; write its text |
| 6.20 | — | — | pop slate "="; strike it (reads ≠) |
| 7.52 | wide | — | cut #trap: banner and both empty cards on |
| 9.02 | — | — | left card writes "2019:" then pops "Bihar,"; 10.22 "Delhi,"; 11.04 "Karnataka" |

## s106
Continues: s105
Section label: PART 5 · eIPO
Idea: a separate eIPO pilot ran there; booking closed from 10 October 2019; its leftover orders could still be cashed. Framing: wide, still.
Layout: as s105 #trap. Left card lines (40 px): line 1 "2019: Bihar, Delhi, Karnataka pilot बंद" (heading, ink 44 px), line 2 y 470, line 3 y 570–700 (two lines).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | banner, left card with "2019: Bihar, Delhi, Karnataka" held |
| 1.92 | — | — | write "pilot बंद" to finish line 1 |
| 4.72 | — | — | write line 2 "Booking बंद: 10 October 2019" |
| 5.70 | — | — | highlight band on "10 October 2019" |
| 9.30 | — | — | write line 3 "बचे orders: भुनाए जा सकते थे" |

## s107
Continues: s106
Section label: PART 5 · eIPO
Idea: until all were paid or their encashment period ended, whichever came first; then the RTI eIPO starts. Framing: wide, still.
Layout: as s106. Left card line 3 extends to its second line y 640–700 (40 px). Right card: "₹10 RTI eIPO" Inter bold 64 px centred y 450–560, slot for "चालू" y 600–720.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | trap card lines 1–3 held |
| 0.54 | — | — | write "payment होने तक," under line 3 |
| 2.82 | — | — | write "या encashment अवधि खत्म होने तक" |
| 5.94 | — | — | write "(जो पहले हो)" in grey |
| 7.12 | — | — | right card writes "RTI eIPO" |
| 8.20 | — | — | pop "₹10" before it |

## s108
Continues: s107
Section label: PART 5 · eIPO
Idea: the closure didn't touch the ₹10 RTI eIPO service; an option saying every eIPO service closed from that date… Framing: wide, still.
Layout: as s107; option bar x 120–1800, y 790–980 (sand), "Option:" grey 36 px at left, option text 48 px.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | trap screen held |
| 3.42 | — | — | stamp green "चालू" on the right card (reads "₹10 RTI eIPO चालू") |
| 4.74 | — | — | option bar slides up with "Option:" |
| 6.54 | — | — | write "10 October 2019 से" |
| 7.96 | — | — | write "हर eIPO service बंद" |

## s109
Continues: s108
Section label: PART 5 · eIPO
Idea: …is wrong. Only the verdict lands on the held trap screen (1.63 s). Framing: wide, still.
Layout: as s108; slate round postmark 160 px at x 1620, y 885 over the bar's right end.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | trap screen with the option held |
| 0.76 | — | — | strike "हर eIPO service बंद" in slate; stamp slate postmark "गलत" |

## s110
Continues: no
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: Part 6 opens (series tag now REMITTANCES); remittance means sending money from one person or place to another; inward comes from abroad into India. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — "PART 6 · भाग 6", English "Foreign Money / Orders", Hindi "विदेश वाला पैसा: कानूनी ढाँचा", subtitle "Part 6 of 11 · भाग 6 / 11"; stamp icon = globe-arrow (no arrows), value "06".
Layout: #meaning: red stamp-edged term card x 140–860, y 260–560 ("Remittance" 72 px, "प्रेषण" 40 px); meaning x 940–1780, y 300–560, 48 px. #flow: globe-arrow x 660–1260, y 220–820; inward label x 120–620, y 240–420; outward slot x 1300–1800; pill slots y 870–980 left and right.
Shots: #title 0.00, #meaning 3.00, #flow 7.10
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | wipe lands; title and stamp on; Hindi title writes, underline draws |
| 3.00 | wide | — | cut #meaning: term card "Remittance / प्रेषण" on |
| 3.00 | — | — | write "पैसा एक व्यक्ति या जगह से दूसरी तक भेजना" |
| 7.10 | wide | — | cut #flow: globe on; write "Inward foreign remittance", fade "आवक विदेशी प्रेषण" |
| 8.84 | — | — | draw #arrow-in; write "विदेश → भारत" under the label |

## s111
Continues: s110
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: outward goes from India abroad; the sender is the remitter, the receiver the payee or beneficiary. Framing: wide, still.
Layout: as s110 #flow. Outward label x 1300–1800, y 240–420. Pills y 870–980: left x 120–620 "Remitter" bold + "भेजने वाला"; right x 1240–1800 "Payee / Beneficiary" + "पाने वाला".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | globe with arrow in and inward label held |
| 0.00 | — | — | write "Outward foreign remittance", fade "जावक विदेशी प्रेषण" |
| 1.82 | — | — | draw #arrow-out; write "भारत → विदेश" |
| 4.90 | — | — | pop left pill "Remitter / भेजने वाला" |
| 7.10 | — | — | pop right pill "Payee"; 7.50 fade "पाने वाला" |
| 8.52 | — | — | write "/ Beneficiary" in the right pill |

## s112
Continues: s111
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: a service's operating arrangement decides inward, outward or both; then Regulation 166 names two categories of foreign money order. Framing: wide, still.
Layout: #flow as s111; handwritten note x 660–1260, y 870–960. #reg: white card x 140–1500, y 190–980: header "Regulation 166" Inter bold 60 px, "विनियम 166" 36 px; line y 380 "foreign money orders: दो categories" 44 px; two numbered rows y 500–680 and 720–940. source-postmark x 1540–1800, y 200–460: arcs "Post Office Regulations 2024" / "Reg. 166–169".
Shots: #flow 0.00, #reg 8.29
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | globe, both arrows, labels and pills held |
| 0.90 | — | — | pulse #arrow-in; 2.40 pulse #arrow-out; 3.90 pulse both |
| 5.44 | — | — | handwritten note "operating व्यवस्था तय करती है" |
| 8.29 | wide | — | cut #reg: card with "Regulation 166 / विनियम 166"; stamp the postmark |
| 10.61 | — | — | write "foreign money orders: दो categories" |
| 12.11 | — | — | pop badges "1" and "2" |

## s113
Continues: s112
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: category 1 electronic money order; category 2 Pos transfer, through the International Financial System… Framing: wide, still.
Layout: as s112 #reg. Row text 52 px Inter bold with Hindi 34 px beneath.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | Reg 166 card with badges 1, 2 held |
| 0.66 | — | — | write row 1 "Electronic money order"; 1.20 fade "इलेक्ट्रॉनिक मनी ऑर्डर" |
| 3.74 | — | — | write row 2 "Pos transfer:" |
| 5.54 | — | — | write "IFS" after it; grey "International Financial System" 32 px beneath |

## s114
Continues: s113
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: …or UPU-IP; then postal money orders only with countries or territories that have an agreement. Framing: wide, still.
Layout: #reg as s113 (row 2 reads "Pos transfer: IFS या UPU-IP"). #agree: heading x 140–1780, y 200–330, 48 px: "Postal money orders: सिर्फ उन्हीं देशों या territories के साथ"; space y 370–980 for s115.
Shots: #reg 0.00, #agree 5.91
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | Reg 166 card held |
| 0.34 | — | — | write "या" |
| 3.36 | — | — | write "UPU-IP"; grey "UPU Interconnection Platform" beneath, beside the IFS line |
| 5.91 | wide | — | cut #agree: write "Postal money orders:" |
| 7.35 | — | — | write "सिर्फ उन्हीं देशों या territories के साथ" |

## s115
Continues: s114
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: those with an agreement; an agreement is bilateral or multilateral; bilateral means between two parties. Framing: wide, still.
Component: compare-cards — no question line (the heading is held); left band red "Bilateral" / "द्विपक्षीय", right band yellow "Multilateral" / "बहुपक्षीय"; one fact each (party count with small ink dots); drop the VS disc; the takeaway becomes s116's bar.
Layout: heading held y 200–330, with "जिनसे agreement हो" added y 330–400 (40 px). Cards y 430–800: left x 140–900, right x 1020–1780. Bar y 830–980 empty for s116.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading held |
| 0.78 | — | — | write "जिनसे agreement हो"; underline "agreement" |
| 2.60 | — | — | left card slides up with "Bilateral / द्विपक्षीय" |
| 4.98 | — | — | right card slides up with "Multilateral / बहुपक्षीय" |
| 7.50 | — | — | left card writes "2 पक्ष"; draw two ink dots joined by a line |

## s116
Continues: s115
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: multilateral means more than two parties; starting or ending such an agreement is in the Central Government's hands. Framing: wide, still.
Layout: as s115; sand bar x 140–1780, y 830–980: "चालू या बंद:" 44 px, then "Central Government" Inter bold 52 px with "केंद्र सरकार" 34 px beneath.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and both cards held |
| 1.44 | — | — | right card writes "2 से ज़्यादा पक्ष"; draw four dots joined |
| 3.80 | — | — | bar slides up; write "Agreement चालू या बंद:" |
| 6.16 | — | — | write "Central Government"; 6.70 fade "केंद्र सरकार" |

## s117
Continues: no
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: Central Government also sets the operating and general terms between partner countries; administrative instructions decide the rest. In: cut. Framing: wide, still.
Layout: heading x 140–1780, y 190–280, 48 px "Partner देशों के बीच लेन-देन". Left panel x 140–860, y 320–980: red band "Central Government" / "केंद्र सरकार", body 44 px. Right panel x 940–1780, y 320–980: yellow band "Administrative instructions" / "प्रशासनिक निर्देश", four list slots for s118.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 2.54 | — | — | left panel slides up; write "operating और general शर्तें" |
| 4.72 | — | — | write "Central Government" on its band; 5.30 fade Hindi |
| 7.82 | — | — | right panel slides up; write "बाकी बातें" at its top |
| 8.86 | — | — | write "Administrative instructions" on its band; 9.40 fade Hindi |

## s118
Continues: s117
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: what the instructions decide: countries, minimum and maximum amount, service fee, remittances per remitter per calendar year. Framing: wide, still.
Layout: as s117; right panel list rows y 470, 580, 690, 800 (two lines), 40 px, small red bullet each.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | both panels held |
| 0.00 | — | — | write row 1 "कौन से देश" |
| 1.26 | — | — | write row 2 "कम से कम और ज़्यादा से ज़्यादा रकम" |
| 5.12 | — | — | write row 3 "Service fee" |
| 6.94 | — | — | write row 4 "एक remitter: एक calendar year में कितने remittances" |
| 10.06 | — | — | highlight band on "कितने remittances" |

## s119
Continues: no
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: one product's limit is not every foreign money order's limit. In: cut. Framing: wide, still.
Component: myth-fact — myth on top, fact below; no English reason lines; postmark "CORRECT · सही".
Layout: myth card x 140–1780, y 200–520, 48 px (two lines), slate cross at x 1700. Fact card y 560–960, 52 px, green postmark x 1580.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | both empty cards with "MYTH · भ्रम" and "FACT · सही" pills |
| 0.96 | — | — | write myth "एक product की सीमा" |
| 2.34 | — | — | write "= हर foreign money order की सीमा" |
| 5.62 | — | — | strike the myth in slate; draw slate cross |
| 7.38 | — | — | write fact "एक product की साल वाली सीमा" |
| 10.22 | — | — | write "≠ हर international channel की सीमा"; 12.72 highlight band on "≠" |
| 13.46 | — | — | stamp green postmark |

## s120
Continues: no
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: at booking the remitter gives the amount and the service fee, plus the booking details. In: cut. Framing: wide, still.
Layout: heading "Booking" Inter bold 60 px + "बुकिंग" 36 px, x 140–900, y 190–330. Left: pill "Remitter / भेजने वाला" x 140–560, y 420–560. Chips column x 620–1120: y 400, 540, 680 (each 110 tall, 42 px). Red arrow x 1160–1320, y 560. Right slot x 1380–1780 for the receipt (s121).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Booking / बुकिंग" on screen |
| 0.70 | — | — | pop pill "Remitter / भेजने वाला" |
| 2.12 | — | — | pop chip "भेजी जाने वाली रकम" |
| 3.64 | — | — | pop chip "+ लागू service fee" |
| 6.80 | — | — | pop chip "+ booking के ज़रूरी विवरण" |

## s121
Continues: s120
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: the remitter gets a receipt showing the amount and fee; check it right then. Framing: wide, still.
Layout: as s120; receipt-slip x 1380–1780, y 340–880 (one scale), lines 40 px; caption under it y 900–980.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | booking screen held |
| 0.52 | — | — | draw arrow; slide receipt-slip in from the arrow |
| 2.82 | — | — | write "रकम" on the receipt |
| 3.66 | — | — | write "fee" on the receipt |
| 7.12 | — | — | write caption "उसी समय जाँचें" under it |
| 8.02 | — | — | hand-drawn tick beside the receipt |

## s122
Continues: no
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: advice of payment tells the remitter the payee got the money; under Regulation 167 it comes for that service's set fee. In: cut. Framing: wide, still.
Layout: red stamp-edged term card x 140–1000, y 200–460: "Advice of payment" 64 px, "भुगतान की सूचना" 40 px. source-postmark x 1460–1780, y 190–510: arcs "Post Office Regulations 2024" / "Reg. 166–169", centre "Reg. 167". Flow row y 560–740: "payee को पैसा मिला" → arrow → "remitter को सूचना" (44 px). Chip y 800–920.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | term card "Advice of payment" on; 0.50 fade Hindi |
| 3.56 | — | — | write "payee को पैसा मिला" |
| 4.10 | — | — | draw arrow left to right; write "remitter को सूचना" |
| 5.40 | — | — | stamp the postmark "Reg. 167" |
| 8.32 | — | — | pop yellow chip "उस service की तय fee" |

## s123
Continues: no
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: this fee comes on top of the foreign money order fee, separately; there's no single fixed fee for all services. In: cut. Framing: wide, still.
Layout: left stack x 140–940: base block y 700–900 sand "Foreign money order fee" 44 px; top block y 480–680 white with yellow border "Advice of payment fee" 44 px; amber tag "अलग से" right of it. Right column x 1040–1780: line y 360–480 (struck myth), line y 560–680 (green, s124).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "fee" 48 px y 200–290 on screen |
| 1.16 | — | — | grow base block; write "Foreign money order fee" |
| 3.20 | — | — | grow top block onto it; write "Advice of payment fee" |
| 3.68 | — | — | pop amber tag "अलग से" |
| 5.26 | — | — | write "एक fixed fee, सभी services के लिए" |
| 7.80 | — | — | strike it in slate |

## s124
Continues: s123
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: the fee belongs to that service; then three authorities with separate powers, first the Central Government. Framing: wide, still.
Layout: #fee as s123 + green line. #auth: heading x 140–1780, y 190–290, 48 px; white table x 120–1800: rows y 320–500, 520–700, 720–900; term column x 160–700 (Inter bold 48 px, Hindi 34 px beneath), arrow, power column x 760–1760 (42 px).
Shots: #fee 0.00, #auth 2.34
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | fee stack and struck line held |
| 0.20 | — | — | write green line "fee: उसी service की" |
| 2.34 | wide | — | cut #auth: empty three-row table on |
| 2.56 | — | — | write "तीन authorities, अलग शक्तियाँ" |
| 6.62 | — | — | row 1 writes "Central Government"; 7.20 fade "केंद्र सरकार" |
| 10.30 | — | — | write "→ agreement चालू या बंद" |

## s125
Continues: s124
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: Director General: under the Post Office Rules, start, change or end postal products, and enter collaborations. Framing: wide, still.
Layout: as s124 #auth.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 1 held |
| 0.00 | — | — | row 2 writes "Director General"; 0.50 fade "महानिदेशक" |
| 3.42 | — | — | write "→ product शुरू, बदलें, बंद;" |
| 9.18 | — | — | write "collaboration" |

## s126
Continues: s125
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: Circle Head: in special conditions, by written order, stop money order service at an office or group of offices. Framing: wide, still.
Layout: as s124 #auth.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held |
| 0.00 | — | — | row 3 writes "Circle Head"; 0.50 fade "सर्किल प्रमुख" |
| 1.18 | — | — | write grey "खास हालात में, written order से" 34 px in row 3's power cell (lower line) |
| 3.50 | — | — | write "→ office पर money order रोकना" in the upper line |

## s127
Continues: s126
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: stopping service at an office and ending an international agreement are two separate jobs. Framing: wide, still.
Layout: as s124 #auth; annotation in the left margin x 100–140 spanning rows 1 and 3.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | three-row table held |
| 0.60 | — | — | highlight band on row 3 "office पर money order रोकना" |
| 3.30 | — | — | highlight band on row 1 "agreement चालू या बंद" |
| 5.96 | — | — | hand-drawn bracket joining rows 1 and 3 with note "दो अलग काम" |

## s128
Continues: s127
Section label: PART 6 · FOREIGN MO FRAMEWORK
Idea: match each job to its own authority. Framing: wide, still.
Layout: as s127.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table with both highlights and bracket held |
| 0.74 | — | — | pulse the three power cells together |
| 1.54 | — | — | pulse the three authority names together |

## s129
Continues: no
Section label: RECAP · PARTS 5–6
Idea: recap of Parts 5–6 opens; first keyword eIPO ₹10 for RTI fee, for citizens abroad and in India. In: fade 0.5. Framing: wide, still.
Component: recap-card — flap "RECAP · दोहराव", red title "Part 5 और 6", seal "5"; five rows (moulded up from 4), each English term bold with Hindi beneath, a yellow fact pill right, green tick at x 1600.
Layout: envelope x 240–1680, y 170–1000; flap y 170–320; rows y 330, 462, 594, 726, 858 (each 128 tall): term 40 px, Hindi 32 px, pill 34 px at x 900–1560.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | fade in: envelope with flap, title and seal |
| 5.80 | — | — | row 1 writes "eIPO ₹10" / "इलेक्ट्रॉनिक IPO" |
| 7.40 | — | — | row 1 pill types "RTI fee" |
| 9.54 | — | — | tick row 1 green |
| 11.02 | — | — | pill types "· विदेश और भारत" |

## s130
Continues: s129
Section label: RECAP · PARTS 5–6
Idea: for Indian citizens in both; the RTI eIPO service runs; foreign money orders have two categories. Framing: wide, still.
Layout: as s129.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with row 1 ticked held |
| 2.92 | — | — | row 2 writes "RTI eIPO" / "2019 pilot से अलग" |
| 5.80 | — | — | row 2 pill "चालू"; tick row 2 |
| 6.84 | — | — | row 3 writes "Reg. 166" / "विनियम 166" |
| 9.72 | — | — | row 3 pill types "Electronic MO" |

## s131
Continues: s130
Section label: RECAP · PARTS 5–6
Idea: and Pos transfer; agreements: Central Government; stopping money orders at an office: Circle Head. Framing: wide, still.
Layout: as s129; row 4 holds a second grey line 32 px under its pill.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked, row 3 with "Electronic MO" held |
| 0.76 | — | — | row 3 pill types "· Pos transfer"; 1.18 tick row 3 |
| 1.80 | — | — | row 4 pill "Agreement चालू या बंद" |
| 3.44 | — | — | row 4 writes "Central Government" / "केंद्र सरकार"; 4.20 tick row 4 |
| 7.56 | — | — | write grey line "office पर MO रोकना: Circle Head" under row 4's pill |

## s132
Continues: s131
Section label: RECAP · PARTS 5–6
Idea: advice of payment's fee is on top of the foreign money order fee; the recap holds a second. Framing: wide, still.
Layout: as s129.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 ticked held; row 5 writes "Advice of payment" / "भुगतान की सूचना" |
| 2.20 | — | — | row 5 pill "fee: FMO fee के अलावा" |
| 3.94 | — | — | tick row 5; envelope holds to the cut |
## s133
Continues: no
Section label: PART 7 · CHANGES AND RETURNS
Idea: Part 7 opens; then: before payment the remitter can change the payee's name or address, for a second fee. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — "PART 7 · भाग 7", English title "Changes and Returns", Hindi "बदलाव और वापसी" (yellow underline), subtitle "Foreign money order · Guide के forms", dots "Part 7 of 11 · भाग 7 / 11"; stamp icon an envelope, value "07".
Layout: #title as component. #change: written-request x 160–600, y 300–900; white card x 680–1760, y 220–900: heading y 280 (red, 52 px), row1 y 420 (44 px), fee pill y 560–680, note y 740 (grey 38 px).
Shots: #title 0.00, #change 3.34
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | #title: kicker, titles, stamp already up; underline draws |
| 3.34 | wide | — | #change: written-request + card; heading "Payment से पहले"; row1 "Remitter: payee का नाम या पता बदलवाए" already written |
| 5.58 | — | — | pop red pill **second fee**, "दूसरा शुल्क" fades beneath 0.5 later |
| 7.14 | — | — | write grey "लागू शर्तों के साथ" |

## s134
Continues: s133
Section label: PART 7 · CHANGES AND RETURNS
Idea: the remitter may also ask to stop an unpaid order and get the money back, on the service's terms. In: cut. Framing: wide, still.
Layout: as s133 #change; row1 + pill + note compact into y 300–600; new row2 y 660 (44 px), note2 y 780 (grey 38 px).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s133 end state held |
| 2.26 | — | — | words row2 "Unpaid money order रोककर → पैसा वापस" (unpaid 2.26, रोककर 4.54, वापस 5.60) |
| 7.32 | — | — | write grey "service की शर्तों पर" |
| 7.94 | — | — | underline "शर्तों पर" in yellow (the one annotation) |

## s135
Continues: no
Section label: PART 7 · CHANGES AND RETURNS
Idea: the paying office abroad may not stop it in time; if not, the Post Office is not responsible. In: cut. Framing: wide, still.
Layout: top strip y 220–400: left tag "Stop / refund request" (white card x 160–700), dashed ink arrow x 720–1180, right tag "विदेश का paying office" (sand card x 1200–1760). White card x 160–1760, y 460–960: line1 y 540, line2 y 680 (44 px), reserved pill slot y 800–900.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | both tags already up |
| 0.30 | — | — | draw dashed arrow left → right (stops short of the right tag) |
| 0.84 | — | — | words line1 "समय पर रोक पाए: पक्का नहीं" (समय 3.18, रोक 3.78) |
| 4.80 | — | — | words line2 "न रोक पाए → Post Office ज़िम्मेदार नहीं" (Post Office 4.80, ज़िम्मेदार 9.45) |
| 9.45 | — | — | highlight band behind "ज़िम्मेदार नहीं" |

## s136
Continues: s135
Section label: PART 7 · CHANGES AND RETURNS
Idea: then the second fee is refunded; new idea: an inward foreign MO is paid under domestic eMO rules unless a foreign-service instruction says otherwise. In: cut. Framing: wide, still.
Layout: #refund = s135 screen; pill in slot y 800–900. #inward: heading x 160–1760, y 220–360 (English 60 px, Hindi 38 px beneath); white rule card x 160–1760, y 440–900: line "खास foreign-service instruction न हो" y 540, ink arrow down y 610–690, red-bordered box y 720–880 for the result.
Shots: #refund 0.00, #inward 3.23
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s135 end state held |
| 0.52 | — | — | pop green pill "तब second fee वापस" |
| 3.23 | wide | — | #inward: rule card empty frame on screen |
| 3.43 | — | — | write **Inward foreign money order**; "आवक विदेशी मनीऑर्डर" fades beneath; "का payment" at 5.59 |
| 6.31 | — | — | words "खास foreign-service instruction न हो" (खास 7.67) |
| 9.41 | — | — | draw arrow; 9.85 write **domestic electronic money order** in box, "घरेलू इलेक्ट्रॉनिक मनीऑर्डर" beneath 0.5 later |

## s137
Continues: s136
Section label: PART 7 · CHANGES AND RETURNS
Idea: "…के नियम लगते हैं"; then usual payment at the payee's address, to the payee or an authorised person, with ID and acquittance. In: cut. Framing: wide, still.
Layout: #address: payee-house-icon x 1320–1760, y 300–780 (right = payee side); ink ₹ arrow from x 1000 into the door; left column x 160–1240: L1 y 280, L2 y 480, L3 y 680 (each a white pill, 44 px).
Shots: #inward 0.00, #address 1.34
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s136 end state; 0.00 write "के नियम" after the box |
| 1.34 | wide | — | #address: payee-house-icon already placed |
| 2.20 | — | — | write L1 "आम तौर पर: payee के पते पर"; 3.86 draw ₹ arrow to the door |
| 5.58 | — | — | words L2 "Payee, या उसका authorised व्यक्ति" (authorised 7.48) |
| 9.06 | — | — | words L3 "पहचान + acquittance के साथ" (acquittance 10.14) |

## s138
Continues: s137
Section label: PART 7 · CHANGES AND RETURNS
Idea: acquittance = written receipt of money; then: payee not found, or can't take the money now. In: cut. Framing: wide, still.
Layout: #address as s137 + stamp-edged key-term chip x 160–1240, y 800–960. #retain: payee-house-icon same place (door outline turns slate dashed); left card x 160–1240, y 220–420 (two lines, 40 px); reserved rows for s139–s140 below.
Shots: #address 0.00, #retain 4.38
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s137 end; highlight "acquittance" in L3; chip writes **Acquittance** |
| 1.10 | — | — | write under it "पैसा पाने की लिखित पावती" |
| 4.38 | wide | — | #retain: house icon + empty card; write "Payee पते पर न मिले" |
| 6.52 | — | — | write second line "या कहे: अभी पैसा नहीं ले सकता" |

## s139
Continues: s138
Section label: PART 7 · CHANGES AND RETURNS
Idea: then the money order is kept at most 7 days, counted from presentation or the date sent for payment. In: cut. Framing: wide; push-in 8 % on #pill at 2.64, returns by 5.80.
Layout: as #retain; red retention pill #pill x 160–1240, y 480–600 (white text 52 px); count line y 650–760 (40 px, two lines).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s138 end state held |
| 2.64 | push-in 8 % on #pill | — | pop #pill "7 दिन तक" |
| 5.80 | wide | — | camera back |
| 6.18 | — | — | words "गिनती: presentation से, या payment के लिए भेजने की तारीख से" (presentation 6.18, भेजे 8.76) |

## s140
Continues: s139
Section label: PART 7 · CHANGES AND RETURNS
Idea: whichever applies; after that, action on the first working day; a foreign-service instruction may set it differently. In: cut. Framing: wide, still.
Layout: as s139; #pill grows right to x 1240 holding the full line; sand note x 160–1240, y 820–960 with a yellow bar.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s139 end state held |
| 1.72 | — | — | write grey "(जो लागू हो)" at the end of the count line |
| 3.52 | — | — | grow #pill; write ", फिर पहला working day" → pill reads "7 दिन तक, फिर पहला working day" |
| 4.18 | — | — | highlight "working day" |
| 8.32 | — | — | sand note words "खास foreign-service instruction → अलग व्यवस्था भी" (अलग 10.68) |

## s141
Continues: no
Section label: PART 7 · CHANGES AND RETURNS
Idea: remember returns by the money's direction; an undeliverable inward MO goes back to its origin country. In: cut. Framing: wide, still.
Layout: heading y 200 centred (red 52 px). globe-arrow x 660–1260, y 280–880 (scale 1). Left label card x 110–620, y 340–560 ("Inward undeliverable" bold 44 px, Hindi beneath, then "→ origin देश"). Right label slot x 1300–1810, y 340–560 reserved.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | globe (no arrows) on screen; write heading "वापसी: पैसे की दिशा से" |
| 4.10 | — | — | draw #arrow-in (into the India pin) |
| 4.10 | — | — | write **Inward undeliverable**; "आवक, जो बँट न सका" fades beneath 0.5 later |
| 7.14 | — | — | write "→ origin देश" (देश 8.10) |
| 10.16 | — | — | draw a dashed ink return arrow from the India pin back to #arrow-in's start |

## s142
Continues: s141
Section label: PART 7 · CHANGES AND RETURNS
Idea: an outward MO returned as undeliverable goes back to the remitter. In: cut. Framing: wide, still.
Photo: return-to-sender-envelope — small paper cut-out x 1460–1780, y 640–900, tilted 1.5°, white border, caption "Return to sender" + credit; without it the screen holds as is.
Layout: as s141; right label card x 1300–1810, y 340–560.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s141 end state; draw #arrow-out (India pin → right edge) |
| 0.00 | — | — | write **Outward लौटा**; "जावक" fades beneath 0.5 later |
| 4.72 | — | — | draw dashed return arrow from the right edge back to the India pin |
| 5.58 | — | — | write "→ remitter" (remitter 5.98); slide in the photo |
| 7.62 | — | — | hold: both directions read |

## s143
Continues: no
Section label: PART 7 · CHANGES AND RETURNS
Idea: if it can't go back to the remitter either, two rules: void and forfeiture; void = end of the second month after the month of issue. In: cut. Framing: wide, still.
Layout: grey label "Regulations 154 और 155" x 160, y 200 (36 px). source-postmark x 1500–1780, y 190–470: arc-top "POST OFFICE REGULATIONS", arc-bottom "2024". White card x 160–1440, y 260–960: void row y 290–620 (**Void** 64 px + Hindi "शून्य"; text 44 px y 470), divider, forfeited row y 650–940.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | label, postmark and empty card on screen |
| 0.24 | — | — | write **Void**, "शून्य" beneath 0.5 later |
| 1.16 | — | — | write **Forfeited**, "ज़ब्त" beneath 0.5 later (forfeited row) |
| 3.81 | — | — | words "issue के बाद दूसरे महीने का अंत" (issue 4.39, दूसरे 6.51, अंत 8.01) |

## s144
Continues: s143
Section label: PART 7 · CHANGES AND RETURNS
Idea: when neither payee nor remitter has been paid; the issuing office treats it as void. Example: issued in March → end of May. In: cut. Framing: wide; push-in 8 % on #example at 11.36, returns by 12.90.
Layout: as s143; grey condition line in the void row y 540 (38 px); #example chip (sand, x 760–1420, y 300–400) inside the void row's right side.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s143 end state; words grey "payee और remitter दोनों को payment नहीं" |
| 4.40 | — | — | write "→ issuing office: void" after it |
| 6.74 | — | — | highlight "Void" |
| 8.84 | — | — | pop #example "March में issue" |
| 11.36 | push-in 8 % on #example | — | write "→ May के अंत तक" |
| 12.90 | wide | — | camera back |

## s145
Continues: s144
Section label: PART 7 · CHANGES AND RETURNS
Idea: second rule: still unpaid 3 years after booking → forfeited; the amount becomes Government of India revenue. In: cut. Framing: wide, still.
Layout: as s144; forfeited row text y 800 (44 px); "Government revenue" bold with Hindi beneath y 860–940.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s144 end state held |
| 0.84 | — | — | words "booking से 3 साल" (3 साल 1.60) |
| 3.76 | — | — | write grey "बाद भी unpaid रकम" |
| 5.58 | — | — | highlight "Forfeited" |
| 8.14 | — | — | write "→ **Government revenue**"; "सरकारी राजस्व" fades beneath 0.5 later |

## s146
Continues: no
Section label: PART 7 · CHANGES AND RETURNS
Idea: now the Post Office Guide Part II's paper procedure for foreign money orders; for questions asked directly on the Guide. In: cut. Framing: wide, still.
Photo: india-money-order-form — paper cut-out x 1240–1760, y 260–860, tilted 1.5°, white border, soft shadow, grey caption "Money order form" + credit; drawn stand-in complaint-form-sheet in the same place if missing.
Layout: title x 160–1180, y 220–380 (**Post Office Guide Part II** 60 px, Hindi beneath); subtitle y 440 (44 px); question line y 560 (40 px); note slot (sand, yellow bar) x 160–1180, y 680–880.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | empty title area + photo frame shadow on screen |
| 0.18 | — | — | write **Post Office Guide Part II**; "पोस्ट ऑफिस गाइड भाग II" fades beneath |
| 2.18 | — | — | words "Foreign money order: paper वाली प्रक्रिया" (paper 3.96) |
| 3.96 | — | — | slide in the photo |
| 5.30 | — | — | write grey "सवाल सीधे Guide पर →" |

## s147
Continues: s146
Section label: PART 7 · CHANGES AND RETURNS
Idea: these names help for Guide questions, but forms don't prove a service runs today; then the three forms, starting MO-8. In: cut. Framing: wide, still.
Component: compare-table — two columns ("Form" | "किसके लिए"), three rows, no source line; red header row; yellow outline moves to the row being read.
Layout: #intro as s146. #forms: complaint-form-sheet x 170–330 (scale 0.4) beside title "Post Office Guide Part II · तीन forms" y 200; table x 160–1760, y 300–860 (rows y 360/520/680, form names 56 px red bold, text 42 px); grey note y 900–960.
Shots: #intro 0.00, #forms 8.22
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s146 end state; write "ये नाम काम के" (नाम 1.12) |
| 3.24 | — | — | sand note words "Forms साबित नहीं करते: आज outward service चालू है" (चालू 7.30) |
| 8.22 | wide | — | #forms: title, empty table, note "Forms ≠ आज service चालू होने का सबूत" |
| 10.84 | — | — | write row1 **MO-8**; outline row1 |
| 12.68 | — | — | write "साधारण inland form;" |

## s148
Continues: s147
Section label: PART 7 · CHANGES AND RETURNS
Idea: MO-8 also ran for Bhutan, Burma, Nepal; MO-7 is the form for rupee foreign orders. In: cut. Framing: wide, still.
Layout: as s147 #forms.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s147 end state held |
| 0.40 | — | — | words "Bhutan, Burma, Nepal भी" (Burma 1.32, Nepal 2.40) → row1 reads "साधारण inland form; Bhutan, Burma, Nepal भी" |
| 4.82 | — | — | write row2 **MO-7**; outline moves to row2 |
| 5.80 | — | — | write "rupees वाले foreign orders" |

## s149
Continues: s148
Section label: PART 7 · CHANGES AND RETURNS
Idea: MO-9 for sterling orders; then the form rule: the remitter fills it, in ink, clear letters, signature or thumb mark. In: cut. Framing: wide, still.
Layout: #forms as s148. #pills1: complaint-form-sheet x 140–560, y 260–860; pill stack x 640–1780: P1 y 220–330 (white pill, 42 px) with grey sub-line y 345–405 (36 px); P2 y 440–540; P3 y 580–700; P4 y 730–890.
Shots: #forms 0.00, #pills1 5.33
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s148 end state; write row3 **MO-9**; outline moves to row3 |
| 1.70 | — | — | write "sterling वाले foreign orders" |
| 5.33 | wide | — | #pills1: form sheet on screen; write P1 "Form: remitter भरे और sign करे" |
| 8.31 | — | — | words grey sub-line "Ink · साफ़ अक्षर · signature या अंगूठे का निशान" (साफ़ 9.21, signature 11.57, अंगूठे 12.75) |
| 11.57 | — | — | underline the form sheet's bottom line (the one annotation) |

## s150
Continues: s149
Section label: PART 7 · CHANGES AND RETURNS
Idea: a form without signature or thumb mark wasn't accepted; both parties' names and addresses… In: cut. Framing: wide, still.
Layout: as s149 #pills1.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s149 end state held |
| 0.48 | — | — | words P2 (slate pill) "बिना signature / अंगूठे का निशान → form नहीं लिया जाता" (form 3.58, नहीं 4.84) |
| 4.84 | — | — | slate cross at P2's right end |
| 6.08 | — | — | words P3 "दोनों पक्षों के नाम और पते" (पते 8.16) |

## s151
Continues: s150
Section label: PART 7 · CHANGES AND RETURNS
Idea: …complete enough to identify and avoid wrong payment; at a Branch Post Office the BO sends the filled form… In: cut. Framing: wide, still.
Layout: as s150; P4 holds a small post-office-icon (scale 0.25, sign "BO") at its left, x 650–740.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s150 end state held |
| 0.72 | — | — | write "पूरे" in P3; 1.36 words grey under P3 "ताकि पहचान हो, गलत payment न हो" (गलत 3.20) |
| 5.05 | — | — | pop P4 with the post-office-icon |
| 7.75 | — | — | write **BO** in P4 |

## s152
Continues: s151
Section label: PART 7 · CHANGES AND RETURNS
Idea: …to its Account Office for checking; once returned, the applicant hands it in with amount and commission. In: cut. Framing: wide, still.
Layout: as s151; P4 sub-line y 840 (36 px grey).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s151 end state held |
| 1.00 | — | — | write "→ **Account Office** जाँच" (जाँच 2.26) → P4 reads "BO → Account Office जाँच" |
| 2.26 | — | — | highlight "जाँच" |
| 4.06 | — | — | words P4 sub-line "लौटने पर: रकम + commission के साथ" (रकम 6.82, commission 7.94) |

## s153
Continues: no
Section label: PART 7 · CHANGES AND RETURNS
Idea: sterling form: remitter writes the sterling amount with no penny fraction; the Post Office writes the Indian-currency equal; payment abroad in local currency… In: cut. Framing: wide, still.
Layout: complaint-form-sheet x 140–560, y 260–860 with "£" (left) and "₹" (right) written large on it; heading x 640–1760, y 220 (**MO-9 · Sterling form** 56 px, Hindi "स्टर्लिंग form" beneath); lines y 420, 580, 740 (42 px, white cards).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | form sheet with "£" + heading on screen |
| 1.48 | — | — | words line1 "Remitter: sterling की रकम, penny fraction के बिना" (penny 3.96, fraction 5.12) |
| 5.12 | — | — | highlight "fraction के बिना" |
| 6.24 | — | — | words line2 "Post Office: बराबर Indian currency" (Indian 7.12); write "₹" on the sheet at 8.14 |
| 10.48 | — | — | words line3 "विदेश में payment: वहाँ की currency" (currency 12.64) |

## s154
Continues: s153
Section label: PART 7 · CHANGES AND RETURNS
Idea: …and local payment rules; then more Guide points that come up in questions: the advice-of-payment fee paid in stamps on the form. In: cut. Framing: wide, still.
Layout: #sterling as s153. #pills2: heading x 160–1760, y 210 (red 52 px); pills x 160–1760: P1 y 300–440 (with sub-line), P2 y 470–590, P3 y 620–740, P4 y 770–900 (42 px).
Shots: #sterling 0.00, #pills2 2.31
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s153 end state; write "और वहाँ के नियम" at the end of line3 |
| 2.31 | wide | — | #pills2: write heading "Guide की और बातें" |
| 3.97 | — | — | write grey "(सवालों में आती हैं)" beside it |
| 5.93 | — | — | write P1 **Advice of payment** fee |
| 7.97 | — | — | write "→ form पर postage stamps से" (stamps 9.11) |

## s155
Continues: s154
Section label: PART 7 · CHANGES AND RETURNS
Idea: then "AP" was written on the remitter's receipt; AP = advice of payment; exception: New Caledonia. In: cut. Framing: wide, still.
Layout: as s154 #pills2.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s154 end state held |
| 0.24 | — | — | words P1 sub-line "remitter की receipt पर 'AP'" (AP 1.68) |
| 3.64 | — | — | write P2 "AP = **advice of payment**"; "भुगतान की सूचना" fades beneath 0.5 later |
| 8.28 | — | — | write P3 **Exception**: New Caledonia ("अपवाद" under Exception); New Caledonia at 9.78 |

## s156
Continues: s155
Section label: PART 7 · CHANGES AND RETURNS
Idea: Burma: acknowledgement only if the AP fee was paid; then a change/refund request went in writing to the booking Postmaster. In: cut. Framing: wide, still.
Layout: #pills2 as s155; P4 y 770–900. #request: written-request x 160–600, y 260–880; white card x 680–1760, y 220–940: heading y 280 (red 50 px), lines y 420, 570, 720, 860 (42 px).
Shots: #pills2 0.00, #request 7.32
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s155 end state held |
| 0.50 | — | — | words P4 "Burma: AP fee दी हो तो ही acknowledgement" (acknowledgement 1.34, fee 6.04) |
| 7.32 | wide | — | #request: written-request + card; heading "बदलाव या refund की request" (refund 8.60) |
| 10.16 | — | — | words line1 "लिखकर → booking वाले **Postmaster** को" (Postmaster 11.72) |

## s157
Continues: s156
Section label: PART 7 · CHANGES AND RETURNS
Idea: with the order's full details and the remitter's receipt; a returned non-payable order gets its value back… In: cut. Framing: wide, still.
Layout: as s156 #request.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s156 end state; words line2 "साथ: order का पूरा विवरण + remitter की receipt" (receipt 3.06) |
| 4.06 | — | — | words line3 "लौटा non-payable order → value वापस" (non-payable 5.30, value 7.10) |
| 7.46 | — | — | green tick at line3's end |

## s158
Continues: s157
Section label: PART 7 · CHANGES AND RETURNS
Idea: …but not the original commission; then inward foreign orders are paid in India in Indian currency; and "D" offices in the List of Post Offices… In: cut. Framing: wide, still.
Layout: #request as s157; line4 y 860. #exchange: heading x 160–1760, y 220–340 (**Inward foreign orders** 56 px, Hindi "आवक विदेशी orders" beneath); P1 white pill x 160–1760, y 400–540 (44 px); grey label y 600; P2 y 650–770; band slot y 820–960.
Shots: #request 0.00, #exchange 2.16
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s157 end state; write line4 "original commission" in slate |
| 0.88 | — | — | strike "original commission" (slate); 1.52 write "नहीं" |
| 2.16 | wide | — | #exchange: write heading **Inward foreign orders** |
| 3.88 | — | — | write P1 "**Office of Exchange** → Indian currency" ("विनिमय कार्यालय" under the term); 5.64 write grey "भारत में चुकाए जाते हैं" inside P1 |
| 8.52 | — | — | write grey label "List of Post Offices में" |
| 10.88 | — | — | pop P2 "'D' offices:" |

## s159
Continues: s158
Section label: PART 7 · CHANGES AND RETURNS
Idea: "D" offices are not money order offices; which service runs today with which country, and its terms, is set by instructions and agreements. In: cut. Framing: wide, still.
Layout: as s158 #exchange; sand closing band x 160–1760, y 820–960 with a yellow bar (40 px, two lines).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s158 end state held |
| 0.00 | — | — | write "money order नहीं" in P2 → "'D' offices: money order नहीं" (नहीं 1.26) |
| 2.34 | — | — | slide band in; words "आज कौन सी service, किस देश के साथ, किन शर्तों पर" (देश 4.18, शर्तें 6.90) |
| 8.84 | — | — | write "→ **instructions** और **agreements** तय करते हैं" (agreements 10.52) |
| 10.90 | — | — | highlight sweep behind "instructions और agreements"; hold to the cut |
## s160
Continues: no
Section label: PART 8 · MTSS
Idea: Part 8 opens: IMTS, money sent from abroad to a beneficiary in India. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 8 · भाग 8", English title "International Money Transfer Service", Hindi beneath "अंतरराष्ट्रीय धन अंतरण सेवा", progress "Part 8 of 11 · भाग 8 / 11"; stamp window holds a small globe-arrow (scale 0.3) and value "08". Then mould mail-flow into three stops around the globe.
Layout: #title: title text x 140–1180, stamp x 1300–1760, y 240–840. #flow: globe-arrow scale 0.87 x 700–1220, y 200–720; sender card x 120–620, y 340–500; beneficiary card x 1300–1800, y 340–500.
Shots: #title 0.00, #flow 4.68
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title, kicker and stamp on screen; write "International Money Transfer Service" |
| 1.80 | — | — | fade in Hindi title beneath; draw yellow underline |
| 2.92 | — | — | stamp "IMTS" big under the title |
| 4.68 | wide | — | #flow: globe-arrow on screen, India pin red |
| 5.12 | — | — | pop sender card "विदेश में बैठा व्यक्ति" (left) |
| 6.64 | — | — | draw #arrow-in |
| 7.56 | — | — | pop card "**Beneficiary**" / "भारत में" (right) |

## s161
Continues: s160
Section label: PART 8 · MTSS
Idea: the money goes through an authorised system; earlier postal ones were Western Union and MoneyGram. Framing: wide, still.
Layout: as s160 #flow; add pill x 610–1310, y 740–820 under the globe; earlier strip x 260–1660, y 860–980.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | globe with arrow in, sender card, beneficiary card held |
| 0.48 | — | — | pop red pill "authorised व्यवस्था" under the arrow |
| 1.24 | — | — | highlight "authorised" |
| 4.42 | — | — | write grey strip label "Post office की पहले की व्यवस्थाएँ:" |
| 6.84 | — | — | pop chip "**Western Union**" |
| 8.18 | — | — | pop chip "**MoneyGram**" |

## s162
Continues: no
Section label: PART 8 · MTSS
Idea: RBI's framework is MTSS; then how it works: overseas company → Indian agent → beneficiary. In: cut. Framing: wide, still.
Component: key-term — red stamp with "MTSS", English "Money Transfer Service Scheme", Hindi beneath "धन अंतरण सेवा योजना"; meaning card holds only the pill "RBI का framework"; no chips, no chain. Then cause-chain: three cards, left to right, red arrows.
Layout: #term: stamp x 140–760, meaning card x 820–1780, y 260–820. #chain: three cards x 140–640, 710–1210, 1280–1780, y 260–860; drawn ink icons (small globe, counter, rupee note).
Shots: #term 0.00, #chain 7.46
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | key-term stamp and empty meaning card on screen |
| 0.74 | — | — | pop pill "RBI का framework" |
| 2.64 | — | — | write "Money Transfer Service Scheme" |
| 3.40 | — | — | fade in Hindi beneath |
| 5.76 | — | — | stamp "MTSS" in the red stamp |
| 7.46 | wide | — | #chain: three empty cards and arrows on screen |
| 9.24 | — | — | write card 1 "विदेश की money transfer company" |

## s163
Continues: s162
Section label: PART 8 · MTSS
Idea: the company works with an authorised Indian agent, who pays the beneficiary. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | chain: card 1 written, cards 2–3 empty |
| 1.20 | — | — | write card 2 "**Indian agent**" / "भारत का authorised agent" |
| 2.92 | — | — | draw arrow card 1 → card 2 |
| 4.36 | — | — | pulse card 2 |
| 6.86 | — | — | write card 3 "**Beneficiary**" / "भारत में पैसा पाने वाला" |
| 7.90 | — | — | draw arrow card 2 → card 3 |

## s164
Continues: s163
Section label: PART 8 · MTSS
Idea: Department of Posts can be the Indian agent; then MTSS's first mark. Framing: wide, still.
Layout: #chain as s163; DoP pill inside card 2, y 700–800. #first: heading x 140–1780, y 190–270; globe-arrow scale 1.0 x 660–1260, y 290–890.
Shots: #chain 0.00, #first 8.02
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | chain held; pop pill "**Department of Posts**" / "डाक विभाग" in card 2 |
| 2.74 | — | — | write amber line "ज़रूरी authorisation के साथ" under the pill |
| 6.50 | — | — | underline "Indian agent" in card 2 (hand-drawn) |
| 8.02 | wide | — | #first: globe-arrow, no arrows; write heading "MTSS की पहली पहचान" |

## s165
Continues: s164
Section label: PART 8 · MTSS
Idea: MTSS is only inward personal remittance; outward is not allowed. Framing: wide, still.
Layout: green card x 1300–1800, y 300–540; slate card x 1300–1800, y 640–840.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and globe held |
| 0.88 | — | — | draw #arrow-in; pop green card "सिर्फ **Inward personal remittance**"; highlight "सिर्फ" |
| 3.46 | — | — | fade in Hindi in green card "भारत में आने वाला निजी पैसा" |
| 7.34 | — | — | draw #arrow-out in slate; write slate card "भारत से बाहर भेजना" |
| 9.10 | — | — | strike slate card; slate cross |

## s166
Continues: no
Section label: PART 8 · MTSS
Idea: what MTSS money may come for (allowed list, green). In: cut. Framing: wide, still.
Layout: heading x 140–1780, y 190–270; three rows x 260–1660, y 300–500, 520–720, 740–940, green tick at left of each.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | write heading "किस काम के लिए पैसा आ सकता है?" |
| 2.48 | — | — | pop row 1 "**Family maintenance**", green tick |
| 4.70 | — | — | fade in Hindi beneath "परिवार का खर्च" |
| 8.14 | — | — | pop row 2 "**Foreign tourists**", green tick |
| 8.64 | — | — | fade in Hindi "भारत घूमने आए" |

## s167
Continues: s166
Section label: PART 8 · MTSS
Idea: third allowed purpose; then the five not-allowed purposes, struck in slate. Framing: wide, still.
Layout: #not: heading y 190–270; five rows x 260–1660, y 290–420, 430–560, 570–700, 710–840, 850–980 (English 40 px, Hindi 32 px beneath).
Shots: #ok 0.00, #not 4.94
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and two allowed rows held |
| 2.12 | — | — | pop row 3 "**Foreign students**", green tick |
| 2.62 | — | — | fade in Hindi "भारत में पढ़ रहे · निजी खर्च" |
| 4.94 | wide | — | #not: write heading "किस काम के लिए नहीं: पाँच बातें" |
| 8.14 | — | — | write slate "**Trade payments**" / "व्यापार का भुगतान"; strike at 8.90 |
| 9.54 | — | — | write "**Property**" / "property खरीदना"; strike at 10.30 |
| 11.06 | — | — | write "**Investment**" / "निवेश"; strike at 11.80 |
| 12.26 | — | — | write "**NRE credit**" / "NRE खाते में credit"; strike at 14.30 |

## s168
Continues: s167
Section label: PART 8 · MTSS
Idea: fifth not-allowed item; NRE meaning; same amount, different purpose. Framing: wide, still.
Layout: #nre: red stamp x 260–860, meaning card x 920–1660, y 300–780. #purpose: heading y 190–270; two cards x 160–900 and 1020–1760, y 320–820; "=" disc between at x 920–1000.
Shots: #not 0.00, #nre 3.66, #purpose 7.62
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | four struck slate rows held |
| 0.42 | — | — | write "**Charity या trust को दान**" / "charitable संस्थाएँ या trusts"; strike at 2.90 |
| 3.66 | wide | — | #nre: stamp "NRE" |
| 5.40 | — | — | write "Non-Resident External" |
| 6.52 | — | — | fade in Hindi "खाता" beneath |
| 7.62 | wide | — | #purpose: write heading "रकम बराबर हो, तब भी"; two cards each with a drawn rupee note |
| 8.06 | — | — | pop "=" between the rupee notes |
| 9.62 | — | — | write left "परिवार का खर्च", green tick |
| 11.50 | — | — | write right "**Business payment**" in slate |

## s169
Continues: s168
Section label: PART 8 · MTSS
Idea: two separate purposes; then the MTSS limits table, row 1. Framing: wide; push-in 8 % on #r1-value at 10.83, returns to wide by 12.50.
Component: compare-table — two columns, header "सवाल | सीमा" in red, four rows (one per spoken line), no outline yet.
Layout: #table: title x 140–1560, y 180–240; table x 140–1560, y 250–960 (header 250–310, rows 310–440, 440–570, 570–700, 700–960; column split x 760); source-postmark scale 0.6 x 1600–1780, y 760–940 with "RBI · Master Circular on MTSS".
Shots: #purpose 0.00, #table 2.07
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | purpose cards held |
| 0.90 | — | — | strike "Business payment"; pop amber pill "दो अलग purpose" under the cards |
| 2.07 | wide | — | #table: empty table and postmark on screen |
| 2.25 | — | — | write title "MTSS की तीन सीमाएँ"; grey "तीनों अलग सवालों के जवाब" at 5.75 |
| 8.05 | — | — | write row 1 left "एक remittance" |
| 10.83 | — | — | write row 1 right "USD 2,500 तक"; highlight; push-in |

## s170
Continues: s169
Section label: PART 8 · MTSS
Idea: row 2 question: how many times a beneficiary may receive. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table, row 1 filled, postmark held; write row 2 left "एक beneficiary, एक calendar year" |
| 2.56 | — | — | pop grey "?" in row 2 right cell |

## s171
Continues: s170
Section label: PART 8 · MTSS
Idea: 30 times a calendar year; cash up to ₹50,000, including ₹50,000. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table held, "?" in row 2 |
| 1.26 | — | — | swap "?" → "30 बार तक"; highlight |
| 4.22 | — | — | write row 3 left "Cash" |
| 5.96 | — | — | write row 3 right "₹50,000 तक"; highlight |
| 7.52 | — | — | write amber note beneath "(₹50,000 भी शामिल)" |

## s172
Continues: s171
Section label: PART 8 · MTSS
Idea: how is an amount above ₹50,000 paid? Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | three rows held; write row 4 left "₹50,000 से ऊपर" |
| 2.98 | — | — | pop grey "?" in row 4 right cell |

## s173
Continues: s172
Section label: PART 8 · MTSS
Idea: four ways: account-payee cheque, DD, payment order, bank credit. Framing: wide, still.
Layout: row 4 right cell holds a 2×2 grid of chips (each ~380×110), English bold with Hindi 32 px beneath; cheque-leaf scale 0.25 in chip 1, bank-icon scale 0.25 in chip 4.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; swap "?" → chip "**Account-payee cheque**" with cheque-leaf |
| 0.60 | — | — | fade in Hindi "खाता-प्राप्तकर्ता चेक" |
| 1.66 | — | — | pop chip "**DD**" / "demand draft" |
| 3.32 | — | — | pop chip "**Payment order**" / "भुगतान आदेश" |
| 5.10 | — | — | pop chip "**Bank credit**" with bank-icon; Hindi "beneficiary के खाते में सीधा" at 6.10 |

## s174
Continues: no
Section label: PART 8 · MTSS
Idea: exception: a foreign tourist may get more in cash; such deals are recorded for audit. In: cut. Framing: wide, still.
Layout: grey strip "Cash → ₹50,000 तक" x 140–1500, y 190–270; yellow-bordered exception card x 140–1500, y 300–960 (two rows); source-postmark scale 0.6 x 1580–1780, y 760–940.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | cash strip, empty exception card and postmark on screen; write card label "खास हालात में" |
| 1.18 | — | — | write row 1 "**Foreign tourist**" |
| 2.08 | — | — | write "→ cash में ज़्यादा रकम भी"; highlight "ज़्यादा" |
| 5.08 | — | — | draw small ledger icon; write row 2 "पूरा विवरण दर्ज" |
| 7.76 | — | — | write "audit या inspection के लिए" |

## s175
Continues: no
Section label: PART 8 · MTSS
Idea: calendar year = 1 January to 31 December; the 30-limit is per beneficiary, all senders together. In: cut. Framing: wide, still.
Layout: #year: term x 160–1760, y 220–380; bar x 200–1720, y 520–600; pins above. #count: counter card x 1200–1760, y 330–770; three Sender tokens x 160–560 at y 280, 500, 720; source-postmark scale 0.5 x 1620–1780, y 840–1000.
Shots: #year 0.00, #count 4.54
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | write "**Calendar year**", bar outline on screen |
| 0.50 | — | — | fade in Hindi "कैलेंडर वर्ष" |
| 1.36 | — | — | pop pin "1 January"; grow bar fill |
| 2.66 | — | — | pop pin "31 December" |
| 4.54 | wide | — | #count: pop counter card "30" / "की सीमा" |
| 6.12 | — | — | write "एक beneficiary की" on the card |
| 7.50 | — | — | pop three "**Sender**" tokens; draw arrows into the card |
| 8.04 | — | — | write amber label "सभी senders मिलाकर" |

## s176
Continues: no
Section label: PART 8 · MTSS
Idea: trap: "each sender may send 30 times separately" is wrong; then an example begins. In: cut. Framing: wide, still.
Component: myth-fact — myth card "Option:" pill (no English MYTH label), fact card green, no reason lines, no postmark.
Layout: #trap: myth card x 160–1760, y 200–500; fact card x 160–1760, y 560–860. #example: counter card x 560–1360, y 260–860.
Shots: #trap 0.00, #example 6.09
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card with slate pill "Option में" |
| 0.94 | — | — | write "हर sender अलग से 30 बार" |
| 5.14 | — | — | strike "अलग से 30 बार"; slate cross; slate "गलत" |
| 5.60 | — | — | write fact "एक beneficiary: 30 बार, सभी senders मिलाकर" green |
| 6.09 | wide | — | #example: counter card, grey kicker "एक example" |
| 7.59 | — | — | write "एक beneficiary" |
| 8.95 | — | — | write "इस calendar year में"; counter shows "0" |

## s177
Continues: s176
Section label: PART 8 · MTSS
Idea: 30 already received; one more small remittance crosses the count. Framing: wide, still.
Layout: small drawn envelope x 160–440, y 440–620.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | counter card held; count 0 → 30 (0.00–2.00) |
| 2.20 | — | — | write "MTSS remittances मिल चुके" |
| 4.08 | — | — | slide envelope in from left; label "छोटी सी remittance" at 4.50 |
| 6.16 | — | — | swap counter 30 → 31 |
| 7.38 | — | — | color "31" slate; strike; slate cross; slate "30 की गिनती पार" |

## s178
Continues: no
Section label: PART 8 · MTSS
Idea: within USD 2,500 does not mean all in cash. In: cut. Framing: wide, still.
Layout: myth strip x 160–1760, y 200–380; lower cards (s179) x 160–860 and 1060–1760, y 480–860.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | white strip on screen with grey "एक अलग बात" |
| 2.18 | — | — | write "Remittance USD 2,500 के अंदर" |
| 6.78 | — | — | write "= पूरी cash में" |
| 7.72 | — | — | color strip text slate; strike "पूरी cash में"; slate cross |

## s179
Continues: s178
Section label: PART 8 · MTSS
Idea: the cash limit is a separate question; then identity: the paying office checks it is the beneficiary. Framing: wide, still.
Layout: #id: id-card scale 1 x 140–600, y 300–620; term card x 680–1780, y 190–330; check card x 680–1780, y 360–560.
Shots: #two 0.00, #id 3.02
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | struck strip held; pop left card "एक remittance → USD 2,500 तक" |
| 0.40 | — | — | pop right card "Cash → ₹50,000 तक"; highlight |
| 1.28 | — | — | pop "≠" between; write "अलग सवाल" |
| 3.02 | wide | — | #id: id-card; grey kicker "अब पहचान" |
| 4.28 | — | — | write "**Paying office**" / "भुगतान करने वाला office" |
| 7.04 | — | — | write check row "लेने वाला = वही beneficiary"; green tick at 8.88 |

## s180
Continues: s179
Section label: PART 8 · MTSS
Idea: KYC is done; a reference number is not ID proof; no exemption for small amounts. Framing: wide, still.
Layout: slate row x 680–1780, y 600–720; row x 680–1780, y 760–900.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | id-card, term, one check row held |
| 0.92 | — | — | write check row 2 "लागू **KYC** जाँच"; green tick at 2.36 |
| 3.44 | — | — | write slate row "सिर्फ reference number जानना = पहचान का सबूत" |
| 7.24 | — | — | strike "= पहचान का सबूत"; slate cross |
| 8.58 | — | — | write "रकम छोटी हो, तब भी" |
| 11.80 | — | — | write "पहचान से कोई छूट नहीं"; highlight "छूट नहीं" |

## s181
Continues: no
Section label: RECAP · PARTS 7–8
Idea: recap R4 envelope; first keyword. In: fade 0.5. Framing: wide, still.
Component: recap-card — flap "RECAP · दोहराव", red title "Parts 7–8", seal "5"; five rows (English bold, Hindi beneath, pill right), each written on its word and ticked green.
Layout: envelope x 260–1660, y 190–990; flap 190–330; rows from y 340, 124 px each.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap, title and seal on screen |
| 5.26 | — | — | write row 1 "**Second fee**" / "दूसरी fee" |
| 6.20 | — | — | pop pill "नाम या पता बदलना" |

## s182
Continues: s181
Section label: RECAP · PARTS 7–8
Idea: second fee ticks; return to origin. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, row 1 held |
| 0.34 | — | — | tick row 1 green |
| 2.90 | — | — | add to pill "· न हो तो वापस" |
| 4.48 | — | — | write row 2 "**Return to origin**" / "undeliverable inward → origin देश" |
| 7.34 | — | — | tick row 2 green |
| 9.56 | — | — | pop pill "Outward → remitter" |

## s183
Continues: s182
Section label: RECAP · PARTS 7–8
Idea: Guide forms MO-8, 7, 9; AP. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held, ticked |
| 2.78 | — | — | write row 3 "**MO-8**" |
| 4.58 | — | — | add ", 7" |
| 6.72 | — | — | add ", 9"; Hindi beneath "Guide के forms"; tick green at 7.00 |
| 8.78 | — | — | pop pill "AP = advice of payment" |

## s184
Continues: s183
Section label: RECAP · PARTS 7–8
Idea: MTSS only inward personal; USD 2,500 per remittance; 30 times. Framing: wide, still.
Layout: globe-arrow scale 0.15 in row 4's pill, arrow-in only.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 held; write row 4 "**MTSS**" |
| 2.36 | — | — | fade in Hindi "सिर्फ inward personal remittance"; pop small globe-arrow, draw #arrow-in |
| 3.40 | — | — | tick row 4 green |
| 5.34 | — | — | write row 5 "**USD 2,500**" / "एक remittance में"; tick at 6.80 |
| 7.92 | — | — | pop pill "30 बार / साल" |

## s185
Continues: s184
Section label: RECAP · PARTS 7–8
Idea: cash up to ₹50,000; recap holds. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | five rows held, all ticked |
| 1.32 | — | — | add to row 5 pill "· cash ₹50,000 तक"; highlight |
| 2.30 | — | — | hold to the cut |

## s186
Continues: no
Section label: PART 9 · PARTNER SERVICES
Idea: Part 9 opens: WUMT = Western Union Money Transfer; DoP's service closed from 31 January 2024 afternoon. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 9 · भाग 9", English "Partner services", Hindi red "Western Union, MoneyGram और IPPB–Ria", progress "Part 9 of 11 · भाग 9 / 11", stamp value "09" with a drawn envelope; grey subtitle line used for WUMT.
Layout: #closed: left card x 140–980, y 220–560; drawn red round postmark x 1200–1660, y 200–660; lower rows (s187) x 140–1780, y 640–960.
Shots: #title 0.00, #closed 5.46
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title on screen; write subtitle "**WUMT**" |
| 2.00 | — | — | type "= Western Union Money Transfer" |
| 5.46 | wide | — | #closed: left card; write "Department of Posts की" |
| 7.16 | — | — | write "**Western Union** service" |
| 8.84 | — | — | stamp ring; write arc "31 Jan 2024, दोपहर" |
| 12.34 | — | — | stamp centre "बंद" |

## s187
Continues: s186
Section label: PART 9 · PARTNER SERVICES
Idea: announced 2 February 2024; only a postal partnership ended, MTSS not closed. Framing: wide, still.
Component: myth-fact — two rows only: green fact first, slate struck myth below.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | left card and "बंद" postmark held |
| 0.50 | — | — | write grey line in card "बताया गया: 2 February 2024" |
| 4.66 | — | — | write green row "सिर्फ एक postal partnership का अंत"; tick |
| 7.26 | — | — | write slate row "RBI की पूरी **MTSS** बंद" |
| 11.02 | — | — | strike "बंद"; slate cross |

## s188
Continues: no
Section label: PART 9 · PARTNER SERVICES
Idea: when it ran, Western Union payment had five steps; step 1 begins abroad. In: cut. Framing: wide, still.
Component: step-list — five rows (not four), red numbered badges, Hindi with English terms inline; last badge turns green.
Layout: heading x 140–1780, y 180–250; five rows x 140–1780, y 270–400, 410–540, 550–680, 690–820, 830–960; small icons at row right x 1640–1760.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "**Western Union** payment" with grey tag "जब service चलती थी"; empty row frames |
| 2.61 | — | — | pop "पाँच कदम" pill beside the heading |
| 5.37 | — | — | pop badge 1 with grey prefix "विदेश:" |
| 8.88 | — | — | write grey "Western Union location" after the prefix |

## s189
Continues: s188
Section label: PART 9 · PARTNER SERVICES
Idea: steps 1 and 2: form, money and charges; receipt with MTCN. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, badge 1 held |
| 0.52 | — | — | swap grey location text → "'To Send Money' form" |
| 2.50 | — | — | write ", रकम और charges" |
| 5.69 | — | — | badge 2; write "Receipt पर MTCN"; pop receipt-slip (scale 0.25) |
| 7.62 | — | — | highlight "MTCN" |

## s190
Continues: s189
Section label: PART 9 · PARTNER SERVICES
Idea: step 3: sender tells details; step 4 starts: beneficiary goes to the paying post office. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–2 held |
| 1.02 | — | — | badge 3; write "Beneficiary को विवरण" |
| 5.52 | — | — | badge 4 |
| 7.88 | — | — | pop post-office-icon (scale 0.3, sign "Post Office") at row 4 right |

## s191
Continues: s190
Section label: PART 9 · PARTNER SERVICES
Idea: step 4: receive form and ID; step 5: check, payment in rupees. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–3, badge 4 and icon held |
| 0.71 | — | — | write "Post office: 'To Receive Money' form और ID" |
| 3.65 | — | — | pop id-card (scale 0.25) beside the post office icon |
| 5.27 | — | — | badge 5; write "जाँच," |
| 8.49 | — | — | write "rupees में payment," |

## s192
Continues: s191
Section label: PART 9 · PARTNER SERVICES
Idea: and a receipt; no messenger or agent collection; don't mix with eMO. Framing: wide, still.
Component: compare-cards — two cards: left "Western Union" (red band), right "eMO" (yellow band); one fact each, no VS disc, no takeaway.
Layout: #mix: cards x 140–900 and 1020–1780, y 220–900; "≠" between, x 920–1000.
Shots: #steps 0.00, #mix 1.88
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | five steps held |
| 0.72 | — | — | write "receipt" in step 5; badge 5 color green |
| 1.88 | wide | — | #mix: left card "**Western Union**" |
| 3.32 | — | — | write "Messenger या agent से पैसा लेना" |
| 6.34 | — | — | color slate; strike; slate cross |
| 7.74 | — | — | right card "**eMO**" / "Electronic money order" |
| 9.48 | — | — | pop "≠" with grey "मत मिलाइए" |

## s193
Continues: s192
Section label: PART 9 · PARTNER SERVICES
Idea: in eMO an authorised person of the payee may collect; then MTCN's full form. Framing: wide, still.
Component: key-term — red stamp "MTCN", English meaning typed, Hindi beneath; no chips, no chain.
Layout: #mtcn: stamp x 140–760, y 220–620; meaning card x 820–1780, y 220–620; rows below (s194) y 660–980.
Shots: #mix 0.00, #mtcn 6.02
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards held |
| 2.12 | — | — | write in eMO card "Payee का authorised व्यक्ति payment ले सकता है" |
| 5.04 | — | — | green tick |
| 6.02 | wide | — | #mtcn: stamp and empty meaning card |
| 6.22 | — | — | stamp "MTCN" |
| 9.76 | — | — | type "Money Transfer Control Number"; Hindi "मनी ट्रांसफर कंट्रोल नंबर" at 11.90 |

## s194
Continues: s193
Section label: PART 9 · PARTNER SERVICES
Idea: "Tracking" is wrong; the reference identifies the transaction, the identity check decides who gets paid. Framing: wide, still.
Layout: slate row x 140–1780, y 660–780; chips x 140–940 and 1000–1780, y 820–980; id-card scale 0.2 in chip 2.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | MTCN stamp and meaning held |
| 0.74 | — | — | write slate row "Option: Money Tracking Control Number" |
| 3.76 | — | — | strike "Tracking"; slate cross; "गलत" |
| 4.58 | — | — | pop chip "Reference number → transaction की पहचान" |
| 10.82 | — | — | pop chip "पहचान की जाँच → पैसा किसे मिलेगा" with id-card; highlight "किसे" |

## s195
Continues: no
Section label: PART 9 · PARTNER SERVICES
Idea: MoneyGram, another partner; money came from abroad through chosen post offices. Partner dates card starts. In: cut. Framing: wide, still.
Component: timeline — moulded into a vertical dates card: three rows, key row yellow as it lands.
Layout: MoneyGram card x 140–960, y 200–600; dates card x 1020–1780, y 200–960 (heading, rows at y 300, 520, 740); lower-left strip x 140–960, y 640–980 (s197–s198).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | dates card "Partner तारीखें" with row 1 "WUMT बंद: 31 Jan 2024, दोपहर"; empty MoneyGram card |
| 0.66 | — | — | write "**MoneyGram**" / "मनीग्राम" |
| 1.94 | — | — | write grey "MoneyGram Payment Systems, Inc., USA" |
| 6.30 | — | — | pop pill "एक और partner" |
| 7.12 | — | — | draw arrow left → right; write "विदेश → चुने हुए post offices → भारत" |

## s196
Continues: s195
Section label: PART 9 · PARTNER SERVICES
Idea: launched 29 September 2011; a separate partner arrangement. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | MoneyGram card and dates row 1 held |
| 1.38 | — | — | write row 2 "MoneyGram: 29 Sept 2011"; highlight |
| 6.44 | — | — | pop amber pill in MoneyGram card "अलग partner व्यवस्था" |

## s197
Continues: s196
Section label: PART 9 · PARTNER SERVICES
Idea: a launch date doesn't prove the service is at every post office today. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | MoneyGram card and two date rows held |
| 0.50 | — | — | color MoneyGram card text to supporting grey |
| 2.60 | — | — | write strip row 1 "Launch की तारीख" in slate |
| 6.86 | — | — | write "= आज हर post office पर service" |
| 8.18 | — | — | strike "= आज हर post office पर service"; slate cross |

## s198
Continues: s197
Section label: PART 9 · PARTNER SERVICES
Idea: payment needs an active arrangement and a set service point; then IPPB. Framing: wide, still.
Layout: #ippb: IPPB card x 140–960, y 200–960 (header y 200–400, list rows from 420); dates card redrawn exactly as before.
Shots: #mg 0.00, #ippb 6.31
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | MoneyGram card, struck row and dates held |
| 1.04 | — | — | write green row 2 "Payment: चालू authorised व्यवस्था" |
| 4.14 | — | — | write "+ तय service point"; green tick at 5.24 |
| 6.31 | wide | — | #ippb: dates card (rows 1–2) and empty IPPB card; grey kicker "बाद की partnership" |
| 7.97 | — | — | write "**IPPB**"; Hindi "इंडिया पोस्ट पेमेंट्स बैंक" at 8.50 |

## s199
Continues: s198
Section label: PART 9 · PARTNER SERVICES
Idea: IPPB and Ria announced a partnership on 19 June 2024: inward remittance. Framing: wide, still.
Layout: globe-arrow scale 0.28 at IPPB card top-right x 780–950, y 220–390.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | IPPB card and dates rows 1–2 held; write grey "India Post Payments Bank + Ria Money Transfer" |
| 3.82 | — | — | write dates row 3 "IPPB–Ria: 19 June 2024"; highlight |
| 8.40 | — | — | pop small globe-arrow |
| 10.50 | — | — | draw #arrow-in; write green "**Inward remittance**" |

## s200
Continues: s199
Section label: PART 9 · PARTNER SERVICES
Idea: easier receipt through the postal network, doorstep services; KYC by biometric authentication. Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | IPPB card header, three date rows held |
| 0.50 | — | — | write list 1 "Postal network से विदेश का पैसा पाना आसान" |
| 5.66 | — | — | write list 2 "**Doorstep financial services**" |
| 7.68 | — | — | write list 3 "**KYC**: verified biometric authentication" |
| 9.44 | — | — | add to dates row 3 "· biometric KYC" |

## s201
Continues: s200
Section label: PART 9 · PARTNER SERVICES
Idea: digital confirmation, paperless receipt; biometric checks identity, KYC is not waived. Framing: wide, still.
Component: myth-fact — fact card on top (green), myth card below (slate, "माफ़" struck); no reason lines.
Layout: #myth: fact card x 160–1760, y 220–520; myth card x 160–1760, y 580–880.
Shots: #ippb 0.00, #myth 4.62
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | IPPB list (3 rows) and dates held |
| 0.76 | — | — | write list 4 "Confirmation digital · receipt paperless" |
| 4.62 | wide | — | #myth: write fact "Biometric से पहचान की जाँच" green |
| 7.42 | — | — | write myth "Biometric = **KYC** माफ़" in slate |
| 10.16 | — | — | strike "माफ़"; slate cross |
## s202
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: Part 10 opens; IFS = International Financial System, a UPU-made software. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 10 · भाग 10", title "IFS Money Order", Hindi "आईएफएस मनी ऑर्डर" in red with yellow underline, progress "भाग 10 / 11"; stamp window holds a small ink globe, value "10".
Layout: #title: title block x 160–1100, y 280–820; stamp x 1260–1720, y 260–820. #ifs: system-screen-icon x 160–820, y 250–700 (screen text "IFS" 96 px); label under it y 740–820; globe-arrow x 1140–1700, y 230–790 (no arrows yet); UPU pill x 1080–1760, y 840–970.
Shots: #title 0.00, #ifs 4.68
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter-title on screen after the wipe |
| 2.22 | — | — | write subtitle "International Financial System" (Inter 44 px); 2.72 fade "अंतरराष्ट्रीय वित्तीय प्रणाली" under it |
| 4.68 | — | — | #ifs: screen icon and globe; write "IFS" on the screen |
| 5.04 | — | — | pop pill "Universal Postal Union (UPU)"; 5.54 fade "विश्व डाक संघ" beneath |
| 10.90 | — | — | write label "UPU का software" under the screen |

## s203
Continues: s202
Section label: PART 10 · IFS MONEY ORDER
Idea: IFS runs remittances between participating postal operators; then IFS money order is India Post's own service. In: cut. Framing: wide, still.
Component: mail-flow — 3 stops only (abroad → IFS → India Post), no bottom band.
Layout: #flow: title "IFS Money Order" (Inter bold 64 px) x 160–1760, y 190–270, Hindi line y 280–340; three stop discs 280 px centred at x 330, 960, 1590, y 420–700; labels y 720–900.
Shots: #ifs 0.00 (continued), #flow 6.07
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s202 end state: IFS screen, globe, UPU pill |
| 3.22 | — | — | draw #arrow-in on the globe; 3.62 draw #arrow-out (remittances both ways) |
| 6.07 | — | — | #flow: write title "IFS Money Order"; 6.57 fade "आईएफएस मनी ऑर्डर" small beneath |
| 8.57 | — | — | pop stop 3: post-office-icon, sign "India Post" |
| 10.07 | — | — | type Hindi line "India Post की अपनी postal remittance service" under the title (40 px) |

## s204
Continues: s203
Section label: PART 10 · IFS MONEY ORDER
Idea: Inward comes through the international system; paid in India over India Post's eMO network. In: cut. Framing: wide, still.
Layout: as s203 #flow; stop 1 = small globe-arrow (scale 0.45) with #arrow-in drawn, stop 2 = system-screen-icon with "IFS".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s203 end state; pop stop 1 globe, write label "Inward" (Inter bold 44), 0.50 fade "विदेश से" |
| 2.18 | — | — | pop stop 2 screen "IFS", label "International system" + "अंतरराष्ट्रीय system" |
| 3.76 | — | — | draw arrow stop 1 → stop 2 |
| 6.38 | — | — | draw arrow stop 2 → stop 3 |
| 8.68 | — | — | write label under stop 3 "eMO network", 9.18 fade "इलेक्ट्रॉनिक मनी ऑर्डर नेटवर्क" |
| 10.22 | — | — | color stop 3 disc to soft yellow #fde9a6 |

## s205
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: IFS is not the Western Union service; two partner examples. In: cut. Framing: wide, still.
Layout: top row y 200–340: red card "IFS Money Order" x 160–760; slate card "Western Union partner service" x 960–1760 (Inter 44). Heading "IFS partners: दो उदाहरण" x 160–1760, y 400–470 (44 px). Two white partner cards y 520–900: x 160–900 and x 1020–1760 (Inter bold 56, Hindi 38 beneath).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | red card "IFS Money Order" on screen |
| 0.22 | — | — | slide in slate card "Western Union partner service" |
| 2.24 | — | — | strike the slate card; write "अलग service" in grey beneath it |
| 3.62 | — | — | write heading "IFS partners: दो उदाहरण" |
| 5.92 | — | — | pop card 1 "La Poste Group, France" |
| 9.26 | — | — | pop card 2 "United Arab Emirates"; 9.76 fade "संयुक्त अरब अमीरात" beneath |

## s206
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: Being a UPU member does not make a country an IFS partner; an operating agreement must be in force. In: cut. Framing: wide, still.
Component: myth-fact — pills "भ्रम" (slate) and "सही" (green) only; one reason line each; no English reason.
Layout: myth card x 160–1760, y 200–520 (line Inter/Hindi 52 px); fact card (sand) x 160–1760, y 580–960 (52 px); green postmark "सही" at x 1500–1720, y 640–900.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card with slate pill "भ्रम" |
| 0.76 | — | — | write "सिर्फ UPU member" |
| 4.12 | — | — | write "→ IFS partner" on the same line |
| 5.10 | — | — | strike "→ IFS partner" in slate; slate cross in circle at right |
| 6.78 | — | — | slide in fact card, green pill "सही" |
| 7.56 | — | — | write "Operating agreement चालू हो" (bold English, Hindi inline); 8.06 fade "परिचालन समझौता" under the term |
| 8.68 | — | — | highlight "चालू" |
| 9.38 | — | — | stamp green postmark "सही" |

## s207
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: IFS payment conditions, a held list of five. In: cut. Framing: wide; push-in 8 % on #r1 at 6.96, returns by 9.6.
Layout: white rule card x 160–1380, y 190–980: heading row y 210–300 ("IFS: payment की शर्तें", red 52 px); five rows y 330–450, 450–570, 570–690, 690–810, 810–930 (44 px). source-postmark x 1460–1760, y 600–900, arcs "India Post" / "IFS Money Order".
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | empty rule card with red top band |
| 0.24 | — | — | write heading "IFS: payment की शर्तें" |
| 1.30 | — | — | stamp source-postmark "India Post · IFS Money Order" |
| 6.96 | push-in 8 % on #r1 | — | write #r1 "USD 2,500 एक transaction"; highlight "USD 2,500" |
| 9.60 | return wide | — | — |
| 11.62 | — | — | write #r2 "30 transactions साल में"; highlight "30" |

## s208
Continues: s207
Section label: PART 10 · IFS MONEY ORDER
Idea: Paid in Indian rupees; cash up to ₹50,000; above that by cheque. Completes the list. In: cut. Framing: wide, still.
Layout: as s207; cheque-leaf (scale 0.3) sits at the right end of #r5 inside the card.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s207 end state (heading, #r1, #r2, postmark) |
| 1.06 | — | — | write #r3 "Indian rupees में" |
| 3.44 | — | — | write #r4 "Cash ₹50,000 तक"; 5.08 highlight "Cash" |
| 8.06 | — | — | highlight moves to "₹50,000" in #r4 |
| 10.54 | — | — | write #r5 "ऊपर → cheque"; draw cheque-leaf icon beside it |

## s209
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: The beneficiary gives the order's unique number and a valid ID; a UAE order's number is 9 digits. In: cut. Framing: wide, still.
Layout: heading "Beneficiary" (Inter bold 56) + "लाभार्थी देता है" (38) x 160–1760, y 190–300. Card A x 160–900, y 330–660: row of blank digit boxes + "Money order का unique number" (40). Card B x 1020–1760, y 330–660: id-card piece (scale 0.6) + "Valid पहचान" (40). Pill row y 700–800, x 160–1760.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | write heading "Beneficiary"; 0.50 fade "लाभार्थी देता है" |
| 1.94 | — | — | pop card A, write "Money order का unique number" |
| 3.50 | — | — | pop card B with id-card, write "Valid पहचान" |
| 5.46 | — | — | pop pill "UAE: 9 digits" at x 260–860 |
| 7.12 | — | — | highlight "9" |

## s210
Continues: s209
Section label: PART 10 · IFS MONEY ORDER
Idea: A France order's number is 26 digits; length depends on the partner, no universal length. In: cut. Framing: wide, still.
Layout: as s209; second pill x 1060–1660 in the pill row; note line x 160–1760, y 840–940 (44 px).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s209 end state |
| 0.00 | — | — | pop pill "France: 26 digits" |
| 1.48 | — | — | highlight "26" (the "9" highlight returns to plain) |
| 4.18 | — | — | write note "लंबाई partner के हिसाब से" |
| 6.68 | — | — | write "· कोई एक universal लंबाई नहीं" after it; 7.70 underline "नहीं" |

## s211
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: The accepted IDs: Passport · Voter ID · Driving licence · PAN · Aadhaar. In: cut. Framing: wide, still.
Layout: id-card piece x 160–640, y 300–640; "KYC record" pill under it x 160–640, y 700–800. List card x 740–1760, y 190–960: heading "पहचान के लिए" (48 red), five chips stacked y 300–420, 420–540, 540–660, 660–780, 780–900 (Inter bold 46).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | id-card and list card with heading "पहचान के लिए" |
| 1.52 | — | — | pop chip "Passport" |
| 2.40 | — | — | pop chip "Voter ID" |
| 4.24 | — | — | pop chip "Driving licence" |
| 5.76 | — | — | pop chip "PAN" |
| 7.02 | — | — | pop chip "Aadhaar" |
| 8.88 | — | — | pop pill "KYC record" under the id-card |

## s212
Continues: s211
Section label: PART 10 · IFS MONEY ORDER
Idea: A copy of the ID is kept for KYC; ID rules are those of the service being paid. Then: IFS has two kinds (table opens). In: cut. Framing: wide, still.
Component: compare-table — 2 columns (Urgent | Normal), 4 rows (Payment, Target, Validity, Beneficiary), no source line under it (postmark instead), built cell by cell over s213–s217.
Layout: #id as s211; rule line x 160–1760, y 870–960 (40 px). #table: title "IFS Money Order: दो प्रकार" x 140–1600, y 180–260 (48); table x 140–1780, y 270–880: label column x 140–520, Urgent x 520–1150, Normal x 1150–1780; header y 270–380; rows y 380–500, 500–620, 620–740, 740–880. Cells 36–40 px.
Shots: #id 0.00 (continued), #table 9.62
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s211 end state |
| 2.28 | — | — | slide a white "copy" sheet out from behind the id-card; write "→ copy" in the KYC pill |
| 3.42 | — | — | write rule line "पहचान की शर्तें: उसी service की, जिसका payment हो रहा है" |
| 5.00 | — | — | highlight "उसी service" |
| 9.62 | — | — | #table: empty table card with red header band |
| 9.80 | — | — | write title "IFS Money Order: दो प्रकार" |

## s213
Continues: s212
Section label: PART 10 · IFS MONEY ORDER
Idea: Urgent vs Normal on screen; Urgent is paid at a designated eMO office. In: cut. Framing: wide, still.
Layout: as s212 #table; post-office-icon (scale 0.3, sign "eMO") at the left of the Urgent Payment cell.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s212 end state; write header "Urgent" (white, bold 48); 0.50 fade "अत्यावश्यक" beneath |
| 1.36 | — | — | write header "Normal"; 1.86 fade "सामान्य" |
| 2.06 | — | — | write the four row labels "Payment · Target · Validity · Beneficiary", each with Hindi beneath ("भुगतान · लक्ष्य · वैधता · लाभार्थी") |
| 3.02 | — | — | highlight Urgent column (soft yellow band) |
| 5.30 | — | — | draw eMO office icon; write cell "तय eMO office" |

## s214
Continues: s213
Section label: PART 10 · IFS MONEY ORDER
Idea: Urgent: whatever the payee's address, the beneficiary goes to the office with details, ID and address proof. In: cut. Framing: wide, still.
Layout: as s213; id-card (scale 0.22) at the left of the Urgent Beneficiary cell; cell text two lines, 36 px.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s213 end state, Urgent column highlighted |
| 1.96 | — | — | draw small id-card in Urgent Beneficiary cell |
| 2.96 | — | — | write "details, ID" |
| 6.18 | — | — | write "और address proof" |
| 7.66 | — | — | write "लेकर office" (completes "details, ID और address proof लेकर office") |

## s215
Continues: s214
Section label: PART 10 · IFS MONEY ORDER
Idea: Normal is paid by the destination office of the payee's address; at the address or as per the office's notice. In: cut. Framing: wide, still.
Layout: as s214; payee-house-icon (scale 0.3) at the left of the Normal Payment cell.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s214 end state; highlight moves to Normal column |
| 2.64 | — | — | draw payee-house-icon; write Normal Payment cell "payee के पते वाला office" |
| 7.56 | — | — | write Normal Beneficiary cell "पते पर," |
| 9.58 | — | — | write "या सूचना पर" |

## s216
Continues: s215
Section label: PART 10 · IFS MONEY ORDER
Idea: Their periods differ: Urgent target 2 calendar days, validity 30 calendar days. In: cut. Framing: wide; push-in 6 % on the Target row at 4.72, returns by 7.9.
Layout: as s215; source-postmark (scale 0.4) x 1640–1760, y 150–270 beside the title.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s215 end state |
| 0.48 | — | — | stamp source-postmark "India Post · IFS Money Order" |
| 2.36 | — | — | highlight moves to Urgent column |
| 4.72 | push-in 6 % on Target row | — | write Urgent Target "2 calendar days" |
| 7.90 | return wide | — | — |
| 8.20 | — | — | write Urgent Validity "30 calendar days" |

## s217
Continues: s216
Section label: PART 10 · IFS MONEY ORDER
Idea: Normal target 5 calendar days, validity 45 calendar days. Table complete. In: cut. Framing: wide, still.
Layout: as s216.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s216 end state; highlight moves to Normal column |
| 2.40 | — | — | write Normal Target "5 calendar days" |
| 5.84 | — | — | write Normal Validity "45 calendar days" |
| 7.68 | — | — | table holds complete |

## s218
Continues: s217
Section label: PART 10 · IFS MONEY ORDER
Idea: Service target = time given to deliver the service; validity = period the payment stays valid; 2 and 5 days count from receipt in India. In: cut. Framing: wide, still.
Layout: as s217; sand note strip x 140–1780, y 900–990 (40 px) under the table.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | full table; yellow outline round Target row |
| 1.46 | — | — | slide up strip; write "Service target = service देने के लिए दिया गया समय" |
| 4.00 | — | — | outline moves to Validity row |
| 5.08 | — | — | swap strip text → "Validity = वो अवधि जिसमें payment मान्य रहता है" |
| 8.46 | — | — | outline moves to Target row; pulse "2" and "5" cells |
| 10.24 | — | — | swap strip text → "2 और 5 दिन: भारत में मिलने से गिने जाते हैं" |

## s219
Continues: s218
Section label: PART 10 · IFS MONEY ORDER
Idea: Don't guess what started the validity; check the recorded expiry date before paying. In: cut. Framing: wide, still.
Layout: as s218.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s218 end state; outline moves to Validity row |
| 2.54 | — | — | swap strip text → "Validity की शुरुआत: अंदाज़े से नहीं" |
| 5.00 | — | — | swap strip text → "Payment से पहले देखें: दर्ज expiry date" |
| 8.70 | — | — | highlight "expiry date" |

## s220
Continues: s219
Section label: PART 10 · IFS MONEY ORDER
Idea: …and the partner's instructions. Then: no direct IFS payment at Branch Offices and non-computerised offices. In: cut. Framing: wide, still.
Layout: #offices: title "IFS का direct payment" x 160–1760, y 190–280 (52 red). Two slate post-office-icons x 160–540 and x 600–980, y 340–660; labels y 690–900 (Inter bold 42 + Hindi 34). Right panel x 1100–1760, y 320–960 (empty until s221).
Shots: #table 0.00 (continued), #offices 3.57
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s219 end state |
| 0.78 | — | — | write "+ partner instructions" at the end of the strip |
| 3.57 | — | — | #offices: write title "IFS का direct payment" |
| 5.63 | — | — | pop icon 1, sign "BO"; label "Branch Office", "शाखा डाकघर" |
| 8.15 | — | — | pop icon 2, sign "PO"; label "Non-computerised office", "बिना computer वाला office" |
| 9.85 | — | — | color both icons slate; strike both labels; slate cross over each |

## s221
Continues: s220
Section label: PART 10 · IFS MONEY ORDER
Idea: The office must be enabled for IFS; just having money order service is not enough. Then: Normal IFS payment and the doorstep limit. In: cut. Framing: wide, still.
Layout: #offices as s220; right panel holds a green-outlined post-office-icon (sign "IFS") x 1240–1620, y 340–640, label y 670–760, slate line y 820–920. #door: heading x 160–1760, y 190–280; destination office x 160–560, y 330–640; payee-house-icon x 1360–1760, y 330–640; limit pills y 720–960.
Shots: #offices 0.00 (continued), #door 7.19
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s220 end state |
| 1.74 | — | — | pop green office icon; write "IFS के लिए enabled" (green); draw green tick |
| 4.20 | — | — | write slate line "सिर्फ money order की सुविधा" |
| 5.92 | — | — | strike it; write "काफ़ी नहीं" in slate beside |
| 7.19 | — | — | #door: write heading "Normal IFS: payment" |
| 10.05 | — | — | write "और doorstep की सीमा" on the heading line |

## s222
Continues: s221
Section label: PART 10 · IFS MONEY ORDER
Idea: Destination office chosen by the payee's PIN code; up to ₹20,000 the postman pays at the door. In: cut. Framing: wide; push-in 6 % on the doorstep pill at 4.80, returns by 7.0.
Photo: postman-delivering-parcel-cutout — optional paper cut-out (white border, soft shadow, 1.5° tilt, small grey caption "Postman" and credit) at x 760–1160, y 300–660 on the route arrow; without it the drawn arrow labelled "postman" carries the idea.
Layout: as s221 #door; route arrow x 580–1340, y 500; pill A "Doorstep: ₹20,000 तक" x 160–900, y 740–900 (Inter/Hindi 52).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading; pop post-office-icon, sign "Destination office" |
| 1.46 | — | — | pop payee-house-icon |
| 2.44 | — | — | write under the office "payee के PIN code से" (40) |
| 4.80 | push-in 6 % on pill A | — | pop pill A "Doorstep: ₹20,000 तक" |
| 7.00 | return wide | — | — |
| 7.02 | — | — | draw arrow office → house; place postman photo on it (or write "postman" above the arrow) |

## s223
Continues: s222
Section label: PART 10 · IFS MONEY ORDER
Idea: Above ₹20,000: a notice, and payment at the post office. Then: the trap, two limits. In: cut. Framing: wide, still.
Component: exam-trap — banner "परीक्षा का जाल" (no English label), banner line in Hindi only; two white cards, no stamps; sand bar at the bottom for the example (s225–s226).
Layout: #door as s222; pill B x 1000–1760, y 740–960 (44). #trap: banner x 140–1780, y 180–330; card L x 140–920, card R x 1000–1780, y 370–760 (Inter bold 54, question 42); sand bar x 140–1780, y 800–980.
Shots: #door 0.00 (continued), #trap 7.63
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s222 end state; write pill B "₹20,000 से ऊपर" |
| 2.98 | — | — | write "→ सूचना" in pill B |
| 4.90 | — | — | write "· payment post office से" in pill B |
| 7.63 | — | — | #trap: red banner with yellow warning triangle |
| 8.85 | — | — | write "परीक्षा का जाल" in the banner |
| 10.19 | — | — | pop card L "Doorstep: ₹20,000 तक" |

## s224
Continues: s223
Section label: PART 10 · IFS MONEY ORDER
Idea: The ₹50,000 cash limit answers a different question: one is where, the other in what form. In: cut. Framing: wide, still.
Layout: as s223 #trap.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s223 end state |
| 1.04 | — | — | pop card R "Cash: ₹50,000 तक" (yellow border) |
| 2.78 | — | — | type banner line "दो सीमाएँ, अलग सवाल" |
| 6.02 | — | — | write in card L "payment कहाँ होगा?"; 6.42 highlight "कहाँ" |
| 8.50 | — | — | write in card R "payment किस रूप में होगा?"; 9.46 highlight "किस रूप में" |

## s225
Continues: s224
Section label: PART 10 · IFS MONEY ORDER
Idea: Example: a ₹30,000 Normal IFS payment is above the doorstep limit but inside the cash limit. In: cut. Framing: wide, still.
Layout: as s224; sand bar text 48 px.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s224 end state; slide up sand bar |
| 1.00 | — | — | write in bar "₹30,000 · Normal IFS" |
| 4.42 | — | — | color card L slate; slate cross and "सीमा से ऊपर" in slate under its line |
| 6.88 | — | — | green tick on card R; write "सीमा के अंदर" in green |

## s226
Continues: s225
Section label: PART 10 · IFS MONEY ORDER
Idea: So it is taken in cash at the post office. Then: Normal IFS may also use poste restante. In: cut. Framing: wide, still.
Component: key-term — red stamp-edged card with "Poste restante" and a Hindi meaning line; no exam pill, no chain panel.
Layout: #trap as s225; bar adds "→ post office पर cash". #poste: title x 160–1760, y 190–280 (52); key-term card x 160–960, y 320–800 (Inter bold 72, Hindi 40); right side office group x 1120–1760, y 320–800; pill y 850–960.
Shots: #trap 0.00 (continued), #poste 4.40
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s225 end state |
| 1.64 | — | — | write in bar "→ post office पर cash" (green) |
| 4.40 | — | — | #poste: write title "Normal IFS Money Order" |
| 6.98 | — | — | pop key-term card, write "Poste restante" |
| 7.74 | — | — | fade under it "post office पर लेने की व्यवस्था" |

## s227
Continues: s226
Section label: PART 10 · IFS MONEY ORDER
Idea: The order is sent to the post office for collection; the payee takes payment there with the required ID. In: cut. Framing: wide, still.
Layout: as s226 #poste; post-office-icon x 1240–1640, y 330–650, sign "Post Office"; caption y 680–790 (40); pill x 160–1760, y 850–960 (44).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s226 end state |
| 0.62 | — | — | pop post-office-icon; draw arrow from key-term card to it |
| 2.26 | — | — | write caption "order लेने के लिए यहाँ भेजा जाता है" |
| 4.20 | — | — | pop pill "Payee: ज़रूरी पहचान के साथ payment" |
| 5.82 | — | — | highlight "ज़रूरी पहचान" |

## s228
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: Cancellation is requested in the origin country while the order is unpaid; the paying country replies. In: cut. Framing: wide, still.
Layout: heading "Cancellation" (Inter bold 60) + "रद्द करना" (40) x 160–1760, y 190–320. Card L "Origin देश" x 160–820, y 360–800; card R "Payment वाला देश" x 1100–1760, y 360–800; arrow L → R at y 580. Bottom slate strip x 160–1760, y 850–960 (s229).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Cancellation · रद्द करना" on screen |
| 4.16 | — | — | pop card L, header "Origin देश"; write "Request यहाँ" |
| 6.90 | — | — | write pill in card L "जब तक order unpaid" |
| 8.00 | — | — | highlight "unpaid" |
| 9.44 | — | — | draw arrow L → R; pop card R, header "Payment वाला देश" |

## s229
Continues: s228
Section label: PART 10 · IFS MONEY ORDER
Idea: The paying country replies in 5 working days; a paid order can't be cancelled. Then: five return reasons. In: cut. Framing: wide, still.
Layout: #cancel as s228. #returns: title x 140–1760, y 190–280 (52 red); list card x 140–1180, y 300–980, five rows of 130 px (Hindi 44); globe-arrow (no arrows) x 1260–1780, y 340–860.
Shots: #cancel 0.00 (continued), #returns 8.04
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s228 end state; write in card R "5 working days में जवाब"; 0.54 highlight "5 working days" |
| 2.90 | — | — | write slate strip "Payment हो चुका → request से cancel" |
| 6.66 | — | — | strike "cancel"; slate cross |
| 8.04 | — | — | #returns: list card and globe |
| 9.50 | — | — | write title "IFS order: पाँच हालात में वापसी" |

## s230
Continues: s229
Section label: PART 10 · IFS MONEY ORDER
Idea: The return reasons, built as said. In: cut. Framing: wide, still.
Layout: as s229 #returns; each row a small red number badge + Hindi text.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s229 end state |
| 0.94 | — | — | write row 1 "Payee की death" |
| 3.14 | — | — | write row 2 "मना किया" |
| 5.24 | — | — | write row 3 "गलत पता" |
| 7.00 | — | — | write row 4 "enabled network से बाहर" |

## s231
Continues: s230
Section label: PART 10 · IFS MONEY ORDER
Idea: Fifth reason: outside the limits. An undeliverable inward order goes back to the origin country. In: cut. Framing: wide, still.
Layout: as s230; return label under the globe y 880–970 (40).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s230 end state (four rows) |
| 0.52 | — | — | write row 5 "सीमा पार" |
| 6.06 | — | — | draw #arrow-in on the globe (inward order) |
| 7.52 | — | — | draw a dashed return arrow from the India pin back to the arrow-in start |
| 8.20 | — | — | write under the globe "Undeliverable inward → origin देश" |

## s232
Continues: no
Section label: PART 10 · IFS MONEY ORDER
Idea: Small note: the outward booking form is TFP-2, but it is no proof the outward service is live today. In: cut. Framing: wide, still.
Layout: complaint-form-sheet x 220–700, y 230–930 (header strip writes "TFP-2"). Note card x 820–1760, y 260–480 (Inter bold 48 + Hindi 36). Slate line x 820–1760, y 560–700 (44). Green line slot y 760–900 (s233).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | complaint-form-sheet on screen |
| 2.50 | — | — | pop note card "Outward booking form: TFP-2" |
| 3.44 | — | — | write "TFP-2" on the form's header strip |
| 6.94 | — | — | write slate line "Form है → outward IFS आज चालू" |
| 8.70 | — | — | strike "आज चालू"; slate cross; write "सबूत नहीं" in slate under it |

## s233
Continues: s232
Section label: PART 10 · IFS MONEY ORDER
Idea: Booking depends on a live outward arrangement. In: cut. Framing: wide, still.
Layout: as s232; green line x 820–1760, y 760–900 (44).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s232 end state; write "Booking" |
| 0.22 | — | — | write "→ चालू outward व्यवस्था पर निर्भर" (green) |
| 2.64 | — | — | draw green tick beside the line; holds to the cut |

## s234
Continues: no
Section label: RECAP · PARTS 9–10
Idea: Recap of Parts 9–10 (R5); WUMT's postal service has closed. In: fade 0.5. Framing: wide, still.
Component: recap-card — 5 rows (WUMT, MTCN, MoneyGram, IFS, Urgent / Normal), flap "दोहराव", red title "Part 9 और 10", seal "5"; English term bold with Hindi beneath, yellow fact pill right, green tick on the spoken word.
Layout: envelope x 160–1760, y 180–990; flap y 180–340; rows y 350–470, 470–590, 590–710, 710–830, 830–990 (row 5 taller for two pills); term column x 200–720 (Inter bold 44, Hindi 32), pills x 760–1720 (38), ticks x 1680.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap, title and seal |
| 5.04 | — | — | write row 1 "WUMT"; 5.54 fade "वेस्टर्न यूनियन मनी ट्रांसफ़र" |
| 10.06 | — | — | pop pill "Postal service बंद" |
| 11.32 | — | — | tick row 1 green |

## s235
Continues: s234
Section label: RECAP · PARTS 9–10
Idea: MTSS continues; MTCN; MoneyGram and IPPB–Ria are separate. In: cut. Framing: wide, still.
Layout: as s234.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s234 end state; write "· MTSS चालू" in row 1 pill |
| 2.74 | — | — | write row 2 "MTCN"; 3.24 fade "एमटीसीएन" |
| 4.02 | — | — | pop pill "Money Transfer Control Number"; 5.10 tick row 2 |
| 6.06 | — | — | write row 3 "MoneyGram"; 6.56 fade "मनीग्राम" |
| 7.58 | — | — | pop pill "IPPB–Ria से अलग partner" |
| 10.76 | — | — | tick row 3 |

## s236
Continues: s235
Section label: RECAP · PARTS 9–10
Idea: IFS = UPU's system, paid over the eMO network; Urgent 2 / 30 days, Normal 5 / … In: cut. Framing: wide, still.
Layout: as s235.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s235 end state; write row 4 "IFS"; 0.50 fade "अंतरराष्ट्रीय वित्तीय प्रणाली" |
| 1.64 | — | — | pop pill "UPU software" |
| 5.34 | — | — | write "· eMO network" in the pill; 6.96 tick row 4 |
| 7.42 | — | — | write row 5 "Urgent / Normal"; 7.92 fade "अत्यावश्यक / सामान्य" |
| 8.42 | — | — | pop pill "2 / 30 दिन" ("30" written at 9.48) |
| 11.72 | — | — | write "· 5 /" in the pill |

## s237
Continues: s236
Section label: RECAP · PARTS 9–10
Idea: Normal 45 days; doorstep up to ₹20,000. Recap complete. In: cut. Framing: wide, still.
Layout: as s236; second pill in row 5 x 760–1300, y 920–980.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | s236 end state; write "45 दिन" (pill now "2 / 30 दिन · 5 / 45 दिन") |
| 2.66 | — | — | pop second pill "Doorstep ₹20,000 तक" |
| 4.36 | — | — | tick row 5 green; all five hold to the cut |
## s238
Continues: no
Section label: PART 11 · POSTRANSFER UPI
Idea: Part 11 opens on the newest service, then its launch fact: Qatar–India PosTransfer powered by UPI, from 15 August 2026, at Qatar Post outlets. In: wipe from right 0.5. Framing: wide, still.
Component: chapter-title — kicker "PART 11 · भाग 11", progress "Part 11 of 11 · भाग 11 / 11", stamp value "11", stamp window holds a small globe-arrow with #arrow-in.
Layout: #title: text block x 140–1180, stamp x 1300–1760, y 240–860. #fact: globe-arrow scale 0.8 at x 130–610, y 330–810; white fact card x 700–1780, y 220–960; source-postmark scale 0.8 lower right of the card (x 1500–1740, y 700–940).
Shots: #title 0.00, #fact 5.82
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, stamp with globe, progress dots on screen |
| 0.76 | — | — | pop yellow pill "सबसे नई service" |
| 1.72 | — | — | write "Qatar–India PosTransfer" (64 px) |
| 3.88 | — | — | write "powered by UPI" |
| 4.90 | — | — | fade Hindi "क़तर से भारत, UPI से पैसा" (red) + draw yellow underline |
| 5.82 | cut | — | #fact: globe (India pin) + card heading "Qatar–India PosTransfer powered by UPI" (red, 44 px); pop "15 August 2026 से" (56 px) |
| 6.72 | — | — | stamp postmark "PIB · 17 August 2026" |
| 8.48 | — | — | draw #arrow-in; pop line "Qatar Post के outlets पर" (44 px) |

## s239
Continues: no
Section label: PART 11 · POSTRANSFER UPI
Idea: an inward service: money comes into India and lands straight in a UPI-enabled bank account. In: cut. Framing: wide, still.
Layout: globe-arrow scale 0.85 at x 140–650, y 250–760, label under it y 800–930; dashed path from the India pin to phone-transfer (scale 1.2, x 1340–1700, y 230–850); label under phone y 870–980.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | globe with red India pin on screen |
| 1.68 | — | — | draw #arrow-in (from the upper left into India); write "**Inward remittance**" (44 px), Hindi "भारत में आने वाला पैसा" fades beneath at 2.18 |
| 3.84 | — | — | slide phone-transfer in from right |
| 4.24 | — | — | draw dashed path India pin → phone ("सीधे") |
| 5.96 | — | — | write under phone "**UPI-enabled** bank खाता" |
| 7.32 | — | — | draw green tick on #screen; draw #arrow |

## s240
Continues: no
Section label: PART 11 · POSTRANSFER UPI
Idea: four partners, all on screen. In: cut. Framing: wide, still.
Component: mind-map — centre stamp "PosTransfer UPI" with Hindi "चार partners"; four white corner cards, red bar, English term bold 48 px, Hindi 36 px beneath; no grey example lines. Abroad on the left, India on the right.
Layout: centre stamp r 170 at (960, 590); cards TL x 130–730 y 210–450 (Qatar Post), TR x 1190–1790 y 210–450 (India Post), BL x 130–730 y 730–970 (UPU-IP), BR x 1190–1790 y 730–970 (NIPL, arrives s241).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | centre stamp "PosTransfer UPI" on screen |
| 0.74 | — | — | fade "चार partners" under the stamp name |
| 3.06 | — | — | pop TL "**Qatar Post**" / "क़तर का डाक विभाग"; draw its link |
| 4.66 | — | — | pop TR "**India Post**" / "भारतीय डाक"; draw link |
| 6.06 | — | — | pop BL "**UPU-IP**" / "UPU का Interconnection Platform"; draw link |
| 9.36 | — | — | highlight "UPU-IP" (yellow band) |

## s241
Continues: s240
Section label: PART 11 · POSTRANSFER UPI
Idea: the fourth partner, NIPL; then the transaction has four steps. In: cut (held). Framing: wide, still.
Layout: #partners as s240. #steps: title y 190–260 x 140–1180; step list x 140–1160, four rows y 290–950 (row 150, red number badge 70 px left); right column x 1260–1800 kept for the UPI app picture (arrives s242).
Shots: #partners 0.00, #steps 6.68
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | mind-map with three cards held |
| 0.78 | — | — | pop BR "**NIPL**" (48 px), small grey "NPCI International Payments Limited" beneath; draw link |
| 5.10 | — | — | fade Hindi "NPCI की अंतरराष्ट्रीय भुगतान कंपनी"; highlight "NIPL" |
| 6.68 | cut | — | #steps: write title "Transaction · चार कदम" (red 48 px) |
| 7.44 | — | — | draw four red number badges 1–4 down the left, one after another |

## s242
Continues: s241
Section label: PART 11 · POSTRANSFER UPI
Idea: steps 1–2: the sender goes to a Qatar Post outlet and gives the recipient's UPI ID and identity details. In: cut (held). Framing: wide, still.
Photo: mobile-payment-app — paper cut-out, white border, soft shadow, tilt 1.5°, x 1280–1780 y 250–740, caption "Recipient का UPI app" with credit beneath; if missing, phone-transfer (scale 1.0) stands in at the same place.
Layout: as s241 #steps; photo/stand-in in the right column.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | title + four badges on screen |
| 0.84 | — | — | write step 1 "**Qatar Post** outlet" (44 px) |
| 3.90 | — | — | slide photo cut-out in (or phone-transfer); fade caption |
| 4.94 | — | — | write step 2 "**UPI ID** और पहचान" |
| 7.08 | — | — | highlight "पहचान" |

## s243
Continues: s242
Section label: PART 11 · POSTRANSFER UPI
Idea: step 3: in India the recipient turns on foreign inward remittance in the UPI app. In: cut (held). Framing: wide; push-in 6 % on step 3 at 6.44, returns by 10.0.
Layout: as s242.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–2, photo held |
| 2.26 | — | — | write step 3 "Recipient: **UPI app** में **foreign inward remittance** चालू" (two lines, 40 px) |
| 2.84 | — | — | pulse the photo cut-out |
| 6.44 | push 6 % on #step3 | — | highlight "चालू" |
| 10.00 | return to wide | — | — |

## s244
Continues: s243
Section label: PART 11 · POSTRANSFER UPI
Idea: step 4, instant bank credit; then the trap: a UPI ID alone isn't enough, the account needs the facility and consent turned on. In: cut (held). Framing: wide, still.
Component: myth-fact (in #consent) — myth card "सिर्फ UPI ID होना काफ़ी" with "काफ़ी" struck in slate and a slate cross; fact card on sand, green "सही" pill, sentence "पाने वाले खाते पर चालू हो:" with two chips.
Layout: #consent: myth card x 160–1760 y 220–470; fact card x 160–1760 y 530–950, chips at y 700–900 (x 220–1100 and 1180–1700).
Shots: #steps 0.00, #consent 3.10
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | four-step list (3 written), photo held |
| 0.92 | — | — | write step 4 "तुरंत bank credit"; green tick on badge 4 |
| 2.34 | — | — | pulse step 4 |
| 3.10 | cut | — | #consent: myth card on; write "सिर्फ UPI ID होना काफ़ी" |
| 5.86 | — | — | strike "काफ़ी" (slate) + slate cross; fact card slides up, write "पाने वाले खाते पर चालू हो:" |
| 7.70 | — | — | pop chip "**Foreign inward remittance** सुविधा", Hindi "विदेश से आने वाले पैसे की सुविधा" fades beneath |
| 10.96 | — | — | pop chip "सहमति" |

## s245
Continues: s244
Section label: PART 11 · POSTRANSFER UPI
Idea: both must be on; then the amounts and charge belong to this service only, starting with the minimum, QAR 10. In: cut (held). Framing: wide, still.
Layout: #limits: title y 190–260 x 160–1760; red perforated stamp card x 160–1180 y 290–780, three white rows (56 px values); source-postmark scale 0.9 x 1300–1570 y 300–570; QAR chip x 1240–1760 y 630–770 (s247); band x 160–1760 y 830–970 (s248).
Shots: #consent 0.00, #limits 2.01
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | myth-fact held |
| 0.78 | — | — | stamp green postmark "सही" on the fact card |
| 2.01 | cut | — | #limits: stamp card (rows empty) on; write title "रकम और charge: सिर्फ इसी service के" |
| 3.89 | — | — | stamp source-postmark "PIB · 17 August 2026" |
| 7.25 | — | — | row 1: write "QAR 10" |
| 9.01 | — | — | fade grey "कम से कम" under row 1 |

## s246
Continues: s245
Section label: PART 11 · POSTRANSFER UPI
Idea: the maximum is QAR 4,000, and alongside it ₹1,00,000 per transaction. In: cut (held). Framing: wide; push-in 8 % on row 2 at 6.18, returns by 9.6.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card with "QAR 10", postmark, title held |
| 1.40 | — | — | row 1 grows: write "– QAR 4,000" → "QAR 10 – QAR 4,000" |
| 6.18 | push 8 % on #row2 | — | row 2: write "₹1,00,000 तक per transaction" |
| 8.44 | — | — | highlight "per transaction" |
| 9.60 | return to wide | — | — |

## s247
Continues: s246
Section label: PART 11 · POSTRANSFER UPI
Idea: a flat charge of QAR 15 each transaction; QAR means Qatari riyal. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | two rows, postmark held |
| 1.76 | — | — | row 3: write "Charge: QAR 15 flat" |
| 3.44 | — | — | highlight "flat" ("हर transaction") |
| 5.24 | — | — | pop chip "**QAR**" (48 px) |
| 7.78 | — | — | write in chip "= Qatari riyal", Hindi "क़तरी रियाल" fades beneath at 8.28 |

## s248
Continues: s247
Section label: PART 11 · POSTRANSFER UPI
Idea: both upper limits apply together; staying within QAR 4,000 doesn't remove the ₹1,00,000 limit. In: cut (held). Framing: wide, still.
Layout: as s245; band at y 830–970.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | full limits stamp, postmark, QAR chip held |
| 0.64 | — | — | highlight "QAR 4,000" (row 1) |
| 1.00 | — | — | highlight "₹1,00,000" (row 2) |
| 1.62 | — | — | draw one bracket joining the two highlights, note "दोनों एक साथ" |
| 4.88 | — | — | pop band "QAR 4,000 के अंदर भी → ₹1,00,000 की सीमा लागू" |
| 9.12 | — | — | color "लागू" green |

## s249
Continues: no
Section label: PART 11 · POSTRANSFER UPI
Idea: no trip to the post office for cash or cheque; after activation the money comes straight to the bank account. In: cut. Framing: wide, still.
Layout: title y 190–260 x 160–1760; post-office-icon (sign "Post Office") x 160–520 y 340–640, chips beneath x 160–560 y 680–900; arrow x 640–1300 at y 560 with label above; phone-transfer scale 1.1 x 1380–1710 y 290–860, label under y 880–980.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | title "इस corridor में" (red 48 px) + post-office-icon on screen |
| 1.40 | — | — | pop chip "Cash" |
| 2.66 | — | — | pop chip "Cheque" |
| 4.02 | — | — | strike both chips (slate) + slate cross over the icon |
| 6.06 | — | — | slide phone-transfer in from right; draw arrow left → right |
| 6.70 | — | — | write over arrow "ज़रूरी activation के बाद" |
| 9.66 | — | — | write under phone "सीधे bank खाते में"; draw green tick on #screen |

## s250
Continues: no
Section label: PART 11 · POSTRANSFER UPI
Idea: these limits and charge belong only to this corridor; don't carry over the Western Union process or the IFS cash limits. In: cut. Framing: wide, still.
Layout: green-edged white card x 160–1760 y 210–480; two slate-outlined cards x 160–900 and 1020–1760, y 560–860; note under them y 890–980 (s251).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | top card with "**PosTransfer UPI** · Qatar → India" (red 48 px) |
| 0.40 | — | — | write "सीमाएँ और charge: सिर्फ इसी corridor के" (44 px) |
| 1.92 | — | — | highlight "सिर्फ इसी corridor" |
| 4.56 | — | — | pop left card "**Western Union** की प्रक्रिया" |
| 7.06 | — | — | pop right card "**IFS** की cash सीमाएँ" |

## s251
Continues: s250
Section label: PART 11 · POSTRANSFER UPI
Idea: don't apply them automatically; then all five products of the lecture on one table, starting with Paper IPO. In: cut (held). Framing: wide, still.
Component: compare-table (in #table) — two columns "PRODUCT · उत्पाद" | "पहचान"; five rows, left cell English product bold 40 px + Hindi 32 px beneath, right cell the identifying line 38 px + an optional grey line 32 px; the spoken row on a soft yellow band, earlier rows plain.
Layout: #table: title y 180–230; table x 140–1780 y 240–850 (header 70, rows 116); band space y 870–990 kept for s256.
Shots: #slate 0.00, #table 2.49
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | corridor card + two slate cards held |
| 0.58 | — | — | strike both lower cards (slate) |
| 1.28 | — | — | write slate note "✗ अपने-आप मत लगाइए" |
| 2.49 | cut | — | #table: table frame + header row on; title "पूरे lecture के पाँच products" |
| 3.81 | — | — | highlight "पाँच" |
| 7.69 | — | — | row 1: "**Paper IPO**" / "कागज़ी पोस्टल ऑर्डर" |
| 9.63 | — | — | row 1 right: "payee को भेजा instrument" |

## s252
Continues: s251
Section label: PART 11 · POSTRANSFER UPI
Idea: Paper IPO's counting from the issue month's end; eIPO next. In: cut (held). Framing: wide, still.
Layout: as s251; ipo-card scale 0.18 sits as a tiny icon at the left end of row 1 (x 150–280).
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 1 on its band; tiny ipo-card at row 1 |
| 0.52 | — | — | row 1 grey line "गिनती: issue वाले महीने के अंत से" |
| 2.66 | — | — | band moves to row 2; write "**eIPO**" / "इलेक्ट्रॉनिक पोस्टल ऑर्डर" |

## s253
Continues: s252
Section label: PART 11 · POSTRANSFER UPI
Idea: eIPO is for the RTI fee and is not an international transfer; MTSS is authorised inward personal remittance within the scheme's limits. In: cut (held). Framing: wide, still.
Layout: as s251; globe-arrow scale 0.12 as a tiny icon at the left end of rows 3–5.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table, rows 1–2 |
| 3.32 | — | — | row 2 right: "RTI fee" |
| 7.14 | — | — | row 2 grey line "international money transfer नहीं" (slate) |
| 8.40 | — | — | band to row 3: "**MTSS**" / "मनी ट्रांसफर सर्विस स्कीम" |
| 11.64 | — | — | row 3 right: "inward personal remittance" |
| 15.00 | — | — | row 3 grey line "scheme की सीमाओं के साथ" |

## s254
Continues: s253
Section label: PART 11 · POSTRANSFER UPI
Idea: MTSS pays as per the partner; IFS money order next. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table, rows 1–3 |
| 0.66 | — | — | swap row 3 grey line → "सीमाएँ · partner के हिसाब से payment" |
| 2.50 | — | — | band to row 4: "**IFS money order**" / "अंतरराष्ट्रीय मनीऑर्डर" |

## s255
Continues: s254
Section label: PART 11 · POSTRANSFER UPI
Idea: IFS runs on UPU software and the eMO network; PosTransfer UPI reaches an enabled bank account through a fixed corridor. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | table, rows 1–4 |
| 0.42 | — | — | row 4 right: "UPU software, eMO network" |
| 6.68 | — | — | band to row 5: "**PosTransfer UPI**" / "UPI से धन अंतरण" |
| 12.66 | — | — | row 5 grey line "तय corridor से" |
| 14.02 | — | — | row 5 right: "enabled bank खाता" |

## s256
Continues: s255
Section label: PART 11 · POSTRANSFER UPI
Idea: the full table held; the rule for any question: first identify the product, then apply its rule. In: cut (held). Framing: wide, still.
Layout: as s251; band x 140–1780 y 870–990.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | all five rows on screen, row 5 on its band |
| 1.00 | — | — | row band fades; all rows plain |
| 3.02 | — | — | pop band "पहले product पहचानिए, फिर उसका नियम" (44 px) |
| 3.46 | — | — | highlight "पहचानिए" |
| 7.82 | — | — | highlight "नियम" |

## s257
Continues: no
Section label: KEY POINTS
Idea: the whole topic once more; Paper IPO: four denominations and a commission of one tenth. Series tag back to POSTAL PRODUCTS. In: fade 0.5. Framing: wide, still.
Component: recap-card — envelope, flap kicker "KEY POINTS · याद रखने वाली बातें", red flap title, red seal "1"; four rows (term English bold 40 px, Hindi 32 px beneath, yellow fact pill right, green tick drawn on as said).
Layout: envelope x 160–1340 y 190–990 (flap y 190–330, rows from y 350, 155 each); ipo-card scale 0.56 (₹10, counterfoil on) x 1405–1808 y 480–682.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap kicker + seal "1"; ipo-card |
| 2.96 | — | — | write flap title "Paper IPO" |
| 3.54 | — | — | row 1 "**Denominations**" / "मूल्यवर्ग" |
| 6.42 | — | — | pill words "₹10 · ₹20 · ₹50 · ₹100" on each amount (6.42, 7.22, 7.96, 8.70) |
| 9.20 | — | — | tick row 1 |
| 10.36 | — | — | row 2 "**Commission**" / "कमीशन" |
| 12.30 | — | — | pill "मूल्य का 1/10" |
| 12.94 | — | — | tick row 2 |

## s258
Continues: s257
Section label: KEY POINTS
Idea: commission is the issuing charge, the payee gets the value; payee's name always needed; a crossed IPO goes only through a bank. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, rows 1–2 ticked, ipo-card |
| 2.32 | — | — | row 2 second pill "payee को value ही" |
| 4.60 | — | — | pulse row 2 tick |
| 5.70 | — | — | row 3 "**Payee name**" / "payee का नाम"; pill "हमेशा ज़रूरी" at 6.68 |
| 7.28 | — | — | tick row 3 |
| 8.86 | — | — | row 4 "**Crossed IPO**" / "क्रॉस्ड IPO"; draw two crossing lines on the ipo-card |
| 10.60 | — | — | pill "सिर्फ bank से" |
| 11.44 | — | — | tick row 4; hold |

## s259
Continues: no
Section label: KEY POINTS
Idea: every IPO count runs from the last day of the issue month; up to 24 months no second commission, up to 36 with it. In: cut. Framing: wide, still.
Component: recap-card — as s257, seal "2", flap title "IPO: समय सीमाएँ", four rows.
Layout: as s257; ipo-card ₹10 at the same place.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, seal "2", flap title, ipo-card |
| 1.02 | — | — | row 1 "**Month-end**" / "महीने का आखिरी दिन" |
| 3.38 | — | — | pill "गिनती यहीं से" |
| 4.72 | — | — | tick row 1 |
| 6.24 | — | — | row 2 "**24 months**" / "24 महीने"; pill "बिना second commission" at 7.12 |
| 8.30 | — | — | tick row 2 |
| 9.32 | — | — | row 3 "**36 months**" / "36 महीने"; pill "second commission के साथ" at 10.76 |

## s260
Continues: s259
Section label: KEY POINTS
Idea: after 36 months forfeited; a lost IPO's application within 12 months, refund not before 16 months. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 (row 3 unticked), ipo-card |
| 1.14 | — | — | row 3 pill adds "· फिर forfeited"; tick row 3 |
| 2.84 | — | — | row 4 "**Lost IPO**" / "खोया IPO" |
| 4.20 | — | — | pill "12 महीने: application" |
| 6.84 | — | — | pill line 2 "16 महीने से पहले refund नहीं" |
| 8.76 | — | — | tick row 4; hold |

## s261
Continues: no
Section label: KEY POINTS
Idea: eIPO is ₹10 for the RTI fee, used once, for one Ministry. In: cut. Framing: wide, still.
Component: recap-card — seal "3", flap title "eIPO · Foreign money order", four rows, no prop; envelope wider.
Layout: envelope x 160–1760 y 190–990, rows 155 each from y 350, pills x 1000–1640.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, seal "3", flap title |
| 0.01 | — | — | row 1 "**eIPO**" / "इलेक्ट्रॉनिक पोस्टल ऑर्डर" |
| 1.25 | — | — | pill "RTI fee · ₹10" (₹10 lands 2.99) |
| 3.45 | — | — | tick row 1 |
| 4.72 | — | — | row 2 "एक बार · एक Ministry" pill on its own row (label "**Use** / इस्तेमाल") |
| 7.11 | — | — | tick row 2 |

## s262
Continues: s261
Section label: KEY POINTS
Idea: Central Government starts or ends the foreign MO agreement; Circle Head stops the service at an office. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked |
| 1.33 | — | — | row 3 "**Central Government**" / "केंद्र सरकार"; pill "agreement चालू या बंद" at 3.05 |
| 4.14 | — | — | tick row 3 |
| 6.61 | — | — | row 4 "**Circle Head**" / "सर्किल प्रमुख"; pill "office पर service रोके" at 7.41 |
| 7.77 | — | — | tick row 4; hold |

## s263
Continues: no
Section label: KEY POINTS
Idea: an undeliverable inward order returns to its origin country; MTSS and IFS both: USD 2,500 per transaction. In: cut. Framing: wide, still.
Component: recap-card — seal "4", flap title "वापसी · MTSS और IFS", four rows.
Layout: envelope x 160–1340 y 190–990; globe-arrow scale 0.6 (India pin, no arrows drawn) x 1430–1790 y 440–800.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, seal, flap title, globe; row 1 "**Undeliverable inward order**" / "न बँटा inward order" |
| 2.12 | — | — | pill "origin देश को वापस" |
| 3.62 | — | — | tick row 1 |
| 4.81 | — | — | row 2 "**USD 2,500**" / "MTSS · IFS दोनों" |
| 10.45 | — | — | pill "एक transaction में" |
| 11.63 | — | — | tick row 2 |

## s264
Continues: s263
Section label: KEY POINTS
Idea: 30 transactions a year and cash up to ₹50,000; in MTSS the 30 count per beneficiary. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked, globe; row 3 "**30 transactions**" / "30 लेन-देन" |
| 0.76 | — | — | pill "साल में"; tick row 3 at 1.50 |
| 2.50 | — | — | row 4 "**Cash**" / "नकद" |
| 3.76 | — | — | pill "₹50,000 तक"; tick row 4 at 4.14 |
| 5.02 | — | — | row 3 grey line "MTSS: गिनती beneficiary की" |
| 7.66 | — | — | highlight "beneficiary"; hold |

## s265
Continues: no
Section label: KEY POINTS
Idea: IFS Urgent: 2-day target, 30-day validity; Normal: 5 and 45 days. In: cut. Framing: wide, still.
Component: recap-card — seal "5", flap title "IFS money order", three rows, no prop.
Layout: envelope x 160–1760 y 190–930, rows 180 each from y 350, pills x 900–1640.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, seal "5", flap title "IFS money order" |
| 0.80 | — | — | row 1 "**Urgent**" / "तत्काल" |
| 2.24 | — | — | pill "2 दिन target" |
| 3.80 | — | — | pill adds "· 30 दिन validity" |
| 4.50 | — | — | tick row 1 |
| 5.66 | — | — | row 2 "**Normal**" / "सामान्य" |
| 6.42 | — | — | pill "5 दिन" ; adds "· 45 दिन" at 7.70 |
| 8.02 | — | — | tick row 2 |

## s266
Continues: s265
Section label: KEY POINTS
Idea: Normal IFS doorstep payment up to ₹20,000, a separate question from the cash limit; then PosTransfer's own limits. In: cut (held). Framing: wide, still.
Component: recap-card (#qatar) — seal "6", flap title "Qatar–India PosTransfer", three rows sized for 3 (envelope x 160–1760 y 220–900, rows 180).
Shots: #ifs 0.00, #qatar 7.72
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | IFS envelope, rows 1–2 ticked |
| 1.40 | — | — | row 3 "**Doorstep**" / "दरवाज़े पर payment" |
| 3.02 | — | — | pill "₹20,000 तक"; tick row 3 |
| 4.90 | — | — | row 3 grey line "cash सीमा से अलग सवाल"; highlight "अलग" at 6.28 |
| 7.72 | cut | — | #qatar: envelope, seal "6" |
| 8.90 | — | — | write flap title "Qatar–India PosTransfer" |
| 9.58 | — | — | write three row labels (grey until filled): "**Amount** / रकम", "**Upper limit** / ऊपरी सीमा", "**Charge** / शुल्क" |

## s267
Continues: s266
Section label: KEY POINTS
Idea: QAR 10 to QAR 4,000, up to ₹1,00,000, charge QAR 15. In: cut (held). Framing: wide, still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with three labels; row 1 labels turn ink; pill "QAR 10" |
| 2.60 | — | — | pill adds "– QAR 4,000" (lands 4.18); tick row 1 at 4.18 |
| 4.36 | — | — | row 2 pill "₹1,00,000 तक"; tick at 4.80 |
| 5.58 | — | — | row 3 pill "QAR 15" (lands 6.40) |
| 7.12 | — | — | tick row 3; hold |

## s268
Continues: no
Section label: KEY POINTS
Idea: Close: one calm line: a small sum matters to someone; the right rule gets it to the right hands. In: fade 0.5. Framing: wide, held still to the end (owner wants ~1 s pause after the line).
Layout: white card with a soft #ead9a8 border x 260–1660 y 330–750, two lines centred (Hindi 56 px, 1.3 line height): line 1 y 440, line 2 y 620; ipo-card scale 0.4 (₹10) x 280–568 y 800–944; globe-arrow scale 0.25 x 1500–1650 y 790–940; both still.
| time | camera | character | actions |
|---|---|---|---|
| 0.00 | wide | — | card, ipo-card and globe on screen; words line 1 "छोटी सी रकम भी किसी के लिए बड़ी होती है;" word by word on its words |
| 1.92 | — | — | highlight "बड़ी" |
| 3.16 | — | — | words line 2 "सही नियम से वो सही हाथ तक पहुँचती है।" |
| 5.18 | — | — | underline "सही हाथ" (yellow, hand-drawn); hold still to the end |
