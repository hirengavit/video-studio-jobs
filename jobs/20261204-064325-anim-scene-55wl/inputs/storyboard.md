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

## s060
Continues: s059
Section label: PART 4 · PAYMENT ORDER
Idea: steps 4–5; then the short form: signed paper to the Postman first.  In: cut. Framing: wide.
Layout: #hand: piece:doorstep-handover at (300,230) scale 1.2 (1320×768); "छोटे में:" (120,220, 44 px); step pill "1" red (near receipt); labels 48 px over halos.
Shots: #steps 0.00, #hand 6.10
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 4 holds lit |
| 0.80 | wide | — | highlight words "signature" |
| 1.70 | wide | — | card 5 "Payment की तारीख" color ink; cards 2–3 color #6f6a63 |
| 5.04 | wide | — | highlight words "तारीख" |
| 6.10 | wide | — | #hand: handover draw; "छोटे में:" fade |
| 7.14 | wide | — | pill "1 · पहले" pop |
| 8.02 | wide | — | #halo-receipt fade; "signed कागज़" pop |
| 8.94 | wide | — | "→ Postman" pop |
| 9.80 | wide | — | pulse #postman-hand |

## s061
Continues: s060
Section label: PART 4 · PAYMENT ORDER
Idea: then money to payee; coupon stays with payee, acknowledgement returns signed.  In: cut. Framing: wide.
Layout: #form2: new emo-form-three-part at (160,250) scale 0.8 (960×512); "दो अलग कागज़" pill (960,200, 48 px); payee-house-icon scale 0.7 at (1560,520); "payee के पास" (1700,840, 44 px); icon-village-post-office scale 0.5 at (160,800); arrow from #ack down-left; "signed होकर office" (400,960, 44 px).
Shots: #hand 0.00, #form2 3.39
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | handover holds; pill "2 · फिर" pop |
| 0.52 | wide | — | #halo-rupee fade; "पैसा" pop |
| 1.24 | wide | — | "→ payee" pop |
| 2.38 | wide | — | pulse #addressee-hand |
| 3.39 | wide | — | #form2 draw; #coupon-band "Coupon / कूपन" write |
| 4.73 | wide | — | #ack-band "Acknowledgement / पावती" write |
| 6.49 | wide | — | "दो अलग कागज़" pop |
| 7.99 | wide | — | #coupon move by [420,0] (soft) |
| 8.77 | wide | — | house pop |
| 9.39 | wide | — | "payee के पास" fade |
| 11.91 | wide | — | scribble write on #ack-sign |
| 12.77 | wide | — | office pop; arrow draw |
| 13.15 | wide | — | "signed होकर office" type |

## s062
Continues: no
Section label: PART 4 · PAYMENT ORDER
Idea: the trap: coupon vs acknowledgement; then remitter's proof question.  In: cut. Framing: wide.
Component: exam-trap — banner line "Coupon ≠ Acknowledgement" / "इन्हीं दोनों को मिलाकर trap"; left card COUPON / कूपन "payee के पास रहता है"; right card (yellow border) ACKNOWLEDGEMENT / पावती "signed होकर office लौटता है"; stamps hold mini payee-house-icon / icon-village-post-office; remember bar "Coupon → payee · Acknowledgement → office".
Layout: #q: header "Remitter को payment का सबूत?" (960,260; Remitter 56 px bold, Hindi 52 px); person-icon "Remitter" left (160,330) scale 0.8.
Shots: #trap 0.00, #q 4.20
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner + card frames draw |
| 0.62 | wide | — | "EXAM TRAP · परीक्षा का जाल" stamp |
| 1.50 | wide | — | cards slide (left, right; stagger 0.2) |
| 2.42 | wide | — | underline words "लौटता है" |
| 3.08 | wide | — | remember bar reveal |
| 4.20 | wide | — | #q: header words; person-icon pop |
| 5.48 | wide | — | highlight words "सबूत" |

