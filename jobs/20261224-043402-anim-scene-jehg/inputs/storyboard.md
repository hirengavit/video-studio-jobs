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

