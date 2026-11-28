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
## s170
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: running the account after death: up to 3 surviving nominees or legal heirs can keep it going. Framing: wide, still.
Layout: heading y 180–260 x 140–1780. Left x 140–700: `piece:passbook` scale 1.4 at x 260–596, y 320–768; pill y 830–920. Right x 780–1780: term pair y 300–440; three `piece:name-plate` (scale 0.8) at x 780–1196, y 480 / 640 / 800; big "3" (Inter 900 220, red) x 1360–1700, y 520–800, "ज़्यादा से ज़्यादा" (40) above at y 480.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | passbook on screen; heading "Death के बाद खाता चलाना" (Hindi 56) writes by words |
| 2.46 | — | — | term pair "Nominees / legal heirs" (Inter 700 72); 2.96 "नामांकित / क़ानूनी वारिस" (44 grey) |
| 4.72 | — | — | "ज़्यादा से ज़्यादा" fades in |
| 6.22 | — | — | "3" counts 1→3; three plates pop (stagger 0.15) |
| 8.48 | — | — | green pill "खाता चालू रख सकते हैं" pops; passbook pulses |

## s171
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: two branches: kept running → maturity amount on scheme terms; not kept → the account closes, paid by NSC's or KVP's premature-closure rule. Framing: wide, still.
Layout: `piece:passbook` scale 0.9 centre x 852–1068, y 180–468; two branch lines down to cards; left card x 140–920, right card x 1000–1780, both y 520–880 (postal-red header bands); strip y 900–990 left free for s172.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | passbook; left branch draws; left card header "खाता चालू रखा" |
| 0.32 | — | — | row "Maturity पर scheme की रकम" (Hindi 44) |
| 3.44 | — | — | "scheme की शर्तों के साथ" (36 grey) |
| 5.22 | — | — | right branch draws; header "खाता चालू नहीं रखा" |
| 7.50 | — | — | "खाता बंद" row pops |
| 9.70 | — | — | chip "NSC" (left), 11.42 chip "KVP" (right) |
| 13.08 | — | — | term pair "Premature closure" (Inter 700 48), "समय से पहले खाता बंद करना" (36 grey) at 13.58; "वाले नियम से" (36) at 15.04 |

## s172
Continues: s171
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: death allows closure, but the full future maturity amount isn't paid at once; then the question: 1 or 2 holders of a joint account die? Framing: wide, still.
Layout: shot #branches as s171, wrong line in the strip y 900–990. Shot #joint (8.44–): question y 190–280; three `piece:name-plate` (scale 0.65, 338×111) at x 160, 791, 1422, y 340–451.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | branches layout |
| 1.08 | — | — | #fde9a6 band behind "Premature closure" in the right card |
| 3.54 | — | — | strip line "पूरी future maturity वाली रकम तुरंत" (Hindi 44) writes |
| 6.98 | — | — | slate strike on it + slate cross in a circle |
| 8.44 | cut to #joint | — | plates "Joint holder" ×3; question "Joint खाते में 1 या 2 holders की death?" writes by words |
| 9.64 | — | — | plate 1 strip turns slate |
| 10.36 | — | — | plate 2 strip turns slate (dashed outline, "या" grey 36 between 1 and 2) |

