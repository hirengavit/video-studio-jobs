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

## s045
Continues: s044
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Illiterate, blind or visually challenged applicant comes in person to the Accounts Office with someone known to the office.
Layout: The three tiles fill: "Illiterate / निरक्षर" (`thumb-mark`), "Blind / दृष्टिहीन", "Visually challenged / दृष्टिबाधित" (ink eye icons), each 480 wide at y 360–700. Below at y 760–980: `office-building-icon` labelled "Accounts Office" with two figures (`person-icons` #group cropped to two) walking-pose icons beside it, caption "जाने-पहचाने व्यक्ति के साथ".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tile 1 fills on "Illiterate" |
| 1.21 | — | — | tile 2 on "blind" |
| 2.41 | — | — | tile 3 on "visually" |
| 4.91 | — | — | draw office icon on "Accounts Office" |
| 7.71 | — | — | pop two figures + caption on "जाने-पहचाने" |

## s046
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Signature or thumb impression is confirmed there; an authorised postal officer helps the illiterate depositor.
Layout: `attest-receipt-card` (scale 1.0, x 530–1390, y 180–960) with header "पुष्टि"; mark box holds `thumb-mark`; attest slot holds an `office-building-icon`; on the attest line the text "Authorised postal officer" (Inter 44) with Hindi "अधिकृत डाक अधिकारी" under it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card present |
| 0.65 | — | — | write a signature squiggle in mark box on "signature" |
| 1.94 | — | — | swap squiggle → thumb-mark (pop) on "thumb" |
| 3.00 | — | — | draw green tick beside the box on "पुष्टि" |
| 6.21 | — | — | type officer line on "authorised" |

## s047
Continues: s046
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Every withdrawal needs an independent witness accepted by the office; such a depositor may also open a joint account with a literate depositor.
Layout: Card held, recipient strip at foot gets "हर withdrawal पर: Independent witness / स्वतंत्र गवाह". At 5.51 shot #joint: two figures side by side (x 500–1420) under a single passbook: left with thumb-mark badge, right with pen badge "literate"; caption "Joint खाता भी" (52px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card held |
| 0.56 | — | — | fade strip text on "withdrawal" |
| 3.95 | — | — | highlight "Independent witness" on "independent" |
| 5.51 | — | — | shots: [[0,'#card'],[5.51,'#joint']]; draw figures |
| 7.51 | — | — | pop "literate" badge on "literate" |
| 9.25 | — | — | words caption on "joint" |

