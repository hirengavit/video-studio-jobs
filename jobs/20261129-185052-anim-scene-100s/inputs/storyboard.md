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

## s176
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · how such a case goes: chain of four stages.
Component: cause-chain — 4 cards 380×520 at x 120, 560, 1000, 1440 (y 260–780), red arrows between; title "अनियमित खाते का रास्ता" red 56 y 200. Cards: 1 icon magnifier "पहचान" (post office पहचानता); 2 icon form "अधूरे PAN, Aadhaar लेकर दर्ज"; 3 icon envelope "Department → Ministry of Finance" (Hindi "विभाग → वित्त मंत्रालय"); 4 (yellow) "Settlement" / "निपटारा" (s177). Bottom strip dropped.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | title + card 1 frame on |
| 0.54 | — | — | draw icon 1; 1.98 fade "पहचान" |
| 3.50 | — | — | draw arrow; slide card 2; 4.12 highlight "PAN", 4.86 "Aadhaar" |
| 7.14 | — | — | draw arrow; slide card 3 |
| 7.74 | — | — | words "Department"; 9.74 "→ Ministry of Finance"; 10.24 Hindi |

## s177
Continues: s176
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · wide · settlement only with DEA Budget Division's consent; then (sub-shot) key term NSS.
Sub-shots: `#chain` 0.00, `#nss` 6.47.
#nss: key-term stamp centred x 460–1460, y 280–800: "NSS" Inter Bold 160, "National Savings Scheme" Inter Bold 60 white, "राष्ट्रीय बचत योजना" 56 pale yellow.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | chain with 3 cards |
| 0.54 | — | — | draw arrow; slide yellow card 4 "Settlement" + "निपटारा" |
| 1.72 | — | — | fade in card 4's lower half "Department of Economic Affairs" Inter Bold 44 (two lines), "आर्थिक कार्य विभाग" 34; 4.04 "Budget Division" / "बजट प्रभाग" |
| 4.84 | — | — | stamp green "सहमति" chip on card 4 |
| 6.47 | — | — | shot #nss: stamp card with "NSS" |
| 8.75 | — | — | words "National Savings Scheme"; 9.25 Hindi; hold |

## s178
Continues: no
Section label: PART 8 · IRREGULAR ACCOUNTS
In: cut · medium · from 1 Oct 2024 no interest on any NSS-87 or NSS-92 account.
Layout: `round-postmark` left (centre 420, 470, scale 1.6) "1 OCT 2024 से". Right two account cards x 820–1280 and 1340–1800, y 260–640: "NSS-87" / "NSS-92" Inter Bold 80, under each "ब्याज: 0%" 52 (slate). Below, full width y 720–940: two chips x 160–940, 980–1760: "ठीक से खुले पुराने खाते" · "अनियमित खाते" (s179), each with a "भी" tag.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | postmark ring on |
| 0.62 | — | — | stamp "1 OCT 2024 से" |
| 3.50 | — | — | pop card "NSS-87" |
| 5.70 | — | — | pop card "NSS-92" |
| 7.66 | — | — | fade "ब्याज: 0%" on both (stagger 0.2) |
| 10.04 | — | — | slide chip 1 "ठीक से खुले पुराने खाते भी" |

