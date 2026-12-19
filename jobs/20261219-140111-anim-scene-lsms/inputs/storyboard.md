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

