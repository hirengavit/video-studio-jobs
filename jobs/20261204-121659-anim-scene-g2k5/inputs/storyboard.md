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

## s020
Continues: s019
Section label: PART 2 · BEFORE THE BEAT
Idea: Slip filed at day's end; Postman signs the slip copy on receiving eMOs and cash.  In: cut. Framing: wide.
Layout: #slip as s019. Band text "eMO delivery slip" 48 px white on #band. Line under slip at (880, 960): "दिन के अंत में → delivery department में file" 44 px. Signature scribble path (ink) on #sign-line (x ≈1583–1783, y ≈ 870).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slip shown; type "eMO delivery slip" in band |
| 0.76 | wide | — | words "दिन के अंत में" |
| 2.02 | wide | — | words "→ delivery department में file" |
| 4.69 | wide | — | color file line #6f6a63 |
| 9.41 | wide | — | pulse #copy |
| 10.27 | wide | — | write signature scribble on #sign-line |

## s021
Continues: s020
Section label: PART 2 · BEFORE THE BEAT
Idea: Above the signature he writes the total cash in words and figures; then the cash limits.  In: cut. Framing: zoom onto the total line, back to wide before the sub-shot.
Layout: #slip as s020. On the total line (x 1383–1583, y ≈ 825): "कुल cash:" 36 px ink at (1180, 830); "शब्दों में" 36 px at (1390, 812), "अंकों में" 36 px at (1390, 858) (≈58 px on screen at zoom 1.6). #head: white card x 160–1760, y 380–700: "Cash की limits" red 72 px y 520, "Rule 92(3)" 52 px grey y 610.
Shots: #slip 0.00, #head 8.62
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | {on:'#total-line', zoom:1.6} | — | slip with signature shown |
| 1.52 | zoom | — | type "कुल cash:" |
| 4.38 | zoom | — | words "शब्दों में" |
| 5.70 | zoom | — | words "अंकों में" |
| 7.08 | wide | — | camera returns |
| 8.62 | wide | — | cut #head: pop card; type "Cash की limits" |
| 9.12 | wide | — | fade "Rule 92(3)" |

## s022
Continues: s021
Section label: PART 2 · BEFORE THE BEAT
Idea: Aggregate limits cover six kinds of work incl. money orders; Postman ₹40,000.  In: cut. Framing: wide.
Layout: #head as s021 + "aggregate limits" 56 px amber on #fde9a6 at (960, 780). #list: "छह तरह के काम, सब मिलाकर" red 56 px at (220, 260); six pills 480×120 at x 220/740/1240, y 420 and 600, 52 px: insured, VP, COD / banking, money orders, IPPB. #table: card x 120–1800, y 200–740; red header y 200–300: "Official" | "Limit" | "बढ़ाकर" 48 px white (cols x 120–900, 900–1350, 1350–1800); row 1 y 320–520: "Single Postman" 52 px + "अकेला Postman" 40 px grey; row 2 y 540–740: "ABPM" + "or Dak Sewak" 52 px, "अकेला ABPM या Dak Sewak" 40 px. Source grey 32 px at (120, 960).
Shots: #head 0.00, #list 2.06, #table 8.48
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | header card shown |
| 0.56 | wide | — | reveal "aggregate limits" |
| 2.06 | wide | — | cut #list: type title |
| 4.88 | wide | — | pop six pills, stagger 0.08 |
| 6.18 | wide | — | color "money orders" pill #9e1b1b; highlight it |
| 8.48 | wide | — | cut #table: card, header, source shown |
| 9.04 | wide | — | words row 1 label |
| 10.22 | wide | — | count "₹40,000" (en-IN) |
| 12.06 | wide | — | type "ABPM"; fade Hindi line |
| 13.88 | wide | — | words "or Dak Sewak" |

