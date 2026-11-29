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

## s327
Continues: s326
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · "Yes" → no APY enrolment through POSA; then General Rule 4.
Layout: shot #fatca = s326 + surface strip y 830–990: "FATCA / CRS: Yes" Inter Bold 52 (x 160); arrow; "POSA channel से APY enrolment" 48; slate cross + "नहीं".
Shot #rule4: red stamp x 120–700, y 180–940: "GENERAL RULE" Inter Bold 48 white (y 300), "सामान्य नियम" 40 pale yellow (y 360), "4" Inter Bold 320 white (y 720). White card x 760–1800, y 180–940: row 1 "POSB खाता खोलने की इजाज़त" (y 320) / "India के resident citizens को" (y 410), Hindi 50; row 2 (s328) y 680/780.
shots: [[0,'#fatca'],[7.89,'#rule4']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | strip fade |
| 2.36 | | — | "FATCA / CRS: Yes" pop |
| 3.34 | | — | arrow draw; 3.72 enrolment words |
| 6.89 | | — | slate cross draw; "नहीं" pop |
| 7.89 | | — | #rule4: "GENERAL RULE" type; Hindi 8.40 |
| 8.50 | | — | "4" stamp |
| 9.22 | | — | row 1 line 1 words |

## s328
Continues: s327
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · resident citizens; staff use only the set revised form; then "what does Aadhaar prove?"
Layout: shot #rule4 row 2: "staff: तय revised form ही" (y 680) + green tick; "कोई आम form नहीं" (y 780). Shot #aad: doc card x 160–1760, y 160–760 (white, #ead9a8): heading "Aadhaar क्या साबित करता है?" Hindi 52 red (220, 240); rest filled in s329–s331.
shots: [[0,'#rule4'],[9.49,'#aad']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | "India के resident citizens को" words |
| 2.06 | | — | green tick draw |
| 3.30 | | — | row 2 line 1 words; 5.82 tick draw |
| 7.16 | | — | "कोई आम form नहीं" words |
| 8.12 | | — | strike "आम form" (slate) |
| 9.49 | | — | #aad: card shown; heading words |

## s329
Continues: s328
Section label: PART 14 · FORMS AND TERMS
In: cut · wide · Directorate clarification of 21 Oct 2025: Aadhaar proves identity.
Layout: #aad: source Inter 34 grey "Directorate clarification · 21 October 2025" (220, 300); `round-postmark` (scale 0.8) at (1620, 270) "21 OCT / 2025"; "सार (gist)" grey 34 at (1060, 350). Rows y 420/540/660: Georgia 56 at x 220; Hindi 44 at x 1060; mark at x 1680. Row 1: "identity: yes" / "पहचान: हाँ" + green tick; grey Hindi 34 sub-line (220, 468) "authentication या offline verification से".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | carried heading |
| 0.82 | | — | source fade |
| 1.88 | | — | postmark stamp |
| 4.88 | | — | "सार (gist)" fade |
| 5.98 | | — | row 1 Georgia reveal (from left) |
| 7.16 | | — | sub-line words |
| 11.32 | | — | "पहचान: हाँ" fade; 12.10 green tick draw |

