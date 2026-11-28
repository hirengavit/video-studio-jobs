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
## s001
Continues: no
Section label: INTRODUCTION · NSC AND KVP
Transition: cut
Idea: the two schemes as two big postal-red stamps, already up: the hook. Framing: wide, slow push-in 1→1.04 (s002 starts fresh).
Layout: `piece:stamp-edge-card` ×1.25 (800×500): NSC x 120–920, KVP x 1000–1800, y 230–730; inside white Inter 700 160 "NSC" / "KVP". Under each (y 800 / 865): English full name 52 bold ink, Hindi 44 grey: "राष्ट्रीय बचत पत्र", "किसान विकास पत्र". KVP `×2` badge (cream circle r 60, ink 52) at the card's top-right corner.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | push-in to 1.04 over 9.4 s | — | both stamp cards with NSC, KVP already on |
| 1.16 | — | — | words "National Savings Certificate" under NSC; Hindi fades 1.66 |
| 4.06 | — | — | words "Kisan Vikas Patra" under KVP; Hindi fades 4.56 |
| 6.46 | — | — | pulse NSC card |
| 8.40 | — | — | pulse KVP card; pop ×2 badge |

## s002
Continues: no
Section label: INTRODUCTION · NSC AND KVP
Transition: cut
Idea: NSC's full name next to the real certificate; both are government small savings schemes. Framing: wide, still.
Layout: left photo cut-out x 140–900, y 210–760, tilted −2°. Right x 980–1800: "NSC" red Inter 700 120 (y 320); "National Savings / Certificates" 2 lines, 60 bold ink (y 430–500); "(VIII Issue)" 60 bold (y 590); Hindi "राष्ट्रीय बचत पत्र" 44 grey (y 660). Bottom sand band x 120–1800, y 820–980.
Photo: nsc-certificate-paper — paper cut-out, white border, soft shadow; fallback `piece:security-certificate` ×1.4 with "NSC" in its band.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | certificate photo and "NSC" on |
| 2.16 | — | — | type "National Savings Certificates"; Hindi fades 2.9 |
| 4.66 | — | — | pop "(VIII Issue)"; highlight it |
| 5.98 | — | — | sand band fades with "दोनों" and NSC · KVP mini pills |
| 7.02 | — | — | words "सरकारी small savings schemes" (Hindi 48) in the band |

## s003
Continues: no
Section label: INTRODUCTION · NSC AND KVP
Transition: cut
Idea: literal flow, left to right: money in → time → fixed amount out. Framing: wide.
Layout: left x 140–560: term "Depositor" 72 bold, "जमाकर्ता" 44 grey under (y 260–330); `piece:icon-rupee-coin` (y 380–580) and "पैसा जमा" Hindi 48 (y 650). Ink arrow x 620–1280, y 480, label "investment mature होने पर" 44 above it. Right x 1340–1780: three `piece:icon-rupee-coin` stacked (×0.8), label "scheme में तय रकम" 48. Bottom sand strip x 120–1800, y 820–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | "Depositor" pair on (Hindi already under) |
| 1.00 | — | — | pop coin; fade "पैसा जमा" |
| 2.80 | — | — | draw arrow; words "investment mature होने पर" 3.36 |
| 5.76 | — | — | pop coin stack (stagger 0.12); fade "scheme में तय रकम" 5.98 |
| 7.47 | — | — | strip fades: "4 शब्द · पूरे lecture में" (Hindi 52) |

## s004
Continues: no
Section label: INTRODUCTION · NSC AND KVP
Transition: cut
Idea: the four words, one stamp card each, in a 2×2 grid; meaning beside each in Hindi. Framing: wide, still.
Layout: heading "4 शब्द" Hindi 56 ink, y 230. Four dashed ink-grey slots. `piece:stamp-edge-card` ×0.85 (544×340): TL x 110–654 / y 290–630; TR x 990–1534; BL, BR at y 650–990. Inside: English term white Inter 700 68, Hindi pale yellow #fde9a6 44 under. Meaning in Hindi 40 ink to each card's right (x 680–930 / 1560–1810). TL Principal/मूलधन · "जमा किया पैसा"; TR Interest/ब्याज · "उस पर कमाई"; BL Maturity; BR Premature closure.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading and four dashed slots on |
| 1.36 | — | — | fade meaning "जमा किया पैसा" beside TL slot |
| 3.02 | — | — | pop TL "Principal"; "मूलधन" fades 3.5 |
| 4.92 | — | — | fade "उस पर कमाई" beside TR |
| 5.76 | — | — | pop TR "Interest"; "ब्याज" fades 6.26 |
| 7.98 | — | — | fade "अवधि पूरी होना" beside BL |

## s005
Continues: s004
Section label: INTRODUCTION · NSC AND KVP
Transition: cut
Idea: the last two words fill the grid; then "the whole picture in two lines". Framing: same wide.
Layout: as s004. BL: "Maturity" / "परिपक्वता". BR: "Premature closure" (2 lines, 60) / "समय से पहले खाता बंद करना" (40, 2 lines); meaning beside BR: "तारीख से पहले".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | grid as s004 end; pop BL "Maturity"; "परिपक्वता" fades 0.5 |
| 1.68 | — | — | fade "तारीख से पहले" beside BR slot |
| 4.62 | — | — | pop BR "Premature closure"; Hindi fades 5.1 |
| 6.34 | — | — | swap heading "4 शब्द" → "पूरी तस्वीर: 2 lines में" |

## s006
Continues: no
Section label: INTRODUCTION · NSC AND KVP
Transition: cut
Idea: the two lines: NSC = 5 years from deposit; KVP = doubles at maturity. NSC left, KVP right. Framing: wide.
Layout: `piece:stamp-edge-card` ×1.25 (800×500): NSC x 120–920, KVP x 1000–1800, y 230–730. Inside, white: name Inter 700 110 (y +130); line 2 Inter 700 72 (y +270); Hindi #fde9a6 44 (y +360). NSC: "5 years" / "जमा से 5 साल". KVP: "×2" (room for "115 months" in s007) / "maturity पर दोगुना". Under NSC card (y 800): "जमा की तारीख से" Hindi 44 grey.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | NSC card with "NSC" on |
| 2.02 | — | — | fade "जमा की तारीख से" under NSC |
| 3.84 | — | — | pop "5 years"; Hindi fades 4.3 |
| 4.82 | — | — | slide KVP card from right with "KVP" |
| 8.42 | — | — | stamp "×2"; "maturity पर दोगुना" fades 8.9 |

## s007
Continues: s006
Section label: INTRODUCTION · NSC AND KVP
Transition: cut
Idea: for the Oct–Dec 2026 quarter, KVP doubles in 115 months. Framing: same wide.
Layout: as s006. Under KVP card (y 800): grey pill "October–December 2026 तिमाही में खुले" (44). Inside KVP, beside "×2": "· 115 months" Inter 700 72; Hindi line swaps to "115 महीने में दोगुना".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | both cards as s006 end; words quarter pill under KVP |
| 3.74 | — | — | highlight band behind KVP card's name |
| 5.56 | — | — | pop "115 months" |
| 6.26 | — | — | swap Hindi line → "115 महीने में दोगुना" |
| 7.34 | — | — | pulse "×2" |

