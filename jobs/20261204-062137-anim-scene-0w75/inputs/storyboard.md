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

## s015
Continues: s014
Section label: PART 1 · PAYMENT BASICS
Idea: Some payees need a special identity method: minor, illiterate, unable to give acquittance.  In: cut. Framing: wide.
Layout: #limits as s014 (new elements). #special: "पहचान का खास तरीका" red 60 px at (160, 250); three grey dashed circles r 110 at centres x 280, 660, 1060, y 500; person-icons there, base y 640: child (scale 0.8, #fde9a6), adult, adult. Labels y 720: "Minor" 56 px + "नाबालिग" 40 grey y 775; "अनपढ़" 52 px; "शरीर या मन की हालत" 44 px y 720, "→ acquittance न दे सके" 44 px y 780. Right x 1380–1800 kept empty for s016.
Shots: #limits 0.00, #special 2.09
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | limits card held |
| 2.09 | wide | — | cut #special: three dashed circles |
| 3.41 | wide | — | type title |
| 5.89 | wide | — | pop child icon; words "Minor" + Hindi |
| 6.81 | wide | — | pop adult icon; words "अनपढ़" |
| 8.07 | wide | — | pop third icon; words "शरीर या मन की हालत" |
| 10.09 | wide | — | words "→ acquittance न दे सके" |

## s016
Continues: s015
Section label: PART 1 · PAYMENT BASICS
Idea: Their identity is checked under DG's administrative instructions; details come in later parts.  In: cut. Framing: wide.
Layout: #special as s015. Arrow x 1310→1380, y 500. Document card white, #ead9a8 border, x 1380–1800, y 270–730, red top strip: "Director General" 48 px y 370, "के" 44 px y 430, "administrative" 48 px y 500, "instructions" 48 px y 560. Footer: "आगे, एक-एक करके:" 44 px grey at (180, 935); chips 240×80 at x 700, 980, 1260, y 880–960: "Part 5", "Part 6", "Part 8" 48 px on #7d1414.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three payees shown |
| 1.30 | wide | — | draw arrow; slide card from right; type "Director General" |
| 2.46 | wide | — | fade "के" |
| 3.02 | wide | — | words "administrative instructions" |
| 5.20 | wide | — | three icons color #6f6a63 |
| 8.38 | wide | — | fade "आगे, एक-एक करके:" |
| 9.54 | wide | — | pop chips Part 5 · 6 · 8, stagger 0.30 |

## s017
Continues: no
Section label: PART 1 · PAYMENT BASICS
Idea: Exam trap: ₹10,000 per MO limit is not the Postman's cash limit.  In: cut. Framing: wide.
Component: exam-trap — banner y 180–330 ("EXAM TRAP · परीक्षा का जाल" 36 px, trap "₹10,000 ≠ Postman का cash" 52 px white, "Exam में यहीं confusion" 40 px pale yellow); left card x 120–940, y 370–790: "ONE MONEY ORDER · एक MO", "एक money order की सीमा" 44 px, stamp "₹10,000"; right (trap, yellow border) x 980–1800: "Postman कितना cash ले जाए" 44 px, stamp "92(3)", closing "बिलकुल अलग नियम" 44 px; remember bar y 830–990: "MO limit ≠ cash limit (Rule 92(3))" 48 px + "दोनों अलग नियम" 40 px amber.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner with label shown |
| 0.91 | wide | — | words trap line + Hindi |
| 2.82 | wide | — | slide left card; stamp "₹10,000" |
| 4.47 | wide | — | words "एक money order की सीमा" |
| 5.70 | wide | — | slide right card; type "Postman कितना cash ले जाए" |
| 7.48 | wide | — | stamp "92(3)" |
| 8.62 | wide | — | words "बिलकुल अलग नियम"; underline words:'अलग' |
| 9.59 | wide | — | reveal remember bar from left |

