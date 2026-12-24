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

