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

## s063
Continues: s062
Section label: PART 3 · CLOSING AND OPENING
Idea: if the system shows the remittance in workflow and daily report, the hand entry isn't needed; then the sealed cash bag.
Transition: cut. Framing: wide.
Layout: three cards stay; a sand banner y 940–1000: "System workflow + daily report में दिखे → हाथ की entry ज़रूरी नहीं". Cards 1 and 3 dim to grey.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | holds |
| 0.94 | — | — | `slide` banner from down |
| 6.06 | — | — | cards 1, 3 `color` grey; `underline` "ज़रूरी नहीं" |
| 6.92 | {on:'#card2', zoom:1.15} | — | push to the cash bag card |

## s064
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: the sealed cash bag stays in the SPM's personal custody till handed to the carrier; then at the HO the mail/delivery department hands account bags to the Treasurer under receipt.
Transition: fade 0.5. Framing: wide; sub-shots `#custody` 0, `#ho-open` 5.0.
Layout `#custody`: cash bag (960, 760) scale 1.4 in a dashed ring, pill "SPM की personal custody" y 920; mail van icon at (1600, 780). `#ho-open`: title "HO पर SO का bag खोलना" y 200; HO icon (300, 520) scale 0.6; left card "Mail / delivery department" → arrow → right card "Treasurer", a stack of account bags between; `premium-receipt-slip` "Receipt" on the arrow.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | custody shot: bag + ring; `draw` van |
| 1.98 | — | — | `pop` pill; 3.72 `highlight` "custody" |
| 5.00 | — | — | shots `#ho-open`; title `type` |
| 8.46 | — | — | left card `slide` |
| 10.48 | — | — | bags `pop`; 12.40 receipt `pop`; 13.10 right card `slide` |

## s065
Continues: s064
Section label: PART 3 · CLOSING AND OPENING
Idea: the Treasurer checks bag, seal, cord and label, opens it in the Sub-Account Assistant's presence, takes the cash bag out, and gives the rest at once to the Sub-Account Assistant.
Transition: cut. Framing: wide.
Layout: `#ho-open` cards move up (y 260); centre account bag (960, 800) scale 1.4 with four check tags round it: "bag" (620, 640), "seal" (1300, 560), "डोरी" (1300, 720), "label" (620, 820), each ticking green. Right card "Sub-Account Assistant" x 1440–1760, y 800.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards `move` up; `pop` bag |
| 0.88 | — | — | ticks: bag 0.88, seal 1.38, डोरी 1.82, label 2.58 |
| 4.90 | — | — | `slide` Sub-Account Assistant card; 6.84 bag `pulse` |
| 7.84 | — | — | `pop` cash bag above the mouth at (960, 480) |
| 9.66 | — | — | document stack `move` to the Sub-Account Assistant card; pill "तुरंत" `pop` |

