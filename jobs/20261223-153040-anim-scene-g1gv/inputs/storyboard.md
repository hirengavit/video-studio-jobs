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

