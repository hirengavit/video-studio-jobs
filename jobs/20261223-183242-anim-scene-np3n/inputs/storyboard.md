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

## s181
Continues: s180
Section label: PART 8 · eKYC
In: cut · Framing: wide → card swap
Idea: Biometric needs the customer in person; then two forms to remember, first SB-eKYC-1.
Layout: same as s180, then shot #forms: two consent-form-sheet pieces side by side (#f1 at x 560, #f2 at x 1360, y 600, scale 1.1); header band of each holds white 48px label; under each a white label card: #f1 "SB-eKYC-1" bold 64px + "सहमति का form" 44px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s180 card as it ended |
| 0.52 | — | — | words #r4 "Biometric के लिए customer का खुद मौजूद होना ज़रूरी" on "का"; underline "खुद मौजूद" at 1.28 |
| 3.43 | — | — | shots [[0,'#rulesShot'],[3.43,'#forms']]; #f1, #f2 outlines on screen (blank) on "दो forms" |
| 5.57 | — | — | type "SB-eKYC-1" on #f1 band; fade "सहमति का form" at 7.07 |

## s182
Continues: s181
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: SB-eKYC-AOF is the account-opening form; forms and specimen signature are still needed.
Layout: s181 #forms. #f2 label "SB-eKYC-AOF" + "खाता खोलने का form". Strip #note (x 160–1760, y 900–1000, envelope #f3ead6): "Authentication electronic, फिर भी forms + specimen signature ज़रूरी" 44px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | type "SB-eKYC-AOF" on #f2 band |
| 2.54 | — | — | fade "खाता खोलने का form" |
| 4.60 | — | — | slide #note up on "Authentication" |
| 7.88 | — | — | highlight "specimen signature" on its word; draw a small ink signature squiggle in both signature boxes |

## s183
Continues: s182
Section label: PART 8 · eKYC
In: cut · Framing: wide
Idea: Why the forms: the customer may later choose paper transactions. Then the six steps of creating a CIF, in three groups.
Layout: first the s182 forms with #why line added. Shot #cif: heading "CIF · Customer Information File" 56px + "ग्राहक सूचना फाइल" 36px (y 170–260); three white column cards (x 100–640, 690–1230, 1280–1820; y 300–960) headed red "पहला", "दूसरा", "तीसरा". Column 1 rows: "1 सहमति और आवेदन की जानकारी"; "2 Aadhaar, PAN, mobile से deduplication search"; "3 ठीक non-eKYC CIF मिले → re-KYC, नया CIF नहीं". Column 2: "4 Authenticate; UIDAI से demographic जानकारी और photo". Column 3: "5 PAN validate, CIF पूरा, CIF number सहमति form पर"; "6 Supervisor checks; सहमति form signature और photo scanning के लिए". Hindi 36px, wrapped.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | forms shown; fade #why "बाद में customer paper वाला लेनदेन भी चुन सकता है" (y 900) |
| 4.54 | — | — | shots → '#cif' on "CIF"; heading shown |
| 6.00 | — | — | pop the three column frames + headers, stagger 0.15, on "छह steps"; all six step rows fade in grey #6f6a63 at 7.12 ("screen") |
| 9.86 | — | — | column 1 heading pulses; row 1 turns ink on "सहमति" (10.70) |
| 11.94 | — | — | row 2 turns ink on "पुराना CIF" |

