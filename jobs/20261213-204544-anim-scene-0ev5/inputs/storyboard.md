# Storyboard · HO and SO procedures (Postal Manual Vol VI, Part III)

No character anywhere: animated lecture slides in the kit's palette. Every scene sits under the app's fixed frame
(section label top left, series pill top right); keep content inside x 80–1840, y 140–1000.

## Shared

**Series tag:** `ACCOUNTS` for s001–s133 (Overview, Parts 1–5 and their recaps); `RULES` for s134–s212 (Parts 6–8,
Key points, Close). The pill changes only at s134.

**Section labels (English, uppercase):** s001–s006 `OVERVIEW` · s007–s028 `PART 1 · HO TO SO` · s029–s038
`PART 2 · SO TO HO` · s039–s042 `RECAP` · s043–s076 `PART 3 · CLOSING AND OPENING` · s077–s090 `PART 4 · LABELS AND
BARCODES` · s091–s095 `RECAP` · s096–s129 `PART 5 · SPM'S MONTHLY REPORT` · s130–s133 `RECAP` · s134–s155 `PART 6 ·
COMPLAINT RECORDS` · s156–s179 `PART 7 · LETTER-BOX CLEARANCE` · s180–s182 `RECAP` · s183–s203 `PART 8 · CURRENCY
NOTES` · s204–s212 `KEY POINTS`.

### Recurring pieces (each made once)

