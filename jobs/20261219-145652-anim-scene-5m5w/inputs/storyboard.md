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

