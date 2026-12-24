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

