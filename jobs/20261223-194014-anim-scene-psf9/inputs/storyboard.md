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

## s292
Continues: s291
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Both carry "10" — Form 10 is nomination, SB-10(b) is transfer; from 4 May 2026 nominees via Internet Banking.
Sub-shots: #forms 0.00 · #net 7.04.
Layout (#net): system-screen-icon (scale 1.6, x 960, y 620) screen text "Nominee जोड़ें · बदलें · हटाएँ" Hindi 40 (lines appear); postmark #d (x 1500, y 300) "4 May 2026 से"; label "Internet Banking" Inter 52 top (y 220).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carried; highlight "10" in #f10 and in #fsb (one band each) |
| 2.14 | — | — | pulse #f10 on "Form 10" |
| 4.48 | — | — | pulse #fsb on "SB-10(b)" |
| 7.04 | — | — | shot #net: monitor on; stamp #d on "4" |
| 10.82 | — | — | type "Internet Banking" on "Internet" |
| 12.30 | — | — | fade "Nominee जोड़ें" on "nominee" |

## s293
Continues: s292
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Online nominations are as valid as physical-form ones, per system records; then the SB Orders list.
Sub-shots: #net 0.00 · #sbo 8.79.
Layout (#net): consent-form-sheet (scale 0.7, x 420) + "=" + monitor; green tick on "बराबर मान्य". (#sbo): red stamp card centre (x 560–1360, y 300–780): "SB Orders" Inter 80 white, Hindi "इस topic के" pale yellow 44.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade "बदलें" + "हटाएँ" on "बदल"/"हटा" (0.88) |
| 2.98 | — | — | monitor moves right (move by [300,0]); pop consent-form-sheet "physical form" label |
| 5.28 | — | — | pop "=" + green tick on "बराबर" |
| 6.64 | — | — | fade grey line "system records के अनुसार" |
| 8.79 | — | — | shot #sbo: stamp card on; words "SB Orders" on "SB" |

## s294
Continues: s293
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Fourteen SB Orders in one table (13 rows, 07 and 07A share one); start with the six from 2019–2022.
Layout: replaces stamp: white table card (x 90–1830, y 170–1000), two columns. Left (x 120–940): group "2019–2022" grey caps then rows #o1 "06/2019 · KYC forms का preservation (Circle CPC)", #o2 "28/2020 · Aadhaar seeding (form)", #o3 "29/2020 · Aadhaar seeding (SB-7, SB-103)", #o4 "01/2022 · PAN और mobile CIF में", #o5 "02/2022 · online PAN verification", #o6 "17/2022 · fraud prevention"; group "2023" #o7 "12/2023 · KYC, AML, CFT Master Circular". Right (x 980–1800): "2024" #o8 "02/2024 · revised PAN verification"; "2025" #o9 "01/2025 · paperless KYC, biometric", #o10 "07/2025, 07A/2025 · eKYC: MIS, TD, KVP, NSC; RD, PPF", #o11 "11/2025 · खाताधारकों की term"; "2026" #o12 "02/2026 · tax forms", #o13 "03/2026 · voucher-free निकासी सीमा", #o14 "06/2026 · BO में eKYC". Order no. Inter 44 bold red; subject 36 (two-line max). All rows grey at first.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp out; table frame on, all 13 rows fade in grey, stagger 0.05 |
| 2.48 | — | — | group "2019–2022" label color ink + soft band on "2019" |
| 4.96 | — | — | #o1–#o6 order numbers color red on "छह" |

