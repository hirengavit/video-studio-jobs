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

## s132
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: High risk adds proof of source of funds — on top of ordinary KYC, not instead of it.
Layout: red stamp card x 120–820, y 200–900: "High risk" (white 72px) / "उच्च जोखिम" (pale yellow). Right: equation row y 420: "KYC" chip (white, ink) + "+" + yellow-bordered chip "Source of funds" / "पैसे का स्रोत" (proof). Under it y 700: "KYC के अलावा, उसकी जगह नहीं" (48px). Grey caption y 880: "कौन से papers? →".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | red High risk card shown |
| 0.98 | — | — | pop "Source of funds" chip (Hindi beneath at 1.6) |
| 2.78 | — | — | stamp postmark "अनिवार्य" on chip's corner |
| 4.40 | — | — | slide in "KYC" chip from left, then pop "+" at 4.86 |
| 5.68 | — | — | fade "KYC के अलावा," |
| 6.82 | — | — | fade ", उसकी जगह नहीं"; underline "नहीं" at 7.64 |
| 9.98 | — | — | fade grey caption "कौन से papers चलते हैं →" on "list" |

## s133
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Source-of-funds list (all 8 papers from the notes), in three kinds; this scene: kinds 1 and 2.
Layout: heading y 200 "Source of funds — मान्य papers" (red 56px). Three white columns y 280–860: #k1 x 100–620 "1 · Statement" with `invoice-sheet` icon, line "Bank या post office statement", Hindi "जिसमें पैसा आता दिखे"; #k2 x 660–1180 "2 · Income-tax return", "पिछले 3 financial years में से किसी का", Hindi "इस निवेश का साथ दे"; #k3 x 1220–1820 "3 · Property / विरासत" (5 items next scene). Bottom band y 890–980 (empty until s134).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and three empty column frames with numbers 1·2·3 |
| 0.94 | — | — | pulse numbers on "तीन" (stagger 0.15) |
| 2.00 | — | — | draw invoice icon + type "Bank या post office statement" in #k1 |
| 4.28 | — | — | fade Hindi "जिसमें पैसा आता दिखे" |
| 6.00 | — | — | fade "पिछले 3 financial years" in #k2 |
| 9.22 | — | — | type "Income-tax return" title in #k2 |

## s134
Continues: s133
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Kind 2 finishes; kind 3 lists property/inheritance papers; and any document that proves the source.
Layout: #k3 list (44px English, each with a small `indemnity-agreement-paper` tick icon): "Sale deed", "Gift deed", "Will", "Letter of administration", "Succession certificate". Bottom band: "+ कोई भी document जो आय या पैसे का स्रोत साबित करे".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | columns held |
| 0.86 | — | — | fade Hindi "इस निवेश का साथ दे" in #k2 |
| 3.34 | — | — | fade #k3 title "Property / विरासत के papers"; #k1, #k2 colour to grey text |
| 6.12 | — | — | pop "Sale deed" |
| 6.86 | — | — | pop "Gift deed" |
| 8.02 | — | — | pop "Will" ; fade "Letter of administration", "Succession certificate" together at 8.30 (in the list, not spoken) |
| 8.96 | — | — | slide up bottom band text |
| 12.06 | — | — | highlight "स्रोत साबित करे" on "स्रोत" |

