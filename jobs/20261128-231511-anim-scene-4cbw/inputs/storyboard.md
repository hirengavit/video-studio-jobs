# Storyboard: NSC और KVP (Postal Exams · POSB)

## Shared

**Series tag: POSB** (top-right pill on every scene; never animated).
Section labels (top-left, English, change only with the section):
- s001–s007 `INTRODUCTION · NSC AND KVP` · s008–s013 `INTRODUCTION · THE LAW` · s014–s016 `INTRODUCTION · LECTURE MAP`
- s017–s024 `PART 1 · HOW MUCH TO DEPOSIT` · s025–s044 `PART 2 · WHO CAN OPEN` · s045–s048 `RECAP · PARTS 1–2`
- s049–s070 `PART 3 · NSC INTEREST AND MATURITY` · s071–s088 `PART 4 · KVP DOUBLING` · s089–s091 `RECAP · PARTS 3–4`
- s092–s112 `PART 5 · NSC PREMATURE CLOSURE` · s113–s128 `PART 6 · KVP PREMATURE CLOSURE` · s129–s132 `RECAP · PARTS 5–6`
- s133–s152 `PART 7 · PLEDGE` · s153–s175 `PART 8 · TRANSFER, NOMINATION, DEATH` · s176–s178 `RECAP · PARTS 7–8`
- s179–s188 `KEY POINTS` · s189 `CLOSE`

The app draws the header frame (label + pill); scenes keep y 0–150 free and use the area x 100–1820, y 170–1000.

**Recurring looks (drawn in each scene, same every time, not pieces):**
- *Term pair*: English term Inter 700 72–96 px ink, its Hindi translation 44–52 px warm grey #6f6a63 directly under, fading in ~0.5 s after the English lands.
- *Document card*: white #ffffff, 4 px #ead9a8 border, radius 18, 10 px postal-red top edge; exact words in Georgia 46–54 px; source in grey 34 px under the card; Hindi gist in a sand #f3ead6 panel labelled `सार`.
- *Rule table*: white card, postal-red header row with white Inter 40 px heads; rows alternate cream #fbf7ee / white, 84–96 px tall, English/Hindi 40–48 px; the row being read gets a #fde9a6 band (`highlight`), finished rows stay full colour.
- *Wrong / right*: wrong = slate #4b4f58 strike + slate cross in a circle; right = green #2e7d4f tick or pill. Red never means wrong.
- *NSC left, KVP right*: whenever both schemes share a screen, NSC is on the left, KVP on the right (both postal-red headers; KVP carries a small `×2` badge).
- *Rate badge*: every 7.7% / 7.5% / 4% carries `Rates for Oct–Dec 2026 quarter` in grey 34 px beneath.

