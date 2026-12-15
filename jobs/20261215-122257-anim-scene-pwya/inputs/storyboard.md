# Storyboard · POSB · CBS, Finacle and digital banking (402 scenes, ~72 min)

No character anywhere: no rig, no person. Every scene is an animated lecture slide on the cream canvas (#fbf7ee), ink #2b2622, using the kit frame (section label top left, series pill top right; the app draws both). Main element fills the area below the header (y 150–1000, x 80–1840). Hindi ≥ 32 px (body 40–48 px), English terms bold, big, with their Hindi translation beneath ~0.5 s later. Highlight = yellow only; correct/allowed = green; wrong/not = slate strike + slate cross. Denied moves: smear, ticker, scatter, spin, float, wiggle, shake, bounce, flip, letters. Entrances used: pop, fade, slide, reveal, draw, type, words, stamp (verdicts/postmarks only), grow, count; marks: highlight, underline, strike, color, pulse.

## Shared

Series tag: POSB · CBS (every scene; never changes).

Section labels (English, uppercase in the frame; one per part, unchanged within the part):
- s001–s009: INTRODUCTION · LECTURE MAP
- s010–s035: PART 1 · CBS, FINACLE & IDENTITY
- s036–s060: PART 2 · FINACLE COMMANDS
- s061–s063: RECAP · PARTS 1–2
- s064–s082: PART 3 · DAY CLOSURE & REPORTS
- s083–s099: PART 4 · ATM & EMV CARDS
- s100–s103: RECAP · PARTS 3–4
- s104–s119: PART 5 · NEFT, RTGS & IFSC
- s120–s130: PART 6 · NEFT CHARGES & LIMITS
- s131–s134: RECAP · PARTS 5–6
- s135–s162: PART 7 · INTERNET & MOBILE BANKING
- s163–s183: PART 8 · PERSONALISED CHEQUE BOOK
- s184–s188: RECAP · PARTS 7–8
- s189–s206: PART 9 · IPPB DIGITAL CHANNELS
- s207–s225: PART 10 · IPPB SWEEP & AEPS
- s226–s230: RECAP · PARTS 9–10
- s231–s253: PART 11 · E-KYC CONSENT & CIF
- s254–s272: PART 12 · AADHAAR TRANSACTIONS
- s273–s291: PART 13 · E-KYC RECORDS & REPORTS
- s292–s295: RECAP · PARTS 11–13
- s296–s315: PART 14 · E-KYC AT BO (DREAM)
- s316–s336: PART 15 · CPRC ACCOUNTING
- s337–s340: RECAP · PARTS 14–15
- s341–s361: PART 16 · RECONCILIATION & SBCO
- s362–s375: PART 17 · HIARM
- s376–s389: PART 18 · HELPLINES & KEY DIFFERENCES
- s390–s401: KEY POINTS TO REMEMBER
- s402: CLOSE

Library pieces reused:
- `finacle-screen` (symbol 900×560): the generic Finacle-style counter monitor; the scene writes the menu code (CASBAO, HCAACTD…) in Inter Bold on #menu-bar and short Hindi on the field rows. Every command scene. Centre-left (translate 120 260, scale 1) beside a command table, or centred at scale 1.2 for a single-command focus.
- `itmp-network-map` (place 1640×640): CBS = one central system joining offices (s002, s010, s064–s068 Production/MIS, s316–s321 CPRC flows). Labels written in the blank plates.
- `atm-card` (prop 600×380): ATM / debit / EMV card (Part 4, Part 7 conditions, Part 18 card safety).
- `cheque-leaf` (prop 640×280): Part 8 cheque leaves, Part 15 cheque clearing.
- `otp-phone` (prop 220×420): mobile banking, SMS banking, missed call, OTP, SMS on linkage (Parts 7, 9, 10, 14).
- `system-screen-icon` (prop 400×400): API data flow CBS → APT (Part 3, Part 15), SFTP (Part 16).
- `ledger-card` (prop 1500×760): worked mismatch example and registers (Part 16, Part 17 registers).
- `invoice-sheet` (prop 300×400): vouchers, Error Book, reports, DTR sheets (Parts 12, 13, 16).
- `complaint-form-sheet` (prop 360×480): any form: Mandate Form, consent form, AOF, pay-in-slip, withdrawal form, PCB request (Parts 6, 8, 11–14); scene writes the form's name in the red header band.
- `complaint-channel-icons` (symbol 1500×240): its #phone icon for helpline numbers (Part 9 phone banking, Part 18).
- `component-compare-table`, `component-step-list` are components, not pieces: name them only as `Component:` lines.

New pieces (made once for the library):
- `cbs-counter-terminal` (prop, viewBox 0 0 1000 700): the recurring picture. A sand post-office counter ledge (y 560–700) with the Finacle-style monitor (cream blank screen 560×320, sand bezel, 3 px ink) on a stand at centre, a keyboard on the ledge, and three blank white hanging tag cards (220×110, string loops, #ead9a8 border) on hooks along the ledge's front edge at x 200, 500, 800 (#tag-office, #tag-customer, #tag-account), each tag with a small ink icon at its left (building, person outline, passbook). No lettering. Anchors: base, top, screen, tag-office, tag-customer, tag-account. Scenes: s003, s010–s035 (identity part), s036, s061–s063, s231, s392.
- `cbs-hub-badge` — not needed (use `itmp-network-map`).
- `atm-kiosk` (prop, viewBox 0 0 520 900): flat ink ATM kiosk: sand body, slate hood, blank cream screen (#screen), card slot (#card-slot, anchor `slot`), cash slot (#cash-slot), keypad grid (#keypad). No lettering, no bank logo. Anchors: base, top, slot, screen. Scenes: s083–s099, s377–s380.
- `fingerprint-scanner` (prop, viewBox 0 0 360 260): flat ink biometric device: slate rounded body, cream glass pad (#pad) with a faint fingerprint whorl in #6f6a63, small green status light (#light), short cable. Anchors: base, top, pad. Scenes: s231–s315 (Parts 11–14), s224–s225 (AePS).
- `posb-passbook` (prop, viewBox 0 0 600 420): a post office savings passbook drawn open from above: postal-red cover edges, two cream pages with blank ruled rows (#rows), a blank date-stamp ring (#stamp-ring) on the right page, no text, no emblem. Anchors: base, top, grip. Scenes: s011, s213–s214 (linkage), s262–s266, s300–s310 (BO entries), s361.
- `cheque-book` (prop, viewBox 0 0 640 360): closed cheque book: sand cover with a blank white name strip (#name-strip, for "personalised" writing), a fanned edge of 10 leaves visible at the right (#leaves, 10 separate thin paths #leaf-1..#leaf-10). Anchors: base, top, grip. Scenes: s163–s183, s184–s188.
- `order-postmark` (prop, viewBox 0 0 300 300): round postal-red double-ring postmark (r 130 / 110) with three wavy cancel lines to its right edge, centre blank for "SB ORDER 08/2022" written in 2 lines (Inter Bold 34 px red). No other lettering. Anchors: base, top. Scenes: the first scene of each part from Part 5 on (s104, s120, s135, s163, s231, s254, s273, s296, s316, s341, s362) and wherever an order is named.
- `sweep-tanks` — not used; sweep is drawn as two account cards with arrows in-scene.
- `recap-envelope` (prop, viewBox 0 0 1500 820): white envelope card with a soft V top flap (#flap), a red wax-seal circle at the V tip (#seal, blank), five blank keyword rows divided by thin #ead9a8 lines (#row-1..#row-5, each 1300×110), a blank green tick circle at each row's right end (#tick-1..#tick-5, drawn as paths so `draw` writes them). No lettering. Anchors: base, top. Scenes: s061–s063, s100–s103, s131–s134, s184–s188, s226–s230, s292–s295, s337–s340. Recaps use it with `Component: recap-card` as the reference for colours.

Sets: none (no character, no place); every scene is a slide layout.

Real photos (from the library, `inputs/materials.md`): `chennai-gpo-building` (only as "Chennai GPO" in the Account SOL / Transaction SOL example, never as CPRC's office), `data-centre-server-room` (central CBS / CPRC), `branch-post-office-india` (BO, DREAM), `mobile-payment-app` (UPI / mobile banking), `ledger-cash-book-open` (Daily Cash Book), `iron-cash-chest-safe` (teller cash / ATM cash), `nsc-certificate-paper` (NSC/KVP records). New photos requested in `materials.json`: `india-post-atm-booth`, `fingerprint-scanner-photo`, `post-office-passbook-photo`, `cheque-book-photo`, `emv-chip-card-closeup`. Every photo scene also works drawn (fall back to the matching piece).

## Continuity

- One world: the counter terminal is the same piece, same size (scale 1 = 1000 px wide) wherever the IDs return, with the three tags in the same order (office · customer · account).
- Within a part, scenes that keep a card or table on screen continue (`Continues: sNNN`, a cut); a new card or picture in the same part arrives by cut; a new part opens with a `fade` (0.5 s) on its chapter-title card; recaps open with `wipe` from the right.
- Long tables build row by row over consecutive scenes and stay in the same place (same x/y) across the cut.
- Screen direction: flows run left → right (office → centre, customer → bank, IPPB → POSA on the right for sweep-out, arrows reversed for sweep-in).
- Nothing is cleared before a cut; each scene's first frame shows what carried over or its anchor card.

## s236
Continues: no · Section label: PART 11 · E-KYC CONSENT & CIF · In: cut · Framing: wide
Idea: Phase I's five tasks, all on screen (screen-notes): a stamp card list. Title "Phase I · पाँच काम". All five rows land early (the voice names only one), then the named one highlights.
Layout: white card x 160–1760 y 180–980; five rows 150 px tall from y 230, red numbered badges at x 220; text 44 px Hindi/English mix: 1 New customer onboarding · नया customer जोड़ना; 2 Existing customer → e-KYC · मौजूदा customer को e-KYC में; 3 Update customer information · जानकारी अपडेट; 4 Eligible Single Individual Adult POSA (incl. Basic Savings Account) · POSA खोलना; 5 Permitted transactions · allowed लेनदेन.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + title + rows 1–2 shown |
| 0.30 | — | — | rows 3, 4, 5 slide up (stagger 0.25) |
| 2.60 | — | — | row 4 highlight "Single Individual Adult POSA" |
| 5.14 | — | — | row 4 underline "Basic Savings Account" |
| 7.30 | — | — | slate side note at right of card bottom: "Minor का e-KYC CIF" (pops) |

## s237
Continues: s236 · Section label: PART 11 · E-KYC CONSENT & CIF · In: cut · Framing: wide; at 2.28 sub-shot
Idea: Minor not in Phase I (strike), then consent explained by a Designated PA in the customer's language, and the two forms.
Sub-shots: #list 0.00 (s236 layout); #forms 2.28: two complaint-form-sheet pieces at scale 1.3, left at (560, 600) header "SB-eKYC-1", right at (1360, 600) header "SB-eKYC-AOF"; top line y 200 "Designated PA सहमति समझाता है — customer की local भाषा में" (two lines, 48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list; "Minor का e-KYC CIF" note |
| 0.78 | — | — | note strike (slate) + slate cross pops |
| 2.28 | cut to #forms | — | top line shown (words from 2.28) |
| 5.56 | — | — | "local भाषा" highlight |
| 8.64 | — | — | left form pops, header "SB-eKYC-1", label under "सहमति form" |
| 11.84 | — | — | grey tag over right slot "जहाँ ज़रूरी हो" fades |
| 14.82 | — | — | right form pops "SB-eKYC-AOF", label "खाता खोलने का form" |

## s238
Continues: s237 · Section label: PART 11 · E-KYC CONSENT & CIF · In: cut · Framing: wide → sub-shot at 8.11
Idea: Consent must be voluntary; then UIDAI sends six things.
Sub-shots: #forms 0.00; #six 8.11: UIDAI panel (sand, 520×200) at top centre y 180–380 with "UIDAI"; arrow down to a white card x 260–1660 y 440–990 headed "UIDAI से छह चीज़ें" (rows come in s239).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | forms layout |
| 5.24 | — | — | pill under SB-eKYC-1: "customer की अपनी मर्ज़ी" pops (green edge) |
| 6.24 | — | — | "मर्ज़ी" underline |
| 8.11 | cut to #six | — | panel shown; "सफल authentication ✓" green pill |
| 10.11 | — | — | UIDAI reveals |
| 11.97 | — | — | arrow draws down |
| 12.57 | — | — | card fades with heading + six numbered empty badges (2×3 grid) |

