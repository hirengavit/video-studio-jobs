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

## s129
Continues: no
Section label: PART 9 · PAY ORDER, VP, COD
Idea: many eMOs to one payee, paid together by a pay order; its list form is M.O. 20(a).  In: wipe (from right, 0.5). Framing: wide.
Layout: envelope panel #f3ead6 x 100–1820, y 190–1000. Title "Pay order" English 72 red at (960, 270) + "कई eMOs का एक साथ payment" 44 under (y 330). person-icon "Payee" (scale 0.8) x 160–290, y 430–640, label "Payee" 48 + "आदाता" 36 under. Three emo-form-three-part (scale 0.4, 480×256) fanned x 380–960, y 440–840. Arrow x 1000–1180, y 640. registered-list-sheet (scale 1.4, 448×588) x 1240–1688, y 380–968; band text white Georgia 56 "M.O." (left of band, room for "20(a)").
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #panel; pop #payee + label ("कुछ payees") |
| 1.78 | wide | — | pop #forms (stagger 0.12) on "eMOs" |
| 2.88 | wide | — | type #title "Pay order"; 3.60 words #title-hi |
| 5.34 | wide | — | draw #arrow; slide #list from right on "list" |
| 7.26 | push 1.03 | — | type #band-mo "M.O." |

## s130
Continues: s129
Section label: PART 9 · PAY ORDER, VP, COD
Idea: what the Postman hands over under a pay order.  In: cut. Framing: wide, then card.
Layout: #list as s129; "20(a)" white 56 after "M.O." in band. #card: header "Pay order · Rule 101 · Form M.O. 20(a)" 52 red, y 240. Three envelope columns 540×680 at x 100 / 690 / 1280, y 300–980; red head bands (y 300–400): 1 "Postman देता है", 2 "Payee sign करता है", 3 "Payee रखता है" (white 44). Items 48 English, Hindi 36 under, rows y 470 / 610 / 760.
Shots: #list 0.00, #card 1.33
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.03 | — | type #band-20a "20(a)" |
| 1.33 | wide | — | type #card-head |
| 2.77 | wide | — | fade #col1, #col2, #col3 (heads grey #6f6a63, stagger 0.12) on "screen" |
| 3.53 | wide | — | color #head1 to #9e1b1b; pulse #head1 |
| 6.35 | wide | — | pop #c1-emos "eMOs" |
| 7.51 | wide | — | pop #c1-payorder "Pay order" |
| 10.57 | wide | — | pop #c1-dup "Duplicate list" + "list की दूसरी copy" 36 |

## s131
Continues: s130
Section label: PART 9 · PAY ORDER, VP, COD
Idea: the payee signs the acknowledgements and the pay order/list receipt.  In: cut. Framing: wide.
Layout: #card as s130. Column 2 items: "eMO" / "Acknowledgements" 48 (two lines, y 450–510) + "पावती" 36; ink scribble #sig1 (120×40) right of it; grey note "duplicate list के साथ लगा form" 36 (y 640); "Receipt" 48 + "pay order और list की" 40 (y 760–820).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | color #head2 to #9e1b1b; pulse #head2 ("Payee") |
| 1.12 | wide | — | color #c1-items to #6f6a63 |
| 1.62 | wide | — | pop #c2-acks |
| 3.02 | wide | — | write #sig1 on "sign" |
| 6.52 | wide | — | fade #c2-note on "form" |
| 9.32 | wide | — | pop #c2-receipt on "receipt" |

