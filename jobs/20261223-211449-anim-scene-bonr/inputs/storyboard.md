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

