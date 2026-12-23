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

## s080
Continues: no
Section label: PART 4 · PAN
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 4 opens; PAN is its own duty, even after Aadhaar.
Component: chapter-title — "PART 4 · भाग 4", "PAN: when and how verified" / "PAN: कब ज़रूरी, और कैसे verify", "Part 4 of 12"; stamp icon = pan-card-generic, value "04".
Sub-shots: #title 0.00 · #term 2.60
Layout: #term: left red stamp card (120–860, 200–940) "PAN" 160px, "Permanent Account Number" 52px, "स्थायी खाता संख्या" 44px; right (960–1800): #aadhaar id-card (title "Aadhaar") and #pan pan-card-generic side by side at y 260–520; lines below: #l1 "Aadhaar दिया → फिर भी PAN ज़रूरी" (y 640), #l2 "खाता खोलते समय PAN नहीं दिया?" (y 760), #slots three empty numbered circles 1 2 3 (y 880).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title on screen, stamp drawn |
| 2.60 | — | — | cut to #term: stamp card with "PAN", "Permanent Account Number" and Hindi already on (the voice said them over the title) |
| 2.91 | — | — | pop #aadhaar on "Aadhaar" |
| 4.81 | — | — | pop #pan on "PAN"; fade #l1 |
| 7.74 | — | — | type #l2 on "खाता" |
| 10.56 | — | — | pop #slots stagger 0.15 on "तीन" |

## s081
Continues: no
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: The three PAN triggers, built one by one (screen-notes table).
Layout: Full white card #card (100–1820, 160–1000), red heading "PAN कब देना होगा?" (y 230). Rows 150 tall from y 310, each: red number badge, English line 52px bold, Hindi 40px grey under it.
#r1 "Balance at any time exceeds ₹50,000" / "balance किसी भी समय ₹50,000 से ऊपर"; #r2 "Credits in a financial year exceed ₹1,00,000" / "एक financial year में कुल जमा ₹1 lakh से ऊपर"; (#r3, #r4, #r5 come in s082–s083).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #card and heading on screen |
| 1.34 | — | — | slide #r1 from left on "पहली" |
| 4.56 | — | — | highlight "₹50,000" in #r1 (words) on "₹50,000" |
| 6.52 | — | — | slide #r2 from left on "दूसरी" |
| 10.34 | — | — | highlight "₹1,00,000" in #r2 on "₹1" |

## s082
Continues: s081
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Third trigger, then "the earliest one counts".
Layout: Same card. #r3 "Withdrawals and transfers in a month exceed ₹10,000" / "एक महीने में कुल निकासी और transfer ₹10,000 से ऊपर" (y 610). #r4 yellow-bordered row with arrow: "→ PAN within 2 months of the earliest" / "जो घटना सबसे पहले हो, उससे 2 महीने में PAN" (y 770).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #r1, #r2 held |
| 1.16 | — | — | slide #r3 from left on "तीसरी" |
| 5.54 | — | — | highlight "₹10,000" in #r3 |
| 7.54 | — | — | color #r1–#r3 Hindi lines to grey; slide #r4 from left on "इनमें" |
| 9.04 | — | — | underline "earliest" in #r4 on "पहले" |

