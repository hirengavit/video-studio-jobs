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

## s083
Continues: s082
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: "2 months" lands; then the exact rule text with its two key words.
Sub-shots: #table 0.00 · #doc 2.96
Layout: #table = s082 card plus #r5 slate footer "else account non-operational until PAN" / "वरना PAN आने तक खाता non-operational" (y 920). #doc: white document card (140–1780, 180–760), Georgia 50px: "…within 2 months from the earliest occurrence…" / "…The balance at any time in the account exceeds Rs. 50,000…"; grey source "GSP General Rules, 2018 · Rule 6(1)(b) · G.S.R. 238(E), 31 March 2023"; "सार (gist): सीमा पार होते ही, सबसे पहली घटना से 2 महीने में PAN". #chip1 sand chip below (y 880): "Exceeds = सीमा से ऊपर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #table held |
| 0.68 | — | — | pulse "2 months" pill in #r4; fade #r5 |
| 2.96 | — | — | cut to #doc (card, text, source on screen) |
| 5.56 | — | — | highlight words "exceeds" (#fde9a6) |
| 6.70 | — | — | highlight words "earliest" |
| 7.78 | — | — | pop #chip1 on "Exceeds" |

## s084
Continues: s083
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Exactly ₹50,000 does not cross; the earliest event fixes the clock.
Layout: #doc held top; chips row y 840–980: #chip1 held (left, x 140–620), #chip2 "₹50,000 ठीक → सीमा पार नहीं" (x 660–1180, slate cross), #chip3 "Earliest = सबसे पहली घटना" (x 1220–1780). Then #line "बाद की घटना → 2 महीने फिर से शुरू नहीं" replaces nothing: sits on a soft yellow band under the doc text (y 700).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #doc, #chip1 held |
| 1.00 | — | — | pop #chip2 on "₹50,000" |
| 3.36 | — | — | draw slate cross in #chip2 on "नहीं" |
| 4.16 | — | — | pop #chip3 on "Earliest" |
| 7.02 | — | — | reveal #line from left on "एक सीमा" |
| 12.08 | — | — | underline "शुरू नहीं" in #line |

## s085
Continues: no
Section label: PART 4 · PAN
In: cut · Framing: wide, static
Idea: Worked example, built line by line.
Layout: Heading "एक example" (red, y 220). Left: two due-date-calendar pages #cal1 (x 160, y 300, scale 1.1; band label "July", day cell "10") and #cal2 (x 160, y 660 … stacked, band "August", cell "20"). Right white card (620–1800, 300–940): #e1 "10 July · balance ₹50,100" (y 430), #e1b "→ 2 months start" (y 520); #e2 "20 Aug · credits cross ₹1,00,000" (y 720), #e2b "→ no restart" (y 810).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and empty card on screen |
| 1.30 | — | — | pop #cal1; draw its yellow ring on "10" |
| 2.24 | — | — | type #e1 on "balance" |
| 3.56 | — | — | highlight "₹50,100" in #e1 |
| 5.44 | — | — | pop #cal2 on "20" |
| 6.44 | — | — | type #e2 on "साल" |
| 7.68 | — | — | highlight "₹1,00,000" in #e2 |

