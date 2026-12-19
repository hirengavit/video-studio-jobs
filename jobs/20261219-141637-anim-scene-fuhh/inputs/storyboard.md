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

