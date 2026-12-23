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

## s155
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: First report, CTR; the first of its two kinds of cash transaction, on the document card.
Layout: left stamp #ctr x100–640 y180–560: "CTR" huge, "Cash Transactions Report", Hindi "नकद लेनदेन रिपोर्ट". Right white doc card #doc x700–1840 y180–780 (#ead9a8 border), heading "CTR: दो तरह के cash लेनदेन" (red), row ① and row ② slots, source beneath y800: "SB Order 12/2023, Master Circular No. 2" (grey). Left space below stamp y600–990 kept for s157.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ctr stamp frame on screen; "CTR" lettering at 1.44 |
| 2.88 | — | — | type "Cash Transactions Report"; fade Hindi at 4.12 |
| 4.94 | — | — | slide #doc from right with heading and source |
| 5.56 | — | — | pop badges ① ② (empty rows) |
| 7.94 | — | — | row ①: reveal Georgia "A cash transaction of more than Rs. 10 lakh" |
| 12.22 | — | — | highlight words "more than" on "ज़्यादा" |

## s156
Continues: s155
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The second kind: connected transactions, each below ₹10 lakh, within one calendar month.
Layout: as s155; row ① dims to grey; row ② Georgia, 3 lines: "A series of cash transactions individually below Rs. 10 lakh / that are integrally connected, occur within / 1 calendar month, and together exceed Rs. 10 lakh".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s155 layout; color row ① to #6f6a63 |
| 0.98 | — | — | row ② line 1 reveal |
| 1.58 | — | — | line 2 reveal; highlight "integrally connected" on "जुड़े" |
| 4.88 | — | — | pulse "below Rs. 10 lakh" (on "₹10") |
| 7.16 | — | — | line 3 reveal |
| 7.92 | — | — | highlight "1 calendar month" on "calendar" |

## s157
Continues: s156
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: …and together above ₹10 lakh; this closes the split-the-money escape.
Layout: as s156. Hindi gist strip inside #doc foot y690–770: "सार (gist): एक लेनदेन ₹10 lakh से ज़्यादा, या जुड़े लेनदेन एक महीने में कुल ₹10 lakh से ज़्यादा" (2 lines, 34px; card grows to y800, source moves to y820). Envelope panel #split under the stamp x100–640 y600–990: three small rupee-note-stack, Hindi "रकम तोड़कर बचना?" then "बंद".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s156 layout |
| 0.62 | — | — | underline "together exceed Rs. 10 lakh" on "मिलाकर" (the screen's one mark) |
| 2.86 | — | — | fade gist strip |
| 4.28 | — | — | pop #split panel; pop the three small stacks, stagger 0.15 |
| 5.54 | — | — | words "रकम तोड़कर बचना?" |
| 7.16 | — | — | stamp red postmark "बंद" across the panel on "बंद" |

