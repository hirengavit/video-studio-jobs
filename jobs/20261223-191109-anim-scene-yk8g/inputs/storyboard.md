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

## s040
Continues: s039
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: This certificate goes with each withdrawal; opening-time identity doesn't replace it. At 18 the depositor runs it himself.
Layout: #cert card held 0–6.9; a slate chip #nr under it "खाता खोलते समय की पहचान ≠ यह certificate". At 6.95 shot #eighteen: big red perforated stamp "18" left (x 160–700, y 260–820); right `person-icons` #adult scale 2 with passbook; line "Depositor खुद चलाता है" (52px) at x 820–1800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #cert held |
| 0.92 | — | — | underline "withdrawal" text in heading on "withdrawal" |
| 4.00 | — | — | fade #nr on "पहचान" |
| 6.95 | — | — | shots: [[0,'#cert'],[6.95,'#eighteen']]; stamp "18" on "18" |
| 7.67 | — | — | draw adult figure + line on "depositor" |

## s041
Continues: s040
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: At 18: revised application + documents, signature attested by the opening guardian. Guardian dies or court changes him → new guardian operates.
Layout: #eighteen held; under the line, a `consent-form-sheet` (scale 0.9, x 900–1280) with header "Revised application" and a signature box; a #guardian icon beside it with a small tick "attest". At 7.84 shot #change: two figures: left #guardian (old) with slate strike, arrow → right #guardian (new) in yellow-tinted card "नया guardian"; labels "मृत्यु" and "court का बदलाव" on two small chips above the arrow.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide form in on "revised" |
| 3.70 | — | — | draw signature line in the box on "signature" |
| 6.30 | — | — | pop guardian icon + tick on "attest" |
| 7.84 | — | — | shots: [[0,'#eighteen'],[7.84,'#change']] |
| 8.50 | — | — | strike old guardian on "मृत्यु"; chip fades |
| 9.78 | — | — | chip "court का बदलाव" on "court" |
| 11.70 | — | — | draw arrow, pop new guardian on "नया" |

## s042
Continues: s041
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: With proof of the event or a court order. Guardian photo and court-change rules came with the same amendment as the 3-adult limit.
Layout: #change held; at 0.70 a document chip "घटना का proof / court order" (`indemnity-agreement-paper` scale 0.5 with a postmark) under the new guardian. At 3.28 shot #amend: a red stamp card left "संशोधन" (x 140–760); right three stacked chips (x 820–1800, 140 tall each): "Guardian की photo", "Court से guardian बदलना", "3 adults की सीमा" (the third highlighted yellow).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #change held |
| 0.70 | — | — | pop doc chip on "proof" |
| 3.28 | — | — | shots: [[0,'#change'],[3.28,'#amend']]; chip 1 slides on "Guardian" |
| 5.02 | — | — | chip 2 on "court" |
| 8.06 | — | — | stamp card "संशोधन" lands on "संशोधन" |
| 10.20 | — | — | chip 3 slides + highlight on "3 adults" |

