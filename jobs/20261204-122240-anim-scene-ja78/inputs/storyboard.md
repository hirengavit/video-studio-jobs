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

## s039
Continues: no
Section label: PART 3 · IDENTITY AND AUTHORITY
Idea: Three people, three different jobs.  In: cut. Framing: wide.
Layout: title "तीन लोग, तीन अलग काम" red 52 px x 960 y 230; three columns (white cards) x 100–660, 680–1240, 1260–1820, y 280–840: person-icon (scale 0.7) top y 300–480; term 52 px y 560; Hindi 38 px y 610; role 44 px two lines y 700/760. Col 1 "Identifier / पहचानकर्ता" — "claimant कौन है, बताता है"; col 2 "Witness / गवाह" — "निशान या काम attest"; col 3 dashed empty frame (filled in s040).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw three column frames (col 3 dashed) |
| 0.24 | — | — | words title |
| 3.04 | — | — | pop col 1 icon + term |
| 4.84 | — | — | type col 1 role |
| 6.48 | — | — | pop col 2 icon + term |
| 9.80 | — | — | type col 2 role |

## s040
Continues: s039
Section label: PART 3 · IDENTITY AND AUTHORITY
Idea: Authorised person takes money; a witness gets no right to it.  In: cut. Framing: wide.
Layout: col 3 "Authorised person / प्राधिकृत व्यक्ति" — "payee की ओर से पैसा लेता है"; slate note under col 2 x 680–1240 y 900 "गवाह → पैसे का हक" 44 px.
Shots: #compare 0.00, #doubt 8.13 — title "शक दूर न हो, तो?" (64 px, x 960 y 250); line "Postman पूरी तरह संतुष्ट नहीं" (48 px, y 360).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop col 3 icon + term |
| 2.36 | — | — | type col 3 role |
| 4.18 | — | — | fade slate note |
| 6.82 | — | — | strike words:'पैसे का हक' |
| 8.13 | wide | — | shot #doubt; words title |
| 10.01 | — | — | words line |
| 12.29 | — | — | underline words:'नहीं' |

## s041
Continues: s040
Section label: PART 3 · IDENTITY AND AUTHORITY
Idea: Doubt → no payment, eMO back to office, claimant collects there.  In: cut. Framing: wide.
Layout: flow row y 460–760: slate box x 120–520 "payment नहीं" 48 px; arrow; photo india-post-office-front-cutout x 760–1160 (360 tall, vs-cutout) with "eMO वापस office" 44 px under; arrow; box x 1360–1800 "claimant office आकर ले" 44 px two lines.
Photo: india-post-office-front-cutout — small standing cut-out (fallback icon-village-post-office).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + line held |
| 0.54 | — | — | stamp slate box |
| 2.16 | — | — | draw arrow 1 |
| 3.62 | — | — | pop photo; fade its label |
| 5.74 | — | — | draw arrow 2 |
| 7.98 | — | — | slide right box from right |

