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

## s221
Continues: no
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: Non-eKYC customers keep the normal form-based way; opening and closing accounts stay with the BO's existing process.
Layout: left consent-form-sheet #f (x 420, y 600, scale 1.2), header band "Form"; right card (x 860–1820, y 240–940): #n1 "Non-eKYC customers: form वाला सामान्य तरीका जारी"; #n2 "नया खाता खोलना और बंद करना: BO की मौजूदा process".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #f and card shown; "Non-eKYC" term in #n1 visible |
| 1.90 | — | — | rest of #n1 words on "form"; highlight "सामान्य तरीका" at 2.80 |
| 5.33 | — | — | words #n2 on "नया खाता" |
| 8.85 | — | — | underline "मौजूदा process" |

## s222
Continues: no
Section label: PART 9 · BO eKYC
In: cut · Framing: wide, static
Idea: New account on an eKYC CIF uses SB-eKYC-AOF; a joint account where any depositor's CIF is non-eKYC uses the regular SB-AOF.
Component: compare-cards — two cards, no VS question line in English: left red band "SB-eKYC-AOF" + "eKYC CIF से नया खाता"; right yellow band "SB-AOF" + "joint खाता: कोई भी depositor non-eKYC"; each card holds a consent-form-sheet (scale 0.5); no takeaway band.
Layout: cards x 140–900 and 1020–1780, y 220–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both card frames shown, bands blank |
| 0.76 | — | — | left "eKYC CIF से नया खाता" words on "CIF" |
| 3.54 | — | — | type "SB-eKYC-AOF" on left band |
| 7.06 | — | — | right line words on "नए joint"; highlight "किसी भी depositor" at 8.54 |

## s223
Continues: s222
Section label: PART 9 · BO eKYC
In: cut · Framing: wide → new card
Idea: Then regular SB-AOF. Daily checks: after a network error, check status before retrying.
Component: step-list — title "रोज़ की जाँच", 4 steps: "Network error → दोबारा try से पहले status देखें"; "Pending लेनदेन: status check, Daily Transaction Report से पहले"; "Voucher वाली entries vouchers से मिलाएँ"; "Report + vouchers Account Office भेजें · BO Daily Account, BO Journal में दर्ज"; no chip.
Layout: shot #chk: step cards x 160–1500, y 250–970; invoice-sheet #inv at right (x 1680, y 640, scale 0.8).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card: "non-eKYC" words in |
| 1.90 | — | — | type "SB-AOF" on right band |
| 4.72 | — | — | shots → '#chk' on "रोज़"; title + #inv |
| 6.34 | — | — | step 1 words on "Network error" |

