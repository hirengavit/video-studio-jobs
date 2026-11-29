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

## s072
Continues: s071
Section label: PART 3 · KYC AND PAN
In: cut · wide → compare · the 2-month window is not waiting time; then a fine difference.
Sub-shots: `#now` 0.00, `#fine` 4.90.
`#now`: bracket over the track x 520–1700, label "2 महीने की मोहलत" 52 px (y 470); under the track (y 760) "staff के लिए इंतज़ार का समय" 52 px, slate strike + slate cross.
`#fine` layout: Hindi title "एक बारीक फर्क" red 60 px (y 210, centred). Two cards x 160–900 and 1020–1760, y 290–900. Left: `consent-form-sheet` icon (scale 0.35, top-right corner); "SB-eKYC-AOF" Inter Bold 64 px, "e-KYC खाता खोलने का फ़ॉर्म" 44 px; "कुल balance या निवेश" 48 px; big "≥ ₹10 lakh" Inter Bold 88 px (y 760). Right card empty header until next scene.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | `#now` carried; bracket `draw` |
| 0.88 | — | — | bracket label `words` |
| 1.70 | — | — | staff line `words` |
| 3.58 | — | — | slate strike `strike`; cross `draw` |
| 4.90 | — | — | `#fine`; title `words`; both cards `fade` |
| 7.14 | — | — | left term `words`; 7.64 Hindi `fade` |
| 11.08 | — | — | "कुल balance या निवेश" `words` |
| 13.44 | — | — | "≥ ₹10 lakh" `pop` (holds) |

## s073
Continues: s072
Section label: PART 3 · KYC AND PAN
In: cut · wide · AOF asks source of funds at ₹10 lakh and above; High risk boundary is above ₹10 lakh; two separate conditions.
Layout: as s072 `#fine`. Left card adds (y 840) "source of funds माँगता है" 44 px. Right card: "High risk" Inter Bold 64 px, "उच्च जोखिम की boundary" 44 px; big "> ₹10 lakh" Inter Bold 88 px (y 760); under it "₹10 lakh से ज़्यादा" 44 px. Bottom sand band x 160–1760, y 920–990: "दोनों शर्तें अलग" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | compare carried; "≥" `highlight` |
| 1.60 | — | — | left "source of funds माँगता है" `words` |
| 4.14 | — | — | right term `words`; 4.64 Hindi `fade` |
| 4.80 | — | — | "> ₹10 lakh" `pop` |
| 6.76 | — | — | "ज़्यादा" `highlight`; ">" `pulse` |
| 8.04 | — | — | bottom band `reveal`; text `words` (holds) |

## s074
Continues: no
Section label: PART 4 · PAPERLESS KYC
In: wipe (from right) · wide · two terms: e-KYC and CIF.
Layout: two rows, each a red key-term stamp left + white meaning card right. Row 1 y 180–540: stamp x 120–700 "e-KYC" Inter Bold 110 px white, "इलेक्ट्रॉनिक KYC" 52 px pale yellow; card x 760–1800: "Aadhaar authentication से customer की जानकारी electronically लेना" Hindi 48 px, two lines. Row 2 y 600–960: stamp "CIF" + "Customer Information File" Inter 40 px + "ग्राहक सूचना फ़ाइल" 48 px pale yellow; card: "Finacle में customer का record" 52 px.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | e-KYC stamp `stamp` |
| 0.50 | — | — | Hindi `fade` |
| 1.30 | — | — | row 1 card `fade`; meaning `words` |
| 4.74 | — | — | "electronically" `highlight` |
| 6.38 | — | — | CIF stamp `stamp` |
| 7.60 | — | — | full form `words`; 8.72 Hindi `fade` |
| 9.66 | — | — | row 2 card `fade`; meaning `words` (holds) |

