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

