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

## s288
Continues: s287
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: Transfer and pledging ₹100 each; cheque leaves: first 10 free per calendar year, then ₹2 a leaf; calendar year, not financial year.
Layout: same columns; cheque-leaf (scale 0.4) icon top of #gC; note #cal under #gC row: "Calendar year ✓ · financial year ✗" (green tick / slate strike).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #gA rows to grey; Transfer row color ink |
| 0.94 | — | — | Pledging row color ink |
| 2.46 | — | — | highlight both "₹100" |
| 3.12 | — | — | #gB to grey; cheque row color ink; pop cheque-leaf |
| 6.24 | — | — | highlight "10 free" |
| 7.48 | — | — | highlight "₹2/leaf" |
| 9.12 | — | — | fade #cal "Calendar year" green tick; strike "financial year" slate at 10.34 |

## s289
Continues: s288
Section label: PART 12 · IPPB AND FEES
In: cut · Framing: wide, static
Idea: A free personalised cheque book still pays for leaves after 10; changing or cancelling nomination has no fee from 2 April 2025.
Layout: cheque-book (scale 0.35) beside cheque-leaf in #gC with grey note "free पहुँचे, फिर भी 10 के बाद charge"; nomination row in #gB gets a postmark "2 April 2025 से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop cheque-book on "Personalised" |
| 2.64 | — | — | fade note; underline "10 के बाद" at 3.32 |
| 6.14 | — | — | #gC to grey; nomination row color ink on "nomination" |
| 8.44 | — | — | stamp postmark "2 April 2025 से" on "2" |
| 11.04 | — | — | highlight "no fee" on "कोई fee" |

## s290
Continues: no
Section label: PART 12 · IPPB AND FEES
In: fade 0.4 · Framing: wide, static
Idea: A forms trap begins with GSPR Form 10; all five forms on one card.
Layout: red banner #trap (x 100–1820, y 170–290) with yellow triangle and "Forms का trap" white 52. White list card (x 100–1820, y 320–980), 5 rows (term Inter 48 bold left x 160, Hindi meaning 40 right x 760): #f1 "GSPR Form 1" · "खाता खोलना"; #f5 "GSPR Form 5" · "transfer का application"; #f10 "GSPR Form 10" · "nomination बनाना, बदलना, रद्द"; #f12 "GSPR Form 12" · "संचालन का अधिकार (शारीरिक अक्षमता)"; #fsb "SB-10(b)" · "department का transfer form". Meanings hidden till spoken.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card frame + 5 form names (grey) on |
| 1.34 | — | — | slide #trap from up on "trap"; draw triangle |
| 2.48 | — | — | #f10 name color ink + soft band on "GSPR" |

