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

## s164
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · what this means for documents: three rows.
Layout: white card x 160–1760, y 200–920, title "इसलिए —" red 56 (y 270). Three rows, 200 px each (y 330, 530, 730): text left x 220, mark right x 1640.
Row 1 "District Magistrate के KYC documents" (term bold 48, Hindi 46) → slate cross + "नहीं लिए जाते".
Row 2 "Valid mobile number" Inter Bold 52 / "मान्य मोबाइल नंबर" 40 → green tick + "ज़रूरी".
Row 3 "लाभार्थी के तय documents — application के साथ" → green tick + "लगते हैं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | card + title on |
| 0.58 | — | — | words row 1 |
| 3.52 | — | — | draw slate cross; fade "नहीं लिए जाते" |
| 5.78 | — | — | words row 2 English; 6.28 Hindi |
| 7.56 | — | — | draw green tick; fade "ज़रूरी" |
| 8.72 | — | — | words row 3 |
| 11.04 | — | — | draw tick; "लगते हैं"; hold to cut |

## s165
Continues: no
Section label: PART 7 · PM CARES
In: cut · medium · the trap: KYC exemption removes neither the mobile rule nor beneficiary identity.
Component: exam-trap — banner y 170–380 ("EXAM TRAP · परीक्षा का जाल", line "KYC की छूट ≠ हर छूट"); two cards below (x 160–940, 980–1760, y 440–860): left "Mobile number" / "मोबाइल नंबर" stamp "✓" → "शर्त नहीं हटती"; right (yellow border) "लाभार्थी की पहचान" → "छूट नहीं". Drop the remember bar.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | banner on with label |
| 0.20 | — | — | stamp "EXAM TRAP" label pulse |
| 1.32 | — | — | words "KYC की छूट ≠ हर छूट" |
| 3.28 | — | — | slide left card; 4.60 underline "शर्त नहीं हटती" |
| 6.58 | — | — | slide right card "लाभार्थी की पहचान" |
| 9.78 | — | — | underline "छूट नहीं"; hold (1.27 s extra after the trap line) |

## s166
Continues: no
Section label: PART 7 · PM CARES
In: cut · wide · the money: an upfront contribution grows to a ₹10 lakh corpus at 18.
Component: timeline — moulded to an age track, 3 stops, no years above.
Layout: heading "अब पैसा" red 60 (x 160, y 220). Cream track x 200–1720, y 520–560. Stops: "शुरुआत" x 260, "18 साल" x 1100, "23 साल" x 1640 (labels 52 above track). Cards below track (y 620–900, 440 wide): stop 1 "Upfront contribution" Inter Bold 44 / "अग्रिम अंशदान" 36; stop 2 "₹10 lakh corpus" / "कोष बनता है".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | static | — | heading + empty track on |
| 0.78 | — | — | pop stop "शुरुआत" |
| 2.26 | — | — | words card 1; 2.76 Hindi |
| 6.86 | — | — | grow track fill red to 18 (x 1100); pop "18 साल" |
| 8.20 | — | — | count "₹10 lakh" in card 2; 10.56 fade "कोष बनता है" |

