# Storyboard: Account holders, KYC and AML records (POSB · KYC), 316 scenes, Hindi

Cream paper lecture slides, no character, no rig. Every scene lays its content in y 150–1000, x 80–1840 under the
app's fixed header (yellow bar + grey English section label top left, red series pill top right).

## Shared

- **Series tag:** POSB · KYC (every scene; never animated).
- **Section labels** (change only with the part): s001–s011 THE BIG PICTURE · s012–s034 PART 1 · ELIGIBILITY AND JOINT ·
  s035–s053 PART 2 · MINORS AND GUARDIANS · s054–s057 RECAP · s058–s079 PART 3 · KYC AND ADDRESS · s080–s097 PART 4 · PAN ·
  s098–s101 RECAP · s102–s124 PART 5 · COUNTER CHECKS · s125–s147 PART 6 · RISK · s148–s151 RECAP ·
  s152–s178 PART 7 · AML REPORTS · s179–s201 PART 8 · eKYC · s202–s205 RECAP · s206–s225 PART 9 · BO eKYC ·
  s226–s249 PART 10 · INCOME-TAX FORMS · s250–s253 RECAP · s254–s273 PART 11 · RECORDS · s274–s302 PART 12 · IPPB AND FEES ·
  s303–s316 KEY POINTS.
