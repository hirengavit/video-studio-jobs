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

## s102
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 5 opens; four questions before the account is complete.
Component: chapter-title — "PART 5 · भाग 5", "Counter checks of KYC documents" / "Counter पर KYC documents की जाँच", "Part 5 of 12"; stamp icon magnifying-glass over posb-passbook, value "05".
Photo: post-office-counter-scale — paper cut-out, white border, −2° tilt, left of the questions, caption "Post office counter"; else draw office-building-icon there.
Sub-shots: #title 0.00 · #q 1.92
Layout: #q: photo (120–760, 260–760); right white card (820–1800, 200–980), red heading "चार सवाल"; rows #q1 "खाता किसका है?", #q2 "कौन चलाएगा?", #q3 "Scheme में खाता-type allowed?", #q4 (s103) each 150 tall with red number.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title on screen |
| 1.92 | — | — | cut to #q: photo, card, heading |
| 4.44 | — | — | slide #q1 from left on "खाता" |
| 7.26 | — | — | slide #q2 on "कौन" |
| 8.54 | — | — | slide #q3 on "Scheme" |

## s103
Continues: s102
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Fourth question; form, CIF and documents must show one person.
Sub-shots: #q 0.00 · #match 4.00
Layout: #q4 "Documents application का साथ देते हैं?". #match: three items in a row y 300–700: consent-form-sheet #aof (label "Account-opening form"), cbs tag card #cif (white card "CIF"), id-card #docs (label "Documents"); below centre person-icons #adult (y 760–980) with three ink lines drawn up to the items; line "तीनों = एक ही व्यक्ति" right of the figure.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #q held |
| 0.22 | — | — | slide #q4 on "documents" |
| 4.00 | — | — | cut to #match; pop #aof |
| 5.86 | — | — | pop #cif on "CIF" |
| 6.70 | — | — | pop #docs on "documents" |
| 7.68 | — | — | fade #adult, draw three lines stagger 0.15, type line on "तीनों" |

## s104
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: CIF key term; then the photos table begins.
Sub-shots: #term 0.00 · #photos 3.91
Layout: #term: key-term stamp card centred (360–1560, 260–860): "CIF" 160px, "Customer Information File" 56px, "ग्राहक सूचना फाइल" 46px. #photos: white table (100–1820, 170–1000), red header "Photographs · कितनी photos"; rows from y 290, 150 tall: #p1 "Paper process" → "2 photos" (red pill), #p2 "BO account" → "3 photos", #p3 "Every joint holder" → "हर holder की", #p4 "Minor's account" → "guardian's photo only". Rows 2–4 shown grey from the start.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card shown with "CIF" |
| 1.28 | — | — | words "Customer Information File" on "Customer" |
| 2.66 | — | — | fade Hindi on "File" |
| 3.91 | — | — | cut to #photos; all four row labels grey |
| 4.19 | — | — | color #p1 to ink on "process" |
| 5.97 | — | — | pop pill "2 photos" on "2"; small note "recent passport-size" on "recent" |

