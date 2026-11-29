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

## s064
Continues: s063
Section label: PART 3 · KYC AND PAN
In: cut · wide · PAN within 2 months of the earliest event; the word is "ज़्यादा"; balance exactly ₹50,000.
Layout: as s063. Sand strip under the table x 760–1800, y 830–960: "सबसे पहली घटना से 2 महीने में PAN" 48 px, `round-postmark` small at its right (centre 1720, 895) "2 महीने". Left column under the PAN mini card (x 120–700, y 600–900): white chip "Balance = ठीक ₹50,000" Inter/Hindi 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | triggers card carried |
| 0.98 | — | — | strip `reveal`; text `words` |
| 1.88 | — | — | postmark `stamp` |
| 4.98 | — | — | "ज़्यादा" `highlight` in rows 1, 2, 3 `{stagger: 0.25}` |
| 6.40 | — | — | chip `pop` |
| 7.80 | — | — | "₹50,000" in chip `highlight` (holds) |

## s065
Continues: s064
Section label: PART 3 · KYC AND PAN
In: cut · wide → two new shots · exactly ₹50,000 is no trigger; late Aadhaar/PAN makes the account inoperative; these are not TDS limits.
Sub-shots: `#trig` 0.00 (carried), `#inop` 1.16, `#vs` 8.24.
`#trig`: slate cross + "trigger नहीं" 48 px slate beside the chip.
`#inop`: left x 160–760: two pills "Aadhaar" / "PAN" (Inter Bold 64 px) + Hindi "समय पर न मिले" 52 px; ink arrow → right: key-term stamp x 960–1760, y 280–640, "Inoperative account" Inter Bold 80 px, "निष्क्रिय खाता" 52 px pale yellow; below (y 760) Hindi "जब तक वो न मिले" 52 px.
`#vs`: two white cards x 160–900 and 1020–1760, y 260–760: left "PAN triggers" Inter Bold 60 px + "document वाले" 46 px; right "TDS" Inter Bold 72 px + "स्रोत पर कर कटौती" 44 px + "सालाना ब्याज की सीमाएँ" 46 px; "≠" Inter Bold 120 px between (x 960).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#trig` carried |
| 0.22 | — | — | slate cross `draw`; "trigger नहीं" `fade` |
| 1.16 | — | — | `#inop`; pills `pop` |
| 3.40 | — | — | "समय पर न मिले" `words` |
| 4.52 | — | — | arrow `draw`; 5.42 stamp `stamp`; 5.92 Hindi `fade` |
| 6.04 | — | — | "जब तक वो न मिले" `words` |
| 8.24 | — | — | `#vs`; left card `slide` from left |
| 11.12 | — | — | right card `slide` from right; 11.62 Hindi `fade` |
| 12.22 | — | — | "सालाना ब्याज" `highlight` (holds) |

## s066
Continues: s065
Section label: PART 3 · KYC AND PAN
In: cut · wide → order card · "completely separate"; then SB Order 02/2024 on online PAN verification.
Sub-shots: `#vs` 0.00 (carried), `#order` 1.91.
`#order`: `sb-order-card` at (960, 560). Keyword line (y 690) "Online PAN verification" Inter Bold 60 px, Hindi "ऑनलाइन PAN सत्यापन" 44 px (y 760). Number "SB ORDER 02/2024" Inter Bold 110 px (y 440). Postmark (1440, 510) "07 MAY 2024".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#vs` carried |
| 1.04 | — | — | "≠" `pulse`; `round-postmark` "बिल्कुल अलग" 44 px `stamp` under it (x 960, y 880) |
| 1.91 | — | — | `#order`; empty card `fade` |
| 2.15 | — | — | keyword `words`; 2.65 Hindi `fade` |
| 5.73 | — | — | number `type` |
| 7.01 | push to 1.04 by 9.6 | — | postmark date `stamp` (holds) |

