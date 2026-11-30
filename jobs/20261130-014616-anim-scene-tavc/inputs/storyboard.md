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

## s060
Continues: s059
Section label: PART 3 · KYC AND PAN
In: cut · wide → list · foreign PEPs go straight to High; five situations for fresh due diligence.
Sub-shots: `#pep` 0.00 (carried), `#dd` 2.88.
`#pep`: ink arrow from PEP row to High stamp; `round-postmark` on the stamp's foot (centre 370, 800) "सीधे" 48 px.
`#dd` layout: key-term red pill top (x 160–1000, y 170–330): "Due diligence" Inter Bold 72 px white, "समुचित जाँच-पड़ताल" 46 px pale yellow; right of it Hindi "पाँच हालात में नई" 56 px (x 1060, y 270). Five white rows x 160–1760, y 370–970, each 110 tall, red number badge left, Hindi 52 px:
1 "पहचान पर शक" · 2 "कोई संदेह" · 3 "silent खाते का revival" · 4 "transfer" · 5 "signature न मिलना"
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#pep` carried; arrow `draw` |
| 1.50 | — | — | postmark `stamp`; stamp `pulse` |
| 2.88 | — | — | `#dd` shot; pill `pop` |
| 3.22 | — | — | "पाँच हालात में नई" `words` |
| 5.12 | — | — | pill Hindi `fade` |
| 6.76 | — | — | row 1 `slide` from left; band on it |
| 8.30 | — | — | row 2; band moves |
| 10.00 | — | — | row 3; band moves |
| 12.58 | — | — | row 4; band moves |
| 13.92 | — | — | row 5; band moves (holds) |

## s061
Continues: no
Section label: PART 3 · KYC AND PAN
In: cut · wide · Aadhaar and PAN, two columns; Aadhaar rule first.
Layout: two white cards side by side, x 120–940 and 980–1800, y 180–960. Header bands (red): left "Aadhaar" Inter Bold 72 px white, "आधार" 48 px pale yellow; right "PAN" Inter Bold 72 px, "स्थायी खाता संख्या" 48 px. Left body (Hindi 48 px): line 1 (y 430) "Aadhaar number न मिला हो" → line 2 (y 540) "enrolment का proof" → line 3 (y 680) "खाता खुलने से 6 महीने में Aadhaar", with `round-postmark` (centre 780, 850) "6 महीने". Right body stays empty until next scene (header only).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | both cards + Aadhaar header `fade` |
| 1.30 | — | — | PAN header `fade` |
| 3.14 | — | — | line 1 `words` |
| 5.72 | — | — | ink arrow `draw`; line 2 `words`; "enrolment" `highlight` |
| 7.70 | — | — | line 3 `words` |
| 8.72 | — | — | postmark "6 महीने" `stamp` (holds) |

## s062
Continues: s061
Section label: PART 3 · KYC AND PAN
In: cut · wide → PAN triggers card · no PAN → Form 97; then the three triggers.
Sub-shots: `#cols` 0.00 (carried), `#trig` 6.52.
`#cols` right body: "PAN न हो" 48 px (y 430) → "Form 97" Inter Bold 72 px (y 560) + "फ़ॉर्म 97 · घोषणा" 44 px (y 630); `round-postmark` (centre 1640, 840) "1 APR 2026 से".
`#trig` layout: left column x 120–700, y 200–560: the PAN card shrunk (header "PAN / स्थायी खाता संख्या", "Form 97 · 1 April 2026 से"). Right: table card x 760–1800, y 200–800, red header "PAN triggers" Inter Bold 60 px, "PAN कब ज़रूरी" 44 px pale yellow; three rows y 340–480, 500–640, 660–800 (Hindi 46 px).
Row 1: "Balance कभी भी ₹50,000 से ज़्यादा".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#cols` carried; "PAN न हो" `words` |
| 1.34 | — | — | "Form 97" `pop`; 1.84 Hindi `fade` |
| 3.86 | — | — | postmark `stamp` |
| 6.52 | — | — | `#trig` shot; PAN mini card + table header `fade` |
| 7.00 | — | — | header Hindi `fade` |
| 8.28 | — | — | row 1 `reveal`; band on it |
| 9.00 | — | — | "₹50,000" `highlight` (holds) |

