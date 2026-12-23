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

## s130
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The exam trap: "combined balance not more than ₹10 lakh" is wrong; never classify an old customer by a small new deposit.
Component: myth-fact — myth line "कुल balance ₹10 lakh से ज़्यादा नहीं" (struck through in slate on "नहीं", slate cross); grey reason line "High risk की शर्त उल्टी पढ़ी". Fact card: "पुराने customer: सिर्फ नई छोटी जमा मत देखिए", "सारी जमा" on yellow band (lands next scene); no English reason lines; green postmark "सही".
Layout: myth card x 140–1780, y 180–500; fact card y 560–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card with slate "MYTH · भ्रम" pill shown, empty |
| 0.76 | — | — | type the myth line |
| 3.62 | — | — | strike words "ज़्यादा नहीं" (slate) |
| 4.86 | — | — | pop slate cross on "गलत" |
| 5.91 | — | — | slide up fact card with green "FACT · सही" pill on "पुराने" |
| 7.13 | — | — | fade line "पुराने customer की category:" |
| 8.45 | — | — | fade "सिर्फ नई छोटी जमा देखकर नहीं" |
| 8.83 | — | — | underline "नई छोटी जमा" (yellow) on "छोटी" |

## s131
Continues: s130
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Look at all deposits together; a maturity credit is judged on the balance after the credit.
Layout: myth card fades to grey (stays); fact card gets line 3; at 2.62 a right-side strip inside fact card: maturity → passbook diagram (certificate icon → arrow → `posb-passbook` scale 0.35) with "credit के बाद वाला balance".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards held |
| 0.44 | — | — | fade "सारी जमा साथ देखिए" and highlight "सारी जमा" on "सारी"; stamp green postmark "सही" at 1.76 |
| 2.86 | — | — | draw certificate icon + arrow on "maturity" |
| 4.24 | — | — | pop passbook on "savings" |
| 7.18 | — | — | fade "credit के बाद वाला balance" under the passbook on "credit" |
| 8.34 | — | — | highlight "बाद वाला balance" on "balance" |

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

