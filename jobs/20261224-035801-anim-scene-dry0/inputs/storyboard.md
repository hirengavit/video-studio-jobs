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

## s178
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The CTR's ₹10 lakh limit does not exempt anything from STR; an STR is made at any amount.
Component: exam-trap — banner "₹10 lakh से कम = STR से छूट?" (Hindi only, the slate strike on "छूट" lands later); left card "CTR", stamp "₹10L", line "₹10 lakh से ज़्यादा cash"; right card (yellow border, the key one) "STR", stamp "कोई भी", line "किसी भी रकम पर"; remember bar "STR: किसी भी रकम पर".
Layout: banner x100–1820 y170–330; cards x100–940 / x980–1820 y370–780; bar y810–980.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner and left CTR card on screen |
| 0.82 | — | — | stamp "₹10L" on the CTR card |
| 2.88 | — | — | slide in right STR card |
| 4.24 | — | — | strike "छूट" in banner (slate) on "छूट" |
| 5.80 | — | — | stamp "कोई भी"; words "किसी भी रकम पर" |
| 7.32 | — | — | slide up remember bar; highlight "किसी भी रकम" at 7.66 |
## s179
Continues: no
Section label: PART 8 · eKYC
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 8 opens; then what eKYC means, as a short flow.
Component: chapter-title — "PART 8 · भाग 8", "Part 8 of 12", title "Aadhaar eKYC" / "Departmental post offices में Aadhaar eKYC"; stamp icon = phone with fingerprint, value "08".
Layout: shot #title (chapter title, full frame). Shot #def: left red stamp card #term (x 100–620, y 220–620) "eKYC" 110px white + "इलेक्ट्रॉनिक KYC" 44px pale yellow; right flow y 380: phone-fingerprint #ph (x 760, scale 0.8) → arrow #a1 → round red postmark disc #uidai "UIDAI" (x 1260) → arrow #a2 → white doc card #info (x 1480–1820) "verified जानकारी"; strip below (y 760–900) "Aadhaar authentication से, electronic तरीके से" 44px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[1.44,'#def']]; title shown; draw stamp icon |
| 0.00 | — | — | #term on screen in #def from its first frame |
| 1.44 | — | — | pop #ph on "Aadhaar"; type strip line |
| 3.70 | — | — | draw #a1, stamp #uidai on "UIDAI" |
| 5.70 | — | — | draw #a2, slide #info from right on "verified" |
| 7.12 | — | — | highlight "electronic" in strip |

## s180
Continues: no
Section label: PART 8 · eKYC
In: cut · Framing: wide, static
Idea: eKYC still needs the customer's consent, explained by the Counter PA in the local language.
Layout: left phone-fingerprint #ph (x 380, y 560, scale 1.1). Right white card #rules (x 760–1820, y 200–940), heading "सहमति · Consent" red 56px; rows (Hindi 44px, ink dot): #r1 "customer की सहमति ज़रूरी", #r2 "Counter PA, customer की local भाषा में समझाता है", #r3 "तय process से सहमति लेता है", #r4 (added s181) reserved at y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ph and #rules card with heading shown |
| 1.44 | — | — | words #r1 on "सहमति" |
| 2.76 | — | — | words #r2 on "Counter PA"; highlight "local भाषा" at 5.56 |
| 8.10 | — | — | words #r3 on "तय process" |
| 10.08 | — | — | pulse #fingerprint on "Biometric" |

