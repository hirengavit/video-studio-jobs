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

## s025
Continues: s024
Section label: PART 2 · BEFORE THE BEAT
Idea: That doesn't let every village official carry that much cash; authorised limits rule.  In: cut. Framing: wide.
Layout: #form as s024. #village: icon-village-post-office x 200–600, y 300–700; "गाँव का delivery official" 44 px at (400, 760) centred. cash-bundle-icon scale 1.6 at x 760–1176, y 420–708. Slate text "उतना cash ले जाने का हक" 48 px at (1240, 560); slate cross over the bundle. Green pills y 830–910: "authorised limits" 48 px x 300–900; "तय payment व्यवस्था" 48 px x 1000–1620.
Shots: #form 0.00, #village 1.22
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | eMO form with green pill held |
| 1.22 | wide | — | cut #village: post office shown |
| 1.76 | wide | — | words "गाँव का delivery official" |
| 4.06 | wide | — | pop cash-bundle-icon |
| 5.82 | wide | — | words slate "उतना cash ले जाने का हक" |
| 6.02 | wide | — | draw slate cross over bundle |
| 7.44 | wide | — | pop green "authorised limits" |
| 9.28 | wide | — | pop green "तय payment व्यवस्था" |

## s026
Continues: no
Section label: PART 2 · BEFORE THE BEAT
Idea: When eMO + VP + customs value exceeds the set maximum, the Postmaster sends an escort.  In: cut. Framing: wide.
Layout: stacked bar x 300–520 from base y 880: eMOs (red) 200 tall, VP (#8a5d00) 160, customs (#4b4f58) 160; labels 48 px at x 560 beside each: "eMOs", "VP", "customs duty articles". Dashed line y 480, x 220–1000; "तय maximum" 44 px at (1020, 490). Right: person-icon Postmaster base (1240, 860), "Postmaster" 48 px at y 920; arrow to Postman icon (1520) and escort icon (1700), base 860; "Postman" 40 px at (1520, 920).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | grow eMOs segment (y, bottom); fade "eMOs" |
| 1.16 | wide | — | grow VP segment; fade "VP" |
| 2.46 | wide | — | grow customs segment; words "customs duty articles" |
| 5.76 | wide | — | draw dashed line; fade "तय maximum" |
| 6.70 | wide | — | pulse customs segment |
| 7.94 | wide | — | pop Postmaster icon + label; pop Postman icon + label |
| 9.34 | wide | — | slide escort icon from right |
| 9.68 | wide | — | draw arrow Postmaster → pair |

## s027
Continues: s026
Section label: PART 2 · BEFORE THE BEAT
Idea: Who escorts, and the three places the escort signs.  In: cut. Framing: wide.
Layout: #escort as s026; pills 64 tall at x 1100–1800, y 200/280/360 (48 px): "दूसरा Postman", "चुना हुआ official", "Head Postman". #signs: card x 120–1800, y 190–960; "Escort के तीन sign" red 52 px at (180, 260); rows y 340–500, 540–700, 740–900, red stamp 1/2/3 + text: "Register of eMOs received" 48 px / "Postmaster के order के नीचे" 40 px; "वही register · Treasurer के सामने" 44 px / "Postman की acquittance के नीचे" 40 px; "MS-27 remarks column" 48 px / "हर paid eMO के आगे" 40 px.
Shots: #escort 0.00, #signs 6.90
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop pill "दूसरा Postman" |
| 2.02 | wide | — | pop pill "चुना हुआ official" |
| 4.22 | wide | — | pop pill "Head Postman" |
| 6.90 | wide | — | cut #signs: card + title shown |
| 8.50 | wide | — | fade rows 1–3, stagger 0.10 |

