# Storyboard · Payment of eMOs at delivery (Postal Exams, 187 scenes)

## Shared

Series tag: MONEY ORDER (every scene; the frame draws it top-right, the section label top-left).

No character and no sets: every scene is an animated lecture slide on the cream canvas #fbf7ee. Content lives in x 80–1840, y 170–1010, below the frame's header.

**Library pieces reused** (`piece:<id>`): doorstep-handover (s001, s060–s061, s187: the hand-over at the door, halos for receipt / rupee), beat-day-line (s002–s005, s187: the lecture's overview line, dots lit per stage), postmans-book (MS-27; s018–s019, s029, s154), delivery-slip (s019–s021, s155), payee-house-icon, person-icon, person-icons, attest-receipt-card (s069–s070), indemnity-agreement-paper (s093–s100), court-gavel-icon (s118–s119), icon-village-post-office, treasurer-desk (s152), mobile-phone-icon (s155), system-screen-icon (s001), intimation-slip (s140–s142), registered-list-sheet (M.O. 20(a) list; s129–s135), icon-circle-office, icon-claim-cheque, signature-slip.

**New pieces, made once for the library**:
- `emo-form-three-part` — the lecture's recurring picture. White eMO form 1200×640, three parts split by perforated dashed lines: #receipt (left, 400 w), #ack (acknowledgement, middle, 400 w), #coupon (right, 360 w, its own group so it can `move` off = torn away). Blank postal-red bands #receipt-band, #ack-band, #coupon-band for the scene's labels; amount boxes #receipt-amount, #ack-amount; signature lines #receipt-sign, #ack-sign; date box #ack-date. 3 px ink, #ead9a8 inner border, no lettering. Anchors: base, top, coupon. The coupon tears off on "coupon" in Part 4 (s061) and comes back in Parts 9 (s140) and 11 (s171).
- `thumb-impression` — oval ink thumbprint 200×260, whorl ridge lines at 80% ink, no text. Anchor: base. (Part 5)
- `ink-pen-icon` — red fountain pen leaning on a small ink bottle, 240×240, 3 px ink. Anchor: base. (s056, s084)
- `month-strip` — 12 equal sand tiles in a row, 1640×170 (#m1…#m12), blank; scene writes JAN…DEC and turns lit months yellow. Anchors: base, top. (Part 7, recaps, s173)
- `cash-bundle-icon` — stack of sand notes with a red band carrying an ink ₹, 260×180. Anchor: base.
- `vp-parcel-icon` — brown-paper parcel tied with string, blank red #tag, 280×240. Anchor: base. (Part 9)
- `clock-icon` — round clock, cream face, red rim, two ink hands, 220×220. Anchor: base. (Parts 10–11)
- `authority-letter` — white letter 380×480, folded top-right corner, blank red #strip, five grey rules, ink #signature scribble. Anchors: base, top. (s043–s046)

**Photos**: library `postal-ink-stamp-pad` (s072–s074), `india-post-office-front` (s041). New (materials.json): `money-order-form-india` (s001), `india-post-office-counter` (s136). Every scene that uses a photo has a drawn fallback named in its section.

**Section labels** (English, frame slot): s001–s007 OVERVIEW · s008–s017 PART 1 · PAYMENT BASICS · s018–s029 PART 2 · BEFORE THE BEAT · s030–s050 PART 3 · IDENTITY AND AUTHORITY · s051–s054 RECAP · PARTS 1–3 · s055–s068 PART 4 · PAYMENT ORDER · s069–s083 PART 5 · ILLITERATE, BLIND, VILLAGE · s084–s086 RECAP · PARTS 4–5 · s087–s100 PART 6 · MINORS · s101–s110 PART 7 · PENSION eMO · s111–s124 PART 8 · PAYEES WHO CANNOT SIGN · s125–s128 RECAP · PARTS 6–8 · s129–s145 PART 9 · PAY ORDER, VP, COD · s146–s161 PART 10 · UNPAID AND ACCOUNTS · s162–s178 PART 11 · RETURN AND CURRENCY · s179–s186 SUMMARY · s187 CLOSE.

**Look**: postal red #9e1b1b cards and headings; yellow #f2b705 / #fde9a6 only for highlights; green #2e7d4f only for allowed / correct; slate #4b4f58 strike + cross for rejected; grey #6f6a63 labels; envelope #f3ead6 panels; white document cards with #ead9a8 border, rule text in Georgia with the source line beneath. Postal terms in English (bold, ≥ 48 px) with Hindi beneath; everything else in Hindi (Noto Sans Devanagari, ≥ 36 px). Recaps use the recap envelope; no quick checks.

## Continuity

- No character on screen anywhere; screen direction for flows is left → right (office/Postman on the left, payee on the right; returns run right → left).
- Each part opens with a `wipe` from the right; recaps and the summary open with a `fade`; the close fades in. Every other scene `cut`s.
- Scenes marked `Continues: sNNN` keep the previous scene's last layout exactly (same card, same positions) and only add to it; their first frame equals the previous scene's last frame.
- Runs that share one layout: s001–s007 (flow row → beat line → 11-part map), s008–s012, s013–s016, s018–s025, s026–s029, s030–s036, s037–s038, s039–s046, s047–s050, s051–s054, s055–s061, s062–s066, s067–s068, s069–s083, s084–s086, s087–s088, s089–s100, s101–s110, s111–s117, s118–s122, s123–s124, s125–s128, s129–s135, s136–s140, s141–s142, s143–s145, s146–s150, s151–s154, s155–s161, s162–s165, s166–s171, s172–s175, s176–s178, s179–s186.
- The eMO form keeps its state inside a run: once the coupon is torn off (s061) it stays off for the rest of that run.
- Camera always ends at its framing or returns before the cut, unless the next `Continues` scene says it starts from the moved framing.

## s011
Continues: s010
Section label: PART 1 · PAYMENT BASICS
Idea: Two more terms; then the common mistake: relatives and neighbours.  In: cut. Framing: wide.
Layout: #terms as s010; tile 3 "Authorised person" 56 px / "प्राधिकृत व्यक्ति"; tile 4 "Acquittance" 64 px / "भुगतान प्राप्ति की स्वीकृति" 40 px. #mistake: "एक आम गलती" amber 56 px at (960, 250) centred; four person-icon scale 1.2 at centres x 330, 750, 1170, 1590, base y 760; labels 48 px at y 840 (last 44 px).
Shots: #terms 0.00, #mistake 8.36
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp tile 3 "Authorised person" |
| 1.24 | wide | — | words "payee की ओर से पैसा लेता है" |
| 4.02 | wide | — | tiles 1–2 color #6f6a63; stamp tile 4 "Acquittance" |
| 4.86 | wide | — | words "पैसा मिल जाने की स्वीकृति" |
| 8.36 | wide | — | cut #mistake: title shown, four icons fade in grey |
| 9.64 | wide | — | icon 1 color sand; pop "पत्नी" |
| 10.64 | wide | — | icon 2 color sand; pop "पिता" |
| 11.82 | wide | — | icon 3 color sand; pop "पड़ोसी" |
| 13.58 | wide | — | icon 4 color sand; pop "साथ काम करने वाला" |

## s012
Continues: s011
Section label: PART 1 · PAYMENT BASICS
Idea: A relationship alone gives no right; only authority or a special rule.  In: cut. Framing: wide.
Layout: #mistake as s011. Slate line "सिर्फ रिश्ता → पैसा" 56 px at (960, 940) centred. Green pills 64 tall at y 320–400: "ज़रूरी authority" x 300–900 (48 px), "खास नियम की इजाज़त" x 1020–1680 (48 px).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four labelled figures shown |
| 1.06 | wide | — | fade slate line "सिर्फ रिश्ता → पैसा" |
| 4.88 | wide | — | strike slate line; four icons color #6f6a63 |
| 7.02 | wide | — | pop green pill "ज़रूरी authority" |
| 9.64 | wide | — | pop green pill "खास नियम की इजाज़त" |
| 12.14 | wide | — | pulse both pills |

## s013
Continues: no
Section label: PART 1 · PAYMENT BASICS
Idea: Sending limits: ₹10,000 per money order in whole rupees; a retail monthly cap.  In: cut. Framing: wide.
Layout: white card x 160–1760, y 180–1000. "रकम की सीमाएँ" red 64 px at (220, 260); source "Post Office Regulations 2024, Reg. 145(2)" grey 34 px at (220, 315). Stamp 1 red perforated x 240–880, y 360–640 (110 px white amount); captions "एक money order" 48 px y 710, "पूरे रुपये" 44 px y 765. Slot 2 grey dashed x 1040–1680, y 360–640; captions "Retail" 52 px y 710, "एक व्यक्ति · एक महीना" 44 px y 765.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, title, source, slot 2 frame (grey) shown |
| 3.08 | wide | — | pop stamp 1 (empty) |
| 5.75 | wide | — | count "₹10,000" (dur 0.6, en-IN) |
| 6.59 | wide | — | words "एक money order"; fade "पूरे रुपये" |
| 8.40 | wide | — | type "Retail" |
| 9.68 | wide | — | words "एक व्यक्ति" |
| 11.24 | wide | — | words "· एक महीना" |

