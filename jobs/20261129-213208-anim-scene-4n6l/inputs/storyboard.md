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

## s086
Continues: s085
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → Aadhaar deposit/withdrawal card · incl. Basic Savings Account; four menus; Aadhaar deposit needs no pay-in-slip.
Sub-shots: `#posa` 0.00, `#auth` 5.28.
`#posa`: line "Basic Savings Account" Inter Bold 48 px + "मूल बचत खाता समेत" 40 px (x 1060, y 360). Grid of four white menu cards (x 160–940 / 980–1760, y 440–690 / 710–960): "CASBAO · खाता खोलना", "CASBAM · बदलाव", "CTM · नकद लेनदेन", "CXFER · transfer" (code Inter Bold 72 px, Hindi 46 px).
`#auth`: left: Photo `biometric-fingerprint-scanner` cut-out (white border, 2° tilt, x 140–640, y 260–700, caption "Aadhaar authentication") — drawn fallback `fingerprint-scanner` scale 1.2. Right card x 720–1800, two rows: "जमा" 56 px (y 330) → "pay-in-slip नहीं" 52 px; "निकासी" (y 640) next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | Basic Savings line `words`; 0.50 Hindi `fade` |
| 2.88 | — | — | four menu cards `pop` `{stagger:0.3}` |
| 5.28 | — | — | `#auth`; photo `slide` from left |
| 6.36 | — | — | caption `fade` |
| 8.24 | — | — | "जमा" `fade`; band on row |
| 9.64 | — | — | "pay-in-slip नहीं" `words` (holds) |

## s087
Continues: s086
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → order card · any amount; withdrawal up to ₹20,000 without voucher; limit from SB Order 03/2026.
Sub-shots: `#auth` 0.00, `#o4` 9.20.
`#auth` row 1 adds "रकम कितनी भी हो" 44 px grey; row 2 (y 600–900): "निकासी" 56 px, "₹20,000 तक · voucher नहीं" 52 px; small "सीमा" tag.
`#o4`: `sb-order-card` at (960, 560): number "SB ORDER 03/2026"; keyword "Aadhaar से POSA निकासी · ₹20,000 तक voucher नहीं" 46 px. Postmark next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#auth` carried; "रकम कितनी भी हो" `words` |
| 1.62 | — | — | row 2 "निकासी" `fade`; band moves |
| 3.86 | — | — | "₹20,000 तक" `pop`; `highlight` |
| 5.32 | — | — | "voucher नहीं" `words` |
| 9.20 | — | — | `#o4`; card `fade`; number `type` |
| 10.16 | — | — | keyword `words` (holds) |

## s088
Continues: s087
Section label: PART 4 · PAPERLESS KYC
In: cut · wide → paper-process card · 28 April 2026; big withdrawals and someone else's deposit go by paper; customer's choice.
Sub-shots: `#o4` 0.00, `#paper` 2.02.
`#paper` layout: key-term stamp left x 120–640, y 220–600: "Paper process" Inter Bold 72 px, "काग़ज़ी प्रक्रिया" 48 px pale yellow; `consent-form-sheet` below it (scale 0.6). Right card x 720–1800: two rows "बड़ी निकासी" (y 300) and "किसी दूसरे व्यक्ति की जमा" (y 460), 52 px; bottom sand band (x 720–1800, y 640–960): "e-KYC customer paper वाला लेनदेन चुने" 48 px (two lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#o4` carried; postmark "28 APR 2026" `stamp` |
| 2.02 | — | — | `#paper`; stamp `stamp`; row 1 `words` |
| 2.52 | — | — | stamp Hindi `fade` |
| 4.30 | — | — | row 2 `words`; band moves |
| 6.44 | — | — | form sheet `pop` |
| 8.12 | — | — | bottom band `reveal`; text `words` (holds) |

