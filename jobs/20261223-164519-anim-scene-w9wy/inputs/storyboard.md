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

## s206
Continues: no
Section label: PART 9 · BO eKYC
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 9 opens: from 22 June 2026 set Aadhaar-authenticated POSB work also happens in Branch Offices, through DREAM.
Component: chapter-title — "PART 9 · भाग 9", "Part 9 of 12", title "BO eKYC & interoperability" / "Branch Office में eKYC और interoperability"; stamp icon a small post-office building; value "09"; add a round red postmark "22.06.2026 से" beside the subtitle.
Photo: branch-post-office-india-cutout — shot #bo: paper cut-out (h 560, tilt -2°, white border) at left x 140–840; else draw office-building-icon at scale 2.
Layout: shot #bo right: phone-fingerprint #ph (x 1400, y 620) with "DREAM" written on its screen 56px; label above "Branch Office" 56px + "शाखा डाकघर" 36px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[5.39,'#bo']]; title shown |
| 0.41 | — | — | stamp postmark "22.06.2026 से" on "June" |
| 5.39 | — | — | photo shown; label fades on "Branch" (6.07) |
| 8.51 | — | — | pop #ph; type "DREAM" on its screen |

## s207
Continues: s206
Section label: PART 9 · BO eKYC
In: cut · Framing: wide
Idea: DREAM stands for Digital Rural Enterprise Application for Mobiles; what came to the BO: first, conversion of old CIFs to eKYC.
Layout: shot #bo continues; term strip #full (x 960–1840, y 860–980): "Digital Rural Enterprise Application for Mobiles" 44px. Shot #list: heading "BO में क्या आया?" red 60px (y 200); white card (x 160–1760, y 300–900) rows: #l1 "पुराने CIF का eKYC में conversion"; #l2, #l3 later.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo + phone held |
| 0.79 | — | — | words #full, gap 0.4, on "Digital" (D, R, E, A, M underlined in yellow at 4.01) |
| 5.40 | — | — | shots → '#list' on "BO"; heading + card |
| 6.82 | — | — | words #l1 on "पुराने"; highlight "conversion" at 9.40 |

## s208
Continues: s207
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Biometric deposits into eligible POSA, RD and SSA; biometric withdrawals from eligible POSA.
Layout: #list card; #l2 "Biometric जमा: eligible POSA, RD, SSA"; #l3 "Biometric निकासी: eligible POSA"; biometric-scanner #sc small at right of rows (x 1560, scale 0.6).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #l1 held |
| 0.42 | — | — | words #l2 on "POSA"; chips "RD" (1.78), "SSA" (2.96) pop |
| 4.48 | — | — | pop #sc on "biometric" |
| 5.90 | — | — | words #l3 on "और eligible POSA" |

