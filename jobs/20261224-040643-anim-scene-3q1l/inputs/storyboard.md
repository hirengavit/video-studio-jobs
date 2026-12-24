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

## s211
Continues: s210
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: Request goes to the Account Office. Then BPM explains consent, takes digital consent and does biometric authentication.
Component: step-list — 4 steps, title "BPM के steps"; steps Hindi with English terms: "सहमति समझाए", "digital सहमति ले", "biometric authentication", "System, details Aadhaar से मिलाए" (4th in s212); no closing chip.
Layout: #cond row 2 completes; then shot #steps: step cards x 160–1300, y 260–960; biometric-scanner #sc at right (x 1580, y 700, scale 1).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | draw arrow + pop #ao "Account Office" on "Account Office" |
| 1.98 | — | — | shots → '#steps'; title + empty card 1 |
| 2.22 | — | — | step 1 words on "BPM सहमति समझाता" |
| 4.78 | — | — | step 2 on "digital" |
| 6.94 | — | — | step 3 on "biometric"; pop #sc; pulse #pad at 7.66 |

## s212
Continues: s211
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: The system matches details with Aadhaar; the CIF number stays the same; BPM cannot edit UIDAI data.
Layout: #steps; step 4 card. Then shot #after: white card (x 160–1760, y 220–960), rows 48/40px: #a1 "Conversion के बाद भी: CIF number वही" (green tick); #a2 "BPM: UIDAI से आई जानकारी edit नहीं" (slate cross); #a3, #a4 in s213.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | step 4 words on "System"; green tick badge at 2.94 ("मिलाता") |
| 3.78 | — | — | shots → '#after' on "Conversion"; card shown |
| 5.12 | — | — | words #a1; highlight "वही" at 6.16, tick |
| 7.28 | — | — | words #a2 on "BPM"; slate cross + underline "edit नहीं" at 11.32 |

## s213
Continues: s212
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → table
Idea: Mismatch → customer corrects Aadhaar, paper work continues; then the daily limits table begins.
Layout: #after rows #a3 "मेल न खाए → customer Aadhaar ठीक करवाए", #a4 "तब तक paper वाला काम चलता है". Shot #lim: white table card (x 100–1400, y 180–940), red header row "Biometric · Daily limits / रोज़ की सीमा"; 3 rows (each: term + limit pill + what's waived): R1 "Biometric deposit · POSA, RD, SSA" | "₹50,000 / खाता / दिन" | "pay-in-slip नहीं"; R2 "Biometric withdrawal · POSA" | "₹20,000 / खाता / दिन" | "withdrawal form नहीं"; R3 "₹20,000 से ऊपर" | "paper process" | "passbook अनिवार्य". Source grey beneath: "Source: SB Order 06/2026, 22 June 2026". Right zone x 1460–1820 kept for the passbook.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words #a3 on "जानकारी"; #a4 at 4.38 |
| 7.81 | — | — | shots → '#lim' on "Daily"; header + 3 row labels (grey) + source shown |
| 10.39 | — | — | R1 label turns ink on "Biometric जमा" |

