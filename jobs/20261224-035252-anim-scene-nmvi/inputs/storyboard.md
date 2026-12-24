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

## s165
Continues: no
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The exact STR definition; the first grounds (good faith, reasonable grounds, crime or terror money).
Layout: white doc card #def x120–1800 y180–760, red Hindi heading "संदिग्ध कब?"; Georgia 44px, 5 lines: "A transaction is suspicious where a person acting in good faith / has reasonable grounds to suspect criminal proceeds or terrorist / financing, or where the transaction has unusual or unjustified / complexity or no apparent economic rationale or genuine purpose". Source beneath y775 "SB Order 12/2023, Master Circular No. 2". Gist panel slot y820–980 (s166).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #def card, heading and full Georgia text on screen (fade 0.4) |
| 0.44 | — | — | highlight "good faith" on "ईमानदारी" |
| 2.66 | — | — | highlight "reasonable grounds" on "ठोस" |
| 4.92 | — | — | color "criminal proceeds" to #8a5d00 on "अपराध" |
| 6.98 | — | — | color "terrorist financing" to #8a5d00 on "terrorism" |

## s166
Continues: s165
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: The other grounds (needless complexity, no economic purpose); then items always reported: forged notes, fake securities/documents.
Layout: shot #def = s165 + envelope gist panel y820–980: "सार (gist): ईमानदारी से देखने पर ठोस शक; अपराध या terrorism का पैसा; बेवजह उलझा, या कोई आर्थिक मकसद नहीं". Shot #list: white card x120–1800 y180–980, heading "ये लेनदेन हमेशा record और report", five numbered row slots (rows 3–5 come in s167).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#def'],[7.44,'#list']] |
| 1.22 | — | — | color "unusual or unjustified complexity" to #8a5d00 on "बेवजह" |
| 3.74 | — | — | color "no apparent economic rationale or genuine purpose" to #8a5d00 on "आर्थिक" |
| 4.40 | — | — | fade gist panel |
| 7.44 | — | — | #list heading on screen; row 1 "Forged या counterfeit notes (नकली नोट)" words in |
| 9.88 | — | — | row 2 "नकली securities या documents" words in |

## s167
Continues: s166
Section label: PART 7 · AML REPORTS
In: cut · Framing: wide, static
Idea: …and attempts at them; suspicious deposits, withdrawals, transfers, solvency/indemnity certificate cases too.
Layout: #list as s166; small rupee-note-stack icon at row 1, indemnity-agreement-paper icon (scale 0.25) at row 5.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #list with rows 1–2 |
| 0.92 | — | — | pulse heading word "report" |
| 2.16 | — | — | row 3 "इनकी कोशिश भी" words in |
| 3.42 | — | — | row 4 "संदिग्ध जमा · निकासी · account transfer" words in (gap 0.3, on each word) |
| 7.62 | — | — | row 5 "solvency या indemnity certificate वाले लेनदेन" words in; pop icon |
| 10.56 | — | — | rows 1–4 color to #6f6a63; hold |

