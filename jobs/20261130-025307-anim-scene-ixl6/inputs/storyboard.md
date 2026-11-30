# Storyboard — SB Orders (POSB), Postal Exams

Hindi narration, calm-annotated-slides look. No character, no rigs, ever. Canvas #fbf7ee; the app draws the
fixed frame (section label top left, series pill top right); scenes keep the area **y 130–1000, x 80–1840**
for content. Every scene: `data-section` = its section label below.

## Shared

**Series tag: POSB** (top-right pill, every scene).

**Section labels** (English, uppercase, change only with the section):
| Scenes | Section label |
|---|---|
| s001–s008 | INTRODUCTION |
| s009–s029 | PART 1 · READING AN ORDER |
| s030–s049 | PART 2 · FEES |
| s050–s052 | RECAP · PARTS 1–2 |
| s053–s073 | PART 3 · KYC AND PAN |
| s074–s100 | PART 4 · PAPERLESS KYC |
| s101–s104 | RECAP · PARTS 3–4 |
| s105–s126 | PART 5 · TDS |
| s127–s154 | PART 6 · MSSC |
| s155–s168 | PART 7 · PM CARES |
| s169–s172 | RECAP · PARTS 5–7 |
| s173–s203 | PART 8 · IRREGULAR ACCOUNTS |
| s204–s219 | PART 9 · E-BANKING AND ATM |
| s220–s235 | PART 10 · FREEZING |
| s236–s239 | RECAP · PARTS 8–10 |
| s240–s272 | PART 11 · CORRECTIONS |
| s273–s290 | PART 12 · DECEASED CLAIMS |
| s291–s293 | RECAP · PARTS 11–12 |
| s294–s320 | PART 13 · ACCOUNTING AT CPRC |
| s321–s335 | PART 14 · FORMS AND TERMS |
| s336–s340 | RECAP · PARTS 13–14 |
| s341–s371 | PART 15 · REGISTER |
| s372–s383 | KEY POINTS |
| s384 | CLOSE |

**Recurring layouts (drawn in each scene, same every time):**
- **Order card** = `sb-order-card` piece: white document card, number big in Inter Bold ("SB ORDER 05/2025"),
  round red postmark at right with the issue date, one Hindi keyword line beneath. Every order named for the first
  time in a scene gets it, so number + year show together. Standard place: centred at (960, 560), card 1400×560.
  When an order appears beside other content it moves to a left column (x 120–820) at scale 0.55.
