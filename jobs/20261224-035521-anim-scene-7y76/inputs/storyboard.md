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

## s174
Continues: s173
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: Any amount; the STR is fully confidential: No tipping off, the customer is not told.
Layout: shot #try = s173 plus band "रकम कोई भी हो" below the panel. Shot #lock: padlock-icon big left (scale 1.6, x180–620 y260–860); right: line "STR भेजी गई: पूरी तरह गोपनीय" (y260); key-term stamp x720–1800 y380–700 "No tipping off" / "ग्राहक को सूचना नहीं"; line y760 "customer को नहीं बताया जाता कि उसकी STR गई है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#try'],[1.77,'#lock']]; pop band |
| 1.77 | — | — | #lock: padlock on screen; words "STR भेजी गई" |
| 4.81 | — | — | words "पूरी तरह गोपनीय"; highlight "गोपनीय" |
| 6.19 | — | — | stamp key-term stamp "No tipping off" |
| 7.09 | — | — | fade Hindi "ग्राहक को सूचना नहीं" |
| 8.41 | — | — | words "customer को नहीं बताया जाता" |

## s175
Continues: s174
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: …that an STR went. Circle Nodal Officers close CTR/STR alerts in SAS-AML 7.1 daily, in real time.
Layout: shot #lock = s174. Shot #sas: heading y180 "Circle Nodal Officers" / "परिमंडल नोडल अधिकारी"; system-screen-icon big (scale 2.2, centre 760,620) screen title "SAS-AML 7.1", two alert rows on screen "CTR alert", "STR alert"; right column x1260–1800: pill "रोज़", pill "real time में बंद".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#lock'],[2.22,'#sas']]; words "कि उसकी STR गई है" end the line |
| 1.02 | — | — | pulse padlock |
| 2.22 | — | — | #sas: heading words in; monitor on screen |
| 4.50 | — | — | type "SAS-AML 7.1" on screen |
| 7.74 | — | — | slide in "CTR alert" row |
| 9.00 | — | — | slide in "STR alert" row |
| 10.22 | — | — | pop "रोज़"; pop "real time में बंद" at 11.10 |
| 11.98 | — | — | draw green ticks on both alerts (closed) |

## s176
Continues: no
Section label: PART 7 · AML REPORTS
In: fade 0.4 · Framing: wide, static
Idea: Forged notes are detected and impounded under RBI / Ministry of Finance instructions, says Regulation 86 of the Post Office Regulations 2024.
Component: rule-card — label "REGULATION · विनियम", number "86", act "Post Office Regulations 2024" / "डाकघर विनियम 2024". Right card: heading "नकली नोट: पहचान और ज़ब्ती"; no Georgia quote (exact text not given), instead Hindi line "RBI या Ministry of Finance के निर्देशों से"; drop the postmark; two chips "Reserve Bank of India", "Ministry of Finance".
Layout: badge x100–620 y180–760; card x680–1820 y180–760 with a rupee-note-stack icon carrying a slate cross; y790–990 free for s177.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card with heading and icon on screen |
| 1.06 | — | — | highlight "पहचान" |
| 2.02 | — | — | highlight "ज़ब्ती" |
| 2.90 | — | — | pop chip "Reserve Bank of India" |
| 4.90 | — | — | pop chip "Ministry of Finance"; fade Hindi line at 6.34 |
| 8.16 | — | — | slide badge from left with act name |
| 11.66 | — | — | stamp "86" |

