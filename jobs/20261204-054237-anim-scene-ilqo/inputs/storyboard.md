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

## s001
Continues: no
Section label: OVERVIEW
Idea: Topic, then how an eMO travels: data electronically to the office, cash by the Postman's hand.  In: cut. Framing: wide; #flow pushes 1.00→1.04.
Layout: #title: "Payment of eMOs" Inter bold 96 px ink at (120, 420); "delivery पर eMO का payment" 56 px at (120, 510). Photo right, tilted 4°, x 1100–1780, y 220–900. #flow (row on y 560): system-screen-icon x 120–520, y 360–760 (screen text "eMO" 52 px); dashed line x 540–760 with "electronically" 48 px above at y 470; icon-village-post-office x 760–1160, y 360–760; doorstep-handover scale 0.6 at x 1180–1840, y 370–754.
Photo: money-order-form-india-cutout — vs-cutout paper edge, tilted (fallback emo-form-three-part scale 0.55).
Shots: #title 0.00, #flow 3.78
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, Hindi line and photo shown |
| 1.86 | wide | — | highlight Hindi line words:'eMO' |
| 3.78 | wide | — | cut #flow: system-screen-icon shown |
| 4.50 | wide | — | pop screen text "eMO" |
| 5.34 | push | — | draw dashed line; type "electronically" |
| 6.78 | push | — | pop icon-village-post-office |
| 8.56 | push | — | slide doorstep-handover from right; fade #halo-rupee |
| 10.52 | 1.04 | — | pulse #postman-hand |

## s002
Continues: s001
Section label: OVERVIEW
Idea: Payment rules are the Postman's rules; the whole day on one beat line.  In: cut. Framing: wide.
Layout: #flow as s001 (new elements). #rules: same row at 35% opacity; white card x 360–1560, y 380–700: "Payment के नियम" 64 px ink y 500, "= Postman के नियम" 64 px red y 620. #beat: beat-day-line scale 1.1 at x 80–1840, y 380–710 (dots at x 542, 960, 1378, y 512; labels y 670 under dots). "Postman" 52 px at (210, 760). cash-bundle-icon scale 0.8 at x 438–646, y 250–394 above dot-1.
Shots: #flow 0.00, #rules 0.40, #beat 4.22
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | flow row with handover shown |
| 0.40 | wide | — | cut #rules: card pop; type "Payment के नियम" |
| 1.78 | wide | — | words "= Postman के नियम" |
| 3.20 | wide | — | underline words:'Postman' |
| 4.22 | wide | — | cut #beat: draw #line-out |
| 5.08 | wide | — | draw #line-back, #line-back-arrow |
| 6.14 | wide | — | pop "Postman" label |
| 7.62 | wide | — | fade #dot-1-lit; words "eMOs" under dot-1 |
| 9.10 | wide | — | pop cash-bundle-icon |

## s003
Continues: s002
Section label: OVERVIEW
Idea: Three stages on the beat: receipt and out, know the payee, signed paper before money.  In: cut. Framing: wide, push 1.00→1.03.
Layout: #beat as s002. Second line under dot-1 "receipt देकर निकलता" 40 px at (542, 725). Under dot-2 "पहचान" 52 px at (960, 670). Under dot-3 "पहले signed कागज़" 44 px at (1378, 670), "→ फिर पैसा" 44 px green at (1378, 730).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | beat line, dot-1 lit, "eMOs", cash bundle shown |
| 0.68 | push | — | words "receipt देकर निकलता" |
| 1.50 | push | — | pulse #line-out |
| 3.28 | push | — | fade #dot-2-lit; color dot-1 labels #6f6a63 |
| 4.86 | push | — | words "पहचान" |
| 6.38 | push | — | fade #dot-3-lit; words "पहले signed कागज़" |
| 8.86 | 1.03 | — | words "→ फिर पैसा" (green) |

