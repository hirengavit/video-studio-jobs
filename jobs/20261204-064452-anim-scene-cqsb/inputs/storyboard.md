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

## s106
Continues: s105
Section label: PART 7 · PENSION eMO
Idea: Plus two respected villagers; first month of each quarter.  In: cut. Framing: wide.
Layout: as s105. "+" 64 px x 960, y 870 (#plus); two person-icons x 1060–1360, y 760–960 (#v1 #v2) and label x 1400 "2 सम्मानित व्यक्ति" 48 px (#vl). Four brackets under strip y 480–510 over each quarter (#q1–#q4); label y 560 centred "हर तिमाही का पहला महीना" 44 px (#ql).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #plus |
| 1.58 | wide | — | pop #v1 #v2 {stagger: 0.2}; type #vl |
| 3.52 | wide | — | pulse #v1 #v2 |
| 6.68 | wide | — | draw #q1 #q2 #q3 #q4 {stagger: 0.12} |
| 7.48 | wide | — | type #ql |

## s107
Continues: s106
Section label: PART 7 · PENSION eMO
Idea: Rule follows the payment month; October example.  In: cut. Framing: wide.
Layout: #months: rule line x 1000–1780, y 240 "नियम = payment का महीना" 48 px (#rule). Sub-shot #ex: header x 140, y 250 "Example · October में paid pension eMO" 52 px (#eh); left ack back card x 140–1000, y 320–980 (#back), red band "Acknowledgement · पीछे" 44 px; right OCT tile 300×200 x 1260–1560, y 360–560 (#otile) "OCT" 72 px.
Shots: #months 0.00, #ex 6.47
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried strip shows |
| 2.96 | wide | — | type #rule |
| 4.80 | wide | — | underline #rule {words: 'payment का महीना'} |
| 6.47 | wide | — | #ex shown; type #eh |
| 7.89 | wide | — | fade #back |
| 11.13 | wide | — | highlight #eh {words: 'October'}; pop #otile |

## s108
Continues: s107
Section label: PART 7 · PENSION eMO
Idea: Postman writes the certificate and signs with date.  In: cut. Framing: push 6% on #back.
Layout: #ex as s107. On #back, Caveat 48 px: #cl1 y 480 "Certificate:"; #cl2 y 560 "pensioner ज़िंदा है" (Hindi Noto 44 px); signature scribble x 560–900, y 760 (#sig); "तारीख" box x 200–480, y 720–800 with label 40 px (#dt).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried layout shows |
| 2.88 | {on:'#back', zoom:1.06} | — | write #cl1 |
| 4.72 | — | — | draw #dt |
| 5.90 | — | — | write #sig {dur: 0.8} |
| 7.92 | — | — | write #cl2 |
| 10.06 | — | — | highlight #dt |
| 11.20 | wide | — | camera returns |

