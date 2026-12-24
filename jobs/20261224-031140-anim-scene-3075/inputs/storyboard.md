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

## s025
Continues: s024
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Joint account = more than one person; General Rules definition: up to 4 persons.
Layout: #joint card: "Joint account" (64), `person-icons` #group, Hindi "एक से ज़्यादा व्यक्तियों के नाम पर". Under both cards a white doc strip #def (x 100–1820, y 800–980): "General Rules की परिभाषा: joint account, 4 व्यक्तियों तक" with a big red "4".
(Cards shorten to y 300–760.)
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | words #joint-t on "Joint" |
| 0.86 | — | — | draw #group-icon; fade #joint-hi |
| 3.30 | — | — | fade #def; words #def-t on "General Rules" |
| 6.72 | — | — | count #def-4 "4" on "4" |

## s026
Continues: s025
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: But each scheme sets how many holders; ordinary Post Office Savings Account: maximum 3 adults.
Layout: as s025; on #joint card a soft-yellow chip #posa (x 1010–1800, y 640–750): "Ordinary POSA: maximum 3 adults" with big "3". #def stays.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout held |
| 1.96 | — | — | underline #def-t {words:'परिभाषा'} on "हर scheme" |
| 4.32 | — | — | pop #posa on "Ordinary" |
| 7.46 | — | — | count #posa-3 "3" on "3"; pulse |

## s027
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Exam trap: "POSA – 4 holders" is wrong; 4 is only the definition's upper limit. Then the operation table.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल", line "POSA में 4 holders?"; two cards: left "परिभाषा · ऊपरी सीमा" stamp "4", right (tricky, yellow border) "Ordinary POSA" stamp "3"; remember bar "POSA: maximum 3 adults". No Hindi-under-English sentences beyond terms.
Layout: sub-shot #trap (full) then #ops at 8.49: heading "चलाने के तरीके" (red 56, y 200); table card x 100–1820, y 280–900, red header row ("खाता" | "कौन चलाएगा"), three rows 190 tall: Single — "खाताधारक (guardian या authorised operation के नियमों के अधीन)"; Joint A — "सभी holders, या सभी जीवित holders, मिलकर"; Joint B — "कोई भी holder, या कोई भी जीवित holder, अकेले". Terms Inter bold 56, Hindi 42.
Shots: [[0, '#trap'], [8.49, '#ops']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner + both cards on screen |
| 1.82 | — | — | pulse #stamp-4 on "4 holders" |
| 4.00 | — | — | strike #trap-line (slate) on "गलत" |
| 5.28 | — | — | fade #remember bar on "सिर्फ" |
| 8.49 | — | — | cut to #ops: heading + table header |
| 10.87 | — | — | fade #row-s #row-a #row-b {stagger 0.15} on "table" |

