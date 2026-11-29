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
## s087
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: after maturity KVP follows NSC's rule: an unclosed matured account earns 4% on the eligible balance till closure. Framing: wide, still.
Layout: top: two red chips "NSC" (x 360–700) "=" "KVP" with ×2 badge (x 1100–1440), y 210–330; caption "maturity के बाद · एक ही नियम" 44 px y 400. Line y 580: solid x 200–1000 to maturity tick (label "maturity" 44 px above), then dashed x 1000–1700 labelled "बंद नहीं हुआ · closure तक" 40 px y 640. piece:round-postmark scale 1 (420×240) x 1240–1660, y 700–940, "4%" 80 px in ring; "Rates for Oct–Dec 2026 quarter" 34 px grey y 975.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | solid line + maturity tick on screen |
| 1.40 | — | — | "KVP" chip pops (right) |
| 2.74 | — | — | "NSC" chip pops (left), "=" fades; caption 3.52 |
| 4.82 | — | — | dashed line draws; label fades 7.38 |
| 9.24 | — | — | postmark stamps "4%"; rates label 9.88; hold |

## s088
Continues: s087
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: 4% is the Post Office Savings Account rate; a depositor who later became NRI gets no interest after maturity. Framing: wide, still; sub-shots.
Layout: shot #posa = s087 layout plus term pair "Post Office Savings Account" 48 px / "डाकघर बचत खाता" 40 px at x 200–1180, y 780–880. Shot #nri: piece:icon-globe-plane scale 1.4 (280) x 260–540, y 330–610; term pair "NRI" 96 px / "अनिवासी भारतीय" 48 px x 620, y 420–500; "बाद में NRI बना depositor" 44 px y 600; line "maturity के बाद: कोई ब्याज नहीं" 56 px x 260, y 800.
Sub-shots: [[0, '#posa'], [2.42, '#nri']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #posa: term pair types; Hindi 0.50 |
| 2.42 | — | — | cut to #nri: globe icon on screen |
| 3.54 | — | — | "NRI" pops; Hindi fades 4.00; depositor line 4.46 |
| 5.60 | — | — | "maturity के बाद:" words in |
| 6.90 | — | — | "कोई ब्याज नहीं" fades; underline 8.12; hold |

## s089
Continues: no
Section label: RECAP · PARTS 3–4
Transition: fade 0.5
Idea: recap envelope, five keywords ticking green as said. Framing: wide, still; held to s091.
Component: recap-card — 5 rows instead of 3–4, built on the envelope piece; seal "5".
Layout: piece:recap-envelope scale 1 (1500×800) x 210–1710, y 190–990. Flap: "RECAP · दोहराव" amber caps 36 px, title "Part 3–4" red 52 px. Rows y 440–940, 100 px each, term x 300 (English bold 46 px, Hindi 34 px under), pill x 1150–1560, tick x 1610: 1 "NSC · 5 years" / "जमा से 5 साल"; 2 "7.7%" / "सालाना compounding" (+ "· पहले 4 साल reinvest माना"), pill "Rates for Oct–Dec 2026 quarter"; 3 "Form-2" / "maturity पर payment"; 4 "KVP · 115 months" / "खुलने वाली तिमाही का period", pill "7.5% · ×2"; 5 "30 months ≠ ×2" / "lock-in 30 महीने · दोगुना maturity पर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap title + seal (anchor) |
| 6.00 | — | — | row 1 "NSC" types |
| 8.74 | — | — | "· 5 years" + Hindi fade; green tick 9.04 |
| 10.46 | — | — | row 2 "7.7%" pops; rates pill 11.24 |

