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

## s137
Continues: no
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: Two different conditions at ₹10 lakh: risk table says "above"; eKYC form says "₹10 lakh or more". Worked boundary.
Layout: two white cards y 180–620: left x 100–940 "Risk table · High" / "₹10 lakh से ऊपर" (big 64px); right x 980–1820 "eKYC form · source of funds" / "₹10 lakh या उससे ज़्यादा". Worked line card y 680–960 (envelope #f3ead6): line 1 "ठीक ₹10 lakh → रकम से high risk नहीं"; line 2 (next scene) "eKYC form: source of funds फिर भी चाहिए".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown full (carried meaning from table); right card frame + title |
| 3.20 | — | — | pop "₹10 lakh" on right card |
| 4.22 | — | — | fade "या उससे ज़्यादा"; underline "या उससे" (yellow) at 4.7 |
| 6.02 | — | — | slide up envelope worked card; type "ठीक ₹10 lakh" on "ठीक" |
| 7.96 | — | — | fade "→ रकम से high risk नहीं" |
| 10.66 | — | — | fade "eKYC form:" (line 2 start) |

## s138
Continues: s137
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: The source-of-funds rule still applies: two separate conditions, both to be met. Then PEP is introduced.
Component: key-term (shot #pep) — "PEP" big, "Politically Exposed Person" / "राजनीतिक रूप से प्रभावशाली व्यक्ति"; drop exam pill and chain.
Shots: [[0,'#bound'],[6.30,'#pep']]
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #bound held from s137 |
| 0.00 | — | — | fade "source of funds फिर भी चाहिए" completing line 2; highlight it at 1.74 "लागू" |
| 2.94 | — | — | pop green ticks on both top cards ("दोनों माननी") at 4.56, stagger 0.3 |
| 6.30 | — | — | cut to #pep: red stamp card frame shown |
| 6.52 | — | — | pop "PEP" on "PEP" |
| 8.50 | — | — | type "Politically Exposed Person" |
| 9.86 | — | — | fade Hindi "राजनीतिक रूप से प्रभावशाली व्यक्ति" |

## s139
Continues: s138
Section label: PART 6 · RISK
In: cut · Framing: wide, static
Idea: PEP definition: a prominent public function entrusted by a foreign country, now or earlier; four kinds of examples.
Layout: #pep stamp card (left x 100–760) stays; white meaning card right x 800–1820, y 180–560: "जिसे किसी विदेशी देश ने" / "अभी या पहले" / "बड़ा public काम सौंपा हो". Examples card y 600–980 (2×2 grid, 4 items, English 44px): "Senior politicians" · "Senior Government, judicial or military officers" · "Senior executives of State-owned corporations" · "Important political-party officials".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card held; meaning card frame slides in at 0.2 |
| 1.70 | — | — | fade "जिसे किसी विदेशी देश ने"; highlight "विदेशी देश" at 2.08 |
| 3.52 | — | — | fade "अभी या पहले" |
| 4.88 | — | — | fade "बड़ा public काम सौंपा हो" |
| 7.34 | — | — | slide up examples card with heading "चार तरह के उदाहरण" |
| 8.92 | — | — | pop all four example items (stagger 0.2) |

