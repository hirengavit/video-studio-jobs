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

## s087
Continues: no
Section label: PART 6 · MINORS
Idea: Rule 102 gives three routes; the test decides.  In: wipe (from right, 0.5). Framing: wide.
Layout: white document card x 120–1800, y 190–1000. Left red perforated badge x 160–500, y 230–560: "RULE · नियम" 40 px pale yellow, "102" 140 px white (#num). Title x 560, y 300 "Minor के नाम eMO" 64 px ink (#title). Three empty red route stamps 170×170 at x 560/790/1020, y 360–530 (#r1 #r2 #r3, white "1" "2" "3" 80 px). Postmark slot x 1420–1760, y 230–560 empty. Test band y 600–700 x 160–1760 (#test-band, soft yellow frame), text "लेन-देन समझता है या नहीं?" 56 px (#test).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + badge frame shown; type #title |
| 3.04 | wide | — | stamp #num |
| 3.88 | wide | — | pop #r1 #r2 #r3 {stagger: 0.25} |
| 6.20 | wide | — | draw #test-band |
| 8.50 | wide | — | type #test (cps 26) |

## s088
Continues: s087
Section label: PART 6 · MINORS
Idea: No fixed age; "under years of discretion" defined.  In: cut. Framing: wide, 5% push to lower band.
Layout: as s087. Postmark x 1440–1740, y 250–540 round red "कोई तय उम्र नहीं" 44 px (#pm). Lower strip y 740–980: slate note x 160–860 "Savings account वाली उम्र" 48 px (#sav); key-term card x 920–1760: "Under years of discretion" 52 px bold red (#ud), "लेन-देन समझने लायक नहीं" 44 px grey (#ud-hi).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight #test {words: 'समझता'} |
| 2.86 | wide | — | stamp #pm |
| 4.82 | wide | — | pop #sav |
| 7.20 | push 1.05 y+80 | — | strike #sav |
| 8.32 | — | — | words #ud |
| 11.42 | — | — | type #ud-hi |
| 13.00 | — | — | underline #ud-hi {words: 'लेन-देन समझने'} |

## s089
Continues: no
Section label: PART 6 · MINORS
Idea: Three route cards; route 1 conditions.  In: cut. Framing: wide.
Layout: title x 140, y 230 "Minor · तीन रास्ते" 56 px (#t). Three tall white cards y 280–990: #c1 x 120–660, #c2 x 690–1230, #c3 x 1260–1800; header bands (#h1–#h3) "रास्ता 1/2/3" 48 px white; person-icon 160 h in each top (#p1 adult+child via person-icons, #p2 child alone, #p3 older child). Card 1 lines x 150, 44 px: "लेन-देन नहीं समझता" (#c1a, y 640), "+ parent या guardian के साथ" (#c1b, two lines y 720–780).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | type #t |
| 1.06 | wide | — | fade #c1 #c2 #c3 {stagger: 0.15} (bands grey) |
| 1.96 | wide | — | color #h1 {to: '#9e1b1b'}; pop #p1 |
| 4.78 | wide | — | write #c1a |
| 7.14 | wide | — | write #c1b |
| 9.30 | wide | — | highlight #c1b {words: 'के साथ'} |

