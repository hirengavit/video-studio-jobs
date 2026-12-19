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

