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

## s012
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 1 opens; first term: Depositor, with its exact definition.
Component: chapter-title — "PART 1 · भाग 1", English "Eligibility, single and joint accounts", Hindi "पात्रता, single और joint खाते", "Part 1 of 12 · भाग 1 / 12", stamp icon passbook, value "01"; drop the subtitle.
Layout: sub-shot #ch (chapter title, full frame) then #term at 1.30: left red stamp card #k (x 100–700, y 200–640) "Depositor" (Inter bold 80) / "जमाकर्ता" (48); right white document card #doc (x 760–1820, y 200–700), Georgia 46: "A depositor is an individual by whom, or on whose behalf, money has been deposited", source grey "Government Savings Promotion Act, 1873, Sec. 3", gist "सार (gist): जिसने पैसा जमा किया, या जिसकी ओर से जमा हुआ" (40). Envelope strip #own (x 100–1820, y 740–980).
Shots: [[0, '#ch'], [1.30, '#term']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title complete |
| 1.30 | — | — | cut to #term: #k and #doc frame; words #k-en "Depositor" |
| 2.08 | — | — | fade #doc-text, #doc-src |
| 3.78 | — | — | highlight #doc-text {words:'by whom'} on "जिसने" |
| 6.18 | — | — | highlight #doc-text {words:'on whose behalf'} on "जिसकी ओर से" |
| 7.66 | — | — | fade #gist |
| 8.70 | — | — | fade #own; words #own-a "खाता चलाने वाला" on "खाता" |

## s013
Continues: s012
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: The operator isn't always the owner (minor's account run by guardian). Then term 2: Accounts Office.
Layout: #term as s012. In #own: "खाता चलाने वाला ≠ हमेशा पैसे का मालिक" (Hindi 48) left; right `person-icons` #guardian (scale 0.7) with labels "guardian चलाता है" and "पैसा minor का" with a ₹ disc beside the child. Sub-shot #ao at 8.30: red stamp card "Accounts Office" / "लेखा कार्यालय" (x 100–760, y 200–620) with `office-building-icon` under the words; right white card #duties (x 820–1820, y 200–960) heading "वो office जिसे खाता खोलने का अधिकार है".
Shots: [[0, '#term'], [8.30, '#ao']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #own-a on screen |
| 0.44 | — | — | words #own-b "≠ हमेशा पैसे का मालिक" on "पैसे"; underline #own-b {words:'मालिक'} on "मालिक" (1.18) |
| 2.66 | — | — | draw #guardian-icon on "जैसे" |
| 4.22 | — | — | fade #lab-g "guardian चलाता है" on "guardian" |
| 5.98 | — | — | pop #rupee; fade #lab-m "पैसा minor का" on "पैसा" |
| 8.30 | — | — | cut to #ao: stamp card + building icon; words "Accounts Office" |
| 10.24 | — | — | fade #duties card + heading on "office" |

## s014
Continues: s013
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: What the Accounts Office does: four duties.
Layout: #ao; in #duties four rows (Hindi 46, red dot, ink icon right): "पात्रता जाँचता है" (magnifier icon), "documents लेता है" (sheet icon), "records रखता है" (`record-box-file` small), "scheme की सेवाएँ देता है" (passbook icon).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen; underline #duties-h {words:'अधिकार'} on "अधिकार" (2.14) |
| 3.52 | — | — | slide #d1 {from:'right'} on "पात्रता" |
| 5.28 | — | — | slide #d2 on "documents" |
| 6.64 | — | — | slide #d3 on "records" |
| 8.52 | — | — | slide #d4 on "scheme" |
| 10.69 | — | — | hold all four to the cut |

