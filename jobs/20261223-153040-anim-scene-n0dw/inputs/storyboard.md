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

## s171
Continues: s170
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide → slow push-in on box 5
Idea: The Directorate passes it to FIU-IND, the Financial Intelligence Unit–India.
Layout: as s170. Caption strip shows "FIU-IND · Financial Intelligence Unit–India" / "वित्तीय आसूचना इकाई–भारत".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carries s170 |
| 1.46 | — | — | draw #arrow-4; stamp #mark-4 "उसी दिन" |
| 3.40 | — | — | color #box-5 to #f2b705 (the end of the chain); #box-4 back to white |
| 5.70 | {on:'#box-5', zoom:1.08} | — | slow push-in; caption swap to "FIU-IND" |
| 6.76 | — | — | type "Financial Intelligence Unit–India"; fade Hindi at 8.30 |
| 10.18 | — | — | ends zoomed; s172 starts fresh at wide (cut resets) |

## s172
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The office's STR must give full details and the reasons in detail; "it felt odd" is not a usable report.
Layout: consent-form-sheet as the report, left (scale 1.4, x160–750, y190–970), red header band "STR report". Right white card x820–1800 y190–970, heading "report में क्या?": row ✓ "लेनदेन का पूरा विवरण", row ✓ "शक का कारण, विस्तार से", grey note box "“लेनदेन अजीब लगा”" (Noto Sans Devanagari 48) then Hindi "काम की report नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form and right card heading on screen |
| 1.62 | — | — | row 1 words in; draw green tick at 2.98 |
| 4.18 | — | — | row 2 words in; draw green tick at 6.22 |
| 7.18 | — | — | fade note box "“लेनदेन अजीब लगा”" |
| 9.26 | — | — | strike note (slate) + slate cross |
| 10.30 | — | — | fade "काम की report नहीं" |

## s173
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The customer is asked for details, abandons the transaction: that attempt is reported too.
Layout: three steps left→right on one envelope panel x100–1820 y240–860: ① consent-form-sheet (scale 0.8) "details / documents माँगे"; arrow; ② dashed grey outline of a rupee-note-stack (unfinished) "लेनदेन छोड़कर चला गया"; arrow; ③ red round postmark "STR" with the caption "अधूरी कोशिश भी report". Heading y170 "अधूरी कोशिश?" (red).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and empty panel on screen |
| 0.50 | — | — | pop ① form; words caption at 1.18 |
| 2.90 | — | — | draw arrow 1 |
| 4.10 | — | — | draw ② dashed stack; words caption |
| 5.92 | — | — | draw arrow 2 |
| 6.48 | — | — | stamp ③ postmark; words "अधूरी कोशिश भी report" (highlight "भी" at 7.72) |

