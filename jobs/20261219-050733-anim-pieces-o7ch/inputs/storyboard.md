# Storyboard: Foreign post, customs: declarations, assessment and restrictions

Calm annotated slides. No character anywhere: no `data-rig`, no `rigs` block, no person. Every scene is a card, a
table, a stamp, an icon or a photo on the cream canvas (#fbf7ee), built on its word, then held.

## Shared

**Series tag: FOREIGN POST** (top-right pill, every scene, never animated). The app draws the frame; scenes set
`data-section` only. Section labels (English only, change only with the part):
- s001–s009: `FOREIGN POST · CUSTOMS`
- s010–s029: `PART 1 · CUSTOMS CONTROL` · s030–s046: `PART 2 · CN 22, CN 23, CP72` · s047–s048: `RECAP · PARTS 1–2`
- s049–s068: `PART 3 · EAD AND KYC` · s069–s089: `PART 4 · EXPORT DOCUMENTS` · s090–s092: `RECAP · PARTS 3–4`
- s093–s114: `PART 5 · EXPORT DUTY` · s115–s136: `PART 6 · ASSESSMENT` · s137–s139: `RECAP · PARTS 5–6`
- s140–s168: `PART 7 · PAYMENT AND DEMURRAGE` · s169–s170: `RECAP · PART 7`
- s171–s198: `PART 8 · PROHIBITIONS` · s199–s225: `PART 9 · VALUABLES` · s226–s228: `RECAP · PARTS 8–9`
- s229–s246: `PART 10 · ANTIQUITIES AND NDPS` · s247–s255: `PART 11 · TRADE POLICY` · s256–s258: `RECAP · PARTS 10–11`
- s259–s284: `PART 12 · DETENTION` · s285–s294: `THINGS TO REMEMBER` · s295: `CLOSE`

**Fixed layout (all scenes):** the app's header holds y 0–120; content lives in x 100–1820, y 150–1000.
Postal terms: English Inter bold 80–96 px (ink), the Hindi translation 44–52 px Noto Sans Devanagari in
#6f6a63 directly beneath, fading in ~0.5 s after the English. Hindi body text ≥ 40 px, line height 1.3.
Document cards: white #ffffff, 4 px #ead9a8 border, reference in Georgia, a "सार (gist)" line in Hindi, the source
in grey beneath; never invented rule text. Key-fact stamps: perforated red #9e1b1b stamp card, white Inter
bold text, `stamp` entrance. Wrong ideas: slate #4b4f58 strike + slate cross, never red. Correct / allowed: green
#2e7d4f. Highlights: yellow band #fde9a6 swept behind the phrase on its word. Denied moves (kit): smear, ticker,
scatter, spin, float, wiggle, shake, bounce, flip, letters.

### Pieces (library ids; reuse = already in the library)
- **`foreign-parcel-tagged`** (new): the recurring picture. Simple kraft #f3ead6 parcel 300×220 with 3 px ink
  outline, crossed ink string, a small white declaration tag (blank, red top strip) tied on by a short string at
  the top-right corner. Anchors: base, top, grip, tag. Wherever a single parcel stands for "the item" (scene list
  in shared.json; s001 to s295).
- **`customs-route-line`** (new): flat four-stop line 1600×300: four round stop discs (r 70) on 520 px centres
  joined by a 3 px ink line, each with a flat ink icon (post box = Sender, post-office building = Post Office,
  scales = Customs, house = Delivery), a blank label strip under each, and a blank yellow band #fde9a6 behind each
  stop (`#band-1`…`#band-4`, hidden until a scene colours the active one). Anchors: base, top, stop-1, stop-2,
  stop-3, stop-4. Scenes: s001, s003, s004, s115–s117, s140, s141, s279–s282, s294.
- **`round-postmark`** (new): round postmark r 90, 3 px red #9e1b1b double ring, blank centre band for a date or
  word, three wavy cancel lines to its right. Anchors: base, top. Every date / verdict / source stamp
  (19 scenes, listed in shared.json).
- **`key-fact-stamp`** (new): perforated postal-red stamp card 1100×300, white inner rule 12 px in, blank centre for
  3–5 white words (Inter bold 80 px), a small yellow corner bar. Anchors: base, top. Every key-fact stamp the
  screen notes list (s003 "Postage ≠ customs clearance" first; 25 scenes in shared.json).
- **`table-card`** (reuse): white table with red header band; scenes letter it and draw it shorter as needed.
  Scenes: offices table s017–s022, then every table (PBE, memo, demurrage, prohibited list, Rule 16…).
- **`declaration-tag`** (reuse): CDF / generic declaration form tag. Scenes: Part 2 and Part 3 declarations.
- **`notification-sheet`** (reuse): the blank document card for regulation / act / circular references with a
  gist. Scenes: s002 and every reference card (Regs 31–32, 61, 120(3), UPU Art. 17-210, Customs Act sections,
  CBIC Circular 35/2026, Antiquities Act, NDPS Rules, FTDR Act s20, PO Act 2023 s9, PO Rules 2024 r16).
- **`invoice-sheet`** (reuse): invoice / list / document. Parts 3–5.
- **`system-screen-icon`** (reuse): electronic data, EAD, e-PBE, FPO Import Application, email Call Letter.
- **`foreign-route-strip`** (reuse): sea route between countries for outward/inward mail moments.
- **`jewellery-box`** (reuse) and **`security-certificate`** (reuse): Part 9 valuables.
- **`cod-parcel-face`** (reuse): big parcel face when a scene shows where a label / document envelope goes (s041–s043).
- **`icon-customs-scales`** (new): flat ink balance scales 240×240 on a small plinth, palette fills, 3 px ink;
  stands for Customs / the Postal Appraiser's decision (never a person). Anchors: base, top. Scenes: s003,
  s004, s011, s014, s024, s026, s081, s093, s094, s115, s116, s148, s149, s156, s260.
- **`fee-coin`** (new): flat round coin 200×200, yellow #f2b705 fill, 3 px ink rim, blank centre for a word.
  Anchors: base, top. Scenes: s013–s015, s140, s156, s157, s162, s167, s168 (four coins Duty, Clearance fee,
  Demurrage, Repacking charge).
- **`cn-label`** (new): generic small customs-declaration label 420×300, white with ink outline, blank heading band
  for "CN 22" / "CN 23" lettering, four tick boxes (gift, documents, sample, other), three blank grey rules; not a
  copy of any real form. Anchors: base, top, grip. Scenes: s030–s044 (where shown), s069–s071, s082–s084.

### Set
- **`rules-counter`** (reuse set): the sorting counter with prohibited / restricted / suspect trays. Spots
  tray-prohibited, tray-restricted, tray-suspect, tag-*, label-*, counter-left, counter-right; framings wide,
  medium, close, close-prohibited, close-restricted, close-suspect. Scenes: s173. Used empty (no person).
- Library pieces also used: `icon-open-wrapper` (s191, s192).

### Real photos (paper cut-out, white border, tilted 1–2°, small grey caption)
Library: `customs-declaration-label` (+cutout), `indian-rupee-banknotes` (+cutout), `printed-invoice-bill`,
`mail-bags-heap` (+cutout), `post-office-counter-scale`. New (materials.json):
`cp72-dispatch-note`, `document-envelope-on-parcel`, `gold-bullion-bars`,
`gold-coins`, `antique-coin`, `antique-sculpture`. Every photo scene works drawn if the photo can't be found.

## Continuity

No character, so continuity is layout. Scenes in one part that build on the same card or table say
`Continues:` and cut; a new card in the same part cuts too; a new part opens with a `fade` (0.5 s) on its
chapter-title scene; recap scenes arrive with a `wipe` from the right. The four-stop route line always reads left
to right (Sender → Delivery); inward mail is shown on the same line, never mirrored. Big tables (offices,
prohibited list, Rule 16, demurrage, SOP steps) stay on screen across their scenes with highlights moving row
by row; those scenes `Continue` the one before.

## s001
Continues: no
Section label: FOREIGN POST · CUSTOMS
Idea: the hook. A tagged parcel stands on the four-stop route, Customs stop already lit; the title states the topic.
Transition in: cut. Framing: wide, slow push-in 1.00→1.05.
Layout: title "Customs" (Inter bold 120, ink) at 960,250; three word pills under it at y 380 (x 560 / 960 / 1360); `customs-route-line` 1600 wide at 160,620 (stops at 360/880/1400/1920→ scaled to fit x 260–1660); `foreign-parcel-tagged` scale 0.7 on stop-3.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title "Customs", route line, parcel on Customs stop, `#band-3` yellow all visible |
| 1.24 | push-in starts | — | `pulse` #title |
| 2.42 | — | — | `pop` pill "declarations" |
| 3.76 | — | — | `pop` pill "assessment" |
| 4.90 | — | — | `pop` pill "restrictions" |
| 6.68 | — | — | Hindi line "विदेश जाने और आने वाली डाक" `fade` at 960,500 |
| 9.62 | — | — | `highlight` stop-3 label "Customs" |
| 11.34 | 1.05 | — | hold |

## s002
Continues: no
Section label: FOREIGN POST · CUSTOMS
Idea: the rules live in Post Office Regulations 2024, in force 16 Dec 2024.
Transition in: cut. Framing: wide.
Layout: `notification-sheet` scale 1.15 at 520,160 (band "Post Office Regulations 2024"); right: `round-postmark` scale 1.6 at 1360,560.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sheet visible, band blank; Hindi "डाक वाले नियम" at 600,250 above rules |
| 1.90 | — | — | `type` band "Post Office Regulations" |
| 3.22 | — | — | `pop` "2024" (Inter 96, red) under band |
| 5.26 | — | — | `draw` #postmark |
| 5.76 | — | — | `stamp` postmark date "16 DEC 2024" |
| 8.34 | — | — | Hindi "लागू" `fade` under postmark (green #2e7d4f) |
| 9.49 | — | — | hold |

## s003
Continues: no
Section label: FOREIGN POST · CUSTOMS
Idea: the whole picture in two lines; key fact "Postage ≠ customs clearance"; then the three roles start.
Transition in: cut. Framing: wide.
Layout: header "पूरी तस्वीर: दो lines" at 960,190 (48, grey); `key-fact-stamp` at 960,380; `customs-route-line` x 160–1760 at y 640–940; `icon-customs-scales` stands in stop-3 disc.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | header + route line (grey) visible |
| 2.12 | — | — | `stamp` key-fact stamp "Postage ≠ customs clearance" |
| 5.42 | — | — | `underline` words "≠" |
| 6.36 | — | — | `color` #band-1 yellow; label "Sender: सच्ची घोषणा" `fade` |
| 9.22 | — | — | #band-2 yellow; label "Post Office: Customs के सामने" `fade`; `foreign-parcel-tagged` `move` from stop-1 to stop-2 |
| 12.62 | — | — | hold |

## s004
Continues: s003
Section label: FOREIGN POST · CUSTOMS
Idea: Customs decides; then the lecture map starts: 12 parts.
Transition in: cut. Framing: wide.
Layout: same stamp + route as s003; at 4.3 s a sub-shot `#map` (12-part grid, 4 cols × 3 rows of small envelope cards 380×190, from x 140, y 190, gaps 40); each card: big part number, short Hindi title.
Sub-shots: `#picture` 0.00, `#map` 2.58.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s003 layout |
| 0.88 | — | — | parcel `move` to stop-3; #band-3 yellow; label "Customs: फ़ैसला"; `pulse` scales |
| 2.58 | — | — | shot #map: heading "12 हिस्से" + 12 card outlines (grey) |
| 3.45 | — | — | `pulse` heading |
| 4.66 | — | — | card 1 `color` red fill; "1 Customs control + Foreign Post Office" white `fade` |
| 8.53 | — | — | hold |

## s005
Continues: s004
Section label: FOREIGN POST · CUSTOMS
Idea: parts 2 and 3 light up on the map.
Transition in: cut. Framing: wide, `{on: card row 1}` zoom 1.0.
Layout: same 12-card grid; filled cards stay red; later cards outline only.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map with card 1 red |
| 1.12 | — | — | card 2 `color` red; "CN 22 · CN 23 · CP72" (Inter 44 white) `fade` |
| 1.94 | — | — | `highlight` "CN 22" |
| 3.94 | — | — | `highlight` "CP72" |
| 5.18 | — | — | card 3 red; "EAD · KYC" + "counter की जाँच" `fade` |
| 9.69 | — | — | hold |

## s006
Continues: s005
Section label: FOREIGN POST · CUSTOMS
Idea: parts 4, 5, 6 light up.
Transition in: cut. Framing: wide.
Layout: same grid; row 2 starts (cards 5–8).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map, cards 1–3 red |
| 0.00 | — | — | card 4 red; "Export documents" + "विदेश जाने वाले parcel" `fade` |
| 3.77 | — | — | card 5 red; "Export duty + drawback" `fade` |
| 7.02 | — | — | card 6 red; "Examination + assessment" `fade` |
| 10.23 | — | — | hold |

## s007
Continues: s006
Section label: FOREIGN POST · CUSTOMS
Idea: parts 7 and 8.
Transition in: cut. Framing: wide.
Layout: same grid.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map, cards 1–6 red; card 7 red; "Duty भुगतान" `fade` |
| 2.70 | — | — | "reassessment · Demurrage" line `fade` on card 7 |
| 4.88 | — | — | card 8 red; "Prohibition" `fade` |
| 7.20 | — | — | "सीमित अपवाद" `fade` under it |
| 8.57 | — | — | hold |

## s008
Continues: s007
Section label: FOREIGN POST · CUSTOMS
Idea: parts 9, 10, 11.
Transition in: cut. Framing: wide.
Layout: same grid, row 3.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map, cards 1–8 red; card 9 red; "Valuables" `fade` |
| 0.84 | — | — | "सोना · currency" `fade` on card 9 |
| 3.64 | — | — | card 10 red; "Antiquities · NDPS" `fade` |
| 7.86 | — | — | card 11 red; "Import सीमाएँ · Trade policy" `fade` |
| 11.53 | — | — | hold |

## s009
Continues: s008
Section label: FOREIGN POST · CUSTOMS
Idea: part 12 completes the map.
Transition in: cut. Framing: wide, push-in to 1.04.
Layout: same grid.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map, cards 1–11 red; card 12 red; "Detention" `fade` |
| 2.00 | — | — | "Confiscation" `fade` |
| 3.30 | — | — | "Sender की ज़िम्मेदारी" `fade` |
| 4.50 | 1.04 | — | hold |

## s010
Continues: no
Section label: PART 1 · CUSTOMS CONTROL
Idea: Part 1 opener, then the three jobs of customs control.
Transition in: fade 0.5. Framing: wide.
Component: chapter-title — "PART 1 · भाग 1", title "Customs control" + Hindi "और Foreign Post Office", stamp value "01" with the scales icon; drop progress dots, use "Part 1 of 12".
Sub-shots: `#title` 0.00, `#jobs` 2.80.
Layout (#jobs): heading "Customs control: 3 काम" at 960,200; three white cards 500×520 at x 140 / 710 / 1280, y 300, each with a red number disc and an icon.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter-title stamp visible, title `fade` |
| 2.80 | — | — | shot #jobs: heading + card 1 (parcel crossing a border line icon) |
| 3.32 | — | — | card 1 text "आ सकता है या जा सकता है? — जाँचना" `fade` |
| 7.58 | — | — | card 2 `pop` (open parcel + `declaration-tag` icon) |
| 9.34 | — | — | "declaration और अंदर का सामान देखना" `fade` |
| 12.32 | — | — | hold |

## s011
Continues: s010
Section label: PART 1 · CUSTOMS CONTROL
Idea: job 3 (does duty apply?), then Regulation 31.
Transition in: cut. Framing: wide.
Sub-shots: `#jobs` 0.00, `#reg31` 4.61.
Layout (#reg31): `notification-sheet` scale 1.1 at 140,170 (band "Regulation 31"); right panel at x 900–1780: `foreign-parcel-tagged` scale 1.0 on a short ground line, an arrow out to the right labelled "Outward".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three-card layout; card 3 `pop` (`icon-customs-scales`) |
| 1.34 | — | — | "duty लगेगी या नहीं — तय करना" `fade` |
| 4.61 | — | — | shot #reg31: sheet, band "Regulation 31" `type` |
| 5.73 | — | — | source "Post Office Regulations 2024" (grey) `fade` |
| 6.73 | — | — | parcel `pop`; "international outward item" `fade` |
| 8.29 | — | — | arrow `draw` |
| 9.25 | — | — | hold |

## s012
Continues: s011
Section label: PART 1 · CUSTOMS CONTROL
Idea: Reg 31 gist: outward item is under customs control, both countries' laws apply; inward item → India's control and law.
Transition in: cut. Framing: wide.
Layout: `foreign-route-strip` scale 1.0 at 160,520 (origin left, destination right); sheet from s011 shrinks off; gist line on top y 220.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route strip visible; gist "सार: हर outward item → customs control में" on sheet card at top |
| 1.90 | — | — | parcel `pop` on post-left |
| 4.70 | — | — | label "origin का कानून" `pop` over land-left |
| 6.22 | — | — | label "destination का कानून" `pop` over land-right |
| 7.64 | — | — | second parcel `pop` on post-right labelled "Inward" |
| 8.82 | — | — | pill "भारत: customs control + कानून" `slide` up under right land |
| 12.62 | — | — | hold |

## s013
Continues: no
Section label: PART 1 · CUSTOMS CONTROL
Idea: customs on export and import; Regulation 32: the Post Office may collect duty and fees.
Transition in: cut. Framing: wide.
Layout: left pair of chips "Export ✓" / "Import ✓" at y 220; `notification-sheet` scale 1.0 at 160,330 (band "Regulation 32"); right: `fee-coin` ×2 at 1250,600 and 1500,600 above a counter line, labels "customs duty", "दूसरी fees".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chips row with "Customs" in the middle visible |
| 1.16 | — | — | "Export" chip green tick `draw` |
| 2.90 | — | — | "Import" chip green tick `draw` |
| 4.67 | — | — | sheet `fade`; band "Regulation 32" `type` |
| 6.27 | — | — | gist "Post Office वसूल सकता है" `fade` |
| 7.25 | — | — | coin "Duty" `pop` |
| 8.59 | — | — | coin "Fees" `pop` |
| 10.93 | — | — | hold |

## s014
Continues: s013
Section label: PART 1 · CUSTOMS CONTROL
Idea: collected from sender or addressee; but Customs fixes the amount; collecting ≠ assessing.
Transition in: cut. Framing: wide.
Layout: coins from s013 stay right; left: two small cards "Sender" / "Addressee" at 300,300 and 300,480; centre-bottom compare row: "Post Office: वसूली" (sand card) vs `icon-customs-scales` card "Customs: रकम तय" at y 700.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s013 layout |
| 0.00 | — | — | "Sender" card `pop` |
| 1.30 | — | — | "Addressee" card `pop`; "जो लागू हो" grey `fade` |
| 4.92 | — | — | scales card "Customs: रकम तय" `slide` up |
| 6.56 | — | — | sand card "Post Office: सिर्फ वसूली" `slide` up |
| 8.80 | — | — | line "postal official ≠ assessing authority" `fade` y 940; `underline` words "≠" |
| 11.85 | — | — | hold |

## s015
Continues: no
Section label: PART 1 · CUSTOMS CONTROL
Idea: the purpose of customs control: collect import/export duty and enforce other restrictions.
Transition in: cut. Framing: wide.
Layout: heading "Customs control का मकसद" at 960,200; two big white cards 780×560 at x 140 and 1000, y 300: left `fee-coin` + "Import / Export duty वसूलना"; right a barrier icon (slate gate) + "बाकी रोक लागू करना".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading visible |
| 1.90 | — | — | left card `pop`; "Import / Export duty" `fade` |
| 3.72 | — | — | "वसूलना" `fade` |
| 4.88 | — | — | right card `pop` with barrier icon `draw` |
| 5.88 | — | — | "international आवाजाही पर बाकी रोक" `fade` |
| 8.92 | — | — | `highlight` "रोक" |
| 10.26 | — | — | hold |

## s016
Continues: no
Section label: PART 1 · CUSTOMS CONTROL
Idea: where control happens: at the point of entry/exit; examination, assessment, documents at designated offices.
Transition in: cut. Framing: wide.
Layout: simple India border icon: a long ink border line across x 200–1720 at y 560 with a gate marker at 960 labelled "आने / जाने की जगह"; below, three chips at y 820 (x 500/960/1420): "जाँच", "assessment", "documents".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | border line + gate visible; parcel at left |
| 1.78 | — | — | parcel `move` to the gate; arrow "भारत में आना" `draw` |
| 3.16 | — | — | second arrow "बाहर जाना" `draw` |
| 5.74 | — | — | chip "जाँच" `pop` |
| 6.50 | — | — | chip "assessment" `pop` |
| 8.02 | — | — | chip "documents दिखाना" `pop` |
| 9.80 | — | — | hold |

## s017
Continues: s016
Section label: PART 1 · CUSTOMS CONTROL
Idea: those happen at Foreign / Sub-Foreign Post Offices; then the three-office table appears (full, all rows).
Transition in: cut. Framing: wide.
Sub-shots: `#border` 0.00, `#table` 5.16.
Layout (#table): `table-card` drawn 1640×640 at 140,240; header (red) columns "Office" (x 160) / "काम" (x 760) / "Customs" (x 1300); 3 rows of 180 px. Rows text 44 px: row 1 "Office of Exchange · विनिमय कार्यालय" | "विदेशी postal offices से डाक का लेन-देन" | "रोक / screen कर सकता है; हमेशा assessment नहीं"; row 2 "Foreign Post Office · विदेश डाकघर" | "Office of Exchange है" | "customs examination + assessment"; row 3 "Sub-Foreign Post Office" | "Office of Exchange नहीं" | "examination, assessment, duty हिसाब".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chips row; chips relabel area: "Foreign Post Office / Sub-Foreign Post Office" pill `pop` at 0.38 |
| 5.16 | — | — | shot #table: table with all three rows `fade` (grey text) |
| 7.58 | — | — | row 1 `color` ink; `highlight` row-1 name |
| 9.20 | — | — | hold |

## s018
Continues: s017
Section label: PART 1 · CUSTOMS CONTROL
Idea: Office of Exchange: exchanges mail abroad, may intercept/screen, not always an assessment office.
Transition in: cut. Framing: wide, `{on: '#row1', zoom: 1.08}`.
Layout: same table.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, row 1 highlighted |
| 0.68 | zoom 1.08 on row 1 | — | `highlight` row-1 "काम" cell |
| 3.94 | — | — | `highlight` "रोक / screen" |
| 7.08 | — | — | `underline` words "हमेशा assessment नहीं" |
| 9.86 | — | — | small slate cross beside "assessment" `draw` |
| 10.88 | — | — | hold |

## s019
Continues: s018
Section label: PART 1 · CUSTOMS CONTROL
Idea: Foreign Post Office is an Office of Exchange and does examination + assessment.
Transition in: cut. Framing: zoom moves from row 1 to row 2.
Layout: same table; row 1 back to grey.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | `{on:'#row2', zoom:1.08}` 0.8 s | — | row 1 `color` grey; row 2 ink; `highlight` "Foreign Post Office" |
| 1.86 | — | — | `highlight` "Office of Exchange है"; green tick `draw` |
| 4.98 | — | — | `highlight` "examination" |
| 6.78 | — | — | `highlight` "assessment" |
| 8.68 | — | — | hold |

## s020
Continues: s019
Section label: PART 1 · CUSTOMS CONTROL
Idea: Sub-Foreign Post Office: not an Office of Exchange, still examination, assessment, duty accounting.
Transition in: cut. Framing: zoom to row 3.
Layout: same table.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | `{on:'#row3', zoom:1.08}` | — | row 2 grey; row 3 ink; `highlight` "Sub-Foreign Post Office" |
| 1.48 | — | — | slate cross beside "Office of Exchange नहीं" `draw` |
| 4.48 | — | — | `highlight` "examination, assessment" |
| 7.38 | — | — | `highlight` "duty हिसाब" |
| 9.82 | — | — | hold |

## s021
Continues: s020
Section label: PART 1 · CUSTOMS CONTROL
Idea: Sub-FPO doesn't close bags abroad nor receive foreign bags; it serves people nearby.
Transition in: cut. Framing: back to wide (1.0) at 0.
Layout: table shrinks to top half (y 160–560, `move`); below, two slate-crossed mail-bag icons at x 500 and 960, y 760; a green-ticked house icon "पास में सुविधा" at x 1420.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table (row 3 lit) `move` up and scale 0.6 |
| 1.62 | — | — | bag icon "विदेश के लिए bags बंद करना" `pop`; slate cross `draw` at 3.40 |
| 4.26 | — | — | bag icon "सीधे आए विदेशी bags" `pop`; slate cross `draw` at 6.92 |
| 7.84 | — | — | house card `pop`; "sender और addressee" `fade` |
| 11.74 | — | — | "पास में सुविधा" `highlight` |
| 13.04 | — | — | hold |

## s022
Continues: s021
Section label: PART 1 · CUSTOMS CONTROL
Idea: people clear or send articles by showing documents; an article from an exchange office may be forwarded to the FPO.
Transition in: cut. Framing: wide.
Layout: same top table; bottom row replaced: left small `invoice-sheet` + parcel "छुड़ाना / भेजना"; right flow: card "Office of Exchange" → arrow → card "Foreign Post Office" at y 780.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table + house card from s021 |
| 0.36 | — | — | documents `pop` beside the house card |
| 3.02 | — | — | "छुड़ाना" pill `pop` |
| 4.56 | — | — | "भेजना" pill `pop` |
| 5.42 | — | — | crossed bags `out`; card "Office of Exchange" `slide` from left |
| 8.48 | — | — | parcel `move` along arrow `draw` |
| 8.98 | — | — | card "Foreign Post Office" `pop` |
| 11.92 | — | — | hold |

## s023
Continues: s022
Section label: PART 1 · CUSTOMS CONTROL
Idea: the FPO covering the destination area does the real examination/assessment; then a trap heading.
Transition in: cut. Framing: wide.
Sub-shots: `#flow` 0.00, `#trap` 8.16.
Layout (#trap): `component exam-trap` banner across top y 180–360.
Component: exam-trap — banner "दो पद · exam trap"; two cards come in s024–s025; drop stamps numbers.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | flow from s022 |
| 1.96 | — | — | label "destination area वाला FPO" `fade` under FPO card |
| 4.38 | — | — | `highlight` FPO card; pill "असली जाँच + assessment" `pop` |
| 8.16 | — | — | shot #trap: red banner with yellow warning triangle `slide` down |
| 9.98 | — | — | "EXAM TRAP · परीक्षा का जाल" `fade` |
| 11.66 | — | — | hold |

## s024
Continues: s023
Section label: PART 1 · CUSTOMS CONTROL
Idea: Postal Appraiser and Principal Postal Appraiser are Customs Department officers, in FPO / Sub-FPO offices.
Transition in: cut. Framing: wide.
Layout: banner stays top; two white cards 760×380 at x 140 and 1020, y 400: term "Postal Appraiser" / "डाक मूल्यांकक" and "Principal Postal Appraiser" / "प्रधान डाक मूल्यांकक", each with `icon-customs-scales` small; footer pill y 900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner; left card `pop`; "Postal Appraiser" `type` |
| 0.54 | — | — | Hindi "डाक मूल्यांकक" `fade` |
| 1.96 | — | — | right card `pop`; term + Hindi `fade` |
| 3.80 | — | — | both cards get green strip "Customs Department के officers" `reveal` |
| 6.36 | — | — | footer pill "office: Foreign Post Office / Sub-Foreign Post Office" `fade` |
| 11.44 | — | — | hold |

## s025
Continues: s024
Section label: PART 1 · CUSTOMS CONTROL
Idea: the trap: "Postal" names the work; "Department of Posts officer" is wrong; DoP presents articles to Customs.
Transition in: cut. Framing: wide.
Layout: cards shrink up (y 300–520); wrong option row at y 640: "Postal Appraiser: Department of Posts" (slate); bottom line y 860.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards; `underline` words "Postal" in both terms |
| 1.72 | — | — | Hindi "नाम = काम का इशारा" `fade` |
| 3.54 | — | — | wrong row `fade` |
| 7.40 | — | — | `strike` wrong row (slate); slate cross `draw` |
| 8.45 | — | — | line "Department of Posts → articles को Customs के सामने रखता है" `fade` |
| 11.29 | — | — | `highlight` "Customs के सामने" |
| 13.21 | — | — | hold |

## s026
Continues: no
Section label: PART 1 · CUSTOMS CONTROL
Idea: DoP follows Customs' legal directions on detention, forwarding, return, dues; duty questions → Customs.
Transition in: cut. Framing: wide.
Layout: left `icon-customs-scales` card "Customs: कानूनी निर्देश" at 140–700; arrow right to a sand card "Department of Posts मानता है" with four chips stacked at x 1000–1780, y 240/400/560/720: "detention", "आगे भेजना", "वापसी", "dues वसूली". Bottom strip y 900: "Duty कितनी? → Customs".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards visible, arrow drawn |
| 0.26 | — | — | chip "detention" `pop` |
| 1.14 | — | — | chip "आगे भेजना" `pop` |
| 2.44 | — | — | chip "वापसी" `pop` |
| 3.82 | — | — | chip "dues वसूली" `pop` |
| 5.20 | — | — | `highlight` "कानूनी निर्देश" |
| 7.98 | — | — | strip "Duty कितनी? → Customs" `slide` up |
| 11.26 | — | — | hold |

## s027
Continues: s026
Section label: PART 1 · CUSTOMS CONTROL
Idea: handling, shortage, damage, bad packing → postal authorities; exam angle: outward and inward both under customs control.
Transition in: cut. Framing: wide.
Sub-shots: `#who` 0.00, `#angle` 6.26.
Layout (#who): bottom strip gets a twin: "handling · कमी · नुकसान · packing → postal authorities" at y 980... placed y 820 and Customs strip y 940. (#angle): `key-fact-stamp` centred "Outward + Inward: customs control".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s026 layout; second strip `slide` up with "handling" |
| 1.24 | — | — | "कमी, नुकसान, खराब packing" `fade` |
| 4.28 | — | — | "→ postal authorities" `fade` |
| 6.26 | — | — | shot #angle: pill "Exam angle" (red) at top |
| 7.46 | — | — | `stamp` key-fact "Outward + Inward" |
| 9.44 | — | — | Hindi "दोनों customs control में" `fade` under stamp |
| 12.30 | — | — | hold |

## s028
Continues: s027
Section label: PART 1 · CUSTOMS CONTROL
Idea: exam angle continues: PO collects but Customs assesses; FPO is an Office of Exchange.
Transition in: cut. Framing: wide.
Layout: stamp moves up small (y 200); three rows at y 420 / 600 / 780, white strips 1600×140.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 `fade` "Post Office: duty वसूल सकता है" |
| 2.32 | — | — | "assessment: Customs" `pop` right side; `highlight` |
| 4.10 | — | — | row 2 "Foreign Post Office" `fade` |
| 5.40 | — | — | "Office of Exchange ✓" green `pop` |
| 7.40 | — | — | row 3 "Sub-Foreign Post Office" `fade` |
| 8.74 | — | — | hold |

## s029
Continues: s028
Section label: PART 1 · CUSTOMS CONTROL
Idea: Sub-FPO not an Office of Exchange; key fact "Postal Appraiser = Customs officer".
Transition in: cut. Framing: wide.
Layout: same rows; a fourth spot y 920 for the stamp line.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 shows "Office of Exchange" with slate cross `draw` at 1.14 |
| 1.88 | — | — | `key-fact-stamp` (scale 0.8) "Postal Appraiser = Customs officer" `stamp` at 960,930 |
| 5.06 | — | — | hold |

## s030
Continues: no
Section label: PART 2 · CN 22, CN 23, CP72
Idea: Part 2 opener; a customs declaration tells Customs what's needed to examine, restrict and fix duty.
Transition in: fade 0.5. Framing: wide.
Layout: left: `cn-label` scale 1.6 at 200,260 tilted −2°; right: three result chips stacked x 1100, y 300 / 500 / 700: "जाँच", "रोक", "duty तय".
Component: chapter-title not used (short scene); kicker "PART 2 · भाग 2" at 960,180.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker + label visible; heading "Customs declaration · सीमा-शुल्क घोषणा" (term 80 / Hindi 44) at top-right 1100,250 |
| 2.76 | — | — | arrow from label to chips `draw` |
| 4.64 | — | — | chip "सामान की जाँच" `pop` |
| 6.12 | — | — | chip "रोक लगे" `pop` |
| 7.48 | — | — | chip "duty तय हो" `pop` |
| 8.64 | — | — | hold |

## s031
Continues: no
Section label: PART 2 · CN 22, CN 23, CP72
Idea: CN 22 and CN 23 are UPU customs forms; the value rule begins: ≤ 300 SDR.
Transition in: cut. Framing: wide.
Photo: customs-declaration-label — cut-out at left 160,240, 560 px wide, tilted 2°, caption "Customs declaration label" (grey). Drawn fallback: `cn-label`.
Layout: right: two `cn-label`s lettered "CN 22", "CN 23" at x 900 and 1360, y 260; rule bar y 760 split: left half "≤ 300 SDR".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo visible; CN 22 label `pop` |
| 1.30 | — | — | CN 23 label `pop` |
| 2.50 | — | — | caption chip "Universal Postal Union के forms" `fade` |
| 6.47 | — | — | rule bar outline `draw` |
| 8.65 | — | — | "Declared value" `fade` |
| 9.77 | — | — | "≤ 300 SDR" `pop` in left half |
| 12.81 | — | — | hold |

## s032
Continues: s031
Section label: PART 2 · CN 22, CN 23, CP72
Idea: ≤300 → CN 22; >300 → CN 23 too; SDR = Special Drawing Rights.
Transition in: cut. Framing: wide.
Layout: same; rule bar halves: left "≤ 300 SDR → CN 22", right "> 300 SDR → CN 23 भी"; term box at y 930.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s031 layout |
| 0.34 | — | — | "→ CN 22" `pop`; CN 22 label `pulse` |
| 1.36 | — | — | right half "> 300 SDR" `pop` |
| 3.86 | — | — | "→ CN 23 भी" `pop`; `highlight` "भी"; CN 23 label `pulse` |
| 6.02 | — | — | term strip "SDR" `fade` |
| 7.16 | — | — | "Special Drawing Rights" `type`; Hindi "postal accounting की international unit" `fade` at 9.26 |
| 12.44 | — | — | hold |

## s033
Continues: s032
Section label: PART 2 · CN 22, CN 23, CP72
Idea: limit is in SDR, not a guessed rupee sum; first example pill: 200 SDR → CN 22.
Transition in: cut. Framing: wide.
Layout: photo and labels `out`; rule bar moves up to y 220; below: a "₹ ?" chip at 960,430 (slate); then three pill slots at y 720, x 380 / 960 / 1540, each 480×160.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule bar `move` up; `highlight` "SDR" |
| 2.56 | — | — | "₹ अंदाज़ा = पक्की सीमा?" chip `fade` |
| 5.28 | — | — | `strike` chip (slate); slate cross `draw` |
| 6.26 | — | — | pill 1 "200 SDR → CN 22" `pop` |
| 7.78 | — | — | `highlight` "CN 22" |
| 9.14 | — | — | hold |

## s034
Continues: s033
Section label: PART 2 · CN 22, CN 23, CP72
Idea: exactly 300 → CN 22 (key fact); 500 → CN 23; then parcels have their own rule.
Transition in: cut. Framing: wide.
Layout: same; stamp under pills.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill 1 |
| 0.42 | — | — | pill 2 "300 SDR → CN 22" `pop`; `underline` words "300" |
| 3.32 | — | — | pill 3 "500 SDR → CN 23" `pop` |
| 4.88 | — | — | `key-fact-stamp` scale 0.7 "Exactly 300 SDR → CN 22" `stamp` at 960,920 |
| 6.93 | — | — | chip "Parcel: अलग नियम" `fade` beside chip at top right |
| 9.23 | — | — | chip source "UPU Convention Regulations" `fade` |
| 11.57 | — | — | hold |

## s035
Continues: no
Section label: PART 2 · CN 22, CN 23, CP72
Idea: every parcel needs a CP72 manifold set or a CN 23, fixed firmly outside.
Transition in: cut. Framing: wide.
Layout: `cod-parcel-face` scale 1.0 at 120,240 (960×600); top-right card `notification-sheet` scale 0.6 at 1260,180 "UPU Convention Regulations, Art. 17-210", gist "सार: हर parcel पर CP72 या CN 23"; Photo: cp72-dispatch-note small cut-out 360 px wide at 1320,600, caption "CP72 manifold set" (drawn fallback: three stacked forms).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel face + reference card visible |
| 1.26 | — | — | CP72 photo `pop`; term "CP72 manifold set" `fade` |
| 4.20 | — | — | `cn-label` "CN 23" `pop` at 1650,700; "या" between |
| 6.78 | — | — | CN 23 label `move` onto parcel's #zone-sender area (outside face) |
| 8.44 | — | — | "parcel के बाहर, मज़बूती से" pill `fade` y 940 |
| 9.92 | — | — | hold |

## s036
Continues: s035
Section label: PART 2 · CN 22, CN 23, CP72
Idea: manifold set = several joined forms; standard number of declarations: 2.
Transition in: cut. Framing: wide, zoom to the CP72 area 1.1.
Layout: drawn fan of three joined forms 520×340 at 1180,260 replacing the photo; count card at 1250,760.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s035 layout; photo `out` and fan of 3 forms `fade` |
| 1.90 | — | — | stitch line joining forms `draw`; "आपस में जुड़े कई forms" `fade` |
| 5.00 | — | — | count card "Declarations" `pop` |
| 7.30 | — | — | "standard: 2" (Inter 96) `pop` |
| 8.60 | — | — | hold |

## s037
Continues: s036
Section label: PART 2 · CN 22, CN 23, CP72
Idea: 1 if both operators agree; then the confusion warning starts.
Transition in: cut. Framing: wide.
Sub-shots: `#count` 0.00, `#trap` 5.25.
Layout (#trap): exam-trap red banner top; two cards: "300 SDR नियम" vs "Parcel नियम".
Component: exam-trap — banner "यहीं confusion"; cards: left "300 SDR rule → CN 22 / CN 23", right "हर parcel → CN 23 या CP72" (yellow border, the trap).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | count card; second line "सहमति से: 1" `fade` |
| 2.22 | — | — | `highlight` "सहमति से" |
| 5.25 | — | — | shot #trap: banner `slide` down |
| 7.89 | — | — | left card "300 SDR rule" `pop` |
| 9.73 | — | — | hold |

## s038
Continues: s037
Section label: PART 2 · CN 22, CN 23, CP72
Idea: the 300 SDR rule doesn't remove the parcel condition; key fact "Every parcel: CN 23 or CP72".
Transition in: cut. Framing: wide.
Layout: same trap shot.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card; arrow to right card `draw` with "नहीं हटाता" |
| 2.28 | — | — | right card `pop` (yellow border) "Parcel: value कम हो तब भी" |
| 4.62 | — | — | sand bar `slide` up |
| 5.72 | — | — | `key-fact-stamp` text inside bar "Every parcel: CN 23 or CP72" `fade` |
| 7.52 | — | — | `highlight` "CP72" |
| 9.45 | — | — | hold |

## s039
Continues: no
Section label: PART 2 · CN 22, CN 23, CP72
Idea: sender fills and signs; each item separately: quantity, weight, value, currency.
Transition in: cut. Framing: wide.
Layout: big `cn-label` scale 2.6 at 160,170 (≈1090×780); right: four column chips stacked x 1340, y 280/440/600/760: "मात्रा", "वज़न", "value", "currency".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form visible; heading "Declaration" on band |
| 1.28 | — | — | "Sender भरता है" pill `pop` |
| 3.26 | — | — | signature squiggle `draw` on sign line |
| 4.38 | — | — | item rows on form `draw`; "हर सामान अलग" `fade` |
| 6.48 | — | — | chip "मात्रा" `pop` |
| 7.30 | — | — | chip "वज़न" `pop` |
| 8.12 | — | — | chip "value" `pop` |
| 9.12 | — | — | chip "currency" `pop` |
| 10.36 | — | — | hold |

## s040
Continues: s039
Section label: PART 2 · CN 22, CN 23, CP72
Idea: gift/sample/returned still needs real contents; "gift" alone tells Customs nothing (sweets or mobile?).
Transition in: cut. Framing: wide.
Layout: chips `out`; right side: wrong entry card "Contents: Gift" (slate) at 1300,300; correct entry "मिठाई 1 kg" / "Mobile phone 1" green at 1300,640.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form; boxes "Gift · Sample · Returned" on the form `highlight` 0.00–2.26 |
| 3.56 | — | — | "असली सामग्री लिखिए" pill `pop` |
| 5.34 | — | — | wrong card "Contents: Gift" `fade` |
| 7.84 | — | — | `strike` (slate) + slate cross |
| 9.44 | — | — | icon sweets box `pop` |
| 10.42 | — | — | icon mobile `pop`; "?" between |
| 11.48 | — | — | hold |

## s041
Continues: s040
Section label: PART 2 · CN 22, CN 23, CP72
Idea: Net weight = goods only; Gross = goods + packing; right field, value and unit.
Transition in: cut. Framing: wide.
Layout: two scale panels 760×560 at x 140 and 1020, y 260: left goods block on scale "Net weight · शुद्ध वज़न"; right goods + box on scale "Gross weight · कुल वज़न"; bottom strip y 900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left panel, goods block; term "Net weight" `fade` |
| 1.18 | — | — | "= सिर्फ सामान" `fade` |
| 3.18 | — | — | right panel `pop`; "Gross weight" |
| 4.40 | — | — | box outline around goods `draw`; "= सामान + packing" `fade` |
| 5.92 | — | — | strip "सही field · सही value · सही unit" `slide` up |
| 8.70 | — | — | `highlight` "सही unit" |
| 9.86 | — | — | hold |

## s042
Continues: no
Section label: PART 2 · CN 22, CN 23, CP72
Idea: attach invoice and any licence / certificate of origin / health certificate firmly and visibly.
Transition in: cut. Framing: wide.
Layout: `cod-parcel-face` at 120,260; Photo: document-envelope-on-parcel — framed paper card 520 px wide at 1240,230, caption "Document envelope on a parcel" (fallback: a drawn transparent envelope on the parcel face). Doc chips under at 1240,700: "Invoice", "Licence", "Certificate of origin", "Health certificate" (2×2).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel face + photo visible |
| 0.00 | — | — | `invoice-sheet` small `pop` on parcel face |
| 1.68 | — | — | chip "Licence" `pop` |
| 2.62 | — | — | chip "Certificate of origin" `pop` |
| 4.50 | — | — | chip "Health certificate" `pop` |
| 5.84 | — | — | clear envelope over the docs on the parcel `draw` |
| 8.36 | — | — | "आसानी से दिखे" pill `fade`; `highlight` |
| 10.42 | — | — | hold |

## s043
Continues: no
Section label: PART 2 · CN 22, CN 23, CP72
Idea: every M-Bag also needs a sender-filled CN 22 or CN 23; new UPU versions of CN 22, CN 23, CP72.
Transition in: cut. Framing: wide.
Photo: mail-bags-heap-cutout — left at 140,260, 700 px wide, caption "Mail bags". Term "M-Bag" (80) at 1100,260.
Sub-shots: `#mbag` 0.00, `#versions` 7.67.
Layout (#versions): three labels side by side x 260 / 860 / 1460, y 360 (`cn-label` CN 22, CN 23, drawn CP72 form) with "NEW" yellow tag.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo + "M-Bag" term visible |
| 2.34 | — | — | "sender का भरा" `fade` |
| 3.78 | — | — | CN 22 `pop` beside bags |
| 5.48 | — | — | "या CN 23" `pop` |
| 7.67 | — | — | shot #versions: CN 22 form `pop` |
| 8.87 | — | — | CN 23 `pop` |
| 10.63 | — | — | CP72 `pop` |
| 12.21 | — | — | "नए UPU versions" yellow tags `fade` |
| 13.87 | — | — | hold |

## s044
Continues: s043
Section label: PART 2 · CN 22, CN 23, CP72
Idea: in force from 1 June 2026; current forms at the counter; 300 SDR limit unchanged.
Transition in: cut. Framing: wide.
Layout: forms row stays at y 300; `round-postmark` at 960,760 scale 1.3; right chip 1500,780.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `draw` postmark; `stamp` "1 JUN 2026" |
| 2.08 | — | — | "लागू" green `fade` |
| 2.96 | — | — | chip "Counter: current forms" `pop` at 380,780 |
| 5.86 | — | — | chip "300 SDR सीमा" `pop` 1500,780 |
| 9.42 | — | — | "वही" `highlight` |
| 10.63 | — | — | hold |

## s045
Continues: no
Section label: PART 2 · CN 22, CN 23, CP72
Idea: exam angle recap of the value and parcel rules.
Transition in: cut. Framing: wide.
Layout: pill "Exam angle" (red) at 960,190; two stamp cards stacked: `key-fact-stamp` scale 0.9 at y 330 "Exactly 300 SDR → CN 22" with sub-line "> 300 → CN 23 भी"; second at y 700 "Every parcel: CN 23 or CP72".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill "Exam angle" visible |
| 1.64 | — | — | stamp 1 `stamp` |
| 5.26 | — | — | sub-line "> 300 SDR → CN 23 भी" `fade` |
| 8.00 | — | — | stamp 2 `stamp` |
| 10.60 | — | — | `highlight` "CP72" |
| 12.92 | — | — | hold |

## s046
Continues: s045
Section label: PART 2 · CN 22, CN 23, CP72
Idea: sender fills and signs; trap: the declaration is not a duty receipt, not an export licence.
Transition in: cut. Framing: wide.
Layout: stamps `out` at 3.0 via one move; myth-fact layout: white card y 200–560, sand card y 620–960.
Component: myth-fact — myth "Declaration = duty की रसीद / export licence" (two struck lines), fact "Declaration: sender भरता + sign करता है"; postmark "सही".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamps; fact card "Sender भरता + sign करता" `slide` up |
| 3.26 | — | — | myth card `pop` "MYTH · भ्रम" |
| 6.10 | — | — | "duty की रसीद" `fade`; `strike` at 7.12 + slate cross |
| 8.14 | — | — | "export licence" `fade`; `strike` at 9.44 |
| 10.28 | — | — | hold |

## s047
Continues: no
Section label: RECAP · PARTS 1–2
Idea: recap envelope for Parts 1–2; first row.
Transition in: wipe from right. Framing: wide.
Component: recap-card — title "Parts 1–2", seal "4"; four rows: "Foreign Post Office · विदेश डाकघर | Office of Exchange ✓", "Sub-Foreign Post Office | Office of Exchange नहीं", "Postal Appraiser · डाक मूल्यांकक | Customs officer", "CN 23 / CP72 | हर parcel; CN 22 ≤ 300 SDR". Envelope 1500×820 centred at 960,580.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap "RECAP · दोहराव" visible, rows empty lines |
| 1.40 | — | — | title "Parts 1–2" `fade` |
| 5.46 | — | — | row 1 term `fade` |
| 6.94 | — | — | row 1 pill "Office of Exchange" `pop`; green tick `draw` at 7.84 |
| 8.92 | — | — | row 2 term `fade` |
| 10.22 | — | — | hold |

## s048
Continues: s047
Section label: RECAP · PARTS 1–2
Idea: rows 2–4 tick in.
Transition in: cut. Framing: wide.
Layout: same envelope.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 pill "Office of Exchange नहीं" `pop`; tick `draw` at 1.06 |
| 1.88 | — | — | row 3 term `fade` |
| 3.30 | — | — | pill "Customs officer" `pop`; tick at 4.52 |
| 5.20 | — | — | row 4 term "CN 23 / CP72" `fade` |
| 8.08 | — | — | pill "हर parcel" `pop` |
| 10.88 | — | — | second pill "CN 22 ≤ 300 SDR" `pop`; tick at 13.10 |
| 14.44 | — | — | hold |
## s049
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: EAD = Electronic Advance Data: the item's data travels ahead of the item. Fade in (0.5 s), new part. Wide.
Layout: term block top (x 960, y 230–380); `foreign-route-strip` below (x 160–1760, y 560–980); `foreign-parcel-tagged` at post-left (scale 0.5); a small blue data card (envelope-with-lines icon, 120×80) at post-left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route strip, parcel on left land, small red kicker "PART 3 · भाग 3" (x 960, y 170); "EAD" pops (Inter 110 bold) |
| 1.86 | — | — | "Electronic Advance Data" reveal from left under it (72 px) |
| 3.70 | — | — | "इलेक्ट्रॉनिक अग्रिम डेटा" fades in under (46 px grey) |
| 7.54 | — | — | data card moves along the route to the right spot (2.0 s, soft); parcel stays put |
| 9.40 | — | — | "पहले" pill (yellow band) pops above the data card |
| 10.32 | — | — | right land tints #fde9a6; label "customs + security शर्तें" fades above it (44 px) |

## s050
Continues: s049
Section label: PART 3 · EAD AND KYC
Idea: the destination may demand this data; data protection and exchange can run by agreements between countries. Cut, same layout.
Layout: as s049; two chips appear over the sea band (y 640) and a handshake-link pill centred (y 860).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s049's end frame holds |
| 0.54 | — | — | "data माँग सकती हैं" pill pops beside the right-land label |
| 2.18 | push 1.05 to centre (2 s) | — | chip "Data protection" (Inter 52) slides up over the sea |
| 3.54 | — | — | chip "technical लेन-देन" slides up beside it |
| 5.00 | — | — | a dashed ink line draws from left land to right land under the chips; pill "देशों के आपसी समझौते" fades on it |

## s051
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: the part's key fact: EAD repeats the customs declaration's data; declaration, electronic entry and documents must tell one shipment. Cut.
Layout: `key-fact-stamp` top (x 960, y 300, scale 0.9); three cards in a row at y 720 (x 420 / 960 / 1500): `declaration-tag`, `system-screen-icon`, `invoice-sheet`, labels beneath (y 920).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "इस part की सबसे ज़रूरी बात" (y 190, red, 52 px) |
| 2.30 | — | — | `key-fact-stamp` stamps: "EAD = declaration data" |
| 7.16 | — | — | declaration-tag pops, label "Declaration" |
| 8.24 | — | — | screen pops, label "Electronic entry" |
| 10.04 | — | — | invoice-sheet pops, label "Supporting documents" |
| 11.48 | — | — | a bracket draws under all three, ending at a pill "एक ही shipment" (y 1000, yellow band) |

## s052
Continues: s051
Section label: PART 3 · EAD AND KYC
Idea: sending EAD doesn't remove the declaration that travels with the item; where EAD applies, 8 entries are required. Cut.
Layout: stamp and three cards from s051 stay; the declaration-tag gets a green tick; then a big "8" badge replaces nothing—it sits right of the stamp area (x 1640, y 300).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s051 frame holds |
| 2.02 | — | — | under the declaration-tag: pill "साथ जाता है" fades |
| 4.00 | — | — | slate line "EAD भेजा → declaration हटा" pops left of stamp's lower edge (y 470), then strike (4.54) + slate cross |
| 5.97 | — | — | stamp and line fade to supporting (dim) |
| 8.57 | — | — | round red badge "8" pops (Inter 140, white) at x 1640 y 300; "entries ज़रूरी" under it (48 px) |

## s053
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: the 7+1 dataset: all 8 entries on screen (7 details + 1 identifier). Holds through s054. Cut.
Layout: title "7+1 dataset" (Inter 80, y 190) with "7+1 डेटासेट" grey beside; `table-card` (x 140–1780, y 260–990) as 2 columns × 4 rows (row 175 px): each row a red number badge, English entry (Inter 46 bold), Hindi under (36 px). Left: 1 Consignor's name / भेजने वाले का नाम; 2 Consignor's address / पता; 3 Consignee's name / पाने वाले का नाम; 4 Consignee's address. Right: 5 Number of packages / पैकेज की संख्या; 6 Total gross weight (with unit); 7 Brief description of goods; 8 Identifier (cream fill, yellow outline).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + empty table card header "8 entries" |
| 1.66 | — | — | "7+1" pulses |
| 3.34 | — | — | all 8 rows fade in, stagger 0.12 |
| 5.92 | — | — | rows 1–7 get a thin bracket label "7 details" (left margin, grey) |
| 7.58 | — | — | row 8 highlight sweep; tag "1 identifier" |

## s054
Continues: s053
Section label: PART 3 · EAD AND KYC
Idea: consignor = sender, consignee = receiver; gross weight with its unit; packages counted, not items inside. Cut, same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds |
| 0.00 | — | — | highlight "Consignor" words in row 1; chip "= sender" pops right of row 1 (inside cell) |
| 1.80 | — | — | highlight "Consignee" in row 3; chip "= पाने वाला" |
| 3.90 | — | — | row 6 highlight sweep |
| 6.54 | — | — | amber chip "kg" pops at row 6's end; underline "with unit" |
| 8.22 | — | — | row 5 highlight; note "पैकेज गिनें, अंदर का सामान नहीं" (40 px amber) under row 5's text |

## s055
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: example: one package with many clothes = 1 package; the clothes still go in the contents declaration. Cut.
Layout: left `foreign-parcel-tagged` (x 560, y 720, scale 1.4) with 5 small flat shirt icons stacked above it; right a white card (x 1040–1780, y 260–900) with two rows.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel on canvas; shirts pop in stagger 0.1 above it (lid open) |
| 2.62 | — | — | card row 1: "Number of packages" + big "1" in red (count from 0) |
| 3.80 | — | — | "1" pulses |
| 4.58 | — | — | row 2: "Contents declaration" + "कपड़ों का ब्योरा" with a declaration-tag icon |
| 7.98 | — | — | green tick draws beside row 2 |

## s056
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: four items exempt from EAD when no customs duty applies; all four on screen. Cut.
Layout: heading "EAD से छूट" (y 200, red 64) with condition chip "जब customs duty नहीं लगती" (y 280, grey band); white card (x 200–1720, y 340–980) with 4 rows (150 px), each a flat ink icon (envelope, postcard, printed sheet, letter with braille dots) + English term (Inter 54) + Hindi beneath (38 px).
Rows: Letters / पत्र; Postcards / पोस्टकार्ड; Printed papers (not books) / मुद्रित कागज़ (किताबें नहीं); Letter-post items with correspondence or items for the blind / पत्राचार या नेत्रहीनों की वस्तुएँ.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "EAD से छूट" |
| 3.00 | — | — | condition chip fades |
| 6.20 | — | — | card + all 4 rows fade in, stagger 0.15 |
| 7.96 | — | — | row 1 highlight |
| 8.78 | — | — | row 2 highlight |
| 10.58 | — | — | row 3 highlight; underline "(not books)" |

## s057
Continues: s056
Section label: PART 3 · EAD AND KYC
Idea: fourth exempt row; books are clearly outside the printed-papers exemption. Cut.
Layout: same card; slate "Books" pill right of row 3 (x 1500, y 640).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card holds |
| 0.62 | — | — | row 4 highlight |
| 5.88 | — | — | slate pill "Books / किताबें" pops beside row 3 |
| 7.92 | — | — | slate cross draws on the pill; small slate note "छूट नहीं" |

## s058
Continues: s057
Section label: PART 3 · EAD AND KYC
Idea: a goods packet that looks like a letter is not exempt; then KYC begins. Sub-shots.
Sub-shots: `#exempt` 0.00 (the s056 card), `#kyc` 4.97.
Layout `#kyc`: term "KYC" (Inter 120, x 960, y 380), "Know Your Customer" (60) and "ग्राहक की पहचान" (46 grey) under; a perforated chip "Merchandise · international डाक" (y 760).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card; slate pill "सामान वाला packet, letter जैसा" pops at row 1's right |
| 3.26 | — | — | slate cross on it |
| 4.97 | cut to #kyc | — | "KYC" pops |
| 5.60 | — | — | English and Hindi lines fade, 0.5 s apart |
| 6.49 | — | — | merchandise chip slides up with a parcel icon |

## s059
Continues: s058
Section label: PART 3 · EAD AND KYC
Idea: sender gives KYC or eKYC; three things, three jobs; KYC identifies the sender. Sub-shots.
Sub-shots: `#kyc` 0.00, `#three` 4.22.
Layout `#three`: three tall white cards (x 180–700, 700–1220, 1240–1760; y 240–960), each: icon (ID card / declaration-tag / licence sheet with seal), term (Inter 58), arrow, Hindi job (44 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#kyc` holds |
| 1.84 | — | — | "eKYC" chip pops beside "KYC" |
| 4.22 | cut to #three | — | heading "तीन चीज़ें, तीन काम" (y 190); three empty cards draw |
| 6.00 | — | — | card 1: ID icon + "KYC" |
| 6.84 | — | — | "→ sender की पहचान" fades |

## s060
Continues: s059
Section label: PART 3 · EAD AND KYC
Idea: declaration identifies the goods; import/export licence authorises a controlled transaction. Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 2 fills: `declaration-tag` icon + "Customs declaration" |
| 1.52 | — | — | "→ सामान की पहचान" fades |
| 3.72 | — | — | card 3: licence icon + "Import / Export licence" |
| 6.08 | — | — | "→ controlled लेन-देन की इजाज़त" fades (two lines, 42 px) |
| 7.36 | — | — | thin yellow outline round card 3's job line |

## s061
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: packing, briefly: strong packing to suit shape, material and journey; other mail must not get caught. Cut.
Layout: `foreign-parcel-tagged` centre-left (x 620, y 800, scale 1.6) with a cutaway corner showing padding lines; three chips stacked right (x 1350, y 360/480/600); stamp at y 820 right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel; heading "Packing" (Inter 72) top-left of content |
| 2.20 | — | — | chip "shape" |
| 3.20 | — | — | chip "सामग्री" |
| 4.48 | — | — | chip "सफ़र" |
| 5.90 | — | — | pill "मज़बूत packing" (red) pops at x 1350, y 760 |
| 7.46 | — | — | small envelope icon beside the parcel with a slate cross; caption "दूसरी डाक न फँसे" |

## s062
Continues: s061
Section label: PART 3 · EAD AND KYC
Idea: why: no danger to staff, no soiled mail, no damaged equipment; then counter acceptance checks. Sub-shots.
Sub-shots: `#pack` 0.00 (s061 layout, chips area replaced by three "न हो" rows: warning-triangle icon, envelope, gear), `#counter` 6.03.
Layout `#counter`: Photo: post-office-counter-scale as a cut-out card (x 360–1260, y 240–915, tilt -1.5°, white border, caption "Post office counter"); right a pill "Acceptance की जाँच" (x 1540, y 560).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#pack`; row "Staff को खतरा न हो" fades |
| 1.58 | — | — | row "दूसरी डाक गंदी न हो" |
| 3.88 | — | — | row "equipment खराब न हो" |
| 6.03 | cut to #counter | — | photo card slides up |
| 7.01 | — | — | pill pops (drawn counter with a scale if no photo) |

## s063
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: acceptance checks, 6 steps, all on screen; voice names the first and last; steps 2 and 4 get extra attention. Holds through s064. Cut.
Layout: title "Acceptance checks · 6 steps" (y 180); `table-card` x 140–1780, y 230–990, 6 rows of 126 px, red number badge left, text Hindi with English terms inline (42 px): 1 Service, destination, admissible contents; 2 Customs declaration + KYC / eKYC; 3 Declaration पूरा, documents साथ; 4 Electronic data = declaration (नाम, पते, सामान, वज़न की unit); 5 Secure packing, compulsory insurance; 6 Authorised counter पर booking + receipt.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + card header |
| 0.30 | — | — | all 6 rows fade in, stagger 0.12 |
| 2.08 | — | — | row 1 highlight |
| 5.52 | — | — | row 6 highlight |
| 7.62 | — | — | yellow outlines draw round rows 2 and 4 |

## s064
Continues: s063
Section label: PART 3 · EAD AND KYC
Idea: step 4 explained: data matches the declaration on names, addresses, contents, weight unit; then step 2 (merchandise). Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | push {on: row 4, zoom 1.12} (1 s) | — | row 4 highlight sweep |
| 3.26 | — | — | "नाम" in row 4 gets a green tick |
| 4.02 | — | — | "पते" tick |
| 4.82 | — | — | "सामान" tick |
| 6.40 | — | — | "unit" tick |
| 7.14 | return to wide (1 s) | — | row 2 highlight sweep starts |

## s065
Continues: s064
Section label: PART 3 · EAD AND KYC
Idea: merchandise: declaration with KYC; missing form or incomplete info → item may be held at the exchange office. Sub-shots.
Sub-shots: `#steps` 0.00, `#held` 3.02.
Layout `#held`: `foreign-parcel-tagged` (x 960, y 660, scale 1.3) with two slate chips left (x 380, y 420/560) and an office box icon right (x 1500, y 660) labelled "Exchange office".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#steps`, row 2 highlighted; underline "KYC" at 1.62 |
| 3.02 | cut to #held | — | parcel; slate chip "Form नहीं" |
| 4.40 | — | — | slate chip "जानकारी अधूरी" |
| 6.62 | — | — | parcel moves to the office icon (by [440, 0]); slate pause badge "रुक सकता है" pops at 7.96 |

## s066
Continues: s065
Section label: PART 3 · EAD AND KYC
Idea: or returned to sender; booking with incomplete papers doesn't shift the sender's responsibility; paper label alone isn't enough where electronic rules apply. Cut.
Layout: `#held` frame; then a bottom band (y 820–980) for the two lines.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#held` holds |
| 0.40 | — | — | curved dashed arrow draws from office back left; label "sender को लौट सकता है" |
| 4.98 | — | — | band line: "ज़िम्मेदारी: sender" (green word); "postal official" beside it struck in slate at 7.14 |
| 8.10 | — | — | chips area fades to supporting |
| 10.72 | — | — | right of band: a paper label icon + slate "सिर्फ paper label" with cross at 11.80 |

## s067
Continues: no
Section label: PART 3 · EAD AND KYC
Idea: exam angle for Part 3, points building one at a time (four in s067–s068). Cut.
Layout: heading pill "Exam angle · परीक्षा की नज़र से" (y 200); four white point cards stacked (x 220–1700, y 290–970, 160 px each), red number badge, line 48 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading pill |
| 1.42 | — | — | card 1 slides up: "Merchandise booking → KYC / eKYC" |
| 3.18 | — | — | highlight "KYC / eKYC" |
| 6.12 | — | — | card 2: "EAD = declaration की जानकारी" |
| 9.46 | — | — | underline "declaration" |

## s068
Continues: s067
Section label: PART 3 · EAD AND KYC
Idea: points 3 and 4: 7+1 dataset = 8 entries, gross weight with unit; books outside the EAD exemption. Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards 1–2 hold, fade to supporting at 0.4 |
| 0.00 | — | — | card 3: "7+1 dataset = 8 entries" |
| 2.82 | — | — | second line in card 3: "gross weight + unit" with amber "kg" chip |
| 5.36 | — | — | card 4: "Books → EAD छूट से बाहर" |
| 8.04 | — | — | slate cross by "Books" |

## s069
Continues: no
Section label: PART 4 · EXPORT DOCUMENTS
Idea: parcel booking: declaration, EAD, KYC conditions, plus CN 23 or CP72 fixed outside the parcel. Fade in (0.5 s), new part.
Layout: kicker "PART 4 · भाग 4" (y 170); left checklist card (x 160–860, y 260–760) three rows with check boxes; right `foreign-parcel-tagged` (x 1340, y 820, scale 1.6); `cn-label` (scale 0.6) lettered "CN 23"; Photo: cp72-dispatch-note small cut-out card (x 1580, y 360, 300 wide, tilt 2°, caption "CP72").
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, parcel, empty checklist card "Parcel booking" |
| 1.48 | — | — | row "Declaration" + green tick |
| 2.68 | — | — | row "EAD" + tick |
| 4.48 | — | — | row "KYC" + tick |
| 8.76 | — | — | `cn-label` "CN 23" slides onto parcel's front face |
| 10.44 | — | — | "या" then CP72 photo card pops (drawn CP72 sheet if no photo) |

## s070
Continues: s069
Section label: PART 4 · EXPORT DOCUMENTS
Idea: fixed firmly outside the parcel; then three papers, three jobs: the invoice gives goods and value. Sub-shots.
Sub-shots: `#booking` 0.00, `#papers` 3.07.
Layout `#papers`: heading "तीन कागज़, तीन काम" (y 190); three tall cards (x 180–700 / 700–1220 / 1240–1760; y 250–960) each: icon, term, arrow, Hindi job.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#booking`; arrow draws to the label, caption "बाहर, मज़बूती से" |
| 3.07 | cut to #papers | — | heading + three empty cards |
| 5.17 | — | — | card 1: `invoice-sheet` icon + "Invoice" |
| 6.11 | — | — | "→ सामान + value" fades |

## s071
Continues: s070
Section label: PART 4 · EXPORT DOCUMENTS
Idea: declaration gives a fixed description; PBE (Postal Bill of Export) in commercial export; none replaces a licence or certificate. Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 2: `cn-label` icon + "Customs declaration" |
| 1.24 | — | — | "→ सामग्री का तय ब्योरा" |
| 5.30 | — | — | card 3: "PBE" (Inter 70) + "Postal Bill of Export" (40) + "डाक निर्यात बिल" (36 grey) |
| 6.94 | — | — | "→ commercial export" fades |
| 9.64 | — | — | slate pill under all cards (y 1000): "licence / certificate की जगह नहीं" |
| 13.74 | — | — | slate cross on the pill's left icon (a licence sheet) |

## s072
Continues: no
Section label: PART 4 · EXPORT DOCUMENTS
Idea: commercial postal export: the exporter holds a valid IEC and files the correct PBE. Cut.
Component: key-term — term "IEC", translation "आयात-निर्यात कोड", meaning card "Commercial postal export: exporter के पास valid IEC"; replace the chain panel with a two-step strip IEC → PBE; drop the exam pill.
Layout: red stamp-edged term card left (x 180–860, y 260–900); white meaning card right (x 920–1760).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards; meaning line "Commercial postal export" |
| 3.91 | — | — | "IEC" stamps in the red card |
| 7.09 | — | — | "Import-Export Code" + Hindi under it fade |
| 8.43 | — | — | strip: "IEC" chip → arrow → "सही PBE file" chip (9.29) |

## s073
Continues: no
Section label: PART 4 · EXPORT DOCUMENTS
Idea: the four PBEs on screen. Holds through s074. Cut.
Layout: title "PBE · चार प्रकार" (y 180); `table-card` x 200–1720, y 240–760: header PBE | Mode · तरीका | For · किसके लिए; rows (120 px, Inter 56): PBE-I | Manual | E-commerce; PBE-II | Manual | Other commercial; PBE-III | Electronic | E-commerce; PBE-IV | Electronic | Other commercial. Hindi under header labels only.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + table header |
| 0.67 | — | — | all 4 rows fade in, stagger 0.15 |
| 2.25 | — | — | outline round rows I–II |
| 4.41 | — | — | "Manual" cells (I, II) highlight |
| 5.41 | — | — | outline moves to rows III–IV |
| 7.37 | — | — | "Electronic" cells (III, IV) highlight |

## s074
Continues: s073
Section label: PART 4 · EXPORT DOCUMENTS
Idea: PBE I and III for e-commerce; II and IV for other commercial exports; electronic PBE filed on the DNK portal. Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds; earlier highlights stay |
| 0.62 | — | — | "E-commerce" cells (I, III) get an amber underline |
| 3.53 | — | — | "Other commercial" cells (II, IV) underline |
| 6.81 | — | — | below table (y 860): `system-screen-icon` (scale 0.5, x 700) pops |
| 8.88 | — | — | pill "e-PBE → DNK portal" slides in from right beside it (x 1150) |

## s075
Continues: no
Section label: PART 4 · EXPORT DOCUMENTS
Idea: e-PBEs are filed with supporting documents; DNK = Dak Ghar Niryat Kendra, which helps exporters. Cut.
Layout: left `system-screen-icon` (x 520, y 600, scale 1.5) with an e-PBE sheet + two document icons on its screen; right term block (x 1300): "DNK" (Inter 120), "Dak Ghar Niryat Kendra" (54), "डाक घर निर्यात केंद्र" (46 grey); three help chips row (y 900).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen with e-PBE sheet |
| 0.96 | — | — | two document icons slide onto the screen beside it |
| 3.17 | — | — | "DNK" pops |
| 4.89 | — | — | full name reveal; Hindi at 5.70 |
| 8.27 | — | — | chip "documents" pops |

## s076
Continues: s075
Section label: PART 4 · EXPORT DOCUMENTS
Idea: DNKs help with packing and restrictions; 1,013 working DNKs; a person sending a personal gift needn't file PBE for that reason alone. Sub-shots.
Sub-shots: `#dnk` 0.00, `#gift` 6.12.
Layout `#gift`: `key-fact-stamp` (x 960, y 420); a flat gift-box icon (x 960, y 800, 220 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chip "packing" pops |
| 0.87 | — | — | chip "restrictions" pops |
| 2.78 | — | — | round red count pill "1,013 DNKs" pops under the term (count 0→1013, en-IN) |
| 6.12 | cut to #gift | — | gift icon draws |
| 7.55 | — | — | stamp: "Gift needs no PBE" |
| 9.38 | — | — | caption "सिर्फ gift होने से PBE नहीं" (44) under it |

## s077
Continues: s076
Section label: PART 4 · EXPORT DOCUMENTS
Idea: but the customs declaration and other postal and legal conditions still apply; then electronic export's 6 steps. Sub-shots.
Sub-shots: `#gift` 0.00, `#esteps` 6.67 (the s078 table, empty rows).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#gift` holds |
| 0.41 | — | — | green-tick chip "Customs declaration ✓" (left, y 960) |
| 2.33 | — | — | chip "postal + कानूनी शर्तें ✓" (right, y 960) |
| 6.67 | cut to #esteps | — | title "Electronic export · 6 steps" + card frame |
| 8.25 | — | — | "6" pulses |

## s078
Continues: s077
Section label: PART 4 · EXPORT DOCUMENTS
Idea: all 6 e-export steps on screen; voice gives steps 1, 2 and 5. Holds through s079's first half.
Layout: `table-card` x 140–1780, y 230–990, 6 rows 126 px, red badge, Hindi with English terms (42 px): 1 Register (business + bank details); 2 e-PBE file, invoice upload; 3 Article पर label, booking facility पर सौंपें; 4 Post इसे FPO तक ले जाता है; 5 Customs query, electronic; 6 Reply → Let Export Order.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all 6 rows fade in, stagger 0.1 |
| 1.14 | — | — | row 1 highlight |
| 3.98 | — | — | row 2 highlight; underline "invoice" at 5.56 |
| 7.78 | — | — | row 5 highlight; small `system-screen-icon` badge pops at row 5's right |

## s079
Continues: s078
Section label: PART 4 · EXPORT DOCUMENTS
Idea: conditions met → Customs gives the Let Export Order; in the manual route, Customs processes the PBE. Sub-shots.
Sub-shots: `#esteps` 0.00, `#manual` 5.42.
Layout `#manual`: heading "Manual PBE" (y 190); a flow of three cards left→right (x 180–660 / 720–1200 / 1260–1740, y 300–860): `invoice-sheet` "PBE → Customs process"; "पावती + tracking number"; "Let Export Order".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds |
| 1.82 | — | — | row 6 highlight; green pill "Let Export Order" pops at its right (2.50) |
| 5.42 | cut to #manual | — | heading; card 1 draws |
| 6.74 | — | — | card 1 text "Customs PBE process करता है" |

## s080
Continues: s079
Section label: PART 4 · EXPORT DOCUMENTS
Idea: postal authorities acknowledge the shipment and record its tracking number; then it's presented for the LEO. Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 1 holds; arrow 1→2 draws |
| 1.12 | — | — | card 2: "Postal authorities: पावती" |
| 4.34 | — | — | tracking strip "tracking no." with barcode lines draws in card 2 |
| 6.38 | — | — | arrow 2→3 draws |
| 7.56 | — | — | card 3: green "Let Export Order" + "के लिए पेश" |

## s081
Continues: s080
Section label: PART 4 · EXPORT DOCUMENTS
Idea: original PBE stays with Customs, duplicate to exporter or broker; then filling the parcel papers. Sub-shots.
Sub-shots: `#copies` 0.00, `#face` 7.10.
Layout `#copies`: two `invoice-sheet`s centre (x 960, y 560) splitting: "Original" → left to a scales icon (`icon-customs-scales`, x 400) "Customs"; "Duplicate" → right to a briefcase icon (x 1520) "Exporter / broker". `#face`: `cod-parcel-face` (x 960, y 600, scale 1.3), zones blank.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two sheets stacked, labelled "PBE" |
| 0.14 | — | — | "Original" sheet moves left (by [-420, 0]); lands at 1.32, scales pops |
| 2.90 | — | — | "Duplicate" sheet moves right; briefcase + label at 3.90 |
| 7.10 | cut to #face | — | parcel face; heading "Parcel के कागज़" |
| 9.48 | — | — | zone-sender and zone-address highlight |

## s082
Continues: s081
Section label: PART 4 · EXPORT DOCUMENTS
Idea: declaration details match those on the parcel; one non-delivery instruction only; in English or a language the destination understands. Cut.
Layout: parcel face shifts left (x 640, scale 1.0); `cn-label` "CN 23" right (x 1450, y 460); chip row y 880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel face + cn-label; dashed "=" link draws between address zone and label rules |
| 1.72 | — | — | green "मेल खाए" pill on the link |
| 2.90 | — | — | under label: "Non-delivery instruction" (Inter 48) |
| 4.36 | — | — | red round badge "सिर्फ 1" pops |
| 6.44 | — | — | chip "English" (y 880) |
| 7.68 | — | — | chip "या destination की भाषा" |

## s083
Continues: no
Section label: PART 4 · EXPORT DOCUMENTS
Idea: for the USA, the instruction also goes on the customs declaration; what a declaration usually holds. Cut.
Layout: left `cn-label` big (x 560, y 600, scale 1.6); right white list card (x 1060–1780, y 260–960) with four rows (Hindi + English term, 46 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cn-label "CN 23"; pill "USA" (red) pops above it |
| 1.58 | — | — | label's bottom rule highlight; note "Non-delivery instruction यहाँ भी" |
| 5.44 | — | — | list card draws, heading "Declaration में" |
| 7.46 | — | — | row 1 "सामग्री का पूरा ब्योरा" |

## s084
Continues: s083
Section label: PART 4 · EXPORT DOCUMENTS
Idea: net weight, value in Indian currency; insurance, VP or COD amounts in Indian currency; one declaration stuck on the parcel where possible. Sub-shots.
Sub-shots: `#decl` 0.00, `#stuck` 9.34 (`cod-parcel-face` x 960, y 620, scale 1.3; `cn-label` above it).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 "Net weight" |
| 1.26 | — | — | row 3 "Value · ₹ Indian currency" |
| 3.58 | — | — | row 4 "Insurance / VP / COD रकम · ₹" |
| 6.46 | — | — | grey note "जहाँ लागू हो" |
| 9.34 | cut to #stuck | — | parcel face; cn-label held above |
| 11.68 | — | — | cn-label falls onto the zone-cod area (`fall`, bounce 0.1); caption "हो सके तो parcel पर" |

## s085
Continues: s084
Section label: PART 4 · EXPORT DOCUMENTS
Idea: other documents firmly attached, or in a transparent adhesive envelope; foreign-exchange declaration conditions too. Cut.
Layout: parcel face stays (shift left to x 700); right Photo: document-envelope-on-parcel as a cut-out card (x 1260–1780, y 260–700, tilt 1.5°, caption "Transparent adhesive envelope"); drawn clear sleeve on zone-sender if no photo.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `invoice-sheet` (scale 0.6) slides onto the parcel's lower-left zone |
| 1.24 | — | — | caption "मज़बूती से जुड़े" |
| 3.88 | — | — | photo card slides in from right |
| 7.91 | — | — | bottom pill (y 900): "Foreign exchange declaration" + "विदेशी मुद्रा घोषणा" |

## s086
Continues: no
Section label: PART 4 · EXPORT DOCUMENTS
Idea: the form is EDF; electronic commercial export runs under the 2022 postal export regulations. Cut.
Layout: term card left (x 180–900, y 280–860): "EDF" (Inter 140, red card, white text), Hindi "निर्यात घोषणा फ़ॉर्म" under; right `notification-sheet` (x 1360, y 600, scale 1.0) with band "Postal export regulations" and gist; `round-postmark` "2022" in its stamp spot.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | empty red term card |
| 1.06 | — | — | "EDF" stamps |
| 2.18 | — | — | sheet draws; band text "Electronic commercial export" |
| 4.66 | — | — | postmark "2022" stamps |
| 5.94 | — | — | sheet's first rule: "postal export regulations के तहत" (Hindi 40) |

## s087
Continues: no
Section label: PART 4 · EXPORT DOCUMENTS
Idea: exam angle for Part 4, points one at a time. Cut.
Layout: heading pill "Exam angle · परीक्षा की नज़र से" (y 200); four point cards stacked (x 220–1700, y 290–970, 160 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading pill |
| 1.02 | — | — | card 1: "PBE I + III → E-commerce" |
| 4.32 | — | — | card 2: "PBE III + IV → Electronic" |
| 7.78 | — | — | card 3 starts: gift icon + "Personal gift →" |

## s088
Continues: s087
Section label: PART 4 · EXPORT DOCUMENTS
Idea: gift alone needs no PBE; only one non-delivery instruction; then the trap: PBE, declaration, licence. Sub-shots.
Sub-shots: `#points` 0.00, `#trap` 6.62.
Layout `#trap`: red banner (x 140–1780, y 200–360) "Exam trap · परीक्षा का जाल"; three white cards below (as s070's row, y 420–960): "PBE", "Customs declaration", "Export licence".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 3 completes: "PBE नहीं" (slate PBE strike at 1.50) |
| 3.76 | — | — | card 4: "Non-delivery instruction: सिर्फ 1" |
| 6.62 | cut to #trap | — | banner slides down |
| 7.58 | — | — | card "PBE" pops |
| 8.64 | — | — | card "Customs declaration" pops |
| 10.44 | — | — | card "Export licence" pops |

## s089
Continues: s088
Section label: PART 4 · EXPORT DOCUMENTS
Idea: the three have different jobs. Cut; short beat.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap cards hold |
| 0.58 | — | — | under each card its job fades in together (44 px): "commercial export filing" · "सामान का ब्योरा" · "इजाज़त" |
| 1.08 | — | — | banner line "तीनों के काम अलग" highlights |

## s090
Continues: no
Section label: RECAP · PARTS 3–4
Idea: recap envelope, five keywords ticking green as said. Wipe from right (0.5 s).
Component: recap-card — five rows instead of three (rows 120 px, English term 48 bold + Hindi 36 under, fact pill right); seal number "5"; title "Parts 3–4".
Rows: 7+1 dataset / सात+एक डेटासेट · pill "8 entries"; Books / किताबें · pill "EAD छूट नहीं"; KYC / eKYC · pill "Merchandise"; PBE-III, PBE-IV / इलेक्ट्रॉनिक · pill "DNK portal"; Personal gift / निजी उपहार · pill "PBE नहीं".
Layout: envelope card x 200–1720, y 170–1000; flap with "RECAP · दोहराव".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title |
| 0.88 | — | — | five rows fade in, stagger 0.12 (supporting colour) |
| 6.18 | — | — | row 1 to ink; green tick draws (8.44) |
| 9.86 | — | — | row 2 to ink; tick at 11.34 |

## s091
Continues: s090
Section label: RECAP · PARTS 3–4
Idea: rows 3 and 4 tick. Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 to ink |
| 2.16 | — | — | row 3 tick |
| 3.78 | — | — | row 4 to ink |
| 8.70 | — | — | "DNK portal" pill highlight; row 4 tick at 10.12 |

## s092
Continues: s091
Section label: RECAP · PARTS 3–4
Idea: row 5 ticks; the full recap holds to the cut. Cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 5 to ink |
| 3.02 | — | — | "PBE नहीं" pill pulse |
| 3.72 | — | — | row 5 tick; everything holds |
## s093
Continues: no
Section label: PART 5 · EXPORT DUTY
Component: chapter-title — PART 5 · भाग 5 kicker, title "Export duty and drawback", Hindi "निर्यात शुल्क और ड्रॉबैक", progress "Part 5 of 12 · भाग 5 / 12"; stamp icon = `foreign-parcel-tagged` (small), value "05". Title card holds only to 3.3 s, then the same screen moves the stamp aside for the rule.
Idea: an export-duty article is stopped at the outward Office of Exchange; Customs tells the sender directly.
Transition in: fade 0.5. Framing: wide.
Layout: title block x 140–1100, y 260–640; red stamp x 1280–1720, y 220–700. From 3.4 s: route row y 760–960: parcel (x 380) → red barrier bar at "Outward Office of Exchange" stop (x 960), envelope arrow to sender icon (x 1560).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title + stamp on screen |
| 1.40 | — | — | "Export duty / निर्यात शुल्क" underline draws |
| 3.90 | — | — | route row reveals left; parcel slides to stop |
| 5.20 | — | — | term "Outward Office of Exchange" + Hindi "बाहरी विनिमय कार्यालय" |
| 6.08 | — | — | red-ink barrier draws, parcel halts (move ends) |
| 7.96 | slow push 1.04 | — | envelope icon slides from scales to sender; "भुगतान की सूचना" |

## s094
Continues: s093
Section label: PART 5 · EXPORT DUTY
Idea: sender pays as Customs says; only after clearance does the article move on; the postal counter cannot waive export duty.
Transition in: cut. Framing: wide.
Layout: the s093 route row stays (y 760–960); title block replaced at 0.0 by two-line card y 200–600: line 1 "Sender → Customs के बताए तरीके से भुगतान", line 2 "Customs clearance → article आगे". From 7.95 a slate strip x 300–1620, y 600–720: "Postal counter: export duty माफ़ ✗".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route row; line 1 types in |
| 3.92 | — | — | line 2 words in; green tick on "Customs clearance" |
| 5.54 | — | — | barrier bar out; parcel moves on to the next stop |
| 7.95 | — | — | "Authority साफ़ रखिए" small grey label fades |
| 9.29 | — | — | slate strip slides up; counter icon |
| 11.49 | — | — | slate strike on "माफ़", slate cross draws |

## s095
Continues: s094
Section label: PART 5 · EXPORT DUTY
Idea: the counter also cannot judge restricted goods OK, nor put its own approval in place of the customs clearance order.
Transition in: cut. Framing: wide.
Layout: two slate "can't" cards side by side, x 140–940 and x 980–1780, y 260–760, each with an icon (padlock box; counter rubber stamp) and Hindi line 44 px. Under both, green pill y 820–920: "Customs clearance order".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card: padlock box icon + "Postal counter" label |
| 1.08 | — | — | "restricted सामान ठीक है — तय नहीं कर सकता" words in |
| 3.56 | — | — | slate cross on left card |
| 4.70 | — | — | right card pops: counter stamp "अपनी मंज़ूरी" |
| 6.42 | — | — | green pill "Customs clearance order" reveals |
| 8.20 | — | — | slate cross on right card; hold |

## s096
Continues: no
Section label: PART 5 · EXPORT DUTY
Idea: the Post Office may collect duty, but not every export duty is paid at an ordinary counter.
Transition in: cut. Framing: wide.
Layout: top card y 180–460 (green left bar): "Post Office को duty वसूलने का अधिकार ✓". Below y 540–900: myth card (slate pill "भ्रम"): "हर export duty → आम postal counter" with slate strike.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top card frame + rupee icon |
| 0.40 | — | — | "Post Office" … "अधिकार" words in |
| 2.82 | — | — | green tick draws |
| 3.58 | — | — | lower card slides up, words in |
| 6.92 | — | — | highlight on "आम postal counter" |
| 8.26 | — | — | slate strike through the line + slate cross; hold |

## s097
Continues: s096
Section label: PART 5 · EXPORT DUTY
Idea: the shipment's authorised method and Customs' instructions rule; then the new term: duty drawback.
Transition in: cut. Framing: wide.
Layout: 0–6.0: green verdict line replaces the slate card (y 540–900): "Authorised तरीका + Customs के निर्देश". 6.1: whole screen swaps to key-term: `key-fact-stamp`-style red card x 260–1660, y 220–520, "Duty Drawback" 96 px white, Hindi "शुल्क वापसी" beneath; white meaning card y 580–940 builds.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top card from s096; lower area: "Authorised तरीका" types |
| 3.02 | — | — | "+ Customs के निर्देश" words in |
| 5.00 | — | — | "यही चलते हैं" green underline |
| 6.36 | — | — | sub-shot #drawback: red term card stamps in |
| 7.00 | — | — | Hindi "शुल्क वापसी" fades |
| 8.96 | — | — | meaning card: "export हुआ सामान" + box icon |
| 10.68 | — | — | "या उसमें लगा सामान" words in |
Sub-shots: #verdict 0, #drawback 6.20.

## s098
Continues: s097
Section label: PART 5 · EXPORT DUTY
Idea: drawback = refund of eligible duty; not the same as paying export duty for clearance; Section 75 gives it.
Transition in: cut. Framing: wide.
Layout: s097's term card stays top; meaning card adds "→ eligible duty की वापसी" (yellow band). 2.7: a slate "≠" line y 760: "clearance के लिए export duty भरना". 8.0: `notification-sheet` slides in right x 1240–1760 (scaled 0.95) heading "Customs Act 1962", big "Section 75"; meaning/≠ lines shift left (x 140–1160).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card + meaning card |
| 1.84 | — | — | "वापसी" highlighted yellow |
| 3.36 | — | — | "≠ clearance के लिए export duty भरना" words in |
| 6.76 | — | — | underline on "अलग" |
| 8.00 | — | — | document card slides from right |
| 8.94 | — | — | "1962" in header band |
| 10.56 | — | — | "Section 75" pops 80 px |

## s099
Continues: s098
Section label: PART 5 · EXPORT DUTY
Idea: Section 75: goods made, processed or worked on in India and exported get drawback on the duty of imported material used in them.
Transition in: cut. Framing: wide.
Layout: Section 75 card stays right (x 1240–1760). Left x 140–1160: a three-step chain y 260–560: "भारत में बना" · "process हुआ" · "काम हुआ" (three tiles, 300×160), arrow down to "export ✈" tile y 620–760; then imported-material chip y 820–940 "imported material की duty".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Section 75 card; "drawback" chip on it |
| 1.78 | — | — | tile 1 "भारत में बना" pops |
| 3.46 | — | — | tile 2 "process हुआ" pops |
| 5.42 | — | — | tile 3 "काम हुआ" pops |
| 7.12 | — | — | arrow draws, "export" tile |
| 9.18 | — | — | chip "imported material की duty" with yellow band |

## s100
Continues: s099
Section label: PART 5 · EXPORT DUTY
Idea: drawback per the rules; qualifying exports by post are included, after the proper officer's export clearance.
Transition in: cut. Framing: wide.
Layout: s099 holds; at 2.5 the chain dims to grey and a cream card x 140–1160, y 300–900 slides over it: `foreign-parcel-tagged` (x 340) + "Post से qualifying exports ✓", then a two-step row: "proper officer → export clearance" then "→ drawback".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chain + Section 75 card; "लागू rules के हिसाब से" grey line under chip |
| 2.50 | — | — | chain fades to supporting colour; cream card slides up |
| 3.62 | — | — | parcel pops; "Post से qualifying exports" words |
| 5.64 | — | — | green tick |
| 6.82 | — | — | "proper officer" pill |
| 8.12 | — | — | arrow → "export clearance के बाद" pill, yellow band; hold |

## s101
Continues: no
Section label: PART 5 · EXPORT DUTY
Idea: an example: nylon guts in badminton and tennis rackets exported by parcel post; the method also covers inland places.
Transition in: cut. Framing: wide.
Layout: left x 140–900: drawn racket pair (ink, strings in yellow) 520 px tall with "nylon guts" callout arrow. Right x 980–1780, y 220–620: example card "उदाहरण": "Badminton / tennis rackets", "nylon guts", "parcel post से export". From 8.2 a lower strip y 700–940: inland pin (left) dashed to a sea port icon: "अंदर की जगहें".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "उदाहरण" card header; racket outlines |
| 1.34 | — | — | racket draws; "Badminton और tennis rackets" types |
| 3.94 | — | — | string colour to yellow; callout "nylon guts" |
| 5.60 | — | — | `foreign-parcel-tagged` (0.6) with "parcel post से export" |
| 9.22 | — | — | lower strip reveals: inland pin |
| 11.14 | — | — | dashed line draws to port |

## s102
Continues: s101
Section label: PART 5 · EXPORT DUTY
Idea: where there is no Office of Exchange, the Customs Collector fixes the method; parcel post drawback paperwork begins.
Transition in: cut. Framing: wide.
Layout: s101 racket and card stay; lower strip gains "Office of Exchange ✗" slate tag on the inland pin, then a red pill "Customs Collector → तरीका तय" at x 980–1780, y 700–820. At 5.8 an `invoice-sheet` (x 1600, y 820, scale 0.6) appears labelled "Parcel post drawback".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | prior layout holds |
| 0.42 | — | — | slate tag "Office of Exchange नहीं" pops on pin |
| 3.68 | — | — | red pill "Customs Collector" reveals |
| 4.70 | — | — | "तरीका तय" words in |
| 5.78 | — | — | invoice sheet slides up, label "Parcel post drawback" |

## s103
Continues: no
Section label: PART 5 · EXPORT DUTY
Idea: Form D is the parcel post drawback form; it doesn't replace PBE or scheme declarations. From 15 Jan 2026 eligible electronic exports…
Transition in: cut. Framing: wide.
Layout: big white form card x 160–760, y 200–900 (`invoice-sheet` scale 1.75) lettered "Form D" in its header. Right x 860–1780, y 260–560: "Form D ≠ PBE / scheme declarations" with slate strike on "की जगह". From 6.9: `round-postmark` x 1320, y 780 reading "15 JAN 2026"; "electronic postal channel" chip beside it.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form card on screen |
| 0.24 | — | — | "Form D" stamps in header |
| 2.26 | — | — | "PBE" and "scheme declarations" chips pop |
| 5.16 | — | — | slate "≠" + "की जगह नहीं लेता" |
| 6.94 | — | — | postmark stamps "15 JAN 2026" |
| 9.24 | — | — | chip "electronic postal channel" reveals |
| 11.70 | — | — | "eligible exports" grey line |

## s104
Continues: s103
Section label: PART 5 · EXPORT DUTY
Idea: three possible benefits: Duty Drawback, RoDTEP, RoSCTL, with conditions; the racket case is only an example.
Transition in: cut. Framing: wide.
Layout: postmark stays small top-right of content (x 1640, y 220). Three perforated red stamp tiles x 160–660, 710–1210, 1260–1760, y 300–620: "Duty Drawback", "RoDTEP", "RoSCTL" (white 64 px). Grey line y 700 "लागू शर्तों के साथ". Bottom note y 820–920: racket icon + "सिर्फ उदाहरण, पूरी list नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "तीन फ़ायदे" heading 60 px; postmark |
| 2.20 | — | — | tile 1 stamps |
| 3.52 | — | — | tile 2 stamps |
| 5.68 | — | — | tile 3 stamps |
| 7.52 | — | — | "लागू शर्तों के साथ" fades |
| 9.44 | — | — | bottom note slides up; underline "पूरी list नहीं" |

## s105
Continues: no
Section label: PART 5 · EXPORT DUTY
Idea: the full forms, on screen (all three rows).
Transition in: cut. Framing: wide.
Layout: `table-card` drawn three rows, x 140–1780, y 200–920; header "Full forms · पूरे नाम". Rows (220 px each): RoDTEP | Remission of Duties and Taxes on Exported Products; RoSCTL | Rebate of State and Central Taxes and Levies; IGST refund | export पर integrated GST की वापसी. Short name column 360 wide, bold 60 px; full form 48 px. All three rows visible from 1.68 ("screen पर") so they can be read; highlight moves.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card with header |
| 0.66 | — | — | "full forms" header text types |
| 1.68 | — | — | all three rows fade in, stagger 0.15 |
| 2.80 | — | — | yellow band row 1 short name |
| 5.36 | — | — | highlight sweeps row 1 full form |

## s106
Continues: s105
Section label: PART 5 · EXPORT DUTY
Idea: RoSCTL full form; IGST refund = refund of integrated GST on exports.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds; row 1 band dims to supporting |
| 0.00 | — | — | yellow band moves to row 2 "RoSCTL" |
| 2.62 | — | — | highlight sweeps row 2 full form |
| 6.36 | — | — | row 2 band dims; band on row 3 "IGST refund" |
| 8.56 | — | — | highlight sweeps "integrated GST की वापसी" |
Layout unchanged from s105; no new elements.

## s107
Continues: no
Section label: PART 5 · EXPORT DUTY
Idea: the IGST refund is automated; then, which date sets the duty rate and tariff value: Customs Act Section 83.
Transition in: cut. Framing: wide.
Layout: 0–3.6: small table remnant replaced by a card y 300–700: `system-screen-icon` x 520 (scale 1.2) with a green tick on screen + "IGST refund → automated". 3.7 sub-shot #s83: `notification-sheet` x 1180–1720, y 180–880, band "Customs Act 1962", big "Section 83", gist "सार (gist): relevant date"; left x 140–1080: "duty की दर" and "tariff value" chips, calendar icon with "?".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen icon + "IGST refund" |
| 2.10 | — | — | green tick draws, "automated" stamps |
| 3.71 | — | — | cut to #s83: calendar icon + "?" |
| 4.11 | — | — | "duty की दर" chip; 5.05 "tariff value" chip |
| 7.71 | — | — | document card slides from right; "Section 83" pops 9.03 |
| 10.29 | — | — | yellow band "relevant date" on gist |
Sub-shots: #igst 0, #s83 3.70.

## s108
Continues: s107
Section label: PART 5 · EXPORT DUTY
Idea: two cases, on screen; post import: the day postal authorities present particulars to the proper officer.
Transition in: cut. Framing: wide.
Layout: the Section 83 card shrinks to a small tab top-right (x 1500–1780, y 160–260). Two side-by-side cards y 300–940: left "Import by post" (red header) x 140–940; right "Export by post" (yellow header) x 980–1780. Both cards and both lines appear at 1.08 so all is readable. Left: "→ जिस दिन ब्योरा proper officer को पेश". Right: "→ जिस दिन सामान postal authorities को सौंपा".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Section 83 tab; "दो cases" heading |
| 1.08 | — | — | both cards slide up with their lines |
| 1.96 | — | — | left card outline yellow |
| 4.44 | — | — | highlight "ब्योरा पेश" |
| 6.16 | — | — | underline "proper officer" |

## s109
Continues: s108
Section label: PART 5 · EXPORT DUTY
Idea: post export: the day the exporter hands goods to the postal authorities; import has a proviso about a vessel's goods list.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards; left outline goes off |
| 0.00 | — | — | right card yellow outline |
| 3.56 | — | — | highlight "सामान … सौंपा" |
| 7.38 | — | — | left card: small "proviso" chip pops under its line (y 760) |
| 9.56 | — | — | ship icon draws in the chip, "Vessel का goods list" |
Layout as s108.

## s110
Continues: s109
Section label: PART 5 · EXPORT DUTY
Idea: if the goods list was filed before the vessel arrives, the arrival-date rule applies; Section 84 empowers the Customs Board.
Transition in: cut. Framing: wide.
Layout: 0–6.0 camera on the left card's proviso chip: "पहुँचने से पहले दिया → arrival की तारीख". 6.09: cut to #s84: `notification-sheet` x 1180–1720, y 180–880, "Customs Act 1962 · Section 84", gist "सार (gist): Board → regulations"; left a red "Customs Board" pill + "power" chip.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | {on: proviso chip, zoom 1.25} | — | chip text "पहुँचने से पहले" |
| 2.98 | — | — | "→ arrival की तारीख" yellow band |
| 5.32 | ease back to wide | — | — |
| 6.09 | wide | — | cut #s84; document card + "Section 84" pops |
| 7.39 | — | — | "Customs Board" pill reveals |
| 8.59 | — | — | "power" chip pops |
Sub-shots: #cases 0, #s84 6.00.

## s111
Continues: s110
Section label: PART 5 · EXPORT DUTY
Idea: power to make regulations on entry, examination, assessment and clearance of goods by post or courier; they fix date and method.
Transition in: cut. Framing: wide.
Layout: Section 84 card right holds. Left x 140–1080: header chips "Post" + "courier" y 220; four step tiles 2×2 y 360–760: "entry", "जाँच", "assessment", "clearance". Bottom y 830–930: "regulations → तारीख + तरीका".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | doc card; "Post" chip; 0.62 "courier" chip |
| 2.88 | — | — | tile "entry" |
| 3.46 | — | — | tile "जाँच" |
| 3.96 | — | — | tile "assessment" |
| 4.92 | — | — | tile "clearance" |
| 5.66 | — | — | "regulations" label |
| 8.22 | — | — | "तारीख + तरीका" with yellow band |

## s112
Continues: no
Section label: PART 5 · EXPORT DUTY
Idea: postal staff don't do tariff classification; exam angle: an export-duty article stops at the outward Office of Exchange.
Transition in: cut. Framing: wide.
Layout: top y 200–420: slate line "Postal staff → tariff classification" with slate strike + cross. 3.8: red "Exam angle · परीक्षा" banner y 470–560; recap of s093 row y 620–900: parcel → barrier at "Outward Office of Exchange".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Postal staff" chip + counter icon |
| 1.20 | — | — | "tariff classification" words in |
| 2.16 | — | — | slate strike, slate cross |
| 3.80 | — | — | exam banner reveals |
| 4.76 | — | — | parcel slides along row |
| 7.02 | — | — | stop label "Outward Office of Exchange" + Hindi |
| 9.06 | — | — | barrier bar draws; parcel stops |

## s113
Continues: s112
Section label: PART 5 · EXPORT DUTY
Idea: Customs tells the sender directly; drawback = refund of duty on imported material in exported goods.
Transition in: cut. Framing: wide.
Layout: row from s112 holds (y 620–900); envelope arrow "Customs → sender सीधे" draws above it. At 3.5 the top slate line is replaced (out, then new) by a green-bordered card y 180–440: "Drawback = imported material की duty की वापसी".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row + barrier |
| 0.48 | — | — | envelope icon slides scales → sender |
| 1.84 | — | — | "सीधे" underline |
| 3.30 | — | — | top slate line out |
| 3.54 | — | — | "Drawback" term card pops |
| 6.12 | — | — | "imported material की duty" words in |
| 8.12 | — | — | yellow band "वापसी" |

## s114
Continues: s113
Section label: PART 5 · EXPORT DUTY
Idea: parcel post drawback → Form D; relevant date: import = day particulars presented; export = day goods handed over.
Transition in: cut. Framing: wide.
Layout: the s113 row stays to 2.0, then the whole screen swaps (sub-shot #sum): left x 140–820 "Form D" form card (invoice-sheet scale 1.5) with "Parcel post drawback" label; right x 900–1780 two stacked cards y 240–560 and 600–920: "Import → ब्योरा पेश होने का दिन", "Export → सामान सौंपने का दिन", with a small `round-postmark` "Sec 83".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Drawback card + row |
| 2.00 | — | — | cut #sum: Form D card on screen |
| 2.12 | — | — | "Form D" stamps |
| 3.02 | — | — | "Relevant date" heading + postmark |
| 4.06 | — | — | import card slides in |
| 6.70 | — | — | export card slides in; hold |
Sub-shots: #row 0, #sum 2.00.

## s115
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: two words, two jobs: Examination = look physically if needed; Assessment = decide treatment and duty from declaration, evidence, checks.
Transition in: fade 0.5. Framing: wide.
Layout: top strip y 160–330: `customs-route-line` scaled 0.9 (x 240–1680) with `foreign-parcel-tagged` (0.4) at stop 3 "Customs", band-3 yellow. Two cards y 400–960: left x 140–940 "Examination" (+ "जाँच" Hindi) with magnifier over open box; right x 980–1780 "Assessment" (+ "शुल्क निर्धारण") with `icon-customs-scales`.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route line, parcel at Customs, band-3 yellow; "दो शब्द, दो काम" heading |
| 2.82 | — | — | Examination card pops; term |
| 4.36 | — | — | "ज़रूरत हो तो सामान physically देखना" words; magnifier draws |
| 7.96 | — | — | Assessment card pops; term |
| 9.22 | — | — | chips "declaration" · 10.54 "सबूत" · 11.84 "जाँच" pop |

## s116
Continues: s115
Section label: PART 6 · ASSESSMENT
Idea: assessment decides customs treatment and duty; international mail doesn't mean every article is opened.
Transition in: cut. Framing: wide.
Layout: as s115. Right card adds "→ customs treatment + duty तय". At 3.2 left card's open-box gets a myth line under it y 880: "हर article खोलना ज़रूरी" with slate strike.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards hold |
| 0.44 | — | — | "customs treatment" chip on right |
| 1.70 | — | — | "duty तय" chip, scales pulse once |
| 3.22 | — | — | myth line words in on left |
| 6.76 | — | — | slate strike on "खोलना ज़रूरी"; slate cross |

## s117
Continues: s116
Section label: PART 6 · ASSESSMENT
Idea: inward examination and assessment happen at Foreign Post Offices and Sub-Foreign Post Offices; Customs may ask for papers.
Transition in: cut. Framing: wide.
Layout: cards from s116 fade to supporting colour at 0; two office stamps over them y 360–700: "Foreign Post Office / विदेश डाकघर" x 200–900, "Sub-Foreign Post Office / उप विदेश डाकघर" x 1020–1720. Bottom y 760–940: `invoice-sheet` + "Customs → कागज़ माँग सकता है".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route line; cards dim; "Inward" arrow chip |
| 2.64 | — | — | FPO term card pops; Hindi 0.5 s later |
| 4.88 | — | — | Sub-FPO term card pops; Hindi follows |
| 7.10 | — | — | lower strip slides up, sheet icon |
| 8.80 | — | — | "कागज़ माँग सकता है" words in |

## s118
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: papers Customs may ask for; even a gift of restricted goods may need permission.
Transition in: cut. Framing: wide.
Layout: five document tiles in a row y 220–560 (300 wide, x 140–1780): Invoice; payment का सबूत; पहचान / पते का सबूत; licence; कोई और ज़रूरी document — each with an ink icon. Lower card y 640–940: gift-box icon + "Gift हो तब भी → restricted सामान → permission" with yellow band on "permission".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Invoice tile (with `invoice-sheet`) |
| 0.80 | — | — | tile 2 pops |
| 2.18 | — | — | tile 3 pops |
| 4.50 | — | — | tile 4 pops |
| 5.48 | — | — | tile 5 pops |
| 7.56 | — | — | lower card slides up, gift icon |
| 9.14 | — | — | "restricted" padlock chip |
| 11.22 | — | — | "permission" highlight |

## s119
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: the personal-import procedure is in CBIC Circular 35, issued 6 August 2026.
Transition in: cut. Framing: wide.
Layout: `notification-sheet` scaled 1.1 x 640–1210, y 180–950, band "CBIC Circular 35/2026-Customs", gist line "सार (gist): personal import का तरीका". `round-postmark` x 1420, y 760 "6 AUG 2026". Left x 140–560: "Personal import" term + Hindi "व्यक्तिगत आयात".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Personal import" term on screen |
| 2.78 | — | — | document card slides up |
| 3.72 | — | — | "Circular 35/2026" in band |
| 5.06 | — | — | gist line reveals |
| 5.78 | — | — | postmark stamps "6 AUG 2026" |

## s120
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: the six SOP steps, all on screen; step 1 arrival-day electronic presentation; step 2 EAD → risk-based assessment before arrival.
Transition in: cut. Framing: wide.
Component: step-list — moulded to six cards in a 2-col × 3-row grid, no closing chip; highlight moves step to step.
Layout: title y 160 "Personal import SOP · 6 steps". Cards 820×230: col x 140 / 960, rows y 220 / 470 / 720. Hindi 40 px, two lines each: 1 पहुँचने के दिन, articles + arrival list electronically proper officer को; 2 EAD हो → पहुँचने से पहले risk-based assessment, नहीं तो पेश होने के बाद; 3 Physical exam सिर्फ RMS, intelligence, नियम या गड़बड़ी पर; RMS-facilitated खोलने पर scan-report में कारण; 4 Document Call Letter registered email पर (नहीं तो manual); queries साफ़, एक साथ; 5 Documents के बाद जल्दी assessment; 30 दिन में जवाब नहीं / अधूरा → उपलब्ध records पर; 6 Clearance electronically (non-EAD manual हो सकता) → clearance + payment → delivery. Footer y 960 grey: "All steps: FPO Import Application".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title |
| 0.66 | — | — | all six cards slide up, stagger 0.12 |
| 2.46 | — | — | step 1 yellow outline |
| 7.30 | — | — | step 2 outline; step 1 back |

## s121
Continues: s120
Section label: PART 6 · ASSESSMENT
Idea: step 3 physical check only in some cases, like RMS selection (RMS = Risk Management System); step 4 Document Call Letter by registered email.
Transition in: cut. Framing: wide.
Layout: grid as s120. A small term pill appears in the gap under the title (y 160, right x 1180–1780): "RMS = Risk Management System".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | outline moves to step 3 |
| 3.34 | — | — | highlight "RMS" in step 3 |
| 5.19 | — | — | RMS pill reveals; Hindi "जोखिम प्रबंधन प्रणाली" under it |
| 8.46 | — | — | outline to step 4 |
| 9.74 | — | — | highlight "Document Call Letter" |
| 11.24 | — | — | underline "registered email" |

## s122
Continues: s121
Section label: PART 6 · ASSESSMENT
Idea: step 5: no reply within 30 days of the letter, or incomplete info → assess on available records.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | {on: step 5, zoom 1.15} slow | — | outline to step 5 |
| 0.94 | — | — | highlight "30 दिन" |
| 3.31 | — | — | highlight "अधूरा" |
| 5.48 | — | — | underline "उपलब्ध records" |
| 7.90 | ease back to wide | — | — |
Layout as s120; the zoom keeps step 5's card fully in frame.

## s123
Continues: s122
Section label: PART 6 · ASSESSMENT
Idea: step 6: delivery needs both clearance and duty payment; commercial/non-personal imports follow the circular's separate existing method.
Transition in: cut. Framing: wide.
Layout: grid holds. At 4.96 a grey chip sits in the title row right x 1180–1780, y 150–200 replacing the RMS pill: "Commercial / non-personal → अलग मौजूदा तरीका".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | outline to step 6 |
| 1.04 | — | — | highlight "clearance" |
| 2.34 | — | — | highlight "payment"; green tick on "delivery" 3.66 |
| 4.80 | — | — | RMS pill out |
| 4.96 | — | — | grey commercial chip fades in |

## s124
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: now the paper method: the assessment memo, made at the Foreign Post Office serving the destination office.
Transition in: cut. Framing: wide.
Layout: left x 140–760: `invoice-sheet` scale 1.7, header lettered "Assessment Memo". Right x 860–1780: term card y 220–480 "Assessment Memo" 88 px + "शुल्क निर्धारण ज्ञापन"; y 560–920 chain: FPO building icon → arrow → destination office icon, "destination office को देखने वाला FPO".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Paper वाला तरीका" heading on screen |
| 1.55 | — | — | memo sheet slides up |
| 3.75 | — | — | term pops; Hindi 4.30 |
| 6.03 | — | — | destination office icon draws |
| 8.51 | — | — | FPO icon + arrow draw; label |

## s125
Continues: s124
Section label: PART 6 · ASSESSMENT
Idea: the memo goes with the article and lists customs duty, postal customs clearance fee and other fees due.
Transition in: cut. Framing: wide.
Layout: right chain dims and goes out at 0.3; `foreign-parcel-tagged` x 1100 y 600 (scale 1) with the memo sheet moving beside it. Memo rows get three lettered lines (48 px): "Customs duty", "Postal customs clearance fee", "बाकी देय fees".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | memo + chain |
| 0.30 | — | — | chain out; parcel pops right |
| 1.00 | — | — | paper-clip line draws memo ↔ parcel; "साथ जाता है" |
| 2.56 | — | — | row 1 "Customs duty" types |
| 3.80 | — | — | row 2 "Postal customs clearance fee" |
| 6.22 | — | — | row 3 "बाकी देय fees" |

## s126
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: when the memo goes with the article: three cases, on screen; inward parcel: always, even with no duty.
Transition in: cut. Framing: wide.
Layout: `table-card` three rows x 140–1780, y 200–900, header "Memo कब साथ जाता है". Rows (220 px): Inward parcel | हमेशा, duty न लगे तब भी; Letter-mail article | तभी, जब duty लगे; Registered article opened | duty लगे या न लगे. All rows in at 3.5 ("screen पर").
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card + header |
| 2.10 | — | — | "तीन cases" chip |
| 3.50 | — | — | three rows fade in, stagger 0.15 |
| 4.64 | — | — | yellow outline row 1 |
| 5.48 | — | — | highlight "हमेशा" |
| 6.90 | — | — | underline "duty न लगे तब भी" |

## s127
Continues: s126
Section label: PART 6 · ASSESSMENT
Idea: letter-mail: only when assessed to duty; registered article opened for examination: duty or not.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | outline moves to row 2 |
| 1.32 | — | — | highlight "तभी, जब duty लगे" |
| 3.98 | — | — | outline to row 3 |
| 7.70 | — | — | highlight "duty लगे या न लगे" |
Layout as s126.

## s128
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: every article with customs treatment gets a new customs serial number at the FPO, prefixed by a letter or letters for that office.
Transition in: cut. Framing: wide.
Layout: `foreign-parcel-tagged` x 520, y 820 base, scale 1.6. Right x 1000–1780 y 240–560: term "Customs serial number" 80 px + "सीमा शुल्क क्रम संख्या". A white label on the parcel tag area shows a pattern "AB  ———" (letters box + blank number box; no invented number). Bottom right y 640–900: "FPO पर नया · हर customs article".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel on screen |
| 1.67 | — | — | "हर customs article" chip |
| 5.51 | — | — | term card pops; Hindi follows |
| 7.13 | — | — | label on parcel draws, blank number box |
| 9.27 | — | — | letters box fills "AB" (yellow) with callout "office का letter" |

## s129
Continues: s128
Section label: PART 6 · ASSESSMENT
Idea: it's a customs reference, not the postal tracking number; one more thing about personal import.
Transition in: cut. Framing: wide.
Layout: as s128; at 2.0 a second label on the parcel side "postal tracking number" with slate "≠". At 7.9 a grey chip "Personal import" fades bottom right y 900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | serial label holds |
| 2.94 | — | — | "customs reference" yellow band on term card |
| 4.34 | — | — | tracking label pops; slate "≠" between them |
| 5.54 | — | — | slate cross by "tracking number" |
| 7.92 | — | — | "Personal import" chip fades |

## s130
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: arrival entry, risk check, document call and clearance all run through the FPO Import Application; not every personal import is opened or on paper memo.
Transition in: cut. Framing: wide.
Layout: centre `system-screen-icon` x 960, y 560, scale 1.9, screen lettered "FPO Import Application". Four chips around it (x 160–600 left, 1320–1760 right; y 280, 560): arrival entry; risk जाँच; document call; clearance. Bottom y 880–960 slate line "हर import खोला ही जाए / सिर्फ paper memo".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen icon; chip "arrival entry" |
| 0.38 | — | — | chip "risk जाँच" |
| 1.66 | — | — | chip "document call" |
| 3.06 | — | — | chip "clearance" |
| 4.06 | — | — | app name types on screen |
| 7.32 | — | — | slate line words in |
| 10.04 | — | — | slate strike on both halves |

## s131
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: "not so"; now documents, detention, confiscation: a document demand is not release; without permission or proof Customs may hold the article.
Transition in: cut. Framing: wide.
Layout: three term tiles top y 200–400 x 140/700/1260 (520 wide): "Documents", "Detention · रोक", "Confiscation · ज़ब्ती". Below y 480–940: `foreign-parcel-tagged` x 560 and a slate line "Documents की माँग ≠ release"; red-ink hold bar to the right of the parcel.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | small grey line "ऐसा नहीं है" top-left of content; tile frames |
| 1.63 | — | — | tile "Documents" |
| 2.67 | — | — | tile "Detention" |
| 3.91 | — | — | tile "Confiscation" |
| 5.09 | — | — | parcel + "Documents की माँग" |
| 6.81 | — | — | "≠ release" slate |
| 10.43 | — | — | hold bar draws beside parcel; "रोक सकता है" |

## s132
Continues: s131
Section label: PART 6 · ASSESSMENT
Idea: Customs may ask the addressee for papers; giving papers gets a decision, not a guaranteed release; Detention = holding the article until the decision.
Transition in: cut. Framing: wide.
Layout: tiles stay; lower area: `invoice-sheet` slides from right to the parcel (addressee → Customs). Line "कागज़ → फ़ैसला (release की guarantee नहीं)". At 7.48 the Detention tile gets a yellow outline and a definition card y 820–940: "फ़ैसले तक article रोककर रखना".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout holds |
| 0.64 | — | — | "addressee" chip; sheet slides in |
| 3.32 | — | — | "कागज़ → फ़ैसला" |
| 5.72 | — | — | "release की guarantee" slate strike |
| 7.48 | — | — | Detention tile outlined |
| 8.80 | — | — | definition card words in |

## s133
Continues: s132
Section label: PART 6 · ASSESSMENT
Idea: Confiscation = competent authority's legal action, goods become the government's; four terms are not interchangeable.
Transition in: cut. Framing: wide.
Layout: definition card swaps to confiscation: "competent authority की कानूनी कार्रवाई → सामान सरकार का". At 7.3 a row of four separate pills y 600–700 replaces the parcel area (parcel out): Document call · Detention · Seizure · Confiscation, with ink "≠" between each.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | outline moves to Confiscation tile |
| 0.98 | — | — | definition swaps (swap) |
| 5.54 | — | — | highlight "सरकार का" |
| 7.10 | — | — | parcel, sheet out |
| 7.32 | — | — | pill 1; 8.50 pill 2; 9.72 pill 3; 10.50 pill 4 |
| 12.00 | — | — | "≠" signs draw between pills |
| 14.00 | — | — | "एक-दूसरे की जगह नहीं" underline |

## s134
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: exam angle: paper method — memo with every inward parcel, even duty-free; memo with an opened registered article…
Transition in: cut. Framing: wide.
Layout: red "Exam angle · परीक्षा" banner y 170–250. Two cards y 320–900: left x 140–940 parcel + memo sheet, "हर inward parcel + memo", chip "duty-free भी"; right x 980–1780 opened envelope + memo, "खोला गया registered article + memo".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner on screen |
| 1.14 | — | — | left card slides up |
| 3.36 | — | — | "+ memo" pops, memo sheet |
| 5.48 | — | — | "duty-free भी" yellow chip |
| 7.32 | — | — | right card slides up; opened envelope draws |
| 9.58 | — | — | "+ memo" pops |

## s135
Continues: s134
Section label: PART 6 · ASSESSMENT
Idea: even with no duty; FPO gives the customs serial number; customs clearance and postal delivery are two separate stages.
Transition in: cut. Framing: wide.
Layout: banner + cards; cards move up and shrink at 1.7 (to y 300–600) to make room for a bottom row y 660–940: "Customs serial number ← FPO" chip left; two-stage strip right: "Customs clearance" | "Postal delivery" separated by a gap marker "2 stages".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card chip "duty न लगे तब भी" |
| 1.78 | — | — | cards move up |
| 2.00 | — | — | serial chip reveals |
| 5.26 | — | — | stage 1 card |
| 6.74 | — | — | stage 2 card |
| 7.96 | — | — | "दो अलग stages" underline |

## s136
Continues: no
Section label: PART 6 · ASSESSMENT
Idea: the trap: detention doesn't automatically become confiscation.
Transition in: cut. Framing: wide.
Layout: `key-fact-stamp` centred x 410–1510, y 360–660: "Detention ≠ confiscation". Above y 200: "Trap · जाल" amber pill. Below y 740–860 Hindi "अपने आप नहीं बनता".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap pill on screen |
| 1.18 | — | — | stamp lands with words |
| 2.34 | — | — | Hindi line words in |
| 3.76 | — | — | underline "नहीं"; hold to cut |

## s137
Continues: no
Section label: RECAP · PARTS 5–6
Component: recap-card — 5 rows over three scenes, seal "5", title "Parts 5 and 6"; rows: Outward Office of Exchange (pill "export duty → रुकता"); Duty Drawback (pill "electronic exports"); RoDTEP · RoSCTL (pill "electronic channel"); Assessment Memo (pill "हर inward parcel"); Detention ≠ Confiscation (pill "फ़ैसले तक / कानूनी"). Each ticks green as said.
Idea: recap of Parts 5 and 6; row 1.
Transition in: wipe from right. Framing: wide.
Layout: envelope card x 200–1720, y 160–980; flap y 160–330; rows 120 px each from y 360. Rows 1–2 visible from 0 (empty ticks), rows 3–5 appear on their lines.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap title |
| 1.00 | — | — | rows 1–5 fade in, stagger 0.1 |
| 8.08 | — | — | highlight row 1 |
| 10.00 | — | — | green tick row 1 |

## s138
Continues: s137
Section label: RECAP · PARTS 5–6
Idea: eligible exports through the electronic postal channel: Duty Drawback, RoDTEP, RoSCTL.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope holds |
| 3.42 | — | — | highlight row 2 |
| 4.20 | — | — | green tick row 2 |
| 4.96 | — | — | highlight row 3 |
| 7.40 | — | — | green tick row 3 |
Layout as s137.

## s139
Continues: s138
Section label: RECAP · PARTS 5–6
Idea: paper method: memo with every inward parcel; detention = holding until decision; confiscation = legal action.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope holds |
| 3.48 | — | — | highlight row 4 |
| 4.40 | — | — | green tick row 4 |
| 5.16 | — | — | highlight row 5 |
| 9.98 | — | — | green tick row 5; hold to cut |
Layout as s137.
## s140
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: Part 7 opens; duty + postal fee are collected from the addressee at delivery; foreign postage only paid for carriage.
Transition in: fade 0.5. Framing: wide.
Component: chapter-title — compact: a title strip only (red "PART 7 · भाग 7" kicker, "Payment, reassessment, demurrage" with Hindi "भुगतान, reassessment और demurrage" under it), stamp icon = rupee; no progress dots.
Layout: title strip y 160–330 full width. Below, `customs-route-line` (scale 1, x 160–1760, y 560–860); stop-4 (Delivery) band yellow. Two `fee-coin`s (scale 0.7) "Duty" and "Postal fee" land on stop-4. Right of stop-1 a small slate note card "विदेश का postage = सिर्फ ढुलाई" at y 920.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title strip and route line already on |
| 1.12 | — | — | pop coin "Duty" above stop-4 |
| 3.22 | — | — | pop coin "Postal fee" |
| 3.88 | — | — | color #band-4 to #fde9a6; Hindi "delivery के समय addressee से" fades under stop-4 |
| 8.54 | — | — | fade note card under stop-1; highlight "सिर्फ ढुलाई" at 9.84 |

## s141
Continues: s140
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: foreign postage does not pay India's import duty; the addressee pays dues before taking the article.
Transition in: cut. Framing: wide → push to stop-4.
Layout: same as s140 (title strip fades to supporting grey). Strike on the stop-1 note's link: slate cross between stop-1 and "import duty" chip (x 520, y 470). At stop-4 a green pill "पहले भुगतान → फिर article" y 920.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s140 layout holds |
| 1.16 | — | — | pop chip "Import duty" at x 520 y 470 |
| 2.02 | — | — | strike chip (slate); pop slate cross |
| 3.52 | {on:'#stop-4', zoom:1.12} slow | — | pulse #band-4 |
| 5.74 | — | — | slide up green pill "पहले भुगतान → फिर article" |

## s142
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the postal customs clearance fee: ₹30 on an article assessed to duty and cleared; two categories coming.
Transition in: cut. Framing: wide.
Layout: term at top centre: "Postal Customs Clearance Fee" (Inter bold 84, y 270) / "डाक सीमा-शुल्क निकासी शुल्क" (48 grey, y 340). Below a `key-fact-stamp` (x 410–1510, y 460–760) "₹30". Under it a grey line "duty लगकर छूटे article पर" y 860.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term English on screen |
| 0.50 | — | — | fade Hindi translation |
| 3.26 | — | — | fade grey line "duty लगकर छूटे article पर" |
| 5.82 | — | — | stamp key-fact-stamp "₹30" |
| 6.50 | — | — | pop two empty category tabs "1" "2" at y 930 (x 760, 1160) |

## s143
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the two categories for the ₹30 fee, all on screen.
Transition in: cut. Framing: wide.
Layout: header pill "Clearance fee ₹30" red, y 180. Two white cards side by side (x 120–930, 990–1800, y 260–860), each with a red number badge and a flat ink icon (envelope / insured box; parcel / mail bag): card 1 "Foreign letter packet" + "या insured box" ; card 2 "Foreign parcel या printed matter bulk bag" + amber chip "500 g से भारी". Grey footer "postal fee" y 940.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | header pill + card 1 frame on |
| 0.42 | — | — | words "Foreign letter packet" (card 1) |
| 1.94 | — | — | words "या insured box"; draw icons |
| 3.70 | — | — | slide card 2 in from right with its title |
| 3.70–5.0 | — | — | pop chip "500 g से भारी" (4.88) |
| 9.98 | — | — | fade footer "ये postal fee है" |

## s144
Continues: s143
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the fee sits on top of duty, is not duty itself, and applies only when duty is levied and the category fits; not just for being presented.
Transition in: cut. Framing: wide.
Layout: cards from s143 shrink up (stay). Below, a bar: "Duty" block (sand, x 300–1100) with a yellow "+ ₹30 fee" block stacked on its right (x 1100–1400), y 700–800. Two green tick lines left y 880 "duty लगी ✓  category सही ✓"; slate line right "सिर्फ Customs के सामने = fee नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s143 cards hold |
| 0.38 | — | — | grow Duty bar (x, left) |
| 0.96 | — | — | grow "+ ₹30 fee" block |
| 1.92 | — | — | underline "fee" block label "duty नहीं" |
| 3.48 | — | — | fade tick "duty लगी" (green) |
| 4.54 | — | — | fade tick "category सही" |
| 7.40 | — | — | fade slate line; strike "हर case में" at 9.76 |

## s145
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: worked sum: ₹400 duty + ₹30 fee, nothing else → ₹430 collected.
Transition in: cut. Framing: wide.
Component: formula-card — drop the left stamp; keep only the white working card, Georgia lines: "Duty = ₹400", "+ Clearance fee = ₹30", "Other charges = 0", rule, "₹430" in a green pill.
Layout: kicker "एक हिसाब" y 190. Working card x 360–1560, y 260–960; lines at y 380 / 500 / 620, rule y 680, pill y 780.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker + empty card |
| 2.64 | — | — | type "Duty = ₹400" |
| 5.72 | — | — | type "+ Clearance fee = ₹30" |
| 7.78 | — | — | type "Other charges = 0" (grey) |
| 9.40 | — | — | draw rule |
| 10.02 | — | — | pop green pill "₹430"; hold |

## s146
Continues: s145
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: what each part of ₹430 is; ₹400 is only for the example, not a tariff rate.
Transition in: cut. Framing: wide → push on pill.
Layout: s145 card holds. Labels to the right of lines: "customs duty" beside ₹400 (x 1180, y 380), "postal clearance fee" beside ₹30 (y 500). A grey note at the card's foot, y 920: "₹400 = सिर्फ उदाहरण, tariff दर नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sum holds (settle beat) |
| 1.04 | — | — | fade label "customs duty"; highlight line 1 |
| 2.82 | — | — | fade label "postal clearance fee"; highlight line 2 |
| 5.22 | — | — | fade grey note |
| 7.34 | {zoom:1.05} slow | — | strike "tariff दर" in note (slate) |

## s147
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: disagree with duty? Ask for reassessment before taking delivery: a written application to the delivery post office.
Transition in: cut. Framing: wide.
Layout: term top-left: "Reassessment" (88 bold, x 140, y 280) / "पुनर्निर्धारण" (48 grey). Right: `notification-sheet` (scale 1, x 1160–1680, y 230–930), band "Application", addressed "To: Delivery Post Office". Bottom-left green pill "delivery लेने से पहले" (x 140–760, y 600).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | grey question "duty से असहमति?" at top-left |
| 1.90 | — | — | question fades to supporting |
| 3.46 | — | — | pop green pill "delivery लेने से पहले" |
| 5.16 | — | — | type "Reassessment"; Hindi fades 0.5 s later |
| 7.40 | — | — | draw sheet; type band "Application" |
| 8.38 | — | — | type "To: Delivery Post Office" |
| 9.26 | — | — | fade "लिखित" chip on sheet |

## s148
Continues: s147
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the application gives clear reasons and asks for the article to go to Customs; the addressee also meets the Postal Appraiser with documents.
Transition in: cut. Framing: wide.
Layout: sheet stays right; its rules fill: line 1 "साफ़ कारण", line 2 "Customs को भेजें". Left area: `invoice-sheet` (scale 0.8, x 260) + arrow to `icon-customs-scales` (x 700, y 760) with term "Postal Appraiser" / "डाक मूल्यांकक" under (y 900).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s147 holds |
| 0.84 | — | — | type "साफ़ कारण" on sheet line 1 |
| 4.02 | — | — | type "article → Customs" on line 2 |
| 6.62 | — | — | draw invoice-sheet (documents) |
| 8.60 | — | — | draw arrow; pop scales; type "Postal Appraiser", Hindi at 9.60 |

## s149
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: postal official forwards request and article; Customs decides; the postal official can't cut duty.
Transition in: cut. Framing: wide.
Layout: three boxes left→right y 420–720: "Postal official" (post-office icon) → arrow → "Customs" (`icon-customs-scales`) → `round-postmark` "फ़ैसला". Below y 860: slate line "Postal official ✕ duty कम नहीं कर सकता".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Postal official box on |
| 1.50 | — | — | pop request sheet + parcel chip in box |
| 3.24 | — | — | draw arrow, label "authorised तरीके से" |
| 6.58 | — | — | pop Customs box with scales |
| 7.12 | — | — | stamp round-postmark "फ़ैसला" |
| 8.92 | — | — | fade slate line; pop slate cross at 10.26 |

## s150
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: after delivery, reassessment usually doesn't happen; but legal refund or appeal isn't ruled out.
Transition in: cut. Framing: wide.
Layout: a short time arrow y 380 across x 200–1720 with a "Delivery" tick at x 960. Left half card (green tint) "Reassessment ✓" ; right half card slate "Reassessment — आम तौर पर नहीं" y 460–700. Below y 820 a sand panel: "कानूनी refund / appeal — रास्ता खुला".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | arrow and Delivery tick on; left card on |
| 1.08 | — | — | slide right card in |
| 3.06 | — | — | underline "आम तौर पर" |
| 7.24 | — | — | fade sand panel ("refund / appeal") |

## s151
Continues: s150
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the refund/appeal path stays possible; a duty receipt comes from Foreign Post Offices and all Head Post Offices.
Transition in: cut. Framing: wide.
Layout: s150 shrinks to top band (y 160–520, scale 0.6). Lower: receipt card (`invoice-sheet` scale 0.9, x 340, y 600) titled "Duty रसीद" + two office pills right: "Foreign Post Office" / "विदेश डाकघर" and "Head Post Office" / "प्रधान डाकघर" (x 900–1700, y 620 and 820).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s150 layout holds |
| 1.06 | — | — | tick green on sand panel |
| 2.38 | — | — | s150 group moves up and shrinks (move); draw receipt sheet, type "Duty रसीद" |
| 4.06 | — | — | pop FPO pill; Hindi at 4.56 |
| 6.16 | — | — | pop HO pill (label "सभी Head Post Offices"); Hindi 0.5 s later |

## s152
Continues: s151
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: apply at or right after delivery, within 10 days, showing the wrapper; from a Sub-Post Office the application goes to the Head Post Office.
Transition in: cut. Framing: wide.
Layout: top band from s151 clears to a three-chip row y 220: "delivery के समय / तुरंत बाद" · "10 दिन के अंदर" (yellow) · "wrapper दिखाकर" (with ink wrapper icon). Below y 520–900: "Sub-Post Office" box → arrow → "Head Post Office" box, each with Hindi under (उप डाकघर / प्रधान डाकघर).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | receipt card from s151 at left (scaled 0.6, top-left) |
| 0.78 | — | — | pop chip 1 |
| 4.82 | — | — | pop chip 2; highlight "10 दिन" |
| 6.06 | — | — | pop chip 3 with wrapper icon |
| 8.50 | — | — | slide SO box from left |
| 10.50 | — | — | draw arrow "application" |
| 10.94 | — | — | pop HO box |

## s153
Continues: s152
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the HO sends the receipt back through the same SO; then Regulation 61 adds a point.
Transition in: cut. Framing: wide.
Layout: s152 boxes hold; a return arrow below (HO → SO, y 900) carrying a small receipt icon. At 5.37 the chip row fades out and a `notification-sheet` (scale 0.5) appears top-right x 1380–1640, y 150–500 with band "Regulation 61" and grey source "Post Office Regulations 2024".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s152 holds |
| 1.32 | — | — | draw return arrow HO → SO |
| 2.82 | — | — | pop receipt icon riding at the SO end; label "उसी SO के ज़रिए" |
| 5.37 | — | — | chip row out; draw notification-sheet; type "Regulation 61" |
| 5.99 | — | — | fade source line |

## s154
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: Regulation 61: articles whose duty is above the amount fixed in administrative instructions are usually delivered at the post-office window.
Transition in: cut. Framing: wide.
Layout: left `notification-sheet` (scale 1.1, x 140–710, y 180–950): band "Regulation 61", grey "Post Office Regulations 2024", gist line "सार (gist): तय रकम से ज़्यादा duty → window पर delivery". Right: flat ink post-office window icon (x 900–1700, y 300–800) with a parcel on its sill, label "Window delivery" / "खिड़की पर वितरण".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sheet with band on |
| 1.98 | — | — | type gist line |
| 3.36 | — | — | highlight "ज़्यादा duty" |
| 6.20 | — | — | draw window icon |
| 7.20 | — | — | place parcel on sill; fade label |

## s155
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: duty can be paid by cash, cheque or another fixed mode; then the undelivered-return case begins.
Transition in: cut. Framing: wide.
Layout: heading "Duty भुगतान" y 220. Three icon cards in a row y 320–700 (x 160–660, 710–1210, 1260–1760): rupee notes ("cash"), cheque ("cheque"), phone screen `system-screen-icon` ("और तय तरीका"). Below y 820: `foreign-parcel-tagged` (scale 0.6) at x 700 with a return arrow pointing left labelled "origin को वापस".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 0.80 | — | — | pop cash card |
| 1.64 | — | — | pop cheque card |
| 2.84 | — | — | pop third card |
| 5.50 | — | — | place parcel; small slate "deliver नहीं" tag at 6.44 |
| 7.68 | — | — | draw return arrow + label |

## s156
Continues: s155
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: on return, the clearance fee is recovered from the sender; return or re-export needs Customs permission; a postal return order doesn't cancel a customs decision.
Transition in: cut. Framing: wide.
Layout: payment cards fade to grey and move up (scale 0.6). Lower: parcel + arrow; above arrow a `fee-coin` "fee" with label "sender से". Right: `icon-customs-scales` with green chip "permission" (x 1400, y 640). Bottom y 960: slate line "Postal return ≠ customs फ़ैसला रद्द".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s155 holds |
| 0.98 | — | — | pop coin "fee" + "sender से" |
| 2.94 | — | — | cards dim (color #6f6a63) |
| 4.94 | — | — | pop scales; pop chip "Customs permission" at 5.76 |
| 6.90 | — | — | fade slate line |
| 11.06 | — | — | underline "रद्द नहीं" |

## s157
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: Demurrage: the charge for taking delivery late; separate from duty and clearance fee.
Transition in: cut. Framing: wide.
Layout: term card centre-top: "Demurrage" (96 bold, y 330) / "विलंब शुल्क" (52 grey, y 410). Meaning y 520 "delivery देर से लेने का charge" with a calendar icon. Bottom row y 700–900: three `fee-coin`s (scale 0.9) "Duty", "Clearance fee", "Demurrage" spaced x 560/960/1360 with slate "≠" between.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Demurrage" on |
| 2.22 | — | — | fade "विलंब शुल्क" |
| 3.36 | — | — | words meaning line; draw calendar icon |
| 6.10 | — | — | pop coin "Duty" |
| 6.94 | — | — | pop coin "Clearance fee" |
| 7.90 | — | — | pop coin "Demurrage" (yellow ring); fade "≠" signs at 8.70 |

## s158
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: ordinary international air parcel: 7 days free, counted from first presentation or the addressee's arrival intimation.
Transition in: cut. Framing: wide.
Layout: heading "International air parcel" / "अंतर्राष्ट्रीय हवाई पार्सल" y 200–280. Day strip y 460–620: 7 green day tiles (x 200–1300, 150 px each) "1…7", then a grey tile "8". Above the tiles a big green "7 दिन free" y 400. Start marker at tile 1: two small labels y 720/790 "पहली बार पेश" · "arrival intimation".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on; empty strip outline |
| 0.50 | — | — | fade Hindi heading |
| 2.62 | — | — | grow green tiles 1–7 (stagger 0.08) |
| 3.50 | — | — | pop "7 दिन free" |
| 4.92 | — | — | draw start arrow at tile 1; fade "पहली बार पेश" |
| 8.86 | — | — | fade "या arrival intimation" |

## s159
Continues: s158
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: charge from day 8; Poste Restante air parcel: 7 days counted from arrival at the delivery office.
Transition in: cut. Framing: wide.
Layout: s158 strip moves up (y 300). Tile 8 turns yellow with "charge" label. Lower y 640–940: second strip, same 7 tiles + 8, labelled "Poste Restante air parcel" / "पोस्ट रेस्टांट हवाई पार्सल", start arrow labelled "delivery office में पहुँचने से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s158 holds |
| 1.08 | — | — | color tile 8 #f2b705; pop "8वें दिन से charge" |
| 2.12 | — | — | strip 1 moves up; fade strip 2 label |
| 4.36 | — | — | grow tiles 1–7 of strip 2 |
| 5.34 | — | — | draw start arrow; fade "पहुँचने के बाद से" |

## s160
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the demurrage table, 3 rows; rows 1 and 2 named.
Transition in: cut. Framing: wide.
Layout: `table-card` drawn short (x 140–1780, y 200–900): header "Article · वस्तु | रोज़ | Maximum | कब से". Row 1 "International air parcel" | ₹1 | ₹24.50 | 8वें दिन से. Row 2 "Poste Restante air parcel" | ₹1 | ₹40 | 8वें दिन से. Row 3 "Inward printed papers, small packet, insured letter या box (500 g से भारी)" | ₹10 | — (blank) | 8वें दिन से. Rows 110 px tall, English 44 px; Hindi 40 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with header and all three rows on |
| 2.52 | — | — | highlight row 1 |
| 3.32 | — | — | pulse "₹1" (row 1) |
| 6.56 | — | — | pulse "₹24.50" |
| 7.58 | — | — | highlight row 2 (row 1 band stays soft) |
| 9.54 | — | — | pulse "₹1" (row 2) |

## s161
Continues: s160
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: row 2 max ₹40; row 3: inward items over 500 g at ₹10 a day.
Transition in: cut. Framing: wide.
Layout: table from s160 holds unchanged; maximum cell of row 3 stays blank ("—").
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, row 2 highlighted |
| 0.44 | — | — | pulse "₹40" |
| 1.56 | — | — | highlight row 3 label |
| 3.06 | — | — | underline "500 g से भारी" |
| 10.48 | — | — | pulse "₹10" |

## s162
Continues: s161
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: all three charge from day 8 (₹10 row counted the same way); air parcel redirected: first addressee's demurrage is recovered from the second.
Transition in: cut. Framing: wide → table moves up.
Layout: table holds; "कब से" column highlighted. At 6.02 the table shrinks to top (scale 0.6, y 160–580); below y 660–960 two house icons "पहला पता" (slate cross, "deliver नहीं") → arrow → "दूसरा पता", with a `fee-coin` "Demurrage" travelling on the arrow.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds |
| 0.92 | — | — | highlight "कब से" column (all three "8वें दिन से") |
| 2.50 | — | — | pulse row 3 "8वें दिन से" |
| 6.02 | — | — | table moves up (move by [0,-260], scale via group) ; pop house 1 |
| 7.30 | — | — | pop house 2; draw arrow |
| 9.96 | — | — | pop slate cross on house 1 |
| 12.82 | — | — | pop coin "Demurrage" on arrow near house 2 |

## s163
Continues: s162
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: from the second addressee; then: time around reassessment counts.
Transition in: cut → s163 content replaces table at 2.01.
Layout: 0–2 s s162 holds. From 2.01: a time bar y 520 (x 200–1720) with a "Reassessment" marker at x 960 (yellow); grey "पहले" segment and grey "बाद" segment both filled sand; label above "delivery PO में रुकने का समय".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s162 layout; label "दूसरे addressee से" under house 2 |
| 2.01 | — | — | table + houses out; draw time bar; pop marker "Reassessment" |
| 4.85 | — | — | grow "पहले" segment (origin right) |
| 6.55 | — | — | grow "बाद" segment |
| 7.19 | — | — | fade label "delivery Post Office में रुकने का समय" |

## s164
Continues: s163
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: that stay counts as warehousing charges; asking reassessment doesn't restart free days; then repacking begins.
Transition in: cut. Framing: wide.
Layout: bar from s163 holds; under both segments a bracket "Warehousing charges" / "भंडारण शुल्क" y 680. Slate line y 820 "नई free अवधि ✕ अपने आप नहीं". At 8.01 bar group shrinks up; repacking card enters below: ink parcel with fresh tape, term "Repacking" / "दोबारा पैकिंग" (y 900).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bar holds |
| 0.00 | — | — | draw bracket; type "Warehousing charges" at 0.10, Hindi at 0.60 |
| 4.36 | — | — | fade slate line; strike "नई free अवधि" at 6.68 |
| 8.65 | — | — | slate line out; pop repacking parcel + term |
| 11.75 | — | — | fade caption "सफ़र में बचाने के लिए" |

## s165
Continues: no
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: repacking charge once per whole journey; repacking only after customs examination is excluded; then exam angle opens with fee ₹30.
Transition in: cut. Framing: wide.
Layout: left half (x 120–940): repacking parcel icon, green pill "पूरे सफ़र में एक बार"; slate chip "customs जाँच के बाद repacking → charge नहीं". Right half (x 980–1800): red banner "EXAM ANGLE" with Hindi "परीक्षा के लिए", first row "Clearance fee ₹30 — duty के ऊपर".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | repacking parcel on left |
| 2.06 | — | — | pop green pill |
| 3.58 | — | — | fade slate chip; underline "बाहर" at 7.02 |
| 8.15 | — | — | slide banner in from right |
| 9.31 | — | — | type row 1 "Clearance fee ₹30" |
| 11.29 | — | — | fade "duty लगने पर" |

## s166
Continues: s165
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: exam list continues: fee on top of duty; reassessment before delivery; receipt from FPO or HO within 10 days with wrapper.
Transition in: cut. Framing: wide.
Layout: left half fades out; the exam card expands to full width (x 140–1780, y 200–960): numbered rows at y 360 / 520 / 680: 1 "Clearance fee ₹30 — duty के ऊपर"; 2 "Reassessment — delivery से पहले"; 3 "Duty रसीद — FPO / Head PO, 10 दिन, wrapper".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 holds; left half out |
| 0.72 | — | — | fade "duty के ऊपर से" on row 1 |
| 1.58 | — | — | words row 2 |
| 4.32 | — | — | words row 3 |
| 9.32 | — | — | highlight "10 दिन" |
| 10.80 | — | — | underline "wrapper" |

## s167
Continues: s166
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: row 4: demurrage from day 8, Poste Restante counted from arrival; the trap: four separate amounts.
Transition in: cut. Framing: wide.
Layout: card holds; row 4 at y 840 "Demurrage — 8वें दिन से; Poste Restante: पहुँचने से". At 5.08 rows fade to grey and move up (by [0,-120]); a small red "TRAP · जाल" tag pops at left, and four `fee-coin`s appear in a row at y 880 (scale 0.6) "Duty", "Clearance fee", "Demurrage", "Repacking".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 hold |
| 0.00 | — | — | words row 4 |
| 2.14 | — | — | highlight "Poste Restante" |
| 5.08 | — | — | rows colour to grey; move up; pop "TRAP · जाल" tag |
| 6.08 | — | — | pop coin "Duty" |
| 6.92 | — | — | pop coin "Clearance fee" |
| 8.18 | — | — | pop coin "Demurrage" |
| 9.64 | — | — | pop coin "Repacking" |

## s168
Continues: s167
Section label: PART 7 · PAYMENT AND DEMURRAGE
Idea: the four are separate amounts.
Transition in: cut. Framing: close on coins.
Layout: s167 holds; slate "≠" between coins; caption "चारों अलग रकम" y 1000.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | {on:'#coins', zoom:1.15} slow | — | coins hold |
| 0.86 | — | — | fade "≠" signs (stagger 0.1) |
| 1.10 | — | — | fade caption "चारों अलग रकम" |

## s169
Continues: no
Section label: RECAP · PART 7
Idea: recap Part 7: four keyword rows tick green as said; this scene says row 1.
Transition in: wipe from right. Framing: wide.
Component: recap-card — 4 rows, seal "4", title "Part 7 · भुगतान". Rows: "Clearance fee / निकासी शुल्क" pill "₹30, duty के ऊपर"; "Reassessment / पुनर्निर्धारण" pill "delivery से पहले"; "Duty receipt / शुल्क रसीद" pill "10 दिन के अंदर"; "Demurrage / विलंब शुल्क" pill "7 दिन free, 8वें दिन से". Envelope x 220–1700, y 170–980; rows 150 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap title and all four rows (grey) |
| 5.52 | — | — | row 1 to ink; highlight pill "₹30" at 6.20 |
| 8.12 | — | — | draw green tick row 1 |

## s170
Continues: s169
Section label: RECAP · PART 7
Idea: rows 2–4 tick as said.
Transition in: cut. Framing: wide.
Layout: envelope from s169 holds.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 to ink |
| 1.30 | — | — | tick row 2 |
| 2.00 | — | — | row 3 to ink |
| 3.16 | — | — | tick row 3 |
| 3.82 | — | — | row 4 to ink |
| 6.24 | — | — | tick row 4; hold |
## s171
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: Customs Act 1962, Section 11 gives the Central Government the power to ban import or export by Gazette notification. Component: rule-card — keep the stamp badge (SECTION · धारा, "11", Customs Act 1962 / सीमा शुल्क अधिनियम 1962); replace the Georgia text with the reference only plus a Hindi "सार (gist)"; drop the chips; postmark omitted.
Transition: fade 0.5 (new part). Framing: wide, still.
Layout: red stamp badge x 120–620, y 200–900; notification-sheet card x 700–1800, y 200–900: band "Section 11 · Customs Act 1962", gist rows y 340–760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | badge + empty card already on; act name types in |
| 2.84 | — | — | "11" stamps in on the badge |
| 3.88 | — | — | gist row 1 words in: "Central Government को power" |
| 6.82 | — | — | row 2: "Official Gazette में notification से" |
| 9.12 | — | — | row 3: "तय सामान का import या export रोकना"; highlight "रोकना" at 11.56 |

## s172
Continues: s171
Section label: PART 8 · PROHIBITIONS
Idea: the ban can be total or conditional; the same power covers import and export.
Transition: cut. Framing: wide.
Layout: s171 layout; under the card, two chips y 790–880 at x 760 and x 1280; below the badge an arrow pair (Import ← / Export →) x 140–600, y 920.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s171 holds |
| 0.40 | — | — | chip "पूरी तरह" pops |
| 1.34 | — | — | chip "शर्तों के साथ" pops |
| 2.58 | — | — | arrow "Import" draws (inward) |
| 6.28 | — | — | arrow "Export" draws (outward); "Section 11" on badge pulses at 7.68 |

## s173
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: prohibited vs restricted, shown as parcels sorted into two trays.
Transition: cut. Framing: wide on set `rules-counter`.
Layout: set rules-counter; two foreign-parcel-tagged (scale 0.7) start resting on counter-left / counter-right; tray labels written on label-prohibited "Prohibited / निषिद्ध" and label-restricted "Restricted / प्रतिबंधित" (English 48 px, Hindi 40 px); tags on tag-* spots.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | counter, trays and two parcels on; labels "Prohibited" 0.00, "Restricted" 0.98 fade |
| 2.38 | — | — | parcel 1 falls onto tray-prohibited (bounce 0.2) |
| 3.90 | — | — | tag-prohibited: "रोक के खिलाफ़ आगे नहीं" (slate cross) |
| 7.12 | — | — | parcel 2 falls onto tray-restricted |
| 8.72 | — | — | tag-restricted: "authorisation + शर्तें" (padlock icon); highlight "authorisation" at 9.40 |
Suspect tray stays quiet, unlabelled.

## s174
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: key fact, then the four aims of customs bans.
Transition: cut. Framing: wide.
Sub-shots: `#stamp` 0, `#aims` 4.74.
Layout: #stamp: key-fact-stamp centred (410–1510, 390–690) "Duty doesn't legalise prohibition", Hindi gist under at y 760 "Duty भरने से रोक नहीं हटती". #aims: title "Customs की रोक: चार मकसद" y 210; four white icon cards 380×520 at x 140/580/1020/1460, y 330–850 (shield, sack with slate cross, heart+cross, temple pillar), Hindi label at y 780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp `stamp`s in |
| 1.24 | — | — | Hindi line fades; underline "नहीं हटती" 1.88 |
| 4.74 | cut | — | #aims: title on |
| 5.18 | — | — | card 1 सुरक्षा pops |
| 6.04 | — | — | card 2 तस्करी रोकना |
| 7.28 | — | — | card 3 सेहत की रक्षा |
| 8.92 | — | — | card 4 राष्ट्रीय धरोहर बचाना; hold to cut |

## s175
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: what the post won't accept: an international item sent against the rules, for fraud or to dodge postage and fees.
Transition: cut. Framing: wide.
Layout: title "Post में क्या स्वीकार नहीं" y 210 (Hindi 60 px red); foreign-parcel-tagged left x 200–620, y 420–760; three reason rows right x 760–1800 at y 380 / 560 / 740 (white cards 1040×140, Hindi 44 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + parcel on |
| 3.20 | — | — | row 1: "नियम न मानने वाला" |
| 4.98 | — | — | row 2: "धोखे के लिए भेजा" |
| 6.36 | — | — | row 3: "postage और fees से बचने के लिए" |

## s176
Continues: s175
Section label: PART 8 · PROHIBITIONS
Idea: such items are refused; the domestic postal bans also apply to international mail.
Transition: cut. Framing: wide.
Layout: s175; round-postmark (slate) over the parcel; below rows, a sand strip y 880–980: "देश के अंदर की postal रोक → international डाक पर भी".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s175 holds |
| 2.24 | — | — | slate postmark "स्वीकार नहीं" stamps on parcel |
| 4.22 | — | — | strip appears; "देश के अंदर की postal रोक" words in |
| 6.52 | — | — | arrow + "international डाक पर भी" reveals; highlight at 8.32 |

## s177
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: the 13 prohibited categories, read in four groups; group 1, danger.
Transition: cut. Framing: wide, held for s177–s180.
Layout: left rail x 100–500: header "मना categories" + count chip "13"; four group tabs 400×150 at y 330/500/670/840 (1 खतरा, 2 गलत संदेश, 3 कानून से मना, 4 डाक का तरीका). Right: white group card x 560–1820, y 200–1000, its rows Hindi 42 px with English terms inline, 2 lines each.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill "तय अपवादों के साथ" centred on card area |
| 2.32 | — | — | pill out; rail header + empty card in |
| 3.12 | — | — | "13" pops |
| 6.34 | — | — | four tabs pop, stagger 0.15 |
| 7.92 | — | — | tab 1 yellow band; card title "1 · खतरे वाली चीज़ें" |
| 8.86 | — | — | row: "Explosive, dangerous, गंदे, हानिकारक पदार्थ; बिना सुरक्षा के धारदार औज़ार"; row: "लोगों को खतरा या डाक, equipment, संपत्ति को नुकसान वाला सामान/packing" |
| 10.28 | — | — | highlight "Explosive, dangerous"; 13.18 highlight "धारदार औज़ार" |

## s178
Continues: s177
Section label: PART 8 · PROHIBITIONS
Idea: group 2, wrong messages (3 rows).
Transition: cut. Framing: wide.
Layout: same; group card rows replaced.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | group-1 rows out (0.3); tab 2 yellow band, tab 1 to grey |
| 0.40 | — | — | title "2 · गलत संदेश" + rows: "Indecent, obscene, seditious, धमकी वाली, बहुत अपमानजनक सामग्री (digital media भी)"; "कानून-व्यवस्था के खिलाफ़; घोषित अपराधियों की तस्वीरें"; "Lottery tickets और ads" |
| 2.34 | — | — | highlight "obscene"; 3.32 "seditious"; 4.34 "धमकी वाली" |
| 6.30 | — | — | highlight "Lottery tickets और ads" |
| 7.80 | — | — | green chip under it: "सरकारी lottery को छूट" |

## s179
Continues: s178
Section label: PART 8 · PROHIBITIONS
Idea: group 3, banned by law (5 rows); group 4 opens.
Transition: cut. Framing: wide.
Sub-shot by card swap at 8.66.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | group-2 rows out; tab 3 yellow |
| 0.30 | — | — | title "3 · कानून से मना सामान"; rows (40 px, single line each): "Narcotics, psychotropic, illicit drugs; नकली और pirated सामान"; "Dangerous-goods, aviation, wildlife, drugs या दूसरे कानून से मना"; "बिना इजाज़त जीवित प्राणी"; "Origin या destination देश में मना सामान"; "UPU, दूसरी संस्था या Central Government से मना" |
| 2.64 | — | — | highlight "Narcotics"; 4.86 "pirated" |
| 6.52 | — | — | highlight "बिना इजाज़त जीवित प्राणी" |
| 8.66 | — | — | rows out; tab 4 yellow; title "4 · डाक के तरीके से जुड़ी बातें" on empty card (rows come with s180) |

## s180
Continues: s179
Section label: PART 8 · PROHIBITIONS
Idea: group 4: address-side marks, others' personal letters, coins and banknotes.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row: "Address side पर stamp जैसे निशान, या पता छिपाने वाले" |
| 3.12 | — | — | row: "दूसरों के बीच current personal पत्र (archived सामग्री छूट)" |
| 5.58 | — | — | row: "Coins, banknotes, कीमती सामान" |
| 7.26 | — | — | highlight "सिर्फ खास insured तरीके से" (written as the row's second line) |
All 13 rows have now been on screen, one group per card.

## s181
Continues: s180
Section label: PART 8 · PROHIBITIONS
Idea: coins only with insurance and legal conditions; then what "dangerous goods" covers.
Transition: cut. Framing: wide.
Sub-shots: `#list` 0 (s180 layout), `#dg` 3.32.
Layout #dg: title "Dangerous goods / खतरनाक सामान" y 220; six icon tiles 480×300 in a 3×2 grid x 180–1740, y 320–960 (flame-burst, gas cylinder, flame drop, skull flask, biohazard dish, dripping beaker).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chip under coins row: "insurance + कानूनी शर्तें" |
| 3.32 | cut | — | #dg title on |
| 5.22 | — | — | tile "explosives" pops |
| 6.42 | — | — | tile "gases" |
| 7.50 | — | — | tile "flammable liquids" |

## s182
Continues: s181
Section label: PART 8 · PROHIBITIONS
Idea: the rest of dangerous goods; batteries and the surface-mode proviso.
Transition: cut. Framing: wide.
Sub-shots: `#dg` 0, `#proviso` 6.64.
Layout #proviso: battery icon x 260–620, y 380–760; right two lanes: plane icon (air) y 360 with slate cross, ship+truck icon "surface mode" y 700 with green tick; label "proviso" pill y 920.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tile "toxic / infectious" |
| 2.36 | — | — | tile "corrosives" |
| 3.66 | — | — | tile "सेहत या सुरक्षा के दूसरे खतरे" |
| 6.64 | cut | — | #proviso: battery draws |
| 7.92 | — | — | air lane + "हवा में मना" with slate cross |
| 10.08 | — | — | surface lane "surface mode" draws, green tick |
| 11.22 | — | — | "proviso" pill pops |

## s183
Continues: s182
Section label: PART 8 · PROHIBITIONS
Idea: the proviso doesn't allow what another law bans; three limited exceptions begin.
Transition: cut. Framing: wide.
Sub-shots: `#proviso` 0, `#exceptions` 5.87.
Layout #exceptions: title "तीन सीमित अपवाद" y 210; three cards 520×700 at x 120/700/1280, y 290–990, each with a number badge; card 1 "Dangerous goods" with two country discs (origin, destination) and ticks.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip under lanes: "दूसरे कानून से मना चीज़ → allowed नहीं" |
| 3.98 | — | — | strike "allowed" (slate) |
| 5.87 | cut | — | #exceptions title; three numbered empty cards |
| 7.77 | — | — | card 1 heading "Dangerous goods" |
| 9.37 | — | — | disc "origin" pops; 10.23 disc "destination" |

## s184
Continues: s183
Section label: PART 8 · PROHIBITIONS
Idea: both countries must agree (mutual or one-sided) and national and international law apply.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s183 holds |
| 0.94 | — | — | green ticks draw on both discs; line "दोनों देश तैयार" |
| 3.54 | — | — | chips "आपस में" (4.04) and "एक तरफ़ से" (5.96) |
| 7.02 | — | — | chip "national + international कानून" pops; hold |

## s185
Continues: s184
Section label: PART 8 · PROHIBITIONS
Idea: exception 2: in uninsured letter post, bees, leeches, silkworms; pest-control organisms.
Transition: cut. Framing: wide.
Layout: card 2 fills: heading "Uninsured letter post", three small ink icons in a row y 450 (bee, leech, silkworm) with English names 44 px, then lines y 640–900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 2 heading types in |
| 1.92 | — | — | bee icon draws "bees"; 2.80 leech "leeches"; 3.90 silkworm "silkworms" |
| 5.92 | — | — | line "Harmful insects को खत्म करने वाले जीव" |
| 9.06 | — | — | chip "सिर्फ insect control के लिए" |

## s186
Continues: s185
Section label: PART 8 · PROHIBITIONS
Idea: only between officially recognised institutions; Drosophilidae flies for biomedical research too.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s185 holds |
| 0.52 | — | — | chip "officially recognised institutions के बीच" under card 2 |
| 3.66 | — | — | line "Biomedical research: Drosophilidae मक्खियाँ" with a fly icon |
| 7.70 | — | — | underline the institutions chip; hold |

## s187
Continues: s186
Section label: PART 8 · PROHIBITIONS
Idea: exception 3: live animals in parcels with permission; all three are conditional.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 3 heading "Parcels: जीवित प्राणी" + small parcel icon |
| 2.50 | — | — | line "postal regulations या संबंधित देशों के कानून की इजाज़त से" |
| 6.80 | — | — | round-postmark "शर्त वाले अपवाद" stamps across the bottom of the three cards |
| 8.90 | — | — | hold |

## s188
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: no office must take every animal or hazard; international-agreement bans are of three types (table).
Transition: cut. Framing: wide.
Sub-shots: `#notall` 0, `#table` 5.84.
Layout #notall: line "हर post office, हर देश, हर जीव ले ले" y 540, 56 px. #table: title "International agreements की रोक: 3 तरह" y 210; table-card drawn 1640×600 at x 140, y 300: header "आधार | उदाहरण", 3 rows 170 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #notall line on |
| 4.36 | — | — | slate strike + "ऐसा नहीं" |
| 5.84 | cut | — | #table title |
| 8.12 | — | — | "3" pulses in the title |
| 9.58 | — | — | table-card header draws |
| 10.56 | — | — | row 1 left: "Nature या category" |

## s189
Continues: s188
Section label: PART 8 · PROHIBITIONS
Idea: rows 1–2 of the table filled.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 right: "ऐसी category में personal पत्र जहाँ वो allowed नहीं" |
| 4.48 | — | — | row 2 left: "Staff, डाक, equipment की सुरक्षा"; yellow band moves to row 2 |
| 8.96 | — | — | row 2 right: "ठीक से न ढका धारदार औज़ार" |

## s190
Continues: s189
Section label: PART 8 · PROHIBITIONS
Idea: row 3 (special social objectives); a country's own law is a separate basis.
Transition: cut. Framing: wide.
Layout: sand note under table y 930–1000.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | band to row 3 |
| 0.94 | — | — | row 3 left: "खास social मकसद" |
| 2.58 | — | — | row 3 right: "narcotics, obscene सामग्री" |
| 5.36 | — | — | sand note: "देश का अपना कानून = रोक का अलग आधार" |

## s191
Continues: s190
Section label: PART 8 · PROHIBITIONS
Idea: the national law is not a fourth type; content bans differ by product (letters).
Transition: cut. Framing: wide.
Sub-shots: `#table` 0, `#products` 4.44.
Layout #products: title "Product के हिसाब से सामग्री की रोक" y 210; three white rows 1640×200 at y 300/530/760, each with an icon tile left (envelope, rolled newspaper `icon-open-wrapper`, parcel) and Hindi line.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | dashed ghost row "4" under table |
| 2.46 | — | — | slate cross on "4"; "चौथी type नहीं" |
| 4.44 | cut | — | #products title |
| 7.60 | — | — | row 1 "Letters: तीसरे व्यक्ति के पत्र नहीं" |

## s192
Continues: s191
Section label: PART 8 · PROHIBITIONS
Idea: registered newspapers and parcels; one-message allowance by some destinations.
Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 "Registered newspapers: ढीली advertisement sheets नहीं" |
| 4.46 | — | — | row 3 "Parcels: आम तौर पर personal पत्र नहीं" |
| 7.58 | — | — | green chip on row 3: "कुछ destinations: sender → addressee एक संदेश की छूट" |

## s193
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: a parcel may carry its own invoice, dispatch note, advice or delivery bill in an unsealed envelope.
Transition: cut. Framing: wide.
Layout: foreign-parcel-tagged (scale 1.5) left x 160–760, y 360–860; four invoice-sheet document chips right in a 2×2 grid x 860–1800, y 300–820, each labelled in English; open-envelope icon + line y 900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel on; title "Parcel के साथ जा सकता है" |
| 1.86 | — | — | "Invoice" chip |
| 2.92 | — | — | "Dispatch note" |
| 4.30 | — | — | "Advice" |
| 5.26 | — | — | "Delivery bill" |
| 7.84 | — | — | line "तय शर्तों पर, बिना बंद envelope में" + green tick |

## s194
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: insured letters may be barred from dutiable goods; printed papers and literature for the blind can't carry writing or letters.
Transition: cut. Framing: wide.
Layout: two white rows 1640×300 at y 220 and 560; icons left (sealed insured envelope; book + braille dots); empty slot y 880 for s195's exception.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 icon + "Insured letters" |
| 1.52 | — | — | line "Destination देश duty वाला सामान मना कर सकता है" |
| 6.39 | — | — | row 2 "Printed papers · Literature for the blind" |
| 9.59 | — | — | line "लिखावट या पत्र नहीं"; slate cross icon |

## s195
Continues: s194
Section label: PART 8 · PROHIBITIONS
Idea: nor stamps, prepayment forms or money-value paper; one exception: a printed-address reply card.
Transition: cut. Framing: wide.
Layout: row 2 gains a second line; green exception box x 140–1780, y 860–1000 with a small service-postcard-style reply card drawn left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 line 2: "Postage stamps, prepayment forms, पैसे जैसी value वाले कागज़ भी नहीं" |
| 6.96 | — | — | green box "छूट एक ही" |
| 8.48 | — | — | "Sender या authorised व्यक्ति के छपे पते वाला card," |

## s196
Continues: s195
Section label: PART 8 · PROHIBITIONS
Idea: envelope or wrapper, prepaid for return; not a licence for money or open letters; no small-packet category from India.
Transition: cut. Framing: wide.
Sub-shots: `#rows` 0, `#smallpacket` 8.38.
Layout #smallpacket: India pin disc left x 260, y 560; small-packet icon centre; slate cross + key line "भारत से: Small packet category उपलब्ध नहीं" y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | box line continues "…envelope या wrapper, वापसी के लिए prepaid" |
| 3.54 | — | — | chip "पैसे / खुले पत्र" with slate strike at 7.86 |
| 8.38 | cut | — | India disc |
| 10.60 | — | — | "Small packet" icon draws |
| 13.76 | — | — | slate cross + line; hold |

## s197
Continues: no
Section label: PART 8 · PROHIBITIONS
Idea: exam angle: two facts to remember.
Transition: cut. Framing: wide.
Layout: red heading card "Exam angle · परीक्षा के लिए" y 200–300; three white point rows 1640×190 at y 340/560/780 (third filled in s198); right of each a yellow fact pill.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 1.24 | — | — | row 1 "Import/export रोकने की power" + pill "Central Government · Section 11" at 3.66 |
| 5.26 | — | — | row 2 "International agreements की रोक" + pill "3 तरह" at 7.44 |

## s198
Continues: s197
Section label: PART 8 · PROHIBITIONS
Idea: insect exceptions need institution and purpose; the trap: paying duty doesn't legalise a prohibited item.
Transition: cut. Framing: wide.
Sub-shots: `#angle` 0, `#trap` 4.42.
Layout #trap: key-fact-stamp centred y 380–680 "Duty doesn't legalise prohibition"; Hindi line y 770 "Duty भरने से prohibited सामान legal नहीं होता".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 "Insect वाले अपवाद" |
| 1.86 | — | — | pill "institution + मकसद की शर्त" |
| 4.42 | cut | — | #trap: "Trap" label pops above stamp spot |
| 5.18 | — | — | stamp `stamp`s in |
| 6.34 | — | — | Hindi line; underline "legal नहीं" at 7.66; hold |
## s199
Continues: no
Section label: PART 9 · VALUABLES
Component: chapter-title (kicker "PART 9 · भाग 9", Hindi title "सोना, currency और कीमती सामान", stamp icon = `jewellery-box`, value "09"; drop the subtitle and progress dots).
Idea: Part 9 opens; uninsured letter post can't carry valuables; the full list comes on screen. Transition: fade 0.5. Framing: wide.
Layout: shot `#title`: title text x140–1000 y300–620, red stamp x1180–1720 y220–760, slate band x140–1000 y700–860 (envelope icon + "Uninsured letter post / बिना बीमा पत्र डाक" + "मना" with slate cross). Shot `#list` (6.88): valuables card x100–1180 y150–1000 (red header "Uninsured letter post में मना"), 5 rows ×150 px, each a small ink icon + Hindi line with English terms inline; right panel x1240–1820 empty sand panel reserved for s200 chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + stamp shown; `draw` jewellery icon |
| 0.94 | — | — | `slide` up slate band |
| 3.70 | — | — | `pop` slate cross "मना" |
| 6.88 | — | — | shot `#list`: card + header |
| 8.70 | — | — | `fade` row 1 "कीमती धातुएँ: सोना, चाँदी, platinum" |
| 10.04 | — | — | `fade` row 2 "कीमती पत्थर: हीरे और precious stones" |

## s200
Continues: s199
Section label: PART 9 · VALUABLES
Idea: the rest of the list; made or raw; the sender must insure the real value. Transition: cut. Framing: wide, holds.
Layout: same card x100–1180; right sand panel x1240–1820 y150–1000: chip "बनी हुई या कच्ची: दोनों" (y260), then green pill "Sender: असली value का insurance" (y620) with a small ink shield icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | `fade` row 3 "Jewellery / आभूषण" (`jewellery-box` icon) |
| 0.92 | — | — | `fade` row 4 "Coins, banknotes, currency notes" |
| 2.84 | — | — | `fade` row 5 "Bearer securities, travellers' cheques" (`security-certificate` icon) |
| 5.96 | — | — | `pop` chip "बनी हुई या कच्ची" |
| 8.46 | — | — | `slide` up green pill "Sender → insurance" |
| 10.28 | — | — | `highlight` "असली value" in pill |
| 12.30 | push 1.03 on card | — | hold |

## s201
Continues: no
Section label: PART 9 · VALUABLES
Idea: insurance covers set postal risks only; it is not a licence and lifts no ban. Transition: cut. Framing: wide.
Layout: left green-outlined card x100–760 y180–960: shield icon, term "Insurance / बीमा", line "तय postal risks से सुरक्षा". Right white card x840–1820 y180–960 headed "ये नहीं हटाता", four slate rows ×170 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card + "Insurance / बीमा" shown |
| 1.08 | — | — | `fade` "तय postal risks से सुरक्षा"; `highlight` "postal risks" |
| 3.42 | — | — | right card; row "Export licence" + `strike` slate, slate cross |
| 5.74 | — | — | row "Customs की रोक" |
| 6.64 | — | — | row "Foreign exchange की रोक" |
| 8.08 | — | — | row "Destination देश की रोक" |
| 9.06 | — | — | `strike` rows 2–4 together (stagger 0.15), slate crosses |

## s202
Continues: no
Section label: PART 9 · VALUABLES
Idea: the question: no insurance available in the destination country? Transition: cut. Framing: wide.
Layout: `foreign-route-strip` scale 1, x160–1760 y520–940; left land label "भारत", right land label "Destination"; question text above, centred y300, 64 px Hindi.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip shown; `words` question "Destination देश में insurance उपलब्ध नहीं, तो?" |
| 1.52 | — | — | `color` right land to #e6e3dc (grey) |
| 2.76 | — | — | `pop` slate shield-with-cross on right land |

## s203
Continues: s202
Section label: PART 9 · VALUABLES
Idea: such an item is insured at real value for the journey inside India only; the foreign leg is not promised. Transition: cut. Framing: wide.
Layout: question text fades to supporting grey; three pills over the left land (x220–760, y360–460): "insured letter", "parcel", "EMS item". Green band along the route's left half; slate dashed note over the right half.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | `color` question to #6f6a63 |
| 0.66 | — | — | `pop` pill "insured letter" |
| 2.04 | — | — | `pop` "parcel" |
| 2.82 | — | — | `pop` "EMS item" |
| 4.26 | — | — | `grow` green band on route x160–960 |
| 6.28 | — | — | `fade` green label "भारत के अंदर: असली value पर insured" |
| 8.64 | push 1.05 on right land | — | `fade` slate label "विदेश वाला हिस्सा" over right half |

## s204
Continues: s203
Section label: PART 9 · VALUABLES
Idea: the foreign-leg promise is not included; then a new case: an inward uninsured item with valuables declared or visible. Transition: cut. Framing: wide.
Sub-shots: `#route` 0.00, `#inward` 1.62.
Layout: `#inward`: `foreign-parcel-tagged` scale 1.4 centred x960 y620 with label "Inward · uninsured item" above (y260, English bold + "विदेश से आया, बिना बीमा" grey beneath); two condition chips left x220 and right x1400, y820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | as s203 | — | `stamp` slate cross + "वादा नहीं" on right half |
| 1.62 | wide | — | shot `#inward`; parcel shown |
| 3.11 | — | — | `type` "Inward · uninsured item" |
| 3.60 | — | — | `fade` Hindi line |
| 5.59 | — | — | `pop` jewellery icon on the tag |
| 6.55 | — | — | `pop` chip "declared" |
| 7.88 | — | — | `pop` chip "साफ़ दिखें" (eye icon) |

## s205
Continues: no
Section label: PART 9 · VALUABLES
Idea: it goes out for delivery with an insurance fee; fee base = higher of declared and assessed value; example begins. Transition: cut. Framing: wide.
Layout: top strip y170–330: small parcel icon → "delivery + insurance fee". Two value boxes y420–800: "Declared value / घोषित मूल्य" x140–860, "Assessed value / Customs का मूल्य" x1060–1780; "जो भी ज़्यादा" pill between them below, y860.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top strip parcel + arrow drawn |
| 1.57 | — | — | `type` "insurance fee" |
| 3.94 | — | — | `fade` label "Fee का आधार" y370 |
| 4.40 | — | — | `pop` box "Declared value" |
| 7.38 | — | — | `pop` box "Assessed value" |
| 8.36 | — | — | `pop` pill "जो भी ज़्यादा" |
| 10.59 | — | — | grey tag "उदाहरण" over left box |
| 11.92 | — | — | `pop` "₹8,000" 96 px in left box |

## s206
Continues: s205
Section label: PART 9 · VALUABLES
Idea: Customs sets ₹10,000, so base = ₹10,000 (a comparison, not the fee rate); refused items go back to origin. Transition: cut. Framing: wide.
Layout: as s205; green result pill y880 centre replaces nothing (the "ज़्यादा" pill shifts? no: result goes right of it, x1180–1780 y860–960); return note in the top strip right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | boxes held |
| 1.95 | — | — | `pop` "₹10,000" in right box |
| 2.40 | — | — | yellow outline `draw` round right box |
| 4.67 | — | — | `stamp` green pill "आधार: ₹10,000" |
| 5.97 | — | — | `fade` grey line under boxes "तुलना का उदाहरण, fee की दर नहीं" |
| 9.03 | — | — | top strip: `fade` "Addressee मना करे" |
| 10.84 | — | — | `draw` arrow back left to "origin देश" label |
| 12.47 | — | — | hold (screen settles one beat) |

## s207
Continues: no
Section label: PART 9 · VALUABLES
Idea: that is the inward rule; it doesn't make an outward uninsured valuable acceptable. Transition: cut. Framing: wide.
Layout: two cards y180–800: left "Inward / आवक" x100–900 with green tick and "fee के साथ delivery"; right "Outward / जावक" x1020–1820, "uninsured कीमती item", slate cross. Bottom band y860–980 sand: "International EMS →" lead-in.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown |
| 0.23 | — | — | `pop` green tick, `highlight` "Inward" |
| 1.81 | — | — | `slide` right card in |
| 2.41 | — | — | `fade` "uninsured कीमती item" |
| 5.39 | — | — | `stamp` slate cross + "स्वीकार नहीं" |
| 6.81 | — | — | `reveal` bottom band "International EMS" |

## s208
Continues: no
Section label: PART 9 · VALUABLES
Idea: by International EMS, valuables go only insured; insurance ceiling ₹1,00,000 unless a higher value is fixed. Transition: cut. Framing: wide, slow push.
Layout: term top x160 y260 "International EMS" 88 px + "अंतरराष्ट्रीय EMS" beneath; line y430 "कीमती चीज़ें → सिर्फ़ insured EMS"; `key-fact-stamp` centred x410–1510 y560–860 "Ceiling ₹1,00,000"; grey note y930.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term shown (carried from s207 band) |
| 0.50 | — | — | `fade` Hindi line |
| 1.42 | — | — | `words` "कीमती चीज़ें → सिर्फ़ insured EMS" |
| 2.76 | — | — | `underline` "सिर्फ़" |
| 4.24 | — | — | `stamp` key-fact-stamp "Insurance ceiling" |
| 5.52 | 1.04 on stamp | — | `pop` "₹1,00,000" |
| 7.00 | — | — | `fade` grey "जब तक ज़्यादा value अलग से तय न हो" |

## s209
Continues: s208
Section label: PART 9 · VALUABLES
Idea: don't apply the domestic ceiling here; then gold bullion, which a country may ban. Transition: cut. Framing: wide.
Sub-shots: `#ems` 0.00, `#bullion` 5.55.
Layout: `#ems`: s208 screen + slate chip "Domestic insurance ceiling" x1380–1820 y300. `#bullion`: Photo: gold-bullion-bars (cut-out, white border, tilt −2°) x100–760 y200–720, caption "Gold bullion"; term right x880 y300 "Gold bullion" + "सोने की सिल्लियाँ"; two pills y520 "insured", "uninsured". Without the photo: drawn yellow bar stack.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | as s208 | — | stamp held |
| 2.32 | — | — | `pop` chip "Domestic insurance ceiling" |
| 4.08 | — | — | `strike` chip (slate), slate cross |
| 5.55 | wide | — | shot `#bullion`; photo shown |
| 5.77 | — | — | `type` "Gold bullion" |
| 6.30 | — | — | `fade` Hindi |
| 8.13 | — | — | `pop` "insured" |
| 9.33 | — | — | `pop` "uninsured" |

## s210
Continues: s209
Section label: PART 9 · VALUABLES
Idea: a country may ban bullion going from, to, or in open transit through it. Transition: cut. Framing: wide.
Layout: photo left held; right x880–1820: slate header "देश मना कर सकता है" y600, three arrow rows y680/790/900 around a small country disc icon: arrow out "वहाँ से चलने वाले", arrow in "वहाँ जाने वाले", arrow through "open transit".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | photo + term held |
| 1.20 | — | — | `fade` slate header "देश मना कर सकता है" |
| 2.66 | — | — | `draw` row 1 arrow + text |
| 4.22 | — | — | `draw` row 2 |
| 5.88 | — | — | `draw` row 3 "open transit" |
| 6.80 | — | — | `highlight` "open transit" |

## s211
Continues: no
Section label: PART 9 · VALUABLES
Idea: open transit = transit outside a closed mail dispatch; insurance can't lift a country's bullion ban. Transition: cut. Framing: wide.
Layout: `foreign-route-strip` x160–1760 y200–620, with a closed mail-bag icon on the route (labelled "बंद mail dispatch") and a loose item beside it outside the bag (label "open transit"). `key-fact-stamp` x410–1510 y680–960 "Insurance ≠ bullion रोक हटाना".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip + term "Open transit" top-left y170 |
| 1.62 | — | — | `pop` closed bag "बंद mail dispatch" |
| 3.30 | — | — | `pop` loose item outside bag; `highlight` "बाहर का transit" label |
| 4.84 | — | — | `stamp` key-fact-stamp |
| 7.52 | — | — | `underline` "≠" (one annotation) |

## s212
Continues: no
Section label: PART 9 · VALUABLES
Idea: all three must be met: India's customs bans, foreign trade policy, destination rules; 2025 postal import guidance joins. Transition: cut. Framing: wide.
Layout: left white card x100–1100 y170–980 headed "तीनों पूरे करने हैं", three rows ×220 px with tick circles. Right `notification-sheet` scale 1.1 x1240–1810 y170–950, band "2025 postal import guidance".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + row 1 "भारत की customs रोक" |
| 2.20 | — | — | `fade` row 2 "Foreign trade policy / विदेश व्यापार नीति" |
| 4.14 | — | — | `fade` row 3 "Destination के नियम" |
| 5.88 | — | — | ticks `draw` green, stagger 0.2 |
| 7.04 | — | — | `slide` notification-sheet from right |
| 9.42 | — | — | `type` band "2025 postal import guidance" |

## s213
Continues: no
Section label: PART 9 · VALUABLES
Idea: that guidance keeps some categories out: precious and semi-precious stones, and gold or silver needing testing before clearance. Transition: cut. Framing: wide.
Layout: `notification-sheet` left x100–620 y170–900 (band "2025 postal import guidance", gist "सार: कुछ categories बाहर"); right two cards x720–1820: y180–540 gem icon "कीमती और अर्ध-कीमती पत्थर"; y600–960 gold/silver bar icon "सोना या चाँदी, clearance से पहले testing" — each with a slate "बाहर" tag.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sheet shown |
| 1.22 | — | — | `fade` gist "कुछ categories बाहर" |
| 2.98 | — | — | `slide` card 1, gem icon `draw` |
| 4.16 | — | — | `highlight` "अर्ध-कीमती" |
| 5.94 | — | — | `slide` card 2 |
| 8.98 | — | — | `highlight` "testing"; slate "बाहर" tags `pop` both |

## s214
Continues: no
Section label: PART 9 · VALUABLES
Idea: currency: RBI guidelines, the 2015 currency Regulations and other laws all apply. Transition: cut. Framing: wide.
Layout: `notification-sheet` scale 1.25 centred x960 y160–1000-ish (650×875 → keep x635–1285); band "Currency"; Georgia lines inside: "Foreign Exchange Management (Export and Import of Currency) Regulations, 2015"; grey source "FEMA 1999 के तहत". Chips left x120–560 y380 "RBI guidelines", right x1360–1800 y700 "बाकी कानून".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sheet + band "Currency" + rupee icon |
| 1.10 | — | — | `pop` chip "RBI guidelines" |
| 2.88 | — | — | `reveal` Georgia line 1 "Foreign Exchange Management" |
| 4.80 | — | — | `reveal` line 2 "(Export and Import of Currency)" |
| 7.12 | — | — | `reveal` line 3 "Regulations, 2015" |
| 9.50 | — | — | `pop` chip "बाकी कानून" |

## s215
Continues: no
Section label: PART 9 · VALUABLES
Idea: all must be followed; notes, coins and banknotes, where allowed, always go as an insured item. Transition: cut. Framing: wide.
Layout: Photo: indian-rupee-banknotes-cutout (paper cut-out, tilt 2°) x120–1000 y260–640, with a drawn coin stack beside it; header y190 "सब मानने हैं"; green rule card x1060–1820 y260–900: "जहाँ allowed हो" → "हमेशा insured item".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | header "सब मानने हैं" shown |
| 1.38 | — | — | `pop` photo, caption "Currency notes, banknotes" |
| 2.76 | — | — | `draw` coin stack, label "coins" |
| 4.48 | — | — | `slide` rule card, line "जहाँ भेजना allowed हो" |
| 6.74 | — | — | `fade` "हमेशा insured item" |
| 7.32 | — | — | `highlight` "insured item"; green tick |

## s216
Continues: no
Section label: PART 9 · VALUABLES
Idea: the Regulations generally bar sending foreign currency into or out of India, unless RBI gives general or special permission. Transition: cut. Framing: wide.
Layout: centre square "भारत" x760–1160 y300–700 (sand, ink outline); arrow in from left, arrow out to right, each with a currency note icon; slate "मना" crosses; bottom green row y820–960: two pills "RBI general permission", "RBI special permission".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "भारत" box + label "Foreign currency" y220 |
| 3.30 | — | — | `draw` arrow in |
| 5.16 | — | — | `draw` arrow out |
| 6.18 | — | — | `pop` slate crosses on both, "आम तौर पर मना" |
| 8.12 | — | — | `fade` "जब तक" grey |
| 9.18 | — | — | `pop` green "general permission" |
| 9.88 | — | — | `pop` green "special permission" |

## s217
Continues: s216
Section label: PART 9 · VALUABLES
Idea: or the Regulations exempt it; a traveller's permission isn't permission to post the same sum; for currency, RBI permission is key. Transition: cut. Framing: wide.
Sub-shots: `#arrows` 0.00, `#compare` 2.76.
Layout: `#compare`: two cards y180–680: left "Traveller साथ ले जाए" (suitcase icon, green tick) x100–900; right "Post से भेजे" (envelope icon) x1020–1820. `key-fact-stamp` y740–980 "Currency: RBI permission".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | as s216 | — | `pop` third green pill "Regulations की छूट" |
| 2.76 | wide | — | shot `#compare`; left card |
| 4.98 | — | — | green tick "permission" on left |
| 5.56 | — | — | `slide` right card |
| 8.54 | — | — | slate cross + "वही permission नहीं" |
| 10.47 | — | — | `stamp` key-fact-stamp |
| 11.69 | — | — | `highlight` "RBI permission" |

## s218
Continues: no
Section label: PART 9 · VALUABLES
Idea: for gold, check the real customs and foreign-trade permission for the goods and the deal; a wrong belief: one universal RBI postal licence. Transition: cut. Framing: wide.
Layout: top card x100–1820 y170–520: gold bar icon + "सोना: सामान और लेन-देन की असली permission" with chips "customs", "foreign trade". Myth card (white, slate "MYTH · भ्रम" pill) y600–960: "हर gold export → एक universal RBI postal licence".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top card + gold icon |
| 2.86 | — | — | `fade` "असली permission" line |
| 3.34 | — | — | `pop` chip "customs" |
| 4.22 | — | — | `pop` chip "foreign trade" |
| 6.22 | — | — | `slide` myth card |
| 7.62 | — | — | `words` myth line |

## s219
Continues: s218
Section label: PART 9 · VALUABLES
Idea: not so; FEMA 1999 in force from 1 June 2000; four special exchange-control directions follow. Transition: cut. Framing: wide.
Sub-shots: `#myth` 0.00, `#fema` 0.94.
Layout: `#fema`: `notification-sheet` x200–900 y170–960 band "FEMA 1999", Georgia "Foreign Exchange Management Act, 1999", gist "सार: विदेशी मुद्रा का कानून"; `round-postmark` x1100 y360 "1 Jun 2000"; sand pill x1000–1760 y760–900 "4 खास निर्देश".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | as s218 | — | `strike` myth line slate, slate cross |
| 0.94 | wide | — | shot `#fema`; sheet shown |
| 1.26 | — | — | `type` Georgia act name |
| 4.64 | — | — | `stamp` postmark "1 Jun 2000"; label "लागू" |
| 7.40 | — | — | `fade` "exchange control निर्देश" |
| 10.26 | — | — | `pop` pill "4 खास निर्देश" |

## s220
Continues: no
Section label: PART 9 · VALUABLES
Idea: the four special directions, all on one card. Transition: cut. Framing: wide.
Layout: `table-card` drawn 1640×800 x140–1780 y170–970, header "Exchange control · खास निर्देश", 4 rows ×170 px, number badge + text.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + row 1 "Special Hajj notes / हज के खास notes" |
| 1.56 | — | — | `fade` row 2 "Nepal currency / नेपाल की मुद्रा" |
| 3.42 | — | — | `fade` row 3 "Authorised dealers और permitted account holders" |
| 6.78 | — | — | `fade` row 4 "Jewellery: विदेश में 3+ साल के बाद residence बदलने पर" |
| 8.40 | — | — | `highlight` "3+ साल" |

## s221
Continues: s220
Section label: PART 9 · VALUABLES
Idea: these are no open licence to post currency or jewellery; insured value can't pass three limits. Transition: cut. Framing: wide.
Sub-shots: `#list` 0.00, `#limits` 7.20.
Layout: `#list`: s220 card + slate note y920 "खुली छूट नहीं" (rows shrink? no: note sits in card's last 60 px under row 4). `#limits`: header y200 "Insured value ≤ तीन सीमाएँ"; three empty outline slots x140/720/1300 (480×340) y320–660.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | `highlight` "residence बदलने पर" |
| 2.54 | — | — | `fade` slate note "postal currency / jewellery की खुली छूट नहीं" |
| 6.12 | — | — | slate cross on note |
| 7.20 | wide | — | shot `#limits`; header `words` |
| 8.56 | — | — | `draw` three dashed slots, stagger 0.2 |

## s222
Continues: s221
Section label: PART 9 · VALUABLES
Idea: the three limits; gold coins, bullion and banknotes insured at real value. Transition: cut. Framing: wide.
Layout: slots fill: 1 "देश या route की सीमा", 2 "सामान की असली value", 3 "Customs / export documents में declared value". Bottom row y700–980: Photo: gold-coins, Photo: gold-bullion-bars, Photo: indian-rupee-banknotes-cutout (small cut-outs, 360 px wide, x140/620/1100), green pill x1500–1820 "असली value का insurance". Drawn icons if photos missing.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | `fade` slot 1 text + route icon |
| 2.10 | — | — | `fade` slot 2 |
| 4.46 | — | — | `fade` slot 3 |
| 8.00 | — | — | `pop` gold coins photo |
| 9.20 | — | — | `pop` bullion photo |
| 10.20 | — | — | `pop` banknotes |
| 11.32 | — | — | `slide` green pill |

## s223
Continues: no
Section label: PART 9 · VALUABLES
Idea: a higher or different customs value is never hidden behind the insurance value; exam angle begins. Transition: cut. Framing: wide.
Sub-shots: `#hide` 0.00, `#exam` 5.70.
Layout: `#hide`: two tags x300 and x1100 y400–700: "Insurance value" and "Customs value"; slate line "छिपाई नहीं जाती" y820. `#exam`: white card x100–1820 y160–700 header "Exam angle · परीक्षा की बात", 4 row slots ×120 px; space y740–980 kept for s225 stamp.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both tags shown |
| 1.36 | — | — | `move` customs tag half behind insurance tag (by [-300,0]) |
| 4.04 | — | — | `strike` it, slate cross, `fade` "कभी नहीं छिपाई जाती" |
| 5.70 | wide | — | shot `#exam`: card + header |
| 6.78 | — | — | `fade` row 1 "तय कीमती चीज़ें ✗ uninsured letter post" |
| 9.22 | — | — | `highlight` "uninsured letter post" |

## s224
Continues: s223
Section label: PART 9 · VALUABLES
Idea: exam points 2 and 3. Transition: cut. Framing: wide.
Layout: same card; row 1 fades to supporting grey as row 3 lands.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | `fade` row 2 "Inward fee का आधार: declared vs customs → ज़्यादा" |
| 4.00 | — | — | `highlight` "ज़्यादा" |
| 4.86 | — | — | `fade` row 3 "Destination में insurance नहीं → भारत के अंदर insurance" |
| 5.20 | — | — | `color` row 1 to #6f6a63 |
| 8.26 | — | — | `highlight` "भारत के अंदर" |

## s225
Continues: s224
Section label: PART 9 · VALUABLES
Idea: point 4, and the trap: insurance is not permission to import or export. Transition: cut. Framing: wide.
Layout: card held; `key-fact-stamp` x410–1510 y740–980 "Insurance is not permission".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | `fade` row 4 "Currency: insurance + कानूनी permission" |
| 1.00 | — | — | `color` row 2 to grey |
| 4.20 | — | — | `fade` amber "Trap · जाल" tag y720 |
| 4.80 | — | — | `stamp` key-fact-stamp |
| 7.46 | — | — | `fade` Hindi under stamp "इजाज़त नहीं" (white, 44 px) |

## s226
Continues: no
Section label: RECAP · PARTS 8–9
Component: recap-card (title "Recap · भाग 8–9", seal "5", five rows instead of three; rows 110 px; pills hold short Hindi phrases).
Idea: recap opens; prohibited stays prohibited after duty. Transition: wipe from right. Framing: wide.
Layout: envelope card x200–1720 y150–990; flap y150–330; rows y350–970.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title shown |
| 5.66 | — | — | row 1 "Prohibited / निषिद्ध" |
| 7.28 | — | — | pill "duty के बाद भी prohibited" |
| 9.76 | — | — | green tick `draw` |

## s227
Continues: s226
Section label: RECAP · PARTS 8–9
Idea: recap rows 2–3. Transition: cut. Framing: wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 2 "International agreements / अंतरराष्ट्रीय समझौते" |
| 2.08 | — | — | pill "3 तरह की रोक" |
| 2.84 | — | — | tick |
| 3.40 | — | — | row 3 "Inward valuables / आवक कीमती item" |
| 5.16 | — | — | pill "declared vs customs: ज़्यादा पर fee" |
| 8.42 | — | — | tick |

## s228
Continues: s227
Section label: RECAP · PARTS 8–9
Idea: recap rows 4–5. Transition: cut. Framing: wide, gentle push on the card at the end.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | row 4 "International EMS" |
| 3.12 | — | — | pill "ceiling ₹1,00,000"; tick |
| 3.62 | — | — | row 5 "Currency / मुद्रा" |
| 4.84 | — | — | pill "insurance + RBI permission" |
| 7.10 | 1.03 on card | — | tick; hold |
## s229
Continues: no
Section label: PART 10 · ANTIQUITIES AND NDPS
Component: chapter-title — kicker "PART 10 · भाग 10", English title "Antiquities, NDPS", Hindi "पुरावशेष, नशीले पदार्थ और दवाएँ", stamp value "10" with a coin icon; progress "Part 10 of 12 · भाग 10 / 12". Title occupies 0–3 s only, then the card slides left.
Idea: the Act and what Section 2 covers. Transition: fade 0.5. Framing: wide.
Layout: 0–4.8 s chapter title full frame; then notification-sheet (scale 1.1) left x 140–710, y 170–940: band "Antiquities and Art Treasures Act 1972", "Section 2", gist "सार (gist): कौन सी चीज़ें antiquity हैं"; right x 800–1780: 2×2 photo cut-outs (Photo: antique-coin, Photo: antique-sculpture; painting and "ऐतिहासिक चीज़ें" as drawn ink frame + scroll icons), each with a Hindi caption 44 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title on screen; stamp icon draws |
| 0.18 | — | — | title "Antiquities" words in |
| 4.86 | — | — | title out; notification-sheet slides from left |
| 5.30 | — | — | "Section 2" pops on sheet |
| 6.54 | — | — | coin photo pops (tilt -2°) "सिक्के" |
| 7.30 | — | — | sculpture photo pops "मूर्तियाँ" |
| 8.08 | — | — | painting frame draws "paintings" |
| 8.88 | — | — | scroll icon draws "ऐतिहासिक चीज़ें" |

## s230
Continues: s229
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: the age tests. Objects ≥ 100 years; documents of value ≥ 75 years (antiquity card from the screen notes). Transition: cut. Framing: wide.
Layout: s229's four objects shrink to a strip on the left x 120–560; antiquity card (white, #ead9a8 border) x 640–1800, y 170–960 with rows: "Objects · वस्तुएँ — 100 years or more" (row 1, y 260), "Documents of value · मूल्यवान दस्तावेज़ — 75 years or more" (row 2, y 520). Row 2's value appears next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | objects strip + empty antiquity card with row 1 label |
| 1.34 | — | — | "100" pops in red 120 px; "years or more · साल या ज़्यादा" fades |
| 2.20 | — | — | highlight band on row 1 |
| 3.14 | — | — | row 2 label "Manuscript, record, document" words in, Hindi under |
| 7.16 | — | — | four value chips pop one per word: scientific, historical, literary, aesthetic (stagger on words 7.16/8.02/9.26/10.50) |

## s231
Continues: s230
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: documents need 75 years; exactly 100 counts; Section 3 begins. Transition: cut. Framing: wide → push to row 1.
Layout: same card; at 6.2 a notification-sheet slides in right half x 1060–1800 ("Section 3 · export"), the antiquity card condenses left x 120–980.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card as s230 ends |
| 1.08 | — | — | "75" pops in row 2; highlight band |
| 2.72 | {on:'#row1', zoom:1.1} | — | "100" pulse; small chip "= 100 ✓ अंदर" pops green |
| 5.38 | back to 1 | — | hold |
| 6.21 | — | — | notification-sheet slides from right: band "Section 3", gist "सार: antiquity का export" |
| 7.95 | — | — | words "antiquity / art treasure" type on sheet |
| 10.83 | — | — | "export" underlined |

## s232
Continues: s231
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: only the Central Government (or its authorised agency with a permit) may export; a sender can't make it legal. Transition: cut. Framing: wide.
Layout: Section 3 sheet left x 120–700; right x 780–1800: green-bordered card "Central Government · केंद्र सरकार" + "authorised agency + permit" (y 180–520); below (y 580–960) a slate card "आम sender" with two struck chips "उम्र लिखकर", "duty भरकर" and verdict "export legal नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Section 3 sheet on screen |
| 0.60 | — | — | Central Government card pops, green tick draws |
| 3.18 | — | — | "authorised agency" line fades |
| 5.36 | — | — | "permit" chip pops |
| 6.72 | — | — | slate sender card slides up |
| 7.86 | — | — | chip "उम्र लिखकर" in |
| 9.04 | — | — | chip "duty भरकर" in |
| 10.30 | — | — | both chips strike (slate); slate cross on "legal" at 12.54 |

## s233
Continues: no
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: disputes decided under Section 24 by DG, ASI or an authorised ASI officer. Transition: cut. Framing: wide.
Layout: left x 120–760 parcel `foreign-parcel-tagged` with a big "?" tag "antiquity है या नहीं?"; right x 860–1800 notification-sheet "Section 24", gist "सार: विवाद पर फ़ैसला"; below it a red pill "Director General, ASI" then "or authorised ASI officer".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel with "?" on screen |
| 2.64 | — | — | "विवाद" chip pops on parcel |
| 4.40 | — | — | Section 24 sheet slides from right |
| 5.72 | — | — | pill "Director General · महानिदेशक" pops |
| 7.18 | — | — | "Archaeological Survey of India · भारतीय पुरातत्व सर्वेक्षण" fades under |
| 9.70 | — | — | "ASI" bold highlight |
| 11.24 | — | — | line "authorised officer · प्राधिकृत अधिकारी" fades |

## s234
Continues: s233
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: officer not below Director; permit authority from the Rules 1973. Transition: cut. Framing: wide.
Layout: s233 layout; officer line gains "Director से नीचे नहीं"; parcel shrinks left; new white doc card bottom right x 860–1800, y 700–960: "Antiquities and Art Treasures Rules 1973" + "Export permit · competent authority".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Section 24 layout held |
| 0.38 | — | — | chip "Director से नीचे नहीं" pops beside officer line |
| 1.98 | — | — | parcel slides out of focus (fades to 40%); doc card rises |
| 2.46 | — | — | "Export permit" heading types |
| 3.38 | — | — | "competent authority · सक्षम प्राधिकारी" fades |
| 5.02 | — | — | "Rules 1973" words in; highlight on "1973" at 7.70 |

## s235
Continues: no
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: ASI identification ≠ export permission; export ban in force 5 Apr 1976. Transition: cut. Framing: wide.
Layout: top row y 200–480: two cards "ASI की पहचान" ≠ "export की इजाज़त" with a big "≠" between (x 960). Bottom y 560–960: round-postmark (scale 1.6) at x 760 reading "5 APR 1976", text right "Act की export रोक · लागू".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "ASI की पहचान" card on screen |
| 1.92 | — | — | "export की इजाज़त" card pops right |
| 3.72 | — | — | "≠" stamps in centre (slate) |
| 4.38 | — | — | lower line "Act की export रोक" fades |
| 6.42 | — | — | round-postmark stamps "5 APR 1976" |
| 9.20 | — | — | "लागू" underline |

## s236
Continues: s235
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: Sikkim later; turn to narcotics: opium, morphine, cocaine. Transition: cut (sub-shot at 2.94). Framing: wide.
Sub-shots: `#sikkim` 0–2.94 (s235 layout plus a small grey note under the postmark "Sikkim: बाद की तय तारीख"); `#narcotics` 2.94–end: heading "Narcotics · नशीले पदार्थ" y 200; three tall white cards y 340–900 at x 200–700 / 710–1210 / 1220–1720: Opium, Morphine, Cocaine (icons: poppy pod, vial, powder packet), each with Hindi beneath.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s235 layout; Sikkim note fades in |
| 2.94 | — | — | shot `#narcotics`; heading words |
| 4.42 | — | — | Opium card pops |
| 5.46 | — | — | Morphine card pops |
| 6.58 | — | — | Cocaine card pops |
| 7.60 | — | — | grey line "और दूसरे मना narcotics" fades below |

## s237
Continues: s236
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: not taken as ordinary goods, even if called medicine; NDPS Act 1985. Transition: cut. Framing: wide.
Layout: the three cards shrink up to a row y 180–420; middle band y 470–600 chip "आम legal सामान" struck + tag "दवा?" struck; bottom notification-sheet landscape-drawn x 360–1560, y 640–980: "Narcotic Drugs and Psychotropic Substances Act 1985" / "NDPS Act".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards (resized) on screen |
| 0.78 | — | — | chip "आम legal सामान की तरह" pops; slate strike at 2.08 |
| 4.18 | — | — | tag "दवा" pops; slate strike at 5.48 |
| 6.51 | — | — | doc card rises; full name words in |
| 12.43 | — | — | "NDPS Act" pops bold 88 px, highlight |

## s238
Continues: s237
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: NDPS in force 14 Nov 1985; runs alongside customs and postal controls; NDPS Rules: export needs authorisation. Transition: cut. Framing: wide.
Layout: NDPS doc card moves up y 170–420 with round-postmark "14 NOV 1985" at its right; middle y 470–620 three chips "NDPS + Customs + Postal" joined by "+"; NDPS card (screen notes) begins y 660–980: "NDPS Rules 1985" heading, row 1 "Export authorisation · निर्यात प्राधिकार".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | NDPS Act card on screen |
| 0.50 | — | — | round-postmark stamps "14 NOV 1985" |
| 3.88 | — | — | chips Customs, Postal pop with "+" (stagger) |
| 7.78 | — | — | NDPS Rules card slides up |
| 10.68 | — | — | row "Export · consignment export authorisation" words in |
| 13.12 | — | — | highlight "authorisation" |

## s239
Continues: s238
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: export authorisation Form 5 (Narcotics Commissioner); import certificate Form 4. Key fact: "Export Form 5, import Form 4". Transition: cut. Framing: wide.
Layout: NDPS card fills x 160–1760, y 170–720: row 1 "Export authorisation → Form 5 (Narcotics Commissioner)", row 2 "Import certificate → Form 4"; key-fact-stamp (scale 0.9) y 760–1000 centred.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | NDPS card, row 1 label |
| 0.34 | — | — | "Form 5" pops red 96 px |
| 2.74 | — | — | pill "Narcotics Commissioner · नारकोटिक्स आयुक्त" fades |
| 4.28 | — | — | row 2 "Import certificate · आयात प्रमाणपत्र" words in |
| 6.94 | — | — | "Form 4" pops |
| 8.14 | — | — | key-fact-stamp stamps "Export Form 5, import Form 4"; highlight 5 at 10.02, 4 at 11.54 |

## s240
Continues: no
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: a drug-control authorisation doesn't satisfy postal packing, acceptance or destination conditions. Transition: cut. Framing: wide.
Layout: left x 140–700 card "Drug-control authorisation" with a green tick; arrow → right column x 820–1780 of three checklist rows y 260 / 480 / 700: "postal packing", "acceptance", "destination की शर्तें", each with an empty box; bottom line y 900 reserved for s241.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | authorisation card on screen |
| 1.52 | — | — | green tick draws on card |
| 3.38 | — | — | row "postal packing · पैकिंग" pops, box empty |
| 4.64 | — | — | row "acceptance · स्वीकृति" pops |
| 6.16 | — | — | row "destination की शर्तें" pops |
| 7.86 | — | — | arrow draws then gets a slate cross: "अपने आप नहीं" |

## s241
Continues: s240
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: all conditions together; then ordinary medicines: not banned just for being medicine; five factors decide. Transition: cut (sub-shot 3.77). Framing: wide.
Sub-shots: `#all` 0–3.77: s240 layout, all four boxes tick green, line "सारी शर्तें एक साथ"; `#medicine` 3.77–end: heading "आम दवाएँ"; pill bottle icon x 360, y 560 (scale 1.6) with chip "सिर्फ दवा होने से मना नहीं" green; right x 900–1800 an empty five-row list card titled "पाँच बातें".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s240 layout |
| 0.56 | — | — | four boxes tick green (stagger 0.25) |
| 1.16 | — | — | line "सारी शर्तें, एक साथ" fades bottom |
| 3.77 | — | — | shot `#medicine`; heading words |
| 5.39 | — | — | bottle draws |
| 7.35 | — | — | chip "मना नहीं" pops green |
| 10.37 | — | — | list card "पाँच बातें" slides from right with row numbers 1–5 |

## s242
Continues: s241
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: the five factors fill in on their words. Transition: cut. Framing: wide.
Layout: list card rows y 280/410/540/670/800, 48 px Hindi with English terms inline.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bottle + empty numbered list |
| 0.42 | — | — | row 1 "ingredients · सामग्री" words in |
| 2.12 | — | — | row 2 "कानूनी स्थिति" |
| 3.44 | — | — | row 3 "Prescription या licence की शर्त" |
| 6.62 | — | — | row 4 "destination की रोक" |
| 8.44 | — | — | row 5 "packing" |

## s243
Continues: no
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: the reverse: a medical or scientific purpose doesn't make a narcotic shipment allowed; then the list of explosives, radioactive matter and medicines. Transition: cut. Framing: wide.
Layout: top y 180–560: chip "Medical / scientific मकसद" → arrow → "narcotic shipment" with a slate-struck "allowed"; bottom y 620–980: three icon tiles (explosive, radioactive sign, pill) at x 420 / 960 / 1500 under the label "list".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "उल्टी बात भी सच" on screen |
| 2.20 | — | — | chip "Medical / scientific मकसद" pops |
| 4.40 | — | — | arrow draws; "narcotic shipment" card |
| 7.10 | — | — | "allowed" pops then slate strike at 7.48 |
| 9.10 | — | — | explosive tile pops |
| 10.20 | — | — | radioactive tile pops |
| 12.46 | — | — | medicines tile pops |

## s244
Continues: no
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: don't answer every health item as a narcotic; exam angle: antiquity 100 / 75. Transition: cut (sub-shot 5.36). Framing: wide.
Sub-shots: `#tip` 0–5.36: s243 tiles held, chip "सेहत की हर चीज़ = narcotic" with slate strike; `#exam` 5.36–end: cream card titled "Exam angle · परीक्षा" with two big pills: "Objects: 100 years" / "Documents: 75 years" (Hindi beneath each).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tiles + chip on screen |
| 2.34 | — | — | "= narcotic" slate strike + cross |
| 5.36 | — | — | shot `#exam`; heading pops |
| 6.54 | — | — | "Antiquity · पुरावशेष" term in, Hindi 0.5 s later |
| 8.22 | — | — | pill "चीज़ें 100 साल" pops |
| 9.66 | — | — | pill "documents 75 साल" pops |

## s245
Continues: s244
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: exam angle continues: antiquity export barred; disputes → ASI officer; NDPS Form 5. Transition: cut. Framing: wide.
Layout: Exam card becomes a list x 160–1760, y 170–980; rows build: (1) the two age pills (kept, y 230), (2) "Export पर रोक" y 400, (3) "विवाद → ASI का तय अधिकारी" y 560, (4) "NDPS: export authorisation Form 5" y 720.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | age pills on screen |
| 0.80 | — | — | row "Antiquity export पर रोक" words in, slate cross icon |
| 2.36 | — | — | row "विवाद → ASI" pops |
| 6.66 | — | — | row "NDPS" pops |
| 9.18 | — | — | "Form 5" highlight |

## s246
Continues: s245
Section label: PART 10 · ANTIQUITIES AND NDPS
Idea: Form 5 from Narcotics Commissioner; Form 4 import; trap: medical purpose doesn't lift the ban. Transition: cut. Framing: wide.
Layout: row 4 gains "(Narcotics Commissioner)"; row 5 y 860 "import certificate Form 4"; then component exam-trap banner slides over the lower half y 560–980.
Component: exam-trap — only the banner: "Trap: medical purpose doesn't lift the narcotics ban" / "medical मकसद से narcotics की रोक नहीं हटती"; drop the two cards and number stamps.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | exam list on screen |
| 0.62 | — | — | "Narcotics Commissioner" pill fades |
| 3.04 | — | — | "Form 4" row pops |
| 4.22 | — | — | upper rows fade to grey; trap banner slides up |
| 4.90 | — | — | trap line words in |
| 7.44 | — | — | "रोक नहीं हटती" underline yellow |

## s247
Continues: no
Section label: PART 11 · TRADE POLICY
Component: chapter-title — "PART 11 · भाग 11", English "Trade policy", Hindi "Import की सीमाएँ और trade policy", stamp value "11" with a scales icon; progress "Part 11 of 12".
Idea: postal import and export follow the FTDR Act 1992, the policy in force and later notifications. Transition: fade 0.5. Framing: wide.
Layout: title 0–2.3 s; then notification-sheet centre-left x 160–760 "Foreign Trade (Development and Regulation) Act 1992", gist "सार: post से import/export का ढाँचा"; right x 860–1780 a stack of two papers "Policy" and "Notifications".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title |
| 0.70 | — | — | "import ↔ export" arrows under title |
| 2.30 | — | — | title out; Act sheet slides from left |
| 5.02 | — | — | "Act 1992" highlight |
| 8.72 | — | — | "Policy" paper pops |
| 10.20 | — | — | "बाद की notifications" paper pops behind |

## s248
Continues: s247
Section label: PART 11 · TRADE POLICY
Idea: Foreign Trade Policy 2023 in force from 1 April 2023 with amendments; run by DGFT. Transition: cut. Framing: wide.
Layout: the "Policy" paper grows to a white doc card x 860–1780, y 170–600: "Foreign Trade Policy 2023" (Inter bold), line "लागू: 1 April 2023 · बदलावों के साथ"; below y 660–960 a red card "Directorate General of Foreign Trade".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Act sheet + policy paper |
| 0.32 | — | — | policy card grows; title words |
| 2.40 | — | — | date line "1 April 2023" fades, highlight |
| 5.12 | — | — | "बदलावों के साथ" fades grey |
| 8.56 | — | — | DGFT red card slides up; full name words |

## s249
Continues: s248
Section label: PART 11 · TRADE POLICY
Idea: DGFT; goods conditions and authorisations are checked against DGFT's current rules. Transition: cut. Framing: wide.
Layout: red card shows "DGFT" big; Act sheet replaced (cut) by a white checklist x 160–760: "सामान की शर्तें", "authorisations", each ticked with arrow to DGFT card "current नियम".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | DGFT card on screen |
| 0.52 | — | — | "DGFT" pops 120 px; Hindi "विदेश व्यापार महानिदेशालय" under |
| 1.86 | — | — | checklist row "सामान की शर्तें" pops |
| 3.66 | — | — | row "authorisations" pops |
| 4.86 | — | — | arrows draw to DGFT |
| 6.44 | — | — | chip "current नियम" highlight |

## s250
Continues: no
Section label: PART 11 · TRADE POLICY
Idea: personal-use relief doesn't lift a ban; a ban isn't set by value; a low-value or free gift may need permission for its content. Transition: cut. Framing: wide.
Layout: three rows y 230 / 500 / 770, each a chip + verdict: (1) "Personal use की छूट" → "रोक नहीं हटती"; (2) "सिर्फ value" (slate struck) → "रोक तय नहीं"; (3) foreign-parcel-tagged small, tag "free gift · कम value" → "सामग्री → permission".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 chip "Personal use की छूट" on screen |
| 1.86 | — | — | arrow + "रोक नहीं हटती" fades |
| 4.57 | — | — | row 2 "value" chip pops; slate strike at 5.69 |
| 7.45 | — | — | row 3 parcel pops, tag "कम value" |
| 9.51 | — | — | tag adds "free gift" |
| 10.91 | — | — | "सामग्री" highlight; "permission" chip at 12.19 |

## s251
Continues: no
Section label: PART 11 · TRADE POLICY
Idea: current postal-import guidance excludes five things (list on screen, all five readable, spread over s251–s253). Transition: cut. Framing: wide.
Layout: table-card drawn short x 160–1760, y 170–960, header "Postal import · बाहर रखी चीज़ें (5)"; five rows of 130 px with icons left: animal/plant sample, perishables, map/publication, gem, gold bar. Rows fill on their words; all five rows' numbers shown from the start.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "माँग सकता है" chip held from s250 is gone; table card with header + numbers 1–5 |
| 1.28 | — | — | header words in |
| 5.10 | — | — | small red pill "5" pulses |
| 6.90 | — | — | row 1 "Animal or plant samples needing testing · testing वाले नमूने" + leaf icon |

## s252
Continues: s251
Section label: PART 11 · TRADE POLICY
Idea: rows 2–5. Transition: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 1 |
| 0.58 | — | — | row 2 "Perishables · जल्दी खराब होने वाला सामान" + fruit icon |
| 2.72 | — | — | row 3 "Publications showing incorrect Indian boundaries · गलत सीमाएँ दिखाने वाले प्रकाशन" + book icon |
| 6.84 | — | — | row 4 "Precious or semi-precious stones · कीमती पत्थर" + gem icon |
| 8.04 | — | — | row 5 "Gold or silver · सोना या चाँदी" + bar icon; highlight sweeps rows 4–5 |

## s253
Continues: s252
Section label: PART 11 · TRADE POLICY
Idea: export-promotion imports are also outside; so check value, personal use and the gift label against actual content and permissions. Transition: cut. Framing: wide.
Layout: five-row table shrinks up y 170–600 (rows grey but readable, 44 px); new grey footer row "Export-promotion schemes imports भी बाहर". Below y 660–980: three slate chips "value", "personal use", "gift का नाम" + arrow → green card "असली सामग्री + permissions".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | five-row table |
| 0.78 | — | — | table moves up; footer row "Export-promotion imports" fades |
| 6.70 | — | — | chip "value" pops |
| 7.42 | — | — | chip "personal use" pops |
| 9.10 | — | — | chip "gift का नाम" pops |
| 10.94 | — | — | arrow draws; card "असली सामग्री" pops |
| 12.46 | — | — | "+ permissions" fades; green tick |

## s254
Continues: no
Section label: PART 11 · TRADE POLICY
Idea: a rupee-limit relief alone doesn't answer all this; exam angle: framework is the FTDR Act 1992. Transition: cut (sub-shot 4.70). Framing: wide.
Sub-shots: `#alone` 0–4.70: chip "₹ छूट" (rupee coin icon) with slate cross, line "इन सब सवालों का जवाब नहीं"; `#exam` 4.70–end: cream "Exam angle · परीक्षा" card x 160–1760, y 170–980, row 1 "Trade का ढाँचा → FTDR Act 1992" with round-postmark "1992".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "अकेली rupee वाली छूट" chip on screen |
| 2.62 | — | — | line "सवालों का जवाब" fades |
| 3.76 | — | — | slate cross on chip |
| 4.70 | — | — | shot `#exam`; heading |
| 5.88 | — | — | row "Trade का ढाँचा" words |
| 7.16 | — | — | "FTDR Act 1992" pops; postmark stamps at 9.04 |

## s255
Continues: s254
Section label: PART 11 · TRADE POLICY
Idea: DGFT runs the policy framework; trap: low-value relief is not open permission. Transition: cut. Framing: wide.
Component: exam-trap — banner only: "Trap: low-value relief is not open permission" / "कम value वाली छूट खुली permission नहीं".
Layout: row 2 "DGFT → trade policy" y 400; trap banner y 600–980.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | FTDR row on screen |
| 0.00 | — | — | row "DGFT" pops |
| 1.20 | — | — | "trade policy का ढाँचा चलाता है" words |
| 3.84 | — | — | trap banner slides up |
| 4.52 | — | — | trap line words |
| 6.52 | — | — | "permission" underline yellow; "नहीं" slate |

## s256
Continues: no
Section label: RECAP · PARTS 10–11
Component: recap-card — envelope "RECAP · दोहराव", title "Parts 10–11", seal "4"; four rows: Antiquity / पुरावशेष — pill "100 / 75 साल"; NDPS / एनडीपीएस — "Export Form 5 · Import Form 4"; DGFT / विदेश व्यापार महानिदेशालय — "trade policy"; Permission / अनुमति — "सामग्री से".
Idea: recap opener + row 1. Transition: wipe from right 0.5. Framing: wide.
Layout: envelope card x 200–1720, y 160–980; rows y 380/520/660/800 shown as blank-label rows from 0 so it isn't empty; rows letter in on words.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title on screen |
| 1.88 | — | — | seal "4" pops |
| 5.24 | — | — | row 1 "Antiquity" in, Hindi 0.5 s |
| 6.64 | — | — | pill "चीज़ें 100 साल" |
| 8.02 | — | — | pill adds "documents 75"; green tick row 1 |

## s257
Continues: s256
Section label: RECAP · PARTS 10–11
Idea: rows 2 and 3. Transition: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, row 1 ticked |
| 0.00 | — | — | row 2 "NDPS" term in |
| 1.82 | — | — | pill "Export Form 5" |
| 4.18 | — | — | pill adds "Import Form 4"; tick row 2 |
| 5.68 | — | — | row 3 "DGFT" in; pill "trade policy" at 6.42 |
| 8.16 | — | — | tick row 3 |

## s258
Continues: s257
Section label: RECAP · PARTS 10–11
Idea: row 4: permission depends on content, not value or gift. Transition: cut. Framing: wide → slight push.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, rows 1–3 ticked |
| 0.00 | — | — | row 4 "Permission · अनुमति" in |
| 0.24 | {zoom:1.05} slow | — | small slate chips "कम value / gift" fade on the row |
| 3.64 | — | — | pill "सामग्री से" pops, highlight |
| 4.62 | — | — | tick row 4; hold to cut |
## s259
Continues: no
Section label: PART 12 · DETENTION
Idea: Part 12 opens; Post Office Act 2023 Section 9 gives a route for suspect items.
Transition: fade 0.5. Framing: wide, still.
Component: chapter-title (PART 12 · भाग 12, "Detention and confiscation" / "रोक, ज़ब्ती और sender की ज़िम्मेदारी", stamp icon: parcel, value "12", dots "Part 12 of 12"); used only as shot 1.
Sub-shots: #title 0, #sec9 2.96.
Layout: #sec9: notification-sheet scaled 1.3 at left (x 160–840, y 160–1000) lettered "Post Office Act 2023 · Section 9", gist "सार (gist): शक वाला item सौंपने का रास्ता", source grey; right: foreign-parcel-tagged (scale 1.4, base 1380, 760) with its tag reading "शक" in slate.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter-title on screen, underline draws 0.3 |
| 2.96 | wide | — | cut to #sec9: sheet fade, "Section 9" stamp |
| 4.32 | — | — | gist highlight |
| 5.64 | — | — | "Empowered postal officer" / अधिकृत डाक अधिकारी term above parcel, words |
| 7.80 | — | — | parcel place; tag "duty?" then 9.28 "मना?" type |

## s260
Continues: s259
Section label: PART 12 · DETENTION
Idea: the officer hands the item to Customs or another set authority; PO Rules 2024 explain the work.
Transition: cut. Framing: wide.
Layout: parcel (1380, 760) stays; ink arrow draws right to a box "Customs / तय authority" with icon-customs-scales (1700, 640). Sheet at left swaps its heading to a second notification-sheet "Post Office Rules 2024" laid over it offset (220, 200).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Section 9 sheet + parcel held from s259 |
| 0.00 | — | — | arrow draw 0.8 toward scales box |
| 0.34 | — | — | scales pop; label "Customs या दूसरी तय authority" fade |
| 2.46 | — | — | "सौंपना" handwritten note on arrow, write |
| 3.62 | — | — | Rules 2024 sheet slide from left; gist "authorised officers का काम" |
| 6.32 | — | — | highlight "authorised officers"; hold |

## s261
Continues: no
Section label: PART 12 · DETENTION
Idea: the receiving authority acts under its own law; an item sent against law can be held and dealt with on directions.
Transition: cut. Framing: medium push 1.0→1.05.
Layout: three white cards in a row (x 130–1790, y 300–820, 500 wide), joined by red arrows: 1 "अपना कानून" (book icon), 2 "item रोका" (parcel with slate barrier), 3 "enforcement agency / competent authority के निर्देश".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | card 1 present, heading "लेने वाली authority" |
| 1.56 | — | — | "अपना कानून" type in card 1 |
| 3.76 | — | — | arrow draw; card 2 pop; barrier draw at 5.88 |
| 7.74 | — | — | arrow; card 3 pop: "enforcement agency" |
| 9.90 | — | — | "competent authority" line fade |
| 11.42 | zoom 1.05 | — | "निर्देश पर निपटान" highlight; hold |

## s262
Continues: no
Section label: PART 12 · DETENTION
Idea: a counter official does not confiscate or destroy on suspicion alone; then postal interception, in short.
Transition: cut. Framing: wide.
Component: myth-fact (myth only, adapted): white card centred (x 210–1710, y 220–700).
Layout: card text "Counter official: शक → confiscation / नष्ट" with slate cross right; below at y 820 a heading "Postal interception" / डाक अवरोधन (Hindi grey under).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + "Counter official" present |
| 1.40 | — | — | "सिर्फ शक" line fade |
| 3.12 | — | — | "confiscation" + 4.64 "नष्ट" type |
| 6.10 | — | — | strike (slate) on both; slate cross draw |
| 7.55 | — | — | "Postal interception" reveal from left; Hindi 0.5 later; hold |

## s263
Continues: no
Section label: PART 12 · DETENTION
Idea: Rule 16 is the interception rule, for domestic and foreign items; its safeguards differ from customs examination.
Transition: cut. Framing: wide.
Component: rule-card (label RULE · नियम, number 16, "Post Office Rules 2024" / डाकघर नियम 2024; no exact text, a gist "सार (gist): interception का नियम"; two chips).
Layout: stamp badge left (x 140–640), document card right (x 700–1780, y 180–700); chips y 760–960.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp badge "16" on screen |
| 1.26 | — | — | document card fade, gist highlight |
| 3.64 | — | — | chip "domestic" pop |
| 4.60 | — | — | chip "foreign" pop; 5.00 "दोनों" underline |
| 7.78 | — | — | strip "safeguards ≠ customs examination" (≠ slate) reveal; hold |

## s264
Continues: no
Section label: PART 12 · DETENTION
Idea: the full Rule 16 table, seven rows; emergency, report, confirmation.
Transition: cut. Framing: wide, holds through s265.
Layout: table-card (x 120–1800, y 140–900): header "Rule 16 · Post Office Rules 2024" with columns Step | कौन / कब; 7 rows of 100 px, 40 px Hindi: Ordinary: Board Member (operations) या Circle Head; Unavoidable: Regional Head / Regional Director से नीचे नहीं; Emergency: Divisional Head; Report: 3 working days में; Confirmation: 7 working days में, वरना interception रुकेगा, बिना पूर्व मंज़ूरी दोबारा नहीं; Initial: directions से 30 दिन तक; Extension: 90 दिन से आगे नहीं, फिर law enforcement को. Footer (y 925–990): "Executed by: officer in charge, Post Office / Mail Office, या ऊपर का officer".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with all 7 rows + footer present |
| 3.00 | — | — | highlight row Emergency |
| 6.92 | — | — | highlight row Report ("3") |
| 9.16 | — | — | highlight row Confirmation ("7") |

## s265
Continues: s264
Section label: PART 12 · DETENTION
Idea: no confirmation stops interception; directions 30 days, never beyond 90.
Transition: cut. Framing: wide → slight push on bottom rows.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; highlight on Confirmation |
| 1.72 | — | — | underline "interception रुकेगा" |
| 3.14 | — | — | highlight row Initial ("30 दिन") |
| 6.54 | {on: '#row-extension', zoom 1.08} | — | highlight row Extension |
| 7.30 | — | — | round-postmark "90" stamp at right of the row (x 1700, y 840); hold |

## s266
Continues: no
Section label: PART 12 · DETENTION
Idea: after that, the held item goes to law enforcement; opening only in its presence, with written reasons.
Transition: cut. Framing: wide.
Layout: left: foreign-parcel-tagged (base 420, 700) → red arrow → right card "law enforcement authority" (x 900–1780, y 220–560, building icon). Below, cream strip (x 140–1780, y 680–960): "खोलना" with two ticks: "law enforcement authority की मौजूदगी में" / "कारण लिखित में" (invoice-sheet icon).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel present, label "90 दिन के बाद" |
| 0.80 | — | — | arrow draw 0.8 |
| 2.32 | — | — | authority card pop, "law enforcement authority" words |
| 4.68 | — | — | strip fade "खोलना" |
| 5.30 | — | — | tick 1 row type |
| 8.98 | — | — | tick 2 row + invoice-sheet pop; hold |

## s267
Continues: no
Section label: PART 12 · DETENTION
Idea: who executes the orders, what the record holds, the review committee; other laws' interception runs their own way.
Transition: cut. Framing: wide.
Layout: top strip (y 150–250): "Executed by: officer in charge / higher officer". Left: invoice-sheet-style record card (x 120–940, y 290–960), 6 rows 40 px: Category, tracking number; Sender, addressee details; Weight, postage; Reasons; Interception / detention की तारीखें; Directions की अवधि. Right: committee card (x 1000–1800, y 290–760): "Review committee", "Chairman: DG Posts + 2 Board Members", "(operations Member नहीं)", "हर 3 महीने में कम से कम एक बार" on round-postmark.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top strip present |
| 2.58 | — | — | record card fade, rows stagger 0.15 |
| 4.42 | — | — | committee card slide from right |
| 5.50 | — | — | postmark stamp |
| 7.09 | — | — | grey line under committee (y 860): "दूसरे कानून: अपना तरीका"; hold |

## s268
Continues: no
Section label: PART 12 · DETENTION
Idea: 30 and 90 days are not a customs clearance deadline; then what happens to an item that breaks an international ban.
Transition: cut. Framing: wide.
Sub-shots: #trap 0, #next 5.35.
Layout: #trap: key-fact-stamp centred (y 300–600) "30 / 90 days ≠ customs deadline", Hindi line below "customs clearance की कोई universal deadline नहीं". #next: foreign-parcel-tagged centred (960, 760) with slate tag; heading "International रोक तोड़ने वाला item".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp present with "30 / 90 days" |
| 0.95 | — | — | "≠ customs deadline" fade |
| 2.93 | — | — | Hindi line words; "universal" underline |
| 5.35 | — | — | cut to #next: parcel present |
| 7.23 | — | — | heading words; hold |

## s269
Continues: s268
Section label: PART 12 · DETENTION
Idea: not forwarded, not delivered, not returned; caught in transit, the transit country's law applies.
Transition: cut. Framing: wide.
Layout: heading row y 160–220; three chips in a row (x 200–1720, y 250–370): "आगे भेजना", "deliver", "origin को वापसी". Parcel (scale 0.8) above the foreign-route-strip's left post spot; the route strip (x 160–1760, y 440–860) fades in at 7.58 under the chips; the parcel moves to its mid-sea anchor.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel present; "आम allowed item की तरह" grey |
| 1.82 | — | — | chip 1 pop, 2.84 strike (slate) |
| 3.98 | — | — | chip 2 pop, 5.00 strike |
| 5.62 | — | — | chip 3 pop, 7.18 strike |
| 7.58 | — | — | route strip fade; parcel moves to mid-sea |
| 9.16 | — | — | label "transit देश का कानून" pop at mid-sea; hold |

## s270
Continues: no
Section label: PART 12 · DETENTION
Idea: prohibited contents may be taken out and disposed of the authorised way; where that applies, the rest...
Transition: cut. Framing: wide.
Layout: foreign-parcel-tagged big (base 760, 840, scale 1.8), drawn with its lid open. Slate small box "मना सामग्री" (slate cross) lifts out to right (1400, 520) onto a slate tray. Rest stays in the parcel with label "बाकी सामान".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel with slate box inside visible |
| 0.32 | — | — | label "मना सामग्री" pop |
| 2.80 | — | — | slate box move by [640, -200] |
| 3.50 | — | — | "authorised तरीके से निपटान" type under tray |
| 7.82 | — | — | "बाकी सामान" label pop on parcel; hold |

## s271
Continues: s270
Section label: PART 12 · DETENTION
Idea: the rest goes on with a note of the disposal; three triggers bring in the competent authority.
Transition: cut. Framing: wide.
Sub-shots: #fwd 0, #triggers 4.17.
Layout: #fwd as s270 plus a declaration-tag "निपटान की जानकारी" tied to the parcel and a red arrow right. #triggers: three white cards (x 130–1790, y 280–760): "अपराध का उचित शक", "अपराध का सबूत", "defence / public safety की ज़रूरत".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s270 layout held |
| 0.64 | — | — | declaration-tag pop, text type |
| 2.10 | — | — | arrow draw "आगे भेजना" |
| 4.17 | — | — | cut to #triggers: card 1 present |
| 5.83 | — | — | card 2 pop |
| 7.77 | — | — | card 3 pop; hold |

## s272
Continues: s271
Section label: PART 12 · DETENTION
Idea: the competent authority is told; if suspicion proves true: kept as evidence, destroyed, or dealt with on law enforcement's order.
Transition: cut. Framing: wide.
Layout: three trigger cards shrink to a row y 180–360; under them a red arrow to "competent authority को खबर" pill (y 430); then "शक सही निकला" heading and three outcome chips (y 640–900): "सबूत के तौर पर", "नष्ट", "law enforcement का आदेश".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trigger cards held; arrow draw |
| 0.28 | — | — | pill pop |
| 2.42 | — | — | heading "जाँच: शक सही" fade |
| 5.18 | — | — | chip 1 pop |
| 8.22 | — | — | chip 2 pop |
| 9.74 | — | — | chip 3 pop; hold |

## s273
Continues: no
Section label: PART 12 · DETENTION
Idea: suspicion not proved → delivery to addressee; suspected explosives → item held where found.
Transition: cut. Framing: wide.
Layout: left half: card "शक सही नहीं" with house icon and green tick, "addressee / authorised व्यक्ति को delivery". Right half: foreign-parcel-tagged on a counter line, a red pin above it, slate-outlined warning triangle "Explosive / खतरनाक".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card heading present |
| 2.16 | — | — | delivery line type |
| 4.86 | — | — | green tick draw |
| 5.12 | — | — | right parcel fade, triangle pop |
| 8.96 | — | — | pin pop, label "वहीं रोका"; hold |

## s274
Continues: s273
Section label: PART 12 · DETENTION
Idea: the officer in charge tells police, postal authorities and other set authorities at once; action on their directions.
Transition: cut. Framing: wide.
Layout: right parcel + pin slide left to centre-left (520, 620); term "Officer in charge" / प्रभारी अधिकारी above. Three arrows fan right to three cards (x 1100–1780): police (badge icon), postal authorities (post-office building), बाकी तय authorities.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel, pin, triangle present |
| 1.18 | — | — | term pop, Hindi 0.5 later |
| 2.72 | — | — | label "तुरंत खबर" stamp |
| 3.32 | — | — | arrow + card police |
| 4.00 | — | — | card postal authorities |
| 5.96 | — | — | card others |
| 8.10 | — | — | footer "आगे की कार्रवाई: उनके निर्देश पर" fade; hold |

## s275
Continues: no
Section label: PART 12 · DETENTION
Idea: possible outcomes: return, confiscation, legal action; the law and the competent authority decide.
Transition: cut. Framing: wide.
Layout: title "नतीजे?" (y 220); three tall white cards (x 160–1760, y 320–760): "वापसी", "Confiscation / ज़ब्ती", "कानूनी कार्रवाई". Bottom strip y 830–960: "तय करता है: कानून + competent authority का आदेश" with round-postmark at right.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title present |
| 1.72 | — | — | card 1 pop |
| 2.66 | — | — | card 2 pop |
| 4.12 | — | — | card 3 pop |
| 5.38 | — | — | strip reveal |
| 8.96 | — | — | postmark stamp "आदेश"; hold |

## s276
Continues: no
Section label: PART 12 · DETENTION
Idea: not every prohibited article goes back to the sender; the sender's responsibility is clear.
Transition: cut. Framing: wide.
Sub-shots: #myth 0, #sender 5.01.
Layout: #myth: white card "हर prohibited article → sender को वापसी" with slate cross. #sender: heading "Sender की ज़िम्मेदारी" (y 220); post box icon left (400, 640); a cracked parcel icon "मना सामान" beside three envelopes "दूसरी डाक" (x 900–1700).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card present |
| 3.40 | — | — | strike "वापसी" slate; cross draw |
| 5.01 | — | — | cut to #sender: heading present |
| 7.21 | — | — | parcel pop |
| 8.51 | — | — | envelopes fade; 9.57 slate damage marks draw; hold |

## s277
Continues: s276
Section label: PART 12 · DETENTION
Idea: the sender is liable; the Post Office accepting the item doesn't free them.
Transition: cut. Framing: wide.
Layout: s276 #sender layout; key-fact-stamp (scaled 0.8, y 300–540) "ज़िम्मेदार: sender"; below a strip "PO ने स्वीकार किया ≠ sender छूटा".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | damage picture held |
| 0.28 | — | — | stamp stamp "ज़िम्मेदार: sender" |
| 1.74 | — | — | strip reveal, "≠" slate |
| 6.18 | — | — | underline "छूटा" |
| 7.00 | — | — | small grey "interception के बाद भी…" fade; hold |

## s278
Continues: s277
Section label: PART 12 · DETENTION
Idea: legal action can follow as if delivered; the Act is in force from 18 June 2024.
Transition: cut. Framing: wide.
Layout: grey line becomes full line (y 820): "कानूनी कार्रवाई: जैसे delivery पर होती"; round-postmark (1640, 300) "18 JUN 2024" with "Post Office Act 2023" label.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp + strip held |
| 0.08 | — | — | line words |
| 2.46 | — | — | highlight "delivery" |
| 4.14 | — | — | label "Post Office Act 2023" fade |
| 6.82 | — | — | postmark stamp "18 JUN 2024"; hold |

## s279
Continues: no
Section label: PART 12 · DETENTION
Idea: customs, narcotics and other laws keep running; now the whole sequence: the sender identifies the goods.
Transition: cut. Framing: wide.
Sub-shots: #laws 0, #route 6.94.
Layout: #laws: three chips (x 200–1720, y 420–620): "Customs", "Narcotics", "बाकी कानून" under heading "Offences और enforcement". #route: customs-route-line (x 160–1760, y 380–680) with label strips Sender, Post Office, Customs, Delivery; foreign-parcel-tagged on stop 1; text area y 760–980.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading present |
| 2.38 | — | — | chips stagger 0.6 |
| 6.94 | — | — | cut to #route: line present |
| 9.30 | — | — | #band-1 yellow; parcel place stop-1 |
| 10.20 | — | — | text "सामान पहचानता है" type |

## s280
Continues: s279
Section label: PART 12 · DETENTION
Idea: the sender declares truly; the postal official checks admissibility, documents, data, KYC, packing, insurance.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route, stop 1 band, "सामान पहचानता है" |
| 0.12 | — | — | second line "सच्ची घोषणा" type |
| 1.98 | — | — | #band-2 yellow; parcel move to stop-2; text block swaps to "जाँच:" |
| 4.12 | — | — | chip "allowed?" pop |
| 5.98 | — | — | chips documents, 6.90 data, 7.66 KYC, 8.40 packing, 9.18 insurance pop (two rows of 3, y 780 and 900) |

## s281
Continues: s280
Section label: PART 12 · DETENTION
Idea: Customs assesses and decides clearance; postal authorities collect dues and deliver only when conditions are met.
Transition: cut. Framing: wide.
Layout: chips replaced (out at 0.0) by text under each stop.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route held; chips out |
| 0.00 | — | — | #band-3 yellow; parcel move to stop-3 |
| 0.96 | — | — | "assessment" + 2.80 "clearance" lines under Customs |
| 4.44 | — | — | #band-4 yellow; parcel move to stop-4 |
| 6.24 | — | — | "dues वसूली" line |
| 8.08 | — | — | "शर्तें पूरी → delivery" line; hold |

## s282
Continues: s281
Section label: PART 12 · DETENTION
Idea: suspect or prohibited items follow the competent authority; exam angle: the empowered postal officer hands them over.
Transition: cut. Framing: wide.
Sub-shots: #route 0, #exam 6.46.
Layout: #route: below the Customs stop a slate branch arrow to a box "competent authority के निर्देश". #exam: Component: exam-trap (banner "EXAM ANGLE · परीक्षा", one card only): "Empowered postal officer → Customs / तय authority", y 200–940; Section 9 chip.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route held; branch arrow draw |
| 2.92 | — | — | authority box pop |
| 6.46 | — | — | cut to #exam: banner present |
| 7.80 | — | — | card line "Empowered postal officer" words |
| 11.16 | — | — | "→ Customs / तय authority" fade |
| 13.32 | — | — | highlight "सौंपता"; hold |

## s283
Continues: s282
Section label: PART 12 · DETENTION
Idea: emergency timings: report in 3, confirm in 7 working days; directions 30 days first, 90 total.
Transition: cut. Framing: wide.
Layout: exam card moves up; four big stamp tiles in a row (x 140–1780, y 520–860): "3" खबर, "7" पुष्टि (working days), "30" पहले, "90" कुल सीमा.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card held; label "Emergency" pop |
| 0.66 | — | — | tile 3 pop |
| 2.94 | — | — | tile 7 pop |
| 6.48 | — | — | tile 30 pop |
| 7.70 | — | — | tile 90 pop; hold |

## s284
Continues: s283
Section label: PART 12 · DETENTION
Idea: suspected danger: inform at once; trap: interception period is not a customs time limit.
Transition: cut. Framing: wide.
Sub-shots: #tiles 0, #trap 3.70.
Layout: #tiles plus a warning chip "खतरनाक सामान: तुरंत खबर" (y 920). #trap: key-fact-stamp "Interception ≠ customs time limit", Hindi beneath "interception की अवधि ≠ customs की समय सीमा".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tiles held; chip pop |
| 2.28 | — | — | highlight "तुरंत" |
| 3.70 | — | — | cut to #trap: stamp present with "Trap" kicker |
| 4.86 | — | — | "Interception" type |
| 6.46 | — | — | "≠ customs time limit" fade; Hindi 7.6; hold |

## s285
Continues: no
Section label: THINGS TO REMEMBER
Idea: the most important points together; first: outward and inward items are both under customs control.
Transition: wipe from right. Framing: wide.
Component: recap-card (title "याद रखने वाली बातें", seal "1"; up to 4 rows per card, ticks green as said). Envelope x 160–1760, y 160–980; rows y 430/600/770.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title present |
| 3.20 | — | — | seal pop |
| 4.20 | — | — | row 1 "Outward + Inward" / बाहर + अंदर, pill "customs control" |
| 7.86 | — | — | tick 1 green; hold |

## s286
Continues: s285
Section label: THINGS TO REMEMBER
Idea: PO collects duty, Customs assesses; FPO is an Office of Exchange; Sub-FPO…

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with row 1 ticked |
| 0.00 | — | — | row 2 "Post Office: duty वसूली · Customs: assessment" |
| 3.14 | — | — | tick 2 |
| 3.98 | — | — | row 3 "Foreign Post Office" / विदेश डाकघर, pill "Office of Exchange" |
| 6.40 | — | — | tick 3 |
| 7.46 | — | — | row 4 "Sub-Foreign Post Office" / उप-विदेश डाकघर, pill (empty until s287) |

Transition: cut. Framing: wide.

## s287
Continues: s286
Section label: THINGS TO REMEMBER
Idea: Sub-FPO is not an Office of Exchange; Postal Appraisers are Customs officers; up to 300 SDR, CN 22.
Transition: cut. Framing: wide.
Sub-shots: #env1 0, #env2 1.70 (fresh recap-card, seal "2", rows y 430/600/770).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 pill "Office of Exchange नहीं" (slate strike on "Office of Exchange") |
| 1.10 | — | — | tick 4 |
| 1.70 | — | — | cut to #env2 |
| 1.70 | — | — | row 1 "Postal Appraiser + Principal Postal Appraiser" / डाक मूल्यांकक, pill "Customs officers" |
| 7.32 | — | — | tick 1 |
| 7.68 | — | — | row 2 "≤ 300 SDR" pill "CN 22" pop on 9.42 |

## s288
Continues: s287
Section label: THINGS TO REMEMBER
Idea: above 300 SDR CN 23 too; every parcel CN 23 or CP72; sender fills and signs; EAD repeats the same data.
Transition: cut. Framing: wide.
Sub-shots: #env2 0, #env3 5.88 (recap-card, seal "3").

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tick 2 on "≤ 300 SDR → CN 22" |
| 0.92 | — | — | row 3 "> 300 SDR" pill "+ CN 23"; tick at 2.14 |
| 3.04 | — | — | row 4 "हर parcel" pill "CN 23 / CP72"; tick 5.10 |
| 5.88 | — | — | cut to #env3: row 1 "Declaration" / घोषणा, pill "sender भरे + sign"; tick 9.36 |
| 9.56 | — | — | row 2 "EAD" pill "वही जानकारी"; tick 12.78 |

## s289
Continues: s288
Section label: THINGS TO REMEMBER
Idea: 7+1 = 8 entries; KYC or eKYC on merchandise; PBE I and III e-commerce, III and IV electronic.
Transition: cut. Framing: wide.
Sub-shots: #env3 0, #env4 5.80 (recap-card seal "4", rows: PBE-I, PBE-III, PBE-IV).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 "7+1" pill "8 entries"; tick 1.62 |
| 2.08 | — | — | row 4 "Merchandise" / व्यापारिक माल, pill "KYC / eKYC"; tick 4.76 |
| 5.80 | — | — | cut to #env4: header "PBE" / नौवहन बिल |
| 6.68 | — | — | "PBE-I · PBE-III" pill "e-commerce"; tick 8.74 |
| 9.22 | — | — | "PBE-III · PBE-IV" pill "electronic"; tick 11.98 |

## s290
Continues: s289
Section label: THINGS TO REMEMBER
Idea: a personal gift needs no PBE for that alone; an export-duty article stops at the outward Office of Exchange.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #env4 held |
| 0.98 | — | — | row 3 "Personal gift" / निजी उपहार, pill "PBE नहीं" |
| 4.04 | — | — | tick 3 |
| 4.64 | — | — | row 4 "Export duty article", pill "outward Office of Exchange पर रुके" |
| 8.80 | — | — | tick 4; hold |

Transition: cut. Framing: wide.

## s291
Continues: no
Section label: THINGS TO REMEMBER
Idea: Form D for parcel-post drawback; memo with every inward parcel even with no duty; clearance fee ₹30 over duty; reassessment before delivery.
Transition: cut. Framing: wide.
Component: recap-card (seal "5"), 4 rows y 400/540/680/820, 40 px Hindi.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope present; row 1 "Parcel post drawback" |
| 2.18 | — | — | pill "Form D"; tick 2.52 |
| 2.84 | — | — | row 2 "Assessment Memo" / शुल्क निर्धारण ज्ञापन, pill "हर inward parcel"; tick 7.80 |
| 8.00 | — | — | row 3 "Clearance fee" pill "₹30 + duty"; tick 11.66 |
| 11.90 | — | — | row 4 "Reassessment" pill "delivery से पहले"; tick 13.42 |

## s292
Continues: no
Section label: THINGS TO REMEMBER
Idea: receipt within 10 days; demurrage from day 8, Poste Restante counted from arrival; insurance covers only postal risk; duty is only tax.
Transition: cut. Framing: wide.
Component: recap-card (seal "6"), rows as s291.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 "रसीद" pill "10 दिन में"; tick 1.86 |
| 2.86 | — | — | row 2 "Demurrage" / विलंब शुल्क, pill "8वाँ दिन"; tick 4.30 |
| 4.58 | — | — | row 3 "Poste Restante" pill "पहुँचने से गिनती"; tick 7.06 |
| 7.28 | — | — | row 4 "Insurance ≠ permission" (key-fact pill); "Duty = tax" chip at 11.18 under it |
| 12.56 | — | — | tick 4; hold |

## s293
Continues: no
Section label: THINGS TO REMEMBER
Idea: permission is separate; antiquity 100 years, document 75; NDPS export Form 5; emergency interception…
Transition: cut. Framing: wide.
Component: recap-card (seal "7"), 4 rows.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 "Permission" pill "अलग से चाहिए"; tick 1.40 |
| 1.82 | — | — | row 2 "Antiquity" / पुरावशेष, pill "100 साल"; tick 3.74 |
| 4.40 | — | — | pill 2b "document: 75 साल"; tick 6.02 |
| 7.14 | — | — | row 3 "NDPS export" pill "Form 5"; tick 8.58 |
| 9.44 | — | — | row 4 "Emergency interception" / आपात अवरोधन, pill "3 working days: खबर" |

## s294
Continues: s293
Section label: THINGS TO REMEMBER
Idea: confirmation in 7; directions 30 days, 90 in all; PO acceptance doesn't end the sender's responsibility.
Transition: cut. Framing: wide.
Sub-shots: #env7 0, #last 4.32.
Layout: #last: customs-route-line (y 300–600), Post Office stop band yellow, foreign-parcel-tagged on stop 2; key-fact-stamp below (y 680–960) "स्वीकार ≠ sender छूटा".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 pill grows "· 7: पुष्टि" |
| 1.50 | — | — | "30 / 90 दिन" chip; tick 3.78 |
| 4.32 | — | — | cut to #last: route + parcel present |
| 5.26 | — | — | #band-2 yellow |
| 6.70 | — | — | stamp stamp; hold |

## s295
Continues: no
Section label: CLOSE
Idea: next time a customer writes only "gift", smile and get the full name of the contents written.
Transition: fade 0.5. Framing: medium push 1.0→1.08 on the tag.
Layout: foreign-parcel-tagged big (base 760, 900, scale 2.2); its declaration-tag enlarged beside it (x 1060–1760, y 240–720) with "Contents · सामान" row reading "gift".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel + tag present |
| 2.32 | — | — | highlight "gift" |
| 3.82 | — | — | strike "gift" (slate) |
| 5.22 | {on: '#tag', zoom 1.08} | — | handwritten line "अंदर के सामान का पूरा नाम" write 1.4 |
| 7.24 | — | — | green tick draw; hold to cut |
