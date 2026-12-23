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

## s035
Continues: no
Section label: PART 2 · MINORS AND GUARDIANS
In: wipe 0.6 (from right) · Framing: wide, static
Idea: Part 2 opens on its title, then the "Guardian may be" list starts (all three rows on screen).
Component: chapter-title — "PART 2 · भाग 2", "Part 2 of 12"; title "Minors, Guardians" / "Minor, guardian और सहायता से संचालन"; stamp icon: `person-icons` #guardian, value "02". Shrinks to a left strip at 1.94.
Layout: 0–1.9 chapter title full frame. From 1.94: title card shrinks to a slim strip x 80–560 (stamp + "PART 2"); right a white list card #gcard x 620–1840, y 170–980: heading "Guardian कौन हो सकता है" (red, 52px); three rows (#g1–#g3), each with a red number badge: "Either parent / माता या पिता", "Person entitled by law / कानून से property की देखभाल का हकदार" (small grey "जब माता-पिता न हों या असमर्थ हों"), "Court-appointed guardian / court का नियुक्त guardian".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title present; draw stamp icon |
| 1.94 | — | — | move title to left strip; slide #gcard from right on "screen"; all three rows fade in |
| 3.08 | — | — | highlight #g1 on "माता" |
| 7.56 | — | — | highlight #g2 on "कानून" (#g1 band stays, row 1 text to grey) |

## s036
Continues: s035
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: Third guardian type; then "the account belongs to the person on whose behalf it opened" — and the wrong option crossed.
Layout: same list card x 620–1840 for 0–2.9. At 2.96 sub-shot #own: left `person-icons` #guardian at x 260–760, y 300–720 scaled 2.2; right a passbook (`posb-passbook`, scale 0.9, centre 1300, 420) with a sand name strip "Minor का खाता" (48px) and a yellow tag on the child figure "मालिक" ; below, a slate option chip #wrong x 700–1840, y 800–940: "Guardian + Minor का joint खाता".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list card held; highlight #g3 on "court" (0.46) |
| 2.96 | — | — | shots: [[0,'#list'],[2.96,'#own']]; draw passbook and figures |
| 4.92 | — | — | pop yellow tag "मालिक" onto the child on "व्यक्ति" |
| 7.46 | — | — | fade in #wrong on "Option" |

## s037
Continues: s036
Section label: PART 2 · MINORS AND GUARDIANS
In: cut · Framing: wide, static
Idea: The joint-account option is wrong; then who operates a minor's account: guardian, or a minor of 10+ himself.
Layout: 0–1.3 #own as before. At 1.38 new card #minor: two white columns x 120–940 and 980–1800, y 200–960. Left: `person-icons` #guardian (scale 1.6) above "Guardian खोले और चलाए"; right: #child figure with a red stamp badge "10+" above "Minor खुद (10 साल पूरे)". Under both, an envelope strip "जहाँ scheme अनुमति दे" (#cond1, #cond2).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #own held; strike #wrong + slate cross on "गलत" (0.34) |
| 1.38 | — | — | shots: [[0,'#own'],[1.38,'#minor']]; heading "Minor का खाता" fades in |
| 3.88 | — | — | draw left column on "Guardian" |
| 5.62 | — | — | fade #cond1 on "जहाँ scheme" |
| 7.94 | — | — | stamp "10+" badge on "10"; draw right column |
| 10.78 | — | — | fade #cond2 on "जहाँ" |

