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

## s089
Continues: s088
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → posting screen · the PO cannot refuse; Aadhaar entries post directly, no separate checker.
Sub-shots: `#paper` 0.00, `#post` 2.68.
`#paper` band adds "post office मना नहीं कर सकता" with green tick.
`#post` layout: `finacle-screen` (scale 1, x 160–1060, y 240–800); menu bar "Finacle"; fields "Aadhaar entry", "सीधे post". Right x 1140–1760: Hindi "Aadhaar वाली entries सीधे post" 52 px (y 360); "अलग checker verification" Inter/Hindi 48 px (y 560) + "नहीं" with slate cross (y 640).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#paper` carried; "मना नहीं कर सकता" `words` |
| 1.98 | — | — | green tick `draw` |
| 2.68 | — | — | `#post`; screen `pop` |
| 3.58 | — | — | field "Aadhaar entry" `type` |
| 4.08 | — | — | "सीधे post" `round-postmark` `stamp` on screen; right line `words` |
| 7.44 | — | — | "checker verification" `words` |
| 8.56 | — | — | "नहीं" + slate cross `draw` (holds) |

## s090
Continues: s089
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → trap · supervisor checks still apply; the trap option.
Sub-shots: `#post` 0.00, `#trap` 5.22.
`#post` right adds (y 780–940) green tick + "Supervisor की inquiry + तय जाँचें · फिर भी लागू" 46 px.
`#trap`: Component: `exam-trap` — moulded: full-width red banner x 120–1800, y 200–400 with yellow triangle and label "परीक्षा का जाल" pale yellow 56 px (no English label). Drop the two number cards; one white card x 120–1800, y 460–760: "विकल्प:" grey 44 px, then "direct posting से supervisor की जाँच खत्म" 56 px (struck next scene). Remember bar (sand, y 800–960): "supervisor की जाँच लागू रहती है" 48 px (next scene).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#post` carried |
| 0.38 | — | — | supervisor line `words` |
| 4.64 | — | — | green tick `draw` |
| 5.22 | — | — | `#trap`; banner `reveal`; option card + "विकल्प:" `fade` |
| 6.22 | — | — | option text `words` |
| 8.92 | — | — | "जाँच खत्म" `highlight` (holds) |

## s091
Continues: s090
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → opening card · "wrong"; then MIS, TD, KVP, NSC opening; step 1 biometric consent.
Sub-shots: `#trap` 0.00, `#open` 1.60.
`#trap`: slate strike + slate cross on the option; "गलत" 60 px slate; remember bar.
`#open` layout: header row of four scheme chips y 170–330 across x 160–1760: "MIS / मासिक आय योजना", "TD / सावधि जमा", "KVP / किसान विकास पत्र", "NSC / राष्ट्रीय बचत पत्र" (Inter Bold 56, Hindi 34 px), plus Hindi "खोलना" 48 px at end. Step card x 160–1760, y 360–980, five rows ~124 each, red badges. Row 1: "Data entry से पहले biometric consent" 46 px, `fingerprint-scanner` scale 0.25 right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#trap` carried; option `strike` (slate) |
| 0.74 | — | — | slate cross `draw`; "गलत" `fade`; remember bar `reveal` |
| 1.60 | — | — | `#open`; step card `fade` |
| 1.80 | — | — | MIS `pop`; 3.26 TD; 4.18 KVP; 5.68 NSC |
| 6.46 | — | — | "खोलना" `fade` |
| 7.36 | — | — | row 1 `reveal`; band on row 1 |
| 9.06 | — | — | scanner icon `pop` (holds) |

