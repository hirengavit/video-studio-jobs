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

