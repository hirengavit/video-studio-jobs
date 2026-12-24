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
