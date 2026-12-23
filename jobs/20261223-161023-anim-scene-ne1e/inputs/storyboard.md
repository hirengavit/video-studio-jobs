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

## s071
Continues: no
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Four kinds of current-address papers (all four on screen); first: utility bill not more than 2 months old.
Layout: Heading "आज के पते के लिए: 4 papers" (red, 52) y 190. White 2×2 grid x 140–1780, y 260–990, each card 800×350: #e1 "Utility bill" (bulb ink icon) / "2 महीने से पुराना नहीं"; #e2 "Property / municipal tax receipt"; #e3 "Pension / family-pension payment order"; #e4 "Accommodation allotment letter / leave-and-licence agreement". All four labels in from the start (grey), each brightens on its word.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading present |
| 2.42 | — | — | grid fades in (all four, grey) on "screen" |
| 3.06 | — | — | #e1 to ink + red edge on "Utility" |
| 4.72 | — | — | stamp chip "2 महीने" on #e1 on "2" |

## s072
Continues: s071
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Utility kinds: electricity, telephone, post-paid mobile, piped gas, water; then property tax receipt; then government/PSU pension order.
Layout: Grid held. In #e1 a row of five small ink icons with Hindi/English labels (bijli, telephone, post-paid mobile, piped gas, पानी), 40px each, inside the card. Then #e2 brightens, then #e3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | icon 1 "बिजली" pops |
| 0.92 | — | — | "telephone" |
| 1.86 | — | — | "post-paid mobile" |
| 3.40 | — | — | "piped gas"; "पानी" at 4.52 |
| 5.14 | — | — | #e2 brightens on "Property"; #e1 to grey |
| 8.00 | — | — | #e3 brightens on "सरकारी"; grey "सरकारी या PSU" line in it |

## s073
Continues: s072
Section label: PART 3 · KYC AND ADDRESS
In: cut · Framing: wide, static
Idea: Pension order with address; employer's accommodation allotment letter or leave-and-licence agreement; those employers are of six kinds.
Layout: Grid held; #e3 gets "पते के साथ"; #e4 brightens with `indemnity-agreement-paper` icon. Hold grid until 4.4 + 2 s. At 7.42 shot #emp: heading "ये employers: 6 तरह" and a 3×2 grid of white chips (x 140–1780, y 300–940): Government departments · Statutory or regulatory bodies · Public-sector undertakings · Scheduled commercial banks · Financial institutions · Listed companies (Inter 46, each with small ink building icon; Hindi gist beneath 34px: सरकारी विभाग, वैधानिक/नियामक संस्थाएँ, सार्वजनिक उपक्रम, अनुसूचित वाणिज्यिक बैंक, वित्तीय संस्थाएँ, सूचीबद्ध कंपनियाँ).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "पते के साथ" fades in #e3 |
| 1.68 | — | — | #e4 brightens on "employers" |
| 6.42 | — | — | underline "leave-and-licence" in #e4 |
| 7.42 | — | — | shots: [[0,'#grid'],[7.42,'#emp']]; all six chips pop (stagger 0.15) on "employers" |

