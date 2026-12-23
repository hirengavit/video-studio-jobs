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

## s110
Continues: no
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Self-attestation; who may attest for an illiterate customer (list of four).
Layout: Left: attest-receipt-card #arc (x 120–860, y 220–890, scale 0.86), header "Illiterate customer"; thumb-mark #thumb in its mark box. Right white card (920–1800, 200–990), red heading "कौन attest कर सकता है": #w1 "Gazetted Officer", #w2 "Sarpanch of the Gram Panchayat / ग्राम पंचायत का सरपंच", #w3 "Postal staff", #w4 "Gramin Dak Sevak / ग्रामीण डाक सेवक" (rows 3–4 grey until s111). Before 4.32: centre id-card copy #copy with Caveat signature.
Sub-shots: #self 0.00 · #ill 4.32
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #copy on screen, label "Document की copy" |
| 2.96 | — | — | write signature on #copy; label "self-attestation" fades |
| 4.32 | — | — | cut to #ill: #arc, heading, four grey rows |
| 5.60 | — | — | pop #thumb on "copies" |
| 6.60 | — | — | color #w1 to ink |
| 8.20 | — | — | color #w2 to ink |

## s111
Continues: s110
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Postal staff and GDS; the agent adds three details.
Sub-shots: #ill 0.00 · #agent 4.52
Layout: #agent: consent-form-sheet copy (x 160–620, y 240–860) with an attest stamp area; right white card (720–1800, 220–960), pill "Agent adds"; rows #g1 "dated signature / तारीख के साथ signature", #g2 "agency number", #g3 "agency-validity date / agency की validity date".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ill held; color #w3 to ink |
| 1.62 | — | — | color #w4 to ink |
| 2.96 | — | — | underline heading "attest" |
| 4.52 | — | — | cut to #agent; pill on screen |
| 5.92 | — | — | slide #g1; write signature on the copy |
| 7.94 | — | — | slide #g2 |
| 9.44 | — | — | slide #g3 |

## s112
Continues: s111
Section label: PART 5 · COUNTER CHECKS
In: cut · Framing: wide, static
Idea: Agent's attestation is in addition, not instead; then five verification tasks.
Sub-shots: #agent 0.00 · #ver 7.32
Layout: #agent + envelope band (100–1820, 900–1000) #rem "agent का attestation + customer का attestation (जगह नहीं)". #ver: white card (100–1820, 170–1000), red heading "Verification के पाँच काम"; five rows 145 tall from y 270, all grey: #v1 "नाम ↔ identity document", #v2 "पता ↔ स्वीकार हुआ address proof", #v3 "Risk category के documents + source of funds", #v4 "हर copy attested", #v5 "KYC Documents verified & attached + तारीख वाला signature (BPM, SPM या Supervisor)".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #agent held |
| 1.00 | — | — | slide #rem from down on "agent" |
| 4.66 | — | — | highlight "+" phrase on "अलावा" |
| 6.36 | — | — | underline "जगह नहीं" on "नहीं" |
| 7.32 | — | — | cut to #ver; heading and five grey rows |
| 8.34 | — | — | pulse heading on "पाँच" |

