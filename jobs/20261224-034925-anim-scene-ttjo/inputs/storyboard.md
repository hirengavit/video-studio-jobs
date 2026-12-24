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

## s152
Continues: no
Section label: PART 7 · AML REPORTS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 7 opens; AML is named, then what money laundering means.
Component: chapter-title — "PART 7 · भाग 7", title "AML: CTR and STR", Hindi "AML: CTR और STR", dots "Part 7 of 12 · भाग 7 / 12"; stamp icon = rupee-note-stack drawn small in the window, value "07". Shot #title.
Component: key-term — shot #term: stamp "AML · Anti-Money Laundering" / "धन-शोधन निवारण"; meaning card (Hindi only): "Money laundering = अपराध से आए पैसे का असली स्रोत छिपाना"; no chain panel, no exam pill.
Layout: #title full frame; #term stamp x120–820 y200–700, meaning card x880–1800 y200–700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[3.60,'#term']]; title, stamp and dots on screen; draw stamp icon |
| 1.82 | — | — | underline Hindi title on "Anti-Money" |
| 3.60 | — | — | #term: stamp and term on screen; meaning card fade |
| 4.96 | — | — | words "अपराध से आए पैसे का" on "अपराध" |
| 7.12 | — | — | highlight "असली स्रोत छिपाना" on "असली" |

## s153
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: CFT beside AML; KYC + monitoring guard POSB from both.
Layout: two stamp cards top row: #aml (x120–900 y180–520: "AML" / "धन-शोधन निवारण"), #cft (x1020–1800: "CFT · Combating the Financing of Terrorism" / "आतंकवाद की funding रोकना"). Envelope panel #guard below x120–1800 y580–980: magnifying-glass over posb-passbook at left (x200–620), Hindi line right "KYC + लेनदेन की निगरानी" and "→ POSB इन दोनों से सुरक्षित".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #aml on screen (carries the term from s152); #cft card pop |
| 0.00 | — | — | type "CFT" |
| 1.02 | — | — | type full name "Combating the Financing of Terrorism" (cps 26) |
| 3.00 | — | — | fade Hindi "आतंकवाद की funding रोकना" |
| 4.16 | — | — | slide up #guard; draw passbook, then magnifying-glass |
| 4.96 | — | — | words "KYC + लेनदेन की निगरानी" |
| 6.56 | — | — | fade "→ POSB इन दोनों से सुरक्षित"; underline "सुरक्षित" at 8.78 |

## s154
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: POSB KYC policy has four parts, each on its word.
Component: mind-map — centre stamp "KYC policy" / "KYC नीति"; four corner cards, no grey example lines: Customer acceptance / ग्राहक स्वीकृति · Risk management / जोखिम प्रबंधन · Customer identification / ग्राहक की पहचान · Transaction monitoring, record keeping and reporting / लेनदेन निगरानी, record और reporting (this card wider, 2 English lines).
Layout: centre disc (960, 590) r170; cards 700×300 at corners x100–800 / x1120–1820, y170–470 / y700–1000.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | centre stamp on screen, "KYC policy" lettering in |
| 3.10 | — | — | pulse centre on "चार"; draw the four pale link lines |
| 4.40 | — | — | pop card 1 (top-left) |
| 6.00 | — | — | pop card 2 (top-right) |
| 7.48 | — | — | pop card 3 (bottom-left) |
| 9.92 | — | — | pop card 4 (bottom-right); its lines words in |
| 12.58 | — | — | highlight "reporting" on card 4 (leads into the reports); hold all four to the cut |