- **Document card** (exact text): white #ffffff, #ead9a8 border, Georgia 44–52 px, source line beneath in grey
  Inter 34 px, Hindi "सार (gist)" line under it; highlight band (#fde9a6) sweeps behind the phrase being said.
  Full width x 160–1760.
- **Table card**: white card, red header row (Inter bold white, Hindi pale yellow beneath), rows build one per
  spoken beat, ~1 s of voice per row; the row being spoken gets the soft-yellow band, earlier rows stay ink.
  At most 5 rows per screen; longer tables split across scenes (block 1, block 2…).
- **Key term**: perforated-edge red stamp card, English term Inter Bold 96–120 px white, Hindi translation
  ~0.5 s later, 56 px pale yellow, beneath.
- **Recap**: envelope card (`recap-card` component), 3–5 keywords, English term + Hindi beneath, each ticks green
  as said.
- **Trap line**: `exam-trap` banner; hold one extra second after every "trap" line and after ₹86,171.
- Wrong/rejected: slate #4b4f58 strike + slate cross; allowed/correct: green #2e7d4f tick. Red is never "wrong".

**Pieces (library: reuse = true):** `passbook`, `pda-passbook`, `atm-card`, `cheque-leaf`, `mssc-quarter-strip`,
`calendar-quarters`, `person-icons`, `system-screen-icon`, `complaint-form-sheet`, `registered-list-sheet`,
`form-register`; components as named per scene. Scene lists for every piece are in shared.json.

**New pieces (made once):**
- `sb-order-card` — white card 1400×560, #ead9a8 border 4 px, radius 18; red top edge strip 18 px; blank number
  line (y 120–260), blank keyword line (y 330–420); right side an empty round postmark ring (#9e1b1b, r 120,
  double ring, centre x 1180 y 230) with blank centre for the date; blank small label row bottom-left. No text.
  Anchors: base, top, postmark. Used in every part wherever an order is named.
- `round-postmark` — red double ring r 110 with two wavy cancel lines to its right, blank centre; for a date,
  verdict or "effective from". Anchors: base, centre. Many scenes.
- `finacle-screen` — flat ink monitor 900×560 with sand bezel, cream screen area 820×420 with a blank top menu
  bar (for a menu code like HCAACTD, CASBAO) and three blank field rows; no lettering. Anchors: base, screen.
  Parts 4, 6, 8, 10, 11, 13.
- `fingerprint-scanner` — small flat ink biometric device 360×240 (sand body, slate glass pad with a green
  ready light). Anchors: base, top. Part 4.
- `consent-form-sheet` — white A4 form 420×560, red header band blank, six field lines, signature box and
  thumb box at bottom; no lettering. Anchors: base, top, grip. Parts 3, 4, 14.
- `rupee-stack` — flat ink stack of three rupee notes (sand/green-grey) with a ₹ coin; no number. Anchors:
  base, top. Parts 2, 5, 6, 9.
- `approval-arrow-chain` is NOT a piece: chains are drawn per scene from `cause-chain`/`step-list`.

**Real photos** (cut-outs: white border, soft shadow, 1–2° tilt, small caption): library
`post-office-counter-scale` (s384); new ones in materials.json: `posb-passbook-india` (s030, s367),
`biometric-fingerprint-scanner` (s086), `chennai-gpo-building` (s161). Every such scene also works drawn
(passbook piece, fingerprint-scanner, ink building icon).

## Continuity

No character; one place throughout: the cream lecture page with the fixed frame. Scenes inside one teaching
point cut (`data-in="cut"`) and often continue the same card (`Continues: sNNN`), adding the next row or highlight.
A new Part opens with a `wipe` from right; a recap opens with a `fade`; everything else is `cut`. A table or list
that spans several scenes keeps the same card position and row heights in each, so the cut is invisible.
Reading direction left → right; time and chains flow left → right, then down.
`state.json` is empty: nothing physical changes across scenes.

## s243
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · no licence to change balances; then two separate problems.
Layout: top strip y 170–330 x 120–1800 (white card): "बिना अधिकार balance बदलना" (56). Below heading "दो अलग समस्याएँ" y 400; two cards y 460–960: card 1 x 120–900 (`passbook` piece, scale 0.8, whole), card 2 x 1020–1800 (red badge "2", body empty until s244).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | top card on; "staff" tag (Hindi "कर्मचारी") left |
| 1.24 | — | — | words "बिना अधिकार balance बदलना" |
| 4.00 | — | — | strike (slate) + slate cross; fade "छूट नहीं" (amber) |
| 5.30 | — | — | words heading "दो अलग समस्याएँ"; pop both card frames with badges "1", "2" |
| 6.72 | — | — | "Migration" (bold 52) in card 1; "प्रवासन" 0.5 s later |
| 7.96 | — | — | draw passbook; words "से छूटा पूरा खाता" (48) |
| 9.48 | — | — | highlight "पूरा खाता" |
| 11.14 | — | — | hold |

## s244
Continues: s243
Section label: PART 11 · CORRECTIONS
In: cut · wide → sub-shot · second problem (missed transactions); SB Order 18A/2023 extends the non-migrated procedure to closed schemes.
Layout: shot `#problems` = s243 layout; card 2: `pda-passbook` scale 0.5 with two rows left blank-highlighted (gaps). Shot `#order` (from 2.30): order card centred (960, 560).
Pieces: `pda-passbook`, `sb-order-card`.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | — | — | shot #problems; card 2: words "छूटे लेनदेन" (52), draw pda-passbook |
| 1.28 | — | — | pulse two empty rows (soft yellow) |
| 2.30 | — | — | shot #order: card base on; type "SB ORDER 18A/2023" |
| 3.22 | — | — | stamp postmark "2023" |
| 7.16 | — | — | words keyword "non-migrated खाते" (bold) + "की procedure" |
| 9.48 | — | — | words second line "बंद हो चुकी schemes पर भी" |
| 11.30 | — | — | highlight "भी" |
| 12.20 | — | — | hold |

## s245
Continues: no
Section label: PART 11 · CORRECTIONS
In: cut · wide · don't send extra balance from bad data to another bank account; first fix the entitlement and accounting.
Layout: order chip top-left x 120–520 y 150–220 ("SB ORDER 18A/2023"). Row y 280–620: "गलत migrated data" card x 120–600 → `rupee-stack` (scale 0.9) at x 760–1060 labelled "extra balance" → drawn bank-building box "दूसरा bank खाता" x 1260–1800. Bottom two step cards y 680–960: x 120–900 and 1020–1800.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | order chip on |
| 1.70 | — | — | pop card "गलत migrated data" |
| 3.34 | — | — | draw arrow; pop rupee-stack; words "extra balance" |
| 5.14 | — | — | draw arrow; pop "दूसरा bank खाता" box |
| 7.34 | — | — | slate cross on the arrow; strike (slate) "भेजना" |
| 8.02 | — | — | pop step card "1 · असली हक़ तय करें" |
| 9.44 | — | — | green tick 1 |
| 11.10 | — | — | pop step card "2 · accounting ठीक करें"; green tick at 12.10 |
| 13.02 | — | — | hold |

