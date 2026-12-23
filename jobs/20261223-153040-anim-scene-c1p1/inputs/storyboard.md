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

## s226
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 10 opens; income-tax reporting is a separate track from AML reporting, set out in SB Order 02/2026.
Component: chapter-title — "PART 10 · भाग 10", "Part 10 of 12"; English "Income-tax declarations and reporting", Hindi "Income-tax declarations और बड़े लेनदेन की reporting"; stamp icon: a form sheet with ₹, value "10".
Layout: sub-shots `#title` (chapter stamp, full frame) and `#two`: two white cards side by side (x 160–900 and 1020–1760, y 260–700): left red band "Income-tax reporting", right envelope-coloured (#f3ead6) band "AML reporting"; between them a `rupee-note-stack` (scale 0.6, 960, 820) with ink arrows up to both; red postmark (r 110) at 1640, 880 "SB Order 02/2026 · 27.04.2026".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[4.0,'#two']]; stamp + kicker already on; title `words` |
| 2.76 | — | — | underline Hindi title |
| 4.00 | — | — | cut to #two: both cards on; fade #note-stack on "एक" |
| 5.32 | — | — | draw both arrows on "दोनों" |
| 8.90 | — | — | stamp #order-mark on "27" |

## s227
Continues: no
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: The four forms table appears; Form 97 named first.
Layout: white table card x 120–1800, y 160–960, #ead9a8 border; heading "चार forms" (red, 52px) at y 215; four rows (y 270–420, 440–590, 610–760, 780–930), each with a red perforated tile at x 150–330 holding the form number in white (64px): #t97 "97", #t98 "98", #t121 "121", #t165 "165"; text area x 370–1760 empty until spoken. Grey source line below card (y 1000): "Source: SB Order 02/2026 · Income-tax Rules 2026".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading on; tiles pop stagger 0.12 on "चार forms" |
| 1.90 | — | — | fade #source on "table" |
| 2.64 | — | — | pulse #t97 on "Form 97"; #row1-band soft yellow fade |

## s228
Continues: s227
Section label: PART 10 · INCOME-TAX FORMS
In: cut · Framing: wide, static
Idea: Rows 1–3 fill in as each form is named.
Layout: as s227. Row text: English bold 50px at x 370, Hindi 40px under it.
Row1: "No-PAN declaration" / "बिना PAN वाले व्यक्ति की declaration". Row2: "Statement of Form 97 declarations" / "उन declarations की जानकारी का statement". Row3: "Declaration for no deduction of tax" / "ब्याज पर tax न काटने की declaration".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table holds, #row1-band on |
| 0.62 | — | — | reveal #r1-en on "PAN"; fade #r1-hi at 1.10 |
| 2.78 | — | — | row1 band fades out; #row2-band fade; pulse #t98 on "Form 98" |
| 4.42 | — | — | reveal #r2-en on "उन"; fade #r2-hi at 4.90 |
| 7.28 | — | — | band moves to row 3; pulse #t121 on "Form 121" |
| 9.14 | — | — | reveal #r3-en on "ब्याज"; fade #r3-hi at 9.60 |