**Library items reused** (scale stays one number; scenes listed in shared.json):
- `security-certificate` (520×360; base, top): the generic NSC/KVP certificate paper; `NSC` or `KVP` in white on its title band. s002, s033 (photo fallbacks), s051, s073–s076, s143–s144, s156, s189.
- `passbook` (240×320; base, top, grip): the account itself. s021–s022, s038–s041, s133–s134, s144, s153–s157, s163, s169–s172.
- `person-icons` (900×300; base; parts #adult #child #guardian #group): who opens an account. s025–s029, s034–s038, s140–s141.
- `name-plate` (520×170; base, top): a holder, nominee, heir or pledgee without drawing a person; strip turns slate for a deceased holder. s030–s031, s039, s144, s147, s150–s155, s164–s173.
- `bank-office-icon` (400×400; base, top): RBI, banks. s137–s140, s150–s151.
- `icon-govt-building` (300×300; base, top): Central Government, President/Governor, a post office. s010, s051, s137–s140, s153–s160.
- `pda-passbook` (1300×700; base, top): the account record for endorsements. s143, s144, s146.
- `registered-list-sheet` (320×420; base, top): the records list. s157, s158.
- `complaint-form-sheet` (360×480; base, top): any form, its name white on the red band. s036–s037, s051, s074, s111–s113, s134–s136, s148, s155–s166.

**New pieces (made once for the library; 3 px ink, round ends, kit palette):**
- `stamp-edge-card` 640×400 (base, top): postal-red card, perforated stamp edge (white scallops 14 px), #b8403a inner line, blank. Key terms and facts, the key-points board. s001–s007, s049–s050, s072, s085–s086, s092–s094, s133, s152, s174–s175, s179–s189.
- `round-postmark` 420×240 (base, top): ink-red double ring (240 across), blank centre, three wavy cancel lines. Dates and verdicts. s011–s013, s044, s068–s070, s085–s088, s159, s189.
- `recap-envelope` 1500×800 (base, top): white envelope card, soft V flap (#f3ead6 edge), red wax-seal circle r 46 at the V tip, blank rows. s045–s048, s089–s091, s129–s132, s176–s178.
- Icons, each 200×200 (base, top): `icon-padlock` (sand padlock; lock-in) · `icon-court-gavel` (gavel on a sand block) · `icon-memorial-lily` (one white lily, grey stem; a holder's death, calm) · `icon-pledge-shield` (sand shield, keyhole-rupee mark; pledge) · `icon-globe-plane` (globe with a plane arc; NRI) · `icon-wheat-sheaf` (the "Kisan" in KVP) · `icon-office-tower` (companies, trusts, corporations) · `icon-town-hall` (hall with a clock; local authority) · `icon-house-key` (house with a key; housing finance company) · `icon-rupee-coin` (sand coin with ₹; money, principal, fee). Scenes per icon in shared.json.

**Real photos:** library `photo:post-office-counter-scale` (s109, counter checks), `photo:mumbai-gpo-building` (s153, a post office), `photo:braille-book-open-cutout` (s147, a blind depositor). New (materials.json): `nsc-certificate-paper` (s002), `kvp-certificate-paper` (s033), each falling back to the drawn `security-certificate`.

## Continuity

No character in any scene, so no positions or screen direction for a person. The frame (section label, POSB pill) never moves. Within a section, scenes that keep the same card **cut** with `Continues:` and start exactly on the previous scene's last frame; a new idea in the same section enters with `cut` (or `fade` 0.4); a new section enters with `wipe` from the right (0.6), recaps with `fade` (0.5). Time and order read left to right (timelines, tables, deposit → maturity). NSC always on the left, KVP on the right. Long tables are carried across scenes: law card s008–s013 (s010 is a cut-away; s011 rebuilds it), lecture map s014–s016, deposit table s017–s019, account types s027–s029, KVP periods s077–s082, NSC bands s098–s101, NSC table s103–s106, KVP 16-row table s120–s124 (54 s), pledgee table s137–s140, records list s157–s158. Every scene ends on the full layout it built; nothing leaves before the cut.
## s071
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: wipe right 0.6
Idea: KVP opened in Oct–Dec 2026 earns 7.5% a year, compounded annually. Framing: wide, still camera.
Layout: term pair left (KVP 140 px ink at x 160–760, y 330; "किसान विकास पत्र" 52 px grey y 420); quarter chip sand x 160–900, y 520–600; rate badge right: red rounded card x 1100–1720, y 260–620, "7.5%" white 150 px, "सालाना" 44 px under; grey label "Rates for Oct–Dec 2026 quarter" 34 px y 680; term pair "Annual compounding" 56 px / "सालाना चक्रवृद्धि" 44 px at x 1100, y 800–880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "KVP" already drawn (anchor); Hindi fades at 0.50 |
| 0.82 | — | — | quarter chip slides up: "October–December 2026 तिमाही" |
| 7.12 | — | — | rate card pops, "7.5%" counts in; "सालाना" fades 8.54 |
| 8.18 | — | — | rates label fades |
| 9.62 | — | — | "Annual compounding" types; Hindi fades 10.12; hold |

## s072
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: the money doubles in 115 months = 9 years 7 months. Framing: wide, still; the key fact holds.
Layout: piece:stamp-edge-card scale 1.5 (960×600) centred x 960, y 250–850 (white text): "KVP" 64 px top y 340; "×2" 170 px y 520; "115 months" 72 px y 640; "115 महीने" 44 px pale yellow y 700. Below card y 900–970: "= 9 साल 7 महीने" ink 64 px, centred.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card on screen with "KVP" (anchor) |
| 0.78 | — | — | "×2" stamps in (दोगुना) |
| 1.92 | — | — | "115 months" types; "115 महीने" fades 2.40 |
| 4.80 | — | — | "115" pulses once |
| 6.28 | — | — | "= 9 साल" fades in under the card |
| 7.46 | — | — | "7 महीने" joins (words); hold to cut |

## s073
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: example, ₹25,000 deposited this quarter becomes ₹50,000 at maturity after 115 months. Framing: wide, still.
Layout: heading "उदाहरण" red 56 px x 160, y 230; chip "Oct–Dec 2026 तिमाही" sand x 420–960, y 190–260. Left: piece:security-certificate scale 0.75 (390×270) x 160–550, y 330–600, "KVP" on its band; "₹25,000" 80 px under it y 700, "जमा" grey 44 px y 760. Arrow ink 4 px y 470 from x 620 to 1240, "115 महीने" 52 px above it y 430. Right: "₹50,000" 110 px ink x 1300–1780, y 500; term pair "Maturity" 48 px / "परिपक्वता" 36 px y 580–630. Lower band y 800–1000 kept for s074.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "उदाहरण" heading + certificate on screen |
| 1.26 | — | — | quarter chip pops |
| 2.82 | — | — | "₹25,000" pops; "जमा" fades 3.30 |
| 4.96 | — | — | arrow draws (dur 1.0); "115 महीने" types |
| 6.80 | — | — | "Maturity / परिपक्वता" fades in at right |
| 8.38 | — | — | "₹50,000" pops; hold |

