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

## s003
Continues: s002
Section label: OVERVIEW
Idea: PMSBY covers accidental death + set permanent disability; PMJJBY covers death from any cause (life cover). Camera stays at 1.04.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.04 | — | PMSBY line extends: "+ तय स्थायी दिव्यांगता" `fade` at 1.54 under the first line |
| 2.98 | — | — | PMSBY label "दुर्घटना बीमा" `fade` in card |
| 3.98 | — | — | PMSBY band `out`, PMJJBY band `grow`; icon-umbrella-family `pop` |
| 6.60 | — | — | under PMJJBY card: "किसी भी कारण से मृत्यु" `fade`; label "जीवन बीमा" `fade` at 8.30 |

## s004
Continues: s003
Section label: OVERVIEW
Idea: both are 1-year covers renewed yearly; premium auto-debited. Two sub-shots.
Sub-shots: `#pair` at 0 (as s003), `#facts` at 1.66.
Layout of #facts: two cards side by side, y 260–880. Left (x 140–900): a round loop arrow (r 200) around "1 साल" (Inter 120 px); a small "renew" pill on the arrow's head. Right (x 1020–1780): icon-passbook (scale 1.6) with a ₹ coin travelling on a dashed arrow to a stamp chip "Premium"; key term "Auto-debit" / "खाते से स्वतः कटौती" under it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.04 | — | "जीवन बीमा" label `highlight` |
| 1.66 | wide (cut) | — | #facts: left card frame present |
| 2.58 | — | — | "1 साल" `pop` |
| 5.28 | — | — | loop arrow `draw` (1.0 s), "renew" pill `pop` at 5.64 |
| 6.92 | — | — | right card: passbook `pop`, "Premium" chip `pop` 7.56 |
| 8.44 | — | — | dashed arrow `draw`; "Auto-debit" term `fade`, Hindi beneath 8.9 |

## s005
Continues: s004
Section label: OVERVIEW
Idea: premium is debited; both come through participating banks and post offices; the lecture has seven parts. Sub-shots: `#facts` at 0, `#where` at 1.28, `#map` at 6.85.
#where: icon-bank-building (scale 1.6) left at x 520, Photo: india-post-office-front-cutout as a paper cut-out (white border, tilt −2°, 640 wide) right at x 1360, y 330–760; captions "Participating banks" and "Post offices / डाकघर" under each. (If no photo: post-office-building-icon.)
#map: seven numbered stamp tiles in two columns (1–4 left x 140–900, 5–7 right x 1020–1780), rows 170 tall from y 220; each tile a small red number square + an empty label row.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Auto-debit" term `pulse` |
| 1.28 | cut | — | #where: heading "दोनों मिलती हैं" (ink 52 px) at y 220 |
| 2.36 | — | — | bank icon `pop`, caption `fade` 2.82 |
| 4.14 | — | — | photo `slide` up, caption `fade` 4.58 |
| 6.85 | cut | — | #map: heading "इस lecture के 7 हिस्से" at y 180 |
| 7.71 | — | — | number squares 1–7 `pop` stagger 0.08 |