| id | reuse | looks / size | anchors | scenes |
|---|---|---|---|---|
| `insured-letter-bag` → used as **the account bag** | library | sand canvas bag, cord at the neck, wax seal on the cord (`#seal`: shown red only for the sub-account seal / combined-duty red wax in Part 3; hidden elsewhere), white tag `#label` (write "Account bag" in Caveat, right of x 258). Shown at scale 1.0–1.6 | base, top, mouth | the anchor image of Parts 1–4, recaps, key points |
| `leather-cash-bag` → **the cash bag** | library | sand leather pouch, padlock, `#seal` dot (black wax = #2b2622; red = #9e1b1b), white `#label` for the weight | base, top, grip, seal, label | Parts 1–3, recaps |
| `registered-list-sheet` → **SO slip** | library | white sheet, red band lettered "SO slip" white Inter | base, top | Parts 1–4, recaps |
| `invoice-sheet` → **Daily transaction report (DTR)** and other plain forms | library | white sheet, sand header lettered "DTR" (ink); also Remittance Memo, monthly report, memo of remittance, Finacle report | base, top | Parts 1–6 |
| `premium-receipt-slip` → **SB slip (SB-27)** and receipts | library | white slip, red header "SB slip" or "Receipt" | base, top | Parts 1, 3, 4 |
| `post-office-icon` | **new** | flat ink post-office front 360x300: sand wall, postal-red roof band, blank white sign strip (`#sign`, 200x56) for "HO"/"SO"/"BO", door, small red letter box at the right; 3 px ink | base, top, sign | HO⇄SO diagrams throughout; Parts 6–7 office tags |
| `wax-seal` | **new** | round wax blob 120x120 with an impressed ring and a blank centre; fill part `#wax` recoloured per scene (black #2b2622 or red #9e1b1b), a short cord tail | base, top | Part 3 (s050–s054), s081, recap s092, key points s205 |
| `counter-scale` | **new** | flat ink letter/parcel scale 320x260: sand body, round dial with a needle (`#needle`), flat pan on top (anchor top = pan centre) | base, top | Part 3 weighing (s050, s057, s059, s061, s068) |
| `form-number-stamp` | library | red perforated card; scene letters a form number big in white (SB-27, ACG-17, Pa-17, MS-94, CPT-3, Corr-9) and its name under it | base, top | wherever a form number lands |
| `computer-screen-panel` | library | monitor for APT 2.0 / CBS / Nanyatha screens; scene writes menu rows | base, top, screen | s021–s022, s055, s060, s115, s122–s124, s172 |
| `treasury-bank-icon` | library | columned building, sign strip "Treasury" | base, top | s023, s073 |
| `register-book` | library | upright red register; spine label for MS-94, statistical register, Error Book, discrepancy register, inward correspondence register, Order Book | base, top, spine-label, cover-label | Parts 5–7, key points |
| `letter-box-hour-plate` | library | red pillar letter box with blank hour plate | base, plate | s004, Part 7 |
| `timings-notice-board` | library | notice of hours of business | base, top | s174–s179 |
| `barcode-label` | **new** | white bag label 600x340, ink outline: a postal-red barcode strip (red bars, blank number line under it) across the top, a blank round name-stamp ring at lower left, blank handwriting line at lower right; no lettering | base, top | Part 4 (s077–s080), s173 |
| `smartphone-icon` | **new** | ink smartphone 220x420, slate body, blank white screen (anchor screen), small camera dot | base, top, screen | s169–s170 Nanyatha scan |
| `note-bundle-icon` | **new** | stack of plain banknotes (sand-green paper, no real design or numbers) with a paper band round the middle; 360x200 | base, top | s004, Part 8, s212 |
| `security-certificate` | library | bearer security for Reg. 28 group 4 | base, top | s197 |
| `complaint-channel-icons`, `form-register`, `authority-letter` | library | only where a scene section names them | as listed in the library | s153; s125; s110 |

### Fixed layouts (every scene that uses them puts things in the same places)

- **Direction diagram (HO above, SO below):** `post-office-icon` "HO" base at (960, 400) scale 0.75; "SO" base at
  (960, 990) scale 0.75. Down arrow (HO → SO) at x 780 from y 420 to y 740; up arrow (SO → HO) at x 1140 from y 740
  to y 420, both 6 px ink with red heads. What travels down sits left of x 700 (cards at x 160–680); what travels up
  sits right of x 1220 (cards at x 1240–1760). The account bag rides on the arrow at its midpoint (y 580).
- **Term card:** English term Inter bold 84–96 px (ink), its official Hindi 48 px heading-red under it 0.5 s later
  (Account bag / लेखा थैला etc., exact list in screen-notes). Terms appear on their spoken word.
- **Document card (Component: quote-card):** white card x 140–1780, y 170–740, #ead9a8 border, source label in red
  above the words, the material's own English sentence in Georgia 48–54 px (never paraphrased: the scene writer
  takes it from the material), key phrase swept with highlightSoft on its word; a sand gist panel y 770–960 labelled
  "सार" with the Hindi gist. The voice doesn't read it; it holds the whole scene.
- **Point list:** up to 5 rows, x 200–1720, each row 120–140 px tall starting y 240, a red number disc at x 240, Hindi
  text 46–48 px; each row lands on its word; earlier rows dim to supporting grey only when a 5th arrives.
- **Recap (Component: recap-card):** envelope card x 260–1660, y 160–980, 3–4 rows, each ticks green on its word;
  continues across the recap's scenes (rows replaced by `out` and new rows in the next scene, the envelope stays).
- Transitions: `cut` within a chapter when the layout carries on; `fade` (0.5) when a new screen starts inside a
  chapter; `wipe` from right (0.6) at each new Part's first scene.

### Real photos (paper cut-outs, white border, tilted 1–2°, small credit caption)

Library: `ledger-cash-book-open` (s076, s125), `post-office-counter-scale` (s188),
`customs-declaration-label-cutout` (s201). New (see materials.json): `india-red-letter-box` (s156),
`indian-rupee-banknotes` (s183). Every scene using a photo also works with a drawn stand-in (named in its section).

## Continuity

No character, so continuity is layout: the account bag is always the same piece at the same look (sand, cord, tag);
the cash bag is always the leather pouch; the SO slip is always the red-banded sheet and the DTR the sand-headed sheet,
so the s035–s038 trap reads at a glance. HO is always above SO in direction diagrams (down = HO→SO, up = SO→HO,
matching "slip नीचे आती है, report ऊपर जाती है"). Scenes marked `Continues` keep the previous layout and cut; a new
screen fades; a new Part wipes in from the right. Wax colours never swap: inner cash bag black, outer account bag red
(combined duty only). Every scene's first frame already shows its anchor (or what carries over); nothing leaves before
the cut except where a section says `out` to make room.

## s022
Continues: s021
Section label: PART 1 · HO TO SO
Idea: HO→SO on request; system slips replace the paper SO slip; no blank paper slip daily. Transition: cut. Framing: wide.
Layout: screen panel moves left (x 120–1000). Right column x 1080–1800: row "HO → SO: माँगने पर" y 300; at 4.56 a paper SO slip icon (scale 0.5) at (1250, 600) and a system-slip icon (printed slip with a tiny monitor) at (1600, 600), arrow between labelled "की जगह"; at 8.34 a blank paper slip at (1440, 880) with a slate cross and "रोज़ ज़रूरी नहीं".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen panel `move` by [-440, 0] soft |
| 1.74 | | — | "माँगने पर" row `reveal` |
| 4.56 | | — | paper slip `pop` |
| 6.78 | | — | arrow `draw`; system slip `pop` |
| 8.34 | | — | blank slip `pop` |
| 10.14 | | — | slate cross `draw` |
| 12.34 | | — | "रोज़ ज़रूरी नहीं" `fade` |

## s023
Continues: no
Section label: PART 1 · HO TO SO
Idea: APT 2.0 flow: SO asks → HO approves → HO starts cash remittance in APT (menu path). Transition: fade 0.5. Framing: wide.
Layout: "APT 2.0" red pill at top centre y 180. Three step cards across y 260–560 (x 160–640, 720–1200, 1280–1760), red discs, 48 px: 1 "SO: cash की माँग" · 2 "HO: approve" · 3 "HO: cash remittance"; red arrows between. Below: white path bar x 160–1760, y 660–780: "Treasury › Cash and Cheque › Cash Remittance" Inter 48 px. Source grey 34 px at y 900: "HO and SO work norms under APT 2.0 · 27 March 2026 · Treasury items 3 and 4". `treasury-bank-icon` not used here (menu name only).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill, three empty card frames + source shown |
| 2.14 | | — | card 1 text `reveal` |
| 4.78 | | — | arrow `draw`; card 2 text `reveal` |
| 7.60 | | — | arrow `draw`; card 3 text `reveal` |
| 8.52 | | — | path bar `reveal` from left (dur 1.2) |
| 10.34 | | — | `highlight` words "Cash Remittance" |

## s024
Continues: no
Section label: PART 1 · HO TO SO
Idea: Remittance Memo goes inside the cash bag; the bag is sealed, weighed and labelled by hand. Then SB slip. Transition: fade 0.4. Framing: wide; sub-shot at 10.57.
Layout: `leather-cash-bag` scale 1.5 base (720, 900); a small `invoice-sheet` "Remittance Memo" (scale 0.45) above its mouth at (720, 380); term "Remittance Memo / धन प्रेषण ज्ञापन" at (1380, 260). Heading "हाथ से" y 380 and three chips right x 1180–1780: "seal" y 480, "तौल" y 620, "label" y 760; note "cash bag के अंदर" y 960 left. Shot `#sb` (10.57→): `premium-receipt-slip` "SB slip" scale 1.4 at (720, 600), term "SB slip / बचत बैंक पर्ची" at right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cash bag shown |
| 0.24 | | — | memo `pop`; term `words` |
| 1.40 | | — | memo `fall` into the bag mouth (by 300), then `out` |
| 2.56 | | — | note "cash bag के अंदर" `fade`; `underline` "अंदर" |
| 5.14 | | — | "हाथ से" `fade` |
| 5.94 | | — | `#seal` `color` to #2b2622; chip "seal" `pop` |
| 7.12 | | — | chip "तौल" `pop` |
| 8.96 | | — | `#label` `pulse`; chip "label" `pop` |
| 10.57 | | — | shots `#sb`; slip `pop`; term `words` |

