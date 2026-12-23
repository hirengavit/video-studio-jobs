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

## s125
Continues: no
Section label: PART 6 · RISK
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 6 opens; risk category decides how deep the check is and how often the review comes — it is not an accusation.
Component: chapter-title — "PART 6 · भाग 6", English "Risk categories and continuing CDD", Hindi "Risk categories और लगातार जाँच", dots "Part 6 of 12 · भाग 6 / 12"; stamp icon a magnifying glass over a passbook, value "06".
Layout: shot #title (chapter title, full frame). Shot #idea: two white cards 760×520 at x 120 and x 1040, y 200: left `magnifying-glass` over `posb-passbook` (scale 0.6) + "जाँच कितनी गहरी"; right `due-date-calendar` (scale 1.1) + "review कितनी बार"; grey band y 820–960 "ये customer पर अपराध का आरोप नहीं".
Shots: [[0,'#title'],[2.35,'#idea']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title shown: stamp, kicker, titles (stamp icon draws 0.2–1.0) |
| 0.33 | — | — | underline the Hindi title on "category" |
| 2.35 | — | — | cut to #idea: left card frame + passbook already there; pop #lens on "customer" |
| 3.96 | — | — | fade "जाँच कितनी गहरी" on "गहरी"; pulse #lens |
| 5.09 | — | — | pop right card + calendar on "review"; fade "review कितनी बार" at 5.33 |
| 6.74 | — | — | slide up grey band "ये customer पर अपराध का आरोप नहीं" |
| 8.98 | — | — | underline "आरोप नहीं" on "नहीं" |

## s126
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The category comes from two numbers: the amount of this transaction, and the customer's combined balance.
Layout: left white card x 100–900, y 170–960, heading "रकम देखिए" (red, 56px) with three event chips stacked (each 700×150, ink icon left): "नया खाता" (`posb-passbook` mini), "certificate की ख़रीद" (small certificate icon drawn), "maturity का credit" (rupee arrow). Big "+" at x 960. Right white card x 1020–1820: heading "कुल balance" with `posb-passbook` + two certificate icons sitting on a shelf line, bracket beneath "सभी खाते + certificates".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both empty cards and headings' frames shown; question "Category कैसे बनती है?" types at top y 200 (52px) |
| 1.42 | — | — | slide chip 1 "नया खाता" on "नया" |
| 3.08 | — | — | slide chip 2 "certificate की ख़रीद" |
| 5.12 | — | — | slide chip 3 "maturity का credit" |
| 7.22 | — | — | fade heading "रकम देखिए"; highlight it on "रकम" |
| 8.44 | — | — | pop "+" |
| 10.06 | — | — | pop passbook and certificates on "सभी" (stagger 0.15) |
| 12.42 | — | — | draw bracket + fade heading "कुल balance" on "कुल" |

## s127
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The risk table, row by row (one beat per row): Low first.
Layout: white table card x 100–1820, y 170–960, red header row (y 170–270): "Category · श्रेणी" | "रकम" | "कुल balance (सभी खाते + certificates)". Three rows 190 tall: #low (y 280), #med (y 480), #high (y 680); column centres x 330 / 900 / 1460. Values 52px Inter, Hindi beneath. Footer grey (y 900): "₹1 lakh = ₹1,00,000 · ₹10 lakh = ₹10,00,000 · Source: SB Order 12/2023 with corrigendum of 29 May 2023".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, header row and empty row lines shown |
| 1.12 | — | — | fade footer source line on "screen" |
| 2.90 | — | — | type "Low risk" (+"कम जोखिम" beneath) in row #low |
| 4.78 | — | — | fade "₹50,000 तक" in amount cell |
| 7.50 | — | — | fade "₹50,000 से ऊपर नहीं" in balance cell |
| 9.24 | — | — | type "Medium risk" (+"मध्यम जोखिम") in #med |
| 11.16 | — | — | fade "₹50,000 से ऊपर" (left half of amount cell) |

