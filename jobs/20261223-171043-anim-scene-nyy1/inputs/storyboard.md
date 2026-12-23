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

