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

