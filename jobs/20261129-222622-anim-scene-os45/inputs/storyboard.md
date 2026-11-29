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

## s370
Continues: s369 (to 3.78), then sub-shot
Section label: PART 15 · REGISTER
In: cut · wide · SB-27; then the mobile-number rule.
Sub-shots: #pb 0.00, #mob 3.78.
#pb row 3: drawn white slip icon (small form strip); "SB-27"; "SB slip".
#mob (kept in s371): top tier y 160–520: left `sb-order-card` scale 0.55 x 120–890: "SB ORDER 01/2022", postmark "13.01.2022", keyword "Fraud रोकना". Right x 960–1800: `passbook` piece scale 0.9 + drawn phone icon, dashed slate link between them; chip "लेनदेन" 48 at right. Bottom tier y 580–990 clear for s371.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | rows 1–2 held |
| 0.32 | — | — | row 3 card + icon pop; "SB-27" type |
| 1.90 | — | — | "SB slip" fade |
| 3.78 | — | — | cut to #mob: heading "आख़िर में: mobile number" 48 red y 140 |
| 5.34 | — | — | order card pop; number type |
| 7.54 | — | — | passbook + phone pop; dashed link draw |
| 9.64 | — | — | slate strike on link |
| 10.98 | — | — | "लेनदेन" chip fade; slate cross 11.44; holds |

## s371
Continues: s370 (#mob)
Section label: PART 15 · REGISTER
In: cut · wide · from 1 Sep 2026 also BO DREAM transactions need the linked mobile.
Layout: bottom tier y 590–990: `round-postmark` x 140–380, y 620–860 "1 सितंबर 2026 से"; term card x 440–1100, y 600–840: "Branch Office" Inter Bold 56 / "शाखा डाकघर" 40, "DREAM से लेनदेन" 46; under it (y 870–960) "बिना जुड़े mobile number: नहीं" 46 with slate cross. Right x 1160–1800, y 600–900: `sb-order-card` scale 0.45 "SB ORDER 06/2026", keyword "BO · DREAM", postmark "1.9.2026 से" (the only date given).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | top tier held |
| 0.30 | — | — | postmark stamp; date type |
| 3.32 | — | — | term card pop; Hindi 3.82 |
| 4.32 | — | — | "DREAM से लेनदेन" fade |
| 5.90 | — | — | cross line fade; slate cross 7.36 |
| 8.34 | — | — | order card pop; "06/2026" type at 9.78; holds |

## s372
Continues: no
Section label: KEY POINTS
In: fade · wide · key points list, screen A (points 1–3).
Layout (key-point screens, s372–s383): heading "याद रखने वाली बातें" 52 red y 140–200. Three white slot cards x 120–1800: y 225–480 / 500–755 / 775–1000. Each: red perforated number badge x 150–330 (Inter Bold 80 white, "1"…); text x 380–1770: term line Inter Bold 54 (Hindi translation 38 pale-red beneath, 0.5 s later), detail line Hindi 46.
Slot 1: "SB Order" / "बचत बैंक आदेश"; detail "scheme के हक़ को counter पर लागू करने का निर्देश".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | heading shown |
| 3.58 | — | — | slot 1 card + badge "1" pop; term tracking in |
| 4.08 | — | — | Hindi fade |
| 4.90 | — | — | detail words |
| 5.96 | — | — | highlight "हक़"; holds |

