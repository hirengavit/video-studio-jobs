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