- **No sets** (no place, no character). Recurring props, each made once for the library (scenes listed in shared.json):
  - Library, reused: `posb-passbook` (open passbook, 600×420; base, top, grip) · `id-card` (300×200; base) ·
    `pan-card-generic` (420×260, scene writes "PAN" in the top strip; base) · `person-icons` (#adult #child #guardian
    #group; base) · `thumb-mark` (base) · `consent-form-sheet` (white A4 form with blank red header band, field lines,
    signature and thumb boxes: account-opening form, KYC form, eKYC consent form, Form 97/121 mock-ups, never an
    emblem; base, top, grip) · `system-screen-icon` (monitor, blank screen; base, screen) · `cbs-counter-terminal`
    (counter with CBS screen and office/customer/account tags; base, top, screen, tags) · `invoice-sheet` (ruled sheet:
    journal, list of transactions, daily account, voucher; base, top) · `registered-list-sheet` (list with red band:
    registers; base, top) · `due-date-calendar` (month page, day-1 ring; base, top, day) · `cheque-book`, `cheque-leaf`,
    `atm-card` · `premium-receipt-slip` (fee receipt) · `indemnity-agreement-paper` (sale deed, gift deed, will,
    agreements) · `attest-receipt-card` (thumb mark box + attested-by line).
  - New, drawn once: `magnifying-glass` (ink lens r≈90, sand handle, pale cream glass, 300×300; grip, base) ·
    `str-office-ladder` (1640×520: five white office boxes rising left→right like steps, blank red top bands for labels,
    small ink building icons, #arrow-1..4 with blank round postmarks #mark-1..4 for "same day"; parts #box-1..#box-5;
    base, top) · `phone-fingerprint` (smartphone 300×560, cream screen, red fingerprint whorl #fingerprint low on the
    screen, blank upper screen; base, grip, screen) · `biometric-scanner` (desk fingerprint scanner 360×240, slate body,
    cream glass #pad; base, top) · `padlock-icon` (240×300 postal-red padlock, ink #shackle, keyhole; base) ·
    `rupee-note-stack` (400×240 tied stack of plain sand notes, red band, ₹ disc, no banknote design; base, top) ·
    `office-building-icon` (300×300 small post office: sand walls, blank red sign strip, door; base) ·
    `record-box-file` (260×340 sand archive box file, blank white label window #label; base, top).
- **Recurring card language** (drawn in each scene, from components): key-term stamp cards (English bold + Hindi
  beneath), Georgia document cards (white, #ead9a8 border, source in grey, "सार (gist)" Hindi line), rule tables
  (red header row, cream/white rows), chapter-title stamp at each part's start, recap envelope at each recap.
- **Real photos** (paper cut-outs, white border, 1–2° tilt, credit; each scene also works with the drawn piece):
  library `branch-post-office-india` (Part 9), `post-office-counter-scale` (Part 5), `ledger-cash-book-open` (Part 11),
  `mobile-payment-app` (Part 12), `nsc-certificate-paper` (certificates); new `india-post-savings-passbook`,
  `indian-passport-cover` (materials.json).

## Continuity

- No character anywhere; screen direction is reading order, left → right, top → bottom. Flows and chains (STR
  ladder, eKYC steps, timelines) always run left → right.
- Each part opens fresh with a wipe from the right onto its chapter-title stamp; recaps arrive with a fade; within a
  part, scenes that keep the same card cut on with `Continues:` and carry the card exactly (same positions, the
  previous highlights kept or faded to grey); a new card within a part cuts (fade only where the topic turns).
- Tables hold until their last row is said plus 2 s, carried across scene boundaries; nothing clears before a cut.
- Camera is static `wide` unless a scene says otherwise; any push-in returns to wide before the cut unless the next
  scene says it continues from that framing.
- No shared state changes across scenes (state.json is empty).

## s001
Continues: no
Section label: THE BIG PICTURE
In: cut · Framing: wide, slow push-in to zoom 1.04 on #title by 9.6 (s002 continues from it)
Idea: Today's topic, already readable at frame one: account holders, KYC, AML records.
Layout: left #title block x 120–1100: three stacked term rows (#t1 "Account holders" / "खाताधारक"; #t2 "KYC" / "अपने ग्राहक को जानें"; #t3 "AML records" / "धन-शोधन निवारण के records"), English Inter bold 84, Hindi 44 grey. Right: `posb-passbook` scale 1 at (1460, 560) with `magnifying-glass` over its right page. Bottom envelope strip #q (y 840–980) for questions.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title rows, passbook and glass already on screen (hook) |
| 1.16 | push-in starts | — | highlight #t1 on "account holders" |
| 2.94 | — | — | highlight #t2 on "KYC" |
| 4.88 | — | — | highlight #t3 on "anti-money-laundering" |
| 6.76 | — | — | fade #q strip; type #q1 "small savings का खाता…" |
| 8.64 | — | — | words #q1b "कौन रख सकता है?" (question chip 1, left third of strip) |

## s002
Continues: s001
Section label: THE BIG PICTURE
In: cut · Framing: from s001's zoom 1.04, returns to 1 by 6.0
Idea: Three questions the lecture answers, then "three foundations".
Layout: as s001; strip #q holds three chips: #q1 (x 120–660), #q2 (x 700–1240), #q3 (x 1280–1800), Hindi 44. Sub-shot #base at 6.20: heading "तीन आधार" (red, 64, y 210) and three empty perforated stamp pillars #p1 #p2 #p3 (each 500×540, x 140/710/1280, y 300–840; room left below for s004's band).
Shots: [[0, '#intro'], [6.20, '#base']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.04 | — | s001 layout with chip 1 |
| 0.80 | — | — | pop #q2 "पहचान कैसे पक्की?" on "पहचान" |
| 3.86 | — | — | pop #q3 "पैसे पर नज़र कैसे?" on "नज़र" |
| 6.20 | wide | — | cut to #base: heading + three empty pillars already drawn |
| 7.74 | — | — | pulse #p1 #p2 #p3 {stagger 0.15} on "तीन" |

## s003
Continues: s002
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: The three foundations named.
Layout: #base pillars. Each gets its term at top (English Inter bold 52, Hindi 36 beneath), an ink icon in the middle: #p1 "Government Savings Promotion Act, 1873" / "अधिनियम" + book icon; #p2 "General Rules, 2018" / "नियम" + rule-sheet icon; #p3 "Scheme" / "हर खाते की अपनी शर्तें" + `posb-passbook` scale 0.5.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pillars on screen; words #p1-name on "Government" |
| 2.06 | — | — | count #p1-year "1873" on "1873"; draw #p1-icon |
| 4.18 | — | — | words #p2-name on "General"; draw #p2-icon |
| 6.76 | — | — | words #p3-name on "हर खाते"; pop #p3-passbook |

## s004
Continues: s003
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: Plus amendments and SB Orders; General Rules published 5 October 2018.
Layout: pillars as s003. Pillars shorten to y 300–840 (cut, no animation of the change: they were drawn this size from s002); a sand band #amend under all three (x 140–1780, y 870–990): left "संशोधन", right chip "SB Orders" / "Department के आदेश". Round red postmark #pm1 (r 90) stamps on #p2's lower half: "5 Oct 2018".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pillars; reveal #amend {from:'left'} on "साथ" |
| 0.88 | — | — | words #amend-t "+ इनके संशोधन" on "संशोधन" |
| 3.08 | — | — | pop #sbo chip "SB Orders" on "SB" |
| 4.60 | — | — | pulse #p2 on "General Rules" |
| 5.66 | — | — | stamp #pm1 "5 Oct 2018" on "5 October" |

## s005
Continues: s004
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: In force at once; a General Rules permission is read with the scheme's conditions. Then "the whole picture in three lines".
Layout: as s004; green small pill "लागू" under #pm1. An ink arrow #link curves from #p2 to #p3 with a soft-yellow note above: "General Rules की अनुमति + scheme की शर्तें, साथ में" (Hindi 40). Sub-shot #three at 7.17: heading "पूरी तस्वीर · 3 lines" (y 220) and three numbered empty rows #l1 #l2 #l3 (white cards 1640×190, y 320/550/780, red number badges 1–3).
Shots: [[0, '#base'], [7.17, '#three']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #in-force "लागू" on "लागू" |
| 1.16 | — | — | draw #link {dur 0.8} on "General Rules" |
| 3.92 | — | — | words #link-note on "scheme" |
| 7.17 | — | — | cut to #three: heading + badges and empty rows |
| 8.05 | — | — | pulse #l-badges {stagger 0.12} on "तीन" |

## s006
Continues: s005
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: Line 1: who may hold and who may operate; line 2: identity, address, PAN checked.
Layout: #three rows. #l1 text (Hindi 48): "खाता कौन रख सकता है" + "· कौन चला सकता है", person-icons #adult at right end (scale 0.6). #l2: three chips "पहचान" · "पता" · "PAN", `magnifying-glass` small at right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows and badges on screen |
| 1.32 | — | — | words #l1a "खाता कौन रख सकता है" on "खाता" |
| 3.54 | — | — | words #l1b "· कौन चला सकता है" on "कौन चला"; draw #l1-icon |
| 5.90 | — | — | pop #c-id "पहचान" on "पहचान" |
| 6.80 | — | — | pop #c-addr "पता" on "पता" |
| 7.76 | — | — | pop #c-pan "PAN" on "PAN"; draw #l2-glass |

## s007
Continues: s006
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: Line 3: watch the money, report when needed, every record for its fixed period. Then the 12-part map arrives.
Layout: #l3: "पैसे पर नज़र" → "report" → "record, तय अवधि तक" with small ink arrows, `record-box-file` icon at right. Sub-shot #map at 6.58: heading "इस lecture के 12 हिस्से" (red 56, y 190). 12 rows, single column, x 560–1820, row pitch 64 px from y 260 (Hindi 40, number badge at left of each): 1 पात्रता, single और joint खाते · 2 Minor, guardian और सहायता से संचालन · 3 KYC, Aadhaar और पते का proof · 4 PAN: कब ज़रूरी, और कैसे verify · 5 Counter पर KYC documents की जाँच · 6 Risk categories और लगातार CDD · 7 AML: CTR और STR · 8 Departmental offices में Aadhaar eKYC · 9 Branch Office में eKYC और interoperability · 10 Income-tax declarations और SFT · 11 Records कितने साल रखें · 12 खास व्यवस्थाएँ, IPPB और service fees. Left column x 100–520 reserved for group pills.
Shots: [[0, '#three'], [6.58, '#map']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words #l3a "पैसे पर नज़र" on "फिर" |
| 2.48 | — | — | draw #l3-arrow1; pop #l3b "report" on "report" |
| 3.68 | — | — | draw #l3-arrow2; words #l3c "record, तय अवधि तक" on "record"; pop #l3-box |
| 6.58 | — | — | cut to #map: heading |
| 7.44 | — | — | fade #rows {stagger 0.06} on "बारह" (all 12 in ink) |

## s008
Continues: s007
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: Six groups; group 1 = account holders (parts 1–2).
Layout: #map. Thin grey dividers between groups (after rows 2, 6, 7, 9, 11). Group pills (red, white Hindi 40) at x 100–520 beside their rows; a soft-yellow band #band-1 behind rows 1–2.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all 12 rows on screen |
| 1.62 | — | — | draw #dividers {stagger 0.1} on "छह groups" |
| 3.06 | — | — | fade #band-1 behind rows 1–2 on "पहले दो" |
| 4.90 | — | — | pop #g1 "खाताधारक" on "खाताधारक" |
| 7.88 | — | — | pulse #row-2 on "minor" |

## s009
Continues: s008
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: Group 2 = identity (parts 3–6); group 3 = AML reports (part 7).
Layout: #map; #band-2 behind rows 3–6, #band-3 behind row 7; pills #g2 "पहचान", #g3 "AML reports".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map with group 1 |
| 0.54 | — | — | out #band-1; fade #band-2 on "चार" |
| 1.16 | — | — | pop #g2 "पहचान" on "पहचान" |
| 5.96 | — | — | out #band-2; fade #band-3 on "सातवाँ" |
| 7.02 | — | — | pop #g3 "AML reports" on "AML" |

## s010
Continues: s009
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: Group 4 = eKYC (parts 8–9); group 5 = tax reporting and records (parts 10–11).
Layout: #map; #band-4 rows 8–9, #band-5 rows 10–11; pills #g4 "eKYC", #g5 "Income-tax और records".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | out #band-3; fade #band-4 on "आठवाँ" |
| 1.70 | — | — | pop #g4 "eKYC" on "eKYC" |
| 6.82 | — | — | out #band-4; fade #band-5 on "दसवाँ" |
| 8.56 | — | — | pop #g5 "Income-tax और records" on "income-tax" |

## s011
Continues: s010
Section label: THE BIG PICTURE
In: cut · Framing: wide, static
Idea: Group 6 = special arrangements, IPPB, service fees (part 12). Whole map holds complete.
Layout: #map; #band-6 row 12; pill #g6 "खास व्यवस्थाएँ".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map with five pills |
| 0.36 | — | — | out #band-5; fade #band-6 on "बारहवाँ" |
| 1.32 | — | — | pop #g6 "खास व्यवस्थाएँ" on "खास" |
| 2.48 | — | — | underline #row-12 {words:'IPPB'} on "IPPB" |
| 4.18 | — | — | hold: all six pills and 12 rows still to the cut |

## s012
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 1 opens; first term: Depositor, with its exact definition.
Component: chapter-title — "PART 1 · भाग 1", English "Eligibility, single and joint accounts", Hindi "पात्रता, single और joint खाते", "Part 1 of 12 · भाग 1 / 12", stamp icon passbook, value "01"; drop the subtitle.
Layout: sub-shot #ch (chapter title, full frame) then #term at 1.30: left red stamp card #k (x 100–700, y 200–640) "Depositor" (Inter bold 80) / "जमाकर्ता" (48); right white document card #doc (x 760–1820, y 200–700), Georgia 46: "A depositor is an individual by whom, or on whose behalf, money has been deposited", source grey "Government Savings Promotion Act, 1873, Sec. 3", gist "सार (gist): जिसने पैसा जमा किया, या जिसकी ओर से जमा हुआ" (40). Envelope strip #own (x 100–1820, y 740–980).
Shots: [[0, '#ch'], [1.30, '#term']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title complete |
| 1.30 | — | — | cut to #term: #k and #doc frame; words #k-en "Depositor" |
| 2.08 | — | — | fade #doc-text, #doc-src |
| 3.78 | — | — | highlight #doc-text {words:'by whom'} on "जिसने" |
| 6.18 | — | — | highlight #doc-text {words:'on whose behalf'} on "जिसकी ओर से" |
| 7.66 | — | — | fade #gist |
| 8.70 | — | — | fade #own; words #own-a "खाता चलाने वाला" on "खाता" |

## s013
Continues: s012
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: The operator isn't always the owner (minor's account run by guardian). Then term 2: Accounts Office.
Layout: #term as s012. In #own: "खाता चलाने वाला ≠ हमेशा पैसे का मालिक" (Hindi 48) left; right `person-icons` #guardian (scale 0.7) with labels "guardian चलाता है" and "पैसा minor का" with a ₹ disc beside the child. Sub-shot #ao at 8.30: red stamp card "Accounts Office" / "लेखा कार्यालय" (x 100–760, y 200–620) with `office-building-icon` under the words; right white card #duties (x 820–1820, y 200–960) heading "वो office जिसे खाता खोलने का अधिकार है".
Shots: [[0, '#term'], [8.30, '#ao']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #own-a on screen |
| 0.44 | — | — | words #own-b "≠ हमेशा पैसे का मालिक" on "पैसे"; underline #own-b {words:'मालिक'} on "मालिक" (1.18) |
| 2.66 | — | — | draw #guardian-icon on "जैसे" |
| 4.22 | — | — | fade #lab-g "guardian चलाता है" on "guardian" |
| 5.98 | — | — | pop #rupee; fade #lab-m "पैसा minor का" on "पैसा" |
| 8.30 | — | — | cut to #ao: stamp card + building icon; words "Accounts Office" |
| 10.24 | — | — | fade #duties card + heading on "office" |

## s014
Continues: s013
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: What the Accounts Office does: four duties.
Layout: #ao; in #duties four rows (Hindi 46, red dot, ink icon right): "पात्रता जाँचता है" (magnifier icon), "documents लेता है" (sheet icon), "records रखता है" (`record-box-file` small), "scheme की सेवाएँ देता है" (passbook icon).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen; underline #duties-h {words:'अधिकार'} on "अधिकार" (2.14) |
| 3.52 | — | — | slide #d1 {from:'right'} on "पात्रता" |
| 5.28 | — | — | slide #d2 on "documents" |
| 6.64 | — | — | slide #d3 on "records" |
| 8.52 | — | — | slide #d4 on "scheme" |
| 10.69 | — | — | hold all four to the cut |

## s015
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Who may open: a resident adult Indian citizen, on the scheme's terms; a guardian may too.
Photo: india-post-savings-passbook — paper cut-out, white border, tilted 2°, at x 1360–1800, y 220–760, credit beneath; else draw `posb-passbook` there.
Layout: heading "कौन खाता खोल सकता है" (red 56, x 100, y 210). Left list x 100–1260, three rows (y 300/520/740, each 200 tall white cards): #r1 `person-icons` #adult + "India में रहने वाला adult Indian citizen" (Hindi/English 46) + grey chip "scheme की शर्तों पर"; #r2 #guardian icon + "Guardian भी, की ओर से:" (sub-items next scene).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen; photo in |
| 1.16 | — | — | fade #r1 card; draw #r1-icon on "खाता" |
| 1.94 | — | — | words #r1-t on "India" |
| 6.07 | — | — | pop #r1-chip "scheme की शर्तों पर" on "scheme" |
| 7.73 | — | — | fade #r2 card; draw #r2-icon; words #r2-t "Guardian भी खोल सकता है" on "Guardian" |

## s016
Continues: s015
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: The guardian opens on behalf of a minor or a person with mental illness or intellectual disability; both must be resident Indian citizens.
Layout: as s015; #r2 gets two chips under its line: "minor की ओर से" and "mental illness या intellectual disability वाले व्यक्ति की ओर से" (Hindi 40, wraps to 2 lines inside the card). Green-edged note strip #both under #r2 in the photo column bottom (x 1360–1800, y 800–980): "दोनों resident Indian citizen".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #r2-c1 "minor की ओर से" on "minor" |
| 1.75 | — | — | pop #r2-c2 on "mental illness" |
| 7.19 | — | — | pulse #r2-icon on "guardian" |
| 9.22 | — | — | fade #both; words #both-t on "दोनों" |

## s017
Continues: s016
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: A minor who has completed 10 years may open and operate, if the scheme allows. Then a warning about Aadhaar.
Layout: #r3 (y 740): `person-icons` #child + big "10" (red, 80) + "साल पूरे कर चुका minor: खुद खोले और चलाए" + chip "अगर scheme अनुमति दे". Sub-shot #aad at 8.08: heading "एक बात साफ़ रखिए" (red 56); left `id-card` scale 1.8 at (520, 560) with "Aadhaar" written in its title strip; right panel x 900–1800 for lines.
Shots: [[0, '#elig'], [8.08, '#aad']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #r3 card; draw #r3-icon |
| 0.31 | — | — | count #r3-10 "10" on "10" |
| 2.68 | — | — | words #r3-t on "खुद" |
| 5.80 | — | — | pop #r3-chip on "scheme" |
| 8.08 | — | — | cut to #aad: heading |
| 10.02 | — | — | pop #aad-card on "Aadhaar" |

## s018
Continues: s017
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Aadhaar doesn't prove eligibility: it is not proof of citizenship or domicile. Checking identity and checking eligibility are two jobs.
Layout: #aad. Right panel: "Aadhaar ≠ पात्रता का सबूत" (48), then two slate rows "citizenship का proof" and "domicile का proof", each with a slate cross. Bottom band (y 800–980): two envelope boxes side by side "पहचान की जाँच · एक काम" | "पात्रता की जाँच · दूसरा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words #a1 "Aadhaar ≠ पात्रता का सबूत" on "पात्रता" |
| 3.32 | — | — | fade #a2 "citizenship का proof"; strike #a2 on "citizenship" |
| 4.40 | — | — | fade #a3 "domicile का proof"; strike #a3 on "domicile" |
| 6.42 | — | — | pop #job1 "पहचान की जाँच · एक काम" on "पहचान" |
| 8.84 | — | — | pop #job2 "पात्रता की जाँच · दूसरा" on "पात्रता" |

## s019
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: fade 0.4 · Framing: wide, static
Idea: Changed status later. Someone already an NRI cannot open a new National Small Savings account.
Layout: heading "बाद में बदली स्थिति" (red 56, y 200). Top strip #pre (white card x 100–1820, y 260–420): left `person-icons` #adult with a small globe tag "NRI", text "पहले से non-resident Indian" → arrow → "नया National Small Savings खाता" with a slate cross. Below, two empty card frames #left (x 100–930) and #right (x 990–1820), y 460–1000, filled in later scenes.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 1.94 | — | — | fade #pre card; draw #pre-icon on "जो" |
| 3.26 | — | — | words #pre-a "पहले से non-resident Indian" on "non-resident" |
| 5.40 | — | — | draw #pre-arrow; words #pre-b on "नया" |
| 7.82 | — | — | draw #pre-cross (slate) on "नहीं"; strike #pre-b |

## s020
Continues: s019
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: A holder who becomes NRI after opening: the account runs to maturity on non-repatriation basis; after maturity no extension.
Layout: #left card: red header "खाता खुलने के बाद NRI बने" (white Hindi 44); rows (Hindi 42): "maturity तक चलता है", "non-repatriation basis पर", "Maturity के बाद: न extension", (next scene) "न ब्याज".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip on screen; fade #left frame |
| 1.86 | — | — | words #left-h on "holder NRI" |
| 4.64 | — | — | slide #lr1 {from:'left'} on "maturity" |
| 6.90 | — | — | slide #lr2 on "non-repatriation" |
| 8.98 | — | — | slide #lr3 "Maturity के बाद:" on "Maturity" |
| 10.24 | — | — | fade #lr3-x "न extension" (slate) on "extension" |

## s021
Continues: s020
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: …no interest either; same rule for joint holder, guardian and minor cases. Losing citizenship is different.
Layout: #left adds "न ब्याज" (slate) beside "न extension", and a sand chip "Joint holder, guardian, minor: यही नियम". #right card: red header "Citizenship चली जाए".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #lr3-y "न ब्याज" on "ब्याज" |
| 1.18 | — | — | pop #lchip on "Joint holder" |
| 6.40 | — | — | fade #right frame; words #right-h on "Citizenship" |
| 8.52 | — | — | pulse #right-h on "नतीजा अलग" |

## s022
Continues: s021
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Then the account is closed or treated as closed, from the last day of the month before citizenship ended.
Layout: #right rows: "खाता बंद, या बंद माना" (42); a mini month strip: two month boxes "पिछला महीना" | "citizenship ख़त्म" with a red tick mark at the end of the first box labelled "आख़िरी दिन से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards on screen |
| 0.86 | — | — | slide #rr1 "खाता बंद" on "बंद" |
| 2.36 | — | — | fade #rr1b ", या बंद माना" on "बंद माना" |
| 4.10 | — | — | draw #months; fade #m2 "citizenship ख़त्म" on "Citizenship" |
| 7.22 | — | — | fade #m1 "पिछला महीना" on "पिछले" |
| 8.44 | — | — | draw #lastday tick; fade "आख़िरी दिन से" on "आख़िरी" |

## s023
Continues: s022
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Until closure, interest at the Post Office Savings Account rate. The exam confusion: becoming NRI vs losing citizenship.
Layout: #right adds row "तब तक: Post Office Savings Account की दर से ब्याज". A dark "VS" disc #vs between the two cards (960, 560).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 1.56 | — | — | slide #rr3 on "Post Office" |
| 4.38 | — | — | pop #vs on "Exam" |
| 7.14 | — | — | pulse #left-h on "NRI बनना" |
| 8.84 | — | — | pulse #right-h on "citizenship खोना" |

## s024
Continues: s023
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Two separate events, two results. Then: single and joint; single account = one person's name.
Layout: #compare as s023 plus a yellow-banded line under the VS: "दो अलग घटनाएँ · नतीजे भी अलग". Sub-shot #types at 4.47: heading "Single और joint" (red 56); two white cards x 100–930 / 990–1820, y 300–960: #single "Single account" (Inter bold 64) with `person-icons` #adult and Hindi "एक व्यक्ति के नाम पर"; #joint frame empty.
Shots: [[0, '#compare'], [4.47, '#types']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #two-line; highlight #two-line {words:'अलग'} on "अलग" (0.48) |
| 4.47 | — | — | cut to #types: heading and both card frames |
| 6.19 | — | — | words #single-t "Single account" on "Single" |
| 7.61 | — | — | draw #single-icon; fade #single-hi on "एक व्यक्ति" |

## s025
Continues: s024
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Joint account = more than one person; General Rules definition: up to 4 persons.
Layout: #joint card: "Joint account" (64), `person-icons` #group, Hindi "एक से ज़्यादा व्यक्तियों के नाम पर". Under both cards a white doc strip #def (x 100–1820, y 800–980): "General Rules की परिभाषा: joint account, 4 व्यक्तियों तक" with a big red "4".
(Cards shorten to y 300–760.)
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words #joint-t on "Joint" |
| 0.86 | — | — | draw #group-icon; fade #joint-hi |
| 3.30 | — | — | fade #def; words #def-t on "General Rules" |
| 6.72 | — | — | count #def-4 "4" on "4" |

## s026
Continues: s025
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: But each scheme sets how many holders; ordinary Post Office Savings Account: maximum 3 adults.
Layout: as s025; on #joint card a soft-yellow chip #posa (x 1010–1800, y 640–750): "Ordinary POSA: maximum 3 adults" with big "3". #def stays.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout held |
| 1.96 | — | — | underline #def-t {words:'परिभाषा'} on "हर scheme" |
| 4.32 | — | — | pop #posa on "Ordinary" |
| 7.46 | — | — | count #posa-3 "3" on "3"; pulse |

## s027
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Exam trap: "POSA – 4 holders" is wrong; 4 is only the definition's upper limit. Then the operation table.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल", line "POSA में 4 holders?"; two cards: left "परिभाषा · ऊपरी सीमा" stamp "4", right (tricky, yellow border) "Ordinary POSA" stamp "3"; remember bar "POSA: maximum 3 adults". No Hindi-under-English sentences beyond terms.
Layout: sub-shot #trap (full) then #ops at 8.49: heading "चलाने के तरीके" (red 56, y 200); table card x 100–1820, y 280–900, red header row ("खाता" | "कौन चलाएगा"), three rows 190 tall: Single — "खाताधारक (guardian या authorised operation के नियमों के अधीन)"; Joint A — "सभी holders, या सभी जीवित holders, मिलकर"; Joint B — "कोई भी holder, या कोई भी जीवित holder, अकेले". Terms Inter bold 56, Hindi 42.
Shots: [[0, '#trap'], [8.49, '#ops']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner + both cards on screen |
| 1.82 | — | — | pulse #stamp-4 on "4 holders" |
| 4.00 | — | — | strike #trap-line (slate) on "गलत" |
| 5.28 | — | — | fade #remember bar on "सिर्फ" |
| 8.49 | — | — | cut to #ops: heading + table header |
| 10.87 | — | — | fade #row-s #row-a #row-b {stagger 0.15} on "table" |

## s028
Continues: s027
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Joint A: all together; one signature alone not enough. Joint B: any one holder…
Layout: #ops table; small ink signature icon with slate cross at right of Joint A row; soft-yellow band rects behind rows.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table on screen; color #row-s to grey |
| 0.34 | — | — | fade #band-a behind Joint A on "A" |
| 4.24 | — | — | highlight #row-a-t {words:'मिलकर'} on "मिलकर" |
| 6.10 | — | — | draw #sig-x (slate signature + cross) on "अकेला signature" |
| 8.52 | — | — | out #band-a; fade #band-b behind Joint B on "B" |

## s029
Continues: s028
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: …alone. Identity and address documents for every joint holder. Then counting and conversion rules: one ordinary single savings account per person.
Layout: #ops plus footer strip (y 920–1000 → table shrinks to y 280–860): three small `id-card` icons + "हर joint holder के पहचान और पते के documents". Sub-shot #rules at 6.09: heading "गिनती और conversion"; three numbered white rows (x 100–1820, y 290/500/710, 180 tall).
Shots: [[0, '#ops'], [6.09, '#rules']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight #row-b-t {words:'अकेले'} on "अकेले" |
| 1.16 | — | — | fade #docs strip; pop #docs-icons {stagger 0.1} on "पहचान" |
| 6.09 | — | — | cut to #rules: heading + three badge frames |
| 8.77 | — | — | words #ru1 "एक व्यक्ति: सिर्फ 1 ordinary single savings account" on "एक व्यक्ति"; count big "1" at 10.37 |

## s030
Continues: s029
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Joining a joint account of the same scheme is allowed; but one minor can't have a self-operated and a guardian-operated savings account together.
Layout: #rules row 2: "उसी scheme के joint खाते में शामिल होना" + green tick + "मना नहीं"; row 3: "एक ही minor: खुद चलाया + guardian वाला savings खाता" (cross comes next scene).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 held |
| 0.64 | — | — | words #ru2 on "उसी scheme" |
| 3.52 | — | — | draw #ru2-tick (green); fade "मना नहीं" on "मना नहीं" |
| 4.40 | — | — | words #ru3 on "एक ही minor" |
| 6.06 | — | — | pulse #ru3 {words} on "खुद चलाया" |

## s031
Continues: s029
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Not both at once. Single↔joint conversion normally not allowed; exception when only one joint holder survives.
Layout: #rules; row 3 gets a slate cross + "एक साथ नहीं". Sub-shot #conv at 1.76: heading "Single ↔ joint बदलाव"; slate line "आम तौर पर नहीं"; diagram x 100–1820, y 420–900: left a joint card with `person-icons` #group (three figures), arrow → right card (empty) labelled "अपवाद".
Shots: [[0, '#rules'], [1.76, '#conv']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw #ru3-x (slate); fade "एक साथ नहीं" on "एक साथ" |
| 1.76 | — | — | cut to #conv: heading |
| 5.10 | — | — | fade #normally "आम तौर पर नहीं" (slate) on "नहीं" |
| 5.80 | — | — | pop #group-card; pop #exc "अपवाद" on "अपवाद" |
| 8.06 | — | — | color two of the three figures to pale grey; pulse the third on "1 ही जीवित" |

## s032
Continues: s031
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Then it becomes the survivor's single account; if they already hold a single savings account, this joint one closes. Shares in a joint balance are equal.
Layout: #conv; right card: one #adult figure + "उसका single account". Below it a slate branch line "पहले से single savings account हो → ये joint खाता बंद". Bottom strip (y 900–1000): a bar split into three equal parts "Joint balance: सबके हिस्से बराबर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw #conv-arrow on "तब" |
| 1.14 | — | — | pop #single-res "उसका single" on "single" |
| 3.74 | — | — | fade #branch on "single savings" |
| 6.86 | — | — | strike #branch-joint (slate) on "बंद" |
| 7.40 | — | — | grow #share-bar {axis:'x', origin:'left'} on "Joint balance" |
| 9.48 | — | — | fade #share-ticks + "बराबर" on "हिस्से बराबर" |

## s033
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: The 3-adult limit and survivor conversion come from the 6 July 2023 amendment. Then: who gets no ATM card.
Layout: #amd: white card x 100–1820, y 220–700: two chips "3 adults की सीमा" | "survivor वाला conversion"; red round postmark #pm "6 July 2023 · संशोधन" stamps at right. Sub-shot #atm at 7.77: heading "ATM card नहीं मिलता" (red 56); left `atm-card` scale 0.9 at (420, 560) with a slate cross over it; right list x 860–1820, rows at y 330/520/710/880 (Hindi 42, slate dash each).
Shots: [[0, '#amd'], [7.77, '#atm']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #amd card + chip 1 "3 adults की सीमा" |
| 2.00 | — | — | pop #chip2 "survivor वाला conversion" on "survivor" |
| 3.62 | — | — | stamp #pm "6 July 2023" on "6 July" |
| 7.77 | — | — | cut to #atm: heading + card; draw #atm-x (slate) on "ATM" |
| 9.69 | — | — | slide #n1 "minor के खाते" on "minor" |
| 10.99 | — | — | slide #n2 "mental illness या intellectual disability वाले guardian खाते" (two lines) on "mental" |

## s034
Continues: s033
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: …and Joint A. Joint B is not excluded just for being joint, if the facility's conditions are met.
Layout: #atm; row 3 "Joint A" (slate dash); row 4 "Joint B" with a green tick and Hindi "बाहर नहीं · सुविधा की शर्तें पूरी हों" (40).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list held |
| 0.42 | — | — | slide #n3 "Joint A" on "Joint A" |
| 1.52 | — | — | slide #n4 "Joint B" on "Joint B" |
| 4.26 | — | — | draw #n4-tick (green); fade "बाहर नहीं" on "बाहर नहीं" |
| 5.54 | — | — | fade #n4-cond "सुविधा की शर्तें पूरी हों" on "सुविधा" |
## s035
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 2 opens on its title, then the "Guardian may be" list starts (all three rows on screen).
Component: chapter-title — "PART 2 · भाग 2", "Part 2 of 12"; title "Minors, Guardians" / "Minor, guardian और सहायता से संचालन"; stamp icon: `person-icons` #guardian, value "02". Shrinks to a left strip at 1.94.
Layout: 0–1.9 chapter title full frame. From 1.94: title card shrinks to a slim strip x 80–560 (stamp + "PART 2"); right a white list card #gcard x 620–1840, y 170–980: heading "Guardian कौन हो सकता है" (red, 52px); three rows (#g1–#g3), each with a red number badge: "Either parent / माता या पिता", "Person entitled by law / कानून से property की देखभाल का हकदार" (small grey "जब माता-पिता न हों या असमर्थ हों"), "Court-appointed guardian / court का नियुक्त guardian".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title present; draw stamp icon |
| 1.94 | — | — | move title to left strip; slide #gcard from right on "screen"; all three rows fade in |
| 3.08 | — | — | highlight #g1 on "माता" |
| 7.56 | — | — | highlight #g2 on "कानून" (#g1 band stays, row 1 text to grey) |

## s036
Continues: s035
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Third guardian type; then "the account belongs to the person on whose behalf it opened" — and the wrong option crossed.
Layout: same list card x 620–1840 for 0–2.9. At 2.96 sub-shot #own: left `person-icons` #guardian at x 260–760, y 300–720 scaled 2.2; right a passbook (`posb-passbook`, scale 0.9, centre 1300, 420) with a sand name strip "Minor का खाता" (48px) and a yellow tag on the child figure "मालिक" ; below, a slate option chip #wrong x 700–1840, y 800–940: "Guardian + Minor का joint खाता".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list card held; highlight #g3 on "court" (0.46) |
| 2.96 | — | — | shots: [[0,'#list'],[2.96,'#own']]; draw passbook and figures |
| 4.92 | — | — | pop yellow tag "मालिक" onto the child on "व्यक्ति" |
| 7.46 | — | — | fade in #wrong on "Option" |

## s037
Continues: s036
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: The joint-account option is wrong; then who operates a minor's account: guardian, or a minor of 10+ himself.
Layout: 0–1.3 #own as before. At 1.38 new card #minor: two white columns x 120–940 and 980–1800, y 200–960. Left: `person-icons` #guardian (scale 1.6) above "Guardian खोले और चलाए"; right: #child figure with a red stamp badge "10+" above "Minor खुद (10 साल पूरे)". Under both, an envelope strip "जहाँ scheme अनुमति दे" (#cond1, #cond2).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #own held; strike #wrong + slate cross on "गलत" (0.34) |
| 1.38 | — | — | shots: [[0,'#own'],[1.38,'#minor']]; heading "Minor का खाता" fades in |
| 3.88 | — | — | draw left column on "Guardian" |
| 5.62 | — | — | fade #cond1 on "जहाँ scheme" |
| 7.94 | — | — | stamp "10+" badge on "10"; draw right column |
| 10.78 | — | — | fade #cond2 on "जहाँ" |

## s038
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Minor's account needs age proof (birth certificate compulsory in SSA) and only the guardian's photo.
Layout: Three cards in a row y 220–940, each 520 wide (x 120, 700, 1280): #c1 "उम्र का proof" with an ink calendar (`due-date-calendar`, scale 1.2); #c2 red-edged card "Sukanya Samriddhi Account" (Inter 48 bold) / "birth certificate अनिवार्य" with a drawn certificate icon; #c3 "Photo" with a photo frame holding the #guardian silhouette and caption "सिर्फ guardian की".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #c1 present with heading "Minor का खाता: क्या लगेगा" at top |
| 1.06 | — | — | draw calendar on "proof" |
| 2.20 | — | — | slide #c2 up on "Sukanya" |
| 4.86 | — | — | underline "अनिवार्य" on its word |
| 9.04 | — | — | slide #c3 up on "passport-size"; highlight "सिर्फ guardian की" on "सिर्फ" (10.38) |

## s039
Continues: s038
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Guardian's identity documents too; when the guardian withdraws during minority he certifies two things.
Layout: 0–3.3: the three cards held; a small chip "+ guardian के identity documents" (`id-card` scale 0.6 beside it) pops under #c3. At 3.34 new shot #cert: a white document card x 240–1680, y 200–960, red heading "Withdrawal पर guardian का certificate" ; two ticked lines #p1 "1. पैसा minor के काम के लिए है" and #p2 "2. Minor उस दिन जीवित है" (52px); a `posb-passbook` small at bottom-left (scale 0.5).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards held |
| 1.28 | — | — | pop id chip on "identity" |
| 3.34 | — | — | shots: [[0,'#cards'],[3.34,'#cert']]; heading fades in on "Minority" |
| 8.34 | — | — | words #p1 on "पैसा" |
| 10.68 | — | — | words #p2 on "और minor" |

## s040
Continues: s039
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: This certificate goes with each withdrawal; opening-time identity doesn't replace it. At 18 the depositor runs it himself.
Layout: #cert card held 0–6.9; a slate chip #nr under it "खाता खोलते समय की पहचान ≠ यह certificate". At 6.95 shot #eighteen: big red perforated stamp "18" left (x 160–700, y 260–820); right `person-icons` #adult scale 2 with passbook; line "Depositor खुद चलाता है" (52px) at x 820–1800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #cert held |
| 0.92 | — | — | underline "withdrawal" text in heading on "withdrawal" |
| 4.00 | — | — | fade #nr on "पहचान" |
| 6.95 | — | — | shots: [[0,'#cert'],[6.95,'#eighteen']]; stamp "18" on "18" |
| 7.67 | — | — | draw adult figure + line on "depositor" |

## s041
Continues: s040
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: At 18: revised application + documents, signature attested by the opening guardian. Guardian dies or court changes him → new guardian operates.
Layout: #eighteen held; under the line, a `consent-form-sheet` (scale 0.9, x 900–1280) with header "Revised application" and a signature box; a #guardian icon beside it with a small tick "attest". At 7.84 shot #change: two figures: left #guardian (old) with slate strike, arrow → right #guardian (new) in yellow-tinted card "नया guardian"; labels "मृत्यु" and "court का बदलाव" on two small chips above the arrow.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide form in on "revised" |
| 3.70 | — | — | draw signature line in the box on "signature" |
| 6.30 | — | — | pop guardian icon + tick on "attest" |
| 7.84 | — | — | shots: [[0,'#eighteen'],[7.84,'#change']] |
| 8.50 | — | — | strike old guardian on "मृत्यु"; chip fades |
| 9.78 | — | — | chip "court का बदलाव" on "court" |
| 11.70 | — | — | draw arrow, pop new guardian on "नया" |

## s042
Continues: s041
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: With proof of the event or a court order. Guardian photo and court-change rules came with the same amendment as the 3-adult limit.
Layout: #change held; at 0.70 a document chip "घटना का proof / court order" (`indemnity-agreement-paper` scale 0.5 with a postmark) under the new guardian. At 3.28 shot #amend: a red stamp card left "संशोधन" (x 140–760); right three stacked chips (x 820–1800, 140 tall each): "Guardian की photo", "Court से guardian बदलना", "3 adults की सीमा" (the third highlighted yellow).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #change held |
| 0.70 | — | — | pop doc chip on "proof" |
| 3.28 | — | — | shots: [[0,'#change'],[3.28,'#amend']]; chip 1 slides on "Guardian" |
| 5.02 | — | — | chip 2 on "court" |
| 8.06 | — | — | stamp card "संशोधन" lands on "संशोधन" |
| 10.20 | — | — | chip 3 slides + highlight on "3 adults" |

## s043
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: On the minor's (or guarded person's) death the balance goes to the nominee; pre-1 April 2018 accounts are different.
Layout: Left: `posb-passbook` (scale 1.1, centre 560, 520) with a small grey ribbon "मृत्यु पर"; arrow → right card #nom (x 1080–1760, y 300–700): `person-icons` #adult + "Nominee / नामित व्यक्ति". Bottom envelope strip x 120–1800, y 820–960: a calendar chip "1 April 2018 से पहले के खाते".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | passbook present, heading "Balance किसे मिलेगा?" |
| 3.56 | — | — | fade ribbon on "मृत्यु" |
| 4.64 | — | — | draw arrow on "balance"; pop #nom on "nominee" |
| 6.92 | — | — | slide bottom strip up on "1 April 2018" |

## s044
Continues: s043
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Those older accounts with no nomination allowed → payment to the guardian. Turn to depositors who can't do everything themselves.
Layout: Strip text extends: "nomination की अनुमति नहीं थी → payment guardian को" (#g-pay with `person-icons` #guardian icon). At 4.80 shot #assist: heading "जो सारा काम खुद नहीं कर सकते" (red, 56px) centred y 240, with three empty icon tiles pre-placed for next scene (thumb, eye, hand) at y 420–760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout held; fade #nom to grey on "nomination" |
| 3.02 | — | — | pop #g-pay on "payment guardian" |
| 4.80 | — | — | shots: [[0,'#nominee'],[4.80,'#assist']]; words heading on "depositors" |
| 6.64 | — | — | three tiles fade in (outlines only) |

## s045
Continues: s044
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Illiterate, blind or visually challenged applicant comes in person to the Accounts Office with someone known to the office.
Layout: The three tiles fill: "Illiterate / निरक्षर" (`thumb-mark`), "Blind / दृष्टिहीन", "Visually challenged / दृष्टिबाधित" (ink eye icons), each 480 wide at y 360–700. Below at y 760–980: `office-building-icon` labelled "Accounts Office" with two figures (`person-icons` #group cropped to two) walking-pose icons beside it, caption "जाने-पहचाने व्यक्ति के साथ".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tile 1 fills on "Illiterate" |
| 1.21 | — | — | tile 2 on "blind" |
| 2.41 | — | — | tile 3 on "visually" |
| 4.91 | — | — | draw office icon on "Accounts Office" |
| 7.71 | — | — | pop two figures + caption on "जाने-पहचाने" |

## s046
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Signature or thumb impression is confirmed there; an authorised postal officer helps the illiterate depositor.
Layout: `attest-receipt-card` (scale 1.0, x 530–1390, y 180–960) with header "पुष्टि"; mark box holds `thumb-mark`; attest slot holds an `office-building-icon`; on the attest line the text "Authorised postal officer" (Inter 44) with Hindi "अधिकृत डाक अधिकारी" under it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card present |
| 0.65 | — | — | write a signature squiggle in mark box on "signature" |
| 1.94 | — | — | swap squiggle → thumb-mark (pop) on "thumb" |
| 3.00 | — | — | draw green tick beside the box on "पुष्टि" |
| 6.21 | — | — | type officer line on "authorised" |

## s047
Continues: s046
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Every withdrawal needs an independent witness accepted by the office; such a depositor may also open a joint account with a literate depositor.
Layout: Card held, recipient strip at foot gets "हर withdrawal पर: Independent witness / स्वतंत्र गवाह". At 5.51 shot #joint: two figures side by side (x 500–1420) under a single passbook: left with thumb-mark badge, right with pen badge "literate"; caption "Joint खाता भी" (52px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card held |
| 0.56 | — | — | fade strip text on "withdrawal" |
| 3.95 | — | — | highlight "Independent witness" on "independent" |
| 5.51 | — | — | shots: [[0,'#card'],[5.51,'#joint']]; draw figures |
| 7.51 | — | — | pop "literate" badge on "literate" |
| 9.25 | — | — | words caption on "joint" |

## s048
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Physical infirmity → authorise a literate person by GSPR Form 12; the form holds the limits of authority.
Layout: Left red stamp card (x 120–760, y 220–900): "GSPR Form 12" (Inter 72 bold, white) / "संचालन के लिए अधिकार-पत्र" (pale yellow). Right a `consent-form-sheet` (scale 1.4, centre 1300, 580) titled "Form 12"; three field labels to its right appear as checklist next scene: #f1 "अधिकार की सीमा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "शारीरिक कमज़ोरी" (red, 56px) present top-centre |
| 3.39 | — | — | stamp left card on "GSPR" |
| 6.95 | — | — | draw form; pop #adult icon (literate) beside it on "literate" |
| 8.31 | — | — | draw arrow card→person on "authorise" |
| 10.29 | — | — | fade #f1 on "अधिकार" |

## s049
Continues: s048
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Form 12 also carries that person's attested signature and photo; a new authority changes or ends it. Then: a fine difference in certificates.
Layout: Form held; #f2 "attested signature", #f3 "photo", #f4 "नई authority से बदले / ख़त्म" join #f1 as rows beside the form. At 7.76 shot #certs: heading "Certificates में बारीक फ़र्क" (red, 60px) at y 240; two empty white cards (x 120–940, 980–1800, y 360–960), left labelled "Disability categories · guardian से संचालन".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form held |
| 1.26 | — | — | fade #f2 on "attested" |
| 3.11 | — | — | fade #f3 on "photo" |
| 4.26 | — | — | fade #f4 on "authority" |
| 7.76 | — | — | shots: [[0,'#form12'],[7.76,'#certs']]; heading words |
| 10.76 | — | — | left card slides up on "disability" |

## s050
Continues: s049
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Left card fills: a government doctor's certificate from Medical Superintendent, Civil Surgeon or Chief Medical Officer.
Layout: Left card: "सरकारी doctor का certificate" header; three rows "Medical Superintendent", "Civil Surgeon", "Chief Medical Officer" (Inter 46 bold) with small grey "Central / State Government" chip on top. Right card still empty-outlined.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards held |
| 0.88 | — | — | header fades on "doctor" |
| 3.20 | — | — | chip on "Central" |
| 5.00 | — | — | row 1 on "Medical Superintendent" |
| 6.82 | — | — | row 2 on "Civil" |
| 8.36 | — | — | row 3 on "Chief" |

## s051
Continues: s050
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Different from the certificate by the Superintendent of the mental hospital where the person is admitted or treated.
Layout: Right card fills: header "Mental hospital का Superintendent"; `office-building-icon` scale 1.2; line "जहाँ भर्ती है या इलाज चल रहा है". A "≠" sign in amber between the cards (one annotation).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card held |
| 1.42 | — | — | pop "≠" on "अलग" |
| 2.72 | — | — | header + building on "mental hospital" |
| 7.74 | — | — | words the line on "जहाँ" |

## s052
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: From 10 September 2025 the term in forms, stationery and software changes.
Layout: Left: postmark ring (r 170, centre 480, 520) "10 SEP 2025" in red. Right three icon chips stacked x 900–1800: "forms" (`consent-form-sheet` icon), "stationery" (`invoice-sheet` icon), "software" (`system-screen-icon`), labels Hindi-free (English terms). Bottom white term card slot x 160–1760, y 820–980 (empty border).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "नया term" present; stamp postmark on "10" |
| 2.36 | — | — | chip 1 on "forms" |
| 3.22 | — | — | chip 2 on "stationery" |
| 4.31 | — | — | chip 3 on "software"; term card border draws on "term" |

## s053
Continues: s052
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: The term: "persons with mental illness or intellectual disability" — only the word changes; account conditions stay.
Layout: Term card grows to y 600–990 and fills with "persons with mental illness or intellectual disability" (Inter 52 bold, two lines). An envelope chip "सिर्फ शब्द बदला; शर्तें वही" (44px) sits between the postmark and the card, x 900–1800, y 470–570.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words term text (gap 0.3) from "persons" |
| 4.29 | — | — | highlight whole term (soft band) on "ये" |
| 5.32 | — | — | fade chip line 1 "सिर्फ शब्द बदला" on "बदलता" |
| 6.96 | — | — | add "शर्तें वही" on "शर्तें" |

## s054
Continues: no
Section label: RECAP
In: fade 0.5 · Framing: wide, static
Idea: Recap of Parts 1–2, first keyword: eligibility — resident Indian citizen; Aadhaar is not proof of citizenship.
Component: recap-card — title "Part 1 और 2" / seal "4"; rows this screen: "Eligibility / पात्रता" pill "resident Indian citizen"; "Aadhaar ≠ citizenship" (row 2, pill "citizenship का proof नहीं" in slate with cross).
Layout: Envelope card x 260–1660, y 160–990; rows at y 420, 600, 780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card with flap "RECAP · दोहराव" present |
| 5.40 | — | — | row 1 slides in on "पात्रता"; pill on "resident" |
| 7.56 | — | — | green tick row 1 on "citizen" |
| 8.56 | — | — | row 2 on "Aadhaar"; slate cross on "नहीं" (10.76) |

## s055
Continues: s054
Section label: RECAP
In: cut · Framing: wide, static
Idea: NRI → account till maturity, non-repatriation; citizenship lost → account closed; Joint A operate together.
Layout: Card re-flows to a second page: rows 1–2 fade grey and slide up (out), new rows: "NRI" pill "maturity तक · non-repatriation"; "Citizenship गई" pill "खाता बंद"; "Joint A" pill "सब मिलकर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 out; "NRI" row slides in |
| 2.02 | — | — | pill on "maturity"; tick on "पर" (4.64) |
| 5.34 | — | — | row "Citizenship गई" on "Citizenship"; tick on "बंद" (7.36) |
| 7.86 | — | — | row "Joint A" on "Joint"; tick on "मिलकर" (9.34) |

## s056
Continues: s055
Section label: RECAP
In: cut · Framing: wide, static
Idea: Joint B any one alone; POSA max 3 adults; guardian's account belongs to the person on whose behalf it opened.
Layout: Next page of the envelope: "Joint B" pill "कोई भी अकेले"; "POSA" pill "maximum 3 adults"; "Guardian account" pill "उसी का, जिसकी ओर से खुला".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | previous rows out; "Joint B" row in; tick on "अकेले" (2.20) |
| 2.96 | — | — | "POSA" row; pill on "3"; tick on "adults" (4.66) |
| 5.74 | — | — | "Guardian account" row; tick on "खुला" (9.32) |

## s057
Continues: s056
Section label: RECAP
In: cut · Framing: wide, static
Idea: At 18 revised application with opening guardian's attestation; infirmity → GSPR Form 12; illiterate → independent witness on every withdrawal.
Layout: Last page: "18" pill "revised application + attestation"; "GSPR Form 12" pill "शारीरिक कमज़ोरी"; "Independent witness / स्वतंत्र गवाह" pill "illiterate की हर withdrawal". Holds to cut.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | previous rows out; "18" row in |
| 4.00 | — | — | pill; tick on "attestation" |
| 7.50 | — | — | "GSPR Form 12" row; tick on "12" (8.78) |
| 9.74 | — | — | "Independent witness" row; tick on "witness" (12.20) |

## s058
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 3 opens; two key terms: KYC and CDD.
Component: chapter-title — "PART 3 · भाग 3", "Part 3 of 12", "KYC, Aadhaar, Address" / "KYC, Aadhaar और पते का proof"; stamp icon `magnifying-glass` over a mini passbook, value "03". Gives way to key terms at 0.72.
Layout: From 0.72 two perforated key-term stamp cards side by side (x 120–940, 980–1800, y 260–820): #kyc "KYC · Know Your Customer" / "अपने ग्राहक को जानें"; #cdd "CDD · Customer Due Diligence" / "ग्राहक सम्यक तत्परता".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title present; stamp "KYC" word big on it |
| 0.72 | — | — | shots: [[0,'#title'],[0.72,'#terms']]; pop #kyc frame with "KYC" |
| 1.28 | — | — | words "Know Your Customer" |
| 2.40 | — | — | Hindi fades beneath |
| 5.28 | — | — | pop #cdd with "CDD"; words full form on "Customer" (6.96); Hindi at 7.9 |

## s059
Continues: s058
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: CDD defined on a document card (exact words), three keywords lighting as spoken.
Layout: #kyc and #cdd shrink to a top row (y 160–300). Document card x 160–1760, y 340–980: Georgia 46 "Customer Due Diligence means identifying the customer, verifying the required information and obtaining the documents…"; grey source "SB Order 12/2023, Master Circular No. 2, para 1.2"; Hindi "सार (gist): ग्राहक को पहचानना, जानकारी जाँचना, documents लेना".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards shrink; doc card fades in with text |
| 1.42 | — | — | highlight words 'identifying the customer' on "पहचानना" |
| 3.66 | — | — | highlight 'verifying the required information' on "verify" |
| 7.70 | — | — | highlight 'obtaining the documents' on "documents"; gist fades at 8.2 |

## s060
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Who is a "customer": holds an account, holds a savings certificate, has a business relationship with POSB — and the person on whose behalf the account runs.
Photo: nsc-certificate-paper-cutout — small cut-out (h 260) on card 2; else draw a certificate icon.
Layout: Heading "Customer कौन है?" (red 60px) y 210. Four tiles in a row (x 120–1800, each 390 wide, y 330–860): `posb-passbook` "खाता"; certificate "savings certificate"; handshake ink icon "POSB से business relationship"; #guardian icon "जिसकी ओर से खाता चलता है" (yellow-bordered, empty till 8.12).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading present |
| 1.52 | — | — | pop tile 1 on "खाता" |
| 2.78 | — | — | pop tile 2 on "savings certificate" |
| 5.12 | — | — | pop tile 3 on "POSB" |
| 8.52 | — | — | pop tile 4 on "व्यक्ति" |

## s061
Continues: s060
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: That person is the beneficial owner. KYC data is confidential: not for cross-selling or unrelated use.
Layout: 0–2.6 key-term chip under tile 4: "Beneficial owner / लाभार्थी स्वामी". At 2.70 shot #conf: `padlock-icon` (scale 1.2, centre 520, 560) on a folder labelled "KYC"; right column: "KYC जानकारी गोपनीय" (red 56px), then slate-struck chips "cross-selling" and "असंबंधित काम" each with slate cross.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop key-term chip "Beneficial owner" on "beneficial" |
| 2.70 | — | — | shots: [[0,'#customer'],[2.70,'#conf']]; draw padlock + folder |
| 4.30 | — | — | words "गोपनीय" line on "गोपनीय" |
| 6.14 | — | — | chip "cross-selling" + strike on "cross-selling" |
| 7.30 | — | — | chip "असंबंधित काम" + strike on "असंबंधित" |

## s062
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: No account without a name, in a fictitious name, or benami; application is GSPR Form 1.
Layout: Left half three slate-crossed name tags (x 120–900, y 260–820, each 170 tall): "बिना नाम", "नकली नाम", "benami". Right: `consent-form-sheet` (scale 1.3, centre 1340, 560) with red header text "GSPR Form 1" (white, 44px) and label "Account opening / खाता खोलने का आवेदन" under it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three empty tag outlines present |
| 1.02 | — | — | tag 1 text + slate cross on "बिना" |
| 3.22 | — | — | tag 2 on "नकली" |
| 5.08 | — | — | tag 3 on "benami" |
| 7.14 | — | — | slide form from right on "application"; type "GSPR Form 1" on "GSPR" (8.12) |

## s063
Continues: s062
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: With Form 1: photo, minor's age proof, medical certificate if needed; then opening deposit with its deposit document.
Layout: Tags slide out left; Form 1 moves to the left (x 160–700). Right a checklist card x 780–1800, y 200–980, rows (46px): "photo", "minor की उम्र का proof", "medical certificate (ज़रूरत हो तो)", "opening deposit + deposit document", (row 5 slot for next scene).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tags out; form moves left; checklist card appears |
| 1.24 | — | — | row 1 on "photo" |
| 1.65 | — | — | row 2 on "minor" |
| 4.75 | — | — | row 3 on "medical" |
| 6.62 | — | — | row 4 on "opening deposit" (rupee-note-stack icon small) |

## s064
Continues: s063
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Plus identity documents; office may ask for business and financial-status documents. Then: Aadhaar.
Layout: Checklist row 5 "पहचान के documents" (`id-card` icon); under the card a grey dashed chip "Office चाहे तो: business और financial status के documents". At 8.37 big "Aadhaar" word (Inter 96 bold) replaces the screen centre on envelope panel.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list held |
| 0.27 | — | — | row 5 on "पहचान" |
| 2.01 | — | — | dashed chip on "Office चाहे" |
| 8.37 | — | — | shots: [[0,'#form1'],[8.37,'#aadhaar']]; tracking "Aadhaar" in |

## s065
Continues: s064
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Aadhaar at opening; if not yet made, proof of enrolment application; then Aadhaar number within 6 months of opening.
Layout: Timeline card x 140–1780, y 300–900: left node "खाता खुला" (`posb-passbook` small) at x 300; right node at x 1500 a red stamp "6 महीने"; track between. Above node 1: two chips "Aadhaar" and fallback "Aadhaar enrolment application का proof" (yellow-bordered).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Aadhaar" word moves to top heading; node 1 present |
| 1.30 | — | — | chip "Aadhaar" pops on "Aadhaar देना" |
| 4.66 | — | — | fallback chip slides in on "enrolment" |
| 9.52 | — | — | grow track from node 1 on "खाता खुलने" |
| 11.34 | — | — | stamp "6 महीने" on "6" |

## s066
Continues: s065
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Not given in 6 months → account non-operational until Aadhaar arrives; money is not forfeited, only operation stops.
Layout: Past the 6-month node a slate band "non-operational" (Inter 52) with a pause icon; under it "जब तक Aadhaar न आए". Bottom two chips: slate-struck "पैसा ज़ब्त" and plain "बस खाता चलना रुकता है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline held |
| 3.64 | — | — | slide slate band on "non-operational" |
| 5.26 | — | — | fade "जब तक Aadhaar न आए" |
| 7.00 | — | — | chip "पैसा ज़ब्त" + strike on "नहीं" (7.38) |
| 8.98 | — | — | chip 2 on "चलना" |

## s067
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Address: if Aadhaar/PAN doesn't show the current address, give a certified copy of an Officially Valid Document.
Layout: Left: `id-card` titled "Aadhaar" and `pan-card-generic` "PAN" stacked (x 140–720) with an ink house icon and a slate "?" beside "आज का पता"; right a perforated key-term stamp card x 820–1800, y 320–820: "Officially Valid Document" / "आधिकारिक रूप से वैध दस्तावेज" + small chip "certified copy".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "पता" (red) present |
| 0.74 | — | — | pop Aadhaar card; PAN at 1.72 |
| 3.06 | — | — | house icon + "आज का पता?" on "आज" |
| 5.54 | — | — | pop stamp card; words term on "Officially" |
| 7.84 | — | — | chip on "certified" |

## s068
Continues: s067
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: The short form OVD; General Rules list five OVDs.
Layout: In the stamp card a big "OVD" (Inter 110 bold) sits above the full name (card regrows). Left cards fade to grey. Bottom: five empty numbered slots (red circle 1–5) on an envelope strip x 140–1780, y 860–980.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | held |
| 3.22 | — | — | stamp "OVD" on "OVD" |
| 5.62 | — | — | chip "General Rules" on "General" |
| 6.88 | — | — | five slots pop (stagger 0.1) on "पाँच" |

## s069
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: The five OVDs (full list shown; this scene names four).
Photo: indian-passport-cover-cutout — cut-out cover in row 1 icon slot (h 180); else draw a passport booklet icon.
Layout: Heading "5 OVD" (red) y 190. White list card x 160–1760, y 260–990, five rows 140 tall, each icon + English bold 48 + Hindi 36: 1 "Passport / पासपोर्ट"; 2 "Driving licence / ड्राइविंग लाइसेंस"; 3 "Voter's Identity Card / मतदाता पहचान पत्र" (grey "Election Commission of India"); 4 "MGNREGA job card / मनरेगा जॉब कार्ड" (grey "State Government officer के signature"); 5 "NPR letter / राष्ट्रीय जनसंख्या रजिस्टर का पत्र".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + all row outlines; row 1 fades in on "Passport" |
| 1.02 | — | — | row 2 on "Driving" |
| 2.36 | — | — | row 3 on "Election" |
| 5.64 | — | — | row 4 on "State"; highlight "MGNREGA" on 8.26 |

## s070
Continues: s069
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Fifth OVD: NPR letter with name and address. If the document has an old address → separate papers only to show today's address.
Layout: List held; row 5 lands; rows 1–4 to grey at 3.0. Hold until 7.17 (last row + 2 s). At 7.17 shot #oldaddr: an `id-card` with an ink house icon struck slate "पुराना पता" left, arrow → right a yellow-tinted house "आज का पता" (x 1100–1700).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list held |
| 0.56 | — | — | row 5 fades in on "National"; underline "नाम और पते" on 2.98 |
| 5.45 | — | — | rows dim to grey (row 5 stays) |
| 7.17 | — | — | shots: [[0,'#ovd'],[7.17,'#oldaddr']]; strike "पुराना पता" |
| 7.95 | — | — | draw arrow + pop "आज का पता" on "सिर्फ आज" |

## s071
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Four kinds of current-address papers (all four on screen); first: utility bill not more than 2 months old.
Layout: Heading "आज के पते के लिए: 4 papers" (red, 52) y 190. White 2×2 grid x 140–1780, y 260–990, each card 800×350: #e1 "Utility bill" (bulb ink icon) / "2 महीने से पुराना नहीं"; #e2 "Property / municipal tax receipt"; #e3 "Pension / family-pension payment order"; #e4 "Accommodation allotment letter / leave-and-licence agreement". All four labels in from the start (grey), each brightens on its word.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading present |
| 2.42 | — | — | grid fades in (all four, grey) on "screen" |
| 3.06 | — | — | #e1 to ink + red edge on "Utility" |
| 4.72 | — | — | stamp chip "2 महीने" on #e1 on "2" |

## s072
Continues: s071
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Utility kinds: electricity, telephone, post-paid mobile, piped gas, water; then property tax receipt; then government/PSU pension order.
Layout: Grid held. In #e1 a row of five small ink icons with Hindi/English labels (bijli, telephone, post-paid mobile, piped gas, पानी), 40px each, inside the card. Then #e2 brightens, then #e3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | icon 1 "बिजली" pops |
| 0.92 | — | — | "telephone" |
| 1.86 | — | — | "post-paid mobile" |
| 3.40 | — | — | "piped gas"; "पानी" at 4.52 |
| 5.14 | — | — | #e2 brightens on "Property"; #e1 to grey |
| 8.00 | — | — | #e3 brightens on "सरकारी"; grey "सरकारी या PSU" line in it |

## s073
Continues: s072
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Pension order with address; employer's accommodation allotment letter or leave-and-licence agreement; those employers are of six kinds.
Layout: Grid held; #e3 gets "पते के साथ"; #e4 brightens with `indemnity-agreement-paper` icon. Hold grid until 4.4 + 2 s. At 7.42 shot #emp: heading "ये employers: 6 तरह" and a 3×2 grid of white chips (x 140–1780, y 300–940): Government departments · Statutory or regulatory bodies · Public-sector undertakings · Scheduled commercial banks · Financial institutions · Listed companies (Inter 46, each with small ink building icon; Hindi gist beneath 34px: सरकारी विभाग, वैधानिक/नियामक संस्थाएँ, सार्वजनिक उपक्रम, अनुसूचित वाणिज्यिक बैंक, वित्तीय संस्थाएँ, सूचीबद्ध कंपनियाँ).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "पते के साथ" fades in #e3 |
| 1.68 | — | — | #e4 brightens on "employers" |
| 6.42 | — | — | underline "leave-and-licence" in #e4 |
| 7.42 | — | — | shots: [[0,'#grid'],[7.42,'#emp']]; all six chips pop (stagger 0.15) on "employers" |

## s074
Continues: s073
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Employers list held (from government departments to listed companies); this proof is temporary — within 3 months…
Layout: #emp held until 3.28 + ~2 s. At 5.06 sub-shot #temp: left a slate-edged envelope card "Temporary proof / अस्थायी proof" (x 160–700, y 300–700); right `due-date-calendar` (scale 1.4, centre 1260, 440) with a red stamp "3 महीने के अंदर" beside it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight chip 1 on "सरकारी" |
| 2.54 | — | — | highlight chip 6 on "listed" |
| 5.06 | — | — | shots: [[0,'#emp'],[5.06,'#temp']]; stamp "temporary" chip |
| 7.42 | — | — | `due-date-calendar` draws; stamp "3 महीने" on "3" |

## s075
Continues: s074
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Within 3 months give updated Aadhaar, PAN or certified OVD with the new address; and again for any later change.
Layout: Under the calendar, three chips in a row (x 760–1800, y 640–800): "Aadhaar", "PAN", "certified OVD" with small house icons ("नए पते वाला" grey label above them). Bottom strip y 860–980: "पता फिर बदले → फिर नया document" .
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | label "नए पते वाला" fades |
| 1.38 | — | — | chip "Aadhaar" |
| 2.26 | — | — | chip "PAN" |
| 3.24 | — | — | chip "certified OVD" |
| 6.04 | — | — | bottom strip slides up on "बाद में" |

## s076
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Two numbers to remember: utility bill up to 2 months old; new-address proof within 3 months.
Layout: Heading "दो नंबर याद रखिए" (red 60) y 200. Two big perforated stamp cards (x 160–900, 1020–1760, y 300–940): left "2" huge (white on red) + "महीने" + label "Utility bill · इतना पुराना तक"; right "3" huge + "महीने" + "नए पते का proof · इसके अंदर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading present; both card outlines faint (envelope) |
| 1.30 | — | — | pulse heading on "दो नंबर" |
| 3.24 | — | — | left card slides up on "Utility"; stamp "2" on "2" (4.08) |
| 6.12 | — | — | right card on "नए पते"; stamp "3" on "3" (7.56) |

## s077
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: fade 0.4 · Framing: wide, static
Idea: What Aadhaar doesn't prove: it proves identity (authentication / offline verification) but not citizenship or domicile.
Layout: Heading "Aadhaar क्या साबित करता है?" (red 56) y 200. Left `id-card` titled "Aadhaar" (scale 1.6, x 140–620). Right three rows (x 720–1800): "Identity · पहचान" with green tick (grey line "Authentication / offline verification"); "Citizenship · नागरिकता" slate cross + strike; "Domicile · निवास" slate cross + strike; (row 4 slot for next scene).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + Aadhaar card present |
| 2.34 | — | — | grey method line fades on "Authentication" |
| 6.10 | — | — | row "Identity" + green tick on "पहचान" |
| 8.56 | — | — | row "Citizenship" + strike on "citizenship" |
| 9.54 | — | — | row "Domicile" + strike on "domicile" |

## s078
Continues: s077
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Nor firm proof of date of birth → schemes need a separate age proof. Exam confusion: address, age and citizenship…
Layout: Row 4 "जन्म तिथि का पक्का proof" + slate strike; chip under it "उम्र का अलग proof ज़रूरी" (yellow band). At 7.50 shot #three: three tall white cards (x 160–1760, y 300–940): "पता", "उम्र", "Citizenship" each with an ink icon (house, calendar, a plain flag-free passport-like booklet), separated by gaps; a small "Exam" pill top.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 fades in on "जन्म" |
| 2.40 | — | — | strike row 4 on "नहीं" |
| 4.88 | — | — | chip + highlight on "अलग proof" |
| 7.50 | — | — | shots: [[0,'#aadhaar'],[7.50,'#three']]; "Exam" pill pops |
| 9.68 | — | — | cards pop on "पता", "उम्र" (10.14), "citizenship" (11.06) |

## s079
Continues: s078
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Three separate checks.
Layout: The three cards held; ink dividers between them draw down; caption under them "तीन अलग जाँचें" (red 56).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards held |
| 0.82 | — | — | draw two divider lines on "अलग" |
| 1.32 | — | — | words caption on "जाँचें" |
## s080
Continues: no
Section label: PART 4 · PAN
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 4 opens; PAN is its own duty, even after Aadhaar.
Component: chapter-title — "PART 4 · भाग 4", "PAN: when and how verified" / "PAN: कब ज़रूरी, और कैसे verify", "Part 4 of 12"; stamp icon = pan-card-generic, value "04".
Sub-shots: #title 0.00 · #term 2.60
Layout: #term: left red stamp card (120–860, 200–940) "PAN" 160px, "Permanent Account Number" 52px, "स्थायी खाता संख्या" 44px; right (960–1800): #aadhaar id-card (title "Aadhaar") and #pan pan-card-generic side by side at y 260–520; lines below: #l1 "Aadhaar दिया → फिर भी PAN ज़रूरी" (y 640), #l2 "खाता खोलते समय PAN नहीं दिया?" (y 760), #slots three empty numbered circles 1 2 3 (y 880).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title on screen, stamp drawn |
| 2.60 | — | — | cut to #term: stamp card with "PAN", "Permanent Account Number" and Hindi already on (the voice said them over the title) |
| 2.91 | — | — | pop #aadhaar on "Aadhaar" |
| 4.81 | — | — | pop #pan on "PAN"; fade #l1 |
| 7.74 | — | — | type #l2 on "खाता" |
| 10.56 | — | — | pop #slots stagger 0.15 on "तीन" |

## s081
Continues: no
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: The three PAN triggers, built one by one (screen-notes table).
Layout: Full white card #card (100–1820, 160–1000), red heading "PAN कब देना होगा?" (y 230). Rows 150 tall from y 310, each: red number badge, English line 52px bold, Hindi 40px grey under it.
#r1 "Balance at any time exceeds ₹50,000" / "balance किसी भी समय ₹50,000 से ऊपर"; #r2 "Credits in a financial year exceed ₹1,00,000" / "एक financial year में कुल जमा ₹1 lakh से ऊपर"; (#r3, #r4, #r5 come in s082–s083).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #card and heading on screen |
| 1.34 | — | — | slide #r1 from left on "पहली" |
| 4.56 | — | — | highlight "₹50,000" in #r1 (words) on "₹50,000" |
| 6.52 | — | — | slide #r2 from left on "दूसरी" |
| 10.34 | — | — | highlight "₹1,00,000" in #r2 on "₹1" |

## s082
Continues: s081
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Third trigger, then "the earliest one counts".
Layout: Same card. #r3 "Withdrawals and transfers in a month exceed ₹10,000" / "एक महीने में कुल निकासी और transfer ₹10,000 से ऊपर" (y 610). #r4 yellow-bordered row with arrow: "→ PAN within 2 months of the earliest" / "जो घटना सबसे पहले हो, उससे 2 महीने में PAN" (y 770).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #r1, #r2 held |
| 1.16 | — | — | slide #r3 from left on "तीसरी" |
| 5.54 | — | — | highlight "₹10,000" in #r3 |
| 7.54 | — | — | color #r1–#r3 Hindi lines to grey; slide #r4 from left on "इनमें" |
| 9.04 | — | — | underline "earliest" in #r4 on "पहले" |

## s083
Continues: s082
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: "2 months" lands; then the exact rule text with its two key words.
Sub-shots: #table 0.00 · #doc 2.96
Layout: #table = s082 card plus #r5 slate footer "else account non-operational until PAN" / "वरना PAN आने तक खाता non-operational" (y 920). #doc: white document card (140–1780, 180–760), Georgia 50px: "…within 2 months from the earliest occurrence…" / "…The balance at any time in the account exceeds Rs. 50,000…"; grey source "GSP General Rules, 2018 · Rule 6(1)(b) · G.S.R. 238(E), 31 March 2023"; "सार (gist): सीमा पार होते ही, सबसे पहली घटना से 2 महीने में PAN". #chip1 sand chip below (y 880): "Exceeds = सीमा से ऊपर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #table held |
| 0.68 | — | — | pulse "2 months" pill in #r4; fade #r5 |
| 2.96 | — | — | cut to #doc (card, text, source on screen) |
| 5.56 | — | — | highlight words "exceeds" (#fde9a6) |
| 6.70 | — | — | highlight words "earliest" |
| 7.78 | — | — | pop #chip1 on "Exceeds" |

## s084
Continues: s083
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Exactly ₹50,000 does not cross; the earliest event fixes the clock.
Layout: #doc held top; chips row y 840–980: #chip1 held (left, x 140–620), #chip2 "₹50,000 ठीक → सीमा पार नहीं" (x 660–1180, slate cross), #chip3 "Earliest = सबसे पहली घटना" (x 1220–1780). Then #line "बाद की घटना → 2 महीने फिर से शुरू नहीं" replaces nothing: sits on a soft yellow band under the doc text (y 700).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #doc, #chip1 held |
| 1.00 | — | — | pop #chip2 on "₹50,000" |
| 3.36 | — | — | draw slate cross in #chip2 on "नहीं" |
| 4.16 | — | — | pop #chip3 on "Earliest" |
| 7.02 | — | — | reveal #line from left on "एक सीमा" |
| 12.08 | — | — | underline "शुरू नहीं" in #line |

## s085
Continues: no
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Worked example, built line by line.
Layout: Heading "एक example" (red, y 220). Left: two due-date-calendar pages #cal1 (x 160, y 300, scale 1.1; band label "July", day cell "10") and #cal2 (x 160, y 660 … stacked, band "August", cell "20"). Right white card (620–1800, 300–940): #e1 "10 July · balance ₹50,100" (y 430), #e1b "→ 2 months start" (y 520); #e2 "20 Aug · credits cross ₹1,00,000" (y 720), #e2b "→ no restart" (y 810).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and empty card on screen |
| 1.30 | — | — | pop #cal1; draw its yellow ring on "10" |
| 2.24 | — | — | type #e1 on "balance" |
| 3.56 | — | — | highlight "₹50,100" in #e1 |
| 5.44 | — | — | pop #cal2 on "20" |
| 6.44 | — | — | type #e2 on "साल" |
| 7.68 | — | — | highlight "₹1,00,000" in #e2 |

## s086
Continues: s085
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Clock runs from 10 July, no restart; no PAN → non-operational.
Layout: Same; card lifts to y 300–860. #e1b green "→ 2 months start"; #e2b slate "→ no restart" with a slate cross. Envelope band #band (100–1820, 890–1000): "2 महीने में PAN नहीं → खाता non-operational".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | example held |
| 0.66 | — | — | fade #e1b on "10 July"; underline #e1b |
| 3.78 | — | — | pulse #cal1 on "पहले" |
| 5.00 | — | — | fade #e2b on "20 August"; draw slate cross beside it on "नहीं" (6.82) |
| 7.75 | — | — | slide #band from down on "2 महीने" |
| 11.47 | — | — | highlight "non-operational" in #band |

## s087
Continues: s086
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: "…until PAN comes"; then the counter staff's duty (SB Order 02/2024).
Sub-shots: #ex 0.00 · #staff 2.18
Layout: #ex = s086 with #until "जब तक PAN न मिले" added at band's right end. #staff: left office-building-icon with pill "Counter staff" (x 140–620, y 260–760); right white doc card (700–1800, 220–760): red postmark "SB Order 02/2024", line 48px "जिस दिन घटना हो," (#s1) … "उसी दिन valid PAN" comes in s088.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ex held |
| 0.10 | — | — | type #until on "जब तक" |
| 2.18 | — | — | cut to #staff: building and card on screen |
| 3.70 | — | — | pulse pill "Counter staff" on "अलग" |
| 5.04 | — | — | stamp postmark "SB Order 02/2024" on "2024" |
| 7.76 | — | — | type #s1 on "जिस दिन" |

## s088
Continues: s087
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Same day for staff; 2 months is only the depositor's outer limit.
Layout: #staff held; #s2 "उसी दिन valid PAN लीजिए" (big, y 520) under #s1. Bottom row (140–1780, 800–980): #c1 sand chip "Depositor → 2 महीने = आख़िरी सीमा", #c2 yellow chip "Staff → उसी दिन"; #c3 line "इंतज़ार का बहाना" in slate (centre, y 960) later struck.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #staff held |
| 0.00 | — | — | type #s2 on "उसी दिन"; highlight "उसी दिन" (1.44) |
| 2.22 | — | — | pop #c1 on "2 महीने" |
| 5.76 | — | — | pop #c2 on "Staff" |
| 6.78 | — | — | fade #c3 on "इंतज़ार"; strike #c3 on "नहीं" (8.08) |

## s089
Continues: s088
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Act on the event, then keep watching; no event → don't press for PAN on a small account.
Layout: #staff card held; chips #c1–#c3 fade grey. New envelope panel #p (140–1780, 800–990): #p1 "घटना पर काम → फिर नज़र" (left half), #p2 "कोई घटना नहीं → छोटा खाता: PAN पर ज़ोर नहीं" (right half, green edge = allowed).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #staff, chips held; color chips to grey; fade #p, type #p1 on "घटना" |
| 1.68 | — | — | pulse "नज़र" in #p1 on "नज़र" |
| 3.26 | — | — | type #p2 on "कोई घटना" |
| 7.50 | — | — | underline "ज़ोर नहीं" on "ज़ोर" |

## s090
Continues: no
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: No-PAN declaration on Form 97; it doesn't end the PAN duty.
Layout: Left consent-form-sheet #form (x 200–620, y 240–800, scale 1) with header written "Form 97"; right: key-term card (720–1780, 240–620): "Form 97" 96px, "no-PAN declaration" 52px, "बिना PAN की घोषणा" 44px. Bottom envelope band #b (140–1780, 780–960): "Declaration देने से PAN की ज़िम्मेदारी ख़त्म नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #form on screen (blank header) |
| 1.28 | — | — | write "Declaration" on form's first line on "declaration" |
| 4.74 | — | — | type "Form 97" in header; pop key-term card on "Form" |
| 6.80 | — | — | slide #b from down on "Declaration" |
| 10.56 | — | — | underline "ख़त्म नहीं" on "ख़त्म" |

## s091
Continues: no
Section label: PART 4 · PAN
In: fade 0.4 · Framing: wide, static
Idea: Finacle's PAN validation sends three items to be matched.
Layout: Left system-screen-icon #mon (x 140–700, y 280–840, scale 1.4), screen text "Finacle · PAN validation" (Inter 44). Three arrows to the right into three white field cards stacked (900–1780): #f1 "PAN number" (y 280–440), #f2 "Full name / पूरा नाम" (y 480–640), #f3 "Date of birth / जन्म तिथि" (y 680–840).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "PAN की जाँच" (red, y 210) and #mon on screen |
| 1.98 | — | — | type screen text on "Finacle" |
| 4.10 | — | — | draw three arrows stagger 0.2 on "तीन" |
| 6.12 | — | — | pop #f1 on "PAN" |
| 7.08 | — | — | pop #f2 on "customer" |

## s092
Continues: s091
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Full name = first + middle + last; the response is read by the PA, Postmaster or Supervisor.
Layout: Same. Inside #f2 three small sand boxes "first · middle · last" (#n1–#n3). Bottom row (140–1780, 900–1000): three red pills #k1 "Counter PA", #k2 "Postmaster", #k3 "Supervisor", grey Hindi before them "जवाब देखता है:".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | held |
| 0.54 | — | — | pop #f3 on "जन्म" |
| 2.60 | — | — | pop #n1 on "first", #n2 3.22, #n3 3.88 |
| 5.40 | — | — | fade "जवाब देखता है:" |
| 5.98 | — | — | pop #k1; #k2 at 7.48; #k3 at 8.62 |

## s093
Continues: no
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Five PAN validation responses (screen-notes table), first two.
Layout: White table card (100–1820, 160–1000), red header row "जवाब · response | नतीजा". Five rows 130 tall from y 260 (all on screen as grey outlines first): #r1 "PAN existing and valid, details match" → #v1 green tick "accept"; #r2 "Existing PAN, name does not match" → #v2 slate cross "do not accept"; #r3 "Existing PAN, date of birth does not match" → "do not accept"; #r4 "Non-individual PAN" → "not for an individual NSS account"; #r5 "Aadhaar-PAN link inoperative" → "higher-TDS treatment". Hindi one-liners under each verdict (40px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card and header on screen |
| 1.40 | — | — | fade all five row texts in grey on "screen" |
| 3.48 | — | — | color #r1 to ink on "PAN valid" |
| 5.88 | — | — | pop #v1 (green tick, "accept / स्वीकार") on "PAN स्वीकार" |
| 7.38 | — | — | color #r2 to ink |
| 9.18 | — | — | pop #v2 (slate cross, "do not accept / स्वीकार नहीं") on "मिलता" |

## s094
Continues: s093
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Rows 3 and 4.
Layout: Same table; #v3 slate cross "do not accept / स्वीकार नहीं"; #v4 slate "not for an individual NSS account / individual खाते में नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held; color #r1–#r2 lines to grey |
| 0.38 | — | — | color #r3 to ink on "है" |
| 2.18 | — | — | pop #v3 on "मिलती" |
| 4.40 | — | — | color #r4 to ink on "Non-individual" |
| 8.42 | — | — | pop #v4 on "नहीं" |

## s095
Continues: s094
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Row 5: inoperative link → higher TDS, not a fake PAN.
Layout: Same table; #v5 amber "higher-TDS treatment / ऊँचे TDS वाला treatment"; #note sand chip under the table right (1100–1800, 930–1000) "नकली या बेमेल PAN से अलग".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows held; color #r3–#r4 to grey |
| 0.34 | — | — | color #r5 to ink on "Aadhaar-PAN" |
| 3.00 | — | — | pop #v5 on "ऊँचे"; highlight "higher-TDS" |
| 5.30 | — | — | pop #note on "ये आख़िरी case" |
| 8.58 | — | — | underline "अलग" in #note on "अलग" |

## s096
Continues: s095
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: The three linking codes beneath the table.
Layout: Table rows lift to y 160–760 (move by [0,-60], already compact); codes strip (100–1820, 800–990) of three perforated stamp tiles: #y "Y = operative / चालू", #rr "R = inoperative / निष्क्रिय", #na "NA = non-individual PAN".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; strip outline fade; heading "Aadhaar-PAN linking codes" |
| 1.24 | — | — | pulse strip on "तीन" |
| 2.78 | — | — | pop #y on "Y" |
| 4.74 | — | — | pop #rr on "R"; pulse #r5 |
| 7.10 | — | — | pop #na on "NA"; pulse #r4 |

## s097
Continues: no
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Exam trap: existing ≠ operative; a PAN of another name/DOB isn't this customer's.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल": "Existing PAN ≠ operative PAN" / "मौजूद होना और चालू होना, अलग"; card 1 "Existing · मौजूद" stamp "R?", card 2 "Operative · चालू" stamp "Y"; remember bar "दूसरे नाम या जन्म तिथि का PAN → इस customer का नहीं". Drop the closing lines.
Layout: banner 100–1820 × 170–380; two cards 100–940 and 980–1820, y 420–760; bar y 800–980.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner on screen |
| 2.94 | — | — | slide card 1 up on "existing" |
| 5.10 | — | — | slide card 2 up on "operative" |
| 6.74 | — | — | underline "≠" line on "findings" |
| 7.76 | — | — | reveal bar from left on "किसी दूसरे" |
| 13.10 | — | — | highlight "इस customer का नहीं" on "customer" |

## s098
Continues: no
Section label: RECAP
In: fade 0.5 · Framing: wide, static
Idea: Recap of Part 3 on an envelope card.
Component: recap-card — title "Part 3 · KYC और पता", seal "3"; rows: "KYC · Know Your Customer / अपने ग्राहक को जानें" pill "पहचान + पता"; "Aadhaar enrolment proof / enrolment का proof" pill "6 महीने"; "Address proof / पते का proof" pill "bill 2 महीने · नया पता 3 महीने".
Layout: envelope card 160–1760 × 170–990; flap with title; rows y 430/600/770.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card and flap title on screen |
| 0.94 | — | — | fade three row outlines |
| 5.76 | — | — | type row 1 term on "KYC" |
| 7.00 | — | — | fade row 1 Hindi on "Know"; draw green tick at 7.62 |

## s099
Continues: s098
Section label: RECAP
In: cut · Framing: wide, static
Idea: Rows 2 and 3 tick.
Layout: Same envelope.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 held ticked |
| 0.00 | — | — | fade row 2 term on "Aadhaar" |
| 4.00 | — | — | pop row 2 pill "6 महीने" on "6"; draw green tick at 5.02 |
| 5.94 | — | — | fade row 3 term on "Utility" |
| 6.88 | — | — | pop pill part "bill 2 महीने" on "2" |
| 9.98 | — | — | pop pill part "नया पता 3 महीने" on "3"; draw tick at 11.14 |

## s100
Continues: no
Section label: RECAP
In: cut · Framing: wide, static
Idea: Second envelope: Part 4 PAN triggers.
Component: recap-card — title "Part 4 · PAN", seal "3"; rows: "PAN triggers / PAN कब" pill "₹50,000 · ₹1,00,000 · ₹10,000"; "Earliest + 2 months / सबसे पहली घटना से 2 महीने" pill "वरना non-operational"; "Name / DOB mismatch / नाम या जन्म तिथि बेमेल" pill "स्वीकार नहीं".
Layout: as s098.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, flap title, row 1 term on screen |
| 2.54 | — | — | pop pill item "₹50,000" |
| 5.16 | — | — | pop pill item "₹1,00,000" |
| 7.86 | — | — | pop pill item "₹10,000"; draw green tick at 9.68 |

## s101
Continues: s100
Section label: RECAP
In: cut · Framing: wide, static
Idea: Rows 2 and 3 tick.
Layout: Same envelope.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked; fade row 2 term on "सबसे पहली" |
| 1.82 | — | — | pop row 2 pill on "2 महीने" |
| 4.84 | — | — | highlight "non-operational" in pill; tick row 2 |
| 5.48 | — | — | fade row 3 term on "नाम" |
| 8.66 | — | — | pop row 3 pill "स्वीकार नहीं" on "स्वीकार"; draw green tick at 9.14 |

## s102
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 5 opens; four questions before the account is complete.
Component: chapter-title — "PART 5 · भाग 5", "Counter checks of KYC documents" / "Counter पर KYC documents की जाँच", "Part 5 of 12"; stamp icon magnifying-glass over posb-passbook, value "05".
Photo: post-office-counter-scale — paper cut-out, white border, −2° tilt, left of the questions, caption "Post office counter"; else draw office-building-icon there.
Sub-shots: #title 0.00 · #q 1.92
Layout: #q: photo (120–760, 260–760); right white card (820–1800, 200–980), red heading "चार सवाल"; rows #q1 "खाता किसका है?", #q2 "कौन चलाएगा?", #q3 "Scheme में खाता-type allowed?", #q4 (s103) each 150 tall with red number.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title on screen |
| 1.92 | — | — | cut to #q: photo, card, heading |
| 4.44 | — | — | slide #q1 from left on "खाता" |
| 7.26 | — | — | slide #q2 on "कौन" |
| 8.54 | — | — | slide #q3 on "Scheme" |

## s103
Continues: s102
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Fourth question; form, CIF and documents must show one person.
Sub-shots: #q 0.00 · #match 4.00
Layout: #q4 "Documents application का साथ देते हैं?". #match: three items in a row y 300–700: consent-form-sheet #aof (label "Account-opening form"), cbs tag card #cif (white card "CIF"), id-card #docs (label "Documents"); below centre person-icons #adult (y 760–980) with three ink lines drawn up to the items; line "तीनों = एक ही व्यक्ति" right of the figure.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #q held |
| 0.22 | — | — | slide #q4 on "documents" |
| 4.00 | — | — | cut to #match; pop #aof |
| 5.86 | — | — | pop #cif on "CIF" |
| 6.70 | — | — | pop #docs on "documents" |
| 7.68 | — | — | fade #adult, draw three lines stagger 0.15, type line on "तीनों" |

## s104
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: CIF key term; then the photos table begins.
Sub-shots: #term 0.00 · #photos 3.91
Layout: #term: key-term stamp card centred (360–1560, 260–860): "CIF" 160px, "Customer Information File" 56px, "ग्राहक सूचना फाइल" 46px. #photos: white table (100–1820, 170–1000), red header "Photographs · कितनी photos"; rows from y 290, 150 tall: #p1 "Paper process" → "2 photos" (red pill), #p2 "BO account" → "3 photos", #p3 "Every joint holder" → "हर holder की", #p4 "Minor's account" → "guardian's photo only". Rows 2–4 shown grey from the start.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card shown with "CIF" |
| 1.28 | — | — | words "Customer Information File" on "Customer" |
| 2.66 | — | — | fade Hindi on "File" |
| 3.91 | — | — | cut to #photos; all four row labels grey |
| 4.19 | — | — | color #p1 to ink on "process" |
| 5.97 | — | — | pop pill "2 photos" on "2"; small note "recent passport-size" on "recent" |

## s105
Continues: s104
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: BO 3, every joint holder, minor → guardian only.
Layout: Same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; color #p2 to ink |
| 1.41 | — | — | pop pill "3 photos" on "3" |
| 2.31 | — | — | color #p3 to ink; pop pill "हर holder की" on "joint" |
| 4.53 | — | — | color #p4 to ink on "minor" |
| 6.79 | — | — | pop pill "guardian's photo only / सिर्फ guardian की" on "सिर्फ"; underline "only" |

## s106
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Where photos go: HO/SO (placement table).
Layout: Two white columns (100–940, 980–1820; y 200–980), red header bands: #hdA "HO or SO" (left), #hdB "BO" (right, grey until s107). Under each, document icons with labels: left #a1 consent-form-sheet "Account-opening form", #a2 consent-form-sheet "KYC form"; right (s107) #b1 registered-list-sheet "Specimen Signature Book", #b2 "Account-opening form", #b3 "KYC form". Small photo square on each document.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Photo कहाँ लगती है" (y 180 … inside card) and both empty columns |
| 3.18 | — | — | color #hdA red; type "HO or SO" on "HO" |
| 5.20 | — | — | pop #a1 on "account-opening" |
| 7.00 | — | — | pop #a2 on "KYC" |

## s107
Continues: s106
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: BO adds the Specimen Signature Book → one extra photo.
Layout: Right column fills; #plus yellow circle "+1" beside #b1 (one annotation).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left column held; color #hdB red, type "BO" |
| 1.26 | — | — | pop #b2, #b3 stagger 0.2 on "दोनों" |
| 2.44 | — | — | pop #b1 on "Specimen"; highlight its label |
| 5.96 | — | — | pop #plus on "एक photo" |
| 8.86 | — | — | pulse #b1 on "किताब" |

## s108
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: The officer matches face to photo; an agent alone → photo vs photo-ID.
Layout: Left half: person-icons #adult (x 200–420, y 400–900) beside id-card #photo-card (x 480–860, y 420–680) with magnifying-glass #mg over its photo box; label "Responsible officer मिलाता है". Right half: white card (1000–1800, 240–900): pill "Authorised agent", #ag2 "अकेला application लाए →", #ag3 photo square ↔ id-card "photo-ID".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #adult and #photo-card on screen |
| 2.64 | — | — | slide #mg in from right on "चेहरा" |
| 3.70 | — | — | fade label on "मिलाता" |
| 4.90 | — | — | pop pill "Authorised agent" on "Authorised" |
| 6.64 | — | — | type #ag2 on "application" |
| 8.30 | — | — | pop #ag3 photo square on "photo" |

## s109
Continues: s108
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Unclear copy → clear copy or original; still unsure → call the depositor.
Layout: Same; left half dims grey. Right card bottom: #a "Copy साफ़ नहीं → साफ़ copy या original" (y 760), envelope band (100–1820, 900–1000) #b "फिर भी पक्का नहीं → depositor को खुद बुलाइए".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | held; pop id-card "photo-ID" with ↔ on "मिलाया" |
| 1.58 | — | — | color left half to grey; type #a on "Copy" |
| 4.78 | — | — | highlight "original" on "original" |
| 6.14 | — | — | slide #b from down on "फिर भी" |
| 9.44 | — | — | underline "खुद बुलाइए" on "खुद" |

## s110
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Self-attestation; who may attest for an illiterate customer (list of four).
Layout: Left: attest-receipt-card #arc (x 120–860, y 220–890, scale 0.86), header "Illiterate customer"; thumb-mark #thumb in its mark box. Right white card (920–1800, 200–990), red heading "कौन attest कर सकता है": #w1 "Gazetted Officer", #w2 "Sarpanch of the Gram Panchayat / ग्राम पंचायत का सरपंच", #w3 "Postal staff", #w4 "Gramin Dak Sevak / ग्रामीण डाक सेवक" (rows 3–4 grey until s111). Before 4.32: centre id-card copy #copy with Caveat signature.
Sub-shots: #self 0.00 · #ill 4.32
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #copy on screen, label "Document की copy" |
| 2.96 | — | — | write signature on #copy; label "self-attestation" fades |
| 4.32 | — | — | cut to #ill: #arc, heading, four grey rows |
| 5.60 | — | — | pop #thumb on "copies" |
| 6.60 | — | — | color #w1 to ink |
| 8.20 | — | — | color #w2 to ink |

## s111
Continues: s110
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Postal staff and GDS; the agent adds three details.
Sub-shots: #ill 0.00 · #agent 4.52
Layout: #agent: consent-form-sheet copy (x 160–620, y 240–860) with an attest stamp area; right white card (720–1800, 220–960), pill "Agent adds"; rows #g1 "dated signature / तारीख के साथ signature", #g2 "agency number", #g3 "agency-validity date / agency की validity date".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ill held; color #w3 to ink |
| 1.62 | — | — | color #w4 to ink |
| 2.96 | — | — | underline heading "attest" |
| 4.52 | — | — | cut to #agent; pill on screen |
| 5.92 | — | — | slide #g1; write signature on the copy |
| 7.94 | — | — | slide #g2 |
| 9.44 | — | — | slide #g3 |

## s112
Continues: s111
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Agent's attestation is in addition, not instead; then five verification tasks.
Sub-shots: #agent 0.00 · #ver 7.32
Layout: #agent + envelope band (100–1820, 900–1000) #rem "agent का attestation + customer का attestation (जगह नहीं)". #ver: white card (100–1820, 170–1000), red heading "Verification के पाँच काम"; five rows 145 tall from y 270, all grey: #v1 "नाम ↔ identity document", #v2 "पता ↔ स्वीकार हुआ address proof", #v3 "Risk category के documents + source of funds", #v4 "हर copy attested", #v5 "KYC Documents verified & attached + तारीख वाला signature (BPM, SPM या Supervisor)".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #agent held |
| 1.00 | — | — | slide #rem from down on "agent" |
| 4.66 | — | — | highlight "+" phrase on "अलावा" |
| 6.36 | — | — | underline "जगह नहीं" on "नहीं" |
| 7.32 | — | — | cut to #ver; heading and five grey rows |
| 8.34 | — | — | pulse heading on "पाँच" |

## s113
Continues: s112
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: First three verification tasks.
Layout: Same card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card held; color #v1 to ink on "नाम" |
| 0.92 | — | — | pop small id-card icon right of #v1 |
| 3.00 | — | — | color #v2 to ink on "पता" |
| 5.96 | — | — | color #v3 to ink on "Risk" |
| 9.06 | — | — | highlight "source of funds" on "source" |

## s114
Continues: s113
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Every copy attested; then the entry on the form.
Sub-shots: #ver 0.00 · #form 2.54
Layout: #form: consent-form-sheet scaled 1.5 (x 560–1190, y 200–1040 cropped at the field area, centred); pills right: "BPM", "SPM", "Supervisor" (x 1300–1760); entry #e in Caveat ink 52px on the form: "KYC Documents verified & attached".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ver held; color #v4 to ink |
| 1.42 | — | — | draw green tick beside #v4 on "attested" |
| 2.54 | — | — | cut to #form |
| 3.66 | — | — | pop "BPM"; "SPM" 4.48; "Supervisor" 5.38 |
| 7.20 | — | — | write #e (dur 2.4) on "KYC" |

## s115
Continues: s114
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Dated signature; "where do the documents go?"
Layout: Same form; #sig Caveat signature + "date" under #e; question #qq bottom (y 960, red 52px) "Documents कहाँ जाते हैं?".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form with entry held |
| 0.00 | — | — | write date under the entry on "तारीख" |
| 1.04 | — | — | write #sig on "signature" |
| 2.70 | — | — | type #qq on "Documents" |

## s116
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: BPM sends form, KYC form and documents to the Account Office; there they go into a guard file.
Layout: Left office-building-icon #bo (x 140–480, y 380–720) sign "BO · BPM"; right office-building-icon #ao (x 1440–1780) sign "Account Office". Between, three items travelling along y 560: consent-form-sheet "Account-opening form" #i1, consent-form-sheet "KYC form" #i2, id-card "documents" #i3 (scale 0.5). Under #ao: record-box-file #gf label "Guard file" (x 1500–1720, y 760–1000).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #bo and #ao on screen, dashed route line |
| 1.04 | — | — | slide #i1 from left on "account-opening" |
| 2.86 | — | — | slide #i2 on "KYC" |
| 4.38 | — | — | slide #i3 on "documents" |
| 5.24 | — | — | move #i1–#i3 by [700,0] stagger 0.15 on "Account Office"; pulse #ao |
| 9.28 | — | — | pop #gf on "account-opening form"; label types 11.32 |

## s117
Continues: s116
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Guard file in Supervisor/SPM custody; SO and HO send KYC forms daily to CBS-CPC.
Sub-shots: #route 0.00 · #cpc 5.90
Layout: #route + pill "custody: Supervisor / SPM" beside #gf. #cpc: left two office-building-icons "SO" and "HO" (x 140–600); right system-screen-icon "CBS-CPC" (x 1240–1760); arrow between with pill "रोज़".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #route held; pulse #gf on "guard" |
| 2.66 | — | — | pop custody pill on "Supervisor" |
| 5.90 | — | — | cut to #cpc: SO pops; HO at 6.68 |
| 7.42 | — | — | pop consent-form-sheet "KYC forms" on the arrow start |
| 8.58 | — | — | draw arrow; pop pill "रोज़" on "रोज़" |
| 9.38 | — | — | pop "CBS-CPC" label on screen |

## s118
Continues: s117
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: For signature and photo scanning; CPC = Central Processing Centre; question of a second account.
Layout: #cpc + chips under the monitor "signature" "photo" "scanning"; key line under CPC label: "CPC · Central Processing Centre"; envelope band (100–1820, 900–1000) #q "दूसरा खाता → फिर से सारे documents?".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #cpc held; pop "signature" chip |
| 0.96 | — | — | pop "photo" chip; "scanning" 1.56 |
| 2.64 | — | — | type "CPC · Central Processing Centre" on "CPC" |
| 6.59 | — | — | slide #q from down on "दूसरा" |

## s119
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: No: KYC already updated in CBS → no repeat; on paper he names the old CIF, account or certificate.
Layout: Top: red postmark "नहीं" stamped (x 960, y 240). Card left (100–940, 340–980): system-screen-icon with "KYC updated" text, below "photos + documents दोबारा नहीं" with slate strike on "दोबारा". Card right (980–1820, 340–980): heading "Paper process", chips #o1 "पुराना CIF", #o2 "खाता", #o3 "certificate registration".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both empty cards; stamp "नहीं" |
| 1.14 | — | — | pop monitor + "KYC updated" on "KYC" |
| 4.30 | — | — | type the line on "photos"; strike "दोबारा" on "नहीं" (6.00) |
| 6.78 | — | — | fade heading on "Paper" |
| 8.66 | — | — | pop #o1; #o2 9.42; #o3 10.00 |

## s120
Continues: s119
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: He signs a dated declaration; officer checks name and address from four sources.
Sub-shots: #paper 0.00 · #check 6.42
Layout: #paper adds consent-form-sheet "Declaration" over right card bottom. #check: centre magnifying-glass over a name/address card (720–1200, 300–620); four sources in a row y 700–980: posb-passbook "passbook", certificate card "certificate" (drawn), system-screen-icon "Finacle", registered-list-sheet "office record".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | held; pop declaration sheet on "declaration" (1.46) |
| 1.96 | — | — | write signature + date on it |
| 3.68 | — | — | type "KYC documents पहले दिए" on it |
| 6.42 | — | — | cut to #check: glass and card |
| 7.44 | — | — | pop passbook; certificate 8.24; Finacle 9.28; office record 10.50 |
| 11.14 | — | — | highlight "नाम" and "पता" on the card |

## s121
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Red-ink entry "KYCD already taken and verified"; then a closed old account?
Layout: consent-form-sheet scaled 1.5 centred (560–1190, 200–1040); entry #red in Caveat, red ink #9e1b1b 52px: "KYCD already taken and verified"; signature + date under it; right side chip (1300–1800, 760–900) #c "पुराना खाता बंद?" .
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form on screen |
| 0.28 | — | — | label "लाल स्याही" pops at right top on "लाल" |
| 2.72 | — | — | write #red (dur 2.4) on "KYCD" |
| 5.70 | — | — | write date and signature |
| 7.80 | — | — | pop #c on "पुराना" |

## s122
Continues: s121
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Even if closed or discharged, new documents only when KYC details changed; periodic review and fresh CDD still apply.
Layout: Form shifts left (move by [-340,0]); right white card (1000–1800, 220–980): #c and #c2 "certificate discharge?" chips; rule #r "नए documents → सिर्फ तब, जब KYC details बदलें" (soft yellow band); #n grey note "periodic review + नई CDD → अपनी जगह".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | held; move form and #c to the card |
| 0.46 | — | — | pop #c2 on "certificate" |
| 3.18 | — | — | type #r on "नए documents" |
| 5.98 | — | — | highlight "KYC details बदलें" on "details" |
| 8.04 | — | — | fade #n on "periodic" |

## s123
Continues: s122
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: …still stands; two small points: open in any post office.
Sub-shots: #rule 0.00 · #two 2.12
Layout: #two: heading "दो छोटी बातें" (red, y 220); point 1 card (100–1820, 300–620): person-icons #adult left, row of three office-building-icons, line "Depositor → किसी भी post office में खाता"; point 2 card slot (y 660–980) empty outline.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #rule held; underline "अपनी जगह" in #n |
| 2.12 | — | — | cut to #two: heading and two outlines |
| 4.04 | — | — | pop #adult on "Depositor" |
| 5.34 | — | — | type line on "इलाका" |
| 6.97 | — | — | pop office icons stagger 0.15 on "किसी भी" |

## s124
Continues: s123
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: With the required documents; Basic Savings Account needs proof of being a Government-scheme beneficiary.
Layout: Point 1 adds grey tail "ज़रूरी documents देकर". Point 2 card: left stamp "Basic Savings Account" / "बुनियादी बचत खाता" (x 140–760), right consent-form-sheet "proof" icon and line "Government scheme के लाभार्थी का proof → अनिवार्य".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | point 1 held; fade tail on "ज़रूरी" |
| 2.16 | — | — | color point 2 outline; type "Savings Account Scheme" kicker |
| 3.70 | — | — | pop stamp on "Basic" |
| 7.29 | — | — | type the line on "लाभार्थी" |
| 9.09 | — | — | underline "अनिवार्य" on "अनिवार्य" |
## s125
Continues: no
Section label: PART 6 · RISK
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 6 opens; risk category decides how deep the check is and how often the review comes — it is not an accusation.
Component: chapter-title — "PART 6 · भाग 6", English "Risk categories and continuing CDD", Hindi "Risk categories और लगातार जाँच", dots "Part 6 of 12 · भाग 6 / 12"; stamp icon a magnifying glass over a passbook, value "06".
Layout: shot #title (chapter title, full frame). Shot #idea: two white cards 760×520 at x 120 and x 1040, y 200: left `magnifying-glass` over `posb-passbook` (scale 0.6) + "जाँच कितनी गहरी"; right `due-date-calendar` (scale 1.1) + "review कितनी बार"; grey band y 820–960 "ये customer पर अपराध का आरोप नहीं".
Shots: [[0,'#title'],[2.35,'#idea']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title shown: stamp, kicker, titles (stamp icon draws 0.2–1.0) |
| 0.33 | — | — | underline the Hindi title on "category" |
| 2.35 | — | — | cut to #idea: left card frame + passbook already there; pop #lens on "customer" |
| 3.96 | — | — | fade "जाँच कितनी गहरी" on "गहरी"; pulse #lens |
| 5.09 | — | — | pop right card + calendar on "review"; fade "review कितनी बार" at 5.33 |
| 6.74 | — | — | slide up grey band "ये customer पर अपराध का आरोप नहीं" |
| 8.98 | — | — | underline "आरोप नहीं" on "नहीं" |

## s126
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The category comes from two numbers: the amount of this transaction, and the customer's combined balance.
Layout: left white card x 100–900, y 170–960, heading "रकम देखिए" (red, 56px) with three event chips stacked (each 700×150, ink icon left): "नया खाता" (`posb-passbook` mini), "certificate की ख़रीद" (small certificate icon drawn), "maturity का credit" (rupee arrow). Big "+" at x 960. Right white card x 1020–1820: heading "कुल balance" with `posb-passbook` + two certificate icons sitting on a shelf line, bracket beneath "सभी खाते + certificates".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both empty cards and headings' frames shown; question "Category कैसे बनती है?" types at top y 200 (52px) |
| 1.42 | — | — | slide chip 1 "नया खाता" on "नया" |
| 3.08 | — | — | slide chip 2 "certificate की ख़रीद" |
| 5.12 | — | — | slide chip 3 "maturity का credit" |
| 7.22 | — | — | fade heading "रकम देखिए"; highlight it on "रकम" |
| 8.44 | — | — | pop "+" |
| 10.06 | — | — | pop passbook and certificates on "सभी" (stagger 0.15) |
| 12.42 | — | — | draw bracket + fade heading "कुल balance" on "कुल" |

## s127
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The risk table, row by row (one beat per row): Low first.
Layout: white table card x 100–1820, y 170–960, red header row (y 170–270): "Category · श्रेणी" | "रकम" | "कुल balance (सभी खाते + certificates)". Three rows 190 tall: #low (y 280), #med (y 480), #high (y 680); column centres x 330 / 900 / 1460. Values 52px Inter, Hindi beneath. Footer grey (y 900): "₹1 lakh = ₹1,00,000 · ₹10 lakh = ₹10,00,000 · Source: SB Order 12/2023 with corrigendum of 29 May 2023".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, header row and empty row lines shown |
| 1.12 | — | — | fade footer source line on "screen" |
| 2.90 | — | — | type "Low risk" (+"कम जोखिम" beneath) in row #low |
| 4.78 | — | — | fade "₹50,000 तक" in amount cell |
| 7.50 | — | — | fade "₹50,000 से ऊपर नहीं" in balance cell |
| 9.24 | — | — | type "Medium risk" (+"मध्यम जोखिम") in #med |
| 11.16 | — | — | fade "₹50,000 से ऊपर" (left half of amount cell) |

## s128
Continues: s127
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Medium row completes; High row lands.
Layout: same table; #low text fades to grey as Medium is read.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table as s127 ended |
| 0.00 | — | — | fade "→ ₹10 lakh तक" completing Medium amount cell on "₹10"; color #low texts to #6f6a63 |
| 2.66 | — | — | fade "₹10 lakh से ऊपर नहीं" in Medium balance cell |
| 5.24 | — | — | type "High risk" (+"उच्च जोखिम") in #high; color #med texts to grey |
| 6.70 | — | — | fade "₹10 lakh से ऊपर" in High amount cell |
| 8.94 | — | — | highlight the High balance cell (empty, soft band #fde9a6) on "सभी" — its words come next scene |

## s129
Continues: s128
Section label: PART 6 · RISK
In: cut · Framing: wide → push to the High row
Idea: High needs the combined balance above ₹10 lakh too — said twice because this is where mistakes happen.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held, Low/Medium grey |
| 0.82 | — | — | fade "₹10 lakh से ऊपर" in High balance cell on "₹10" |
| 3.07 | {on:'#high', zoom:1.1} slow 1.2 s | — | camera eases toward High row |
| 4.75 | — | — | pop small amber tag "यहीं गलती" at the row's right edge on "एक" |
| 8.19 | — | — | underline "₹10 lakh से ऊपर" in balance cell (yellow) on "कुल" |
| 10.53 | — | — | pulse the balance cell on "ज़्यादा"; camera stays zoomed to the cut (next scene starts fresh at wide) |

## s130
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The exam trap: "combined balance not more than ₹10 lakh" is wrong; never classify an old customer by a small new deposit.
Component: myth-fact — myth line "कुल balance ₹10 lakh से ज़्यादा नहीं" (struck through in slate on "नहीं", slate cross); grey reason line "High risk की शर्त उल्टी पढ़ी". Fact card: "पुराने customer: सिर्फ नई छोटी जमा मत देखिए", "सारी जमा" on yellow band (lands next scene); no English reason lines; green postmark "सही".
Layout: myth card x 140–1780, y 180–500; fact card y 560–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card with slate "MYTH · भ्रम" pill shown, empty |
| 0.76 | — | — | type the myth line |
| 3.62 | — | — | strike words "ज़्यादा नहीं" (slate) |
| 4.86 | — | — | pop slate cross on "गलत" |
| 5.91 | — | — | slide up fact card with green "FACT · सही" pill on "पुराने" |
| 7.13 | — | — | fade line "पुराने customer की category:" |
| 8.45 | — | — | fade "सिर्फ नई छोटी जमा देखकर नहीं" |
| 8.83 | — | — | underline "नई छोटी जमा" (yellow) on "छोटी" |

## s131
Continues: s130
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Look at all deposits together; a maturity credit is judged on the balance after the credit.
Layout: myth card fades to grey (stays); fact card gets line 3; at 2.62 a right-side strip inside fact card: maturity → passbook diagram (certificate icon → arrow → `posb-passbook` scale 0.35) with "credit के बाद वाला balance".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards held |
| 0.44 | — | — | fade "सारी जमा साथ देखिए" and highlight "सारी जमा" on "सारी"; stamp green postmark "सही" at 1.76 |
| 2.86 | — | — | draw certificate icon + arrow on "maturity" |
| 4.24 | — | — | pop passbook on "savings" |
| 7.18 | — | — | fade "credit के बाद वाला balance" under the passbook on "credit" |
| 8.34 | — | — | highlight "बाद वाला balance" on "balance" |

## s132
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: High risk adds proof of source of funds — on top of ordinary KYC, not instead of it.
Layout: red stamp card x 120–820, y 200–900: "High risk" (white 72px) / "उच्च जोखिम" (pale yellow). Right: equation row y 420: "KYC" chip (white, ink) + "+" + yellow-bordered chip "Source of funds" / "पैसे का स्रोत" (proof). Under it y 700: "KYC के अलावा, उसकी जगह नहीं" (48px). Grey caption y 880: "कौन से papers? →".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | red High risk card shown |
| 0.98 | — | — | pop "Source of funds" chip (Hindi beneath at 1.6) |
| 2.78 | — | — | stamp postmark "अनिवार्य" on chip's corner |
| 4.40 | — | — | slide in "KYC" chip from left, then pop "+" at 4.86 |
| 5.68 | — | — | fade "KYC के अलावा," |
| 6.82 | — | — | fade ", उसकी जगह नहीं"; underline "नहीं" at 7.64 |
| 9.98 | — | — | fade grey caption "कौन से papers चलते हैं →" on "list" |

## s133
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Source-of-funds list (all 8 papers from the notes), in three kinds; this scene: kinds 1 and 2.
Layout: heading y 200 "Source of funds — मान्य papers" (red 56px). Three white columns y 280–860: #k1 x 100–620 "1 · Statement" with `invoice-sheet` icon, line "Bank या post office statement", Hindi "जिसमें पैसा आता दिखे"; #k2 x 660–1180 "2 · Income-tax return", "पिछले 3 financial years में से किसी का", Hindi "इस निवेश का साथ दे"; #k3 x 1220–1820 "3 · Property / विरासत" (5 items next scene). Bottom band y 890–980 (empty until s134).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and three empty column frames with numbers 1·2·3 |
| 0.94 | — | — | pulse numbers on "तीन" (stagger 0.15) |
| 2.00 | — | — | draw invoice icon + type "Bank या post office statement" in #k1 |
| 4.28 | — | — | fade Hindi "जिसमें पैसा आता दिखे" |
| 6.00 | — | — | fade "पिछले 3 financial years" in #k2 |
| 9.22 | — | — | type "Income-tax return" title in #k2 |

## s134
Continues: s133
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Kind 2 finishes; kind 3 lists property/inheritance papers; and any document that proves the source.
Layout: #k3 list (44px English, each with a small `indemnity-agreement-paper` tick icon): "Sale deed", "Gift deed", "Will", "Letter of administration", "Succession certificate". Bottom band: "+ कोई भी document जो आय या पैसे का स्रोत साबित करे".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | columns held |
| 0.86 | — | — | fade Hindi "इस निवेश का साथ दे" in #k2 |
| 3.34 | — | — | fade #k3 title "Property / विरासत के papers"; #k1, #k2 colour to grey text |
| 6.12 | — | — | pop "Sale deed" |
| 6.86 | — | — | pop "Gift deed" |
| 8.02 | — | — | pop "Will" ; fade "Letter of administration", "Succession certificate" together at 8.30 (in the list, not spoken) |
| 8.96 | — | — | slide up bottom band text |
| 12.06 | — | — | highlight "स्रोत साबित करे" on "स्रोत" |

## s135
Continues: s134
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The rule applies to every joint holder, and to the guardian in a minor's account; then a teaser: a fine point at ₹10 lakh.
Layout: the list holds (items fade grey, heading stays) and the bottom band's text swaps: at 2.12 it swaps to "Joint: हर holder पर" with `person-icons` #group at left; at 4.14 a second line "Minor: guardian पर" with #guardian at band's right half.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list + band held (list said +2 s) |
| 2.12 | — | — | swap band text → "Joint holding: हर holder पर" (+ #group icon pops) |
| 4.14 | — | — | fade "Minor: guardian पर" + #guardian icon in band's right half |
| 6.07 | — | — | stamp small yellow postmark "₹10 lakh ?" at top-right of the heading row on "₹10" |

## s136
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The 2025 eKYC account-opening form SB-eKYC-AOF asks separately for source of funds.
Layout: `consent-form-sheet` scale 1.35 centred at x 620, y 560 (header band reads "SB-eKYC-AOF" white 44px); red round postmark "2025" overlapping top-right corner. Right x 1080–1800: term "eKYC account-opening form" (Inter bold 56) / "eKYC खाता खोलने का form"; below a yellow-bordered chip "Source of funds — अलग से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form sheet shown (blank band) |
| 0.00 | — | — | stamp postmark "2025" at 0.2 |
| 1.78 | — | — | type "eKYC account-opening form" |
| 3.40 | — | — | fade Hindi line |
| 4.02 | — | — | fade "SB-eKYC-AOF" in the form's band; underline it at 5.0 |
| 7.36 | — | — | pop chip "Source of funds — अलग से" on "अलग" |
| 8.40 | — | — | highlight the field lines of the form (soft band) on "माँगता" |

## s137
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Two different conditions at ₹10 lakh: risk table says "above"; eKYC form says "₹10 lakh or more". Worked boundary.
Layout: two white cards y 180–620: left x 100–940 "Risk table · High" / "₹10 lakh से ऊपर" (big 64px); right x 980–1820 "eKYC form · source of funds" / "₹10 lakh या उससे ज़्यादा". Worked line card y 680–960 (envelope #f3ead6): line 1 "ठीक ₹10 lakh → रकम से high risk नहीं"; line 2 (next scene) "eKYC form: source of funds फिर भी चाहिए".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown full (carried meaning from table); right card frame + title |
| 3.20 | — | — | pop "₹10 lakh" on right card |
| 4.22 | — | — | fade "या उससे ज़्यादा"; underline "या उससे" (yellow) at 4.7 |
| 6.02 | — | — | slide up envelope worked card; type "ठीक ₹10 lakh" on "ठीक" |
| 7.96 | — | — | fade "→ रकम से high risk नहीं" |
| 10.66 | — | — | fade "eKYC form:" (line 2 start) |

## s138
Continues: s137
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The source-of-funds rule still applies: two separate conditions, both to be met. Then PEP is introduced.
Component: key-term (shot #pep) — "PEP" big, "Politically Exposed Person" / "राजनीतिक रूप से प्रभावशाली व्यक्ति"; drop exam pill and chain.
Shots: [[0,'#bound'],[6.30,'#pep']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #bound held from s137 |
| 0.00 | — | — | fade "source of funds फिर भी चाहिए" completing line 2; highlight it at 1.74 "लागू" |
| 2.94 | — | — | pop green ticks on both top cards ("दोनों माननी") at 4.56, stagger 0.3 |
| 6.30 | — | — | cut to #pep: red stamp card frame shown |
| 6.52 | — | — | pop "PEP" on "PEP" |
| 8.50 | — | — | type "Politically Exposed Person" |
| 9.86 | — | — | fade Hindi "राजनीतिक रूप से प्रभावशाली व्यक्ति" |

## s139
Continues: s138
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: PEP definition: a prominent public function entrusted by a foreign country, now or earlier; four kinds of examples.
Layout: #pep stamp card (left x 100–760) stays; white meaning card right x 800–1820, y 180–560: "जिसे किसी विदेशी देश ने" / "अभी या पहले" / "बड़ा public काम सौंपा हो". Examples card y 600–980 (2×2 grid, 4 items, English 44px): "Senior politicians" · "Senior Government, judicial or military officers" · "Senior executives of State-owned corporations" · "Important political-party officials".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card held; meaning card frame slides in at 0.2 |
| 1.70 | — | — | fade "जिसे किसी विदेशी देश ने"; highlight "विदेशी देश" at 2.08 |
| 3.52 | — | — | fade "अभी या पहले" |
| 4.88 | — | — | fade "बड़ा public काम सौंपा हो" |
| 7.34 | — | — | slide up examples card with heading "चार तरह के उदाहरण" |
| 8.92 | — | — | pop all four example items (stagger 0.2) |

## s140
Continues: s139
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The examples run from senior politicians to party officials; accounts of PEPs living outside India are high risk.
Layout: same; bottom slate-free band replaces nothing — a red pill appears over the stamp card's lower half: "India से बाहर रहने वाले PEPs → High risk".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | examples held |
| 0.26 | — | — | highlight "Senior politicians" |
| 1.26 | — | — | highlight "Important political-party officials" |
| 4.66 | — | — | fade meaning card text to grey; pop pill "India से बाहर रहने वाले PEPs" at stamp's foot |
| 8.28 | — | — | pulse pill on "खाते" (High risk text lands next scene) |

## s141
Continues: s140
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: PEP accounts are high risk, but the category doesn't change eligibility rules. Then: review intervals table.
Shots: [[0,'#pepfull'],[7.21,'#review']]
Layout #review: white table x 100–1820, y 170–980, red header "Review · कितने साल में"; rows #r-low, #r-med, #r-high (y 280/400/520, 110 tall): category left, big number right ("हर 7 साल"); row #r-4 (y 650) "पहले ही CDD:" + four triggers; row #r-5 (y 820) "पुराने खाते:" + three occasions.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #pepfull held |
| 0.00 | — | — | fade "→ High risk" into the pill; stamp "High risk" postmark at 0.62 |
| 1.86 | — | — | fade line under examples card "पर पात्रता के नियम नहीं बदलते" (40px) |
| 4.46 | — | — | underline "नियम नहीं बदलते" |
| 7.21 | — | — | cut to #review: table frame + header + empty rows |
| 8.89 | — | — | type "Low risk" in #r-low |
| 10.33 | — | — | pop "हर 7 साल" (7 big, 72px) |

## s142
Continues: s141
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Medium every 5 years, High every 2: the higher the risk, the sooner the review. But not always wait for the date.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #review table, Low row filled |
| 0.00 | — | — | type "Medium risk"; pop "हर 5 साल" at 0.92 |
| 2.00 | — | — | type "High risk"; pop "हर 2 साल" at 2.94 |
| 4.26 | — | — | pulse "7" |
| 4.96 | — | — | pulse "5" |
| 5.88 | — | — | pulse "2" |
| 6.48 | — | — | draw ink arrow down the numbers' right side with grey label "risk ऊँचा → review जल्दी" |
| 10.15 | — | — | fade row #r-4 heading "तारीख का इंतज़ार नहीं — पहले ही CDD" |

## s143
Continues: s142
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Earlier CDD on suspicion, doubtful identity data, a significant transaction, or a big change in operation.
Layout: row #r-4 four chips in a row (Hindi 36px): "शक", "पहचान पर संदेह", "बड़ा लेनदेन", "चलन में बड़ा बदलाव". Rows 1–3 grey.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; rows 1–3 color to grey |
| 0.00 | — | — | pop chip "शक" |
| 0.78 | — | — | pop chip "पहचान पर संदेह" |
| 3.42 | — | — | pop chip "बड़ा लेनदेन" |
| 5.28 | — | — | pop chip "चलन में बड़ा बदलाव" |
| 7.70 | — | — | highlight "पहले ही CDD" in the row heading |

## s144
Continues: s143
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: In old accounts, CDD also on three occasions: transfer, revival of a silent account, signature mismatch.
Layout: row #r-5 heading "पुराने खातों में CDD — 3 मौके", three chips with English terms + Hindi: "Transfer / खाते का transfer", "Silent account revival / silent खाते का revival", "Signature mismatch / हस्ताक्षर मेल नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held; row 4 stays (not greyed until 1.2) |
| 0.56 | — | — | fade row #r-5 heading; row 4 color grey at 1.2 |
| 4.06 | — | — | pop chip "Transfer" |
| 4.98 | — | — | pop chip "Silent account revival" |
| 7.32 | — | — | pop chip "Signature mismatch"; hold to the cut (table said + ~1.5 s) |

## s145
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: If CDD can't be completed: don't open the account, don't start the relationship, don't allow transactions — and consider an STR.
Layout: heading y 200 "CDD पूरी न हो सके, तो?" (red 60px). Three white cards x 120/700/1280 (520×420, y 300–720), each an ink icon with slate cross: `posb-passbook` "खाता मत खोलिए"; handshake icon "रिश्ता शुरू मत कीजिए"; rupee arrows icon "लेनदेन नहीं". Bottom envelope band y 790–960: "STR पर विचार कीजिए" with key-term chip "STR · Suspicious Transaction Report".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading shown; three empty card frames |
| 2.50 | — | — | draw passbook icon, fade label; pop slate cross at 3.36 "मत" |
| 4.44 | — | — | draw handshake icon + label; cross at 5.34 |
| 6.54 | — | — | draw rupee icon + label; cross at 7.22 |
| 8.30 | — | — | slide up band; pop "STR" chip on "STR" |
| 10.00 | — | — | fade "पर विचार कीजिए" |

## s146
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Under suspicion, if an old customer refuses fresh documents, the Postmaster refers the case to the Head of the Postal Division.
Layout: left: `consent-form-sheet` (scale 0.9) at x 380, y 560 with a slate cross badge "नए documents — मना" beneath. Centre: `office-building-icon` x 960 labelled "Postmaster". Right: `office-building-icon` scale 1.3 at x 1520 labelled "Head of the Postal Division" / "डाक मंडल प्रमुख". Ink arrow x 1100→1340 at y 560.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form sheet shown; heading y 200 "शक + पुराना customer" (52px) |
| 2.88 | — | — | fade "नए documents" under the form |
| 4.06 | — | — | pop slate cross + "मना" on "मना" |
| 5.30 | — | — | pop Postmaster building + label |
| 6.08 | — | — | draw arrow on "मामला" |
| 6.78 | — | — | pop Division building; type "Head of the Postal Division" |
| 8.54 | — | — | fade Hindi "डाक मंडल प्रमुख" |

## s147
Continues: s146
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The decision to close the account is taken at that same level, with proper notice and reasons.
Layout: under the Division building a white card x 1180–1840, y 720–980: "खाता बंद करने का फ़ैसला — उसी स्तर पर"; two chips left of it, x 120–1100, y 820–960: "ठीक notice", "कारण बताकर". Left form fades grey.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chain held |
| 0.58 | — | — | pop card "खाता बंद करने का फ़ैसला" under Division; form + Postmaster color grey |
| 2.30 | — | — | fade "उसी स्तर पर"; pulse Division building |
| 4.08 | — | — | pop chip "ठीक notice" |
| 5.96 | — | — | pop chip "कारण बताकर" |

## s148
Continues: no
Section label: RECAP
In: fade 0.5 · Framing: wide, static
Idea: Recap Part 5 (counter checks): first keyword, photographs.
Component: recap-card — flap "RECAP · दोहराव", red title "Part 5 · Counter checks", seal "4"; rows: "Photographs / फोटो" pill "2 · BO 3"; "Joint holders / संयुक्त धारक" pill "हर holder की KYC"; "Agent attestation / एजेंट का सत्यापन" pill "customer के अलावा"; "KYC details current / KYC अद्यतन" pill "दोबारा documents नहीं". Card x 260–1660, y 160–990.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card with flap, title and seal shown; four empty row lines |
| 1.48 | — | — | underline the title on "ऊपर" |
| 5.36 | — | — | type row 1 "Photographs" + Hindi |
| 6.54 | — | — | pop pill with "2 photos" |
| 7.68 | — | — | fade "· BO 3" into the pill |
| 9.08 | — | — | draw green tick row 1 on "3" |

## s149
Continues: s148
Section label: RECAP
In: cut · Framing: wide, static
Idea: Joint holders each give KYC; the agent attests in addition to the customer.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card held; type row 2 "Joint holders" + Hindi |
| 1.34 | — | — | pop pill "हर holder की KYC"; tick row 2 at 1.8 |
| 2.28 | — | — | type row 3 "Agent attestation" + Hindi |
| 4.72 | — | — | pop pill "customer के अलावा"; tick row 3 at 5.64 |
| 6.34 | — | — | type row 4 "KYC details current" + Hindi |

## s150
Continues: s149
Section label: RECAP
In: cut · Framing: wide, static
Idea: Last Part 5 keyword ticks; then a second envelope for Part 6: high risk and its proof, review intervals.
Shots: [[0,'#rc5'],[3.04,'#rc6']]
Component: recap-card (#rc6) — title "Part 6 · Risk", seal "4"; rows: "High risk / उच्च जोखिम" pill "कुल balance > ₹10 lakh"; "Source of funds / पैसे का स्रोत" pill "proof अनिवार्य"; "Review / समीक्षा" pill "7 · 5 · 2 साल"; "Suspicion / शक" pill "पहले ही CDD".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #rc5 held |
| 1.36 | — | — | pop pill "दोबारा documents नहीं"; tick row 4 at 2.30 |
| 3.04 | — | — | cut to #rc6: envelope, title, seal, empty rows |
| 3.30 | — | — | type row 1 "High risk" + Hindi |
| 4.74 | — | — | pop pill "कुल balance > ₹10 lakh"; tick at 6.02 |
| 7.38 | — | — | type row 2 "Source of funds"; pop pill "proof अनिवार्य" at 8.14; tick at 8.44 |
| 9.02 | — | — | type row 3 "Review" + Hindi; pill "7" fades at 9.88 |

## s151
Continues: s150
Section label: RECAP
In: cut · Framing: wide, static
Idea: Review 7, 5 and 2 years; on suspicion, earlier.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #rc6 held; pill completes "7 · 5" on "5" |
| 0.74 | — | — | pill completes "· 2 साल"; tick row 3 at 1.04 |
| 1.44 | — | — | type row 4 "Suspicion" + Hindi "शक" |
| 2.74 | — | — | pop pill "पहले ही CDD"; tick row 4 at 3.16 |
## s152
Continues: no
Section label: PART 7 · AML REPORTS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 7 opens; AML is named, then what money laundering means.
Component: chapter-title — "PART 7 · भाग 7", title "AML: CTR and STR", Hindi "AML: CTR और STR", dots "Part 7 of 12 · भाग 7 / 12"; stamp icon = rupee-note-stack drawn small in the window, value "07". Shot #title.
Component: key-term — shot #term: stamp "AML · Anti-Money Laundering" / "धन-शोधन निवारण"; meaning card (Hindi only): "Money laundering = अपराध से आए पैसे का असली स्रोत छिपाना"; no chain panel, no exam pill.
Layout: #title full frame; #term stamp x120–820 y200–700, meaning card x880–1800 y200–700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[3.60,'#term']]; title, stamp and dots on screen; draw stamp icon |
| 1.82 | — | — | underline Hindi title on "Anti-Money" |
| 3.60 | — | — | #term: stamp and term on screen; meaning card fade |
| 4.96 | — | — | words "अपराध से आए पैसे का" on "अपराध" |
| 7.12 | — | — | highlight "असली स्रोत छिपाना" on "असली" |

## s153
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: CFT beside AML; KYC + monitoring guard POSB from both.
Layout: two stamp cards top row: #aml (x120–900 y180–520: "AML" / "धन-शोधन निवारण"), #cft (x1020–1800: "CFT · Combating the Financing of Terrorism" / "आतंकवाद की funding रोकना"). Envelope panel #guard below x120–1800 y580–980: magnifying-glass over posb-passbook at left (x200–620), Hindi line right "KYC + लेनदेन की निगरानी" and "→ POSB इन दोनों से सुरक्षित".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #aml on screen (carries the term from s152); #cft card pop |
| 0.00 | — | — | type "CFT" |
| 1.02 | — | — | type full name "Combating the Financing of Terrorism" (cps 26) |
| 3.00 | — | — | fade Hindi "आतंकवाद की funding रोकना" |
| 4.16 | — | — | slide up #guard; draw passbook, then magnifying-glass |
| 4.96 | — | — | words "KYC + लेनदेन की निगरानी" |
| 6.56 | — | — | fade "→ POSB इन दोनों से सुरक्षित"; underline "सुरक्षित" at 8.78 |

## s154
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: POSB KYC policy has four parts, each on its word.
Component: mind-map — centre stamp "KYC policy" / "KYC नीति"; four corner cards, no grey example lines: Customer acceptance / ग्राहक स्वीकृति · Risk management / जोखिम प्रबंधन · Customer identification / ग्राहक की पहचान · Transaction monitoring, record keeping and reporting / लेनदेन निगरानी, record और reporting (this card wider, 2 English lines).
Layout: centre disc (960, 590) r170; cards 700×300 at corners x100–800 / x1120–1820, y170–470 / y700–1000.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | centre stamp on screen, "KYC policy" lettering in |
| 3.10 | — | — | pulse centre on "चार"; draw the four pale link lines |
| 4.40 | — | — | pop card 1 (top-left) |
| 6.00 | — | — | pop card 2 (top-right) |
| 7.48 | — | — | pop card 3 (bottom-left) |
| 9.92 | — | — | pop card 4 (bottom-right); its lines words in |
| 12.58 | — | — | highlight "reporting" on card 4 (leads into the reports); hold all four to the cut |

## s155
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: First report, CTR; the first of its two kinds of cash transaction, on the document card.
Layout: left stamp #ctr x100–640 y180–560: "CTR" huge, "Cash Transactions Report", Hindi "नकद लेनदेन रिपोर्ट". Right white doc card #doc x700–1840 y180–780 (#ead9a8 border), heading "CTR: दो तरह के cash लेनदेन" (red), row ① and row ② slots, source beneath y800: "SB Order 12/2023, Master Circular No. 2" (grey). Left space below stamp y600–990 kept for s157.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ctr stamp frame on screen; "CTR" lettering at 1.44 |
| 2.88 | — | — | type "Cash Transactions Report"; fade Hindi at 4.12 |
| 4.94 | — | — | slide #doc from right with heading and source |
| 5.56 | — | — | pop badges ① ② (empty rows) |
| 7.94 | — | — | row ①: reveal Georgia "A cash transaction of more than Rs. 10 lakh" |
| 12.22 | — | — | highlight words "more than" on "ज़्यादा" |

## s156
Continues: s155
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The second kind: connected transactions, each below ₹10 lakh, within one calendar month.
Layout: as s155; row ① dims to grey; row ② Georgia, 3 lines: "A series of cash transactions individually below Rs. 10 lakh / that are integrally connected, occur within / 1 calendar month, and together exceed Rs. 10 lakh".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s155 layout; color row ① to #6f6a63 |
| 0.98 | — | — | row ② line 1 reveal |
| 1.58 | — | — | line 2 reveal; highlight "integrally connected" on "जुड़े" |
| 4.88 | — | — | pulse "below Rs. 10 lakh" (on "₹10") |
| 7.16 | — | — | line 3 reveal |
| 7.92 | — | — | highlight "1 calendar month" on "calendar" |

## s157
Continues: s156
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: …and together above ₹10 lakh; this closes the split-the-money escape.
Layout: as s156. Hindi gist strip inside #doc foot y690–770: "सार (gist): एक लेनदेन ₹10 lakh से ज़्यादा, या जुड़े लेनदेन एक महीने में कुल ₹10 lakh से ज़्यादा" (2 lines, 34px; card grows to y800, source moves to y820). Envelope panel #split under the stamp x100–640 y600–990: three small rupee-note-stack, Hindi "रकम तोड़कर बचना?" then "बंद".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s156 layout |
| 0.62 | — | — | underline "together exceed Rs. 10 lakh" on "मिलाकर" (the screen's one mark) |
| 2.86 | — | — | fade gist strip |
| 4.28 | — | — | pop #split panel; pop the three small stacks, stagger 0.15 |
| 5.54 | — | — | words "रकम तोड़कर बचना?" |
| 7.16 | — | — | stamp red postmark "बंद" across the panel on "बंद" |

## s158
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The worked example begins: connected cash deposits in one calendar month.
Layout: white example card #ex x120–1800 y180–960, heading "उदाहरण" (red). due-date-calendar at left (x180–480, y260–590, scale 1) with a pill below it "एक ही calendar month". Right: one equation row at y560 with three empty dashed slots (x620–1700) for the amounts, plus "=" and a result slot; bracket #link drawn under the three slots, labelled "जुड़े हुए cash लेनदेन".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ex card with heading "उदाहरण" on screen |
| 1.10 | — | — | pop due-date-calendar; draw #ring-1 at 1.62 |
| 1.96 | — | — | fade pill "एक ही calendar month" |
| 2.84 | — | — | fade the dashed slots; draw #link bracket |
| 3.84 | — | — | words "जुड़े हुए cash लेनदेन" |

## s159
Continues: s158
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: ₹4 lakh + ₹3 lakh + ₹4 lakh = ₹11 lakh, same calendar month → CTR (exact line from screen-notes).
Layout: as s158. A small rupee-note-stack sits above each amount. Line at y560: "₹4 lakh + ₹3 lakh + ₹4 lakh = ₹11 lakh" (Inter bold 64); below y700: "same calendar month → CTR". Red round postmark "CTR" at right (1600, 780).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop "₹4 lakh" into slot 1 with its stack |
| 1.46 | — | — | pop "+ ₹3 lakh" into slot 2 with its stack |
| 3.06 | — | — | pop "+ ₹4 lakh" into slot 3 with its stack |
| 4.76 | — | — | pop "= ₹11 lakh"; highlight it at 5.30 |
| 5.60 | — | — | type "same calendar month → CTR" |
| 6.84 | — | — | stamp the "CTR" postmark on "CTR"; hold to the cut |

## s160
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: Who makes the CTR (CEPT's CBS-Reports Team, one central report) and what goes in it.
Layout: left envelope panel #who x100–780 y180–860: heading "CTR कौन बनाता है?", system-screen-icon (scale 1.2, centre 440,500) with "CEPT" on its screen, captions "CBS-Reports Team" and "पूरे India की central report". Right white card #what x840–1820 y180–860, heading "CTR में क्या?", five row slots: लेनदेन का प्रकार और रकम · customer का नाम और पता · तारीख और जगह · PAN (अगर हो) · बाकी ज़रूरी विवरण. Bottom strip y890–990 left free for s161.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #who panel with heading on screen |
| 2.30 | — | — | pop the monitor; type "CEPT" on its screen |
| 3.82 | — | — | words "CBS-Reports Team" |
| 5.04 | — | — | fade "पूरे India की central report" |
| 8.02 | — | — | slide in #what card with heading and empty row lines |
| 8.94 | — | — | row 1 words in |
| 10.56 | — | — | row 2 words in |

## s161
Continues: s160
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The rest of the CTR contents; it goes monthly to the DDG (PCO/PMLA) at the Directorate.
Layout: as s160. Strip #route y890–990, x100–1820: pill "हर महीने" → arrow → office-building-icon (small) "Directorate" → "DDG (PCO/PMLA)".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 "तारीख और जगह" words in |
| 1.40 | — | — | row 4 "PAN (अगर हो)" words in |
| 3.00 | — | — | row 5 "बाकी ज़रूरी विवरण" words in (all five now shown) |
| 4.56 | — | — | fade #route strip base; pop "हर महीने" at 5.46 |
| 5.88 | — | — | draw arrow; pop building icon and "Directorate" |
| 9.56 | — | — | type "DDG (PCO/PMLA)" on "DDG" |

## s162
Continues: s161
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: Due by the 6th working day of the next month; then the second report, STR.
Layout: shot #ctr = s161 layout plus a due-date-calendar (scale 0.55) at the strip's right end (x1640). Shot #str (fresh): stamp #str-term x120–900 y200–720: "STR" huge, "Suspicious Transaction Report", Hindi "संदिग्ध लेनदेन रिपोर्ट"; right white card x960–1800 y200–960 holds the s163 content.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#ctr'],[2.85,'#str']]; pop the small calendar |
| 1.00 | — | — | type "अगले महीने का 6th working day तक" under the strip; draw #ring-1 at 1.30 |
| 2.85 | — | — | #str: stamp frame and empty right card on screen |
| 4.19 | — | — | "STR" lettering pop |
| 6.05 | — | — | type "Suspicious Transaction Report" |
| 8.11 | — | — | fade Hindi "संदिग्ध लेनदेन रिपोर्ट" |

## s163
Continues: s162
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: STR covers a suspicious transaction whether it was done or only tried, in any mode.
Layout: s162 #str layout. Right card x960–1800: top row of two chips "पूरा हुआ" · "या सिर्फ कोशिश" (y260); 2×2 icon tiles below (y420–940): rupee-note-stack "Cash", cheque-leaf "cheque", a drawn plain slip "कोई और instrument", system-screen-icon with an arrow "electronic transfer".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carries s162 |
| 1.41 | — | — | pop chip "पूरा हुआ" |
| 3.17 | — | — | pop chip "या सिर्फ कोशिश"; highlight "कोशिश" |
| 4.34 | — | — | pop tile Cash |
| 4.98 | — | — | pop tile cheque |
| 6.00 | — | — | pop tile instrument |
| 7.26 | — | — | pop tile electronic transfer |

## s164
Continues: s163
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: STR has no minimum amount; next question: when is it suspicious?
Layout: as s163, plus band #nomin below the STR stamp (x120–900 y760–860) "minimum रकम: नहीं"; question line #q below it (y900–980) "लेनदेन संदिग्ध कब है?" in red.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carries s163 |
| 1.00 | — | — | pop #nomin; underline "नहीं" on "नहीं" at 1.82 |
| 2.68 | — | — | type #q "लेनदेन संदिग्ध कब है?" |
| 3.96 | — | — | pulse #q on "कब"; hold |

## s165
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The exact STR definition; the first grounds (good faith, reasonable grounds, crime or terror money).
Layout: white doc card #def x120–1800 y180–760, red Hindi heading "संदिग्ध कब?"; Georgia 44px, 5 lines: "A transaction is suspicious where a person acting in good faith / has reasonable grounds to suspect criminal proceeds or terrorist / financing, or where the transaction has unusual or unjustified / complexity or no apparent economic rationale or genuine purpose". Source beneath y775 "SB Order 12/2023, Master Circular No. 2". Gist panel slot y820–980 (s166).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #def card, heading and full Georgia text on screen (fade 0.4) |
| 0.44 | — | — | highlight "good faith" on "ईमानदारी" |
| 2.66 | — | — | highlight "reasonable grounds" on "ठोस" |
| 4.92 | — | — | color "criminal proceeds" to #8a5d00 on "अपराध" |
| 6.98 | — | — | color "terrorist financing" to #8a5d00 on "terrorism" |

## s166
Continues: s165
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The other grounds (needless complexity, no economic purpose); then items always reported: forged notes, fake securities/documents.
Layout: shot #def = s165 + envelope gist panel y820–980: "सार (gist): ईमानदारी से देखने पर ठोस शक; अपराध या terrorism का पैसा; बेवजह उलझा, या कोई आर्थिक मकसद नहीं". Shot #list: white card x120–1800 y180–980, heading "ये लेनदेन हमेशा record और report", five numbered row slots (rows 3–5 come in s167).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#def'],[7.44,'#list']] |
| 1.22 | — | — | color "unusual or unjustified complexity" to #8a5d00 on "बेवजह" |
| 3.74 | — | — | color "no apparent economic rationale or genuine purpose" to #8a5d00 on "आर्थिक" |
| 4.40 | — | — | fade gist panel |
| 7.44 | — | — | #list heading on screen; row 1 "Forged या counterfeit notes (नकली नोट)" words in |
| 9.88 | — | — | row 2 "नकली securities या documents" words in |

## s167
Continues: s166
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: …and attempts at them; suspicious deposits, withdrawals, transfers, solvency/indemnity certificate cases too.
Layout: #list as s166; small rupee-note-stack icon at row 1, indemnity-agreement-paper icon (scale 0.25) at row 5.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #list with rows 1–2 |
| 0.92 | — | — | pulse heading word "report" |
| 2.16 | — | — | row 3 "इनकी कोशिश भी" words in |
| 3.42 | — | — | row 4 "संदिग्ध जमा · निकासी · account transfer" words in (gap 0.3, on each word) |
| 7.62 | — | — | row 5 "solvency या indemnity certificate वाले लेनदेन" words in; pop icon |
| 10.56 | — | — | rows 1–4 color to #6f6a63; hold |

## s168
Continues: s167
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: Any amount; then the STR chain climbs, every step the same day, starting with the post office in-charge.
Layout: shot #list = s167 plus band "रकम कोई भी हो" at its foot. Shot #chain: heading y180 "STR की chain · हर कदम उसी दिन" (red); str-office-ladder at translate(140 330) scale 1 (y330–850); box bands get white labels: 1 "Post office" / "डाकघर", 2 "Division" / "मंडल", 3 "Circle" / "परिमंडल", 4 "Directorate" / "निदेशालय", 5 "FIU-IND". Caption strip y880–990 for each step's line.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#list'],[1.85,'#chain']]; pop band "रकम कोई भी हो" |
| 1.85 | — | — | #chain: ladder boxes on screen, all five in grey outline, labels faded grey |
| 3.15 | — | — | draw heading "STR की chain" |
| 5.43 | — | — | words "· हर कदम उसी दिन"; highlight "उसी दिन" |
| 6.29 | — | — | color #box-1 fill to #fde9a6, label to ink; caption "in-charge" at 8.23 |

## s169
Continues: s168
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The in-charge sends it by name, same day, to the Head of the Division; the Division sends a post-office-wise list on the day it gets it.
Layout: as s168.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | caption: "in-charge report बनाता है" |
| 1.38 | — | — | draw #arrow-1; stamp #mark-1 "उसी दिन" on "दिन" (1.76) |
| 2.46 | — | — | caption swap to "नाम से → Head of the Division" |
| 3.78 | — | — | color #box-2 to #fde9a6; #box-1 back to white |
| 6.38 | — | — | pop small registered-list-sheet (scale 0.3) on box 2; caption swap "post office-wise list" |
| 7.72 | — | — | draw #arrow-2; stamp #mark-2 "उसी दिन" on "दिन" (8.50) |

## s170
Continues: s169
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: By name to the Head of the Circle; the Circle combines everything and sends it, same day, to the DDG (PCO/PMLA) at the Directorate.
Layout: as s169.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | caption swap "नाम से → Head of the Circle" |
| 1.14 | — | — | color #box-3 to #fde9a6; #box-2 back to white |
| 2.62 | — | — | caption swap "Circle: सबको जोड़कर" |
| 4.04 | — | — | draw #arrow-3; stamp #mark-3 "उसी दिन" on "दिन" (4.72) |
| 5.80 | — | — | color #box-4 to #fde9a6; #box-3 back to white |
| 6.80 | — | — | type "PCO / PMLA" in box 4 |
| 9.10 | — | — | caption swap "DDG (PCO/PMLA), Directorate" on "DDG" |

## s171
Continues: s170
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide → slow push-in on box 5
Idea: The Directorate passes it to FIU-IND, the Financial Intelligence Unit–India.
Layout: as s170. Caption strip shows "FIU-IND · Financial Intelligence Unit–India" / "वित्तीय आसूचना इकाई–भारत".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carries s170 |
| 1.46 | — | — | draw #arrow-4; stamp #mark-4 "उसी दिन" |
| 3.40 | — | — | color #box-5 to #f2b705 (the end of the chain); #box-4 back to white |
| 5.70 | {on:'#box-5', zoom:1.08} | — | slow push-in; caption swap to "FIU-IND" |
| 6.76 | — | — | type "Financial Intelligence Unit–India"; fade Hindi at 8.30 |
| 10.18 | — | — | ends zoomed; s172 starts fresh at wide (cut resets) |

## s172
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The office's STR must give full details and the reasons in detail; "it felt odd" is not a usable report.
Layout: consent-form-sheet as the report, left (scale 1.4, x160–750, y190–970), red header band "STR report". Right white card x820–1800 y190–970, heading "report में क्या?": row ✓ "लेनदेन का पूरा विवरण", row ✓ "शक का कारण, विस्तार से", grey note box "“लेनदेन अजीब लगा”" (Noto Sans Devanagari 48) then Hindi "काम की report नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form and right card heading on screen |
| 1.62 | — | — | row 1 words in; draw green tick at 2.98 |
| 4.18 | — | — | row 2 words in; draw green tick at 6.22 |
| 7.18 | — | — | fade note box "“लेनदेन अजीब लगा”" |
| 9.26 | — | — | strike note (slate) + slate cross |
| 10.30 | — | — | fade "काम की report नहीं" |

## s173
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The customer is asked for details, abandons the transaction: that attempt is reported too.
Layout: three steps left→right on one envelope panel x100–1820 y240–860: ① consent-form-sheet (scale 0.8) "details / documents माँगे"; arrow; ② dashed grey outline of a rupee-note-stack (unfinished) "लेनदेन छोड़कर चला गया"; arrow; ③ red round postmark "STR" with the caption "अधूरी कोशिश भी report". Heading y170 "अधूरी कोशिश?" (red).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and empty panel on screen |
| 0.50 | — | — | pop ① form; words caption at 1.18 |
| 2.90 | — | — | draw arrow 1 |
| 4.10 | — | — | draw ② dashed stack; words caption |
| 5.92 | — | — | draw arrow 2 |
| 6.48 | — | — | stamp ③ postmark; words "अधूरी कोशिश भी report" (highlight "भी" at 7.72) |

## s174
Continues: s173
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: Any amount; the STR is fully confidential: No tipping off, the customer is not told.
Layout: shot #try = s173 plus band "रकम कोई भी हो" below the panel. Shot #lock: padlock-icon big left (scale 1.6, x180–620 y260–860); right: line "STR भेजी गई: पूरी तरह गोपनीय" (y260); key-term stamp x720–1800 y380–700 "No tipping off" / "ग्राहक को सूचना नहीं"; line y760 "customer को नहीं बताया जाता कि उसकी STR गई है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#try'],[1.77,'#lock']]; pop band |
| 1.77 | — | — | #lock: padlock on screen; words "STR भेजी गई" |
| 4.81 | — | — | words "पूरी तरह गोपनीय"; highlight "गोपनीय" |
| 6.19 | — | — | stamp key-term stamp "No tipping off" |
| 7.09 | — | — | fade Hindi "ग्राहक को सूचना नहीं" |
| 8.41 | — | — | words "customer को नहीं बताया जाता" |

## s175
Continues: s174
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: …that an STR went. Circle Nodal Officers close CTR/STR alerts in SAS-AML 7.1 daily, in real time.
Layout: shot #lock = s174. Shot #sas: heading y180 "Circle Nodal Officers" / "परिमंडल नोडल अधिकारी"; system-screen-icon big (scale 2.2, centre 760,620) screen title "SAS-AML 7.1", two alert rows on screen "CTR alert", "STR alert"; right column x1260–1800: pill "रोज़", pill "real time में बंद".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#lock'],[2.22,'#sas']]; words "कि उसकी STR गई है" end the line |
| 1.02 | — | — | pulse padlock |
| 2.22 | — | — | #sas: heading words in; monitor on screen |
| 4.50 | — | — | type "SAS-AML 7.1" on screen |
| 7.74 | — | — | slide in "CTR alert" row |
| 9.00 | — | — | slide in "STR alert" row |
| 10.22 | — | — | pop "रोज़"; pop "real time में बंद" at 11.10 |
| 11.98 | — | — | draw green ticks on both alerts (closed) |

## s176
Continues: no
Section label: PART 7 · AML REPORTS
In: fade 0.4 · Framing: wide, static
Idea: Forged notes are detected and impounded under RBI / Ministry of Finance instructions, says Regulation 86 of the Post Office Regulations 2024.
Component: rule-card — label "REGULATION · विनियम", number "86", act "Post Office Regulations 2024" / "डाकघर विनियम 2024". Right card: heading "नकली नोट: पहचान और ज़ब्ती"; no Georgia quote (exact text not given), instead Hindi line "RBI या Ministry of Finance के निर्देशों से"; drop the postmark; two chips "Reserve Bank of India", "Ministry of Finance".
Layout: badge x100–620 y180–760; card x680–1820 y180–760 with a rupee-note-stack icon carrying a slate cross; y790–990 free for s177.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card with heading and icon on screen |
| 1.06 | — | — | highlight "पहचान" |
| 2.02 | — | — | highlight "ज़ब्ती" |
| 2.90 | — | — | pop chip "Reserve Bank of India" |
| 4.90 | — | — | pop chip "Ministry of Finance"; fade Hindi line at 6.34 |
| 8.16 | — | — | slide badge from left with act name |
| 11.66 | — | — | stamp "86" |

## s177
Continues: s176
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The AML record and report of that transaction or attempt is done separately; this is the exam's confusion point.
Layout: as s176, plus envelope bar #sep x100–1820 y800–990: "उस लेनदेन या कोशिश का AML record और report: अलग से"; amber-bordered pill at its right "परीक्षा का जाल".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carries s176 |
| 2.06 | — | — | slide up #sep; words line |
| 4.22 | — | — | highlight "अलग से" |
| 6.41 | — | — | pop pill "परीक्षा का जाल"; hold |

## s178
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The CTR's ₹10 lakh limit does not exempt anything from STR; an STR is made at any amount.
Component: exam-trap — banner "₹10 lakh से कम = STR से छूट?" (Hindi only, the slate strike on "छूट" lands later); left card "CTR", stamp "₹10L", line "₹10 lakh से ज़्यादा cash"; right card (yellow border, the key one) "STR", stamp "कोई भी", line "किसी भी रकम पर"; remember bar "STR: किसी भी रकम पर".
Layout: banner x100–1820 y170–330; cards x100–940 / x980–1820 y370–780; bar y810–980.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner and left CTR card on screen |
| 0.82 | — | — | stamp "₹10L" on the CTR card |
| 2.88 | — | — | slide in right STR card |
| 4.24 | — | — | strike "छूट" in banner (slate) on "छूट" |
| 5.80 | — | — | stamp "कोई भी"; words "किसी भी रकम पर" |
| 7.32 | — | — | slide up remember bar; highlight "किसी भी रकम" at 7.66 |
## s179
Continues: no
Section label: PART 8 · eKYC
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 8 opens; then what eKYC means, as a short flow.
Component: chapter-title — "PART 8 · भाग 8", "Part 8 of 12", title "Aadhaar eKYC" / "Departmental post offices में Aadhaar eKYC"; stamp icon = phone with fingerprint, value "08".
Layout: shot #title (chapter title, full frame). Shot #def: left red stamp card #term (x 100–620, y 220–620) "eKYC" 110px white + "इलेक्ट्रॉनिक KYC" 44px pale yellow; right flow y 380: phone-fingerprint #ph (x 760, scale 0.8) → arrow #a1 → round red postmark disc #uidai "UIDAI" (x 1260) → arrow #a2 → white doc card #info (x 1480–1820) "verified जानकारी"; strip below (y 760–900) "Aadhaar authentication से, electronic तरीके से" 44px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[1.44,'#def']]; title shown; draw stamp icon |
| 0.00 | — | — | #term on screen in #def from its first frame |
| 1.44 | — | — | pop #ph on "Aadhaar"; type strip line |
| 3.70 | — | — | draw #a1, stamp #uidai on "UIDAI" |
| 5.70 | — | — | draw #a2, slide #info from right on "verified" |
| 7.12 | — | — | highlight "electronic" in strip |

## s180
Continues: no
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: eKYC still needs the customer's consent, explained by the Counter PA in the local language.
Layout: left phone-fingerprint #ph (x 380, y 560, scale 1.1). Right white card #rules (x 760–1820, y 200–940), heading "सहमति · Consent" red 56px; rows (Hindi 44px, ink dot): #r1 "customer की सहमति ज़रूरी", #r2 "Counter PA, customer की local भाषा में समझाता है", #r3 "तय process से सहमति लेता है", #r4 (added s181) reserved at y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ph and #rules card with heading shown |
| 1.44 | — | — | words #r1 on "सहमति" |
| 2.76 | — | — | words #r2 on "Counter PA"; highlight "local भाषा" at 5.56 |
| 8.10 | — | — | words #r3 on "तय process" |
| 10.08 | — | — | pulse #fingerprint on "Biometric" |

## s181
Continues: s180
Section label: PART 8 · eKYC
In: cut · Framing: wide → card swap
Idea: Biometric needs the customer in person; then two forms to remember, first SB-eKYC-1.
Layout: same as s180, then shot #forms: two consent-form-sheet pieces side by side (#f1 at x 560, #f2 at x 1360, y 600, scale 1.1); header band of each holds white 48px label; under each a white label card: #f1 "SB-eKYC-1" bold 64px + "सहमति का form" 44px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s180 card as it ended |
| 0.52 | — | — | words #r4 "Biometric के लिए customer का खुद मौजूद होना ज़रूरी" on "का"; underline "खुद मौजूद" at 1.28 |
| 3.43 | — | — | shots [[0,'#rulesShot'],[3.43,'#forms']]; #f1, #f2 outlines on screen (blank) on "दो forms" |
| 5.57 | — | — | type "SB-eKYC-1" on #f1 band; fade "सहमति का form" at 7.07 |

## s182
Continues: s181
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: SB-eKYC-AOF is the account-opening form; forms and specimen signature are still needed.
Layout: s181 #forms. #f2 label "SB-eKYC-AOF" + "खाता खोलने का form". Strip #note (x 160–1760, y 900–1000, envelope #f3ead6): "Authentication electronic, फिर भी forms + specimen signature ज़रूरी" 44px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | type "SB-eKYC-AOF" on #f2 band |
| 2.54 | — | — | fade "खाता खोलने का form" |
| 4.60 | — | — | slide #note up on "Authentication" |
| 7.88 | — | — | highlight "specimen signature" on its word; draw a small ink signature squiggle in both signature boxes |

## s183
Continues: s182
Section label: PART 8 · eKYC
In: cut · Framing: wide
Idea: Why the forms: the customer may later choose paper transactions. Then the six steps of creating a CIF, in three groups.
Layout: first the s182 forms with #why line added. Shot #cif: heading "CIF · Customer Information File" 56px + "ग्राहक सूचना फाइल" 36px (y 170–260); three white column cards (x 100–640, 690–1230, 1280–1820; y 300–960) headed red "पहला", "दूसरा", "तीसरा". Column 1 rows: "1 सहमति और आवेदन की जानकारी"; "2 Aadhaar, PAN, mobile से deduplication search"; "3 ठीक non-eKYC CIF मिले → re-KYC, नया CIF नहीं". Column 2: "4 Authenticate; UIDAI से demographic जानकारी और photo". Column 3: "5 PAN validate, CIF पूरा, CIF number सहमति form पर"; "6 Supervisor checks; सहमति form signature और photo scanning के लिए". Hindi 36px, wrapped.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | forms shown; fade #why "बाद में customer paper वाला लेनदेन भी चुन सकता है" (y 900) |
| 4.54 | — | — | shots → '#cif' on "CIF"; heading shown |
| 6.00 | — | — | pop the three column frames + headers, stagger 0.15, on "छह steps"; all six step rows fade in grey #6f6a63 at 7.12 ("screen") |
| 9.86 | — | — | column 1 heading pulses; row 1 turns ink on "सहमति" (10.70) |
| 11.94 | — | — | row 2 turns ink on "पुराना CIF" |

## s184
Continues: s183
Section label: PART 8 · eKYC
In: cut · Framing: wide → push-in
Idea: Old CIF found by deduplication on Aadhaar, PAN, mobile; a suitable non-eKYC CIF means no new record.
Layout: s183 #cif board.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | board as it was; row 2 ink |
| 1.54 | — | — | highlight "Aadhaar, PAN, mobile" in row 2 on "Aadhaar" |
| 3.62 | {on:'#col1', zoom:1.08} slow | — | highlight "deduplication" on its word |
| 6.10 | — | — | row 3 turns ink on "ठीक" |
| 9.20 | — | — | strike words "नया CIF" (slate) on "नया"; camera stays at zoom (s185 continues it) |

## s185
Continues: s184
Section label: PART 8 · eKYC
In: cut · Framing: from zoom on column 1 back to wide
Idea: Re-KYC on that same CIF; the second group: authentication, UIDAI sends demographic data and photo.
Layout: s184 board.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.08 on #col1 | — | as s184 ended |
| 1.16 | — | — | highlight "re-KYC" in row 3 |
| 1.98 | wide (1.0 s, inOut) | — | column 1 rows fade to grey; column 2 header pulses on "दूसरा" |
| 2.88 | — | — | row 4 turns ink on "authentication" |
| 6.20 | — | — | highlight "demographic जानकारी और photo" on "demographic" |

## s186
Continues: s185
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Third group: PAN validation, details, CIF number on the consent form, Supervisor checks, then scanning.
Layout: s185 board; under it a small ECCRC/ECMRC line is left for s187.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | column 2 fades grey; column 3 header pulses on "तीसरा" |
| 0.98 | — | — | row 5 turns ink on "PAN" |
| 3.48 | — | — | highlight "CIF number सहमति form पर" on "CIF number" |
| 5.92 | — | — | row 6 turns ink on "Supervisor" |
| 9.06 | — | — | highlight "signature और photo scanning" on "signature"; all six rows back to ink at 11.24 (hold the full table) |

## s187
Continues: s186
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Two Finacle menus: ECCRC creates/converts by re-KYC; ECMRC modifies.
Layout: s186 board stays (its columns end at y 820, set in s183); band #menus (x 100–1820, y 850–1000) below it: system-screen-icon #mon (x 220, scale 0.45) + "Finacle" 44px; two chips: #m1 red "ECCRC" white 56px + "eKYC CIF बनाना · re-KYC से conversion" 34px; #m2 sand "ECMRC" 56px + "eKYC CIF में बदलाव" 34px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | board shown; draw #mon and "Finacle" on "Finacle" |
| 1.92 | — | — | pop #m1 on "ECCRC"; fade its Hindi line at 3.90 |
| 7.30 | — | — | highlight "re-KYC" in #m1 |
| 9.24 | — | — | pop #m2 on "ECMRC"; fade its line at 11.02 |

## s188
Continues: no
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Aadhaar demographic data is usually not edited; one exception: care-of name may be filled if missing.
Layout: left: padlock-icon #lock (x 330, y 520, scale 1) over a small id-card #id (x 330, y 760, scale 1.2, strip "Aadhaar data"). Right white card #rules (x 700–1820, y 190–960), rows 48/40px with an icon slot at left: #r1 "UIDAI से आई demographic जानकारी: edit नहीं"; #r2 "छूट: care-of name न आए → भरा जा सकता है"; #r3–#r5 for s189.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #lock, #id and empty #rules card shown |
| 1.24 | — | — | words #r1 on "demographic" |
| 3.92 | — | — | draw slate cross beside #r1, underline "edit नहीं" on "edit" |
| 6.02 | — | — | words #r2 on "छूट"; green tick draws at 8.92 on "भरा" |

## s189
Continues: s188
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Incomplete data → customer corrects Aadhaar first; meanwhile allowed paper process; never a wrong eKYC record.
Layout: s188; rows #r3 "जानकारी अधूरी → पहले Aadhaar ठीक करवाएँ", #r4 "तब तक: allowed paper process", #r5 "गलत eKYC record ✗" (slate).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s188 card held |
| 0.68 | — | — | words #r3 on "अधूरी" |
| 4.46 | — | — | words #r4 on "तब तक"; highlight "paper process" at 5.30 |
| 8.06 | — | — | words #r5 on "गलत"; strike "गलत eKYC record" in slate at 9.38 |

## s190
Continues: no
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Changing an eKYC CIF needs the customer present and authenticated; then the facility's growth on a timeline.
Component: timeline — 3 events (not 4), red title "eKYC: सुविधा कैसे बढ़ी", no caption band.
Layout: shot #change: ECMRC chip (red, x 160–700, y 300–520) + two green-ticked conditions right (x 800–1800): "customer की मौजूदगी", "authentication". Shot #tl: title y 190; track y 420 x 160–1760; dates above at x 360, 960, 1560: "6 Jan 2025", "23 Apr 2025", "27 Jun 2025" (red 56px); white cards below (y 480–960, 520 wide).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#change'],[7.31,'#tl']]; ECMRC chip shown |
| 2.76 | — | — | words condition 1, green tick on "मौजूदगी" (3.60) |
| 4.84 | — | — | words condition 2, green tick on "authentication" |
| 7.31 | — | — | timeline title + empty track on "सुविधा" |
| 7.85 | — | — | pop three year markers, stagger 0.3, on "तीन तारीखों" (cards wait) |

## s191
Continues: s190
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: 6 January 2025: pan-India eKYC onboarding; single adult POSA incl. Basic Savings Account.
Layout: s190 timeline. Card 1: "पूरे India में eKYC onboarding" / "single adult POSA, Basic Savings Account समेत".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | grow track fill (red) to marker 1; pulse "6 Jan 2025" |
| 2.08 | — | — | slide card 1 up; line 1 words on "पूरे India" |
| 5.68 | — | — | line 2 words on "single adult" |
| 7.72 | — | — | highlight "Basic Savings Account" |

## s192
Continues: s191
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: 23 April 2025: single adult MIS, TD, KVP, NSC; 27 June 2025: RD and PPF tasks.
Layout: card 2 "single adult: MIS, TD, KVP, NSC" (4 chips); card 3 (key event, yellow card) "RD और PPF: खोलना, जमा, loan, निकासी". Photo: nsc-certificate-paper-cutout small (h 220) tucked at card 2's top right on "NSC" (else draw a chip only).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | track fill grows to marker 2; slide card 2 up |
| 3.64 | — | — | chips MIS, TD, KVP, NSC pop on their words (3.64, 4.94, 5.92, 6.96) |
| 6.96 | — | — | fade photo cut-out with NSC chip |
| 7.82 | — | — | track fill grows to marker 3 |
| 10.38 | — | — | slide card 3 up; "RD और PPF" on "RD" |

## s193
Continues: s192
Section label: PART 8 · eKYC
In: cut · Framing: wide
Idea: RD/PPF tasks listed; then vouchers: Aadhaar-authenticated POSA deposit needs no pay-in-slip.
Layout: timeline; then shot #v: white card #vc (x 100–1820, y 180–980), heading "Vouchers: कब नहीं लगते" red 56px; rows (term English + Hindi 40px), icon slot left, verdict pill right: #v1 "Aadhaar-authenticated POSA जमा → pay-in-slip नहीं, रकम कोई भी"; #v2–#v4 later; band #note reserved y 860.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 4 task chips in card 3 pop on "खोलना", "जमा", "loan", "निकासी" (0, 0.60, 1.54, 2.64) |
| 4.64 | — | — | shots [[0,'#tl'],[4.64,'#v']]; card + heading shown |
| 5.90 | — | — | words #v1 term part on "Aadhaar-authenticated" |
| 9.62 | — | — | pop green pill "pay-in-slip नहीं" on "pay-in-slip" |

## s194
Continues: s193
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Any amount for deposits; POSA withdrawal ₹20,000 or less needs no withdrawal voucher, under SB Order 03/2026 of 28 April 2026.
Layout: s193 card; #v2 "Aadhaar-authenticated POSA निकासी ₹20,000 या कम → withdrawal voucher नहीं"; round red postmark #pm right of #v2 "SB Order 03/2026 · 28.04.2026".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight "रकम कोई भी" in #v1 on "रकम" |
| 2.14 | — | — | words #v2 on "Aadhaar-authenticated" |
| 5.64 | — | — | highlight "₹20,000 या कम" |
| 7.48 | — | — | pop green pill "voucher नहीं" |
| 9.68 | — | — | stamp #pm on "28 April" |

## s195
Continues: s194
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Only the voucher is waived; scheme, balance and other limits stay. A third person's deposit goes on paper.
Layout: s194 card; band #note (envelope, y 600–700) "सिर्फ voucher की छूट: scheme, balance, बाकी पाबंदियाँ वैसी ही"; #v3 "दूसरा व्यक्ति depositor के खाते में जमा → paper पर, pay-in-slip के साथ" (y 740).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #pm held |
| 1.20 | — | — | slide #note up on "ये सिर्फ"; underline "सिर्फ voucher" (the one annotation) |
| 3.32 | — | — | highlight "scheme, balance, बाकी पाबंदियाँ" |
| 7.74 | — | — | words #v3 on "कोई दूसरा"; pop sand pill "paper" at 11.66 |

## s196
Continues: s195
Section label: PART 8 · eKYC
In: cut · Framing: wide → new card
Idea: With pay-in-slip; an eKYC customer may choose paper and the office can't refuse. RD, PPF tasks next.
Layout: s195 card; #v4 (y 860) "eKYC customer paper चुने → office मना नहीं कर सकता". Then shot #rd: white card (x 100–1820, y 180–980) heading "RD, PPF, RD Loan, PPF Loan — तय eKYC काम"; four product chips row y 330.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight "pay-in-slip के साथ" in #v3 |
| 1.18 | — | — | words #v4 on "eKYC customer"; highlight "मना नहीं" at 5.52 |
| 7.44 | — | — | shots [[0,'#v'],[7.44,'#rd']]; card + heading; chip "RD" pops |
| 8.10 | — | — | chip "PPF" pops |

## s197
Continues: s196
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: In RD, PPF, RD Loan and PPF Loan eKYC tasks, no credit or debit vouchers, whatever the amount.
Layout: #rd card; chips "RD Loan", "PPF Loan"; centre two crossed-out voucher icons (invoice-sheet #cv at x 720, #dv at x 1200, scale 0.8) labelled "credit voucher", "debit voucher"; green line under them "नहीं लगते · रकम कोई भी" 48px (y 860).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chips RD, PPF held |
| 0.44 | — | — | pop chip "RD Loan"; "PPF Loan" at 2.44 |
| 5.72 | — | — | pop #cv on "credit"; #dv on "debit" (6.48) |
| 7.30 | — | — | draw slate crosses over both on "नहीं"; words green line on "लगते" |
| 8.14 | — | — | highlight "रकम कोई भी" |

## s198
Continues: s197
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: This is from SB Order 07A of 2025; don't apply POSA's ₹20,000 limit here.
Layout: #rd card; round red postmark #pm2 top right "SB Order 07A/2025"; slate box #trap (y 700–800, x 520–1400) "₹20,000 सीमा (POSA वाली)".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card held |
| 1.88 | — | — | stamp #pm2 on "SB Order" |
| 4.74 | — | — | fade #trap on "POSA" (sits above the green line at y 860) |
| 7.28 | — | — | strike #trap text in slate on "मत" |

## s199
Continues: no
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Aadhaar-authenticated transactions post straight into Finacle without checker verification, but they are audited.
Layout: left system-screen-icon #mon (x 420, y 560, scale 1.3), screen text "Finacle" 48px; arrow #a (x 640→900) from a chip "Aadhaar-authenticated लेनदेन" (x 120–600, y 260); right white card (x 1000–1820, y 220–940): #c1 "सीधे post" (green tick), #c2 "checker verification" (slate strike + cross), #c3 "accounting और audit होता है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #mon, card frame and chip shown |
| 2.02 | — | — | draw #a on "Finacle"; words #c1 on "सीधे" (2.80), tick |
| 4.40 | — | — | words #c2 on "checker"; strike it on "बिना" (5.72) |
| 6.48 | — | — | words #c3 on "accounting" |

## s200
Continues: s199
Section label: PART 8 · eKYC
In: cut · Framing: wide
Idea: Audit is through the eKYC Long Book Detailed Report; finally, protecting the Aadhaar number: only masked numbers.
Layout: s199; #c4 "eKYC Long Book Detailed Report" (sand chip under #c3). Shot #mask: heading "Aadhaar number की सुरक्षा" red 56px (y 200); 12 digit boxes in three groups of 4 (x 260–1660, y 420–560, boxes 100×130); caption y 720 "Forms और records में: सिर्फ masked Aadhaar number" 48px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #c4 chip on "eKYC Long Book" |
| 3.60 | — | — | shots [[0,'#audit'],[3.60,'#mask']]; heading shown |
| 4.34 | — | — | draw 12 empty boxes, stagger 0.05, on "Aadhaar number" |
| 6.62 | — | — | words caption on "Forms" |
| 8.98 | — | — | highlight "masked" on its word |

## s201
Continues: s200
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: Hide the first 8 digits, show only the last 4; old forms and Aadhaar copies are masked too by post offices and CBS-CPC.
Layout: s200 #mask. First 8 boxes fill slate #4b4f58 with white "X"; last 4 get a yellow outline and label "आख़िरी 4 दिखें" beneath (no digits written). Lower band (y 800–960): consent-form-sheet #old (x 360, scale 0.5) + chip "पुराने forms, Aadhaar copies" → arrow → chip "post offices + CBS-CPC: mask करते हैं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | boxes shown |
| 0.46 | — | — | color first 8 boxes slate, stagger 0.06, on "8 अंक"; "X" fade in |
| 1.74 | — | — | last 4 outline yellow + label fade on "आख़िरी 4" |
| 3.76 | — | — | caption fades grey; pop #old and chip 1 on "पुराने forms" |
| 8.44 | — | — | draw arrow, pop chip 2 on "post offices"; highlight "CBS-CPC" at 10.42 |

## s202
Continues: no
Section label: RECAP
In: fade 0.5 · Framing: wide, static
Idea: Recap of Parts 7 and 8, card 1: CTR, STR, eKYC forms.
Component: recap-card — title "Part 7 और 8", seal "7", 3 rows: "CTR · Cash Transactions Report / नकद लेनदेन रिपोर्ट" pill "₹10 lakh से ज़्यादा cash · 6th working day"; "STR · Suspicious Transaction Report / संदिग्ध लेनदेन रिपोर्ट" pill "कोई भी रकम · उसी दिन · बिना बताए"; "eKYC forms / eKYC फ़ॉर्म" pill "SB-eKYC-1 · SB-eKYC-AOF".
Layout: envelope card x 140–1780, y 170–990; rows at y 430, 610, 790.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card + flap title shown; rows blank |
| 5.42 | — | — | row 1 term words in on "CTR" |
| 6.14 | — | — | pill 1 slides in: "₹10 lakh से ज़्यादा cash" |
| 8.48 | — | — | pill text adds "CEPT · 6th working day" on "CEPT"; green tick draws on "तक" (12.84) |

## s203
Continues: s202
Section label: RECAP
In: cut · Framing: wide, static
Idea: STR and the eKYC forms tick in.
Layout: s202 card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 term on "STR" |
| 0.62 | — | — | pill 2 slides in on "किसी भी रकम"; highlight "उसी दिन" at 4.32 |
| 6.34 | — | — | green tick row 2 on "बिना" |
| 6.94 | — | — | row 3 term on "eKYC" |
| 8.92 | — | — | pill 3 "SB-eKYC-1" on its word; "· SB-eKYC-AOF" adds at 12.44 |
| 14.98 | — | — | green tick row 3 on "पर" |

## s204
Continues: no
Section label: RECAP
In: cut · Framing: wide, static
Idea: Recap card 2: Finacle menus and the POSA withdrawal limit.
Component: recap-card — title "Part 8", seal "4", 4 rows: "ECCRC · ECMRC" / "बनाना + re-KYC · बदलाव"; "POSA withdrawal / POSA निकासी" pill "₹20,000 तक · बिना voucher"; "Third-party deposit / तीसरे व्यक्ति की जमा" pill "paper पर"; "Masked Aadhaar / छिपा Aadhaar number" pill "पहले 8 अंक छिपे".
Layout: envelope card x 140–1780, y 170–990; rows at y 400, 545, 690, 835 (Hindi 34px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card shown; row 1 "ECCRC" on its word |
| 1.60 | — | — | pill "बनाना + re-KYC" |
| 3.50 | — | — | pill adds "ECMRC · बदलाव"; green tick row 1 at 5.56 |
| 6.32 | — | — | row 2 term on "POSA"; pill "₹20,000 तक" on "₹20,000" (7.40) |

## s205
Continues: s204
Section label: RECAP
In: cut · Framing: wide, static
Idea: No voucher; third-party deposit on paper; first 8 Aadhaar digits masked.
Layout: s204 card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 pill adds "· बिना voucher"; green tick at 0.56 |
| 1.34 | — | — | row 3 term + pill "paper पर"; tick at 3.26 |
| 3.72 | — | — | row 4 term + pill "पहले 8 अंक छिपे" on "Aadhaar" |
| 5.50 | — | — | green tick row 4 on "masked" |

## s206
Continues: no
Section label: PART 9 · BO eKYC
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 9 opens: from 22 June 2026 set Aadhaar-authenticated POSB work also happens in Branch Offices, through DREAM.
Component: chapter-title — "PART 9 · भाग 9", "Part 9 of 12", title "BO eKYC & interoperability" / "Branch Office में eKYC और interoperability"; stamp icon a small post-office building; value "09"; add a round red postmark "22.06.2026 से" beside the subtitle.
Photo: branch-post-office-india-cutout — shot #bo: paper cut-out (h 560, tilt -2°, white border) at left x 140–840; else draw office-building-icon at scale 2.
Layout: shot #bo right: phone-fingerprint #ph (x 1400, y 620) with "DREAM" written on its screen 56px; label above "Branch Office" 56px + "शाखा डाकघर" 36px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[5.39,'#bo']]; title shown |
| 0.41 | — | — | stamp postmark "22.06.2026 से" on "June" |
| 5.39 | — | — | photo shown; label fades on "Branch" (6.07) |
| 8.51 | — | — | pop #ph; type "DREAM" on its screen |

## s207
Continues: s206
Section label: PART 9 · BO eKYC
In: cut · Framing: wide
Idea: DREAM stands for Digital Rural Enterprise Application for Mobiles; what came to the BO: first, conversion of old CIFs to eKYC.
Layout: shot #bo continues; term strip #full (x 960–1840, y 860–980): "Digital Rural Enterprise Application for Mobiles" 44px. Shot #list: heading "BO में क्या आया?" red 60px (y 200); white card (x 160–1760, y 300–900) rows: #l1 "पुराने CIF का eKYC में conversion"; #l2, #l3 later.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo + phone held |
| 0.79 | — | — | words #full, gap 0.4, on "Digital" (D, R, E, A, M underlined in yellow at 4.01) |
| 5.40 | — | — | shots → '#list' on "BO"; heading + card |
| 6.82 | — | — | words #l1 on "पुराने"; highlight "conversion" at 9.40 |

## s208
Continues: s207
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Biometric deposits into eligible POSA, RD and SSA; biometric withdrawals from eligible POSA.
Layout: #list card; #l2 "Biometric जमा: eligible POSA, RD, SSA"; #l3 "Biometric निकासी: eligible POSA"; biometric-scanner #sc small at right of rows (x 1560, scale 0.6).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #l1 held |
| 0.42 | — | — | words #l2 on "POSA"; chips "RD" (1.78), "SSA" (2.96) pop |
| 4.48 | — | — | pop #sc on "biometric" |
| 5.90 | — | — | words #l3 on "और eligible POSA" |

## s209
Continues: s208
Section label: PART 9 · BO eKYC
In: cut · Framing: wide
Idea: Only single-type accounts; joint and minor-type are out. Then the condition for CIF conversion: Aadhaar and mobile linked.
Layout: #list card gets band #b (y 820–940): "सिर्फ single-type खाते" green tick + "Joint, minor-type: बाहर" slate cross (person-icons #adult beside the first, #group, #child beside the second, scale 0.35). Shot #cond: heading "CIF conversion की शर्त" (y 200); centre a sand CIF file chip #cif (x 760–1160, y 420–580, "CIF" 72px) with two link lines to chips #aad "Aadhaar" (x 240–620) and #mob "mobile number" (x 1300–1700).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list held |
| 1.18 | — | — | slide #b in; single-type half + tick on "single-type" |
| 3.08 | — | — | Joint/minor half on "Joint"; slate cross at 5.22 ("बाहर") |
| 6.33 | — | — | shots → '#cond'; heading + #cif on "CIF" |
| 9.47 | — | — | pop #aad on "Aadhaar"; #mob on "mobile" (10.47) |

## s210
Continues: s209
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Both must be linked; if one is missing or one Aadhaar sits on many CIFs, correct it first: BPM sends the update request.
Layout: #cond; below (y 680–960): two slate problem chips #p1 "कोई एक न जुड़ा हो", #p2 "एक Aadhaar → कई CIFs"; right arrow to "पहले सुधार" amber chip. Second row: "BPM" chip → arrow → office-building-icon #ao labelled "Account Office" (added s211).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw both link lines green on "दोनों जुड़े" |
| 1.50 | — | — | pop #p1 on "कोई एक" |
| 3.28 | — | — | pop #p2 on "एक Aadhaar" |
| 6.76 | — | — | pop "पहले सुधार" on "पहले" |
| 8.00 | — | — | problem chips fade grey; pop "BPM" chip; words "update request" on "update" (9.84) |

## s211
Continues: s210
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: Request goes to the Account Office. Then BPM explains consent, takes digital consent and does biometric authentication.
Component: step-list — 4 steps, title "BPM के steps"; steps Hindi with English terms: "सहमति समझाए", "digital सहमति ले", "biometric authentication", "System, details Aadhaar से मिलाए" (4th in s212); no closing chip.
Layout: #cond row 2 completes; then shot #steps: step cards x 160–1300, y 260–960; biometric-scanner #sc at right (x 1580, y 700, scale 1).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw arrow + pop #ao "Account Office" on "Account Office" |
| 1.98 | — | — | shots → '#steps'; title + empty card 1 |
| 2.22 | — | — | step 1 words on "BPM सहमति समझाता" |
| 4.78 | — | — | step 2 on "digital" |
| 6.94 | — | — | step 3 on "biometric"; pop #sc; pulse #pad at 7.66 |

## s212
Continues: s211
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: The system matches details with Aadhaar; the CIF number stays the same; BPM cannot edit UIDAI data.
Layout: #steps; step 4 card. Then shot #after: white card (x 160–1760, y 220–960), rows 48/40px: #a1 "Conversion के बाद भी: CIF number वही" (green tick); #a2 "BPM: UIDAI से आई जानकारी edit नहीं" (slate cross); #a3, #a4 in s213.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | step 4 words on "System"; green tick badge at 2.94 ("मिलाता") |
| 3.78 | — | — | shots → '#after' on "Conversion"; card shown |
| 5.12 | — | — | words #a1; highlight "वही" at 6.16, tick |
| 7.28 | — | — | words #a2 on "BPM"; slate cross + underline "edit नहीं" at 11.32 |

## s213
Continues: s212
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → table
Idea: Mismatch → customer corrects Aadhaar, paper work continues; then the daily limits table begins.
Layout: #after rows #a3 "मेल न खाए → customer Aadhaar ठीक करवाए", #a4 "तब तक paper वाला काम चलता है". Shot #lim: white table card (x 100–1400, y 180–940), red header row "Biometric · Daily limits / रोज़ की सीमा"; 3 rows (each: term + limit pill + what's waived): R1 "Biometric deposit · POSA, RD, SSA" | "₹50,000 / खाता / दिन" | "pay-in-slip नहीं"; R2 "Biometric withdrawal · POSA" | "₹20,000 / खाता / दिन" | "withdrawal form नहीं"; R3 "₹20,000 से ऊपर" | "paper process" | "passbook अनिवार्य". Source grey beneath: "Source: SB Order 06/2026, 22 June 2026". Right zone x 1460–1820 kept for the passbook.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words #a3 on "जानकारी"; #a4 at 4.38 |
| 7.81 | — | — | shots → '#lim' on "Daily"; header + 3 row labels (grey) + source shown |
| 10.39 | — | — | R1 label turns ink on "Biometric जमा" |

## s214
Continues: s213
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Deposit up to ₹50,000 per account per day without pay-in-slip; POSA withdrawal up to ₹20,000 without a withdrawal form.
Layout: #lim table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | R1 held |
| 2.86 | — | — | pop R1 pill "₹50,000 / खाता / दिन"; highlight "₹50,000" |
| 4.06 | — | — | fade R1 "pay-in-slip नहीं" (green) |
| 5.46 | — | — | R2 label ink on "Biometric POSA" |
| 9.32 | — | — | pop R2 pill "₹20,000 / खाता / दिन" |
| 11.10 | — | — | fade R2 "withdrawal form नहीं" (green) |

## s215
Continues: s214
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Above ₹20,000, withdrawal goes by paper: withdrawal application, and Account Office sanction if needed.
Layout: #lim; R3; small sand note under the table "Withdrawal application + ज़रूरत हो तो Account Office की मंज़ूरी" 40px (y 860, inside card).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | R3 label ink on "₹20,000 से ऊपर" |
| 2.50 | — | — | pop R3 pill "paper process" |
| 4.32 | — | — | words the note on "Withdrawal" |
| 7.10 | — | — | highlight "Account Office की मंज़ूरी" |

## s216
Continues: s215
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: Passbook is mandatory for paper and large withdrawals; then interoperability: a transaction from one office into another office's account.
Photo: india-post-savings-passbook-cutout — paper cut-out at x 1460–1820, y 380–760, tilt 2°, credit small; else posb-passbook at scale 0.6.
Layout: #lim; R3 third cell "passbook अनिवार्य". Shot #io: key term top "Interoperability" 80px bold + "एक office से दूसरे office के खाते में लेनदेन" 44px; office-building-icon #o1 (x 520, y 760, scale 1.1) labelled "BO", #o2 (x 1400) labelled "दूसरा post office"; arrow #arr between with a passbook glyph.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table held |
| 2.76 | — | — | fade R3 "passbook अनिवार्य"; slide photo in from right |
| 5.41 | — | — | shots → '#io' on "interoperability"; term shown |
| 7.89 | — | — | pop #o1 on "एक office"; #o2 on "दूसरे" (8.93) |
| 9.95 | — | — | draw #arr on "खाते"; Hindi line fades |

## s217
Continues: s216
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Aadhaar-authenticated: BO can do it in any post office's eligible account; without Aadhaar: only its own BO's accounts.
Layout: #io term stays; below it two rows (y 520–960) replace the diagram: row A (green edge) "Aadhaar-authenticated → किसी भी post office का eligible खाता" with 3 small office icons; row B (sand) "बिना Aadhaar authentication → सिर्फ उसी BO के खाते" with 1 icon. Diagram #o1/#o2 fade out first.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | out #o1, #o2, #arr (0.3) |
| 0.30 | — | — | slide row A up; words on "Aadhaar-authenticated" |
| 2.82 | — | — | pop 3 office icons, stagger 0.15, on "किसी भी" |
| 5.98 | — | — | slide row B; words on "बिना" |
| 9.28 | — | — | underline "सिर्फ उसी BO" on "सिर्फ" |

## s218
Continues: no
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: The exam trap: "BO can do every transaction in any office's account" is wrong. Then a new rule from 1 September 2026.
Component: myth-fact — myth "BO हर लेनदेन किसी भी office के खाते में कर सकता है" (slate strike on "हर"), fact "सिर्फ Aadhaar-authenticated लेनदेन" with "Aadhaar-authenticated" on yellow band; no English reason lines.
Layout: myth card y 200–520, fact card y 580–940. Shot #sep: round red postmark #pm "1 SEP 2026 से" large at centre-left (x 480, y 560, r 200).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#trap'],[7.16,'#sep']]; myth card + pill shown |
| 0.42 | — | — | words myth line on "लिखा" |
| 1.90 | — | — | strike "हर" in slate on "हर"; slate cross at 6.14 ("गलत") |
| 6.14 | — | — | fact card slides up on "गलत" |
| 7.16 | — | — | stamp #pm on "1 September" |

## s219
Continues: s218
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: An account without a linked mobile gets no DREAM transactions; mobile linkage is mandatory for eKYC and starting biometric deposits or withdrawals.
Layout: #sep: postmark left; right white card (x 860–1820, y 220–940): phone-fingerprint #ph small (x 1000, scale 0.5) with a broken link; rows #m1 "mobile number नहीं जुड़ा → DREAM लेनदेन नहीं" (slate cross), #m2 "eKYC, biometric जमा/निकासी शुरू करने वाले: mobile linkage अनिवार्य".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | postmark held; card shown |
| 1.18 | — | — | words #m1 on "mobile"; pop #ph |
| 4.54 | — | — | slate cross on "नहीं" |
| 5.46 | — | — | words #m2 first half on "eKYC" (rest arrives in s220) |

## s220
Continues: s219
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: Mobile linkage mandatory; some tasks need the eKYC customer sent to the Account Office: address or PAN change, DBT mandate, internet/mobile banking.
Layout: #sep; then shot #ao: office-building-icon #ao (x 380, y 640, scale 1.6) labelled "Account Office"; heading "eKYC customer को Account Office भेजिए" (y 200); list card (x 760–1820, y 300–940) rows: "पता या PAN बदलवाना", "DBT mandate देना", "internet या mobile banking चालू करवाना".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #m2 completes "mobile linkage अनिवार्य"; highlight "अनिवार्य" at 1.14 |
| 2.85 | — | — | shots → '#ao'; heading + #ao on "कुछ कामों" |
| 7.39 | — | — | row 1 words on "पता" |
| 9.43 | — | — | row 2 on "DBT" |
| 11.47 | — | — | row 3 on "internet" |

## s221
Continues: no
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Non-eKYC customers keep the normal form-based way; opening and closing accounts stay with the BO's existing process.
Layout: left consent-form-sheet #f (x 420, y 600, scale 1.2), header band "Form"; right card (x 860–1820, y 240–940): #n1 "Non-eKYC customers: form वाला सामान्य तरीका जारी"; #n2 "नया खाता खोलना और बंद करना: BO की मौजूदा process".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #f and card shown; "Non-eKYC" term in #n1 visible |
| 1.90 | — | — | rest of #n1 words on "form"; highlight "सामान्य तरीका" at 2.80 |
| 5.33 | — | — | words #n2 on "नया खाता" |
| 8.85 | — | — | underline "मौजूदा process" |

## s222
Continues: no
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: New account on an eKYC CIF uses SB-eKYC-AOF; a joint account where any depositor's CIF is non-eKYC uses the regular SB-AOF.
Component: compare-cards — two cards, no VS question line in English: left red band "SB-eKYC-AOF" + "eKYC CIF से नया खाता"; right yellow band "SB-AOF" + "joint खाता: कोई भी depositor non-eKYC"; each card holds a consent-form-sheet (scale 0.5); no takeaway band.
Layout: cards x 140–900 and 1020–1780, y 220–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both card frames shown, bands blank |
| 0.76 | — | — | left "eKYC CIF से नया खाता" words on "CIF" |
| 3.54 | — | — | type "SB-eKYC-AOF" on left band |
| 7.06 | — | — | right line words on "नए joint"; highlight "किसी भी depositor" at 8.54 |

## s223
Continues: s222
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: Then regular SB-AOF. Daily checks: after a network error, check status before retrying.
Component: step-list — title "रोज़ की जाँच", 4 steps: "Network error → दोबारा try से पहले status देखें"; "Pending लेनदेन: status check, Daily Transaction Report से पहले"; "Voucher वाली entries vouchers से मिलाएँ"; "Report + vouchers Account Office भेजें · BO Daily Account, BO Journal में दर्ज"; no chip.
Layout: shot #chk: step cards x 160–1500, y 250–970; invoice-sheet #inv at right (x 1680, y 640, scale 0.8).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card: "non-eKYC" words in |
| 1.90 | — | — | type "SB-AOF" on right band |
| 4.72 | — | — | shots → '#chk' on "रोज़"; title + #inv |
| 6.34 | — | — | step 1 words on "Network error" |

## s224
Continues: s223
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Check status; check pending status before the Daily Transaction Report; match voucher entries with vouchers.
Layout: #chk.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight "status देखें" in step 1 |
| 2.16 | — | — | step 2 words on "Pending" |
| 4.40 | — | — | highlight "Daily Transaction Report" |
| 7.34 | — | — | step 3 words on "Voucher"; pulse #inv at 8.98 |

## s225
Continues: s224
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Then send report and vouchers to the Account Office after entering them in the BO Daily Account and BO Journal.
Layout: #chk; step 4 is the last (cream card, green tick badge).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | step 4 words on "फिर report" |
| 1.58 | — | — | highlight "Account Office" |
| 3.36 | — | — | highlight "BO Daily Account" and "BO Journal" (5.10) |
| 6.24 | — | — | green tick badge draws on "दर्ज"; holds to the cut |
## s226
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 10 opens; income-tax reporting is a separate track from AML reporting, set out in SB Order 02/2026.
Component: chapter-title — "PART 10 · भाग 10", "Part 10 of 12"; English "Income-tax declarations and reporting", Hindi "Income-tax declarations और बड़े लेनदेन की reporting"; stamp icon: a form sheet with ₹, value "10".
Layout: sub-shots `#title` (chapter stamp, full frame) and `#two`: two white cards side by side (x 160–900 and 1020–1760, y 260–700): left red band "Income-tax reporting", right envelope-coloured (#f3ead6) band "AML reporting"; between them a `rupee-note-stack` (scale 0.6, 960, 820) with ink arrows up to both; red postmark (r 110) at 1640, 880 "SB Order 02/2026 · 27.04.2026".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[4.0,'#two']]; stamp + kicker already on; title `words` |
| 2.76 | — | — | underline Hindi title |
| 4.00 | — | — | cut to #two: both cards on; fade #note-stack on "एक" |
| 5.32 | — | — | draw both arrows on "दोनों" |
| 8.90 | — | — | stamp #order-mark on "27" |

## s227
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: The four forms table appears; Form 97 named first.
Layout: white table card x 120–1800, y 160–960, #ead9a8 border; heading "चार forms" (red, 52px) at y 215; four rows (y 270–420, 440–590, 610–760, 780–930), each with a red perforated tile at x 150–330 holding the form number in white (64px): #t97 "97", #t98 "98", #t121 "121", #t165 "165"; text area x 370–1760 empty until spoken. Grey source line below card (y 1000): "Source: SB Order 02/2026 · Income-tax Rules 2026".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading on; tiles pop stagger 0.12 on "चार forms" |
| 1.90 | — | — | fade #source on "table" |
| 2.64 | — | — | pulse #t97 on "Form 97"; #row1-band soft yellow fade |

## s228
Continues: s227
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Rows 1–3 fill in as each form is named.
Layout: as s227. Row text: English bold 50px at x 370, Hindi 40px under it.
Row1: "No-PAN declaration" / "बिना PAN वाले व्यक्ति की declaration". Row2: "Statement of Form 97 declarations" / "उन declarations की जानकारी का statement". Row3: "Declaration for no deduction of tax" / "ब्याज पर tax न काटने की declaration".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds, #row1-band on |
| 0.62 | — | — | reveal #r1-en on "PAN"; fade #r1-hi at 1.10 |
| 2.78 | — | — | row1 band fades out; #row2-band fade; pulse #t98 on "Form 98" |
| 4.42 | — | — | reveal #r2-en on "उन"; fade #r2-hi at 4.90 |
| 7.28 | — | — | band moves to row 3; pulse #t121 on "Form 121" |
| 9.14 | — | — | reveal #r3-en on "ब्याज"; fade #r3-hi at 9.60 |

## s229
Continues: s228
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Row 4 (Form 165 = SFT); Form 121 replaces Forms 15G and 15H.
Layout: as s228. Row4: "Statement of Financial Transactions (SFT)" / "सालाना वित्तीय लेनदेन का विवरण". Row3 gains a chip at x 1360–1740: "15G · 15H" in slate 44px, then a small green-free amber note "की जगह" beside it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | band to row 4; pulse #t165 on "Form" |
| 1.84 | — | — | words #r4-en on "Statement" (gap 0.25) |
| 4.78 | — | — | fade #r4-hi; highlight "SFT" (words:'SFT') at 5.32 |
| 6.50 | — | — | band back to row 3; pulse #t121 |
| 8.88 | — | — | pop #chip-15g on "15G" |
| 10.94 | — | — | strike #chip-15g (slate) on "जगह"; fade "Form 121 ने जगह ली" amber line under it at 11.28 |
| 12.69 | — | — | table holds to the cut |

## s230
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Form 97 and Form 98 are different: the customer gives 97, the reporting office fills 98.
Component: compare-cards — no question line; left red band "Form 97" ("No-PAN declaration"), right yellow band "Form 98" ("Statement"); one fact each with icon; drop the takeaway; VS disc becomes an ink "≠".
Layout: cards x 140–900 and 1020–1780, y 200–900. Left: `person-icons` #adult (scale 0.9, at 520, 760) + "customer देता है" (44px). Right: `office-building-icon` (scale 0.9, at 1400, 760) + "reporting office भरता है". "≠" disc 960, 550.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both card bands with "Form 97" / "Form 98" on |
| 2.86 | — | — | pop #neq on "एक नहीं" |
| 4.00 | — | — | draw #adult on "Form 97" |
| 5.28 | — | — | fade "customer देता है" on "customer" |
| 6.76 | — | — | draw #office on "Form 98" |
| 8.14 | — | — | fade "reporting office भरता है" on "reporting"; hold |

## s231
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Form 121 is not a substitute for PAN or ID proof; until Finacle changes, requests run through the Form 60 / 15G / 15H facility.
Layout: sub-shots. `#not`: `consent-form-sheet` (scale 1.1, 420, 600) with white "Form 121" in its red band; right two chips stacked (x 900–1700): "PAN" (big) and "पहचान का proof"; between form and chips an ink "=" that gets a slate strike and slate cross. `#finacle`: `system-screen-icon` (scale 1.8, 960, 560); on screen three tags "Form 60", "Form 15G", "Form 15H"; label above "Finacle बदलने तक" (44px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#not'],[5.87,'#finacle']]; form on |
| 2.04 | — | — | pop #chip-pan on "PAN"; pop #chip-proof at 2.94 "पहचान" |
| 4.60 | — | — | strike #eq + draw slate cross on "नहीं" |
| 5.87 | — | — | cut to #finacle: monitor + label on |
| 8.23 | — | — | pop #tag60 on "Form 60" |
| 9.51 | — | — | pop #tag15g on "Form 15G"; pop #tag15h at 11.59 "15H" |

## s232
Continues: s231
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Checking a Form 97: complete and signed; identity, address, transaction details and documents verified.
Layout: sub-shots `#finacle` (as s231) until 2.30, then `#check`: left `consent-form-sheet` (scale 1.2, 430, 600), red band "Form 97", `magnifying-glass` over it (scale 0.9, 520, 520); right white checklist card x 820–1800, y 200–900, heading "Form 97 की जाँच" (red 52px), three rows with empty tick circles: 1 "Declaration पूरी और signed", 2 "पहचान, पता, लेनदेन की details", 3 "ज़रूरी documents verified".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#finacle'],[2.30,'#check']]; Finacle screen holds |
| 2.30 | — | — | cut: form + card heading on; slide #glass from right (0.6) on "की जाँच" |
| 4.54 | — | — | fade row1 on "Declaration"; draw green tick #tk1 on "signed" 6.52 |
| 7.38 | — | — | fade row2 on "पहचान" |
| 10.60 | — | — | fade row3 on "ज़रूरी"; draw #tk2,#tk3 at 11.58 "verify" |

## s233
Continues: s232
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: One exemption: PAN applied for and Part C item 4 filled → Part E supporting documents not needed.
Layout: as s232; checklist rows fade to grey. On the form, scene-written labels on two field lines: "Part C · item 4" (y 520) and "Part E · documents" (y 700), 40px. Below the checklist, amber-bordered sand card x 820–1800, y 700–960: kicker "एक छूट" (amber), line "PAN के लिए apply + Part C item 4 भरा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | checklist holds |
| 0.48 | — | — | color rows to #6f6a63; slide #exempt-card up on "छूट" |
| 2.80 | — | — | fade "PAN के लिए apply" on "apply" |
| 4.46 | — | — | fade "Part C · item 4" on the form; highlight it on "item 4" (5.42) |
| 8.26 | — | — | fade "Part E · documents" on "Part E" |
| 10.44 | — | — | strike it (slate) on "नहीं चाहिए"; hold |

## s234
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Complete, verified Form 98 goes to the Head Office; the Head Postmaster, as DDO, reports to the Income-tax Department.
Component: mail-flow — three stops only: `invoice-sheet` "Form 98" (verified) → `office-building-icon` "Head Office" with a red pill "Head Postmaster · DDO" → `office-building-icon` (grey walls) "Income-tax Department"; English label + Hindi under each ("मुख्य डाकघर", "आयकर विभाग"); drop the bottom note.
Layout: stops at x 330, 960, 1590, y 560 (scale 1.1); labels y 780–880; arrows between at y 560.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stop 1 (Form 98 sheet) on with label |
| 0.88 | — | — | draw green tick on the sheet on "verified" |
| 2.92 | — | — | draw #arrow1; pop #ho on "Head Office" |
| 4.82 | — | — | pop pill "Head Postmaster · DDO" on "Head Postmaster"; pulse on "DDO" (5.82) |
| 7.52 | — | — | draw #arrow2; pop #itd on "Income-tax"; hold |

## s235
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Two Form 98 due dates: declarations up to 30 Sep → by 31 Oct same year; up to 31 Mar → by 30 Apr of the next FY.
Layout: heading "Form 98 · तारीखें दो" (red 52px, y 210). Two rows (y 320–590 and 650–920): left envelope panel x 140–900 with "30 September तक की declarations" / "31 March तक की declarations" (44px); ink arrow; right red round postmark (r 120) at x 1300 with "31 OCT" / "30 APR" (Inter bold 54); grey note beside it x 1460: "उसी साल" / "अगले financial year".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + two empty panels on |
| 1.12 | — | — | fade row1 text on "30 September" |
| 4.58 | — | — | draw #arrow1; stamp #pm-oct on "31 October"; fade "उसी साल" at 3.82 |
| 6.72 | — | — | fade row2 text on "31 March" |
| 9.68 | — | — | draw #arrow2 on "अगले"; stamp #pm-apr on "30 April" (11.20); fade note; hold |

## s236
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: fade 0.4 · Framing: wide, static
Idea: Rule 159: special transactions needing PAN; row 1, cash deposits ₹10 lakh or more in a FY.
Layout: left perforated red stamp x 120–560, y 180–620: "Rule 159" (white 88px), Hindi "PAN वाले खास लेनदेन" (pale yellow 40px). Right white card x 620–1800, y 180–960 with four row slots (180 px each). Row1: "Cash deposits · ₹10 lakh or more in a FY" / "एक financial year में cash जमा, कुल ₹10 lakh या ज़्यादा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + stamp frame on, stamp text "PAN वाले खास लेनदेन" fade on "PAN" (0.24) |
| 2.22 | — | — | stamp "Rule 159" (stamp move) on "Rule" |
| 4.70 | — | — | reveal #r1-en on "एक financial year"; `rupee-note-stack` small icon (scale 0.35) at row left |
| 7.58 | — | — | fade #r1-hi; highlight "₹10 lakh" (words) on "₹10" |

## s237
Continues: s236
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Row 1 is across one or many accounts; row 2 cash withdrawals ₹10 lakh or more; no PAN → apply for PAN.
Layout: as s236. Row1 grey sub-line "एक या कई खातों में". Row2: "Cash withdrawals · ₹10 lakh or more" / "cash निकासी, कुल ₹10 lakh या ज़्यादा". Under the stamp, amber-bordered sand chip x 120–560, y 660–900: "PAN नहीं? → PAN के लिए apply".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card holds |
| 1.18 | — | — | fade row1 grey sub-line on "एक या कई" |
| 2.72 | — | — | reveal #r2-en on "Cash निकासी"; fade #r2-hi at 4.18 |
| 6.40 | — | — | slide #apply-chip up on "इनमें"; underline "apply" on "apply" (8.76) |

## s238
Continues: s237
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Form 97 isn't an option for every transaction; rows 3–4: a TD above ₹50,000, TDs above ₹5 lakh in a FY.
Layout: as s237; the apply chip fades to grey. Row3: "A TD above ₹50,000" / "एक TD ₹50,000 से ज़्यादा का". Row4: "TDs above ₹5 lakh in a FY" / "साल भर के TDs, कुल ₹5 lakh से ज़्यादा". A grey line under the card (y 1000, x 620): "Form 97 हर लेनदेन का विकल्प नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card holds; color #apply-chip text to grey |
| 1.24 | — | — | fade #f97-note on "हर लेनदेन" |
| 3.89 | — | — | rows 1–2 color to grey; reveal #r3-en on "Time deposit"; fade #r3-hi at 6.55 |
| 8.21 | — | — | reveal #r4-en on "या साल भर"; fade #r4-hi at 10.15 |

## s239
Continues: s238
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Here Form 97 works where the rule allows; a minor with no taxable income gives a parent's or guardian's PAN.
Layout: sub-shots `#rule159` (as s238) until 4.62, then `#minor`: `person-icons` #guardian (scale 1.4, centred 760, 820); label above "minor · taxable income नहीं" (44px, x 960, y 260); `pan-card-generic` (scale 1, 1400, 600) with "PAN" in its strip, off until s240.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#rule159'],[4.62,'#minor']]; rows 3–4 hold |
| 0.68 | — | — | out #apply-chip (grey since s238) on "यहाँ" |
| 2.54 | — | — | pop green chip "Form 97 ✓ जहाँ rule अनुमति दे" in the same place under the stamp (x 120–560, y 660–900) |
| 4.62 | — | — | cut to #minor: figures on |
| 4.92 | — | — | fade label on "minor"; underline "नहीं" at 6.28 |

## s240
Continues: s239
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: The minor gives the parent's or guardian's PAN; Rule 161 is separate: cash deposits or withdrawals in a FY.
Layout: sub-shots `#minor` (as s239) until 2.78, then `#rule161`: same layout as Rule 159 — red stamp "Rule 161" (x 120–560, y 180–620), Hindi "PAN + authentication"; white card x 620–1800, y 180–760, two row slots. Row1: "Cash deposits or withdrawals · ₹20 lakh or more in a FY" / "एक financial year में cash जमा या निकासी, कुल ₹20 lakh या ज़्यादा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#minor'],[2.78,'#rule161']] |
| 0.56 | — | — | slide #pan from right to beside the guardian on "guardian"; pulse at 1.34 "PAN" |
| 2.78 | — | — | cut: stamp "Rule 161" stamps on; card frame on |
| 4.10 | — | — | fade "अलग" grey tag beside stamp on "अलग" |
| 5.08 | — | — | reveal #r1-en on "एक financial year"; fade #r1-hi at 6.84 |

## s241
Continues: s240
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Rule 161: ₹20 lakh or more → give PAN and authenticate it; also on opening a current or cash-credit account.
Layout: as s240. Stamp Hindi "PAN + authentication". Row2: "Opening a current or cash-credit account" / "Current या cash-credit खाता खोलना".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Rule 161 card holds |
| 0.44 | — | — | highlight "₹20 lakh" (words) on "₹20" |
| 3.04 | — | — | fade stamp sub-line "PAN + authentication" on "PAN"; underline it on "authentication" (4.70) |
| 5.94 | — | — | reveal #r2-en on "Current"; fade #r2-hi at 7.38 |

## s242
Continues: s241
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: These tax rules don't end the General Rules' PAN triggers; next, SFT — annual reporting.
Layout: sub-shots `#rule161` (as s241, plus an amber-bordered band x 620–1800, y 800–960: "General Rules के PAN triggers भी लागू रहते हैं") until 5.72, then `#sft`: red stamp x 120–560, y 180–620: "SFT" (white 96px), "Form 165" (white 48px), Hindi "सालाना reporting" (pale yellow 40px); white card x 620–1800, y 180–960 with three row slots, heading inside "बाकी खातों में cash जमा" off until s243.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#rule161'],[5.72,'#sft']] |
| 2.10 | — | — | slide #triggers-band up on "General Rules"; underline "भी लागू" at 4.52 |
| 5.72 | — | — | cut to #sft: stamp "SFT" + "Form 165" on, card frame on |
| 7.40 | — | — | fade "सालाना reporting" on "सालाना" |

## s243
Continues: s242
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: SFT row 1: cash deposits (not current accounts or TDs) by a person with PAN, ₹10 lakh or more a year.
Layout: as s242. Card heading "Cash deposits · बाकी खातों में cash जमा" (y 230). Two slate chips beside heading x 1300–1760: "Current account", "TD", each with a slate cross. Row1: "With PAN · ₹10 lakh or more" / "PAN वाले व्यक्ति के लिए, साल में ₹10 lakh या ज़्यादा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | SFT stamp + card hold; pop chip "Current account" on "Current" |
| 1.18 | — | — | pop chip "TD" on "TD" |
| 1.78 | — | — | strike both chips (slate) on "छोड़कर" |
| 2.62 | — | — | fade card heading on "बाकी खातों" |
| 4.80 | — | — | reveal #r1-en on "PAN वाले"; fade #r1-hi at 6.10; highlight "₹10 lakh" at 6.94 |

## s244
Continues: s243
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: SFT row 2: without PAN, ₹5 lakh or more; row 3: TDs ₹10 lakh or more a year, renewals excluded.
Layout: as s243. Row2: "Without PAN · ₹5 lakh or more" / "बिना PAN वाले के लिए, ₹5 lakh या ज़्यादा". Row3: "TDs · ₹10 lakh or more" / "साल में TDs, ₹10 lakh या ज़्यादा"; slate chip at its right "renewal से बना TD".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row1 holds |
| 0.40 | — | — | reveal #r2-en on "PAN"; highlight "₹5 lakh" at 1.46 |
| 3.84 | — | — | row1–2 color grey; reveal #r3-en on "TDs" (4.04); fade #r3-hi at 4.92 |
| 8.04 | — | — | pop #renew-chip on "TD के renewal" |
| 10.74 | — | — | strike #renew-chip (slate) on "नहीं गिना"; hold |

## s245
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: For SFT, similar accounts and transactions are added up; in a joint transaction the full amount counts in each holder's name.
Layout: two envelope panels x 120–900 and 1020–1800, y 200–940. Left: heading "जोड़कर देखे जाते हैं" (44px); three small `posb-passbook` (scale 0.4) in a row with ink "+" signs, an underline bracket to one ₹ total disc. Right: heading "Joint · SFT" ; `person-icons` #group (scale 1, centred 1410, 720); above each figure a red tag "पूरी रकम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left panel + heading on, passbooks on |
| 2.58 | — | — | draw "+" signs and bracket on "जोड़कर"; pop ₹ disc at 3.48 |
| 4.98 | — | — | right panel: fade heading + draw #group on "Joint" |
| 7.56 | — | — | pop the three "पूरी रकम" tags stagger 0.15 on "पूरी रकम" |
| 8.52 | — | — | pulse tags on "हर holder" |

## s246
Continues: s245
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: That's different from equal shares in a joint savings account; SFT in Form 165 is Director CPRC Chennai's job.
Layout: sub-shots `#joint` (as s245, plus a grey line in the right panel at y 320 under its heading: "joint savings खाते के बराबर हिस्से: अलग बात", 36px) until 4.20, then `#cprc`: `invoice-sheet` (scale 1.1, 520, 600) with "Form 165 · SFT" in its header strip → ink arrow → `office-building-icon` (scale 1.3, 1340, 640) with sign "CPRC Chennai" and a red pill below "Director CPRC Chennai".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#joint'],[4.20,'#cprc']] |
| 0.62 | — | — | fade grey line on "joint savings" |
| 4.20 | — | — | cut: Form 165 sheet on |
| 6.44 | — | — | draw #arrow on "में" |
| 7.10 | — | — | pop #cprc-building on "Director"; pop pill at 8.68 "Chennai" |

## s247
Continues: s246
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: SFT due by 31 May after the FY; then the exam trap: CTR vs SFT.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल", white line "CTR vs SFT", Hindi "Exam में यहीं confusion"; two cards: left "CTR" (label "AML · धन-शोधन निवारण"), right "SFT" (label "Income-tax · आयकर", the tricky one with yellow border); values arrive in s248; remember bar in s249.
Layout: sub-shots `#cprc` (as s246, plus red postmark r 110 at 1640, 330: "31 MAY · FY के बाद") until 4.21, then `#trap` (banner y 160–330, cards x 140–900 / 1020–1780, y 380–820, sand bar y 860–990).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#cprc'],[4.21,'#trap']] |
| 2.52 | — | — | stamp #pm-may on "31 May" |
| 4.21 | — | — | cut: banner on; fade Hindi line on "confusion" (5.21) |
| 6.87 | — | — | slide #card-ctr up on "CTR"; fade label "AML" at 7.47 |

## s248
Continues: s247
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: CTR: cash more than ₹10 lakh, counted by month. SFT: ₹10 lakh or more, counted by year.
Layout: as s247. CTR card lines: "cash · more than ₹10 lakh" (50px) / "महीने के हिसाब से" (40px). SFT card: "₹10 lakh or more" / "साल के हिसाब से" (Hindi line lands in s249).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | CTR card on |
| 0.64 | — | — | fade "cash · more than ₹10 lakh" on "₹10"; highlight "more than" (words) at 1.74 |
| 2.68 | — | — | fade "महीने के हिसाब से" on "महीने" |
| 4.58 | — | — | slide #card-sft up on "SFT"; fade label "Income-tax" at 5.60 |
| 7.44 | — | — | fade "₹10 lakh or more" on "₹10"; highlight "or more" at 8.34 |

## s249
Continues: s248
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Different conditions, different periods.
Layout: as s248. Sand bar: "शर्तें अलग, अवधि अलग" (amber 48px), with "more than / or more · month / year" in English grey above it (40px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade "साल के हिसाब से" on SFT card on "साल" |
| 1.68 | — | — | slide #remember-bar up on "शर्तें"; fade English line |
| 2.96 | — | — | underline "अवधि अलग" on "अवधि"; hold to cut |

## s250
Continues: no
Section label: RECAP
In: fade 0.5 · Framing: wide, static
Idea: Recap of Parts 9 and 10 opens; row 1: DREAM biometric transactions in a BO.
Component: recap-card — title "Part 9 और 10", seal "4"; four rows: "DREAM · biometric" / "BO में biometric लेनदेन"; "Form 97 · Form 98" / "declaration · statement"; "Form 121" / "15G और 15H की जगह"; "Form 165 · SFT" / "सालाना statement". Row 1 gets a three-chip strip under it (s251).
Layout: envelope x 140–1780, y 150–1010; flap 150–330; row1 340–520, chip strip 525–600, row2 610–740, row3 750–870, row4 880–1000; pills at x 1300–1740. `phone-fingerprint` (scale 0.35) at row1 left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title + seal on |
| 4.59 | — | — | pulse seal on "दोहरा" |
| 5.78 | — | — | fade row1 term + phone on "BO"; highlight "DREAM" at 6.59 |
| 7.26 | — | — | draw green tick #tk1 on "biometric" |

## s251
Continues: s250
Section label: RECAP
In: cut · Framing: wide, static
Idea: Per account per day: deposit up to ₹50,000, POSA withdrawal up to ₹20,000; joint and minor-type accounts are out.
Layout: as s250. Row1 pills: "जमा ₹50,000" and "निकासी ₹20,000" (yellow pills, x 1060–1360 and 1400–1740). Chip strip (y 525–600): slate chip "Joint ✕", slate chip "minor-type ✕", then two more slots for s252.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope holds; grey "एक खाता · एक दिन" under row1 Hindi on "एक दिन" (1.11) |
| 2.12 | — | — | pop pill "जमा ₹50,000" on "जमा" (number readable at 3.14) |
| 4.28 | — | — | pop pill "निकासी ₹20,000" on "POSA निकासी" |
| 6.92 | — | — | pop slate chip "Joint" on "Joint"; pop "minor-type" at 7.78 |
| 9.00 | — | — | draw slate crosses on both on "बाहर" |

## s252
Continues: s251
Section label: RECAP
In: cut · Framing: wide, static
Idea: Without authentication only that BO's accounts; no linked mobile, no DREAM; Form 97 declaration, Form 98 statement by 31 Oct and 30 Apr.
Layout: as s251. Chip strip adds grey chips "बिना authentication: सिर्फ उसी BO" and "mobile नहीं → DREAM नहीं". Row2 pills: "31 Oct" and "30 Apr".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | holds |
| 0.89 | — | — | pop chip "बिना authentication: सिर्फ उसी BO" on "authentication" |
| 4.26 | — | — | pop chip "mobile नहीं → DREAM नहीं" on "Mobile" |
| 7.76 | — | — | fade row2 on "Form 97"; highlight "declaration" at 8.54 |
| 9.89 | — | — | highlight "statement" on "Form 98"; draw tick #tk2 at 11.47 |
| 12.38 | — | — | pop pill "31 Oct" on "31 October"; pop "30 Apr" at 14.28 |

## s253
Continues: s252
Section label: RECAP
In: cut · Framing: wide, static
Idea: Form 121 replaces Forms 15G and 15H; Form 165 SFT by 31 May.
Layout: as s252. Row3 pill "15G · 15H" (slate strike) ; row4 pill "31 May".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade row3 on "Form 121" |
| 1.76 | — | — | pop pill "15G · 15H" on "Forms 15G" |
| 4.60 | — | — | strike pill (slate) on "जगह"; draw tick #tk3 |
| 5.30 | — | — | fade row4 on "Form 165"; highlight "SFT" at 6.97 |
| 7.78 | — | — | pop pill "31 May" on "31 May"; draw tick #tk4 at 9.16 |

## s254
Continues: no
Section label: PART 11 · RECORDS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 11 opens; a record must let a transaction be rebuilt later: nature, amount, date, parties.
Component: chapter-title — "PART 11 · भाग 11", "Part 11 of 12"; English "Preserving records", Hindi "Records कितने साल रखने हैं"; stamp icon `record-box-file`, value "11".
Layout: sub-shots `#title` until 4.84, then `#four`: heading "Record · बाद में लेनदेन फिर से समझा जा सके" (red 48px, y 220); four perforated white stamp tiles 360×360 at x 140, 560, 980, 1400, y 380: "Nature" / "प्रकार", "Amount" / "रकम", "Date" / "तारीख", "Parties" / "पक्ष" (English 56px bold, Hindi 44px), each with a small ink icon (tag, ₹, calendar, two figures).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[4.84,'#four']]; stamp + kicker on; title words |
| 3.66 | — | — | underline Hindi title on "समझा" |
| 4.84 | — | — | cut: heading on |
| 6.46 | — | — | pop tiles on "प्रकार", "रकम" 7.58, "तारीख" 8.54, "पक्ष" 9.64 |

## s255
Continues: no
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Seven kinds of records, kept properly and linked to the account.
Photo: ledger-cash-book-open — paper cut-out, white border, tilt −2°, x 110–650, y 220–700, caption "Long Book / ledger", credit; else draw `invoice-sheet` there.
Layout: strip at top x 700–1800, y 170–240: "Nature · Amount · Date · Parties" (grey 40px). Right white card x 700–1800, y 260–960, two columns of record-box-file tags (`record-box-file`, scale 0.3 icon + label 44px): left 4 "Long Book", "Ledger", "Specimen Signature Book", "BO journals"; right 3 "List of Transactions", "BO Daily Account", "Vouchers". Footer band x 110–1800, y 970–1030 too low — instead under the photo (y 760–940): sand chip "खाते से जुड़े हों" with a link icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip + empty card on; photo pop (0.3) |
| 0.72 | — | — | fade all 7 tags stagger 0.12 on "सात" |
| 4.58 | — | — | highlight "Long Book" on "Long"; "Ledger" 5.58; "Vouchers" 6.56 |
| 7.58 | — | — | slide #linked-chip up on "ठीक से"; underline "जुड़े" at 9.92 |

## s256
Continues: no
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: The Accounts Office keeps the account's records and gives the Central Government what it asks for; then the AML records table.
Layout: sub-shots. `#ao`: `office-building-icon` (scale 1.4, 480, 680) sign "Accounts Office" (+ "लेखा कार्यालय" under), with `record-box-file` ×2 beside it; ink arrow right to a red card x 1180–1780, y 300–860 "Central Government" (white 52px) holding three white chips "जानकारी", "documents", "सबूत". `#aml`: white table card x 120–1800, y 160–960; heading "AML के मुख्य records" (red 52px); columns "Record" (x 160) and "कितने साल" (x 1320); four empty row slots (y 280–440, 460–620, 640–800, 800–950).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#ao'],[9.11,'#aml']]; office + boxes on |
| 1.92 | — | — | pulse boxes on "records" |
| 3.56 | — | — | draw arrow; slide #govt from right on "Central Government" |
| 4.80 | — | — | pop chips on "जानकारी", "documents" 5.66, "सबूत" 6.62 |
| 9.11 | — | — | cut: table frame + heading on |
| 11.41 | — | — | pop row numbers 1–4 stagger on "चार lines" |

## s257
Continues: s256
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Row 1: Long Books and Lists of Transactions (hard or soft) — 5 years. Row 2 begins: ledger cards, account-opening forms with KYC documents, Specimen Signature Books.
Layout: as s256. Row text 44px English, grey 36px Hindi where needed. Row1: "Long Books · Lists of Transactions (hard or soft)" → value "5 years · 5 साल". Row2: "Ledger cards · Account-opening forms with CDD/KYC documents · Specimen Signature Books" (two lines).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds |
| 0.88 | — | — | reveal #r1-en on "Long Books"; fade "(hard or soft)" at 4.01 |
| 5.43 | — | — | pop #r1-val "5 years" on "5 साल" |
| 6.77 | — | — | reveal #r2-line1 on "Ledger cards"; reveal #r2-line2 on "account-opening" (9.25) |

## s258
Continues: s257
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Row 2 value: 5 years after account closure; row 3: closure vouchers, 5 years from closure; row 4: certificate purchase applications, 5 years after discharge.
Layout: as s257. Values right: row2 "5 years after closure" / "खाता बंद होने के बाद"; row3 "Account-closure vouchers" → "5 years from closure"; row4 "Certificate purchase applications with KYC/CDD documents" → "5 years after discharge". Start-point words in each value in amber.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 text holds |
| 1.81 | — | — | pop #r2-val on "5 साल"; fade Hindi start line at 0.93 "बंद" |
| 3.85 | — | — | reveal #r3-en on "Account-closure"; pop #r3-val at 6.07 "5 साल" |
| 7.14 | — | — | reveal #r4-en on "KYC documents"; fade line 2 at 8.73 |
| 11.62 | — | — | fade "after discharge" (value slot, amber) on "discharge" |
| 13.31 | — | — | pop "5 years" in #r4-val on "5 साल"; hold |

## s259
Continues: s258
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: What matters is where the count starts: the account-opening form is not destroyed 5 years after opening.
Layout: as s258; rows 1, 3, 4 color to grey. Column header "कितने साल" gains "· कब से" (amber). Slate chip under row 2's value x 1180–1780, y 870–950: "खुलने के 5 साल बाद".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | full table holds (last row + 2 s) |
| 1.64 | — | — | fade "· कब से" on "गिनती"; underline it at 2.52 "कहाँ" |
| 3.82 | — | — | rows 1, 3, 4 color grey; highlight row 2 on "Account-opening" |
| 5.40 | — | — | pop slate chip on "खुलने" |
| 7.38 | — | — | strike it (slate) on "नष्ट नहीं" |

## s260
Continues: s259
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: The form's 5 years run from closure; the certificate application's 5 years run from discharge.
Layout: as s259.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds; row 2 highlighted |
| 1.36 | — | — | highlight "after closure" (words) in #r2-val on "खाता बंद" |
| 4.46 | — | — | color row 4 back to ink; row 2 to grey, on "Certificate" |
| 7.50 | — | — | highlight "after discharge" (words) in #r4-val on "discharge"; hold |

## s261
Continues: no
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: CPC scanning forms are a separate record: under POSB CBS Manual Rule 53, physical KYC forms are kept 1 year after scanning and uploading.
Layout: heading "CPC के scanning forms · अलग record" (red 48px, y 210). Left red perforated stamp x 120–560, y 290–760: "Rule 53" (white 88px), "POSB CBS Manual" (white 40px). Right white card x 620–1800, y 290–960, two rows: row1 "CPC physical KYC forms" / value "1 year after scanning and uploading" ; row2 slot for s262. Small `consent-form-sheet` icon (scale 0.3) at each row's left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + card frame on |
| 2.06 | — | — | underline "अलग record" on "अलग" |
| 3.82 | — | — | stamp #stamp53 on "POSB"; pulse on "Rule 53" (6.06) |
| 7.64 | — | — | reveal #r1-en on "CPC"; fade "scanning और uploading के बाद" grey at 10.72 |
| 12.48 | — | — | pop #r1-val "1 साल" on "1 साल" |

## s262
Continues: s261
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Scanned images: 3 years, then shredding before the CPC in-charge and a destruction record; don't mix these up with the Accounts Office's account-opening form period.
Layout: as s261. Row2: "CPC scanned images" → "3 साल". Under the stamp (x 120–560, y 790–960): sand chip "CPC in-charge के सामने shredding + record". Card bottom band x 620–1800, y 800–950: two chips "CPC: 1 साल / 3 साल" and "Account-opening form: बंद होने के 5 साल बाद" with an ink "≠" between.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | reveal #r2-en on "scanned" (0.42) |
| 1.60 | — | — | pop #r2-val "3 साल" |
| 3.24 | — | — | slide #shred-chip up on "CPC in-charge"; fade "+ record" at 7.36 |
| 9.52 | — | — | fade the two band chips on "Accounts Office" |
| 13.26 | — | — | pop "≠" on "मत मिलाइए"; hold |

## s263
Continues: no
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Five special records from later orders; row 1: physical eKYC consent forms — permanent, guard file.
Layout: white table card x 120–1800, y 160–980; heading "बाद के orders के खास records · 5" (red 48px); five row slots 150 px (y 260–410 … 860–960+); left English name 44px, right value (x 1300) 48px bold. Row1: "Physical eKYC consent forms" → "हमेशा · guard file" (value in amber "Permanent").
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading on |
| 2.48 | — | — | pop row numbers 1–5 stagger 0.1 on "पाँच" |
| 4.46 | — | — | reveal #r1-en on "Physical" |
| 7.06 | — | — | pop #r1-val "Permanent · हमेशा" on "हमेशा" |
| 8.74 | — | — | fade "guard file" under it on "guard file" |

## s264
Continues: s263
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Row 2: scanned eKYC consent forms — 7 years from submission; row 3: DBT mandate forms — 10 years from submission.
Layout: as s263. Row2 "Scanned eKYC consent forms" → "7 साल · जमा होने से". Row3 "DBT mandate forms (post office)" → "10 साल · जमा होने से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | reveal #r2-en on "Scanned" |
| 2.64 | — | — | fade "जमा होने से" grey under value slot on "जमा" |
| 3.96 | — | — | pop #r2-val "7 साल" on "7" |
| 5.04 | — | — | row 1 color grey; reveal #r3-en on "Post office" |
| 8.92 | — | — | pop #r3-val "10 साल" on "10"; grey "जमा होने से" at 7.64 |

## s265
Continues: s264
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Row 4: Form 97 — 6 years from the end of the transaction's FY; row 5: Form 121 records — from the end of the tax year received.
Layout: as s264. Row4 "Form 97" → "6 साल · लेनदेन वाले FY के अंत से". Row5 "Form 121 records" → value lands in s266 ("7 साल · जिस tax year में मिले, उसके अंत से").
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | reveal #r4-en on "Form 97" |
| 1.44 | — | — | fade "लेनदेन वाले FY के अंत से" grey on "लेनदेन" |
| 3.58 | — | — | highlight "अंत से" (words) on "अंत" |
| 4.18 | — | — | pop #r4-val "6 साल" on "6" |
| 5.08 | — | — | rows 2–3 color grey; reveal #r5-en on "Form 121" |
| 7.86 | — | — | fade "जिस tax year में मिले" grey on "जिस" |

## s266
Continues: s265
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Form 121 records: 7 years from the end of that tax year; at day's end eKYC consent forms go in a separate bundle to CBS-CPC.
Layout: sub-shots `#special` (as s265) until 3.75, then `#bundle`: three stacked `consent-form-sheet` (scale 0.8, 520, 620) with a red tie band "eKYC consent forms"; ink arrow right; `office-building-icon` (scale 1.3, 1400, 660) sign "CBS-CPC"; small grey label above the stack "दिन के अंत में · अलग bundle".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#special'],[3.75,'#bundle']]; fade "उसके अंत से" on "उसके" |
| 1.14 | — | — | pop #r5-val "7 साल" on "7" |
| 3.75 | — | — | cut: stack + grey label "दिन के अंत में · अलग bundle" on |
| 6.09 | — | — | draw tie band on "bundle" |
| 7.05 | — | — | draw arrow; pop #cpc on "CBS-CPC" |

## s267
Continues: s266
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: CPC scans signature and photo the same day and links them to the CIF; then a Form 97 example begins.
Layout: sub-shots `#bundle` (as s266, plus under the CPC building two chips "signature scan", "photo scan", and a white tag "CIF" at 1700, 460 with an ink link line) until 6.97, then `#ex97`: heading "Form 97 · example" (red 52px, y 220); white timeline card x 120–1800, y 320–900, cream track y 560–600 with three empty marker slots at x 360, 960, 1560.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#bundle'],[6.97,'#ex97']] |
| 1.74 | — | — | fade grey "उसी दिन" on "दिन ही" |
| 2.18 | — | — | pop chip "signature scan" on "signature"; "photo scan" at 3.02 |
| 4.92 | — | — | pop #cif tag + draw link on "CIF" |
| 6.97 | — | — | cut: heading + track on |

## s268
Continues: s267
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Worked example, line by line: "24 Oct 2026 → FY ends 31 Mar 2027 → keep till 31 Mar 2033".
Layout: as s267. Markers: m1 "24 Oct 2026" (ink, 56px bold) + "लेनदेन"; m2 "31 Mar 2027" + "FY ख़त्म"; m3 "31 Mar 2033" in a green pill + "record तक"; ink arrows between; bracket over m2→m3 "6 साल" (amber).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | track holds; fade "लेनदेन" label at m1 |
| 0.86 | — | — | pop #m1 date on "24 October 2026" |
| 3.78 | — | — | draw #arrow1 on "financial year" |
| 4.82 | — | — | pop #m2 date on "31 March 2027"; fade "FY ख़त्म" at 7.32 |
| 8.40 | — | — | draw bracket + fade "6 साल" on "6 साल" |
| 10.44 | — | — | draw #arrow2; pop #m3 green pill on "31 March 2033" |

## s269
Continues: s268
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Counting 6 years from the transaction date (24 Oct 2032) is wrong; and the CPC 1-year rule doesn't apply to the eKYC consent form.
Layout: sub-shots `#ex97` (as s268, plus a slate chip under m1 x 200–720, y 760–860: "24 Oct 2032") until 4.57, then `#consent`: `consent-form-sheet` (scale 1.3, 460, 600) red band "eKYC consent form"; right a slate chip x 900–1760, y 300–420: "CPC · 1 साल नियम"; two row slots below for s270.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#ex97'],[4.57,'#consent']] |
| 0.82 | — | — | pop slate chip "24 Oct 2032" on "तारीख" |
| 2.98 | — | — | strike it (slate) + slate cross on "गलत" |
| 4.57 | — | — | cut: consent form on |
| 7.45 | — | — | pop #cpc-rule chip on "CPC" |
| 10.09 | — | — | strike it (slate) on "मत लगाइए" |

## s270
Continues: s269
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Its physical form is kept for ever, the digital copy 7 years; then the office records table (seven lines) arrives.
Layout: sub-shots `#consent` (as s269, rows: "Physical form → हमेशा" (amber) at y 500–620, "Digital copy → 7 साल" at y 660–780) until 5.26, then `#office`: white card x 120–1800, y 160–980, heading "Office records · 7 lines" (red 48px); three group columns x 140–640, 680–1220, 1260–1780, headers (red bands) "SB branch", "Passbooks", "SBCO"; rows 44px English (2 lines max) with value at right of each row in bold: SB branch: "Special error book — 3 years". Passbooks: "Register of undeliverable passbooks — 2 years after all go to SBCO"; "Stock register of passbooks — 18 months"; "SB slip (SB-27) — 18 months". SBCO: "Vouchers with consolidation — 5 years"; "Statistical register; interest grand summary — 3 years"; "Interest/Balance Adjustment Register — Permanent".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#consent'],[5.26,'#office']] |
| 0.54 | — | — | fade row "Physical form → हमेशा" on "physical" |
| 2.60 | — | — | fade row "Digital copy → 7 साल" on "digital"; pulse "7 साल" at 3.70 |
| 5.26 | — | — | cut: card + heading on |
| 8.82 | — | — | fade column headers and all 7 rows (stagger 0.08) on "screen पर" |

## s271
Continues: s270
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Three groups — SB branch, passbooks, SBCO; remember two: stock register of passbooks and SB-27 slip.
Layout: as s270.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | full table holds |
| 0.96 | — | — | pulse header "SB branch" on "SB branch"; "Passbooks" 2.68; "SBCO" 3.92 |
| 5.78 | — | — | all rows except stock register and SB-27 color grey on "दो याद" |
| 6.92 | — | — | highlight "Stock register of passbooks" on "Passbooks का stock register" |
| 9.50 | — | — | highlight "SB slip (SB-27)" on "SB-27" |

## s272
Continues: s271
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: Both are 18 months; next, the SBCO Interest/Balance Adjustment Register.
Layout: as s271.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two rows highlighted |
| 0.50 | — | — | color both "18 months" values to amber + pulse on "18 महीने" |
| 1.94 | — | — | color "Interest/Balance Adjustment Register" back to ink; highlight it on "SBCO" (3.22 "Interest") |

## s273
Continues: s272
Section label: PART 11 · RECORDS
In: cut · Framing: wide, static
Idea: That register is kept for ever; office-record periods are separate from AML periods.
Layout: as s272. Amber-bordered sand band inside the card bottom x 160–1760, y 890–970: "Office records की अवधियाँ ≠ AML records की अवधियाँ" (44px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp a small red postmark "हमेशा" beside "Permanent" on "हमेशा" |
| 1.94 | — | — | slide #band up on "ये office records" |
| 6.12 | — | — | underline "≠" on "अलग"; hold to the cut |
## s274
Continues: no
Section label: PART 12 · IPPB AND FEES
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 12 opens; a scheme can set its own holder arrangement — PM CARES for Children Scheme 2021.
Component: chapter-title — "PART 12 · भाग 12", title "Special arrangements, IPPB and service fees", Hindi "खास व्यवस्थाएँ, IPPB और service fees", dots "Part 12 of 12 · भाग 12 / 12", stamp icon passbook + ₹, value "12".
Sub-shots: #title 0.00 · #pmcares 3.96.
Layout (#pmcares): left red perforated stamp card #scheme (x 120–820, y 220–900): "PM CARES for Children Scheme 2021" white Inter 64 bold over 3 lines, Hindi "scheme की अपनी व्यवस्था" pale yellow 40. Right white card #cond (x 900–1800, y 220–900) heading "कब?" red 48; row #c1 (y 330): "1 · Qualifying घटना की तारीख पर beneficiary 18 से कम" Hindi 42.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title on; draw underline under Hindi title |
| 2.00 | — | — | draw stamp icon on "खास" |
| 3.96 | — | — | shot #pmcares: #scheme on, #cond frame on |
| 4.74 | — | — | words title lines on "PM CARES" |
| 8.40 | — | — | slide #c1 from left on "Qualifying"; highlight "18 से कम" at 11.20 |

## s275
Continues: s274
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Still under 18 at opening → the District Magistrate is joint holder and operates as guardian.
Layout: same cards. #c2 (y 450): "2 · खाता खुलते समय भी 18 से कम". Result box #dm (x 940–1760, y 580–860, envelope #f3ead6): office-building-icon (x 1000, scale 0.6) + "District Magistrate" Inter 52 bold, Hindi "ज़िला मजिस्ट्रेट" 38 grey; chips "joint account holder" and "guardian".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried cards; slide #c2 from left on "और" |
| 1.72 | — | — | highlight "18 से कम" in #c2 |
| 4.20 | — | — | pop #dm with building icon on "District" |
| 5.62 | — | — | fade chip "joint account holder" on "joint" |
| 8.14 | — | — | fade chip "guardian" on "guardian" |
| 10.44 | — | — | #c1/#c2/#dm color to grey #6f6a63 on "खाता खुलने" (next branch) |

## s276
Continues: s275
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Turned 18 by opening → single account; this rule is only this scheme's; an ordinary minor account doesn't become joint with a relative.
Layout: green pill #single (x 940–1760, y 580) replaces greyed result area beneath: "18 पूरे → single खाता". Sand band #only (x 120–1800, y 920–1000): "सिर्फ इसी scheme का नियम". Slate line #wrong on #cond (y 740): "minor का ordinary खाता + रिश्तेदार = joint" .
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried (greyed #dm) |
| 0.36 | — | — | #dm out; pop #single (green) on "single" |
| 2.36 | — | — | reveal #only from left on "इसी"; highlight "सिर्फ" |
| 4.72 | — | — | fade #wrong on "minor" |
| 8.88 | — | — | strike #wrong (slate) + slate cross on "नहीं" |

## s277
Continues: no
Section label: PART 12 · IPPB AND FEES
In: fade 0.4 · Framing: wide, static
Idea: POSA and the IPPB savings account are separate products that can be linked.
Component: compare-cards — two cards: left red band "POSA" / "Post Office Savings Account" / Hindi "डाकघर बचत खाता"; right yellow band "IPPB" / "India Post Payments Bank savings account" / Hindi "इंडिया पोस्ट पेमेंट्स बैंक का बचत खाता"; drop facts; centre disc "≠" instead of VS.
Layout: cards x 120–900 and 1020–1800, y 220–760; link chain #link (ink, x 900–1020, y 480) drawn later; takeaway #t (y 860): "अलग products · link हो सकते हैं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "अब IPPB" red 56 top; both card frames on |
| 1.74 | — | — | words left name on "POSA" |
| 3.60 | — | — | words right name on "India" |
| 6.62 | — | — | pop "≠" disc on "अलग" |
| 8.66 | — | — | draw #link over the disc area; fade #t on "link" |

## s278
Continues: s277
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Linking doesn't merge eligibility, KYC or charges; then the IPPB four-accounts table arrives.
Sub-shots: #compare 0.00 · #ippb 6.10.
Layout (#compare): three slate chips under the cards (y 820): "पात्रता", "KYC", "charges", each "≠". (#ippb): white table (x 100–1820, y 200–980), title "IPPB के चार खाते" red 52; 4 rows, names left (Inter 48 bold, x 140): #r1 "Premium Savings", #r2 "Regular Savings", #r3 "Basic Savings", #r4 "DigiSmart"; detail column x 760–1780 empty for now.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried cards + link |
| 1.72 | — | — | pop chip "पात्रता ≠" |
| 2.76 | — | — | pop chip "KYC ≠" |
| 3.64 | — | — | pop chip "charges ≠"; underline "एक नहीं" at 4.80 |
| 6.10 | — | — | shot #ippb: table frame + title on "IPPB" |
| 7.24 | — | — | fade row names #r1–#r4 stagger 0.15 on "चार" |

## s279
Continues: s278
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Premium — above 10 years, required KYC; Regular — above 10 years too.
Layout: same table; details (Hindi 40, terms in English): #d1 "10 साल से ऊपर · ज़रूरी KYC"; #d2a "10 साल से ऊपर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried table; highlight row #r1 (soft band) on "Premium" |
| 1.40 | — | — | reveal #d1 part "10 साल से ऊपर" on "10" |
| 4.90 | — | — | reveal "· ज़रूरी KYC" on "KYC" |
| 6.40 | — | — | band moves: #r1 back to plain, highlight #r2 on "Regular" |
| 7.74 | — | — | reveal #d2a on "10" |

## s280
Continues: s279
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Regular — valid KYC documents, no joint; Basic — Aadhaar-based paperless, also a non-eKYC route.
Layout: #d2b "· valid KYC documents" then slate "joint नहीं" with slate cross; #d3 "Aadhaar से paperless · non-eKYC रास्ता भी".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried; reveal #d2b on "valid" |
| 2.40 | — | — | fade slate "joint नहीं" + cross on "joint" |
| 3.54 | — | — | band to #r3 on "Basic" |
| 4.84 | — | — | reveal "Aadhaar से paperless" on "Aadhaar" |
| 7.64 | — | — | reveal "· non-eKYC रास्ता भी" on "non-eKYC" |

## s281
Continues: s280
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: DigiSmart — 18+, valid Aadhaar and PAN, Aadhaar-linked mobile; opened through the IPPB mobile app.
Photo: mobile-payment-app (cut-out, white border, tilt −2°, credit) in #app; else draw phone-fingerprint.
Sub-shots: #ippb 0.00 · #digi 8.58.
Layout: #d4 "18+ · Aadhaar + PAN · Aadhaar से जुड़ा mobile". (#digi): left #app (x 140–720, y 220–960); right red stamp card #dname (x 820–1780, y 220–480) "DigiSmart" Inter 80 white, Hindi "IPPB की mobile application से" pale yellow 40.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried table; band to #r4 on "DigiSmart" |
| 1.26 | — | — | reveal "18+" on "18" |
| 3.20 | — | — | reveal "· Aadhaar + PAN" on "valid" |
| 5.96 | — | — | reveal "· Aadhaar से जुड़ा mobile" |
| 8.58 | — | — | shot #digi: #dname on; slide #app from left on "IPPB" |
| 10.16 | — | — | underline "mobile application" |

## s282
Continues: s281
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: DigiSmart needs biometric verification within 12 months, at an IPPB banking outlet or a post office.
Layout: keep #app and #dname. White card #bio (x 820–1780, y 520–960): track line "खुलना → 12 महीने" with biometric-scanner (scale 0.5, x 1600, y 700); two place chips under: office-building-icon "IPPB banking outlet", office-building-icon "post office".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried photo + name |
| 1.22 | — | — | fade #bio; grow track from left on "खुलने" |
| 2.10 | — | — | pop "12 महीने के अंदर" label on "12" |
| 3.62 | — | — | pop biometric-scanner + "biometric verification" on "biometric" |
| 6.48 | — | — | slide chip "IPPB banking outlet" on "IPPB" |
| 9.00 | — | — | slide chip "post office" on "post" |

## s283
Continues: s282
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Not done → account closed on bank terms, closure charge ₹150 + GST; after full KYC it can become Premium.
Layout: #bio chips fade grey; slate row #close (in #bio, y 780): "न हो → खाता बंद" slate cross; pill "₹150 + GST" (envelope fill, ink 52). Inside #dname, under its Hindi line (y 440), a yellow-outlined chip #prem: "Full KYC → Premium", with a short yellow arrow #up.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried; fade #close on "न"; slate cross on "बंद" (2.82) |
| 4.02 | — | — | pop pill "₹150" on "charge" |
| 5.86 | — | — | fade "+ GST" in pill on "ऊपर" |
| 7.44 | — | — | draw #up and pop #prem "Full KYC → Premium" on "Full"; highlight "Premium" at 9.50 |

## s284
Continues: s283
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: POSA linkage also after full KYC; this 12 months is the bank's rule, separate from POSB's Aadhaar 6 months and PAN 2 months.
Sub-shots: #digi 0.00 · #rules 3.84.
Layout (#rules): two cards: left yellow-banded "IPPB · bank का नियम" with big "12 महीने" (biometric); right red-banded "POSB" with two rows "Aadhaar · 6 महीने", "PAN · 2 महीने" (x 120–900 / 1020–1800, y 240–820); "≠" disc between.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried; pop chip "POSA linkage · KYC के बाद" under #prem on "POSA" |
| 3.84 | — | — | shot #rules: left card on |
| 4.40 | — | — | pop "12 महीने" on "12" |
| 6.64 | — | — | right card frame on "POSB" |
| 7.80 | — | — | slide row "Aadhaar · 6 महीने" on "Aadhaar" |
| 10.12 | — | — | slide row "PAN · 2 महीने" on "PAN" |

## s285
Continues: s284
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Separate rules; now service fees from General Rules Rule 23 and Schedule II, tax extra.
Sub-shots: #rules 0.00 · #fees 1.57.
Layout (#fees): white document card #src (x 120–1800, y 200–560): "Service fees" red 60; "GSP General Rules 2018 · Rule 23 · Schedule II" Georgia 48; red round postmark "RULE 23". Sand chip #tax (x 120–1000, y 640): "Tax अलग से, charges के ऊपर" with small note "जब तक नियम अलग न कहे" grey 36.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried; pop "≠" pulse on "अलग" |
| 1.57 | — | — | shot #fees: #src card on, title type on "service" |
| 2.91 | — | — | reveal source line on "General" |
| 5.35 | — | — | stamp postmark on "Schedule" |
| 6.43 | — | — | slide #tax from left on "Tax"; fade grey note at 9.91 |

## s286
Continues: s285
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Eight lines in the fees table, in three groups.
Layout: #src shrinks into a header strip (new element #fhead, y 180–250: "Schedule II fees · tax extra · Source: GSP General Rules 2018, Rule 23"); three column cards #gA #gB #gC (x 100–660, 680–1240, 1260–1820; y 280–980), red header bands: "Passbook · statement" / Hindi "पासबुक और विवरण"; "खाते के काम"; "Cheque". Rows come later.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #src, #tax out; fade #fhead |
| 1.06 | — | — | fade three column frames on "screen" |
| 2.40 | — | — | pop header bands stagger 0.3 on "तीन" |

## s287
Continues: s286
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Group 1 rows; exam figures: duplicate passbook ₹50, statement or deposit receipt ₹20 each.
Layout: #gA rows (English 40 bold, value Inter 60 red right): #a1 "Duplicate passbook · ₹50"; #a2 "Statement / deposit receipt · ₹20 each"; #a3 "Passbook for lost/mutilated certificate · ₹10 per registration" (grey). #gB, #gC row texts fade in grey: "Transfer · ₹100", "Pledging · ₹100", "Nomination change/cancel · no fee"; "Cheque leaves · 10 free, then ₹2/leaf", "Dishonour · ₹100".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade all 8 rows, grey (so the full table is readable) |
| 5.26 | — | — | #a1 color ink, pop "₹50" on "duplicate"; highlight "₹50" at 6.96 |
| 8.16 | — | — | #a2 color ink on "statement" |
| 10.36 | — | — | highlight "₹20" on "₹20" |

## s288
Continues: s287
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Transfer and pledging ₹100 each; cheque leaves: first 10 free per calendar year, then ₹2 a leaf; calendar year, not financial year.
Layout: same columns; cheque-leaf (scale 0.4) icon top of #gC; note #cal under #gC row: "Calendar year ✓ · financial year ✗" (green tick / slate strike).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #gA rows to grey; Transfer row color ink |
| 0.94 | — | — | Pledging row color ink |
| 2.46 | — | — | highlight both "₹100" |
| 3.12 | — | — | #gB to grey; cheque row color ink; pop cheque-leaf |
| 6.24 | — | — | highlight "10 free" |
| 7.48 | — | — | highlight "₹2/leaf" |
| 9.12 | — | — | fade #cal "Calendar year" green tick; strike "financial year" slate at 10.34 |

## s289
Continues: s288
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: A free personalised cheque book still pays for leaves after 10; changing or cancelling nomination has no fee from 2 April 2025.
Layout: cheque-book (scale 0.35) beside cheque-leaf in #gC with grey note "free पहुँचे, फिर भी 10 के बाद charge"; nomination row in #gB gets a postmark "2 April 2025 से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop cheque-book on "Personalised" |
| 2.64 | — | — | fade note; underline "10 के बाद" at 3.32 |
| 6.14 | — | — | #gC to grey; nomination row color ink on "nomination" |
| 8.44 | — | — | stamp postmark "2 April 2025 से" on "2" |
| 11.04 | — | — | highlight "no fee" on "कोई fee" |

## s290
Continues: no
Section label: PART 12 · IPPB AND FEES
In: fade 0.4 · Framing: wide, static
Idea: A forms trap begins with GSPR Form 10; all five forms on one card.
Layout: red banner #trap (x 100–1820, y 170–290) with yellow triangle and "Forms का trap" white 52. White list card (x 100–1820, y 320–980), 5 rows (term Inter 48 bold left x 160, Hindi meaning 40 right x 760): #f1 "GSPR Form 1" · "खाता खोलना"; #f5 "GSPR Form 5" · "transfer का application"; #f10 "GSPR Form 10" · "nomination बनाना, बदलना, रद्द"; #f12 "GSPR Form 12" · "संचालन का अधिकार (शारीरिक अक्षमता)"; #fsb "SB-10(b)" · "department का transfer form". Meanings hidden till spoken.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card frame + 5 form names (grey) on |
| 1.34 | — | — | slide #trap from up on "trap"; draw triangle |
| 2.48 | — | — | #f10 name color ink + soft band on "GSPR" |

## s291
Continues: s290
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Form 10 = nomination; Form 5 = transfer application; SB-10(b) = departmental transfer form.
Layout: same card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | reveal #f10 meaning on "nomination" |
| 2.98 | — | — | band to #f5; name ink, reveal meaning on "GSPR" |
| 8.06 | — | — | band to #fsb; name ink on "SB-10(b)" |
| 10.08 | — | — | reveal #fsb meaning on "department" |
| 11.00 | — | — | fade #f1, #f12 meanings in grey (rest of the list readable) |

## s292
Continues: s291
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Both carry "10" — Form 10 is nomination, SB-10(b) is transfer; from 4 May 2026 nominees via Internet Banking.
Sub-shots: #forms 0.00 · #net 7.04.
Layout (#net): system-screen-icon (scale 1.6, x 960, y 620) screen text "Nominee जोड़ें · बदलें · हटाएँ" Hindi 40 (lines appear); postmark #d (x 1500, y 300) "4 May 2026 से"; label "Internet Banking" Inter 52 top (y 220).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried; highlight "10" in #f10 and in #fsb (one band each) |
| 2.14 | — | — | pulse #f10 on "Form 10" |
| 4.48 | — | — | pulse #fsb on "SB-10(b)" |
| 7.04 | — | — | shot #net: monitor on; stamp #d on "4" |
| 10.82 | — | — | type "Internet Banking" on "Internet" |
| 12.30 | — | — | fade "Nominee जोड़ें" on "nominee" |

## s293
Continues: s292
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Online nominations are as valid as physical-form ones, per system records; then the SB Orders list.
Sub-shots: #net 0.00 · #sbo 8.79.
Layout (#net): consent-form-sheet (scale 0.7, x 420) + "=" + monitor; green tick on "बराबर मान्य". (#sbo): red stamp card centre (x 560–1360, y 300–780): "SB Orders" Inter 80 white, Hindi "इस topic के" pale yellow 44.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade "बदलें" + "हटाएँ" on "बदल"/"हटा" (0.88) |
| 2.98 | — | — | monitor moves right (move by [300,0]); pop consent-form-sheet "physical form" label |
| 5.28 | — | — | pop "=" + green tick on "बराबर" |
| 6.64 | — | — | fade grey line "system records के अनुसार" |
| 8.79 | — | — | shot #sbo: stamp card on; words "SB Orders" on "SB" |

## s294
Continues: s293
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Fourteen SB Orders in one table (13 rows, 07 and 07A share one); start with the six from 2019–2022.
Layout: replaces stamp: white table card (x 90–1830, y 170–1000), two columns. Left (x 120–940): group "2019–2022" grey caps then rows #o1 "06/2019 · KYC forms का preservation (Circle CPC)", #o2 "28/2020 · Aadhaar seeding (form)", #o3 "29/2020 · Aadhaar seeding (SB-7, SB-103)", #o4 "01/2022 · PAN और mobile CIF में", #o5 "02/2022 · online PAN verification", #o6 "17/2022 · fraud prevention"; group "2023" #o7 "12/2023 · KYC, AML, CFT Master Circular". Right (x 980–1800): "2024" #o8 "02/2024 · revised PAN verification"; "2025" #o9 "01/2025 · paperless KYC, biometric", #o10 "07/2025, 07A/2025 · eKYC: MIS, TD, KVP, NSC; RD, PPF", #o11 "11/2025 · खाताधारकों की term"; "2026" #o12 "02/2026 · tax forms", #o13 "03/2026 · voucher-free निकासी सीमा", #o14 "06/2026 · BO में eKYC". Order no. Inter 44 bold red; subject 36 (two-line max). All rows grey at first.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp out; table frame on, all 13 rows fade in grey, stagger 0.05 |
| 2.48 | — | — | group "2019–2022" label color ink + soft band on "2019" |
| 4.96 | — | — | #o1–#o6 order numbers color red on "छह" |

## s295
Continues: s294
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: KYC-form preservation, Aadhaar seeding, PAN; 12/2023 is the KYC-AML-CFT Master Circular.
Layout: same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #o1 subject color ink on "KYC" |
| 2.78 | — | — | #o2, #o3 subjects ink on "Aadhaar" |
| 4.28 | — | — | #o4–#o6 subjects ink on "PAN" |
| 4.74 | — | — | #o1–#o6 back to grey; #o7 row ink on "2023" |
| 9.44 | — | — | highlight "Master Circular" on "master" |

## s296
Continues: s295
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: 2024: one on PAN verification; 2025: three — eKYC, then eKYC in other schemes…
Layout: same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #o7 to grey; #o8 row ink on "2024" |
| 1.94 | — | — | soft band on #o8 subject on "PAN" |
| 3.64 | — | — | #o8 to grey; group "2025" label ink on "2025" |
| 5.22 | — | — | #o9 row ink on "eKYC" |
| 8.24 | — | — | #o10 row ink on "eKYC" |

## s297
Continues: s296
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: …and the account-holder term; 2026: tax forms, voucher limit, BO eKYC. Whole table holds to the cut.
Layout: same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #o11 row ink on "खाताधारकों" |
| 3.02 | — | — | #o9–#o11 to grey; group "2026" ink on "2026" |
| 4.36 | — | — | #o12 ink on "tax" |
| 5.70 | — | — | #o13 ink on "voucher" |
| 7.58 | — | — | #o14 ink on "BO"; all rows color ink at 8.60 (table readable whole till cut) |

## s298
Continues: no
Section label: PART 12 · IPPB AND FEES
In: fade 0.4 · Framing: wide, static
Idea: The whole order at once: eligibility and right account type, then owner and operator identity, KYC and PAN.
Component: mail-flow — 5 numbered round stops (icons): 1 person-icons #group "पात्रता · सही खाता-type"; 2 id-card "owner + operator की पहचान · KYC · PAN"; 3 magnifying-glass over rupee "risk · source of funds · paper या eKYC"; 4 rupee-note-stack + padlock-icon "लेनदेन पर नज़र · गोपनीय reports"; 5 record-box-file "हर record अपनी अवधि तक" (yellow). Drop bottom note.
Layout: title "पूरा क्रम" red 56 (y 200); stops along y 520, x 220/580/940/1300/1660, r 110; labels Hindi 36 beneath (2 lines).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + 5 empty stop rings on |
| 2.32 | — | — | pop stop 1 icon on "पहले"; fade label |
| 5.48 | — | — | draw arrow 1→2; pop stop 2 on "फिर" |
| 8.22 | — | — | highlight "KYC · PAN" in label 2 |

## s299
Continues: s298
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Then risk, source of funds and paper or eKYC; while running, transaction monitoring and confidential reports.
Layout: same route.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw arrow 2→3; pop stop 3 on "फिर" |
| 2.58 | — | — | fade "paper या eKYC" line in label 3 |
| 5.30 | — | — | draw arrow 3→4; pop stop 4 on "खाता" |
| 8.36 | — | — | pop padlock in stop 4 on "गोपनीय" |

## s300
Continues: s299
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Every record for its period; then four limits — fee, KYC limit, AML limit, channel limit.
Sub-shots: #route 0.00 · #four 2.99.
Layout (#four): four white tiles 2×2 (x 140–940 / 980–1780, y 200–560 / 600–960), each a red top band and Hindi/English label big 52: #q1 "Fee", #q2 "KYC की सीमा", #q3 "AML की सीमा", #q4 "Channel की limit"; small grey "?" under each.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw arrow 4→5; pop stop 5 (yellow) on "हर" |
| 2.99 | — | — | shot #four: pop #q1 on "Fee" |
| 3.86 | — | — | pop #q2 on "KYC" |
| 5.70 | — | — | pop #q3 on "AML" |
| 7.49 | — | — | pop #q4 on "channel" |

## s301
Continues: s300
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Four different questions; e.g. the BO ₹20,000 biometric limit doesn't decide a suspicious transaction.
Layout: same 2×2 tiles; on #q4 write "BO biometric · ₹20,000"; on #q3 write "संदिग्ध लेनदेन"; slate arrow #x from #q4 to #q3 with slate cross.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried; "?" marks swap to "अलग सवाल" chips on "अलग" (fade) |
| 3.15 | — | — | #q1, #q2 color grey; fade "BO biometric" in #q4 on "BO" |
| 4.29 | — | — | pop "₹20,000" in #q4 |
| 6.84 | — | — | fade "संदिग्ध लेनदेन" in #q3 |
| 8.36 | — | — | draw #x; slate cross on "नहीं" |

## s302
Continues: s301
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Paying a fee waives no document.
Layout: same 2×2 tiles. #q1 gets a "₹ fee" chip; consent-form-sheet (scale 0.4) appears in #q2 labelled "document"; line #nf inside #q1 under its label (Hindi 40): "fee देने से document माफ़".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #q3/#q4 to grey; #q1 color ink on "fee" |
| 1.55 | — | — | pop document sheet in #q2 on "document" |
| 1.86 | — | — | fade line "fee देने से document माफ़" in #q1 |
| 2.72 | — | — | strike "माफ़" slate on "नहीं" |

## s303
Continues: no
Section label: KEY POINTS
In: fade 0.5 · Framing: wide, static
Idea: Key points, card 1: eligibility from resident Indian citizen; Aadhaar is not proof of citizenship or domicile.
Component: recap-card — envelope flap "KEY POINTS · याद रखने वाली बातें", title red "पात्रता", seal "1"; rows: #k1 "Resident Indian citizen" / "भारत में रहने वाला भारतीय नागरिक", pill "पात्रता"; #k2 "Aadhaar" / "citizenship या domicile का proof नहीं" (slate pill "proof नहीं").
Layout: envelope card x 160–1760, y 180–990; rows 160 tall.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title on |
| 4.18 | — | — | slide #k1 from left on "पात्रता"; draw green tick at 6.68 |
| 7.36 | — | — | slide #k2 on "Aadhaar"; strike "proof" slate at 10.50 (no green tick) |

## s304
Continues: s303
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: NRI → till maturity, non-repatriation; citizenship lost → closed. Then card 2: Joint A all together, Joint B anyone alone.
Sub-shots: #card1 0.00 · #card2 7.42.
Layout: #k3 "NRI" / "maturity तक · non-repatriation"; #k4 "Citizenship गई" / "खाता बंद". (#card2): new envelope, title "Joint और guardian", seal "2"; rows #j1 "Joint A" / "सब मिलकर", #j2 "Joint B" / "कोई भी अकेले".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide #k3 on "NRI"; green tick at 3.34 |
| 4.64 | — | — | slide #k4; green tick at 6.96 |
| 7.42 | — | — | shot #card2; slide #j1 on "Joint"; tick at 9.10 |
| 10.00 | — | — | slide #j2; tick at 12.00 |

## s305
Continues: s304
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: POSA max 3 adults; a guardian account belongs to the minor; at 18, revised application with the opening guardian's attestation.
Layout: #j3 "POSA" / "maximum 3 adults", pill "3"; #j4 "Guardian account" / "जिसकी ओर से खुला, उसी का · 18 पर revised application + attestation".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide #j3 on "POSA"; pop pill "3" at 1.22; tick at 1.72 |
| 2.80 | — | — | slide #j4 on "Guardian" |
| 6.84 | — | — | highlight "18" on "18" |
| 10.86 | — | — | tick #j4 on "attestation" |

## s306
Continues: no
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: Card 3: Aadhaar pending → enrolment proof, Aadhaar in 6 months; utility bill up to 2 months old; new address proof in 3 months.
Component: recap-card — title "KYC और पता", seal "3"; rows #a1 "Aadhaar pending" / "enrolment proof", pill "6 महीने"; #a2 "Utility bill" / "2 महीने तक पुराना", pill "2 महीने"; #a3 "नए पते का proof", pill "3 महीने".
Layout: as s303.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + title on; slide #a1 on "Aadhaar" |
| 3.34 | — | — | pop pill "6 महीने"; tick at 4.32 |
| 5.20 | — | — | slide #a2 on "Utility"; tick at 7.00 |
| 7.88 | — | — | slide #a3 on "नए"; tick at 9.96 |

## s307
Continues: no
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: Card 4: PAN on three triggers — balance above ₹50,000, credits above ₹1 lakh a year, withdrawals above ₹10,000 a month.
Component: recap-card — title "PAN", seal "4"; rows #p1 "Balance" / "कभी भी", pill "₹50,000 से ऊपर"; #p2 "Credits" / "सालाना जमा", pill "₹1 lakh से ऊपर"; #p3 "Withdrawals" / "मासिक निकासी", pill "₹10,000 से ऊपर".
Layout: as s303, room for 5 rows.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + "PAN" title on |
| 2.40 | — | — | slide #p1 on "₹50,000"; tick at 3.62 |
| 4.38 | — | — | slide #p2 on "₹1 lakh"; tick at 8.59 |
| 9.58 | — | — | slide #p3 on "₹10,000"; tick at 10.66 |

## s308
Continues: s307
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: PAN within 2 months of the earliest; "existing" and "operative" are separate findings; then photos: paper process 2.
Sub-shots: #card4 0.00 · #card5 6.82.
Layout: #p4 "Earliest से" / "2 महीने में PAN", pill "2 महीने"; #p5 "Existing ≠ Operative" / "अलग findings". (#card5): envelope title "Counter और risk", seal "5"; row #c1 "Photos" / "paper process", pill "2".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide #p4 on "सबसे"; highlight "earliest"; tick at 1.74 |
| 2.29 | — | — | slide #p5 on "PAN"; tick at 5.73 |
| 6.82 | — | — | shot #card5; slide #c1 on "Paper"; pop pill "2" at 7.92 |

## s309
Continues: s308
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: BO 3 photos; high risk = total balance above ₹10 lakh, with source of funds; review every 7, 5, 2 years.
Layout: #c1 pill gains "· BO 3"; #c2 "High risk" / "कुल balance · source of funds", pill "₹10 lakh से ज़्यादा"; #c3 "Review" / "Low · Medium · High", pill "7 · 5 · 2 साल".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade "· BO 3" in #c1 pill on "BO"; tick at 1.12 |
| 2.10 | — | — | slide #c2 on "High"; highlight "कुल" at 2.42 |
| 5.48 | — | — | fade "source of funds" line; tick at 6.76 |
| 7.50 | — | — | slide #c3 on "Review"; tick at 9.68 |

## s310
Continues: no
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: Card 6: CTR — cash above ₹10 lakh or connected transactions in a month; STR — any amount, even an attempt…
Component: recap-card — title "AML reports", seal "6"; rows #r1 "CTR · Cash Transactions Report" / "नकद लेनदेन रिपोर्ट", pill "₹10 lakh से ज़्यादा · या एक महीने के जुड़े"; #r2 "STR · Suspicious Transaction Report" / "संदिग्ध लेनदेन रिपोर्ट", pill "कोई भी रकम · कोशिश भी".
Layout: as s303; rupee-note-stack small (scale 0.3) at #r1's left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + title on; slide #r1 on "CTR" |
| 0.76 | — | — | fade pill part "₹10 lakh से ज़्यादा" |
| 3.40 | — | — | fade "· या एक महीने के जुड़े"; tick at 5.70 |
| 6.34 | — | — | slide #r2 on "STR"; fade pill at 6.70 |

## s311
Continues: s310
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: STR same day, without telling the customer; then card 7: eKYC POSA withdrawal ₹20,000 or less without a voucher.
Sub-shots: #card6 0.00 · #card7 3.11.
Layout: #r3 "No tipping off" / "ग्राहक को सूचना नहीं", pill "उसी दिन", padlock-icon (scale 0.3). (#card7): envelope title "eKYC और BO", seal "7"; #e1 "eKYC · POSA" / "निकासी बिना voucher", pill "₹20,000 या कम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide #r3 on "उसी"; pop padlock at 1.76; tick #r2 and #r3 at 2.24 |
| 3.11 | — | — | shot #card7; slide #e1 on "eKYC" |
| 6.57 | — | — | pop pill "₹20,000 या कम"; tick at 8.57 |

## s312
Continues: s311
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: Aadhaar's first 8 digits masked; in a BO: deposit ₹50,000, withdrawal ₹20,000, per account per day.
Layout: #e2 "Aadhaar masking" / "पहले 8 अंक छिपे", pill "8 अंक masked"; #e3 "BO biometric" / "प्रति खाता प्रति दिन", pills "जमा ₹50,000" and "निकासी ₹20,000".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide #e2 on "Aadhaar"; tick at 2.24 |
| 3.16 | — | — | slide #e3 on "BO" |
| 4.10 | — | — | pop pill "जमा ₹50,000" |
| 6.08 | — | — | pop pill "निकासी ₹20,000" |
| 8.10 | — | — | highlight "प्रति खाता प्रति दिन" |

## s313
Continues: s312
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: Not for joint or minor-type; then card 8: Form 97 by the customer, Form 98 by the office, Form 121 for no tax deduction.
Sub-shots: #card7 0.00 · #card8 2.16.
Layout: slate note in #e3 "joint · minor-type नहीं". (#card8): envelope title "Income-tax forms", seal "8"; rows #f1 "Form 97" / "customer देता है (no-PAN)"; #f2 "Form 98" / "office देता है"; #f3 "Form 121" / "tax न कटने की declaration".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade slate note + slate cross on "joint"; tick #e3 at 1.44 |
| 2.16 | — | — | shot #card8; slide #f1 on "Form"; tick at 4.16 |
| 4.70 | — | — | slide #f2; tick at 5.66 |
| 6.82 | — | — | slide #f3; tick at 9.60 |

## s314
Continues: s313
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: Form 165 = SFT; then card 9: account-opening form kept 5 years after closure, Form 97 six years from the FY's end.
Sub-shots: #card8 0.00 · #card9 3.15.
Layout: #f4 "Form 165" / "SFT · वित्तीय लेनदेन का विवरण". (#card9): envelope title "Records", seal "9", record-box-file small at flap right; #d1 "Account-opening form" / "closure के बाद", pill "5 साल"; #d2 "Form 97" / "FY के अंत से", pill "6 साल".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide #f4 on "Form"; tick at 1.40 |
| 3.15 | — | — | shot #card9; slide #d1 on "Account-opening" |
| 5.17 | — | — | pop pill "5 साल"; tick at 6.29 |
| 6.83 | — | — | slide #d2 on "Form"; pop pill "6 साल" at 9.83 + tick |

## s315
Continues: s314
Section label: KEY POINTS
In: cut · Framing: wide, static
Idea: eKYC consent form permanent; Form 10 nomination, SB-10(b) transfer; changing nomination is free.
Layout: #d3 "eKYC consent form" / "हमेशा", pill "permanent"; #d4 "Form 10 · SB-10(b)" / "nomination · transfer"; #d5 "Nomination बदलना" / "कोई fee नहीं", pill "free".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide #d3 on "eKYC"; tick at 2.48 |
| 3.02 | — | — | slide #d4 on "Form"; highlight "nomination" at 4.10 |
| 6.26 | — | — | highlight "transfer"; tick at 6.58 |
| 7.36 | — | — | slide #d5 on "nomination"; pop "free" + tick at 8.62 |

## s316
Continues: no
Section label: KEY POINTS
In: fade 0.6 · Framing: wide, slow push-in 1.00→1.05 to the end (final scene)
Idea: Every photo, signature and confidential report at the counter guards someone's hard-earned money.
Layout: three white stamp tiles (perforated, 340×340) at y 260–600, x 300/790/1280: #i1 id-card (photo), #i2 consent-form-sheet signature box with an ink signature line, #i3 padlock-icon with "report" Hindi label "गोपनीय report". Tiles sit at y 200–540; line #h "मेहनत की कमाई की हिफ़ाज़त" red 64 at y 640; posb-passbook (scale 0.55, centre x 860, base y 980) beside rupee-note-stack (scale 0.5, x 1200, base y 980).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three tile frames on; camera starts push-in |
| 0.92 | — | — | pop #i1 icon on "photo" |
| 2.02 | — | — | draw signature in #i2 on "signature" |
| 4.06 | — | — | pop #i3 padlock on "report" |
| 5.28 | — | — | fade passbook + note stack on "मेहनत" |
| 6.52 | — | — | words #h on "हिफ़ाज़त" |
| 9.56 | — | — | highlight "हिफ़ाज़त" (yellow band); hold to end |
