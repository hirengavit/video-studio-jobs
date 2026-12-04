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

## s136
Continues: no
Section label: PART 9 · PAY ORDER, VP, COD
Idea: big post offices have special payment arrangements for bulk payees.  In: cut. Framing: wide.
Layout: Photo frame left x 120–900, y 240–780 (white border). Right x 980–1800: heading "खास payment इंतज़ाम" 56 red (y 290); three sand chips 800×110 at y 380 / 520 / 660: "Firms" 48 + "फ़र्म" 36; "Business houses" 48 + "व्यापारिक संस्थान" 36; "सरकारी offices" 48.
Photo: india-post-office-counter — rectangular, slow push inside frame; fallback icon-circle-office scale 1.4 centred in the frame.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #photo ("बड़े post offices") |
| 1.70 | wide | — | words #heading on "खास" |
| 4.88 | wide | — | slide #chip-firms from right |
| 5.83 | wide | — | slide #chip-business from right |
| 7.74 | push 1.03 | — | slide #chip-govt from right |

## s137
Continues: s136
Section label: PART 9 · PAY ORDER, VP, COD
Idea: three ways of payment; one payment can't take two routes.  In: cut. Framing: wide.
Layout: as s136; grey note "बहुत सारे money orders" 40 under chips (y 790). Bottom row y 830–990, three white tiles 540×160 at x 100 / 690 / 1280: icon-claim-cheque (scale 0.5) + "Cheque" 48; "Postal pay order" 48; "Book adjustment" 48. Bracket #pair above tiles 1–2 (x 120–1210, y 815) with label "एक ही payment" 40.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.03 | — | hold |
| 0.42 | push 1.03 | — | fade #note-many |
| 2.87 | wide | — | color #chips to #6f6a63 |
| 3.12 | wide | — | pop #tile-cheque |
| 4.24 | wide | — | pop #tile-payorder |
| 6.62 | wide | — | pop #tile-book |
| 7.98 | wide | — | draw #pair; fade #pair-label |
| 9.48 | wide | — | pulse #tile-cheque |
| 10.64 | wide | — | pulse #tile-payorder |

## s138
Continues: s137
Section label: PART 9 · PAY ORDER, VP, COD
Idea: no double route; then how a VP money order works.  In: cut. Framing: wide, then flow.
Layout: slate cross + "दोनों से ✗" 44 on #pair. #vp: title "VP money order" 64 red (y 260). Flow row y 480–820: vp-parcel-icon (scale 0.8) + person-icon "VP article पाने वाला" 40 at x 120–480; arrow + cash-bundle-icon "रकम" 44 at x 560–760; icon-village-post-office (scale 0.6) "Post office" 48 at x 820–1060; arrow labelled "VP money order" 48 x 1100–1500; person-icon "भेजने वाला" 44 at x 1560–1760.
Shots: #modes 0.00, #vp 2.36
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #pair-no |
| 0.72 | wide | — | draw #pair-cross (slate) on "नहीं" |
| 2.56 | wide | — | type #vp-title |
| 4.04 | wide | — | pop #parcel; 5.50 pop #addressee + label |
| 6.64 | wide | — | draw #a1; pop #cash on "रकम" |
| 7.00 | wide | — | pop #po |
| 9.66 | wide | — | pop #sender + label on "भेजने" |
| 10.74 | wide | — | draw #a2; fade #a2-label "VP money order" |

