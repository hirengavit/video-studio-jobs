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

## s157
Continues: s156
Section label: PART 10 · UNPAID AND ACCOUNTS
Idea: APT started 4 August 2025; whatever the system, the duty stays.  In: cut. Framing: wide, then line card.
Layout: #apt lines 48 under "APT": "Advanced Postal" / "Technology" / "4 August 2025". #duty: line "System कोई भी हो, duty वही" 64 ink (y 320); three tick rows (green circle ticks + 48 text) slots at y 470 / 630 / 790, x 300–1620 (fill in s158).
Shots: #pma 0.00, #duty 7.60
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | hold |
| 0.88 | wide | — | words #apt-name on "Advanced" |
| 4.10 | push 1.03 | — | type #apt-date "4 August 2025" |
| 7.60 | wide | — | words #duty-line |
| 9.42 | wide | — | underline #duty-line (words: 'duty वही') |

## s158
Continues: s157
Section label: PART 10 · UNPAID AND ACCOUNTS
Idea: the three duties; then what if an eMO is lost.  In: cut. Framing: wide, then lost card.
Layout: #duty rows: "सही payment report", "साफ़ unpaid remark", "cash और कागज़ों का पूरा हिसाब" 48. #lost: amber header "eMO खो जाए, तो?" 64 (y 290); person-icon "Postman" 48 x 260–420, y 480–740; arrow x 480–1180, y 610, green label "तुरंत" 48 above; icon-village-post-office (scale 0.65) x 1240–1500, y 450–710 label "Post office" 48.
Shots: #duty 0.00, #lost 7.86
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #tick1; words #d1 |
| 1.78 | wide | — | pop #tick2; words #d2 |
| 4.36 | wide | — | pop #tick3; words #d3 |
| 7.86 | wide | — | stamp #lost-head |
| 9.68 | wide | — | pop #postman + label |
| 10.38 | wide | — | draw #arrow; pop #now |
| 11.00 | wide | — | pop #po + label |

## s159
Continues: s158
Section label: PART 10 · UNPAID AND ACCOUNTS
Idea: report to the Postmaster at once, no waiting for the beat's end; then the contrast.  In: cut. Framing: wide, then contrast.
Layout: #lost + person-icon "Postmaster" 48 x 1580–1740, y 470–730 (green pill "बताता" 40 under); slate card x 300–1600, y 840–960 "Beat खत्म होने तक रुकना" 44. #diff: header "एक फर्क" 52 (y 260); two envelope halves 820×640 at x 100 / 1000, y 330–970; left: "Unpaid eMO" 52, line "Postman → office लौटाता" 44, icon-village-post-office (scale 0.5).
Shots: #lost 0.00, #diff 7.36
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | hold |
| 0.57 | wide | — | pop #postmaster + pill |
| 3.64 | wide | — | pop #wait-card |
| 6.27 | wide | — | strike #wait-card on "मना" |
| 7.70 | wide | — | words #diff-head; fade #halves |
| 9.34 | wide | — | type #left-head "Unpaid eMO" |
| 10.86 | wide | — | words #left-line; pop #left-po |

