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

## s274
Continues: no
Section label: PART 12 · IPPB AND FEES
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 12 opens; a scheme can set its own holder arrangement — PM CARES for Children Scheme 2021.
Component: chapter-title — "PART 12 · भाग 12", title "Special arrangements, IPPB and service fees", Hindi "खास व्यवस्थाएँ, IPPB और service fees", dots "Part 12 of 12 · भाग 12 / 12", stamp icon passbook + ₹, value "12".
Sub-shots: #title 0.00 · #pmcares 3.96.
Layout (#pmcares): left red perforated stamp card #scheme (x 120–820, y 220–900): "PM CARES for Children Scheme 2021" white Inter 64 bold over 3 lines, Hindi "scheme की अपनी व्यवस्था" pale yellow 40. Right white card #cond (x 900–1800, y 220–900) heading "कब?" red 48; row #c1 (y 330): "1 · Qualifying घटना की तारीख पर beneficiary 18 से कम" Hindi 42.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title on; draw underline under Hindi title |
| 2.00 | — | — | draw stamp icon on "खास" |
| 3.96 | — | — | shot #pmcares: #scheme on, #cond frame on |
| 4.74 | — | — | words title lines on "PM CARES" |
| 8.40 | — | — | slide #c1 from left on "Qualifying"; highlight "18 से कम" at 11.20 |

## s275
Continues: s274
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Still under 18 at opening → the District Magistrate is joint holder and operates as guardian.
Layout: same cards. #c2 (y 450): "2 · खाता खुलते समय भी 18 से कम". Result box #dm (x 940–1760, y 580–860, envelope #f3ead6): office-building-icon (x 1000, scale 0.6) + "District Magistrate" Inter 52 bold, Hindi "ज़िला मजिस्ट्रेट" 38 grey; chips "joint account holder" and "guardian".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried cards; slide #c2 from left on "और" |
| 1.72 | — | — | highlight "18 से कम" in #c2 |
| 4.20 | — | — | pop #dm with building icon on "District" |
| 5.62 | — | — | fade chip "joint account holder" on "joint" |
| 8.14 | — | — | fade chip "guardian" on "guardian" |
| 10.44 | — | — | #c1/#c2/#dm color to grey #6f6a63 on "खाता खुलने" (next branch) |

## s276
Continues: s275
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Turned 18 by opening → single account; this rule is only this scheme's; an ordinary minor account doesn't become joint with a relative.
Layout: green pill #single (x 940–1760, y 580) replaces greyed result area beneath: "18 पूरे → single खाता". Sand band #only (x 120–1800, y 920–1000): "सिर्फ इसी scheme का नियम". Slate line #wrong on #cond (y 740): "minor का ordinary खाता + रिश्तेदार = joint" .
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried (greyed #dm) |
| 0.36 | — | — | #dm out; pop #single (green) on "single" |
| 2.36 | — | — | reveal #only from left on "इसी"; highlight "सिर्फ" |
| 4.72 | — | — | fade #wrong on "minor" |
| 8.88 | — | — | strike #wrong (slate) + slate cross on "नहीं" |

