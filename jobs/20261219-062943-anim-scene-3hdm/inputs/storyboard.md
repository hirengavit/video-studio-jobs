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

