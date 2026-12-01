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

