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

## s015
Continues: no
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: Who may open: a resident adult Indian citizen, on the scheme's terms; a guardian may too.
Photo: india-post-savings-passbook — paper cut-out, white border, tilted 2°, at x 1360–1800, y 220–760, credit beneath; else draw `posb-passbook` there.
Layout: heading "कौन खाता खोल सकता है" (red 56, x 100, y 210). Left list x 100–1260, three rows (y 300/520/740, each 200 tall white cards): #r1 `person-icons` #adult + "India में रहने वाला adult Indian citizen" (Hindi/English 46) + grey chip "scheme की शर्तों पर"; #r2 #guardian icon + "Guardian भी, की ओर से:" (sub-items next scene).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen; photo in |
| 1.16 | — | — | fade #r1 card; draw #r1-icon on "खाता" |
| 1.94 | — | — | words #r1-t on "India" |
| 6.07 | — | — | pop #r1-chip "scheme की शर्तों पर" on "scheme" |
| 7.73 | — | — | fade #r2 card; draw #r2-icon; words #r2-t "Guardian भी खोल सकता है" on "Guardian" |

## s016
Continues: s015
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: The guardian opens on behalf of a minor or a person with mental illness or intellectual disability; both must be resident Indian citizens.
Layout: as s015; #r2 gets two chips under its line: "minor की ओर से" and "mental illness या intellectual disability वाले व्यक्ति की ओर से" (Hindi 40, wraps to 2 lines inside the card). Green-edged note strip #both under #r2 in the photo column bottom (x 1360–1800, y 800–980): "दोनों resident Indian citizen".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop #r2-c1 "minor की ओर से" on "minor" |
| 1.75 | — | — | pop #r2-c2 on "mental illness" |
| 7.19 | — | — | pulse #r2-icon on "guardian" |
| 9.22 | — | — | fade #both; words #both-t on "दोनों" |

## s017
Continues: s016
Section label: PART 1 · ELIGIBILITY AND JOINT
In: cut · Framing: wide, static
Idea: A minor who has completed 10 years may open and operate, if the scheme allows. Then a warning about Aadhaar.
Layout: #r3 (y 740): `person-icons` #child + big "10" (red, 80) + "साल पूरे कर चुका minor: खुद खोले और चलाए" + chip "अगर scheme अनुमति दे". Sub-shot #aad at 8.08: heading "एक बात साफ़ रखिए" (red 56); left `id-card` scale 1.8 at (520, 560) with "Aadhaar" written in its title strip; right panel x 900–1800 for lines.
Shots: [[0, '#elig'], [8.08, '#aad']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fade #r3 card; draw #r3-icon |
| 0.31 | — | — | count #r3-10 "10" on "10" |
| 2.68 | — | — | words #r3-t on "खुद" |
| 5.80 | — | — | pop #r3-chip on "scheme" |
| 8.08 | — | — | cut to #aad: heading |
| 10.02 | — | — | pop #aad-card on "Aadhaar" |

