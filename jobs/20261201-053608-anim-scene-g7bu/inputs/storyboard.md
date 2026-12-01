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

