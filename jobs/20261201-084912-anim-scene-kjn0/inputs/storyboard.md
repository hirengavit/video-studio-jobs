# Storyboard: PMSBY and PMJJBY (Postal Exams, Hindi)

No character, no rigs, no sets: every scene is an animated lecture slide in the kit (cream #fbf7ee canvas, ink #2b2622, postal red #9e1b1b cards, yellow #f2b705 only for highlights, green #2e7d4f for allowed/correct, slate #4b4f58 + strike for wrong/not covered). Postal terms in English (Inter, bold) with Hindi beneath; everything else in Hindi ('Noto Sans Devanagari', ≥ 36 px, line height 1.3). Content area under the app's frame header: x 100–1820, y 150–1000.

## Shared

- **Series tag** (frame slot `series`, all scenes): JAN SURAKSHA
- **Section labels** (frame slot `section`): s001–s008 OVERVIEW · s009–s027 BASICS · PART 1 · s028–s030 RECAP · s031–s053 PMSBY · PART 2 · s054–s056 RECAP · s057–s073 PMJJBY · PART 3 · s074–s097 PREMIUM · PART 4 · s098–s102 RECAP · s103–s117 ENROLMENT · PART 5 · s118–s121 IPPB · PART 6 · s122–s123 RECAP · s124–s126 BOTH SCHEMES · PART 7 · s127–s133 RECAP · s134–s135 CLOSE.
- **scheme-stamp-card** (new prop, 720×520): postal-red card with a perforated stamp edge, a white round icon window (r 110) at top centre, blank below for the scheme name (white, Inter 96 px bold) and its Hindi label (pale yellow #fde9a6, 44 px). A yellow band (#f2b705, 14 px) across its foot is drawn by the scene when the voice is on that scheme. Anchors: base, top, icon. Scenes: s001–s003, s011–s013, s016, s031, s057, s124–s126, s134–s135.
- **The recurring pair** (layout, built from scheme-stamp-card): PMSBY card left at translate(190 300), PMJJBY card right at translate(1010 300) (each 720×520, y 300–820), icon in window: **icon-shield-bandage** (PMSBY, label "दुर्घटना बीमा") and **icon-umbrella-family** (PMJJBY, label "जीवन बीमा"). The scheme being spoken gets the yellow foot band (`grow` axis x from left); the other card's band `out`.
- **icon-shield-bandage** (new symbol, 200×200): ink shield, sand fill, a white cross-bandage strip diagonally across; 3 px ink, rounded. Anchors: base. Scenes: pair scenes, s031, s036.
- **icon-umbrella-family** (new symbol, 200×200): red scalloped umbrella (like library icon-umbrella) sheltering three faceless figures (adult, adult, child) in sand and soft yellow; 3 px ink. Anchors: base, top. Scenes: pair scenes, s057, s060.
- **icon-insurance-company** (new symbol, 240×260): flat ink office block, sand walls, rows of small windows, a red shield badge on the front. Anchors: base. Scenes: s016, s021, s024–s027, s119.
- **icon-bank-building** (new symbol, 260×220): flat ink bank: sand pediment with a ₹ sign, four columns, steps. Anchors: base. Scenes: s005, s016, s022, s027, s103, s107.
- **body-part-icons** (new prop, 900×220): five flat ink icons in a row, each its own part: #eye (open eye), #eye-lost (eye with a slate slash), #hand, #leg, #arm-plaster (forearm in a white plaster cast with a sling). 3 px ink, sand/white fills. Anchors: base. Scenes: s037–s047.
- **icon-passbook** (new symbol, 220×160): closed savings passbook, cream cover with red spine, blank label strip for the scene to letter (Bank, POSB, IPPB). Anchors: base. Scenes: s004, s018, s019, s105–s108.
- **icon-postman-bag** (new symbol, 200×200): sand mail bag with red flap and strap, an envelope peeking out. Anchors: base. Scenes: s116, s120.
- Library, reused: **age-track** (s034, s035, s062–s066), **day-calendar** (s067, s072, s073), **calendar-quarters** (s074–s076, s080–s085; letter June–Aug, Sep–Nov, Dec–Feb, Mar–May), **consent-form-sheet** (s112, s113), **person-icons** (s009, s010, s105, s106, s124, s135), **name-plate** (s045–s047, s105, s106), **icon-claim-cheque** (s010, s021, s032, s042), **post-office-building-icon** (s005, s016, s022, s027, s103, s116, s117), **system-screen-icon** (s117, s120), **doorstep-house-icon** (s120).
- Components (as starting points, named in scenes): chapter-title (s001), recap-card (recaps), quote-card (s032–s033), key-term (s043, s066–s067), exam-trap (s023, s061), myth-fact (s052–s053), compare-cards (s021, s092), compare-table (s024, s077), eligibility-card (s103), timeline (s086–s089), step-list (s113–s115).
- Photos (library): `india-post-office-front-cutout` (s005), `postman-delivering-parcel-cutout` (s120). Each scene also works with the drawn icon if a photo is missing.

## Continuity

No character, so no positions to carry; continuity is layout. A scene marked `Continues` keeps every element of the previous scene in place on its first frame (same ids, same positions) and cuts in. A new part opens with a `wipe` (from right); recaps open with `fade`; other fresh scenes `cut`. Header label and series pill never move. Screen direction: time and flow run left to right; PMSBY always left or first, PMJJBY right or second. Colour meanings stay fixed: green = covered/allowed, slate + strike = not covered/wrong, yellow = the item being spoken. Tables hold until their last row is said plus a second; nothing leaves before the cut.

## s118
Continues: no
Section label: IPPB · PART 6
Idea: IPPB offers PMJJBY to eligible savings account customers; voluntary; not a condition for banking. In: wipe from right.
Layout: key-term stamp card left (x 120–760, y 220–700) "IPPB" / "इंडिया पोस्ट पेमेंट्स बैंक"; arrow to PMJJBY scheme-stamp-card (scale 0.6, x 1180–1612, y 220–532); bottom row y 760–960: two chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | IPPB card on screen |
| 1.46 | — | — | grey "eligible savings account customers" `fade` under it |
| 4.16 | — | — | arrow `draw`; PMJJBY card `pop` |
| 7.58 | — | — | chip "Voluntary · अपनी मर्ज़ी" `pop` |
| 9.94 | — | — | slate chip "Banking सेवाओं की शर्त" `fade`, `strike` 11.90 |

## s119
Continues: no
Section label: IPPB · PART 6
Idea: IPPB with PNB MetLife: IPPB = master policyholder, PNB MetLife = insurer. Cut.
Layout: two cards (x 120–900 and 1020–1800, y 240–800): left "IPPB" with post-office-building-icon; right "PNB MetLife India Insurance Company Limited" (Inter 44, three lines) with icon-insurance-company; role pills at each card's foot (y 840–960); ink "साथ" link between cards.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card on screen |
| 1.20 | — | — | right card `slide` from right; link `draw` 4.98 |
| 7.16 | — | — | left pill "Master policyholder" `stamp` |
| 11.26 | — | — | right pill "Insurer" `stamp` |

## s120
Continues: s119
Section label: IPPB · PART 6
Idea: paperless, no medical; Postmen and GDS help at the doorstep. Sub-shots `#roles` 0, `#door` 5.02.
#door: Photo: postman-delivering-parcel-cutout (scale to 560 wide, tilted −2°, paper cut-out with white border and credit) left x 140–700, y 220–900 (or icon-postman-bag + doorstep-house-icon if missing); right doorstep-house-icon (scale 1.2) x 1100–1560; label row y 900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chip strip under the cards: "Paperless" `pop` 0.52 |
| 2.26 | — | — | "No medical" chip `pop` |
| 5.02 | cut | — | #door: house on screen |
| 6.76 | — | — | photo `slide` from left |
| 9.26 | — | — | dashed path photo → door `draw`; label "Postmen और GDS: doorstep पर मदद" `fade` |

