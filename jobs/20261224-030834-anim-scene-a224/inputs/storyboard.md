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

## s022
Continues: s021
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Then the account is closed or treated as closed, from the last day of the month before citizenship ended.
Layout: #right rows: "खाता बंद, या बंद माना" (42); a mini month strip: two month boxes "पिछला महीना" | "citizenship ख़त्म" with a red tick mark at the end of the first box labelled "आख़िरी दिन से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards on screen |
| 0.86 | — | — | slide #rr1 "खाता बंद" on "बंद" |
| 2.36 | — | — | fade #rr1b ", या बंद माना" on "बंद माना" |
| 4.10 | — | — | draw #months; fade #m2 "citizenship ख़त्म" on "Citizenship" |
| 7.22 | — | — | fade #m1 "पिछला महीना" on "पिछले" |
| 8.44 | — | — | draw #lastday tick; fade "आख़िरी दिन से" on "आख़िरी" |

## s023
Continues: s022
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Until closure, interest at the Post Office Savings Account rate. The exam confusion: becoming NRI vs losing citizenship.
Layout: #right adds row "तब तक: Post Office Savings Account की दर से ब्याज". A dark "VS" disc #vs between the two cards (960, 560).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 1.56 | — | — | slide #rr3 on "Post Office" |
| 4.38 | — | — | pop #vs on "Exam" |
| 7.14 | — | — | pulse #left-h on "NRI बनना" |
| 8.84 | — | — | pulse #right-h on "citizenship खोना" |

## s024
Continues: s023
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Two separate events, two results. Then: single and joint; single account = one person's name.
Layout: #compare as s023 plus a yellow-banded line under the VS: "दो अलग घटनाएँ · नतीजे भी अलग". Sub-shot #types at 4.47: heading "Single और joint" (red 56); two white cards x 100–930 / 990–1820, y 300–960: #single "Single account" (Inter bold 64) with `person-icons` #adult and Hindi "एक व्यक्ति के नाम पर"; #joint frame empty.
Shots: [[0, '#compare'], [4.47, '#types']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #two-line; highlight #two-line {words:'अलग'} on "अलग" (0.48) |
| 4.47 | — | — | cut to #types: heading and both card frames |
| 6.19 | — | — | words #single-t "Single account" on "Single" |
| 7.61 | — | — | draw #single-icon; fade #single-hi on "एक व्यक्ति" |