## s008
Continues: no
Section label: INTRODUCTION · THE LAW
Transition: wipe right 0.6
Idea: the law card: rules come from three places, all three rows shown when the voice says "screen पर". Framing: wide, still.
Layout: title "कानून, छोटे में" Hindi 52, y 230. Rule table x 120–1800, y 290–870: red header (y 290–360) "नियम कहाँ से" · "कब से" (white 40). Rows 170 tall: red number badge r 40 at x 190; English 44 bold x 260–1400 (2 lines max), Hindi role 36 grey under; date column x 1420–1780 (empty till s011/s012). Row 1 "Government Savings Promotion Act, 1873" / "अधिनियम". Row 2 "Government Savings Promotion / General Rules, 2018" / "सामान्य नियम". Row 3 "NSC (VIII Issue) Scheme, 2019 / Kisan Vikas Patra Scheme, 2019" / "दोनों schemes की notifications". Sand note strip y 900–990 kept free.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | title and empty table with header on |
| 3.02 | — | — | pop badges 1 2 3 (stagger 0.12) |
| 4.66 | — | — | reveal all three rows' text (stagger 0.15) |
| 5.52 | — | — | highlight row 1 (#fde9a6 band) |

## s009
Continues: s008
Section label: INTRODUCTION · THE LAW
Transition: cut
Idea: the band moves to the General Rules, then to the scheme notifications and their amendments. Framing: same.
Layout: as s008. Small sand tag "+ संशोधन" (Hindi 40) at row 3's right end, inside the text column.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | law card as s008 end; band moves to row 2 (row 1 stays full colour) |
| 5.50 | — | — | band moves to row 3 |
| 8.52 | — | — | pop "+ संशोधन" tag on row 3 |

## s010
Continues: no
Section label: INTRODUCTION · THE LAW
Transition: cut
Idea: Section 3A gives the Central Government the power to make, change or close schemes. Framing: wide; push-in 1→1.05 on the gist (s011 starts fresh, wide).
Layout: document card x 120–1800, y 200–720 (white, #ead9a8 border, 10 px red top edge): Georgia "Section 3A" 96 (y 360), "Government Savings Promotion Act, 1873" Georgia 52 (y 460); `piece:icon-govt-building` (300) at x 1420–1720 inside the card, "Central Government" 44 bold under it. Source in grey 34 below the card. Sand panel y 760–980: label "सार" red 40, gist Hindi 48 "Central Government schemes बना, बदल या बंद कर सकती है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | push-in to 1.05 over 9.8 s | — | card with the Act line on |
| 1.02 | — | — | stamp "Section 3A"; highlight it 1.5 |
| 2.50 | — | — | draw building; "Central Government" fades 3.6 |
| 4.46 | — | — | fade सार panel with gist |
| 5.06 | — | — | highlight words "बना" |
| 6.02 | — | — | highlight words "बदल" |
| 7.64 | — | — | highlight words "बंद" |

## s011
Continues: no
Section label: INTRODUCTION · THE LAW
Transition: cut
Idea: back to the law card (rebuild s009's final state exactly): the General Rules apply from 5 October 2018; older transactions keep their own rules. Framing: wide, still.
Layout: as s008/s009 (band on row 2). `piece:round-postmark` ×0.8 in row 2's date column (ring centre x 1540), "5 Oct / 2018" Inter 700 44 in its ring, ink-red. Sand note strip y 900–990: Hindi 44.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | law card on, band on row 2 |
| 1.18 | — | — | stamp postmark "5 Oct 2018" in row 2 |
| 3.74 | — | — | fade "से लागू" (Hindi 36 grey) under the postmark |
| 4.94 | — | — | fade note strip: "उससे पहले के लेन-देन:" |
| 7.92 | — | — | words "उन पर लागू नियम ही" join the strip line |

## s012
Continues: s011
Section label: INTRODUCTION · THE LAW
Transition: cut
Idea: each account follows the rules that apply to it; both scheme notifications share one date, 12 December 2019. Framing: same.
Layout: as s011. Second `piece:round-postmark` ×0.8 in row 3's date column, "12 Dec / 2019".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | law card and strip as s011 end |
| 0.38 | — | — | swap strip text → "हर खाते पर, उसी के लिए लागू नियम" |
| 3.67 | — | — | band moves to row 3 |
| 6.29 | — | — | stamp postmark "12 Dec 2019" in row 3 |

## s013
Continues: s012
Section label: INTRODUCTION · THE LAW
Transition: cut
Idea: the two notifications named, one after the other, on row 3. Framing: same, slight push-in 1→1.04 toward row 3 (`on: row 3`, card edges stay in frame; s014 starts fresh).
Layout: as s012.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | push-in to 1.04 on row 3 | — | law card as s012 end; highlight "NSC (VIII Issue) Scheme, 2019" |
| 2.56 | — | — | pulse row 3 badge |
| 5.20 | — | — | highlight "Kisan Vikas Patra Scheme, 2019" |

## s014
Continues: no
Section label: INTRODUCTION · LECTURE MAP
Transition: wipe right 0.6
Idea: what the schemes decide (four chips), then the lecture map: 8 parts in 4 groups, all shown on "screen पर". Framing: wide, still.
Layout: chips row y 175–285, x 420–1800: Deposit/जमा · Maturity/परिपक्वता · Pledge/गिरवी · Premature closure/समय से पहले बंद (English 44 bold, Hindi 32 under, cream chips, ink 3 px). Label x 110–390: "इन्हीं schemes / से तय" Hindi 36. Map y 320–990: columns x 110–410, 430–810, 830–1390, 1410–1810; red group headers (y 320–400, Hindi white 44): खाता · बढ़त · बीच में पैसा · आख़िर में. White cells with red number badge: 1 कितना जमा · 2 कौन खोले | 3 NSC ब्याज · 4 KVP doubling/दोगुना | 5 NSC premature closure · 6 KVP premature closure · 7 Pledge/गिरवी | 8 Transfer, nomination, death (Hindi under, 34).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | pop "Deposit" chip |
| 0.78 | — | — | pop "Maturity" |
| 1.74 | — | — | pop "Pledge" |
| 2.80 | — | — | pop "Premature closure" |
| 5.06 | — | — | fade label "इन्हीं schemes से तय" |
| 8.42 | — | — | fade all 8 cells (stagger 0.08); chips go grey |
| 10.22 | — | — | reveal 4 group headers (stagger 0.15) |

## s015
Continues: s014
Section label: INTRODUCTION · LECTURE MAP
Transition: cut
Idea: the band walks the first two groups: खाता (1, 2), then बढ़त (3, 4). Framing: same.
Layout: as s014. Read cell = #fde9a6 band; finished cells stay full colour.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | map as s014 end |
| 0.40 | — | — | pulse header "खाता" |
| 1.00 | — | — | highlight cell 1 |
| 2.42 | — | — | highlight cell 2 |
| 3.72 | — | — | pulse header "बढ़त" |
| 4.72 | — | — | highlight cell 3 |
| 6.64 | — | — | highlight cell 4 |

## s016
Continues: s015
Section label: INTRODUCTION · LECTURE MAP
Transition: cut
Idea: the band walks बीच में पैसा (5, 6, 7) and आख़िर में (8). Framing: same.
Layout: as s014.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | map as s015 end |
| 0.32 | — | — | pulse header "बीच में पैसा" |
| 2.40 | — | — | highlight cells 5 and 6 together |
| 4.44 | — | — | highlight cell 7 |
| 5.78 | — | — | pulse header "आख़िर में" |
| 6.34 | — | — | highlight cell 8 |

## s017
Continues: no
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: wipe right 0.6
Idea: same rules for NSC and KVP; the five-rule deposit table, all rows up on "table screen पर". Framing: wide, still.
Layout: top row y 180–290: title "कितना जमा, कितने खाते" Hindi 52 x 120; pills x 1100–1800: NSC (red) · "=" · KVP (red) · "एक जैसे" Hindi 40. Rule table x 120–1800, y 320–990: red header (y 320–400) "नियम" · "NSC और KVP, दोनों". 5 rows ×118: English 44 bold, Hindi 34 under; value 52 bold right column (x 1250–1760). Rows: Minimum deposit/कम से कम जमा · ₹1,000 | Deposit multiples/जमा के गुणज · ₹100 के multiples | Maximum in an account/एक खाते में ज़्यादा से ज़्यादा · कोई सीमा नहीं | Maximum total per individual/एक व्यक्ति का कुल · कोई सीमा नहीं | Number of accounts/खातों की संख्या · कितने भी.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | title on |
| 0.59 | — | — | pop NSC pill |
| 1.88 | — | — | pop KVP pill |
| 3.85 | — | — | fade "=" and "एक जैसे" |
| 6.09 | — | — | table fades; rows reveal (stagger 0.12) |
| 7.50 | — | — | highlight row 1 |

## s018
Continues: s017
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: cut
Idea: the band reads rows 1–3. Framing: same.
Layout: as s017.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | table as s017 end; pulse "₹1,000" |
| 2.07 | — | — | band moves to row 2; pulse "₹100" |
| 4.41 | — | — | band moves to row 3 |
| 6.83 | — | — | pulse "कोई सीमा नहीं" in row 3 |

## s019
Continues: s018
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: cut
Idea: rows 4–5; then rows 1 and 2 light together, the two rules the amount check uses. Framing: same.
Layout: as s017.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | table as s018 end; band moves to row 4 |
| 2.19 | — | — | pulse "कोई सीमा नहीं" in row 4 |
| 3.89 | — | — | band moves to row 5; pulse "कितने भी" 4.89 |
| 6.30 | — | — | bands on rows 1 and 2 together; rows 3–5 go grey |

## s020
Continues: no
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: cut
Idea: the amount check: five amounts tested against the two rules. Framing: wide, still.
Layout: rule strip (sand) x 120–1800, y 180–280: "Minimum ₹1,000" · "Multiples ₹100" (Inter 700 48). Five white amount cards 300×260, x 120–1800 (gaps 35), y 340–600: amount Inter 700 64. Under each (y 640–740): green tick pill or slate cross in a circle. Reasons Hindi 36, y 790–960 (2 lines max).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | strip on; pop "₹1,000" card |
| 1.04 | — | — | pop "₹1,100" |
| 2.78 | — | — | pop "₹2,500" |
| 3.72 | — | — | pop three green tick pills (stagger 0.12) |
| 4.30 | — | — | pop "₹950" |
| 5.82 | — | — | slate cross pops; strike "₹950" (slate) |
| 7.50 | — | — | fade "minimum से कम"; highlight "Minimum ₹1,000" in strip |

## s021
Continues: s020
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: cut
Idea: ₹1,050 fails the ₹100 rule; then (sub-shot) each purchase is separate, with its own dates. Framing: wide.
Layout: shot #check = s020 layout. Shot #each: heading "हर खरीद अलग" Hindi 52, y 220; three `piece:passbook` ×0.9 centred x 408, 968, 1528, y 270–560, label panels "1" "2" "3" ink 64; under each a white card 460×280 (y 620–900): "Deposit date / जमा की तारीख" then "Maturity date / परिपक्वता की तारीख" (English 44 bold, Hindi 34), each with a dotted blank line.
Shots: [[0, '#check'], [7.67, '#each']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | check as s020 end |
| 0.68 | — | — | pop "₹1,050" |
| 2.00 | — | — | slate cross; strike "₹1,050" |
| 5.40 | — | — | fade "₹100 का multiple नहीं"; strip highlight moves to "Multiples ₹100" |
| 7.67 | — | — | cut to #each: heading on; passbooks pop (stagger 0.15) |
| 10.55 | — | — | white cards fade with "Deposit date" rows (stagger 0.1) |

## s022
Continues: s021
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: cut
Idea: each purchase's own maturity date; then the part's trap: ₹1,50,000 is a tax-deduction limit. Framing: wide.
Layout: #each as s021 end. #trap: red banner x 120–1800, y 180–320, yellow warning triangle (drawn) + "परीक्षा का जाल" Hindi 56 #fde9a6. Left white card x 120–940, y 360–720: NSC pill; "tax deduction" 56 bold / "कर कटौती" 40 grey; "₹1,50,000" Inter 700 96; "tax की सीमा" Hindi 44 with green tick. Right card x 980–1800 (s023) and option strip y 760–980 (s023) kept free.
Shots: [[0, '#each'], [2.74, '#trap']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #each as s021 end |
| 0.98 | — | — | fade "Maturity date" rows on all three cards (stagger 0.1) |
| 2.74 | — | — | cut to #trap: reveal banner from left |
| 4.34 | — | — | pop left card with NSC pill |
| 5.10 | — | — | "tax deduction" fades; Hindi 5.6 |
| 7.70 | — | — | stamp "₹1,50,000" |
| 10.56 | — | — | fade "tax की सीमा" + green tick |

## s023
Continues: s022
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: cut
Idea: not an investment limit; an option saying "NSC max ₹1,50,000 deposit" is wrong. Framing: same.
Layout: as s022 #trap. Right card x 980–1800, y 360–720: "निवेश" Hindi 56 bold (y 450), "की सीमा नहीं" Hindi 48 (y 530); room for s024's pill y 600–690. Option strip (white, ink 3 px) x 120–1800, y 760–980: pill "Option / विकल्प" left, text Hindi 44 "NSC में ज़्यादा से ज़्यादा ₹1,50,000 जमा हो सकता है"; slate cross circle at right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | trap as s022 end; slide right card in with "निवेश" |
| 0.62 | — | — | fade "की सीमा नहीं" |
| 1.34 | — | — | slide option strip up with its pill |
| 2.90 | — | — | words option text |
| 6.00 | — | — | highlight "₹1,50,000" in option |
| 8.46 | — | — | strike option text (slate); pop slate cross |

## s024
Continues: s023
Section label: PART 1 · HOW MUCH TO DEPOSIT
Transition: cut
Idea: the right answer: no upper investment limit in NSC or KVP. Framing: same.
Layout: as s023. Green pill x 1020–1760, y 600–690 inside the right card: "NSC, KVP: कोई ऊपरी सीमा नहीं" white Hindi 40, tick at left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | trap screen as s023 end; pop green pill (empty, tick) |
| 0.20 | — | — | words pill text (gap 0.3, lands by 3.6) |
| 2.78 | — | — | underline "ऊपरी" in the pill (white) |
## s025
Continues: no
Section label: PART 2 · WHO CAN OPEN
Transition: wipe right 0.6
Idea: The rules for who can open are the same for both; first: a resident citizen who is an adult. A "who can open" board starts. Framing: wide, static.
Layout: top strip y 190–290: red pills `NSC` (x 560) `=` `KVP` (x 1360), Hindi `पात्रता एक जैसी` 44 px under them (y 330). Row card 1 (white, ink 3 px, x 160–1760, y 380–560): piece:person-icons #adult only (scale 0.55, x 220), term pair `Resident citizen · Adult` 56 px / `भारत का निवासी नागरिक · वयस्क` 40 px at x 420; green pill `खाता खोल सकता है` at x 1440.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | NSC and KVP pills already on screen |
| 0.84 | — | — | pop `=` between them |
| 2.06 | — | — | fade `पात्रता एक जैसी` |
| 3.94 | — | — | slide row card 1 up, #adult draws, type `Resident citizen` |
| 5.74 | — | — | words `· Adult`; Hindi fades 0.5 s later |
| 6.92 | — | — | pop green pill `खाता खोल सकता है`; hold |

## s026
Continues: s025
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: A guardian can open for a minor, and for a person of unsound mind; both must be resident citizens. Framing: wide, static.
Layout: as s025. Row 2 (y 590–750): person-icons #guardian (scale 0.5), `Guardian → Minor` / `नाबालिग की ओर से अभिभावक`. Row 3 (y 780–900): `Guardian → Unsound mind` / `विकृत चित्त व्यक्ति की ओर से`. Condition strip (sand #f3ead6, y 920–1000): `शर्त: guardian और जिसकी ओर से खाता है, दोनों resident citizens` 38 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top pills + row 1 hold |
| 1.28 | — | — | slide row 2 up; #guardian draws; term pair lands, Hindi +0.5 s |
| 3.54 | — | — | slide row 3 up; `Unsound mind` types, Hindi follows |
| 6.32 | — | — | row 1 and the NSC=KVP pills colour to grey #6f6a63 |
| 7.36 | — | — | reveal condition strip from left |
| 8.90 | — | — | highlight `guardian और जिसकी ओर से` |

## s027
Continues: s026
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Close the condition ("दोनों resident citizens"), then the three account types on screen, all items shown. Framing: wide.
Shots: [0, '#who'], [2.48, '#types'].
Layout: #who = s026 end frame. #types: Hindi heading `खाते तीन तरह के` 52 px y 220. Three column cards x 120–640 / 700–1220 / 1280–1800, y 280–995, red header bands (y 280–410): `Single Holder Type` / `एकल धारक`, `Joint A-Type` / `संयुक्त A`, `Joint B-Type` / `संयुक्त B` (English 44 px white bold, Hindi 34 px pale yellow). Icons y 430–560: #adult; #group; #group. Items (Hindi 36 px, 1.3 lh, wrap to 2 lines) — Single: `adult खुद` · `guardian, minor या unsound mind की ओर से` · `10 साल पूरे कर चुका minor`; Joint A: `3 adults तक` · `payment सबको एक साथ या बचे holders को`; Joint B: `3 adults तक` · `payment किसी एक holder को या बचे holders को`. Unread items grey; read items turn ink with a #fde9a6 band.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #who board holds |
| 0.62 | — | — | highlight `दोनों resident citizens` in strip |
| 2.48 | — | — | cut to #types; heading types |
| 3.86 | — | — | three cards pop (stagger 0.15), all items fade in grey |
| 5.74 | — | — | Single header pulse |
| 8.62 | — | — | item `adult खुद` colour ink + highlight |
| 9.88 | — | — | item `guardian, …की ओर से` colour ink + highlight; hold |

## s028
Continues: s027
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Single's third item (a minor of 10 years himself), then Joint A: up to 3 adults, payment to all together or survivors. Framing: wide, static.
Layout: the #types table from s027, unchanged.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds, item 2 banded |
| 0.66 | — | — | item `10 साल पूरे कर चुका minor` colour ink + highlight |
| 1.36 | — | — | underline `10 साल पूरे` (the one annotation) |
| 5.26 | — | — | Joint A header pulse |
| 6.64 | — | — | A item `3 adults तक` colour ink + highlight |
| 8.40 | — | — | A item `payment सबको एक साथ…` colour ink + highlight |
| 11.84 | — | — | words `या बचे holders को` turn amber #8a5d00 |

## s029
Continues: s028
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Joint B: also up to 3 adults, but payment to any one holder. Framing: wide, then a slow push toward the Joint B card; ends at 1.08 on Joint B and s030 starts from that framing.
Layout: same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds; Single and Joint A fully read |
| 1.96 | push to {on: '#colB', zoom: 1.08} over 6 s (card edges stay in frame) | — | Joint B header pulse |
| 4.46 | — | — | B item `3 adults तक` colour ink + highlight |
| 6.62 | — | — | B item `payment किसी एक holder को…` colour ink + highlight on words `किसी एक holder को` |

## s030
Continues: s029
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Finish B ("or the surviving holders"), then the difference in one line: Joint A is operated together. Framing: from 1.08 back to wide, then sub-shot.
Shots: [0, '#types'], [4.26, '#diff'].
Layout #diff: Hindi heading `फ़र्क एक line में` 52 px y 230. Two cards x 160–920 (Joint A) and x 1000–1760 (Joint B), y 320–980, red headers `Joint A-Type` / `संयुक्त A`, `Joint B-Type` / `संयुक्त B`. In each: three piece:name-plate (scale 0.8, stacked y 450/610/770) `Holder 1–3`. In A: one ink bracket round its plates; line `सब मिलकर चलाते हैं` 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | 1.08 on B, returns to wide over 1.2 s | — | table holds |
| 0.80 | — | — | highlight words `या बचे holders को` in B |
| 4.26 | wide | — | cut to #diff; heading types; both cards present, name-plates in both |
| 6.12 | — | — | A header pulse; bracket draws round A's plates |
| 6.86 | — | — | words `सब मिलकर चलाते हैं`; hold |

## s031
Continues: s030
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: In Joint B any one holder can operate alone. Then the minor's age, exactly: 10 years completed. Framing: wide.
Shots: [0, '#diff'], [4.92, '#age'].
Layout #diff as s030; in B, Holder 2's plate gets a #fde9a6 band, line `कोई एक भी अलग से चला सकता है`. #age: document card x 200–1720, y 220–560: `"…has attained the age of 10 years"` Georgia 54 px; source `Government Savings Promotion General Rules, 2018` grey 34 px under (y 600).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #diff holds |
| 1.24 | — | — | Holder 2 plate highlight + pulse in B |
| 2.90 | — | — | words `कोई एक भी अलग से चला सकता है` |
| 4.92 | — | — | cut to #age; Hindi line `minor की उम्र, ध्यान से` 52 px types at y 700 |
| 8.32 | — | — | document card slides up; source fades |
| 10.10 | — | — | highlight `has attained the age of 10 years` |

## s032
Continues: s031
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: At 10 completed years the minor can open himself; options saying "11 साल" or "10 साल से ज़्यादा" are wrong. Framing: wide, static.
Layout: #age card stays (y 220–560). Sand `सार` panel x 200–1720, y 590–700: `10 साल पूरे होते ही minor खुद खाता खोल सकता है` 40 px + green tick. Two option chips y 780–940: x 360–900 `"11 साल"`, x 1020–1560 `"10 साल से ज़्यादा"` (Hindi 48 px, white, ink outline).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | document card with highlight holds |
| 0.60 | — | — | reveal `सार` panel |
| 2.28 | — | — | draw green tick at the panel's right |
| 4.50 | — | — | grey label `Option में लिखा हो:` fades at y 750 |
| 5.06 | — | — | pop chip `"11 साल"` |
| 6.08 | — | — | pop chip `"10 साल से ज़्यादा"` |
| 8.48 | — | — | strike both chips (slate #4b4f58) + slate crossed circles pop; hold |

## s033
Continues: no
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: KVP is named Kisan Vikas Patra, but it is not only for farmers: any eligible resident adult, of any occupation. Framing: wide.
Photo: kvp-certificate-paper — paper cut-out, white border, soft shadow, tilt −1.5°, left x 160–760, y 260–700; if missing, piece:security-certificate (scale 1.15) with `KVP` in its title band.
Layout: under the photo `Kisan Vikas Patra` 56 px / `किसान विकास पत्र` 40 px (y 780–880). Right panel x 880–1760: piece:icon-wheat-sheaf (y 260–460) with `सिर्फ किसानों के लिए` 48 px; below (y 600–960) green-edged card: `कोई भी पात्र resident adult` / `किसी भी काम-धंधे वाला` 44 px, green tick.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | KVP photo on screen |
| 1.00 | — | — | type `Kisan Vikas Patra`; Hindi +0.5 s |
| 3.56 | — | — | draw wheat sheaf; fade `सिर्फ किसानों के लिए` |
| 4.40 | — | — | strike that line (slate) |
| 5.60 | — | — | slide green card up; words `कोई भी पात्र resident adult` |
| 8.68 | — | — | fade `किसी भी काम-धंधे वाला` |

## s034
Continues: s033
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Finish ("can open it"); a company, trust or HUF cannot open a new account; the schemes are for eligible individuals. Framing: wide.
Shots: [0, '#kvp'], [1.96, '#notwho'].
Layout #kvp = s033 end. #notwho: three white cards x 140–640 / 710–1210 / 1280–1780, y 260–700: piece:icon-office-tower + `Company` / `कंपनी`; piece:icon-office-tower + `Trust` / `न्यास`; piece:person-icons #group + `Hindu Undivided Family` (two lines, 44 px) / `हिंदू अविभाजित परिवार`. Slate cross circles at each card's top-right. Bottom green card y 780–980: person-icons #adult + `पात्र individuals के लिए` 52 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #kvp holds |
| 0.66 | — | — | pop green pill `खोल सकता है` under the green card |
| 1.96 | — | — | cut to #notwho; Company card pops |
| 3.08 | — | — | Trust card pops |
| 3.74 | — | — | HUF card pops |
| 6.38 | — | — | Hindi line `नया खाता नहीं` 48 px at y 730 fades; cross circles pop (slate) |
| 9.30 | — | — | slide green card up, words `पात्र individuals के लिए`; hold |

## s035
Continues: no
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Who operates a minor's account? Opened by the guardian → the guardian operates during minority; opened by the minor himself → the minor operates. Framing: wide, static.
Layout: question `Minor का खाता कौन चलाता है?` 56 px y 230. Left card x 160–920, y 320–980: person-icons #guardian (scale 0.7), `Guardian ने खोला` 44 px, arrow down, result pill `minority में guardian चलाता है`. Right card x 1000–1760: #child, `Minor ने खुद खोला`, arrow, pill `minor ही चलाता है`.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question already typed |
| 2.63 | — | — | left card slides up; #guardian draws; `Guardian ने खोला` |
| 4.24 | — | — | draw arrow |
| 5.92 | — | — | pop pill `minority में guardian चलाता है` |
| 7.83 | — | — | right card slides up; #child draws; `Minor ने खुद खोला` |
| 9.39 | — | — | draw arrow |
| 10.04 | — | — | pop pill `minor ही चलाता है`; hold |

## s036
Continues: no
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: When a guardian-opened minor turns adult, he gives a revised application with the required account-opening documents. Framing: wide, left-to-right flow.
Layout: row y 300–700: #child (x 200) → arrow `adult हो गया` → #adult (x 760) → piece:complaint-form-sheet (scale 1.1, x 1260–1660), red band `Revised application` white 40 px; under it `संशोधित आवेदन` 40 px. Bottom chip y 820–960, x 1000–1760: `+ खाता खोलने के ज़रूरी documents` 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #child with label `Guardian का खोला खाता` (Hindi 40 px) on screen |
| 1.96 | — | — | draw arrow; fade `adult हो गया` |
| 2.52 | — | — | draw #adult |
| 4.38 | — | — | pop form sheet; type `Revised application`; Hindi +0.5 s |
| 6.82 | — | — | slide documents chip up |
| 8.58 | — | — | highlight `documents` |

## s037
Continues: s036
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: The guardian who opened the account attests the depositor's signature on that application. Then: what if the guardian dies or a court changes him? Framing: wide; sub-shot.
Shots: [0, '#revised'], [7.28, '#change'].
Layout #revised = s036; on the form a signature line + small ink signature path, a green `Attest` / `सत्यापित` pill beside it; #guardian (scale 0.5) at x 1000, y 820. #change: two cards x 240–900 / 1020–1680, y 320–760: piece:icon-memorial-lily + `Guardian की death`; piece:icon-court-gavel + `Court ने guardian बदला`.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | revised-application flow holds |
| 1.54 | — | — | #guardian draws beside the form |
| 4.84 | — | — | write signature on the form line |
| 5.24 | — | — | stamp `Attest` pill; Hindi `सत्यापित` +0.5 s |
| 7.28 | — | — | cut to #change; lily card fades in |
| 9.14 | — | — | gavel card fades in; hold |

## s038
Continues: s037
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Then the new guardian operates. Next: changing account type: normally Single does not become Joint. Framing: wide; sub-shot.
Shots: [0, '#change'], [3.34, '#type'].
Layout #change as s037 + arrows from both cards to a green pill (y 840–960) with #guardian: `नया guardian खाता चलाता है`. #type: heading `खाते का type बदलना` 52 px y 230; piece:passbook (scale 1.2) x 360, label `Single`, Hindi `एकल` under; arrow → passbook x 1260, label `Joint`, `संयुक्त` under (y 300–800).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | the two cards hold |
| 0.56 | — | — | draw both arrows; pop green pill `नया guardian खाता चलाता है` |
| 3.34 | — | — | cut to #type; heading types |
| 6.56 | — | — | Single passbook pops |
| 7.70 | — | — | arrow draws, Joint passbook pops |
| 8.00 | — | — | slate crossed circle pops on the arrow; hold |

## s039
Continues: s038
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Nor does Joint become Single. One exception: if only 1 holder of a Joint account survives, it can become Single. Framing: wide; sub-shot.
Shots: [0, '#type'], [2.80, '#exception'].
Layout #type as s038 with a second arrow Joint → Single below the first. #exception: sand banner `एक ही अपवाद` 52 px y 200–290; left: Joint passbook (x 300) with three piece:name-plate (scale 0.75, x 560–950, y 360/530/700) `Holder 1–3`; arrow → Single passbook (x 1450) with green tick.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Single ✗→ Joint holds |
| 0.52 | — | — | lower arrow Joint → Single draws |
| 1.76 | — | — | slate cross on it |
| 2.80 | — | — | cut to #exception; banner reveals |
| 4.46 | — | — | Joint passbook + three plates pop |
| 6.46 | — | — | Holder 2 and 3 strips colour slate; Holder 1 highlighted, label `जीवित` 40 px |
| 9.08 | — | — | arrow draws; Single passbook pops |
| 10.70 | — | — | green tick draws; hold |

## s040
Continues: no
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: NRI: someone already an NRI cannot open a new account; but an eligible depositor who becomes NRI while the account runs… Framing: wide, static.
Layout: term pair top centre `NRI` 96 px / `अनिवासी भारतीय` 48 px (y 200–360) with piece:icon-globe-plane (scale 0.7) at x 1180. Left card x 160–920, y 420–990: `पहले से NRI` 48 px, piece:passbook (scale 0.8) + `नया खाता` crossed in slate. Right card x 1000–1760: passbook with the globe icon beside it, `खाता चलते-चलते NRI बना` 44 px (two lines).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `NRI` term already on screen |
| 0.40 | — | — | Hindi fades; globe draws |
| 2.02 | — | — | left card slides up, `पहले से NRI` |
| 4.98 | — | — | passbook + `नया खाता` pop |
| 5.42 | — | — | strike `नया खाता` + slate cross circle |
| 7.40 | — | — | right card slides up; passbook |
| 10.16 | — | — | globe pops by passbook; words `चलते-चलते NRI बना`; hold |

## s041
Continues: s040
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: …then the account can run to maturity, on a non-repatriation basis: no right to send this money abroad. Framing: wide, gentle push toward the right card; returns to wide in the last 1 s before the cut.
Layout: as s040; left card colours grey. Right card adds, below its line (y 700–980): green pill `maturity तक चल सकता है`; term pair `Non-repatriation basis` 48 px / `विदेश न भेजने के आधार पर` 36 px; line `पैसा विदेश भेजने का हक़ नहीं` 40 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s040 layout holds |
| 0.86 | push to {zoom: 1.06, x: 180} over 3 s (right card stays whole) | — | left card colours grey; pop green pill `maturity तक चल सकता है` |
| 3.82 | — | — | type `Non-repatriation basis`; Hindi +0.5 s |
| 6.46 | — | — | fade `पैसा विदेश भेजने का हक़ नहीं`; underline `हक़ नहीं` |
| 8.30 | back to wide by 9.30 | — | hold |

## s042
Continues: no
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: After maturity the account doesn't run and earns no interest. Different if he stops being an Indian citizen. Framing: wide.
Layout: timeline y 360: line x 200–1720; dot `NRI बना` (x 400), dot `Maturity` / `परिपक्वता` (x 1060); after it a slate-hatched zone x 1060–1720 with two slate lines `खाता नहीं चलता` (y 430) and `कोई ब्याज नहीं` (y 510). Lower card x 200–1720, y 680–980, sand: `Indian citizen ही न रहे?` 52 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline with `NRI बना` dot drawn |
| 0.50 | — | — | grow line to Maturity dot; term pair lands |
| 1.70 | — | — | hatched zone reveals; `खाता नहीं चलता` fades + slate cross |
| 5.12 | — | — | `कोई ब्याज नहीं` fades + slate cross |
| 6.35 | — | — | slide sand card up; words `Indian citizen ही न रहे?` |
| 8.97 | — | — | fade Hindi `तो बात अलग` 40 px at the card's right; hold |

## s043
Continues: s042
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Then the account is closed, or deemed closed, from the last day of the month before the month citizenship ended. Framing: wide; sub-shot.
Shots: [0, '#mat'], [4.72, '#months'].
Layout #mat as s042; sand card adds `खाता बंद होता है` and `या बंद माना जाता है` (40 px). #months: two calendar blocks (white, ink 3 px) x 260–900 `पिछला महीना` and x 1020–1660 `Citizenship गई`, y 300–760, day grid in grey hairlines; red pin on the last day of the left block; label `यहीं से बंद` 48 px under it (y 840).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s042 end frame |
| 0.98 | — | — | fade `खाता बंद होता है` |
| 2.74 | — | — | fade `या बंद माना जाता है` |
| 4.72 | — | — | cut to #months; right block draws, `Citizenship गई` |
| 6.78 | — | — | left block draws, `पिछला महीना` |
| 8.58 | — | — | last-day cell highlight; pin pops |
| 9.40 | — | — | words `यहीं से बंद`; hold |

## s044
Continues: s043
Section label: PART 2 · WHO CAN OPEN
Transition: cut
Idea: Until closure, interest at the Post Office Savings Account rate. Framing: wide, static.
Layout: #months holds; a band (soft #fde9a6, y 900–990) spans from the pin to a `Closure` dot at x 1600; on it `ब्याज: Post Office Savings Account की दर` 44 px with `डाकघर बचत खाता` 34 px under; piece:round-postmark (scale 0.55) at x 1620, y 820 with `POSA` in its centre.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | calendar + pin hold |
| 0.34 | — | — | pop `Closure` dot; grow band from pin to it |
| 1.44 | — | — | fade `ब्याज:` |
| 2.16 | — | — | type `Post Office Savings Account की दर`; Hindi +0.5 s |
| 4.24 | — | — | stamp postmark `POSA`; hold |

## s045
Continues: no
Section label: RECAP · PARTS 1–2
Transition: fade 0.5
Idea: Recap of parts 1–2 on an envelope; five keywords tick green as said: ₹1,000 · ₹100 · 10 years · Joint A, Joint B · NRI. Framing: wide, static (whole recap).
Layout: piece:recap-envelope x 210–1710, y 185–985. Flap: `दोहराव · भाग 1 और 2` 48 px red; wax seal `5` white. Five rows y 400–980 (116 px each, thin dividers): keyword Inter 700 52 px at x 300; Hindi 34 px beneath; optional yellow pill x 1000–1540; tick x 1600.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, flap title and seal on screen; empty ruled rows |
| 5.48 | — | — | row 1 Hindi `कम से कम जमा` fades |
| 6.98 | — | — | row 1 `₹1,000` pops; tick draws green |
| 7.48 | — | — | row 2 `₹100` pops |
| 8.68 | — | — | Hindi `के multiples में` fades; tick draws |

## s046
Continues: s045
Section label: RECAP · PARTS 1–2
Transition: cut
Idea: No upper limit, any number of accounts; a minor who has completed 10 years can open himself. Framing: wide, static.
Layout: the envelope; row 2 pill `ऊपरी सीमा नहीं · खाते कितने भी` (40 px); row 3 `10 years` / `10 साल पूरे कर चुका minor, खुद खोले`.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked |
| 0.76 | — | — | pop row 2 pill, words `ऊपरी सीमा नहीं` |
| 2.66 | — | — | pill words `· खाते कितने भी` |
| 3.90 | — | — | row 3 `10 years` pops |
| 5.60 | — | — | Hindi line fades |
| 6.32 | — | — | tick draws green; hold |

## s047
Continues: s046
Section label: RECAP · PARTS 1–2
Transition: cut
Idea: Joint A and Joint B, both up to 3 adults; KVP for every eligible resident adult. Framing: wide, static.
Layout: envelope; row 4 `Joint A, Joint B` / `दोनों में 3 adults तक`; pill `KVP: हर पात्र resident adult`.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked |
| 0.38 | — | — | row 4 `Joint A` pops |
| 1.72 | — | — | words `, Joint B` |
| 3.96 | — | — | Hindi `दोनों में 3 adults तक` fades; tick draws green |
| 5.64 | — | — | pop pill `KVP:` |
| 6.98 | — | — | pill words `हर पात्र resident adult`; hold |

## s048
Continues: s047
Section label: RECAP · PARTS 1–2
Transition: cut
Idea: NRI does not open a new account; an old one runs to maturity, on non-repatriation. Framing: wide, static; ends on the full five-row envelope.
Layout: envelope; row 5 `NRI` / `नया खाता नहीं · पुराना maturity तक`; pill `Non-repatriation`.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 ticked; row 5 `NRI` pops |
| 0.70 | — | — | Hindi `नया खाता नहीं` fades |
| 3.84 | — | — | Hindi `· पुराना maturity तक` fades |
| 5.74 | — | — | pop pill `Non-repatriation` |
| 6.74 | — | — | tick draws green; seal pulse; hold all five |
## s049
Continues: no
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: wipe right 0.6
Idea: NSC matures 5 years from the deposit date; the example deposit is 24 Oct 2026. Framing: wide, static.
Layout: `piece:stamp-edge-card` x 160–800, y 190–590 (white "NSC" 96, "5 years" 72, Hindi "जमा से 5 साल" 44 pale yellow). Term pair "Maturity / परिपक्वता" x 900–1760, y 300–480. Timeline track (ink 4 px, cream) y 800, x 200–1720; start tick x 200.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card with "NSC" already on |
| 2.98 | — | — | "5 years" pops on the card |
| 3.70 | — | — | "जमा से 5 साल" fades in under it |
| 4.66 | — | — | term pair "Maturity" lands; Hindi fades 0.5 s later |
| 6.10 | — | — | timeline track draws left→right (dur 1.0) |
| 7.26 | — | — | start tick + "24 Oct 2026" (Inter 48) above, "जमा" (Hindi 40) below, pop |
| 9.90 | — | — | hold |

## s050
Continues: s049
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: 5 full years end on 24 Oct 2031; touching five financial years is not maturity. Framing: wide.
Layout: as s049. Red fill grows along the track to end dot x 1680. Wrong chip x 900–1760, y 540–660 (white, slate outline).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s049 layout holds |
| 0.16 | — | — | red fill grows along track to x 1680 (dur 1.3); "5 साल" (Hindi 44) fades above mid-track |
| 1.60 | — | — | end dot pops; "24 Oct 2031" types above (2.16–2.92), "maturity" pill below |
| 4.94 | — | — | stamp card and term pair colour to grey |
| 5.40 | — | — | wrong chip "5 financial years छू लेना" fades in |
| 9.06 | — | — | slate strike through it + slate cross circle at right |

## s051
Continues: s050
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: counting is from the deposit date; at maturity the holder gives the scheme's Form-2 to the Accounts Office. Framing: wide; sub-shot cut at 2.87.
Layout: shot `#tl` = s050 layout. Shot `#claim` (2.87): `piece:security-certificate` "NSC" x 160–680, y 330–690; `piece:complaint-form-sheet` "Form-2" on its band x 820–1100, y 290–770; `piece:icon-govt-building` x 1340–1700, y 330–690; term pairs under each at y 790–900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#tl` holds |
| 0.52 | — | — | highlight band on "24 Oct 2026 · जमा"; underline the start tick |
| 2.87 | cut to `#claim` | — | certificate on; "Maturity पर" (Hindi 44) above it |
| 5.11 | — | — | arrow draws certificate→right; "holder" label on it |
| 5.65 | — | — | office icon pops; "Accounts Office / लेखा कार्यालय" term pair |
| 7.89 | — | — | Form-2 sheet pops between them; "Form-2 / scheme का फ़ॉर्म" under it |

## s052
Continues: no
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: NSC opened in the Oct–Dec 2026 quarter earns 7.7% a year. Framing: wide.
Layout: title "ब्याज" (Hindi 64, red) x 160, y 230. Left: three month tiles "Oct · Nov · Dec 2026" (white cards 200×160, Inter 48) x 160–860, y 380–540; NSC chip under them y 620–720 "इस तिमाही में खुले NSC". Right: rate badge x 1000–1760, y 330–800: "7.7%" Inter 700 200 px red, "सालाना" Hindi 52, grey "Rates for Oct–Dec 2026 quarter" 34 px beneath.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title "ब्याज" on, empty rate badge card |
| 1.68 | — | — | month tiles slide in from left, stagger 0.25 |
| 4.71 | — | — | NSC chip fades in; "NSC" pulse at 5.09 |
| 7.71 | — | — | "7.7%" counts 0→7.7 (decimals 1, dur 0.9) |
| 8.71 | — | — | "Rates for Oct–Dec 2026 quarter" fades in |
| 9.09 | — | — | "सालाना" fades; holds |

## s053
Continues: no
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: the scheme's exact words: interest compounded annually, paid with principal at maturity; then the question "what does annual compounding mean?". Framing: wide; sub-shot cut at 7.40.
Layout: shot `#doc`: document card x 160–1760, y 190–560: Georgia 54 "Interest … compounded annually", grey source "NSC (VIII Issue) Scheme, 2019, para 5"; सार panel y 600–760 "ब्याज हर साल जुड़ता है"; chip row y 820–960: "principal + ब्याज" → "maturity पर ही". Shot `#cmp` (7.40): question "Annual compounding का मतलब?" y 230; row "साल 1" y 420: sand bar "रकम" x 300–1000, amber block "ब्याज" x 1000–1180.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#doc` card with its words |
| 1.60 | — | — | highlight "compounded annually"; सार fades 0.5 s later |
| 3.29 | — | — | chip "principal + ब्याज" pops |
| 4.98 | — | — | arrow + chip "maturity पर ही" pops |
| 7.40 | cut to `#cmp` | — | question on; "साल 1" bar "रकम" on |
| 9.78 | — | — | "साल के आख़िर" tick at bar end |
| 11.25 | — | — | amber "ब्याज" block grows from bar end (x) |

## s054
Continues: s053
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: last year's interest joins next year's amount, and next year's interest is on that bigger amount; then: interest at the end of the first 4 years is treated as reinvested. Framing: wide; sub-shot cut at 8.49.
Layout: `#cmp` as s053 plus row "साल 2" y 680: bar x 300–1180 (sand with an amber end part), new block x 1180–1400. Shot `#tl5` (8.49): track y 600, x 200–1720; start tick x 200 "24 Oct 2026 · जमा"; 5 red dots x 504, 808, 1112, 1416, 1720 with "साल 1…5" (Hindi 36) above; "24 Oct 2031" over dot 5.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#cmp` holds |
| 1.22 | — | — | curved arrow draws from year-1 ब्याज down to row 2 |
| 1.91 | — | — | year-2 bar grows (x, left); label "बढ़ी हुई रकम" |
| 5.60 | — | — | new "ब्याज" block grows on year-2 bar end |
| 8.49 | cut to `#tl5` | — | full 5-dot timeline already drawn |
| 11.25 | — | — | dots 1–4 pulse, stagger 0.15, colour amber |
| 13.26 | — | — | small amber "ब्याज" tags pop above dots 1–4 |

## s055
Continues: s054
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: years 1–4 "deemed reinvested"; year 5's interest is part of the final payment; on request the Accounts Office gives a yearly interest certificate. Framing: wide.
Layout: `#tl5` as s054. Document strip x 140–1060, y 190–420: Georgia 52 "deemed to have been reinvested", grey source "NSC (VIII Issue) Scheme, 2019, para 5", सार "दोबारा लगा माना जाता है" (Hindi 36). Certificate chip x 1120–1800, y 190–420. Labels under dots y 680–760 (Hindi 34).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#tl5` holds; document strip fades in |
| 1.50 | — | — | highlight "reinvested"; "reinvested माना" under dots 1–4, stagger 0.2 |
| 4.55 | — | — | dot 5 pops red; "final payment" (Inter 44 bold) + "अंतिम भुगतान" under it |
| 7.74 | — | — | document strip colours to grey |
| 9.07 | — | — | chip "Accounts Office" slides in from right |
| 11.36 | — | — | "सालाना ब्याज का certificate" writes in chip; holds |

## s056
Continues: no
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: Finacle does not make this certificate, so the office makes it by hand on request; then "exam trap". Framing: wide; sub-shot cut at 7.05.
Layout: shot `#cert`: white sheet x 160–760, y 220–800 "सालाना ब्याज का certificate" (Hindi 44); right: drawn screen box x 900–1360, y 260–560, "Finacle" Inter 56 inside; pill x 900–1760, y 640–780 "माँगने पर हाथ से बनता है". Shot `#trap` (7.05): red banner x 120–1800, y 190–400 "परीक्षा का trap" (pale yellow 48) + "Annual compounding का मतलब…" (white Hindi 52).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | certificate sheet on |
| 0.34 | — | — | Finacle box draws |
| 1.00 | — | — | slate cross circle stamps on the box |
| 3.39 | — | — | sand pill fades in |
| 5.25 | — | — | underline "हाथ से" |
| 7.05 | cut to `#trap` | — | banner on with "परीक्षा का trap" |
| 8.85 | — | — | line "Annual compounding का मतलब…" words in |

## s057
Continues: s056
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: wrong: interest paid in cash every year; right: added every year, in hand at maturity. Framing: wide.
Layout: `#trap` banner holds. Two cards y 460–960: left x 120–900 (white, slate), right x 1020–1800 (white, green edge).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner holds; left card frame on |
| 1.06 | — | — | "हर साल cash में ब्याज" (Hindi 48) fades in |
| 2.48 | — | — | slate strike + slate cross |
| 3.42 | — | — | right card slides in; "ब्याज हर साल जुड़ता है" |
| 6.82 | — | — | "हाथ में आता है:" line fades |
| 8.32 | — | — | green pill "maturity पर" pops + green tick |

## s058
Continues: no
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: fade 0.4
Idea: worked example: ₹10,000 NSC at 7.7%; year 1 interest = ₹10,000 × 7.7%. Framing: wide, held for s058–s062.
Component: formula-card — drop the formula and letter key; the left stamp holds the inputs; the right card carries the working in Georgia, equals signs aligned; the cream follow-on box becomes the rounding rule (bottom-left); add a note band bottom-right.
Layout: stamp x 120–620, y 180–560 ("उदाहरण" 44, "₹10,000 · NSC" 64, "7.7%" 72 + grey quarter line, "5 साल"). Working card x 680–1800, y 180–700 (lines y 300/400/500, Georgia 56; Hindi labels 34 grey at left). Rounding box x 120–620, y 590–1000. Note band x 680–1800, y 740–1000.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp with "उदाहरण", empty working card |
| 3.58 | — | — | "₹10,000" pops; "NSC" at 4.72 |
| 6.44 | — | — | "7.7%" + "Rates for Oct–Dec 2026 quarter" fade |
| 8.38 | — | — | label "पहले साल का ब्याज" |
| 10.80 | — | — | line 1 "₹10,000 ×" types |
| 12.64 | — | — | "7.7%" types on line 1 |

## s059
Continues: s058
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: = ₹770; so year 2 interest is on ₹10,770. Framing: wide.
Layout: as s058; line 2 y 400.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 "₹10,000 × 7.7%" holds |
| 0.90 | — | — | "= ₹770" types; highlight on ₹770 |
| 2.78 | — | — | label "दूसरे साल का आधार" fades at line 2 |
| 5.36 | — | — | "₹10,000 + ₹770 = ₹10,770" types |
| 6.96 | — | — | underline "₹10,770"; hold |

## s060
Continues: s059
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: same way for 5 years: about ₹14,490.34. Framing: wide.
Layout: as s059; line 3 y 500.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lines 1–2 hold |
| 0.82 | — | — | lines 1–2 colour to grey; label "5 साल बाद" at line 3 |
| 3.70 | — | — | "10,000 × (1.077)⁵ ≈" types |
| 6.04 | — | — | "₹14,490.34" counts (decimals 2, en-IN, dur 1.2) |
| 7.30 | — | — | holds to cut |

## s061
Continues: s060
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: rounding: final payment to the nearest rupee; 50 paise or more goes up. Framing: wide.
Layout: as s060; rounding box (cream #fbf7ee on sand edge) title y 650, rows y 790 and 910 (Hindi 36).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | working lines hold |
| 0.18 | — | — | rounding box slides up; title "Rounding" (Inter 48) |
| 1.70 | — | — | "नज़दीकी रुपये तक" fades under title |
| 5.26 | — | — | row 1 "50 paise या ज़्यादा" fades |
| 8.50 | — | — | "→ ऊपर का रुपया" + up arrow draws |

## s062
Continues: s061
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: under 50 paise is dropped; here 34 paise, so ₹14,490; real payments use the notified maturity and accrual values. Framing: wide.
Layout: as s061; answer pill y 600 in the working card; note band x 680–1800, y 740–1000 (sand, Hindi 38).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 "50 paise से कम" fades |
| 1.68 | — | — | "→ छोड़ें" fades |
| 3.70 | — | — | highlight ".34" in ₹14,490.34 (words) |
| 5.44 | — | — | row 2 of box pulses |
| 6.92 | — | — | green pill "payment ₹14,490" pops |
| 8.26 | — | — | note band fades: "असली payment में:" |
| 10.14 | — | — | "notified maturity और accrual values ही लागू" types; hold |

## s063
Continues: no
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: NSC is a notified savings certificate; its investment can come under a set savings deduction. Framing: wide; shot `#tax1`.
Layout: title "Tax · कर" y 230. Term pair "Notified savings certificate / अधिसूचित बचत पत्र" x 160–1760, y 330–520 (Inter 72). Flow y 640–800: chip "NSC investment" x 200–760 → arrow → chip "savings deduction" x 1060–1720.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title on |
| 0.80 | — | — | "NSC" label above term pair pops |
| 3.22 | — | — | term pair English lands; Hindi 0.5 s later |
| 6.22 | — | — | "NSC investment" chip pops |
| 8.24 | — | — | arrow draws; "savings deduction" chip pops |
| 9.68 | — | — | "में आ सकता है" (Hindi 40) under arrow; hold |

## s064
Continues: s063
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: condition: the taxpayer's regime must allow it; the deduction is in Section 123, Income-tax Act 2025. Framing: wide; sub-shot cut at 5.44.
Layout: `#tax1` plus condition pill y 870–970. Shot `#tax2` (5.44): document card x 120–1800, y 180–400: Georgia 50 "Section 123 and Schedule XV, Income-tax Act, 2025" (Schedule XV on the card only); सार panel inside right "सार: savings deduction इसी में"; tax card x 120–1120, y 440–1000 (empty frame, 3 rows to come).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#tax1` holds |
| 1.44 | — | — | pill "शर्त: tax regime अनुमति दे" slides up |
| 3.42 | — | — | underline "अनुमति" |
| 5.44 | cut to `#tax2` | — | document card on; tax card frame on |
| 9.30 | — | — | highlight "Section 123" (words) |
| 10.42 | — | — | सार fades; hold |

## s065
Continues: s064
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: total limit ₹1,50,000 with its conditions; not in the new concessional regime. Framing: wide.
Layout: `#tax2`; tax card rows y 470/640/820 (~160 tall, Hindi 40, figures Inter 56).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | document card + empty tax card |
| 0.40 | — | — | document card colours to grey |
| 1.36 | — | — | row 1 "₹1,50,000 · कुल सीमा" pops |
| 3.66 | — | — | "अपनी शर्तों के साथ" (grey 34) under it |
| 5.92 | — | — | row 3 "नई concessional regime में नहीं" fades |
| 9.26 | — | — | slate cross on row 3 |

## s066
Continues: s065
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: ₹1,50,000 is a shared tax-deduction limit for all qualifying payments, not an investment limit; and the deduction does not make NSC interest tax-free. Framing: wide.
Layout: as s065; right column chip x 1180–1800, y 460–680.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight row 1 |
| 4.90 | — | — | "कुल सीमा" swaps to "tax deduction की shared सीमा" (amber "shared") |
| 6.92 | — | — | row 2 "निवेश की सीमा नहीं" fades |
| 9.84 | — | — | right chip "NSC का ब्याज" slides from right |
| 11.40 | — | — | "tax-free" fades in chip |
| 12.42 | — | — | slate strike on "tax-free" + slate cross |

## s067
Continues: s066
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: interest treated as reinvested can qualify within the limit; then after maturity: NSC matured but not closed. Framing: wide; sub-shot cut at 7.59.
Layout: `#tax2` plus chip x 1180–1800, y 740–1000 (green edge). Shot `#after` (7.59): track y 470 solid red x 160–1100, "24 Oct 2026" at start, end dot x 1100 "24 Oct 2031"; dashed extension x 1100–1760 (to come).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tax screen holds |
| 0.74 | — | — | chip "reinvest माना ब्याज" pops |
| 5.76 | — | — | "सीमा के अंदर qualify" + green tick |
| 7.59 | cut to `#after` | — | solid track and end dot on |
| 9.99 | — | — | pill under end dot "mature" (green) |
| 11.63 | — | — | "पर बंद नहीं" (Hindi 40 ink) fades beside |

## s068
Continues: s067
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: then the eligible balance earns the Post Office Savings Account rate until closure: 4% a year. Framing: wide.
Layout: `#after`. Extension label "closure तक" y 520 x 1300; term pair "Post Office Savings Account / डाकघर बचत खाता" x 600–1780, y 640–800 (Inter 72); `piece:round-postmark` x 1250–1670, y 190–430 with "4%" in centre, "POSA rate" on the cancel lines; grey quarter line y 450.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#after` holds |
| 1.10 | — | — | "पात्र balance" label at end dot |
| 2.28 | — | — | dashed extension draws to x 1760; "closure तक" |
| 3.32 | — | — | term pair lands; Hindi 0.5 s later |
| 7.58 | — | — | postmark stamps "4% · POSA rate" |
| 8.56 | — | — | "Rates for Oct–Dec 2026 quarter" fades |

## s069
Continues: s068
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: NSC's 7.7% does not carry on by itself after maturity. Framing: wide.
Layout: as s068; chip "7.7%" x 300–760, y 200–380 above the solid track with grey quarter line; dashed arrow x 780–1200, y 300.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s068 layout holds |
| 0.40 | — | — | term pair colours to grey |
| 2.40 | — | — | "7.7%" chip pops + quarter line |
| 5.18 | — | — | dashed arrow draws from chip toward the extension |
| 6.66 | — | — | "अपने आप" (Hindi 36) on arrow |
| 7.76 | — | — | slate strike on arrow + slate cross |

## s070
Continues: s069
Section label: PART 3 · NSC INTEREST AND MATURITY
Transition: cut
Idea: a depositor who later became an NRI gets no interest after maturity. Framing: wide.
Layout: as s069; NRI row y 860–990, x 160–1780: `piece:icon-globe-plane` (scale 0.6) at x 160–280, text after it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s069 holds |
| 0.48 | — | — | 7.7% chip and arrow colour to grey |
| 2.40 | — | — | globe icon pops; "NRI" (Inter 56 bold) + "अनिवासी भारतीय" under |
| 3.66 | — | — | "बाद में बना → maturity के बाद" fades |
| 7.16 | — | — | slate pill "कोई ब्याज नहीं" pops; hold |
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

## s074
Continues: s073
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: the upper ₹25,000 is interest inside the maturity amount; payment by the scheme's Form-2. Framing: wide, still.
Layout: as s073. Split bar under ₹50,000: two blocks x 1180–1800, y 700–800: left sand "₹25,000 मूलधन", right "₹25,000 ब्याज" (44 px each). Note "maturity रकम में शामिल" grey 36 px y 850. piece:complaint-form-sheet scale 0.55 (198×264) x 760–958, y 690–954, "Form-2" white on band; caption "maturity पर payment" 40 px x 990, y 900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s073 layout holds |
| 1.48 | — | — | split bar grows from left under ₹50,000 |
| 1.88 | — | — | "₹25,000 ब्याज" block highlight (#fde9a6) |
| 3.58 | — | — | note "maturity रकम में शामिल" fades |
| 6.16 | — | — | form sheet slides up |
| 9.86 | — | — | "Form-2" writes on the band; caption fades 10.2; hold |

## s075
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: fade 0.4
Idea: the key rule: the maturity period in force when the account opened fixes that account's maturity. Framing: wide, still.
Layout: rule card white (radius 18, #ead9a8 border, 10 px red top) x 120–1180, y 200–900. Inside: "सबसे ज़रूरी नियम" red 56 px y 300; line 1 "खाता खुलते समय जो" 48 px y 440; line 2 "maturity period लागू था" 52 px y 520; ink down-arrow x 640, y 570–660; line 3 "वही उस खाते की maturity तय करता है" 48 px y 740. Right side x 1300–1800 kept for s076.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card on screen (anchor) |
| 0.92 | — | — | "सबसे ज़रूरी नियम" types |
| 2.50 | — | — | line 1 words in |
| 3.90 | — | — | line 2 words in; highlight "maturity period" at 4.40 |
| 5.92 | — | — | arrow draws; line 3 words in at 6.52 |
| 7.88 | — | — | "तय" underlined; hold |

## s076
Continues: s075
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: later changes for new investments don't touch old accounts; each KVP carries its purchase quarter's period. Framing: wide, still.
Layout: rule card held. Right column x 1260–1820: grey note "नए investments की शर्तें बदलें" 40 px y 260 (2 lines); "पुराना खाता: period वही" 44 px green tick y 420. piece:security-certificate scale 0.8 (416×288) x 1330–1746, y 560–848, "KVP" on band; tag (sand, ink string to its corner) "खरीद वाली तिमाही का period" 40 px x 1280–1800, y 900–980.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card from s075 holds |
| 0.70 | — | — | grey note fades in |
| 3.62 | — | — | "पुराना खाता: period वही" words in; green tick draws 4.98 |
| 7.08 | — | — | KVP certificate pops |
| 9.36 | — | — | tag string draws, tag slides up; "period" highlight 10.18; hold |

## s077
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: KVP periods by purchase quarter; the table is on screen with all 5 rows; read row 1. Framing: wide, still; held to s082.
Layout: title "तिमाही के हिसाब से KVP periods" red 52 px x 160, y 220. Rule table x 160–1760, y 260–810: header (y 260–350) "खरीद की तिमाही" | "Period (महीने)", col split x 1380; 5 rows 92 px: "January–March 2020 · 113" / "April–June 2020 to July–September 2022 · 124" / "October–December 2022 · 123" / "January–March 2023 · 120" / "1 April 2023 से (Oct–Dec 2026 भी) · 115". English 44 px, numbers 56 px bold. Strip y 850–990 empty for s080–s082.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title on screen |
| 2.42 | — | — | table card draws with header and all 5 rows (fade 0.5) |
| 4.04 | — | — | row 1 band highlight |
| 8.02 | — | — | "113" pulses; hold |

## s078
Continues: s077
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: rows 2 and 3 as read. Framing: wide, still.
Layout: as s077; band moves (row 1 back to full colour).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; band moves to row 2 |
| 5.76 | — | — | "124" pulses |
| 7.66 | — | — | band moves to row 3 |
| 10.72 | — | — | "123" pulses; hold |

## s079
Continues: s078
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: row 4, then the current row 5 (115). Framing: wide, still.
Layout: as s077. Row 5 gets a 4 px #f2b705 outline (current row) that stays to s082.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | band moves to row 4 |
| 3.22 | — | — | "120" pulses |
| 5.28 | — | — | band moves to row 5 |
| 7.14 | — | — | "115" pulses; yellow outline draws round row 5; hold |

## s080
Continues: s079
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: Oct–Dec 2026 also 115; an example is coming. Framing: wide, slow push-in 4% toward the table; s081–s082 continue from zoom 1.04.
Layout: as s077. Chip "एक उदाहरण" sand 44 px x 160–520, y 870–950 in the bottom strip.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide → zoom 1.04 by 8.5 | — | table held, row 5 outlined |
| 0.82 | — | — | underline "(Oct–Dec 2026 भी)" in row 5 (words) |
| 3.64 | — | — | "115" in row 5 pulses; holds ≥4 s |
| 5.93 | — | — | chip "एक उदाहरण" pops into the strip; hold |

## s081
Continues: s080
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: example pin: a KVP bought 31 Dec 2022 falls in Oct–Dec 2022. Framing: zoom 1.04 held.
Layout: as s080. In the strip right of the chip: red pin glyph + "KVP खरीदा: 31 December 2022" 48 px x 560–1240, y 870–950. Ink arrow (the one annotation) from the pin up to row 3's left edge.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | held | — | table + chip held |
| 0.64 | — | — | pin pops; text types (date) |
| 5.28 | — | — | arrow draws to row 3 |
| 6.10 | — | — | band moves from row 5 to row 3 (row 5 keeps its outline); hold |

## s082
Continues: s081
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: so its period is 123 months; using 115 gives a wrong answer. Framing: held at 1.04 (s083 starts fresh, wide).
Layout: as s081. Strip right: green pill "→ 123 महीने" x 1270–1540; slate "115 महीने" x 1580–1800 with slate cross-in-circle above it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | held | — | row 3 banded |
| 0.90 | — | — | "123" in row 3 pulses; green pill pops |
| 3.22 | — | — | "115 महीने" fades in slate |
| 7.70 | — | — | strike through "115 महीने" (slate); slate cross pops 8.14; hold |

## s083
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: fade 0.4
Idea: lock-in: KVP can be closed 2 years 6 months after opening, i.e. 30 months. Start of the lock-in vs doubling line. Framing: wide, still.
Layout: piece:icon-padlock scale 0.8 (160) x 160–320, y 210–370; term pair "Lock-in" 88 px / "लॉक-इन अवधि" 48 px at x 360, y 290–360. Line ink 5 px y 640, x 200–1720 (0 → 115 months; 30 mark at x 596), arrowhead at 1720. 0 mark label "खाता खुला" 40 px under x 200; 30 mark tick, "2 साल 6 महीने" 44 px above (y 590); "= 30 महीने" 60 px bold under (y 720).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | padlock on screen |
| 0.18 | — | — | "Lock-in" types; Hindi fades 0.70 |
| 1.04 | — | — | line draws left→right (dur 1.4) |
| 2.92 | — | — | 0 tick + "खाता खुला" |
| 3.88 | — | — | 30 tick grows; "2 साल 6 महीने" fades |
| 7.72 | — | — | "= 30 महीने" pops; hold |

## s084
Continues: s083
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: "lock-in period"; before 30 months only three special grounds. Framing: wide, still.
Layout: as s083. Band #e1ddd4 (light slate) over the line x 200–596, y 620–660; label "30 महीने से पहले: सिर्फ 3 हालात" 44 px y 790. Three icons scale 0.6 (120) at x 360 / 900 / 1440, y 830–950 with labels right of each (44 px): piece:icon-memorial-lily "holder की death"; piece:icon-pledge-shield "Gazetted Officer pledgee" / "का forfeiture"; piece:icon-court-gavel "court का order".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s083 layout holds |
| 1.58 | — | — | underline under "Lock-in" (the annotation) |
| 3.62 | — | — | band grows over 0–30; label words in at 4.96; term pair + "2 साल 6 महीने" fade to grey |
| 6.92 | — | — | lily + "holder की death" fade in |
| 8.38 | — | — | shield + label fade in |
| 11.86 | — | — | gavel + "court का order"; hold |

## s085
Continues: no
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: the exam trap: completing 30 months does not double the money; doubling is at 115. Framing: wide, still.
Layout: heading "exam का बड़ा trap" red 60 px x 160, y 240. Line ink 6 px y 600, x 200–1720 with 0 / 30 (x 596) / 115 (x 1720) ticks. 30 mark: piece:round-postmark scale 0.6 (252×144) above, ring centre x 596, y 450, "30 महीने" in the ring 36 px; under the line "lock-in · जल्दी closure" 44 px y 690; slate "×2" 64 px x 640–760, y 800. 115 mark: piece:stamp-edge-card scale 0.55 (352×220) x 1440–1792, y 330–550, "×2" white 96 px + "115 महीने" 40 px; under the line "×2 · maturity" 44 px y 690 (right-aligned 1720).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line + ticks on screen |
| 0.74 | — | — | heading types |
| 2.74 | — | — | postmark stamps at 30; label fades |
| 5.16 | — | — | slate "×2" fades under 30 |
| 5.82 | — | — | strike on "×2" + slate cross |
| 7.42 | — | — | stamp card pops at 115; "×2 · maturity" fades 7.98; hold |

## s086
Continues: s085
Section label: PART 4 · KVP DOUBLING
Transition: cut
Idea: lock-in at 30; closing in between pays by premature-closure rules and their value table. Framing: wide, still; 0–2.5 s is the one-second-plus hold on the 30-vs-115 lines.
Layout: as s085. Band #fde9a6 over the line x 596–1720, y 580–620; label "बीच में बंद" 44 px y 760 x 1000. Sand panel x 860–1720, y 820–980: "payment: premature closure के नियम" 44 px, "+ value table" 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s085 layout held still |
| 1.10 | — | — | "lock-in · जल्दी closure" label pulses once |
| 2.50 | — | — | band grows 30→115; "बीच में बंद" fades 3.08 |
| 4.38 | — | — | sand panel slides up with line 1 |
| 7.70 | — | — | "+ value table" fades; highlight "value table" 8.12; hold |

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

## s090
Continues: s089
Section label: RECAP · PARTS 3–4
Transition: cut
Idea: rows 2–4 complete. Framing: wide, still.
Layout: as s089.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "सालाना compounding" fades in row 2 |
| 5.40 | — | — | "· पहले 4 साल reinvest माना" fades; row 2 tick 6.92 |
| 8.96 | — | — | row 3 "Form-2" pops, Hindi fades; tick 9.40 |
| 10.12 | — | — | row 4 "KVP" types |
| 11.84 | — | — | pill "7.5% · ×2" pops |
| 14.50 | — | — | "· 115 months" fades; tick 16.36; hold |

## s091
Continues: s090
Section label: RECAP · PARTS 3–4
Transition: cut
Idea: the opening quarter fixes the period; lock-in 30 months, doubling at maturity. Framing: wide, still.
Layout: as s089.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 Hindi "खुलने वाली तिमाही का period" fades; highlight 1.20 |
| 4.68 | — | — | row 5 "30 months" types |
| 6.82 | — | — | "≠ ×2" lands; Hindi line fades 7.68 |
| 8.16 | — | — | row 5 green tick; full envelope holds to cut |
## s092
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: wipe right 0.6
Idea: NSC normally runs its full 5 years; only three grounds allow an early closure. Two sub-shots: `#a` (0) the NSC fact card, `#b` (5.18) the grounds board that s093–s094 fill. Framing: wide, still.
Layout: #a: piece:stamp-edge-card at full size, x 640–1280, y 220–620 ("NSC" white 120 px, "5 years" 56 px, "जमा से 5 साल" 44 px); Hindi line 52 px centred at y 760. #b: left column: the same stamp card at scale 0.6, x 116–500, y 190–430; term pair "Premature / closure" 72 px two lines at y 540/620, Hindi "समय से पहले खाता बंद करना" 44 px two lines at y 700/755. Right: three white row cards x 540–1820, y 190–440, 460–710, 730–980, each with a red number badge (r 34) at x 590.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #a: NSC stamp card on screen |
| 1.22 | — | — | highlight "5 years" |
| 2.78 | — | — | words: "5 साल से पहले, आम तौर पर बंद नहीं" |
| 4.22 | — | — | underline words "बंद नहीं" |
| 5.18 | — | — | cut to #b: left stamp card on screen |
| 6.20 | — | — | three row cards with badges 1, 2, 3 pop, stagger 0.15 |
| 7.34 | — | — | term pair "Premature closure" lands; Hindi fades in at 7.86 |

## s093
Continues: s092
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: the three grounds are listed; the first, death, gets its two cases. Framing: wide, still (the #b layout of s092).
Layout: in each row card: icon (200×200 at scale 0.8) x 630–790; English term 60 px at x 820, row top +105; Hindi 40 px at row top +165; details column x 1200–1800, Hindi 36 px, up to two lines each.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s092 board on screen; "Death", "Forfeiture", "Court order" fade into rows 1–3, stagger 0.2 ("screen पर") |
| 1.30 | — | — | row 1 gets the #fde9a6 band |
| 2.20 | — | — | piece:icon-memorial-lily draws in row 1; "मृत्यु" fades in at 2.70 |
| 2.96 | — | — | detail 1 words in: "Single खाता: holder की death" |
| 6.24 | — | — | detail 2 words in: "Joint खाता: एक या सभी holders की death" |
| 8.46 | — | — | highlight words "एक या सभी" |

## s094
Continues: s093
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: second ground, forfeiture by a pledgee who is a Gazetted Officer, under a pledge made as the scheme says; third, a court order. Framing: wide, still.
Layout: as s093. Row 3 has no detail lines; its term sits alone.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | board as s093 ends; band moves from row 1 to row 2 |
| 1.02 | — | — | piece:icon-pledge-shield draws in row 2; "ज़ब्ती" fades in at 1.52 |
| 2.06 | — | — | detail 1 words in: "Pledgee: Gazetted Officer" |
| 3.20 | — | — | highlight words "Gazetted Officer" |
| 5.52 | — | — | detail 2 words in: "pledge, scheme के हिसाब से" |
| 8.28 | — | — | pulse the shield ("forfeit") |
| 10.06 | — | — | band moves to row 3 |
| 10.74 | — | — | piece:icon-court-gavel draws in row 3; "न्यायालय का आदेश" fades in at 11.24; all holds |

## s095
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: no other reason works. The three grounds sit on top as green pills; three common reasons are struck out in slate. Framing: wide, still.
Layout: three green #2e7d4f pills, English white 44 px: "Death", "Forfeiture", "Court order", centred at y 200–270. Hindi heading 52 px centred at y 350. Three white cards x 310–1610, y 410–550, 590–730, 770–910, Hindi 52 px at x 360; slate cross in a circle at x 1530.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three pills on screen; heading words in: "इनके बाहर कोई कारण नहीं चलता" |
| 2.30 | — | — | card 1 slides up: "पैसे की ज़रूरत" |
| 3.40 | — | — | strike card 1 in slate; its cross draws |
| 4.04 | — | — | card 2 slides up: "3 साल पूरे हो गए" |
| 7.00 | — | — | strike card 2; its cross draws |
| 7.80 | — | — | card 3 slides up: "penalty देने को तैयार" |
| 10.46 | — | — | strike card 3; its cross draws; all hold |

## s096
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: 3 years only sets how the payment is worked out; it is not a general right to withdraw. Framing: wide, a slow 4% push-in toward the two rows (s097 starts fresh, wide).
Layout: sand #f3ead6 panel x 760–1160, y 200–400 with "3 साल" ink Inter 700 110 px. Two white cards x 260–1660: row A y 470–630, row B y 690–850; Hindi 54 px at x 320; tick or cross at x 1560.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {zoom 1} | — | "3 साल" panel on screen |
| 1.88 | — | — | underline "3 साल" ("ध्यान से") |
| 3.70 | — | — | row A words in: "payment निकालने की एक सीमा" |
| 5.58 | — | — | green tick draws on row A |
| 6.50 | — | — | row B words in: "पैसा निकालने की आम अनुमति" |
| 8.98 | {zoom 1.04} slow | — | strike row B in slate; slate cross draws |

## s097
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: first the permission, then the amount. Two cards joined by an arrow; the amount depends on how long the money was held. Framing: wide, still.
Layout: Hindi line 48 px centred at y 230. Left card x 160–860, y 330–930: red badge "1", "अनुमति" 64 px, the three icons (lily, shield, gavel) at scale 0.6 in a row at y 620. Arrow x 880–1040, y 630. Right card x 1060–1760: badge "2", "रकम" 64 px; a duration bar x 1110–1710, y 640, ticks "1 साल", "3 साल", "5 साल" in 34 px grey; "कितना समय पूरा हुआ" 44 px at y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words in: "3 साल के बाद भी: तीनों में से कोई कारण ज़रूरी" |
| 3.04 | — | — | highlight words "कोई कारण" |
| 5.78 | — | — | left card pops with "1 · अनुमति" and its three icons, stagger 0.12 |
| 6.98 | — | — | arrow draws |
| 7.42 | — | — | right card pops: "2 · रकम" |
| 8.02 | — | — | green tick on the left card |
| 10.04 | — | — | the bar grows left to right with its ticks |
| 11.88 | — | — | "कितना समय पूरा हुआ" fades in |

## s098
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: the three payment bands as a rule table, held s098–s101 while a band moves down it. Framing: wide, still.
Layout: rule table card x 160–1760, y 200–650. Header y 200–290: "कितना समय पूरा हुआ" | "क्या मिलेगा" (Hindi 40 px white). Rows 120 px tall (y 290–410, 410–530, 530–650); left column x 200, right column x 820, 46 px: 1 "1 साल से पहले" | "सिर्फ principal"; 2 "1 से 3 साल" | "principal + POSA दर, पूरे महीने"; 3 "3 साल से maturity तक" | "notified table value". The zone below (y 690–990) stays free for s099–s101.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card and header row on screen |
| 0.96 | — | — | all three rows reveal from the left, stagger 0.2 ("table screen पर") |
| 2.22 | — | — | band on row 1 |
| 5.04 | — | — | "सिर्फ principal" turns amber #8a5d00 and pulses |
| 6.26 | — | — | band moves to row 2 |
| 9.16 | — | — | highlight words "1 से 3 साल" |

## s099
Continues: s098
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: band 2's interest is at the Post Office Savings Account rate, for full months only; then band 3 begins. Framing: wide, still.
Layout: table as s098. Below the table, left (x 160–1000, y 700–860): term pair "Post Office Savings Account" 56 px at y 760, "डाकघर बचत खाता" 44 px at y 830.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with band on row 2 |
| 1.50 | — | — | highlight words "principal + POSA दर" |
| 3.38 | — | — | term pair lands below the table; Hindi fades in at 3.88 |
| 5.88 | — | — | highlight words "पूरे महीने" in row 2 |
| 7.22 | — | — | band moves to row 3 |
| 9.38 | — | — | highlight words "maturity तक" |

## s100
Continues: s099
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: band 3 pays the notified table value; back in band 2, the savings rate is whatever rate applied in each period of holding. Framing: wide, still.
Layout: as s099, plus a sand chip at x 1040–1760, y 700–840, Hindi 38 px, two lines: "holding के हर समय में" / "जो दर लागू थी".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with band on row 3; POSA term pair below |
| 0.62 | — | — | "notified table value" turns amber and pulses |
| 4.16 | — | — | band moves back to row 2 |
| 5.92 | — | — | chip pops; its two lines arrive word by word |

## s101
Continues: s100
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: that savings rate, not NSC's 7.7%; and a part month is not counted. Framing: wide, still; the table holds to the cut.
Layout: as s100, plus a card at x 1040–1760, y 860–990: "NSC 7.7%" Inter 700 52 px at x 1080, with "Rates for Oct–Dec 2026 quarter" in grey 34 px beneath; slate cross at x 1700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout as s100 ends; green tick pops on the chip ("वही") |
| 0.81 | — | — | "NSC 7.7%" card fades in with its rate line |
| 5.20 | — | — | strike "NSC 7.7%" in slate; cross draws |
| 6.50 | — | — | band pulses on row 2 |
| 7.79 | — | — | underline words "पूरे महीने" in row 2 |

## s102
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: the setup for the after-3-years table: which NSCs it covers, per ₹1,000 of deposit, interest included. Framing: wide, still.
Layout: Hindi title 60 px centred at y 260. Three white chips with 4 px #ead9a8 borders, x 410–1510, 140 px tall, at y 360, 540, 720; text 52 px at x 470.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title on screen: "3 साल के बाद वाली table" |
| 1.60 | — | — | underline "table" |
| 3.62 | — | — | chip 1 slides up: "1 April 2023 या उसके बाद खुले NSC" |
| 7.20 | — | — | chip 2 slides up: piece:icon-rupee-coin at scale 0.5 + "प्रति ₹1,000 deposit" |
| 9.14 | — | — | chip 3 slides up: "ब्याज समेत"; all hold |

## s103
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: the four-row NSC table (per ₹1,000, with interest), held s103–s106 while the band reads it. Framing: wide, still.
Layout: grey subtitle 38 px at y 210: "NSC · 1 April 2023 से खुले · प्रति ₹1,000 deposit · ब्याज समेत". Rule table x 160–1760, y 250–790. Header y 250–330: "कितना समय पूरा हुआ" | "रकम (ब्याज समेत)". Four rows 115 px; periods 46 px at x 200, values Inter 600 56 px right-aligned at x 1700: "3 साल → 3 साल 6 महीने से कम · ₹1,214.77" / "3 साल 6 महीने → 4 साल से कम · ₹1,254.80" / "4 साल → 4 साल 6 महीने से कम · ₹1,296.16" / "4 साल 6 महीने → 5 साल से कम · ₹1,338.87". The zone y 820–990 stays free.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | subtitle, card and header on screen |
| 0.42 | — | — | all four rows reveal, stagger 0.2 ("चार rows, screen पर") |
| 2.18 | — | — | band on row 1 |
| 6.82 | — | — | ₹1,214.77 turns amber and pulses |
| 8.28 | — | — | band moves to row 2 |

## s104
Continues: s103
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: rows 2 and 3 read. Framing: wide, still.
Layout: as s103.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with band on row 2; ₹1,254.80 turns amber and pulses |
| 1.32 | — | — | band moves to row 3 |
| 3.52 | — | — | highlight words "4 साल 6 महीने से कम" in row 3 |
| 5.86 | — | — | ₹1,296.16 turns amber and pulses |

## s105
Continues: s104
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: row 4 read; for any other amount, the same value in proportion. Framing: wide, still.
Layout: as s104, plus a sand panel below the table, left, x 160–940, y 830–990: Hindi 42 px, two lines: "दूसरी रकम पर:" / "यही value, उसी अनुपात में".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with band on row 3 |
| 0.62 | — | — | band moves to row 4 |
| 3.54 | — | — | ₹1,338.87 turns amber and pulses |
| 7.89 | — | — | sand panel pops; its lines arrive word by word |
| 10.75 | — | — | highlight words "उसी अनुपात" |

## s106
Continues: s105
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: the office uses the table for the account's deposit period; these figures don't apply to an investment under an older table. Framing: wide, still; the whole table holds to the cut.
Layout: as s105, plus a white panel below the table, right, x 980–1760, y 830–990, Hindi 40 px: line 1 "deposit वाली अवधि की table ही" (green tick at x 1710), line 2 "पुरानी table वाला investment: ये आँकड़े नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout as s105 ends |
| 1.22 | — | — | right panel pops with line 1, word by word |
| 3.02 | — | — | highlight words "1 April 2023 से खुले" in the subtitle |
| 4.36 | — | — | green tick on line 1 |
| 4.74 | — | — | line 2 words in |
| 7.50 | — | — | strike line 2 in slate |

## s107
Continues: no
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: case 1 shows permission and payment as separate things: the sole holder dies 8 months after deposit; closure is allowed, but only the principal is paid. Two case cards side by side; this scene fills the left one. Framing: wide, still.
Layout: Hindi title 52 px centred at y 230. Left card x 140–940, y 320–980; right card slot x 980–1780 (empty until s108). Left card: header "पहला case" 44 px red; lily (scale 0.5) + "Sole holder की death" 44 px at y 430; strip at y 560: dot "deposit" (34 px) → dot "8 महीने" (40 px) with a grey dashed tick "1 साल" further right; row A y 700 "अनुमति:" + verdict; row B y 840 "payment:" + verdict.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title words in: "एक example: अनुमति और payment अलग" |
| 2.80 | — | — | highlight words "अलग" |
| 4.04 | — | — | left card pops with "पहला case" |
| 5.06 | — | — | piece:icon-memorial-lily and "Sole holder की death" fade in |
| 6.68 | — | — | strip draws from "deposit" to "8 महीने"; "1 साल" tick fades in grey |
| 9.20 | — | — | row A: "अनुमति: death" + green tick |
| 10.36 | — | — | row B: "payment: सिर्फ principal" on the band |

## s108
Continues: s107
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: why only principal (1 year not complete); then case 2: the holder is alive and wants money at 8 months, which is not a permitted ground. The right card mirrors the left. Framing: wide, still.
Layout: as s107. Right card x 980–1780 has the same rows: header "दूसरा case"; "Holder ज़िंदा: पैसा चाहिए" 44 px at y 430; the same strip; row A "अनुमति:"; row B kept empty for s109.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both examples' layout as s107 ends |
| 0.50 | — | — | underline the left strip's "1 साल" tick ("1 साल पूरा नहीं") |
| 2.54 | — | — | right card pops with "दूसरा case" |
| 3.76 | — | — | "Holder ज़िंदा" words in |
| 6.24 | — | — | right strip draws to "8 महीने" |
| 8.08 | — | — | ": पैसा चाहिए" words in, then highlighted |
| 9.66 | — | — | row A: "अनुमति: कोई कारण नहीं" words in |
| 12.10 | — | — | slate cross on row A |

## s109
Continues: s108
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: case 2's account won't close; then the four checks at the counter, all on screen. Sub-shots: `#ex` (0) the two cases; `#checks` (2.55) the counter photo and the checks table, which s110–s111 keep. Framing: wide, still.
Layout: #ex as s108. #checks: photo at left x 150–750, y 330–780; caption "डाकघर का counter" grey 34 px at y 830. Checks table x 840–1780, y 190–990: header "Counter पर चार checks" (44 px white on red) y 190–280; four rows 175 px, each a red number badge, a main line 46 px and a grey sub-line 34 px: 1 "कारण का proof"; 2 "Deposit की तारीख"; 3 "सही table से हिसाब"; 4 "Closure और payment का record".
Photo: post-office-counter-scale — paper cut-out with a white border and soft shadow, tilted −1.5°, keeping its 4:3 shape; a drawn counter icon stands in if missing.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ex on screen |
| 0.48 | — | — | right row B: "खाता बंद नहीं" + slate cross at 1.26 |
| 2.55 | — | — | cut to #checks: photo and caption on screen |
| 3.21 | — | — | table card with header pops |
| 4.11 | — | — | all four rows reveal, stagger 0.2 |
| 5.41 | — | — | band on row 1 |
| 7.15 | — | — | row 1 sub-line starts: "death का सबूत" |

## s110
Continues: s109
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: the checks continue: the full proof list, the deposit date and the claimant's identity and right, the right table by holding and opening period. Framing: wide, still (#checks layout).
Layout: as s109 #checks; sub-lines wrap to two lines inside their row where needed.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | checks table with band on row 1 |
| 0.36 | — | — | row 1 sub-line adds "· forfeiture request" |
| 2.18 | — | — | adds "· court order" |
| 3.36 | — | — | band moves to row 2 |
| 5.36 | — | — | row 2 sub-line words in: "पैसा माँगने वाले की पहचान और हक़" |
| 8.20 | — | — | band moves to row 3 |
| 8.72 | — | — | row 3 sub-line words in: "सही holding period · सही opening period" |
| 10.48 | — | — | highlight words "opening period" |

## s111
Continues: s110
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: the last check, then the form trap: GSPR-8 is the closure form. Sub-shots: `#checks` (0) as s110; `#trap` (3.74) the form pair, which s112 keeps. Framing: wide, still.
Layout: #trap: red banner x 160–1760, y 190–320, "Form का trap" 56 px white. Left card x 160–920, y 360–850: piece:complaint-form-sheet at scale 0.7 on the left of the card, "GSPR-8" white on its red band; right of it "GSPR-8" Inter 700 80 px, term pair "Premature closure" 52 px / "समय से पहले खाता बंद करना" 40 px; grey "General Rules" 34 px. The right card slot x 1000–1760 stays empty until s112. Remember bar slot y 880–990.
Component: exam-trap — keep the banner and the two cards; replace the stamp numbers with the form sheets; drop the English "EXAM TRAP" kicker; the remember bar comes in s112.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #checks: band moves to row 4 |
| 2.26 | — | — | highlight words "record" |
| 3.74 | — | — | cut to #trap: banner on screen |
| 5.56 | — | — | left card slides from the left with the form sheet and "General Rules" |
| 6.58 | — | — | "Premature closure" lands; Hindi at 7.08 |
| 8.40 | — | — | "GSPR-8" stamps on; holds 2 s to the cut |

## s112
Continues: s111
Section label: PART 5 · NSC PREMATURE CLOSURE
Transition: cut
Idea: NSC Form-3 is the pledge form; don't mix the two; and a pledge doesn't close an NSC. Framing: wide, still; held to the cut.
Layout: as s111 #trap. Right card x 1000–1760, mirroring the left: form sheet "NSC Form-3"; "NSC Form-3" Inter 700 72 px; term pair "Pledge" 52 px / "गिरवी" 40 px. Ink "≠" 120 px at x 960, y 600. Sand remember bar x 160–1760, y 880–990: "Pledge करने से NSC बंद नहीं होता" Hindi 48 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap layout with GSPR-8; right card slides from the right with its form sheet |
| 1.18 | — | — | "NSC Form-3" stamps on |
| 2.48 | — | — | "Pledge" lands; "गिरवी" at 2.98; both cards hold still for 1.8 s |
| 4.92 | — | — | "≠" pops between the cards |
| 6.22 | — | — | remember bar slides up; words in |
| 8.22 | — | — | underline words "बंद नहीं" |
## s113
Continues: no
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: wipe right 0.6
Idea: KVP may close normally after 2 years 6 months; the application goes on KVP Form-3. Framing: wide, static.
Layout: top band y 200–560: term pair **KVP** / किसान विकास पत्र at x 140–520; ink track x 560–1780 at y 420, mark at x 1180 ("2 साल 6 महीने · 30 महीने" above); `piece:icon-padlock` (0.7) on the segment before the mark. Bottom y 620–980: `piece:complaint-form-sheet` (0.75) at x 1380, band "KVP Form-3"; left of it term pair **Accounts Office** / लेखा कार्यालय + Hindi "आवेदन" at x 200–1200.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | KVP term pair on; track drawn (dur 0.8) |
| 1.84 | — | — | mark pops; "2 साल 6 महीने" writes |
| 3.34 | — | — | padlock pops on the early segment |
| 5.72 | — | — | green pill "इसके बाद आम closure" slides in right of mark |
| 7.30 | — | — | form sheet slides up; "आवेदन" fades |
| 8.14 | — | — | Accounts Office term pair (Hindi +0.5) |
| 11.00 | — | — | "KVP Form-3" written on red band, highlight |

## s114
Continues: no
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: before 30 months, only the same three grounds; ground 1 = death. Framing: wide, static; s115 continues this card.
Layout: header y 190–300: `piece:icon-padlock` (0.5) x 160 + "30 महीने से पहले" Hindi 56 px x 300; pill "सिर्फ 3 कारण" x 1300–1760. White card x 160–1760, y 330–980, three rows 210 tall, red number discs 1–3 at x 230; icons at x 360; text from x 500.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | padlock + empty card with grey slots 1–3 on |
| 0.84 | — | — | "30 महीने से पहले" writes |
| 2.44 | — | — | pill "सिर्फ 3 कारण" pops |
| 3.66 | — | — | discs 1–3 pop (stagger 0.12) |
| 5.94 | — | — | row 1: `piece:icon-memorial-lily` fades; **Death** / मृत्यु |
| 7.06 | — | — | grey line "Single holder · या joint में एक या सभी holders" fades |

## s115
Continues: s114
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: grounds 2 and 3 complete the card; these close before 30 months.
Layout: as s114. Row 2: `piece:icon-pledge-shield` + **Gazetted Officer pledgee · forfeiture** / ज़ब्ती. Row 3: `piece:icon-court-gavel` + **Court order** / अदालत का आदेश. All full colour.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s114 card holds; row 2 shield fades, "Gazetted Officer pledgee" types |
| 1.90 | — | — | "forfeiture" + ज़ब्ती fade; highlight words "forfeiture" |
| 3.94 | — | — | row 3 gavel fades; Court order term pair |
| 6.08 | — | — | rows 1–3 each pulse (stagger 0.2) |
| 7.16 | — | — | "30 महीने से पहले" header underline (the one annotation) |

## s116
Continues: no
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: amount on such closure = principal + simple interest at the POSA rate in force over time. Framing: wide.
Layout: question "रकम क्या?" Hindi 64 px centred y 230. Left box x 160–700, y 330–720: `piece:icon-rupee-coin` (0.8) + **Principal** / मूलधन. "+" ink 90 px at x 760. Right box x 820–1760: **Post Office Savings Account** / डाकघर बचत खाता, below **simple interest** / साधारण ब्याज. Sand note x 160–1760, y 780–950.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both empty boxes outlined on |
| 0.50 | — | — | "रकम क्या?" words |
| 1.66 | — | — | coin pops; Principal term pair |
| 2.76 | — | — | "+" pops |
| 3.38 | — | — | POSA term pair (Hindi +0.5) |
| 5.74 | — | — | simple interest term pair; highlight "simple" |
| 7.14 | — | — | sand note: "दर: जो समय-समय पर लागू रही" fades, full by 9.52 |

## s117
Continues: s116
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: interest only for whole months; then the NSC vs KVP contrast begins. Sub-shots: `#amount` 0.00 (s116 layout), `#compare` 3.48.
Layout (#compare): NSC card left x 160–920, KVP card right x 1000–1760, y 200–900, red headers (KVP with `×2` badge); each card: grey top line (time), big line (what is paid). Bottom strip y 920–990 empty till s118.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s116 layout holds |
| 1.14 | — | — | amber chip "सिर्फ पूरे महीने" pops under the interest box |
| 3.48 | — | — | cut to #compare: both cards with headers on |
| 4.08 | — | — | NSC header pulse; 5.34 KVP header pulse |
| 8.02 | — | — | NSC: "1 साल से पहले" writes |
| 9.84 | — | — | NSC: "सिर्फ principal" 56 px fades |

## s118
Continues: s117
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: KVP before 30 months pays principal + Savings Account simple interest; don't apply the NSC rule to KVP.
Layout: as #compare.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | compare cards hold, NSC filled |
| 0.92 | — | — | KVP: "30 महीने से पहले" writes |
| 2.68 | — | — | KVP: "principal +" fades |
| 4.00 | — | — | "Savings Account simple interest" fades; highlight |
| 7.08 | — | — | bottom strip: slate arrow NSC → KVP drawn |
| 9.32 | — | — | slate cross on arrow; strip text "NSC का नियम KVP पर नहीं" fades |

## s119
Continues: no
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: after 30 months the notified table applies; this table is for KVPs opened now. Framing: wide.
Layout: track x 160–1760 at y 330, mark at x 700 "30 महीने"; arrow to the right segment labelled "के बाद". Centre y 480–760: term pair **Notified premature closure table** (72 px) / अधिसूचित समय-पूर्व बंदी तालिका. Pill y 840: "1 April 2023 या उसके बाद खुले KVP".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | track with "30 महीने" mark on |
| 1.42 | — | — | right segment colours red; "के बाद" fades |
| 2.36 | — | — | term pair words in; Hindi +0.5 |
| 5.94 | — | — | pill slides up; highlight "1 April 2023" at 6.60 |

## s120
Continues: no
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: the full KVP premature closure table, all 16 rows, per ₹1,000 deposit, interest included. Held s120–s124 (54 s). Framing: wide, static.
Layout: rule-table card x 110–1810, y 172–1000. Title y 185–265: "KVP premature closure table" Inter 44 bold left; right-aligned Hindi 34 "प्रति ₹1,000 deposit · ब्याज समेत". Two columns (x 130–940, 980–1790), red header y 280–336 "अवधि | रकम", rows 82 px, 44 px: left 2y6m–<3y ₹1,171 · 3y–<3y6m ₹1,208 · 3y6m–<4y ₹1,247 · 4y–<4y6m ₹1,286 · 4y6m–<5y ₹1,328 · 5y–<5y6m ₹1,370 · 5y6m–<6y ₹1,414 · 6y–<6y6m ₹1,459; right 6y6m–<7y ₹1,506 · 7y–<7y6m ₹1,554 · 7y6m–<8y ₹1,604 · 8y–<8y6m ₹1,655 · 8y6m–<9y ₹1,708 · 9y–<9y6m ₹1,763 · 9y6m–before maturity ₹1,819 · On maturity ₹2,000.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, title, headers on; rows reveal from up, stagger 0.08 |
| 1.54 | — | — | highlight "₹1,000" in subline |
| 3.46 | — | — | highlight "ब्याज समेत" |
| 5.04 | — | — | card border pulse (whole table) |

## s121
Continues: s120
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: amounts step up every 6 months; row 1 = 2y6m to 3y, ₹1,171.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | full table holds |
| 0.30 | — | — | amber handwritten "+6 महीने" note with arrow beside rows 1–2 (the annotation) |
| 2.62 | — | — | row 1 band #fde9a6 sweeps |
| 6.18 | — | — | "₹1,171" colours #8a5d00, pulse |

## s122
Continues: s121
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: row 5y–<5y6m ₹1,370; row 9y6m–before maturity ₹1,819. Row 1 keeps full colour; band moves.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds, row 1 still amber value |
| 1.36 | — | — | row 6 (5y–<5y6m) band sweeps |
| 3.06 | — | — | "₹1,370" amber, pulse |
| 5.38 | — | — | row 15 (9y6m–before maturity) band sweeps |
| 10.94 | — | — | "₹1,819" amber, pulse |

## s123
Continues: s122
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: on maturity ₹2,000 = double, only at maturity; each band's lower limit falls in that band.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds |
| 1.76 | — | — | row 16 band; "₹2,000" amber, pulse |
| 4.48 | — | — | amber "×2 · दोगुना" writes in row 16's free middle (x 1330) |
| 5.46 | — | — | highlight words "On maturity" |
| 7.63 | — | — | all lower limits (first figure of each period) colour #8a5d00, stagger 0.05 |

## s124
Continues: s123
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: exactly 3 full years falls in the band starting at 3 years, not the one before.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds |
| 1.32 | — | — | row 2 (3y–<3y6m) band sweeps |
| 4.02 | — | — | green tick pops at row 2's left edge |
| 7.38 | — | — | slate cross pops at row 1's left edge; strike words "<3y" in row 1 at 8.86 |
| 9.80 | — | — | row 1 border pulse (the example's row) |

## s125
Continues: no
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: worked example: ₹10,000 deposit, closed after 2 years 8 months, = 10 units of ₹1,000. Framing: wide.
Layout: white document card x 160–1760, y 190–990; heading "उदाहरण" red 48 px x 220 y 260. Lines (Georgia 56) at x 220: y 360, 460, 560. Right: row chip x 1160–1700, y 420–500 "2y6m–<3y · ₹1,171" (rule-table row style).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading on; "₹10,000 जमा" types |
| 1.72 | — | — | grey "इसी table की शर्तें" fades after line 1 |
| 3.78 | — | — | line 2 "खाता 2 साल 8 महीने बाद बंद" types |
| 5.50 | — | — | row chip slides in; band highlight |
| 7.30 | — | — | line 3 "₹10,000 = ₹1,000 ×" types |
| 9.60 | — | — | "10 units" counts to 10; highlight |

## s126
Continues: s125
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: payment 10 × ₹1,171 = ₹11,710 = principal ₹10,000 + interest ₹1,710.
Layout: lines 1–3 stay; line 4 y 680 x 220; result x 1100 y 680; two boxes y 760–960: x 220–900 and x 980–1700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | example card holds |
| 0.22 | — | — | lines 1–3 colour to grey #6f6a63 |
| 0.50 | — | — | line 4 "Payment = 10 ×" types |
| 3.12 | — | — | "₹1,171" fades amber |
| 6.62 | — | — | green pill "= ₹11,710" pops |
| 9.24 | — | — | box 1: **Principal** / मूलधन ₹10,000 slides up |
| 12.36 | — | — | box 2: **Interest** / ब्याज ₹1,710 slides up; highlight |

## s127
Continues: s126
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: not double; trap: table amount already includes interest; old account uses its opening-period table. Sub-shots: `#example` 0.00, `#trap` 1.11.
Component: exam-trap — banner "परीक्षा का जाल" only (Hindi), two white rows instead of cards, no stamps, no remember bar.
Layout (#trap): red banner x 160–1760, y 190–330; row A y 380–620; row B y 680–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | example holds; slate "×2 नहीं" with slate cross pops beside ₹11,710 |
| 1.11 | — | — | cut to #trap: banner on |
| 2.29 | — | — | row A: "Table की रकम में ब्याज पहले से जुड़ा" words |
| 5.53 | — | — | "₹11,710 + ब्याज" fades, slate strike at 6.47 |
| 7.82 | — | — | row B: "पुराना खाता → उसकी opening अवधि की table" words; green tick at 11.38 |

## s128
Continues: s127
Section label: PART 6 · KVP PREMATURE CLOSURE
Transition: cut
Idea: today's payment date doesn't pick today's table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap card holds |
| 0.74 | — | — | under row B, grey line "आज payment माँगा → आज की table" fades |
| 3.12 | — | — | slate strike on "आज की table" + slate cross |

## s129
Continues: no
Section label: RECAP · PARTS 5–6
Transition: fade 0.5
Idea: recap envelope, 4 keyword rows ticking green. Framing: wide, static (s130–s132 continue).
Layout: `piece:recap-envelope` (1.0) x 210–1710, y 190–990; flap title "दोहराव · भाग 5 और 6" red 48 px; seal "4" white. Rows y 350–950, 150 each: English bold 48 at x 280, Hindi 34 under; pills x 1080–1660; tick x 1620. Rows: **3 grounds** / तीन कारण · **Principal only** / सिर्फ मूलधन · **KVP Form-3** · **Table includes interest** / table में ब्याज शामिल.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, flap title, seal on; 4 grey row lines |
| 5.80 | — | — | row 1: small "NSC" tag fades |
| 8.84 | — | — | "3 grounds" / तीन कारण fades |
| 10.16 | — | — | pill "death" pops; 12.84 "+ forfeiture" extends |

## s130
Continues: s129
Section label: RECAP · PARTS 5–6
Transition: cut
Idea: court order completes row 1; NSC principal only before 1 year; after 3 years a ground is still needed.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope holds |
| 0.30 | — | — | pill "+ court order"; green tick row 1 |
| 2.32 | — | — | row 2: "Principal only" / सिर्फ मूलधन; pill "NSC · 1 साल से पहले" |
| 4.50 | — | — | green tick row 2 |
| 7.24 | — | — | second pill "3 साल बाद भी: एक कारण ज़रूरी" fades under it |

## s131
Continues: s130
Section label: RECAP · PARTS 5–6
Transition: cut
Idea: KVP after 30 months normal closure on Form-3; before 30 months on the three grounds: principal + Savings Account simple interest.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope holds |
| 0.90 | — | — | row 3 pill "30 महीने बाद: आम closure" |
| 4.56 | — | — | "KVP Form-3" fades; tick at 5.26 |
| 6.46 | — | — | pill swaps to "30 महीने से पहले: तीन कारण" |
| 9.62 | — | — | second pill "principal + simple interest" fades |

## s132
Continues: s131
Section label: RECAP · PARTS 5–6
Transition: cut
Idea: table amount includes interest; use the account's opening-period table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4: "Table includes interest" fades |
| 1.28 | — | — | Hindi "table में ब्याज शामिल" fades; tick at 1.72 |
| 3.88 | — | — | pill "खाते की opening अवधि वाली table" pops; holds to cut |
## s133
Continues: no
Section label: PART 7 · PLEDGE
Transition: wipe right 0.6
Idea: Pledge = the investment kept in an eligible body's name as security; who takes it is the pledgee. Framing: wide, static.
Layout: piece:stamp-edge-card ×1.25 at x 140–940, y 300–800 ("Pledge" white Inter 700 96, "गिरवी रखना" pale cream 48 beneath). Right flow: piece:passbook ×0.9 at x 1000–1216, y 300–588 ("investment" 44 under, y 650); piece:icon-pledge-shield ×1.3 at x 1500–1760, y 300–560 ("पात्र संस्था या authority" 44 under, y 640); ink arrow passbook→shield (y 440) with "security" 44 above it. Bottom right y 760–900: "Pledgee" 80 bold, "security लेने वाला" 44 grey under.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card + "Pledge" on screen; Hindi fades 0.5 |
| 0.98 | — | — | pop passbook + "investment" |
| 3.14 | — | — | pop shield + its label |
| 5.74 | — | — | draw arrow, fade "security" |
| 8.58 | — | — | fade "security लेने वाला" |
| 11.10 | — | — | pop "Pledgee" above it, pulse |

## s134
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: the account keeps running; pledge is not withdrawal; the depositor gives an application plus the pledgee's acceptance letter. Framing: wide.
Layout: left piece:passbook ×1.2 at x 200–488, y 300–684, green pill "खाता चालू" under (y 740–810). Middle x 620–1060, y 400–620: piece:icon-rupee-coin ×0.6 + "पैसा निकालना" 56. Right: two piece:complaint-form-sheet ×0.75 at x 1140–1410 and 1480–1750, y 330–690, blank bands; labels under (y 760/820): "Application" 44 bold + "Depositor देता है" 36; "Acceptance letter" 44 bold + "Pledgee का" 36.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | passbook on screen |
| 0.56 | — | — | pop green pill "खाता चालू" |
| 2.72 | — | — | fade coin + "पैसा निकालना" |
| 4.00 | — | — | strike it slate, pop slate cross |
| 5.04 | — | — | slide up form 1 + labels |
| 8.02 | — | — | slide up form 2 + labels |
| 8.72 | — | — | highlight "Acceptance letter" |

## s135
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: the pledge form depends on the scheme: NSC Form-3, KVP Form-4 (all forms on screen over s135–s136). Framing: wide.
Layout: heading y 200 "Pledge का form · scheme के हिसाब से" Hindi 52 ink, small piece:icon-pledge-shield ×0.5 beside it at x 140. Two piece:complaint-form-sheet ×1.3 (468×624), centres x 660 and 1260, y 290–914; form name white Inter 700 64 on the red band; scheme label under each (y 975) "NSC" / "KVP" 56 bold (KVP with small `×2` badge).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + shield on screen |
| 3.28 | — | — | slide up NSC sheet + "NSC" |
| 6.12 | — | — | stamp "Form-3" on its band |
| 7.78 | — | — | slide up KVP sheet + "KVP" |
| 8.90 | — | — | stamp "Form-4" on its band |

## s136
Continues: s135
Section label: PART 7 · PLEDGE
Transition: cut
Idea: the General Rules have their own pledge form, GSPR-7; always read a form number with its scheme or rules. Framing: wide.
Layout: NSC and KVP sheet groups move to centres x 360 and 960; third piece:complaint-form-sheet ×1.3 at centre x 1560 (x 1326–1794), label "General Rules" 56 bold under. Heading swaps to "Form number हमेशा scheme या rules के नाम के साथ" (Hindi 48).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two forms as s135 ended |
| 0.20 | — | — | move NSC + KVP groups by [-300, 0] |
| 1.12 | — | — | slide up third sheet + "General Rules" |
| 3.20 | — | — | stamp "GSPR-7" on its band |
| 5.00 | — | — | swap heading to the new line |
| 7.20 | — | — | highlight "NSC", "KVP" labels |
| 8.00 | — | — | highlight "General Rules" |

## s137
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: who can be a pledgee: five groups, all on screen, read one by one (card carried to s140). Framing: wide.
Layout: heading y 200: "Pledgee" 72 bold + "कौन हो सकता है · 5 groups" 44 grey beside it. Rule table card x 140–1780: rows 1–4 130 tall from y 270, row 5 190 tall (y 790–980). Each row: number, ink icon ~110 px at x 230, English 44 bold from x 330, Hindi 34 beneath. 1 piece:icon-govt-building "President of India · State Governor" / "अपने official पद में". 2 piece:bank-office-icon "RBI · Scheduled Bank · Co-operative Society" / "Co-operative Bank समेत". 3 piece:icon-office-tower "Public या private corporation · Government company" / "सार्वजनिक या निजी निगम, सरकारी कंपनी". 4 piece:icon-town-hall "Local authority" / "स्थानीय प्राधिकरण". 5 piece:icon-house-key "Housing finance company" + two stacked chips at x 1060–1760: "NHB approved" / "Central Government notified" (44, Hindi 32 under each).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 1.74 | — | — | fade card; rows 1–5 slide up, stagger 0.18 |
| 3.98 | — | — | highlight band row 1 |

## s138
Continues: s137
Section label: PART 7 · PLEDGE
Transition: cut
Idea: groups 2 and 3 read on the held pledgee table. Framing: wide.
Layout: as s137.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | band moves to row 2 (row 1 stays full colour) |
| 4.42 | — | — | highlight words "Co-operative Society" |
| 6.36 | — | — | underline "Co-operative Bank समेत" |
| 8.06 | — | — | band moves to row 3 |
| 10.82 | — | — | highlight words "Government company" |

## s139
Continues: s138
Section label: PART 7 · PLEDGE
Transition: cut
Idea: group 4, then group 5 with its two conditions both highlighted. Framing: wide.
Layout: as s137.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | band moves to row 4 |
| 1.84 | — | — | band moves to row 5 |
| 4.18 | — | — | highlight chip "NHB approved" (#fde9a6), green tick draws |
| 7.20 | — | — | highlight chip "Central Government notified", green tick draws |

## s140
Continues: s139
Section label: PART 7 · PLEDGE
Transition: cut
Idea: the last condition matters: being a housing finance company alone is not enough; then a minor's / unsound-mind account. Framing: wide, three sub-shots.
Sub-shots: #a (the table) 0; #b 2.92; #c 7.66.
Component: myth-fact — #b only: Hindi pills (no MYTH/FACT words), slate strike/cross, green right card.
Layout #b: slate card x 160–1760, y 260–520 "सिर्फ Housing finance company" 56 + "→ pledgee नहीं" 48; green-edged card y 580–940 with piece:icon-house-key + both chips "NHB approved" + "Central Government notified" = "pledgee ✓". #c: piece:person-icons #guardian ×1.4 at x 200–490, y 400–820; heading right x 640 y 330 "Minor या unsound mind" 64 bold + "वाले खाते का pledge" 48.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, row 5 band |
| 0.52 | — | — | pulse both chips |
| 2.92 | cut #b | — | slate card on screen |
| 6.38 | — | — | strike the "pledgee नहीं" line slate + cross; fade green card |
| 7.66 | cut #c | — | guardian icon + heading fade |
| 10.40 | — | — | highlight "pledge" |

## s141
Continues: s140
Section label: PART 7 · PLEDGE
Transition: cut
Idea: the guardian writes two things. Framing: wide (#c layout).
Layout: right of the guardian, document card x 640–1760, y 440–960: heading "Guardian" 52 bold + "लिखकर देता है" 40 grey; two numbered lines Hindi 48: "1 जिसका खाता है, वो जीवित है" (y 700), "2 pledge उसी की भलाई के लिए है" (y 840).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #c on screen; card slides up with heading |
| 1.42 | — | — | pop numbers 1, 2 |
| 2.48 | — | — | words line 1 |
| 5.34 | — | — | words line 2 |
| 6.98 | — | — | highlight "भलाई" |

## s142
Continues: s141
Section label: PART 7 · PLEDGE
Transition: cut
Idea: both are needed; the authorised officer checks four things. Framing: wide; sub-shot #d at 1.82.
Layout #d: heading y 220 "Authorised officer" 72 bold + "अधिकृत अधिकारी · क्या जाँचता है" 44 grey. Rule table x 200–1720, 4 rows 150 tall from y 340, each with a check circle at x 280: "Application" · "Pledgee की acceptance" · "Pledgee की पात्रता" · "Guardian का certificate (ज़रूरत हो तो)".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | guardian card as s141 |
| 0.46 | — | — | green ticks draw on lines 1, 2; pop green pill "दोनों ज़रूरी" (y 920) |
| 1.82 | cut #d | — | heading + empty table frame |
| 4.60 | — | — | row 1 slides in, tick |
| 5.80 | — | — | row 2, tick |
| 8.00 | — | — | row 3, tick |
| 10.54 | — | — | row 4, tick |

## s143
Continues: no
Section label: PART 7 · PLEDGE
Transition: fade 0.4
Idea: the officer writes the endorsement in the account record, and on the certificate where there is one. Framing: wide.
Layout: document card x 160–1760, y 190–470: "Endorsement" 48 bold red + "पृष्ठांकन" 34 grey; Georgia 54 "Transferred as security to " + amber Hindi placeholder "[pledgee का नाम]" 44 (y 400). Below: piece:pda-passbook ×0.62 at x 180–986, y 540–974; piece:security-certificate ×0.9 at x 1200–1668, y 580–904, "savings certificate" 44 under (y 960).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | open record on screen |
| 1.24 | — | — | slide down card + "Endorsement" term |
| 2.94 | — | — | type Georgia line; write short red ink line on right page |
| 6.08 | — | — | pop placeholder, highlight it |
| 8.14 | — | — | slide in certificate + label |

## s144
Continues: s143
Section label: PART 7 · PLEDGE
Transition: cut
Idea: the certificate is endorsed too; until transferred back, the pledgee counts as the depositor. Framing: wide; sub-shot #b at 1.20.
Layout #b: sand band x 160–1760, y 200–290 "जब तक खाता वापस transfer न हो" 48. Left: piece:passbook ×1.1 at x 260–524, y 420–772 with piece:icon-pledge-shield ×0.5 on its corner. Right: grey "scheme के कामों के लिए" 44 (y 420); piece:name-plate ×1.2 at x 900–1524, y 480–684 "Pledgee" 64 bold; under it (y 780–900) "= Depositor" 64 bold + "जमाकर्ता माना जाता है" 44 grey.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s143 layout |
| 0.40 | — | — | stamp small red endorsement line on the certificate |
| 1.20 | cut #b | — | passbook + shield on screen; band fades 1.36 |
| 4.96 | — | — | fade grey line |
| 6.54 | — | — | pop name-plate "Pledgee" |
| 7.40 | — | — | words "= Depositor"; 8.02 Hindi fades |

## s145
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: releasing a pledge = transfer back; needs two written things. Framing: wide.
Layout: heading y 230 "Pledge छुड़ाना" 64 bold + "= वापस transfer" 64 amber; grey "दो चीज़ें चाहिए" 44 (y 320). Red number badges at x 220 (y 510, 790). Document cards x 300–1760: 1 y 400–620 "Pledgee की लिखित authority" 56; 2 y 680–900 "Authorised officer की पहले से ली गई लिखित sanction" 52 (two lines).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Pledge छुड़ाना" on screen |
| 1.89 | — | — | words "= वापस transfer" |
| 3.19 | — | — | fade "दो चीज़ें चाहिए"; pop badges 1, 2 (stagger 0.3) |
| 5.02 | — | — | slide in card 1 |
| 8.06 | — | — | slide in card 2 |
| 9.67 | — | — | highlight "पहले से" |
| 10.88 | — | — | highlight "लिखित" in both cards |

## s146
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: the officer records the transfer back: NSC "transferred back to …", KVP "Re-transferred to …". Framing: wide.
Layout: y 190–300 "Transfer back" 64 bold + "authorised officer दर्ज करता है" 44 grey. piece:pda-passbook ×0.45 at x 667–1252, y 330–645. Document cards (white, red top edge, red header): NSC left x 160–930, KVP right x 990–1760 (`×2` badge), y 690–980; Georgia 50: "transferred back to …" / "Re-transferred to …".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Transfer back" + record on screen |
| 1.04 | — | — | fade Hindi line |
| 2.30 | — | — | write red ink line on record page |
| 3.67 | — | — | slide up NSC card |
| 6.19 | — | — | type "transferred back to …" |
| 7.67 | — | — | slide up KVP card |
| 9.41 | — | — | type "Re-transferred to …"; 10.19 highlight "Re-" |

## s147
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: a blind person, or one who can't run the account through physical weakness, can pledge through an authorised literate person. Framing: wide.
Photo: braille-book-open-cutout — paper cut-out (vs-cutout), x 160–760, y 330–775, tilt −2°, grey caption "Braille" 34.
Layout: right x 880–1760: "Blind व्यक्ति" 64 bold (y 330); Hindi 44, two lines "या जो शारीरिक कमज़ोरी से / खुद खाता नहीं चला सकता" (y 420–490); down arrow; piece:name-plate ×1.3 at x 900–1576, y 600–821 "Authorised व्यक्ति" 52 + "पढ़ा-लिखा" 40; green pill "pledge कर सकता है" y 870–950.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo + "Blind व्यक्ति" on screen |
| 2.06 | — | — | words the Hindi lines |
| 6.94 | — | — | draw arrow, pop name-plate "Authorised व्यक्ति" |
| 8.28 | — | — | fade "पढ़ा-लिखा" |
| 9.68 | — | — | pop green pill |

## s148
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: what goes with it: written authority and its limit, attested specimen signature, photo. Framing: wide.
Layout: three white cards y 300–900: x 140–660, 700–1220, 1260–1780. 1: piece:complaint-form-sheet ×0.6, "Authority" 52 bold, "और उसकी सीमा, लिखकर" 44. 2: an ink signature path, "Attested specimen signature" 48 bold (2 lines), "प्रमाणित नमूना हस्ताक्षर" 36. 3: a blank photo-frame drawing (grey faceless outline), "Photo" 52 bold, "फ़ोटो" 36.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 1 with "Authority" on screen |
| 1.54 | — | — | fade "और उसकी सीमा, लिखकर" |
| 2.50 | — | — | highlight "लिखकर" |
| 4.04 | — | — | slide up card 2 |
| 5.72 | — | — | write signature; fade its terms |
| 8.58 | — | — | slide up card 3 + terms |

## s149
Continues: no
Section label: PART 7 · PLEDGE
Transition: cut
Idea: three topics (pledge, forfeiture, nomination); pledge gives no automatic premature payment; forfeiture only by that pledgee. Framing: wide.
Layout: pill strip y 180–300 (kept to s152): cream pills "Pledge/गिरवी" x 300–700, "Forfeiture/ज़ब्ती" 760–1160, "Nomination/नामांकन" 1220–1620 (44 + 34); active pill gets #fde9a6. Left panel x 140–940, y 350–980: piece:icon-pledge-shield ×0.9 → arrow → "premature payment" 48 + "अपने आप नहीं मिलता" 40. Right panel x 980–1780: "Premature closure वाला forfeiture" 52 (2 lines), "सिर्फ उस pledgee का" 44 amber; space reserved below (y 820) for s150's line.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Pledge" pill on screen, active |
| 1.00 | — | — | pop "Forfeiture" pill |
| 2.63 | — | — | pop "Nomination" pill |
| 3.93 | — | — | fade left panel: shield, arrow, "premature payment" |
| 6.93 | — | — | strike it slate + cross; fade Hindi |
| 7.80 | — | — | active band → Forfeiture; fade right panel heading |
| 10.13 | — | — | words "सिर्फ उस pledgee का" |

## s150
Continues: s149
Section label: PART 7 · PLEDGE
Transition: cut
Idea: forfeiture only by a pledgee who is a Gazetted Officer; an ordinary pledge to a bank and that forfeiture are two different events. Framing: wide; s149 panels = #a, sub-shot #b at 2.50 (pill strip stays).
Layout #b: left card x 140–900, y 360–860: piece:bank-office-icon ×0.6 + "Bank के पास आम pledge" 52. Right card x 1020–1780: piece:name-plate ×1.1 "Gazetted Officer" 52 bold + "का forfeiture" 48. Slate "≠" 96 at x 960, y 610. Sand band y 890–980 "दो अलग घटनाएँ" 52.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s149 layout |
| 0.78 | — | — | type "जो Gazetted Officer हो" (y 820); highlight "Gazetted Officer" 1.59 |
| 2.50 | cut #b | — | left card on screen |
| 5.18 | — | — | slide in right card |
| 7.85 | — | — | pop "≠"; fade band |

## s151
Continues: s150
Section label: PART 7 · PLEDGE
Transition: cut
Idea: an eligible pledgee is not the forfeiture Gazetted Officer; transfer as security cancels the old nomination. Framing: wide; sub-shot #c at 5.39.
Layout #c: "Security में transfer होते ही" 52 (centre x 960, y 400); piece:name-plate ×1.3 at x 622–1298, y 480–701 "पुराना nomination" 52; slate pill "cancel" 48 at y 780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #b compare as s150 |
| 0.44 | — | — | highlight left card text |
| 2.98 | — | — | highlight right card text |
| 4.53 | — | — | pulse "≠" |
| 5.39 | cut #c | — | kicker on screen; active pill → Nomination |
| 7.45 | — | — | pop name-plate |
| 8.57 | — | — | strike name slate, plate strip → slate; pop "cancel" pill |

## s152
Continues: s151
Section label: PART 7 · PLEDGE
Transition: cut
Idea: a new nomination is needed; pledge basic fee ₹100 plus tax. Framing: wide.
Layout: #c group moves to centre x 520 (x 170–870). New piece:name-plate ×1.2 at x 210–834, y 790–994 "नया nomination" 48 + green tick. Right: piece:stamp-edge-card ×0.95 at x 1120–1728, y 400–780: "Pledge fee" white 52, "मूल शुल्क" pale 40, "₹100" white 120; "+ लागू tax" 56 ink at y 860.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | struck old nomination as s151 |
| 0.22 | — | — | move #c group by [-440, 0] |
| 0.58 | — | — | pop new name-plate, draw green tick |
| 2.80 | — | — | pop stamp card + "Pledge fee" |
| 3.64 | — | — | fade "मूल शुल्क" |
| 4.62 | — | — | stamp "₹100" |
| 6.64 | — | — | fade "+ लागू tax" |
## s153
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: wipe right 0.6
Idea: "Transfer" has two meanings; first one: the account moves from one post office to another. Framing: wide, still.
Layout: shot #open (0–2.28): term pair left x 140–900, y 330–560; photo right x 1000–1780, y 210–830. Shot #twoways (2.28–): row 1 (y 190–570) office row: `piece:icon-govt-building` A x 300–600, B x 1320–1620 (y 240–540), arrow x 660–1260 y 470 with passbook riding it; term pair "Office transfer" centred above the arrow (y 200–330). Row 2 (y 600–980) stays free for s154.
Photo: mumbai-gpo-building — paper cut-out, white border, tilt −1.5°, caption "Mumbai GPO" + credit; the drawn `icon-govt-building` stands in if missing.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | photo and term pair "Transfer" (Inter 700 88) on screen; 0.5 s later "अंतरण" fades in |
| 0.76 | — | — | pill "दो अलग मतलब" (Hindi 44) pops under the term |
| 2.28 | cut to #twoways | — | building A (label "पुराना office", Hindi 40) with `piece:passbook` (scale 0.6) at its base |
| 4.18 | — | — | building B pops, label "नया office" |
| 4.90 | — | — | arrow draws; passbook moves A→B along it |
| 7.00 | — | — | term pair "Office transfer" writes; 7.32 "खाता रखने वाला office बदलता है" (44 grey) fades in |

## s154
Continues: s153
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: the second meaning: the account goes to another person's name (holder changes); the two have different procedures; office transfer comes first. Framing: wide, still.
Layout: row 1 as s153 (office). Row 2 (y 600–980): `piece:name-plate` A x 140–608 (scale 0.9, "पहला holder"), name-plate B x 1312–1780 ("नया holder"), arrow x 660–1260 y 860 with a second passbook (scale 0.5); term pair "Holder transfer" above the arrow (y 620–740). Pill "≠ procedure अलग" at x 860–1060 between the rows (y 575).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | row 1 complete from s153 |
| 0.82 | — | — | name-plate A pops with passbook beside it |
| 1.42 | — | — | name-plate B pops |
| 2.48 | — | — | arrow draws; passbook moves A→B |
| 3.46 | — | — | term pair "Holder transfer" writes; 3.96 "खाते का holder बदलता है" (44 grey) |
| 5.08 | — | — | "≠ procedure अलग" pill pops between the rows (Hindi 44) |
| 7.02 | — | — | row 1 gets #fde9a6 band (highlight); row 2 colours to grey |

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

## s158
Continues: s157
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: the full list of seven is on screen: the account's papers, its updated account and the balance transfer instrument (second beat of the list). Framing: wide, still.
Layout: as s157 #records; rows 5–7 fill the card's lower half.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | records shot with rows 1–4 |
| 0.47 | — | — | list card outline pulses |
| 3.11 | — | — | rows 1–4 get the #fde9a6 band together ("papers") |
| 3.91 | — | — | rows 1–4 colour to grey ink |
| 4.45 | — | — | row 5 types: Updated statement or ledger · अद्यतन विवरण या खाता-बही; band on it at 4.81 |
| 5.67 | — | — | row 6 types: Certified certificate copy (जहाँ लागू) · प्रमाणित certificate प्रति |
| 6.47 | — | — | row 7 types: Balance transfer instrument · शेष राशि अंतरण का साधन; band moves to it at 7.01 |

## s159
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: if the original opening form can't be found, the old office checks its details and issues a non-availability certificate, GSPR-16. Framing: wide, still.
Layout: shot #missing (0–5.42): question line top x 140–1780, y 190–290; `piece:complaint-form-sheet` scale 1.2 at x 300–732, y 360–936 (band "Opening form"); `piece:icon-govt-building` scale 1.2 at x 1120–1480, y 380–740, label y 780, pill y 860. Shot #gspr16 (5.42–): term pair top centre y 190–380; form sheet x 560–920, y 440–920; `piece:round-postmark` x 1000–1420, y 560–800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | form sheet on screen; question "Original opening form न मिले?" (56) writes word by word |
| 1.44 | — | — | form colours to slate; slate cross in a circle pops on it |
| 2.32 | — | — | building pops, label "पुराना office" (44) |
| 3.58 | — | — | pill "details जाँचता है" pops; 3.88 green tick |
| 5.42 | cut to #gspr16 | — | term pair "Non-availability certificate" (Inter 700 80); 5.92 "अनुपलब्धता प्रमाणपत्र" (48 grey) |
| 6.26 | — | — | blank form sheet slides up |
| 8.50 | — | — | band writes "GSPR-16"; postmark stamps with "GSPR-16" in its centre |

## s160
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: the new office can take a fresh opening form with identity documents; then holder transfer: both schemes accept it only in four cases. Framing: wide, still.
Layout: shot #newform (0–5.76): `piece:icon-govt-building` x 160–520 (scale 1.2, y 360–720), label y 760; drawn ID card (ink 3 px, sand photo box, grey lines) x 700–1060, y 420–660, label y 700; `piece:complaint-form-sheet` scale 1.2 at x 1240–1672, y 330–906. Shot #cases (5.76–): term pair top-left x 140–1100, y 180–330; NSC / KVP pills right x 1300–1780; rule table x 140–1780, y 380–940 (header 80, 4 rows × 120).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | building with "नया office" on screen |
| 0.96 | — | — | ID card draws; label "पहचान documents" (44) |
| 3.14 | — | — | form slides in, band "Opening form"; green pill "नया" pops on it |
| 5.76 | cut to #cases | — | term pair "Holder transfer" (Inter 700 88); 6.28 "holder का अंतरण" (48 grey) |
| 7.38 | — | — | pills NSC (left) and KVP (right, small ×2 badge) pop; "दोनों" (40 grey) between |
| 9.28 | — | — | table grows: header "हालात" / "किसके नाम" (white 40); numbers 1–4 pop down the left |

## s161
Continues: s160
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: the four cases are on screen; first: death of the single holder or of all joint holders → nominee or legal heirs. Framing: wide, still.
Layout: as s160 #cases. Rows: icon (scale 0.4, x 170) then left cell x 260–1000 and right cell x 1040–1760, Hindi 40 with English terms inline.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | table with numbers 1–4 |
| 0.56 | — | — | all four rows type in (stagger 0.15): 1 सभी holders की death · nominee या legal heirs; 2 Court order · court या order वाला व्यक्ति; 3 सही pledge · pledgee; 4 एक joint holder की death · बचे holders |
| 1.22 | — | — | row 1 gets the #fde9a6 band |
| 4.40 | — | — | `piece:icon-memorial-lily` draws at row 1 (and row 4, quiet grey) |
| 5.30 | — | — | row 1 right cell pulses |

## s162
Continues: s161
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: cases 2–4 read through: court order, valid pledge (by pledge rules), death of one joint holder → surviving holders. Framing: wide, still.
Layout: as s161; row 3 gains a second grey line under its right cell.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | band moves to row 2; row 1 stays full colour |
| 0.72 | — | — | `piece:icon-court-gavel` draws at row 2 |
| 1.72 | — | — | row 2 right cell pulses |
| 4.76 | — | — | band moves to row 3; `piece:icon-pledge-shield` draws |
| 5.96 | — | — | "pledge के नियमों से" (32 grey) fades in under "pledgee" |
| 8.22 | — | — | band moves to row 4; lily at row 4 colours in |
| 10.70 | — | — | row 4 right cell "बचे holders" pulses |

## s163
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: the condition: the new holder must be eligible for the scheme; there is no general right to sell or gift the account. Framing: wide, still.
Layout: top: white card x 140–1780, y 190–480: red kicker "शर्त" (44) and "नया holder scheme में पात्र हो" (Hindi 60). Bottom: `piece:passbook` scale 1.0 x 260–500, y 560–880; pills "बेचना" x 640–980 and "gift" x 1060–1400 (y 620–720); line y 800–880 x 640–1780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card with "शर्त" kicker on screen |
| 1.48 | — | — | condition line writes word by word |
| 2.98 | — | — | green tick pill "पात्र" pops at the line's end |
| 4.06 | — | — | passbook slides up |
| 5.12 | — | — | pill "बेचना" pops; 6.40 pill "gift" pops |
| 7.36 | — | — | line "कोई आम हक़ नहीं" (Hindi 52) writes |
| 8.02 | — | — | slate strike across both pills; slate cross in a circle pops by the passbook |

## s164
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: fade 0.4
Idea: nomination: under the General Rules up to 4 persons can be nominated, each with a percentage share. Framing: wide, still.
Layout: left x 140–760: term pair y 190–340, "General Rules" line y 380–430, big "4" (Inter 900 220, red) y 460–700 with "व्यक्तियों तक" (48) y 720. Right x 860–1800: four `piece:name-plate` (scale 0.9, 468×153) at y 210 / 400 / 590 / 780, each with a "% share" pill at x 1380–1700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | term pair "Nomination" (Inter 700 92); 0.5 s later "नामांकन" (52 grey) |
| 0.52 | — | — | "General Rules" (Inter 700 44 grey) types |
| 2.42 | — | — | "4" counts 1→4; "व्यक्तियों तक" fades in at 3.34 |
| 3.76 | — | — | four name-plates pop (stagger 0.15), each "Nominee" (Inter 700 44) |
| 6.62 | — | — | pills "% share" pop on each plate (stagger 0.12, highlight) |

## s165
Continues: s164
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: each nominee also takes either as owner or as trustee of the legal heirs; making, changing or cancelling a nomination is by GSPR Form-10. Framing: wide, still.
Layout: shot #nominees: as s164; "4" moves up to y 440–620; two pills x 140–760 at y 780–860 and 890–980. Shot #form10 (6.30–): `piece:complaint-form-sheet` scale 1.3 x 200–668, y 300–924; right x 820–1780: three pills y 300 / 420 / 540; term pair y 680–880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | nominees layout; "4" moves up |
| 1.70 | — | — | pill "owner की तरह" pops |
| 3.30 | — | — | "या" (grey); 4.96 pill "legal heirs के trustee की तरह" pops |
| 6.30 | cut to #form10 | — | blank form; pill "Nomination करना" |
| 7.72 | — | — | pill "बदलना" pops |
| 9.20 | — | — | pill "cancel करना" pops |
| 10.62 | — | — | band writes "GSPR Form-10"; term pair "GSPR Form-10" (Inter 700 92) writes; 11.12 "नामांकन का फ़ॉर्म" (44 grey) |

## s166
Continues: s165
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: when does the nominee get the money? On the sole holder's death, or the death of all holders of a joint account. Framing: wide, still.
Layout: shot #form10 (0–0.78) as s165. Shot #payout (0.78–): question y 190–280 (x 140–1780); left panel x 140–900, right panel x 1020–1780 (y 340–760); bottom centre `piece:name-plate` "Nominee" x 700–1220, y 820–990 with `piece:icon-rupee-coin` (scale 0.5) at its right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | Form-10 shot holds |
| 0.78 | cut to #payout | — | "Nominee" plate with coin; question "Nominee को पैसा कब मिलता है?" (Hindi 56) writes word by word |
| 2.92 | — | — | left: name-plate "Sole holder", strip turns slate at 4.24; small `piece:icon-memorial-lily` beside |
| 4.96 | — | — | "या" (grey 44) between panels |
| 5.50 | — | — | right: three small name-plates "Joint holder" (scale 0.55, stacked) |
| 6.98 | — | — | all three strips turn slate; lily at 7.70; arrows draw from both panels to the Nominee plate |

## s167
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: if a joint holder is alive, that holder comes first; the nominee does not take a living joint holder's place. Framing: wide, still.
Layout: three `piece:name-plate` (scale 0.92) in a row at y 300–456: "Joint holder 1" x 140–618, "Joint holder 2" x 720–1198, "Nominee" x 1302–1780; pills y 500–580 under each; dashed arrow above (y 250) from Nominee to holder 2; bottom line y 820–900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | holder 1 and holder 2 plates on screen |
| 0.94 | — | — | pill "ज़िंदा" (ink, 40) under holder 2 |
| 2.82 | — | — | swap to green pill "पहले उसका हक़" with tick |
| 3.92 | — | — | Nominee plate pops right |
| 5.42 | — | — | holder 1 strip turns slate; `piece:icon-memorial-lily` (scale 0.4) beside it |
| 6.28 | — | — | dashed arrow draws Nominee → holder 2 |
| 9.16 | — | — | slate strike on the arrow + slate cross in a circle; line "Nominee ज़िंदा joint holder की जगह नहीं लेता" (Hindi 48) writes |

## s168
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: a minor nominee can have a person appointed to receive the money during the minority; an NRI can also be a nominee. Framing: wide, still.
Layout: left half x 140–900: `piece:name-plate` "Nominee" y 200–353, pill "minor · नाबालिग" y 380; coin x 400 y 520; second name-plate "नियुक्त व्यक्ति" y 680–833. Right half x 1020–1780: `piece:icon-globe-plane` x 1300–1500, y 200–400; term pair y 430–600; pill y 640–720; free y 760–990 for s169.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | Nominee plate on screen |
| 0.44 | — | — | pill "minor · नाबालिग" pops |
| 3.24 | — | — | `piece:icon-rupee-coin` (scale 0.5) pops |
| 5.32 | — | — | plate "नियुक्त व्यक्ति" pops; 5.58 coin moves down to it |
| 7.76 | — | — | globe draws; term pair "NRI" (Inter 700 88), "अनिवासी भारतीय" (48 grey) at 8.26 |
| 8.38 | — | — | green tick pill "nominee बन सकता है" pops |

## s169
Continues: s168
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: an NRI nominee is paid on a non-repatriation basis; being a nominee doesn't give the NRI a right to open a new account. Framing: wide, still.
Layout: shot #nri as s168, term pair "Non-repatriation basis" at x 1020–1780, y 780–960. Shot #rights (2.78–): right card x 140–900 (sand), wrong card x 1020–1780 (white), y 300–900; small globe top centre x 860–1060, y 180–280.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | s168 layout |
| 0.78 | — | — | "Non-repatriation basis" (Inter 700 56) types; 1.28 "अप्रत्यावर्तनीय आधार" (40 grey) |
| 2.78 | cut to #rights | — | globe; left card: green tick + "nominee बन सकता है" (Hindi 52) |
| 4.48 | — | — | right card: `piece:passbook` (scale 0.8) + "नया खाता खोलना" (Hindi 52) |
| 7.28 | — | — | slate strike on "नया खाता खोलना" + slate cross in a circle |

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

## s173
Continues: s172
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: the surviving holder(s) become the owners and may run or close the account under the scheme rules. Framing: wide, still.
Layout: #joint from s172; term pair "Owner" centre x 560–1360, y 560–720; two pills y 820–920: "खाता चला सकते हैं" x 300–900, "बंद कर सकते हैं" x 1020–1620.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | joint plates and question |
| 0.46 | — | — | plate 3 pulses; label "बचे holder(s)" (40) under it |
| 3.90 | — | — | arrow draws from plate 3 down; term pair "Owner" (Inter 700 88), "मालिक" (48 grey) at 4.40 |
| 5.62 | — | — | "scheme के नियमों से" (36 grey) above the pills |
| 7.24 | — | — | green pill "खाता चला सकते हैं" pops |
| 8.80 | — | — | green pill "बंद कर सकते हैं" pops |

## s174
Continues: no
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: keep two numbers apart: nominees up to 4; those who can keep the account running after death, up to 3 (number pair card). Framing: wide, still.
Layout: heading y 190–270; two `piece:stamp-edge-card` (scale 1.15, 736×460): left x 160–896, right x 1024–1760, y 340–800, white text; grey sub-lines under each y 840–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | both blank stamp cards; heading "दो numbers अलग रखिए" (Hindi 52) writes by words |
| 2.36 | — | — | left card: "Nominees" (Inter 700 72 white), "नामांकित व्यक्ति" (40 pale) |
| 3.26 | — | — | "4" (Inter 900 200) counts up; 3.96 "तक" (Hindi 60) |
| 4.96 | — | — | right card: "चालू रखने वाले" (Hindi 60 white) writes |
| 5.46 | — | — | sub-line under right card "death के बाद · nominees या heirs" (36 grey) |

## s175
Continues: s174
Section label: PART 8 · TRANSFER, NOMINATION, DEATH
Transition: cut
Idea: the second number lands: 3, no more (completes s174's card). Framing: wide, still.
Layout: as s174.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | right card: "3" (Inter 900 200) pops |
| 0.70 | — | — | "तक" (Hindi 60) writes beside it |
| 1.12 | — | — | both cards pulse once |

## s176
Continues: no
Section label: RECAP · PARTS 7–8
Transition: fade 0.5
Idea: recap envelope for Pledge: NSC Form-3, KVP Form-4, with the pledgee's acceptance letter. Framing: wide, still.
Layout: `piece:recap-envelope` at x 210–1710, y 190–990; flap title y 210–330; five rows from y 400, 118 px each (English Inter 700 44, Hindi 32 grey beneath, yellow pills x 1060–1660, green tick x 1600).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | envelope; flap title "दोहराव · Part 7 और 8" (Hindi 48 red) |
| 3.16 | — | — | wax seal stamps |
| 6.10 | — | — | row 1 "Pledge" / "गिरवी" |
| 7.78 | — | — | pill "NSC Form-3" pops; 10.24 pill "KVP Form-4" pops to its right; green tick at 10.74 |
| 12.10 | — | — | row 2 "Acceptance letter" / "pledgee का स्वीकृति पत्र"; tick at 13.56 |

## s177
Continues: s176
Section label: RECAP · PARTS 7–8
Transition: cut
Idea: recap continues: fee ₹100 + tax; guardian's certificate (person alive, pledge for their benefit); release needs the pledgee's written authority and the officer's prior written sanction. Framing: wide, still.
Layout: as s176, rows 3–5 below rows 1–2 (5 rows, y 400–990).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | rows 1–2 ticked |
| 0.24 | — | — | row 3 "Fee" / "शुल्क"; pill "₹100 + tax"; tick at 1.88 |
| 3.04 | — | — | row 4 "Guardian certificate" / "संरक्षक का प्रमाणपत्र" |
| 4.52 | — | — | pill "व्यक्ति जीवित"; 7.20 pill "उसी की भलाई"; tick at 7.40 |
| 7.86 | — | — | row 5 "Release" / "वापसी" |
| 10.00 | — | — | pill "pledgee की लिखित authority"; 13.80 pill "पहले की लिखित sanction"; tick at 13.80 |

## s178
Continues: s177
Section label: RECAP · PARTS 7–8
Transition: cut
Idea: recap of Part 8: office transfer GSPR Form-5; holder transfer only in four cases; nominees up to 4, those continuing up to 3. Same envelope, its second page: the cut brings the envelope back with four fresh rows (Part 8), nothing leaves mid-scene. Framing: wide, still.
Layout: same envelope; four rows from y 400 (138 px each); flap title and seal as s176.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | envelope with four empty ruled rows; row A "Office transfer" / "office का अंतरण" |
| 1.20 | — | — | pill "GSPR Form-5" pops; tick at 2.46 |
| 3.72 | — | — | row B "Holder transfer" / "holder का अंतरण"; 5.70 pill "सिर्फ 4 हालात"; tick at 6.58 |
| 7.32 | — | — | row C "Nominees" / "नामांकित व्यक्ति"; 7.84 pill "4 तक"; tick at 8.72 |
| 9.20 | — | — | row D "चालू रखने वाले" (Hindi 44); 10.96 pill "3 तक"; tick at 11.18 |
## s179
Continues: no
Section label: KEY POINTS
Transition: wipe right 0.6
Idea: Key-points board, screen A (deposit). Board look for s179–s188: heading row + 2×2 grid of `piece:stamp-edge-card` (scale 0.85 = 544×340); each card: scheme tag cream Inter 34 px top-left, main fact white Inter 700 80 px, Hindi lines white 40 px (lh 1.3); a green #2e7d4f tick disc (r 30, white 4 px ring) pops at the card's top-right when its point is said. Framing: wide, static.
Layout: heading `याद रखने वाली बातें` red 52 px x 380, y 240; pills `NSC` x 1180–1330, `KVP ×2` x 1350–1540, y 186–250. Cards TL x 380–924 y 280–620 · TR x 996–1540 y 280–620 · BL x 380–924 y 660–1000 · BR x 996–1540 y 660–1000.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 3.56 | — | — | pop pill NSC; 4.18 pop pill KVP ×2 |
| 5.00 | — | — | pop TL card, tag `NSC · KVP`; 5.96 fade `कम से कम जमा` |
| 6.90 | — | — | count `₹1,000` (lands 7.38); 7.60 pop tick |
| 7.68 | — | — | pop TR card `NSC · KVP` + `₹100`; 9.08 fade `के multiples में`; 9.42 tick; hold |

## s180
Continues: s179
Section label: KEY POINTS
Transition: cut
Idea: Screen A bottom row: no upper limit, any number of accounts; ₹1,50,000 is only the tax-deduction limit. Framing: wide, static.
Layout: as s179; BL and BR cards fill.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, pills, TL, TR cards (ticked) hold |
| 0.78 | — | — | pop BL card, tag `NSC · KVP`, Hindi main 52 px `कोई ऊपरी सीमा नहीं` |
| 3.14 | — | — | fade line 2 `खाते कितने भी`; 4.10 tick |
| 5.86 | — | — | pop BR card, tag `NSC`; count `₹1,50,000` (en-IN) |
| 6.70 | — | — | fade `सिर्फ tax deduction` / `की सीमा`; 8.82 tick; hold to cut |

## s181
Continues: no
Section label: KEY POINTS
Transition: cut
Idea: Screen B (who can open), same board: heading row redrawn identically, new cards. Framing: wide, static.
Layout: board grid as s179.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + pills on; pop TL card, tag `NSC · KVP`, main `10 साल` |
| 1.66 | — | — | fade `पूरे कर चुका minor` / `खुद खाता खोले`; 4.42 tick |
| 5.38 | — | — | pop TR card `NSC · KVP`, main 64 px `Joint A · Joint B` |
| 7.18 | — | — | fade `3 adults तक`; 8.06 tick |
| 8.78 | — | — | pop BL card `NSC · KVP`, line 1 `Joint A` bold 56 px + `सबको साथ में` 40 px (9.66) |

## s182
Continues: s181
Section label: KEY POINTS
Transition: cut
Idea: Finish screen B (Joint B, KVP eligibility), then sub-shot to screen C (NSC term and rate). Framing: wide.
Layout: heading row is background; shots [[0, '#kpB'], [8.09, '#kpC']]; same grid.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #kpB holds; BL card line 2 `Joint B` + `कोई भी एक holder`; 1.78 tick BL |
| 2.68 | — | — | pop BR card, tag `KVP ×2`, main Hindi 52 px `पात्र resident adult` |
| 4.76 | — | — | fade `कोई भी काम-धंधा`; 7.38 tick |
| 8.09 | cut #kpC | — | TL card on, tag `NSC`, main `5 साल`; 8.88 fade `जमा की तारीख से`; 10.71 tick |
| 12.21 | — | — | pop TR card `NSC`, count `7.7%`; 12.60 fade cream 30 px `Rates for Oct–Dec` / `2026 quarter`; 13.21 tick |

## s183
Continues: s182
Section label: KEY POINTS
Transition: cut
Idea: Screen C bottom row: interest compounds yearly but is paid at maturity; Form-2 at maturity for both. Framing: wide, static.
Layout: #kpC grid.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | TL, TR cards hold; pop BL card, tag `NSC`, Hindi main 48 px `ब्याज हर साल compound` (1.18) |
| 2.90 | — | — | fade `मिलता है maturity पर`; 3.79 tick |
| 4.83 | — | — | pop BR card, tag `NSC · KVP`, term `Maturity` 48 px / `परिपक्वता` |
| 5.62 | — | — | fade `दोनों में` |
| 7.20 | — | — | stamp main `Form-2` 80 px; 7.50 tick; hold |

## s184
Continues: no
Section label: KEY POINTS
Transition: cut
Idea: Screen D (KVP growth), all cards tagged `KVP ×2`. Framing: wide, static.
Layout: board grid as s179.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + pills on; pop TL card, tag `KVP ×2` |
| 1.52 | — | — | count `7.5%`; 2.52 fade cream 30 px `Rates for Oct–Dec` / `2026 quarter`; 2.90 tick |
| 3.54 | — | — | pop TR card, main `115 महीने` |
| 5.18 | — | — | fade `में दोगुना · ×2`; 5.60 tick |
| 6.24 | — | — | pop BL card, Hindi main 52 px `खरीद वाली तिमाही`; 7.86 fade `अवधि तय करती है`; 8.86 tick |

## s185
Continues: s184
Section label: KEY POINTS
Transition: cut
Idea: Screen D last card (lock-in 30 vs doubling 115), then sub-shot to screen E: three grounds for early closure. Framing: wide.
Layout: shots [[0, '#kpD'], [5.54, '#kpE']]. In E, cards TR/BL/BR carry an ink icon in a cream disc (r 70) at the card's right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop BR card `KVP ×2`, term `Lock-in` 56 px + `piece:icon-padlock` (scale 0.6); 0.52 fade `30 महीने` |
| 2.40 | — | — | fade `doubling · 115 महीने`; 4.84 tick |
| 5.54 | cut #kpE | — | TL header card, tag `NSC · KVP`, term `Premature closure` 52 px / `जल्दी closure`; 6.74 fade `के 3 कारण` (no tick) |
| 7.90 | — | — | pop TR card `Death` / `मृत्यु` + `piece:icon-memorial-lily`; 8.40 tick |
| 8.96 | — | — | pop BL card `Forfeiture` + `piece:icon-pledge-shield`; 9.82 fade `Gazetted Officer pledgee`; 11.40 tick |

## s186
Continues: s185
Section label: KEY POINTS
Transition: cut
Idea: Screen E last ground (court order), then sub-shot to screen F: what an early closure pays. NSC left, KVP right. Framing: wide.
Layout: shots [[0, '#kpE'], [1.82, '#kpF']]. F uses TL (NSC) and TR (KVP); BL/BR stay free until s187.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #kpE holds; 0.66 pop BR card `Court order` / `अदालत का आदेश` + `piece:icon-court-gavel`; 1.10 tick |
| 1.82 | cut #kpF | — | TL card on, tag `NSC`, main `1 साल से पहले` 56 px |
| 3.80 | — | — | fade `सिर्फ principal`; 4.30 tick |
| 5.36 | — | — | pop TR card, tag `KVP ×2`, main `30 महीने से पहले` 56 px |
| 7.84 | — | — | fade `+ Savings Account का` / `simple interest भी`; 10.20 tick; hold |

## s187
Continues: s186
Section label: KEY POINTS
Transition: cut
Idea: Screen F last point (table amount includes interest), then sub-shot to screen G: the two Form-3 lines, NSC left, KVP right, each held a full second. Framing: wide.
Layout: F: third card centred, x 688–1232, y 660–1000. Shots [[0, '#kpF'], [3.21, '#kpG']]; G grid as s179.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop F bottom card `NSC · KVP`, Hindi `Table की रकम में`; 1.22 fade `ब्याज पहले से शामिल`; 2.40 tick |
| 3.21 | cut #kpG | — | heading row only; 3.97 pop TL card tag `NSC`; 4.63 pop TR card tag `KVP ×2` |
| 6.65 | — | — | TL: fade `Form-3` 80 px; 7.47 fade `= pledge`; 7.60 tick; still to 8.45 |
| 9.25 | — | — | TR: fade `Form-3` 80 px; 10.13 fade `= premature closure`; 10.90 tick; hold to cut |

## s188
Continues: s187
Section label: KEY POINTS
Transition: cut
Idea: Screen G bottom row: nominees up to 4; up to 3 can keep the account running after a death. Framing: wide, static.
Layout: #kpG grid; BL and BR fill.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Form-3 cards hold; pop BL card `NSC · KVP`, term `Nominees` 52 px |
| 0.58 | — | — | fade main `4 तक` 80 px; 1.40 tick |
| 2.30 | — | — | pop BR card `NSC · KVP`, Hindi `death के बाद` / `खाता चालू रखने वाले` |
| 4.64 | — | — | fade main `3 तक` 80 px; 5.00 tick; hold |

## s189
Continues: no
Section label: CLOSE
Transition: wipe right 0.6
Idea: Every count starts from the account's date: NSC and KVP certificates with a date postmark between them; calm hold. Framing: wide, static.
Layout: `piece:security-certificate` scale 0.9, NSC x 140–608, KVP x 1312–1780, y 300–624; `piece:round-postmark` ring centred x 960 y 460, `तारीख` 44 px inside; pills `maturity`/`परिपक्वता` x 760–940 and `closure`/`खाता बंद` x 980–1160, y 620–720; `piece:stamp-edge-card` scale 0.55 at x 784–1136, y 770–990.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | NSC certificate on |
| 2.20 | — | — | slide in KVP certificate from right, `×2` badge |
| 3.44 | — | — | pop `maturity` pill; 4.76 pop `closure` pill |
| 7.44 | — | — | stamp postmark with `तारीख`; 8.42 draw ink lines from the ring to both certificates |
| 9.82 | — | — | pop stamp card `तारीख पक्की` white 56 px |
| 13.08 | — | — | green underline under `तारीख पक्की`; hold to end |
