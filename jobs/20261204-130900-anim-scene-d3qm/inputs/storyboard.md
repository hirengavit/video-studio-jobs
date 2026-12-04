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

## s154
Continues: s153
Section label: PART 10 · UNPAID AND ACCOUNTS
Idea: for everything handed over, initials in the right MS-27 column.  In: cut. Framing: wide, then push to the column.
Layout: #acct as s153. #book: postmans-book scale 1.5 (1350×780) x 285–1635, y 210–990; cover tag "MS-27" 48; column 4 (#col4) gets amber head chip "Assistant / Treasurer के initials" 44 above it; four ink initial scribbles in its rows.
Shots: #acct 0.00, #book 1.42
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | hold accounts card |
| 1.42 | wide | — | fade #book; type #tag "MS-27" |
| 3.54 | push {on:'#col4', zoom 1.06} | — | highlight #col4 on "सही column" |
| 4.64 | hold | — | pop #col4-chip |
| 7.08 | hold | — | write #initials (stagger 0.15) |
| 8.00 | wide (return) | — | — |

## s155
Continues: no
Section label: PART 10 · UNPAID AND ACCOUNTS
Idea: with the Postman Mobile Application, delivery details go in the app too; returns handed back.  In: cut. Framing: wide.
Layout: mobile-phone-icon scale 1.6 (352×640) x 160–512, y 210–850, screen "PMA" 56; label "Postman Mobile" / "Application" 48 under (y 910–965). "+" 80 at x 600. delivery-slip scale 0.7 (647×409) x 680–1327, y 220–629, band "Delivery slip" 48. Arrow #ret x 700–1300, y 720, label "Returns" 48 under (y 790). Stamp space top-right x 1380–1840, y 190–480.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #phone |
| 0.56 | wide | — | words #phone-label |
| 4.58 | wide | — | slide #slip from right on "slip" |
| 6.20 | wide | — | pop #plus on "app" |
| 7.26 | wide | — | draw #ret on "लौटकर" |
| 8.24 | wide | — | type #ret-label "Returns" |

## s156
Continues: s155
Section label: PART 10 · UNPAID AND ACCOUNTS
Idea: returns go to the Delivery PA with matching and correct remarks; APT nationwide.  In: cut. Framing: wide.
Layout: person-icon x 1400–1560, y 560–820, label "Delivery PA" 48 (y 870). Chip x 620–1340, y 920–1000: "Undelivered items का मिलान + सही remarks" 40 (English 48 not needed; Hindi-led). Red rectangular postmark #apt x 1380–1840, y 190–480, line 1 "APT" 72.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #pa + label |
| 2.22 | wide | — | fade #chip; words #chip-text |
| 4.84 | wide | — | highlight #chip-text (words: 'सही remarks') |
| 7.58 | wide | — | stamp #apt |

