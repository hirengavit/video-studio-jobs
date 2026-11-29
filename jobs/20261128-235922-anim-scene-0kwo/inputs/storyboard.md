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
## s155
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: for an office transfer the depositor gives Form-5 of the General Rules, GSPR Form-5. Framing: wide, still.
Layout: left: `piece:complaint-form-sheet` scale 1.3 at x 200–668, y 300–924 (keeps this place in s156). Right column x 820–1780: name-plate "Depositor" (y 210–363), line "General Rules" (y 420–520), term pair "GSPR Form-5" (y 600–800).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | name-plate with "Depositor" (Inter 700 48), "जमाकर्ता" (36 grey) beneath |
| 0.74 | — | — | "General Rules" (Inter 700 56) types; 1.24 "सामान्य नियम" (40 grey) fades in |
| 2.00 | — | — | form slides in from left; band writes "Form-5" in white |
| 4.68 | — | — | band text swaps to "GSPR Form-5"; term pair "GSPR Form-5" (Inter 700 92) writes on the right |
| 5.18 | — | — | "General Rules का फ़ॉर्म-5" (40 grey) fades in |
| 6.84 | — | — | yellow underline draws under "Form-5" (the screen's one annotation) |

## s156
Continues: s155
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: with the form go the original passbook or savings certificate and the fee (₹100 + tax); then where the application may be given: the old office or the new one. Framing: wide, still.
Layout: shot #withform (0–8.34): the GSPR Form-5 sheet stays left; the right column now holds heading "साथ में" (Hindi 48, red) at y 220 and rows at y 300 / 500 / 700 (x 820–1780). Shot #offices (8.34–): `piece:icon-govt-building` A x 220–580 and B x 1340–1700 (scale 1.2, y 380–740), labels y 780; small form (scale 0.45, band "GSPR Form-5") centre x 880–1040, y 200–420; passbook (scale 0.5) at A's base.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | form left; heading "साथ में" already on the right |
| 0.82 | — | — | row 1: `piece:passbook` (scale 0.55) + "Original passbook" (Inter 700 48) |
| 2.28 | — | — | "या" (grey 40); row 2: `piece:security-certificate` (scale 0.4) + "Savings certificate" |
| 4.34 | — | — | row 3: `piece:icon-rupee-coin` (scale 0.5) + term pair "Fee" / "शुल्क" |
| 5.48 | — | — | pill "₹100" counts up; 6.96 "+ लागू tax" pill pops beside |
| 8.34 | cut to #offices | — | building A, label "पुराना office"; small form above centre |
| 9.66 | — | — | form moves over A; green tick pops at A |
| 12.38 | — | — | building B pops, label "नया office"; green tick pops at B |

## s157
Continues: s156
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: if the new office gets it, it sends the request to the office holding the account; then the old office sends seven things as records go from one Government Savings Bank to another. Framing: wide, still.
Layout: shot #offices as s156. Shot #records (8.45–): left column x 120–600: term pair "Government / Savings / Bank" (Inter 700 72, three lines, y 190–430), "सरकारी बचत बैंक" (44) y 450–500; `piece:registered-list-sheet` x 200–520, y 540–960, band "Records". Right: white list card x 680–1800, y 180–1000: red header (90 px) "Records · 7 चीज़ें", 7 rows × 104 px, each a number badge + English (Inter 700 44) with Hindi (32 grey) beneath.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | offices on screen; 0.72 "जहाँ खाता ले जाना है" (36 grey) under B |
| 2.14 | — | — | form moves to B; B pulses |
| 4.40 | — | — | dashed arrow draws B→A, label "request" (Inter 44); 5.76 form moves along it to A |
| 7.28 | — | — | passbook at A pulses |
| 8.45 | cut to #records | — | registered-list sheet, band "Records" |
| 9.31 | — | — | term pair writes; Hindi fades in 0.5 s later |
| 12.33 | — | — | label under sheet "पुराना office भेजता है" (40), arrow draws sheet→card edge |
| 13.11 | — | — | list card grows; header "7" counts |
| 13.65 | — | — | rows 1–4 type in (stagger 0.15): Account opening form · खाता खोलने का फ़ॉर्म; Specimen signatures · नमूना हस्ताक्षर; Nomination details · नामांकन का विवरण; Identity documents · पहचान के दस्तावेज़ |

