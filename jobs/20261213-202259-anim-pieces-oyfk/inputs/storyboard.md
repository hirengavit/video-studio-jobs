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

## s001
Continues: no
Section label: OVERVIEW
Idea: the hook title already on screen: two offices joined by the account bag. Transition: none (first scene). Framing: wide, slow push 1.0→1.05 over the scene; s002 continues at 1.05 and eases back.
Layout: title "Head Office और Sub Office" Inter/Devanagari 84 px ink at y 260, centred; subtitle "रोज़ की प्रक्रियाएँ" 56 px heading-red y 350. `post-office-icon` "HO" base (520, 820) scale 0.9; "SO" base (1400, 820) scale 0.9; a dashed ink path between them at y 700 with `insured-letter-bag` (scale 0.8, tag "Account bag") at (960, 720). Grey round postmark (r 120) at (1560, 300): "Postal Manual · Vol VI, Part III".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide → push 1.05 by 10.0 | — | title, both offices, bag and path already shown |
| 1.30 | | — | `pulse` HO sign |
| 2.40 | | — | `pulse` SO sign |
| 4.08 | | — | subtitle `words` |
| 7.16 | | — | postmark `stamp` (rot -6) |
| 9.40 | | — | `underline` "Vol VI, Part III" words |

## s002
Continues: s001
Section label: OVERVIEW
Idea: the edition date, then the whole picture starts: the direction diagram. Transition: cut. Framing: holds 1.05 to 5.48, eases to 1.0 by 6.2.
Layout: s001 as is; at 1.18 a small red date pill under the postmark (1560, 450) "Revised edition · 18 May 2021" Inter 44 px. At 5.48 sub-shot `#map` = direction diagram (Shared): HO above, SO below, arrows not yet drawn.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | 1.05 | — | s001 layout holds |
| 1.18 | | — | date pill `pop` with "Revised edition" |
| 2.38 | | — | "18 May 2021" `type` inside pill, `highlight` on 3.18 |
| 5.48 | ease → 1.0 | — | shots: `#map`; HO icon `fade` |
| 7.92 | | — | HO sign `pulse` |
| 8.64 | | — | SO icon `pop` |
| 9.60 | | — | down arrow `draw` (dur 0.6) |

## s003
Continues: s002
Section label: OVERVIEW
Idea: every day the account bag travels; what's inside; month-end SPM's monthly report goes up. Transition: cut. Framing: wide.
Layout: direction diagram. Account bag (scale 0.7) at (780, 580) on the down arrow. Contents chips left (x 160–680): "हिसाब" y 300, "documents" y 420, `leather-cash-bag` (scale 0.6) with "Cash bag / नकदी थैला" y 600. Right side: `invoice-sheet` (scale 0.8) at (1480, 520) header "Monthly report", Hindi "मासिक रिपोर्ट" under it, beside the up arrow.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | diagram, down arrow shown |
| 0.42 | | — | "हर दिन" small grey chip at (560, 580) `fade` |
| 1.02 | | — | account bag `pop`, `move` by [0, 60] soft |
| 3.12 | | — | "हिसाब" chip `slide` from left |
| 3.94 | | — | "documents" chip `slide` |
| 5.92 | | — | cash bag + term `pop` (dashed outline = "ज़रूरत हो तो") |
| 6.84 | | — | up arrow `draw` |
| 8.10 | | — | "SPM" label beside the SO sign `fade` |
| 9.06 | | — | monthly report sheet `slide` up; term `words` |

## s004
Continues: no
Section label: OVERVIEW
Idea: office-only rules (three icons), then the 8-part chapter map, first group of four. Transition: fade 0.5. Framing: wide.
Layout: shot `#office` (0–5.49): heading "Office के अंदर" y 200; three white icon cards across y 300–800 at x 260–700, 740–1180, 1220–1660: complaint book (`register-book` scale 0.5, "Complaint"), `letter-box-hour-plate` (scale 0.8, "Letter box"), `note-bundle-icon` ("Currency notes"); Hindi lines under each (शिकायत · पत्र पेटी · करेंसी नोट). Shot `#chapters` (5.49→): chapter-map card x 140–1780, y 150–980, two columns: left header "Account bag" with small bag icon, rows 1–4; right rows 5–8; row text Hindi/English 42 px, red number discs. Rows exactly as screen-notes "Chapter 1 map". Source postmark small at the card's bottom right: "Postal Manual Vol VI, Part III · revised edition 18 May 2021".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#office` with heading shown |
| 1.18 | | — | complaint card `pop` |
| 1.80 | | — | letter-box card `pop` |
| 2.86 | | — | currency card `pop` |
| 5.49 | | — | shots `#chapters`; card + 8 number discs + postmark `fade` |
| 6.41 | | — | discs `pulse` stagger 0.05 |
| 8.39 | | — | rows 1–4 `reveal` from left, stagger 0.3 |
| 9.61 | | — | left header "Account bag" `highlight` |

## s005
Continues: s004
Section label: OVERVIEW
Idea: the map keeps building: rows 1–4 named again, then row 5, then the start of the office group. Transition: cut. Framing: wide.
Layout: s004's chapter map; rows 1–4 visible. Row 5 "SPM की monthly report", row 6 "Complaint book और records".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map, rows 1–4; `highlight` rows 1–2 (soft) |
| 2.14 | | — | `highlight` row 3 |
| 4.60 | | — | `highlight` row 4 |
| 6.08 | | — | row 5 `reveal` |
| 9.44 | | — | bracket "Office के तीन काम" `draw` beside the rows 6–8 slots |
| 11.12 | | — | row 6 `reveal` |

## s006
Continues: s005
Section label: OVERVIEW
Idea: the last two rows complete the map; hold it. Transition: cut. Framing: wide, push 1.0→1.04.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.04 by 3.4 | — | row 7 "Letter box clearance और business hours notice" `reveal` |
| 1.92 | | — | row 8 "Currency notes: permission और insurance" `reveal` |
| 2.60 | | — | whole map holds |

## s007
Continues: no
Section label: PART 1 · HO TO SO
Idea: key term Account bag, the bag between HO and SO and what goes in it. Transition: wipe from right 0.6. Framing: wide.
Layout: left: term card "Account bag" 96 px at (560, 260), "लेखा थैला" 52 px red under it. Below it: `insured-letter-bag` scale 1.4, base (560, 900), tag "Account bag". Right: HO icon (1300, 520) scale 0.6 and SO icon (1640, 520) scale 0.6 with a double-headed ink arrow between. Below right (x 1180–1780): three contents chips y 680 / 790 / 900: "accounts", "documents", cash bag icon + "Cash bag / नकदी थैला" (dashed border = only if needed).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag + "Account bag" shown |
| 0.30 | | — | "लेखा थैला" `fade` |
| 0.98 | | — | HO `pop` |
| 2.46 | | — | SO `pop`; arrow `draw` |
| 5.58 | | — | "accounts" chip `slide` from left |
| 7.40 | | — | "documents" chip `slide` |
| 9.72 | | — | cash-bag chip `pop` |

## s008
Continues: no
Section label: PART 1 · HO TO SO
Idea: HO checks its offices' accounts; SO sends its accounts up. Transition: fade 0.5. Framing: wide.
Layout: HO icon base (960, 420) scale 0.8; three SO icons base y 950 at x 480 / 960 / 1440 scale 0.55; thin lines from HO to each. Caption top "HO: नीचे के offices के accounts की जाँच" 48 px at y 180.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | HO shown |
| 1.52 | | — | three SOs `pop` stagger 0.15; lines `draw` |
| 2.12 | | — | caption `words` |
| 2.48 | | — | small green ticks over each SO, stagger 0.2 |
| 3.96 | | — | middle SO `pulse` |
| 4.84 | | — | `invoice-sheet` "accounts" (scale 0.4) `slide` up from the middle SO toward HO |
| 5.78 | | — | second sheet "documents" `slide` up |
| 7.94 | | — | HO sign `pulse` |

## s009
Continues: no
Section label: PART 1 · HO TO SO
Idea: term Sub-Postmaster = SPM; then "direction matters most" opens the direction diagram. Transition: fade 0.4. Framing: wide; sub-shot at 5.04.
Layout: shot `#spm`: SO icon (480, 760) scale 1.0; term card right: "Sub-Postmaster" 92 px at (1250, 430), "उप डाकपाल" 50 px under, big "SPM" pill (red, white 80 px) at (1250, 680); "SO का in-charge" 48 px grey at (1250, 280). Shot `#dir` (5.04→): direction diagram, arrows undrawn; heading at y 170 "थैले की दिशा" 64 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#spm`: SO icon shown |
| 0.70 | | — | "SO का in-charge" `fade` |
| 1.84 | | — | "Sub-Postmaster" `tracking`; Hindi `fade` +0.5 |
| 3.64 | | — | SPM pill `stamp` |
| 5.04 | | — | shots `#dir` |
| 6.16 | | — | heading `words`; both arrows `draw` (dur 0.8, stagger 0.3) |
| 7.10 | | — | `underline` "दिशा" |

## s010
Continues: s009
Section label: PART 1 · HO TO SO
Idea: what travels each way. Transition: cut. Framing: wide.
Layout: direction diagram (s009 `#dir`). Left cards (down): "निर्देश" y 460, "सामान" y 600. Right cards (up): "Daily transaction report" with "दैनिक लेन-देन रिपोर्ट" (DTR sheet icon) y 460, "documents" y 640.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | diagram + heading; down arrow `pulse` |
| 1.68 | | — | "निर्देश" `slide` from left |
| 2.62 | | — | "सामान" `slide` from left |
| 4.14 | | — | up arrow `pulse` |
| 6.14 | | — | DTR card `slide` from right; Hindi `fade` +0.5 |
| 8.22 | | — | "documents" `slide` from right |

## s011
Continues: no
Section label: PART 1 · HO TO SO
Idea: the HO→SO bag must carry an SO slip; the other five items appear on screen. Transition: fade 0.5. Framing: wide.
Layout: list card x 160–1760, y 150–990, heading "HO → SO account bag" red 56 px at y 215, source "Rule 17 · Vol VI Part III" grey 36 px right. Row 0 (y 300, sand band): `registered-list-sheet` mini "SO slip" + "हमेशा ज़रूरी" + green tick. Under a thin rule "ज़रूरत हो तो" grey: five rows y 430–930 (100 px each), red discs 1–5, 44 px: 1 Cash bag: cash, postage और non-postal stamps · 2 बेचने के लिए IPOs · 3 Passbooks, SB warrants of payment, बाकी SB documents (SB slip में) · 4 BOs की daily transaction reports (जाँच के बाद लौटती) · 5 SO slip के remarks column वाले documents.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading shown |
| 0.44 | | — | "HO → SO" `highlight` |
| 4.00 | | — | SO-slip row `slide` up |
| 5.40 | | — | green tick `draw` |
| 6.78 | | — | "ज़रूरत हो तो" `fade` |
| 7.64 | | — | rows 1–5 `reveal`, stagger 0.25 (all readable by 9.46, held through s014) |

## s012
Continues: s011
Section label: PART 1 · HO TO SO
Idea: items 1 and 2 explained on the held list. Transition: cut. Framing: wide → `{on: row 1}` zoom 1.08 at 0.6, back to 1.0 at 6.9.
Layout: s011's list; a small `leather-cash-bag` icon (scale 0.35) at the right end of row 1 (x 1620); a plain ink IPO slip icon at row 2's right end.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list held |
| 0.60 | zoom 1.08 on row 1 | — | row 1 `highlight`; cash-bag icon `pop` |
| 3.12 | | — | `underline` words "postage" |
| 4.48 | | — | `underline` words "non-postal stamps" |
| 6.94 | ease → 1.0 | — | row 2 `highlight` |
| 8.76 | | — | IPO icon `pop`; "IPOs" `pulse` |

## s013
Continues: s012
Section label: PART 1 · HO TO SO
Idea: item 3 and the SB slip that lists them. Transition: cut. Framing: wide.
Layout: s011 list; `premium-receipt-slip` (scale 0.45, header "SB slip") enters at row 3's right end (x 1600, y 700).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 `highlight` |
| 0.74 | | — | `underline` words "Passbooks" |
| 1.82 | | — | `underline` words "SB warrants of payment" |
| 7.86 | | — | SB slip `pop` |
| 8.20 | | — | `highlight` words "SB slip में" |

## s014
Continues: s013
Section label: PART 1 · HO TO SO
Idea: items 4 and 5. Transition: cut. Framing: wide, gentle push 1.0→1.04.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.04 by 11 | — | list held |
| 1.54 | | — | row 4 `highlight` |
| 4.36 | | — | `underline` words "जाँच के बाद लौटती" |
| 6.18 | | — | row 5 `highlight` |
| 9.80 | | — | `underline` words "remarks column" |

## s015
Continues: no
Section label: PART 1 · HO TO SO
Idea: exact words of Rule 17 ("must contain"), then the four things an SO slip tells. Transition: fade 0.5. Framing: wide.
Component: quote-card — source label "Rule 17 · Postal Manual Vol VI, Part III"; the material's own English sentence of Rule 17 (word for word from the material); highlight "must contain"; postmark "Rule 17"; gist "सार: SO slip हमेशा; बाकी ज़रूरत पड़ने पर।" Shot `#quote` 0–6.23.
Shot `#r18` (6.23→): card x 160–1760, y 150–990: heading "SO slip बताती है" 60 px red, source "Rule 18 · Vol VI Part III" grey; `registered-list-sheet` (scale 0.9) at left x 200–490; four empty numbered row slots right (x 560–1720, y 300 / 460 / 620 / 780).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | quote card shown |
| 1.78 | | — | `highlight` "must contain" |
| 2.98 | | — | gist panel `fade` |
| 6.23 | | — | shots `#r18`; heading `words` |
| 8.05 | | — | discs 1–4 `pop` stagger 0.15 |

## s016
Continues: s015
Section label: PART 1 · HO TO SO
Idea: three of the four points land. Transition: cut. Framing: wide.
Rows (48 px): 1 "भेजे गए cash की रकम और ब्योरा" · 2 "भेजे गए documents का ब्योरा" · 3 "दिए गए IPOs के serial numbers और value".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#r18` held |
| 0.64 | | — | row 1 `reveal` |
| 3.46 | | — | row 2 `reveal` |
| 5.62 | | — | row 3 `reveal` |
| 7.52 | | — | `highlight` words "serial numbers" |

## s017
Continues: s016
Section label: PART 1 · HO TO SO
Idea: row 4, then the SPM's personal responsibility stamp. Transition: cut. Framing: wide → `{on: '#resp'}` zoom 1.06 at 6.3.
Layout: row 4 "निर्देश या दूसरी जानकारी"; red perforated `form-number-stamp` `#resp` at x 1260–1640, y 800–990 (right of the row text, nothing under it): white "SPM" 72 px and "personal ज़िम्मेदारी" 44 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 held |
| 0.28 | | — | row 4 `reveal` |
| 4.20 | | — | `underline` words "निर्देश" |
| 6.34 | zoom 1.06 | — | `#resp` `stamp` |
| 7.98 | | — | `highlight` words "personal ज़िम्मेदारी" |

## s018
Continues: no
Section label: PART 1 · HO TO SO
Idea: delayed remittance: SPM tells both HO and the Superintendent. Transition: fade 0.5. Framing: wide.
Layout: heading "मँगाया पैसा समय पर नहीं आया" 56 px at y 200 with a small clock icon. SO icon (420, 820) scale 0.8 labelled "SPM"; HO icon (1460, 520) scale 0.6; a red-bordered nameplate card "Superintendent" 52 px with "अधीक्षक" under it at (1460, 860) (no person). Arrows from SO to each (ink, red heads).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | SO icon + heading shown |
| 0.82 | | — | clock icon `pop` |
| 2.46 | | — | `underline` words "नहीं आया" |
| 3.58 | | — | SO "SPM" label `pulse` |
| 5.24 | | — | HO `pop`; arrow to HO `draw` |
| 7.30 | | — | Superintendent card `pop`; arrow `draw` |

## s019
Continues: s018
Section label: PART 1 · HO TO SO
Idea: HO's own delay → HO reports to the Superintendent; then the two kinds of delay. Transition: cut. Framing: wide; sub-shot at 5.94.
Layout: same; at 0.64 SO and its arrows dim (supporting grey); new arrow HO → Superintendent. Shot `#kinds` (5.94→): heading "देरी दो तरह की" 60 px; two cards side by side x 160–940 and 980–1760, y 340–860, discs 1 and 2: card 1 "मँगाया पैसा भेजने में" with a rupee-arrow icon; card 2 filled in s020.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s018 layout |
| 0.64 | | — | SO + arrows `color` to #6f6a63 |
| 2.76 | | — | HO `pulse` |
| 3.56 | | — | arrow HO → Superintendent `draw` |
| 5.94 | | — | shots `#kinds`; heading `words` |
| 6.50 | | — | both card frames `pop` stagger 0.2 |
| 8.10 | | — | card 1 text `reveal` |

## s020
Continues: s019
Section label: PART 1 · HO TO SO
Idea: the second kind of delay; then the SO signs and date-stamps received slips. Transition: cut; sub-shot at 3.17. Framing: wide.
Shot `#kinds` card 2 "मिले पैसे की पावती देने में" (receipt icon). Shot `#file` (3.17→): `registered-list-sheet` "SO slip" big (scale 1.3) at (620, 600); a signature line at its bottom; round grey date-stamp (r 90) at (760, 760); keywords right "sign + date-stamp → monthly bundles" built as three chips x 1100–1780, y 360 / 520 / 680.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#kinds` card 1 shown |
| 0.46 | | — | card 2 text `reveal` |
| 3.17 | | — | shots `#file`; slip `slide` up |
| 6.55 | | — | signature path `write`; chip "sign" `pop` |
| 7.67 | | — | date-stamp `stamp`; chip "date-stamp" `pop` |

## s021
Continues: s020
Section label: PART 1 · HO TO SO
Idea: filed in monthly bundles; then the APT 2.0 system way begins. Transition: cut; sub-shot at 3.29. Framing: wide.
Layout `#file` plus a stack of three tied slips (bundle, ink string) at (620, 920) and chip 3 "monthly bundles". Shot `#apt` (3.29→): `computer-screen-panel` scale 1.3 centred (960, 600); heading "आज का तरीका: APT 2.0" 60 px at y 180.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#file` held |
| 0.64 | | — | bundle `pop`; chip "monthly bundles" `pop` |
| 3.29 | | — | shots `#apt`; screen `fade` |
| 4.25 | | — | heading `words` |
| 6.67 | | — | on screen: "cash" row `reveal` |
| 7.73 | | — | "documents" row `reveal` |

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

## s025
Continues: s024
Section label: PART 1 · HO TO SO
Idea: the SB slip's form is SB-27; the SB-27 flow starts. Transition: cut; sub-shot at 3.56. Framing: wide.
Layout `#sb` + `form-number-stamp` (scale 0.8) at (1450, 700) "SB-27". Shot `#flow` (3.56→): heading "SB-27: HO से SO तक" 52 px y 175; six step cards in two rows of three (x 160–640, 720–1200, 1280–1760; row 1 y 230–560, row 2 y 620–950), red discs 1–6, 44 px. Step 1: "SB Assistant: entries का असली documents से मिलान".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#sb` held |
| 1.68 | | — | "SB-27" stamp `stamp` |
| 3.56 | | — | shots `#flow`; heading `words`; 6 empty frames `fade` |
| 4.70 | | — | step 1 `reveal` |
| 9.74 | | — | `highlight` words "मिलान" |

## s026
Continues: s025
Section label: PART 1 · HO TO SO
Idea: steps 2 and 3. Transition: cut. Framing: wide.
Step 2: "cover में रखकर seal; cover पर office का नाम" (small envelope icon). Step 3: "receipt पर → Sub-Account Assistant" with "उप लेखा सहायक" under the term.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | step 1 held |
| 2.22 | | — | step 2 envelope icon `pop` |
| 3.22 | | — | step 2 text `reveal` |
| 5.98 | | — | `underline` words "office का नाम" |
| 8.84 | | — | step 3 `reveal` |
| 10.16 | | — | "Sub-Account Assistant" `highlight` |

## s027
Continues: s026
Section label: PART 1 · HO TO SO
Idea: steps 4 and 5. Transition: cut. Framing: wide. Steps 1–3 dim to supporting grey as step 5 lands.
Step 4: "दर्ज करके उस SO की SO slip के साथ". Step 5: "SO पर: SB slip से तुरंत मिलान".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–3 held |
| 0.56 | | — | step 4 `reveal` |
| 3.22 | | — | `highlight` words "SO slip के साथ" |
| 5.52 | | — | step 5 `reveal`; steps 1–3 `color` #6f6a63 |
| 9.52 | | — | `underline` words "तुरंत" |

## s028
Continues: s027
Section label: PART 1 · HO TO SO
Idea: step 6, the flow complete. Transition: cut. Framing: wide.
Step 6 on a sand card with green tick: "SB slips → monthly bundles" with the bundle icon.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–5 held |
| 0.78 | | — | step 6 `reveal` |
| 2.12 | | — | bundle icon `pop` |
| 3.42 | | — | green tick `draw` |

## s029
Continues: no
Section label: PART 2 · SO TO HO
Idea: reverse direction: SO → HO bag; three things it may carry. Transition: wipe from right 0.6. Framing: wide.
Layout: direction diagram; up arrow highlighted, down arrow grey. Account bag (scale 0.7) on the up arrow at (1140, 580). Right cards x 1240–1760: 1 DTR sheet (`invoice-sheet` scale 0.5, header "DTR") + "Daily transaction report / दैनिक लेन-देन रिपोर्ट" y 300; 2 "documents" y 540; 3 cash bag (s030) y 760. Heading "SO → HO account bag" y 170.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | diagram + heading shown |
| 0.26 | | — | down arrow `color` #6f6a63 |
| 1.64 | | — | up arrow `draw` (red) |
| 4.14 | | — | account bag `pop` |
| 5.32 | | — | three disc slots `pop` stagger 0.15 |
| 7.22 | | — | item 1 `slide` from right |
| 9.92 | | — | item 2 `slide` from right |

## s030
Continues: s029
Section label: PART 2 · SO TO HO
Idea: cash bag for HO; documents go only if the transaction happened that day; the list of 14. Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | items 1–2 held |
| 0.88 | | — | item 3: `leather-cash-bag` (scale 0.5) + "HO के लिए पैसा" `pop` |
| 4.63 | | — | sand note band x 160–1760, y 900–990: "documents तभी, जब उस दिन लेन-देन हुआ" `reveal` |
| 9.17 | | — | `highlight` words "उस दिन" |
| 11.33 | | — | "14 items" red pill `pop` at (1600, 200) |

## s031
Continues: no
Section label: PART 2 · SO TO HO
Idea: the full 14-item list, three tinted groups, held through s034. Transition: fade 0.4. Framing: wide (held still; the layout never changes during the read).
Layout: heading line y 150: "SO → HO: साथ के documents (14)" left, "Rules 35 and 36 · Vol VI Part III" grey right. Three column cards y 190–990: group 1 x 100–620 (red header "Money orders और Postal Orders"), group 2 x 660–1260 ("पैसे के सबूत"), group 3 x 1300–1820 ("बाकी records"); light tints (sand / white / sand). Rows 34–36 px English (Hindi lines ≥ 34 px), two lines max, numbered 1–3 / 4–8 / 9–14 exactly as screen-notes Part 2 table; rows 7 and 11 get their yellow highlight in s033.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards with headers; all 14 rows `fade` stagger 0.04 (screen पर है) |
| 1.52 | | — | headers `pulse` stagger 0.2 |
| 2.90 | | — | group 1 border `color` #f2b705 (stroke) |
| 7.00 | | — | group 2 border yellow; group 1 border back to #ead9a8 |
| 9.36 | | — | `underline` row 4 "vouchers" |
| 10.22 | | — | `underline` row 5 "receipts" |

## s032
Continues: s031
Section label: PART 2 · SO TO HO
Idea: group 3 and its examples, plus third-party vouchers (row 8). Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | group 3 border yellow; group 2 border back |
| 2.40 | | — | row 13 "accountable articles booked" `highlight` (soft) |
| 5.16 | | — | row 11 "BOs की DTRs" `highlight` |
| 6.62 | | — | row 8 `underline` words "outside the system" |
| 9.66 | | — | `highlight` words "WUIMT" |
| 11.86 | | — | `highlight` words "e-Post" |
| 12.52 | | — | `highlight` words "Aadhaar" |

## s033
Continues: s032
Section label: PART 2 · SO TO HO
Idea: two items to remember: ACG-17 receipts and DTRs of BOs in direct account. Transition: cut. Framing: wide → `{on: row 7}` zoom 1.1 at 2.3; → `{on: row 11}` at 6.5.
Layout: small red "याद रखिए" tags (`form-number-stamp` mini, scale 0.3) beside rows 7 and 11.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | earlier soft highlights stay; group borders neutral |
| 2.34 | zoom 1.1 on row 7 | — | row 7 `highlight` (#f2b705, stays) |
| 4.18 | | — | `underline` words "ACG-17"; tag `pop` |
| 6.48 | move on row 11 | — | row 11 `highlight` (stays) |
| 8.16 | | — | tag `pop` |

## s034
Continues: s033
Section label: PART 2 · SO TO HO
Idea: it's a list of possible records, not a daily set. Transition: cut. Framing: back to wide by 1.5.
Layout: at 4.93 the table dims to 40 %, and a sand note card slides up over the lower middle (x 360–1560, y 640–940): "ये supporting records की list है" 52 px; under it "हर office में, हर दिन, सब नहीं होते" 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | ease → wide | — | table held |
| 0.98 | | — | `underline` row 11 words "direct account" |
| 4.93 | | — | table dims; note card `slide` from down |
| 5.21 | | — | line 1 `words` |
| 8.27 | | — | line 2 `words` |
| 10.59 | | — | `underline` words "सब नहीं" |

## s035
Continues: no
Section label: PART 2 · SO TO HO
Idea: the trap: SO slip and DTR are two different documents running in opposite directions. Transition: fade 0.5. Framing: wide.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल" with "SO slip ≠ Daily transaction report"; two cards: left `registered-list-sheet` "SO slip" with stamp "HO→SO"; right `invoice-sheet` "DTR" with stamp "SO→HO"; remember bar "दो अलग documents, उल्टी दिशा".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner shown |
| 2.44 | | — | warning triangle `pulse` |
| 2.96 | | — | left card `slide` from left |
| 5.24 | | — | right card `slide` from right |
| 8.28 | | — | "≠" `pop` between cards |
| 10.98 | | — | stamps `stamp` stagger 0.4 |
| 11.66 | | — | remember bar `reveal` |

## s036
Continues: no
Section label: PART 2 · SO TO HO
Idea: literal directions on the diagram. Transition: fade 0.4. Framing: wide.
Layout: direction diagram; SO slip sheet (scale 0.6) left of the down arrow, label "SO slip ↓"; DTR sheet right of the up arrow, label "Daily transaction report ↑".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | diagram, arrows grey; SO slip sheet `pop` at (440, 380) |
| 1.44 | | — | down arrow `color` #9e1b1b |
| 2.50 | | — | SO slip `move` by [0, 340] soft |
| 4.42 | | — | DTR sheet `pop` at (1480, 860) |
| 6.48 | | — | up arrow `color` #9e1b1b |
| 7.48 | | — | DTR `move` by [0, -340] soft |

## s037
Continues: s036
Section label: PART 2 · SO TO HO
Idea: a wrong option is struck; then "one thing can travel both ways". Transition: cut; sub-shot at 7.39. Framing: wide.
Layout: option card over the lower diagram (x 360–1560, y 760–940, white, slate border): "SO अपनी SO slip HO को भेजता है" 50 px. Slate cross circle at its right (1600, 850). Shot `#both` (7.39→): direction diagram fresh with heading "एक चीज़, दोनों दिशाएँ" y 170.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | diagram from s036; option card `slide` up |
| 2.98 | | — | `highlight` words "SO slip" |
| 6.38 | | — | `strike` (slate #4b4f58); slate cross `draw` |
| 7.39 | | — | shots `#both`; heading `words` |

## s038
Continues: s037
Section label: PART 2 · SO TO HO
Idea: BO daily reports go up SO→HO, and come back down after checking. Transition: cut. Framing: wide.
Layout: `#both` diagram; a sheet "BO daily report" (`invoice-sheet` scale 0.5, header "BO report") starts beside SO at (1380, 900).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | report sheet `pop` |
| 2.06 | | — | up arrow `color` red; report `move` by [0, -500] soft |
| 4.74 | | — | green tick on the report `draw`, label "जाँच" |
| 5.68 | | — | down arrow `color` red; a copy sheet `pop` at (560, 420) |
| 7.54 | | — | copy `move` by [0, 480] soft; label "लौट भी सकती" `fade` |

## s039
Continues: no
Section label: RECAP
Idea: recap of Parts 1–2 opens; first row. Transition: fade 0.5. Framing: wide.
Component: recap-card — title "Parts 1–2 · HO ⇄ SO", seal "4", rows: 1 "SO slip / उप डाकघर पर्ची" pill "HO→SO bag: ज़रूरी"; 2 "SPM" pill "personal ज़िम्मेदारी"; 3 "SB slip / बचत बैंक पर्ची" pill "SB-27 · monthly bundles"; 4 "Daily transaction report / दैनिक लेन-देन रिपोर्ट" pill "SO→HO + documents + cash bag".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title shown |
| 1.60 | | — | `underline` flap "RECAP · दोहराव" |
| 5.38 | | — | row 1 `reveal` |
| 9.72 | | — | row 1 tick `draw` (green) |

## s040
Continues: s039
Section label: RECAP
Idea: rows 2 and 3 tick. Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 held |
| 2.52 | | — | row 2 `reveal` |
| 3.82 | | — | row 2 tick `draw` |
| 5.34 | | — | row 3 `reveal` |
| 9.26 | | — | row 3 tick `draw` |

## s041
Continues: s040
Section label: RECAP
Idea: row 4 ticks; then the one-line rule: slip down, report up. Transition: cut; sub-shot at 8.22. Framing: wide.
Shot `#rule` (8.22→): direction diagram with the SO slip at the top of the down arrow (left) and the DTR at the bottom of the up arrow (right).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 held |
| 2.54 | | — | row 4 `reveal` |
| 7.38 | | — | row 4 tick `draw` |
| 8.22 | | — | shots `#rule` |
| 8.96 | | — | SO slip `move` by [0, 340] soft; label "नीचे" `fade` |

## s042
Continues: s041
Section label: RECAP
Idea: report goes up. Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | DTR `move` by [0, -340] soft |
| 0.48 | | — | label "ऊपर" `fade` |
| 1.20 | | — | both arrows `pulse` |

## s043
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: at the HO, the Sub-Account Assistant prepares the SO's documents; the SO slip carries the balances.
Transition: wipe from right (0.6). Framing: wide, still.
Layout: term card top x 960, y 230 ("Sub-Account Assistant" 88 px / "उप लेखा सहायक" 48 px red). Below: `post-office-icon` "HO" base (420, 900) scale 0.9; a document stack (drawn, sand sheets) at (900, 880); `registered-list-sheet` "SO slip" scale 1.0 at (1400, 900). Hindi caption under the slip at y 960: "उस दिन की SO reports के balance".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | HO icon already shown |
| 1.02 | — | — | `draw` document stack |
| 3.60 | — | — | `words` term English; 4.10 Hindi `fade` |
| 6.26 | — | — | `slide` SO slip from right |
| 9.68 | — | — | `fade` caption; 11.12 `highlight` words "balance" |

## s044
Continues: s043
Section label: PART 3 · CLOSING AND OPENING
Idea: balances written in words and figures; slip and documents go into the SO's account bag.
Transition: cut. Framing: wide, push to the slip then back.
Layout: as s043. Two pills beside the SO slip at x 1620: "शब्दों में" (y 640), "अंकों में" (y 760). `insured-letter-bag` (account bag, tag "Account bag") enters at (1100, 960) scale 1.0 after the caption leaves; documents and slip move toward its mouth.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s043 layout holds |
| 2.28 | {on:'#so-slip', zoom:1.15} | — | `pop` "शब्दों में" |
| 3.86 | — | — | `pop` "अंकों में" |
| 4.92 | wide, inOut | — | caption `out`; `pop` account bag |
| 5.14 | — | — | slip `move` by [-300, 60]; 5.80 documents `move` by [200, 80]; both `out` into the bag at 7.6 |
| 8.12 | — | — | `pulse` account bag |

## s045
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: no cash bag → the Sub-Account Assistant closes and seals the bag himself and passes it on under receipt; then where it goes.
Transition: fade 0.5. Framing: wide.
Layout: account bag centre (960, 760) scale 1.4 (`#seal` hidden). Top line y 230: "Cash bag न हो" with a slate-crossed cash bag icon at x 560. Grey label "Sub-Account Assistant" 44 px at y 470. Two pills under the bag y 900: "बंद + seal" (x 760), "receipt पर आगे" (x 1160). Right: small drawn mail bag icon at (1560, 760).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | account bag shown; `type` top line |
| 0.60 | — | — | `draw` cash bag icon, then slate cross `draw` |
| 2.04 | — | — | `fade` "Sub-Account Assistant" |
| 3.60 | — | — | `pop` pill "बंद + seal" |
| 6.10 | — | — | `pop` pill "receipt पर आगे" |
| 8.82 | — | — | `draw` mail bag icon |

## s046
Continues: s045
Section label: PART 3 · CLOSING AND OPENING
Idea: transfer under receipt: inside a mail bag → sorting department; loose → mail department. Then the empty-bag case begins.
Transition: cut. Framing: wide.
Layout: account bag moves left (x 400). Two route rows to its right: row 1 y 420: mail-bag icon → arrow → card "sorting department / छँटाई विभाग"; row 2 y 700: loose-bag icon → arrow → card "mail department / डाक विभाग". Cards x 1200–1760, English 60 px, Hindi 44 px under. Bottom sand strip y 900–990: "Bag में सिर्फ SO slip" + slip icon, then slate-crossed chips.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | account bag `move` by [-560, 0]; mail bag icon `move` to row 1 |
| 0.32 | — | — | `draw` arrow 1; `slide` card 1 from right |
| 2.12 | — | — | `draw` loose icon + arrow 2 |
| 3.88 | — | — | `slide` card 2 |
| 5.40 | — | — | `fade` bottom strip; 6.56 `pop` SO slip icon |
| 8.14 | — | — | `pop` slate-crossed chip "cash"; 9.34 "stamps" |

## s047
Continues: s046
Section label: PART 3 · CLOSING AND OPENING
Idea: only an SO slip, inside a mail bag → no closing or sealing needed; the fixed official does all this himself.
Transition: cut. Framing: wide, small push on the strip.
Layout: s046 kept; third slate chip "documents" in the strip. Over row 1's card a green pill "बंद और seal ज़रूरी नहीं" (y 520, x 1480). The strip grows a second line at y 1000: "ये सारे काम: तय official खुद".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `pop` chip "documents" at 0.30 |
| 1.74 | — | — | `pulse` row 1 mail bag icon |
| 4.24 | {zoom:1.08, y:-40} | — | 5.82 `pop` green pill |
| 7.21 | wide | — | 8.33 `type` second strip line |

## s048
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: one exception: a bag with no money may be closed and sealed by another official, but in the Sub-Account Assistant's presence.
Transition: fade 0.5. Framing: wide, still.
Layout: perforated key-fact stamp card (red, x 260–1660, y 180–420) "एक छूट" white 72 px. Below: account bag (960, 870) scale 1.2 with a slate "₹ ✗" disc at its shoulder; left card x 160–600 "दूसरा official"; right card x 1320–1760 "Sub-Account Assistant के सामने" (English 52 px, Hindi "उप लेखा सहायक" 40 px).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | red stamp card shown; 0.26 `stamp` "एक छूट" |
| 1.16 | — | — | `pop` account bag; 2.00 `pop` "₹ ✗" disc |
| 3.48 | — | — | `slide` left card from left |
| 6.12 | — | — | `pulse` account bag |
| 8.18 | — | — | `slide` right card from right; 9.30 `underline` "के सामने" |

## s049
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: with a cash bag inside: the seven steps are on screen (card A: steps 1–4, all four readable from 3.56).
Transition: fade 0.5. Framing: wide.
Layout: title y 190 "Cash bag अंदर: 7 कदम" (red 64 px). Point list x 200–1480, four rows at y 300/440/580/720, red number discs, Hindi 44 px: 1 "Sub-Account Assistant documents लेकर Treasurer के पास" · 2 "Treasurer पैसा cash bag में रखता है (गिनना ज़रूरी नहीं)" · 3 "cash seal + काला wax" · 4 "Sub-Account Assistant तौलता है; वज़न label + SO slip की दोनों copies पर". Right x 1500–1760: `leather-cash-bag` scale 0.8 at (1620, 960).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + cash bag shown |
| 2.86 | — | — | `pulse` "7" in title |
| 3.56 | — | — | rows 1–4 `reveal` from left, stagger 0.3 (steps on screen) |
| 6.66 | — | — | row 2 `highlight` (soft) |
| 8.02 | — | — | `highlight` words "cash bag में" |

## s050
Continues: s049
Section label: PART 3 · CLOSING AND OPENING
Idea: steps 3 and 4: cash seal with black wax; the Sub-Account Assistant is present but needn't count; he weighs the closed cash bag.
Transition: cut. Framing: wide.
Layout: s049 card. The cash bag gets `wax-seal` (#wax black) at its neck; `counter-scale` drawn under it at (1620, 990) scale 0.6, the bag resting on its pan.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 hold; row 3 `highlight` (soft) |
| 1.54 | — | — | `pop` black wax seal on the cash bag; `highlight` words "काला wax" |
| 7.04 | — | — | `underline` row 2 words "गिनना ज़रूरी नहीं" |
| 8.42 | — | — | `draw` counter-scale; cash bag `fall` onto the pan at 9.0 |
| 10.74 | — | — | row 4 `highlight` (soft); 12.26 needle `move` (small) |

## s051
Continues: s050
Section label: PART 3 · CLOSING AND OPENING
Idea: card B: steps 5–7: cash bag into the account bag, sub-account seal, held by the Treasurer till receipt. Then the "red wax" teaser.
Transition: cut. Framing: wide.
Layout: title stays; rows 1–4 `out` together at 0.0 and rows 5–7 come at y 300/440/580: 5 "cash bag, account bag में" · 6 "account bag पर sub-account seal" · 7 "receipt तक Treasurer के पास". Right: account bag (1560, 900) scale 1.1 replaces the scale; the cash bag drops into it.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 `out`; scale `out`; `pop` account bag |
| 0.32 | — | — | row 5 `reveal`; cash bag `move` into the bag mouth, then `out` at 1.8 |
| 3.14 | — | — | row 6 `reveal`; 4.94 `pop` small grey seal on the bag cord |
| 6.56 | — | — | row 7 `reveal`; 8.40 `highlight` "Treasurer के पास" |
| 10.75 | — | — | `pop` red wax drop icon beside the title (x 1500, y 190) |

## s052
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: Rule 26: the Sub-Account Assistant isn't given Mail or Sorting Assistant's work; if one person does both, two seals on every account bag.
Transition: fade 0.5. Framing: wide; slow push 5 % to the card.
Component: quote-card — source label "Rule 26 · Vol VI Part III", the material's exact combined-duties paragraph in Georgia (2–4 lines, word for word), postmark "RULE 26"; gist panel "सार: दोनों काम एक के पास हों, तो हर account bag पर 2 seals".
Layout: shared document card x 140–1780, y 170–740; gist y 770–960.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, source label and Georgia lines shown |
| 2.26 | — | — | `highlight` (soft) the phrase on Mail/Sorting Assistant |
| 7.28 | {zoom:1.05} | — | `fade` gist panel |
| 11.52 | — | — | `pop` yellow "2 seals" chip at the gist panel's right |

## s053
Continues: s052
Section label: PART 3 · CLOSING AND OPENING
Idea: with or without a cash bag: the Treasurer's cash seal in red wax right above the sub-account seal; the Postmaster tells all SOs.
Transition: cut. Framing: wide.
Layout: same card. A small seal-stack icon right of the gist (x 1600, y 860): grey sub-account seal with a red `wax-seal` above it.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card holds |
| 2.80 | — | — | `draw` seal stack, grey seal first |
| 4.32 | — | — | `pop` red wax seal above it |
| 6.62 | — | — | `highlight` words "red sealing wax" |
| 8.08 | — | — | gist `swap` to "Postmaster सभी SOs को बताता है: 2 seals" |

## s054
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: wax compare: inner cash bag = black wax; outer account bag = red wax, only in combined duty; "2 seals".
Transition: fade 0.5. Framing: wide, still.
Layout: top strip y 160 "HO के account bags पर 2 seals". Two white cards x 160–900 and 1020–1760, y 220–900. Left: "अंदर" caps, `leather-cash-bag` scale 1.1 at (530, 640) with a black `wax-seal`, caption "Cash bag · नकदी थैला" + pill "काला wax". Right: "बाहर" caps, account bag scale 1.2 at (1390, 660), red wax seal on the cord over a small grey sub-account seal, caption "Account bag · लेखा थैला" + pill "लाल wax · combined duty".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards + bags shown, no seals |
| 2.20 | — | — | `pop` strip "2 seals" |
| 4.86 | — | — | left caps `fade`; 6.52 `pop` black seal; 7.12 pill |
| 8.02 | — | — | right caps `fade`; 9.64 `pop` red seal; 10.02 pill |
| 11.30 | — | — | `highlight` "combined duty" |

## s055
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: in APT 2.0 too, a system entry does not replace checking the bag, weighing, sealing and receipt.
Transition: fade 0.5. Framing: wide.
Layout: left `computer-screen-panel` scale 0.75, base (520, 900), title "APT 2.0". Right: four checks stacked x 1080–1760 at y 300/440/580/720, each an icon + Hindi: "थैले की जाँच", "तौल", "seal", "receipt". A big ink "≠" at (960, 560). Bottom line y 960 red: "Entry इनकी जगह नहीं लेती".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen panel shown, "APT 2.0" on screen |
| 3.84 | — | — | `type` "System entry ✓" on screen |
| 5.34 | — | — | checks `pop` at 5.34, 6.78, 7.56, 8.60 |
| 9.58 | — | — | `draw` "≠"; 10.30 `fade` bottom line |

## s056
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: opening the bag at the SO: the SPM checks the account bag and the cash bag inside before opening.
Transition: fade 0.5. Framing: wide, slow push.
Layout: `post-office-icon` "SO" small at (260, 400) scale 0.5 as a place tag. Title y 210 "SO पर bag खोलना". Centre: sealed account bag (760, 880) scale 1.4; `leather-cash-bag` (1300, 880) scale 1.0. Grey pill "SPM" (960, 320). A drawn ink magnifier comes over the bags.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, SO tag, account bag shown |
| 2.60 | — | — | `pop` "SPM" pill |
| 3.66 | — | — | `pulse` account bag |
| 5.06 | — | — | `pop` cash bag |
| 6.66 | {zoom:1.06} | — | `draw` magnifier over the account bag; 8.58 `move` it to the cash bag |

## s057
Continues: s056
Section label: PART 3 · CLOSING AND OPENING
Idea: the weight is matched with the SO slip, then the bag is opened in the Sub-Account Assistant's presence; then the combined Treasurer/Sub-Account Assistant case.
Transition: cut. Framing: wide.
Layout: magnifier leaves; `counter-scale` under the cash bag (1300, 960) scale 0.7; SO slip (1650, 860) with a "वज़न" row highlighted; "=" between. Pill y 980 x 760: "Sub-Account Assistant के सामने खोला". The title leaves and a strip at y 200 reads "Treasurer + Sub-Account Assistant = एक official".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `out` magnifier; `draw` scale, cash bag rests on it |
| 1.20 | — | — | `slide` SO slip; 2.34 `draw` "=" |
| 4.00 | — | — | `pop` pill |
| 6.82 | — | — | title `out`; `type` strip |

## s058
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: if one official does both, weighing and opening happen before another official chosen by the Superintendent; in combined duty the SPM checks both seals.
Transition: fade 0.5. Framing: wide.
Layout: point list, two rows: 1 "तौलना + खोलना" → pill "Superintendent का चुना दूसरा official" (y 340); 2 "Combined duty: SPM दोनों seals देखता है" (y 600). Right x 1560: account bag scale 0.9 at (1600, 940) with a grey sub-account seal + red wax seal.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 left half shown |
| 3.92 | — | — | `slide` pill "Superintendent का चुना दूसरा official" |
| 7.28 | — | — | row 2 `reveal` |
| 10.16 | — | — | `pop` the two seals on the bag |

## s059
Continues: s058
Section label: PART 3 · CLOSING AND OPENING
Idea: also the cash seal's red wax; the SPM or Treasurer matches the cash bag's weight with the memo of remittance.
Transition: cut. Framing: wide.
Layout: row 2 gets a yellow chip "+ लाल wax". Row 3 y 820: "वज़न = memo of remittance" with a small `counter-scale` icon (x 420) and a white memo sheet (`invoice-sheet` scale 0.4, header "Memo") at x 1300.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 hold |
| 1.58 | — | — | `pop` chip "+ लाल wax"; `pulse` red seal |
| 2.50 | — | — | row 3 `reveal` |
| 5.84 | — | — | `pop` memo sheet; `highlight` "memo of remittance" |

## s060
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: the cash received is acknowledged in the system and the SO's daily report checked; then SO → HO dispatch.
Transition: fade 0.5. Framing: wide.
Layout: `computer-screen-panel` centred, base (960, 860) scale 0.95. Screen rows: "Cash · acknowledge" (green tick), "SO daily report · जाँच" (green tick). At 7.35 a red header strip at y 180: "अब: SO → HO" with an up arrow.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen panel shown |
| 1.40 | — | — | `type` row 1; 2.46 tick `draw` |
| 4.30 | — | — | `type` row 2; 5.70 tick `draw` |
| 7.35 | — | — | `slide` header strip from up |

## s061
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: SO dispatch: the SPM keeps articles and documents himself; cash or currency notes go in a cash bag inside; the weight is then written.
Transition: fade 0.5. Framing: wide.
Layout: header y 200 "SO से HO: dispatch". SO icon (300, 900) scale 0.6 labelled "SPM". Middle: account bag (900, 880) scale 1.3; document stack beside it (1250, 900). A cash bag drops into the account bag. At 6.9 `counter-scale` with a cash bag at (1600, 960) and a "वज़न" tag.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | header, SO icon, account bag |
| 0.92 | — | — | `draw` document stack; 1.82 `pop` "SPM खुद" pill |
| 3.74 | — | — | `pop` cash bag above the bag; 5.22 `fall` into its mouth |
| 6.90 | — | — | `draw` counter-scale with a cash bag; 9.34 `pop` "वज़न" tag |

## s062
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: the weight, in words and figures, in three places: SO account remarks, the label, the back of the DTR in red ink.
Transition: fade 0.5. Framing: wide.
Layout: title y 200 "वज़न: शब्दों + अंकों में, 3 जगह". Three white cards 500 wide at x 170 / 710 / 1250, y 330–900. 1: `invoice-sheet` "SO account" with its remarks column. 2: `leather-cash-bag` label close-up (white label "वज़न"). 3: `invoice-sheet` "DTR" shown from the back with a red-ink line. Hindi captions under each, 44 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 1.58 | — | — | `pulse` "3" |
| 2.46 | — | — | card 1 `slide` up; 3.66 `highlight` remarks |
| 4.68 | — | — | card 2 `slide` up |
| 5.74 | — | — | card 3 `slide` up; 8.16 `draw` red ink line, caption "लाल स्याही" |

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

## s066
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: the question: money shown as sent, but no cash bag?
Transition: fade 0.4. Framing: medium, still.
Layout: open account bag (760, 800) scale 1.5, empty mouth; a dashed outline where a cash bag should be (1200, 760) with a slate "?" disc. Hindi question y 260, 64 px: "पैसा भेजा बताया, पर cash bag नहीं मिला?"

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | medium | — | bag shown; `words` question line |
| 2.20 | — | — | `draw` dashed outline |
| 3.24 | — | — | `pop` slate "?" disc |

## s067
Continues: s066
Section label: PART 3 · CLOSING AND OPENING
Idea: the Head Postmaster is called at once to investigate; the cash bag's condition, seal, cord and label are checked.
Transition: cut. Framing: medium → wide.
Layout: the question leaves; red pill "Head Postmaster · तुरंत जाँच" y 220 centre. `leather-cash-bag` takes the dashed spot (1200, 760) scale 1.2; checks beside it at x 1480: "हालत", "seal", "डोरी", "label" stacked y 520–860.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | medium | — | `out` question |
| 0.12 | wide | — | `pop` pill; 2.62 `underline` "तुरंत" |
| 4.76 | — | — | `pop` cash bag; dashed outline `out` |
| 5.62 | — | — | checks `fade` at 5.62, 6.40, 7.14, 8.16 |

## s068
Continues: s067
Section label: PART 3 · CLOSING AND OPENING
Idea: the Treasurer looks; for a leather bag the lock too; weighs it and matches the memo of remittance kept by the Sub-Account Assistant.
Transition: cut. Framing: wide.
Layout: the checks get a 5th row "ताला (leather bag)"; `counter-scale` drawn under the cash bag; memo sheet (`invoice-sheet` 0.45, header "Memo") at (420, 860) with "=" between.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | holds |
| 1.74 | — | — | `fade` "ताला" row; `pulse` the padlock |
| 4.52 | — | — | `draw` counter-scale beneath the bag |
| 7.58 | — | — | `pop` memo; `draw` "=" |

## s069
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: the four outcomes (screen notes, Part 3 (e)); row 1: weight differs → unopened to the Head Postmaster, counted before witnesses; row 2 begins.
Transition: fade 0.5. Framing: wide; the table holds through s071.
Layout: title y 190 "HO पर cash bag: 4 हालात". Four rows x 160–1760, y 290/450/610/770 (150 tall): left cell condition (sand), arrow, right cell outcome. 1 "वज़न अलग" → "बिना खोले Head Postmaster (गवाहों के सामने गिनती)" · 2 "वज़न सही" → "Treasurer खोलकर गिनता है" · 3 "रकम सही" → "initial" · 4 "रकम अलग" → "Head Postmaster; entry reject, नया remittance workflow".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + empty row frames drawn |
| 2.36 | — | — | row 1 left `reveal` |
| 5.04 | — | — | row 1 right `reveal`; 7.64 `highlight` "गवाहों" |
| 9.66 | — | — | row 2 left `reveal` |

## s070
Continues: s069
Section label: PART 3 · CLOSING AND OPENING
Idea: row 2's outcome; rows 3 and 4.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 right `reveal` "Sub-Account Assistant के सामने खोलकर गिनता" |
| 3.40 | — | — | row 3 left; 4.76 right; 6.72 green tick |
| 8.20 | — | — | row 4 left `reveal` |
| 9.36 | — | — | row 4 right, first part "Head Postmaster · तुरंत" |

## s071
Continues: s070
Section label: PART 3 · CLOSING AND OPENING
Idea: row 4 completes: the cash entry is rejected, a new remittance workflow; then the exam confusion.
Transition: cut. Framing: medium on row 4, back to wide by 5.78.
Layout: same table; row 4 adds "entry reject → नया remittance workflow". At 5.78 a yellow tag at top right (x 1500, y 190): "Exam में confusion".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | {on:'#row4', zoom:1.12} | — | `type` "entry reject"; 1.22 small slate cross |
| 2.76 | — | — | `fade` "नया remittance workflow" |
| 5.78 | wide | — | `pop` tag |
| 8.32 | — | — | `pulse` rows 1–2 frame |

## s072
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: opening the outer account bag and the inner cash bag are two separate checks; one never replaces the other. Then: bags that arrive after the day's work.
Transition: fade 0.5. Framing: wide.
Layout: two cards x 200–880 and 1040–1720, y 240–820: left account bag + "बाहर का account bag खोलना"; right cash bag + "अंदर का cash bag खोलना"; big "≠" at (960, 530); pill "2 अलग जाँचें" above it. Sand banner y 880–980: "एक जाँच, दूसरी की जगह नहीं लेती". At 7.92 a small clock icon + chip "दिन के बाद आए bags" at top right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown |
| 0.49 | — | — | right card `slide` |
| 2.50 | — | — | `draw` "≠"; 3.02 `pop` pill |
| 4.38 | — | — | banner `slide` up |
| 7.92 | — | — | `pop` chip |

## s073
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: late bags, Treasury open: overnight with the Treasurer under receipt (each bag and its office listed), total count in the HO's DTR (screen notes Part 3 (f)).
Transition: fade 0.5. Framing: wide.
Layout: split screen: left heading "Treasury खुली" with `treasury-bank-icon` (scale 0.8, (480, 560)); right heading "Treasury बंद" greyed (filled in s074). Under the left: `premium-receipt-slip` "Receipt" (300, 900) with lines "bag · office"; `invoice-sheet` "DTR" (640, 900) with "कुल संख्या".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both headings, Treasury icon left |
| 2.00 | — | — | `pop` moon icon "रात भर"; 3.81 pill "Treasurer के पास" |
| 5.01 | — | — | receipt `slide` up; 6.51 `type` "हर bag + office" |
| 8.34 | — | — | DTR `slide` up; 9.10 `highlight` "कुल संख्या" |

## s074
Continues: s073
Section label: PART 3 · CLOSING AND OPENING
Idea: the Postmaster counts and checks them; Treasury closed: bags locked in joint custody — the Postmaster + one, or 2 officials of the Memorandum of Distribution of Work.
Transition: cut. Framing: wide.
Layout: under the DTR a tick + "Postmaster गिनकर जाँचता". Right half fills: padlock over a heap of account bags (1440, 600); pill "joint custody" y 780; two option chips (two lines each, 44 px) y 900: "Postmaster + 1 official" | "Memo of Distribution of Work: 2 officials".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `pop` tick line |
| 2.62 | — | — | right heading `color` ink; 4.21 `draw` bags + padlock |
| 5.71 | — | — | `pop` "joint custody" |
| 7.19 | — | — | chip 1 `slide`; 9.87 "या"; 10.14 chip 2 `slide` |

## s075
Continues: no
Section label: PART 3 · CLOSING AND OPENING
Idea: the last rule: money from the SO is accounted on the date it actually arrived.
Transition: fade 0.5. Framing: wide, still.
Layout: centre a calendar page card (white, x 660–1260, y 260–780) with a big blank date box; round red postmark at (1480, 380) "Rule 50 · Vol VI Part III"; Hindi line y 900: "असल मिलने की तारीख़".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | calendar card shown |
| 1.88 | — | — | `stamp` postmark |
| 2.56 | — | — | `slide` cash bag icon onto the calendar from left |
| 4.82 | — | — | `highlight` date box |
| 7.38 | — | — | `fade` Hindi line; 8.24 `underline` "असल" |

## s076
Continues: s075
Section label: PART 3 · CLOSING AND OPENING
Idea: in the HO's DTR and the Treasurer's cash book — whether or not the SO's report has arrived.
Transition: cut. Framing: wide.
Photo: ledger-cash-book-open-cutout — paper cut-out, tilted 1.5°, about 420 wide at (1560, 760), caption "Treasurer's cash book" + credit (drawn stand-in: `form-register`).
Layout: the calendar moves left (x 360); `invoice-sheet` "HO DTR" at (1100, 760); the cash book at (1560, 760); each gets the same date chip. Bottom y 960: "SO की report आई हो या नहीं".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | calendar `move` by [-560, 0]; DTR `slide` up |
| 3.20 | — | — | `pop` cash book cut-out |
| 4.20 | — | — | date chips `pop` stagger 0.2 |
| 5.56 | — | — | bottom line `type` |

## s077
Continues: no
Section label: PART 4 · LABELS AND BARCODES
Idea: the account bag's label tells where it goes and which bag it is; its barcode makes it easy to identify on the way. Transition: wipe from right (0.6). Framing: wide, slow push 1.0→1.05 on the label.
Layout: `insured-letter-bag` (account bag, tag "Account bag" Caveat) base (480, 960) scale 1.5; `barcode-label` x 900–1740, y 240–720 (scale 1.4), tied to the bag by an ink cord line; two Hindi chips under it at y 800 and 900.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag + blank label already on; cord line drawn |
| 0.66 | | — | `pulse` label |
| 2.18 | | — | chip 1 `slide` up: "कहाँ जा रहा है" (48 px) |
| 4.10 | | — | chip 2 `slide` up: "कौन सा bag है" |
| 5.96 | push {on:'#label', zoom:1.05} | — | `highlight` the red barcode strip (highlightSoft) |
| 7.64 | | — | grey caption under the strip: "रास्ते में पहचान आसान" `fade` |

## s078
Continues: s077
Section label: PART 4 · LABELS AND BARCODES
Idea: a label or barcode never replaces the contents, the seal or the handing-over on receipt. Transition: cut; the camera returns to 1.0.
Layout: bag and label stay; the two chips leave at 0.2; a row of three sand chips at y 820 (x 260 / 760 / 1260, 440 wide): "अंदर का ज़रूरी सामान" · "seal" · "receipt पर सौंपना"; a slate "≠" disc between the label and the row.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide (ease back) | — | chips from s077 `out` |
| 0.46 | | — | label `pulse`; 1.58 slate "≠" `pop` |
| 2.28 | | — | chip "अंदर का ज़रूरी सामान" `pop` |
| 4.98 | | — | chip "seal" `pop` |
| 6.48 | | — | chip "receipt पर सौंपना" `pop`; hold to cut |

## s079
Continues: no
Section label: PART 4 · LABELS AND BARCODES
Idea: one barcode series, L bag, in red, for account bags and BO bags (and unregistered first-class bags). Transition: fade. Framing: wide.
Layout: term card top: "L bag barcode series" Inter bold 88 px at y 260, Hindi "L bag बारकोड शृंखला" 48 px red under it; a long red barcode strip x 360–1560, y 400–520; three chips at y 700: "Account bags" (लेखा थैले), "BO bags" (शाखा डाकघर थैले), and a third slot. Caption bottom grey: "Rule 59(2): red L bag barcode series".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chip "Account bags" already on |
| 1.34 | | — | chip "BO bags" `pop` |
| 2.82 | | — | term `words` |
| 3.32 | | — | Hindi line `fade` |
| 6.40 | | — | barcode strip `reveal` left→right in red |
| 7.52 | | — | third chip "Unregistered first-class bags" `slide` up; 8.4 caption `fade` |

## s080
Continues: s079
Section label: PART 4 · LABELS AND BARCODES
Idea: the label gets the SO/BO name-stamp impression and a handwritten "Account bag" or "BO bag". Transition: cut, then sub-shot to the label mock-up.
Layout: shot A (0–2.66) = s079 layout. Shot `#mock` (2.66→): `barcode-label` x 360–1560, y 200–880 (scale 2): red L barcode strip top; name-stamp ring lower left; handwriting line lower right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot A holds; third chip `pulse` |
| 2.66 | | — | shots `#mock`; label shown with red strip |
| 3.68 | | — | grey labels "SO" / "BO" near the ring |
| 5.92 | | — | name-stamp impression `stamp` in the ring (round, blank office-name lines, "SO" in the centre) |
| 8.92 | | — | grey cue "हाथ से" `fade` by the line |
| 10.60 | | — | "Account bag" `write` in Caveat 72 px |
| 12.04 | | — | grey "या BO bag" `fade` under it |

## s081
Continues: s080
Section label: PART 4 · LABELS AND BARCODES
Idea: the bag is closed with the sub-account seal (where given), then handed on receipt to the Mail or Sorting Assistant for dispatch. Transition: cut; sub-shot at 1.30.
Layout: shot `#seal` (1.30→): account bag base (520, 940) scale 1.5 with the finished label on its tag; red `wax-seal` at the neck; right column x 1000–1760: chip "Sub-account seal / उप लेखा मुहर", grey note "जहाँ ये seal दी गई हो", then a `premium-receipt-slip` "Receipt" icon with two pills "Mail Assistant" / "Sorting Assistant".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | close on label | — | label holds |
| 1.30 | | — | shots `#seal`; bag with labelled tag shown |
| 2.52 | | — | neck `pulse` |
| 4.16 | | — | `wax-seal` (red) `stamp` on the neck; chip `slide` |
| 5.52 | | — | grey note `fade` |
| 7.84 | | — | receipt slip `pop` |
| 8.62 | | — | pill "Mail Assistant" `pop` |
| 10.16 | | — | pill "Sorting Assistant" `pop` (grey "या" between) |

## s082
Continues: s081
Section label: PART 4 · LABELS AND BARCODES
Idea: for dispatch; the Manual gives an example. Transition: cut.
Layout: s081 layout; a red arrow from the pills to the right edge labelled "dispatch"; then a sand note card x 560–1360, y 160–280 "Manual का उदाहरण:" 52 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | arrow `draw`; label "dispatch" `fade` |
| 2.12 | | — | note card `slide` down; hold |

## s083
Continues: no
Section label: PART 4 · LABELS AND BARCODES
Idea: LBT is the Tamil Nadu Circle's series for account and BO bags; only an example, it sets no other Circle's series. Transition: fade. Framing: wide.
Layout: big red barcode tile x 360–1100, y 260–620 with "LBT" white Inter 180 px; right card x 1180–1720: "Tamil Nadu Circle" + chips "Account bags", "BO bags"; grey note y 760: "LBT = Tamil Nadu का उदाहरण"; sand strip y 880: "इससे दूसरे Circle की series तय नहीं होती".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | LBT tile `stamp` |
| 1.52 | | — | "Tamil Nadu Circle" `words` |
| 3.30 | | — | "Account bags" chip `pop` |
| 4.78 | | — | "BO bags" chip `pop` |
| 7.24 | | — | grey note `fade`; 7.60 `underline` "उदाहरण" |
| 9.48 | | — | sand strip `slide` up |

## s084
Continues: s083
Section label: PART 4 · LABELS AND BARCODES
Idea: "like Gujarat's" — not set by LBT; then the SO-to-HO account bag carries a white label with the HO's name. Transition: cut, then sub-shot.
Layout: shot A = s083 + a chip "Gujarat" with a grey "?" at the strip's right. Shot `#up` (1.67→): direction diagram; account bag scale 0.8 on the up arrow at y 580; a white rectangular label 260x120 on its tag, later reading "HO का नाम" (Inter 44 bold).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 0.32 "Gujarat" chip `pop` |
| 1.67 | | — | shots `#up`; HO/SO icons shown |
| 2.47 | | — | up arrow `draw` (SO→HO) |
| 4.53 | | — | account bag `slide` up onto the arrow |
| 6.45 | push {on:'#bag', zoom:1.3} | — | white label `pop` on the tag |
| 9.21 | | — | "HO का नाम" `type` on it |

## s085
Continues: no
Section label: PART 4 · LABELS AND BARCODES
Idea: two separate things on this bag: white label = which HO; red L-series barcode = identifying the bag. Transition: cut (same bag, closer).
Layout: account bag base (960, 980) scale 1.4; grey heading "दो अलग चीज़ें" top; left card x 120–700, y 260–720: the white label "HO का नाम" big + "bag किस HO को जाएगा"; right card x 1220–1800: red L barcode strip + "bag की पहचान में मदद"; ink leader lines from each card to the bag tag.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag (white label + red barcode label) on |
| 1.20 | | — | heading `fade` |
| 3.30 | | — | left card `slide` from left; leader `draw` |
| 4.42 | | — | its line `words` |
| 7.64 | | — | right card `slide` from right; leader `draw` |
| 9.86 | | — | its line `words`; hold |

## s086
Continues: s085
Section label: PART 4 · LABELS AND BARCODES
Idea: seeing the barcode's colour doesn't let you skip the HO's name or the bag's description; then account bag vs BO bag. Transition: cut, then sub-shot.
Layout: shot A s085 + strip y 880: "रंग देखकर भी: HO का नाम ✓ · bag का विवरण ✓" with green ticks. Shot `#vs` (6.77→): two headers "Account bag" (left, red band) | "BO bag" (right, yellow band), x 160–900 / 1020–1760, y 260–420 — the headers of s087's compare cards.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card `pulse` |
| 1.66 | | — | "HO का नाम ✓" `pop` |
| 3.94 | | — | "bag का विवरण ✓" `pop` |
| 6.77 | | — | shots `#vs`; headers empty |
| 7.45 | | — | "Account bag" `words` |
| 9.09 | | — | "BO bag" `words` |

## s087
Continues: s086
Section label: PART 4 · LABELS AND BARCODES
Component: compare-cards — no question line; two cards keep s086's headers (Account bag / लेखा थैला red; BO bag / शाखा डाकघर थैला yellow); fact 1 "जोड़ता है" per card; fact 2 added in s088; keep the VS disc; no takeaway.
Idea: the account bag links an SO to its HO (accounts and related material); the BO bag links a Branch Office to its account office. Transition: cut.
Layout: cards x 140–900 and 1020–1780, y 240–960; fact rows at y 520 and y 760.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card bodies under the headers |
| 1.06 | | — | left fact "SO ↔ HO" (small icons) `pop` |
| 4.48 | | — | Hindi line "हिसाब और उससे जुड़ा सामान" `fade` |
| 7.82 | | — | right fact "BO ↔ account office" `pop` |
| 9.04 | | — | Hindi line "Branch Office अपने account office से" `fade` |

## s088
Continues: s087
Section label: PART 4 · LABELS AND BARCODES
Idea: the BO bag must hold a BO slip (Rule 56); the HO-to-SO account bag holds the SO slip. Transition: cut.
Layout: fact 2 rows at y 760: right card a small slip icon "BO slip" (green tick) with grey "Rule 56"; left card `registered-list-sheet` mini "SO slip" (green tick) with grey "HO → SO".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card `pulse` |
| 2.48 | | — | "BO slip" `pop`; 3.10 tick `draw` |
| 3.40 | | — | "Rule 56" `fade` |
| 4.70 | | — | left card `pulse` |
| 8.22 | | — | "SO slip" `pop`; 8.80 tick `draw` |

## s089
Continues: s088
Section label: PART 4 · LABELS AND BARCODES
Idea: the same barcode series doesn't make the contents or the slip the same; an option pairs BO bag with SO slip. Transition: cut.
Layout: band y 880–960 across both cards: "barcode series एक (लाल L)" then "≠ सामान या slip एक नहीं". Then an option strip (white card, x 460–1460, y 140–230): grey "Option:" + "BO bag + SO slip".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | band `reveal` from left with a red strip |
| 2.26 | | — | "≠ सामान या slip एक नहीं" `words` |
| 6.02 | | — | option strip `slide` down |
| 7.00 | | — | "BO bag" `fade`; 8.98 "+ SO slip" `fade` |

## s090
Continues: s089
Section label: PART 4 · LABELS AND BARCODES
Idea: "then wrong." Transition: cut. Short (1.47 s).
Layout: unchanged; slate strike through the option strip and a slate cross at its right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | option holds |
| 0.48 | | — | `strike` option (slate #4b4f58); slate cross `pop`; hold to cut |

## s091
Continues: no
Section label: RECAP
Component: recap-card — title "Part 3 और 4", seal "6"; rows built over s091–s095 (3 rows on screen at a time; rows 1–3 leave at s094 for rows 4–6). Each row: English term + Hindi beneath + yellow fact pill; green tick on its word.
Idea: recap of closing/opening and labels. Transition: fade. Framing: wide.
Layout: envelope x 260–1660, y 160–980; row 1 y 420: small account bag icon + "Account bag / लेखा थैला" pill "Sub-Account Assistant: बंद + seal".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap "RECAP · दोहराव", "Part 3 और 4" |
| 4.92 | | — | row 1 term `fade` |
| 5.82 | | — | sub-line "cash bag न हो" `fade` |
| 7.86 | | — | row 1 pill `pop` |

## s092
Continues: s091
Section label: RECAP
Idea: row 1 ticks; row 2: inner cash bag black wax, combined duty outer red wax. Transition: cut.
Layout: row 2 y 600: two small `wax-seal`s, black and red, with "Cash bag: काला wax" and "Combined duty: बाहर लाल wax".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 held |
| 2.06 | | — | row 1 green tick `draw` |
| 3.92 | | — | row 2 "Cash bag / नकदी थैला" `fade` |
| 4.94 | | — | black `wax-seal` `pop` + "काला wax" |
| 6.08 | | — | "combined duty" grey `fade` |
| 9.56 | | — | red `wax-seal` `pop` + "लाल wax"; 10.1 tick `draw` |

## s093
Continues: s092
Section label: RECAP
Idea: row 3: the Treasurer opens the bag before the Sub-Account Assistant; weight mismatch → cash bag unopened to the Head Postmaster. Transition: cut.
Layout: row 3 y 780: "Account bag खुलना (HO)" — "Treasurer" pill → "Sub-Account Assistant के सामने"; second line "वज़न अलग → बिना खोले Head Postmaster".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held |
| 1.14 | | — | row 3 term `fade` |
| 2.50 | | — | "Treasurer" pill `pop` |
| 4.28 | | — | "Sub-Account Assistant के सामने" `fade` |
| 6.30 | | — | "वज़न अलग →" `fade` |
| 8.70 | | — | "बिना खोले Head Postmaster" pill `pop`; 10.8 tick `draw` |

## s094
Continues: s093
Section label: RECAP
Idea: rows 1–3 leave; row 4: at the SO, the sealed cash bag in the SPM's personal custody until dispatch; row 5 begins: red L-series for account and BO bags. Transition: cut.
Layout: rows 1–3 `out` at 0.0 (stagger 0.1); row 4 at y 420; row 5 at y 600.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | old rows `out` |
| 0.30 | | — | row 4 "SO" + small `leather-cash-bag` `fade` |
| 1.86 | | — | "sealed cash bag" `fade` |
| 3.98 | | — | pill "dispatch तक SPM की personal custody" `pop` |
| 6.32 | | — | row 4 tick `draw` |
| 7.02 | | — | row 5 "Account bags + BO bags" `fade` |
| 9.88 | | — | red L strip `reveal` |

## s095
Continues: s094
Section label: RECAP
Idea: red L-series barcode; white label with the HO's name on the SO-to-HO bag. Transition: cut.
Layout: row 5 completes with pill "लाल L-series barcode"; row 6 y 780: white label icon "HO का नाम" + "SO → HO bag".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 5 pill `pop` |
| 0.46 | | — | row 5 tick `draw` |
| 1.62 | | — | row 6 "SO → HO bag" `fade` |
| 3.92 | | — | white label "HO का नाम" `pop` |
| 5.48 | | — | `highlight` "सफ़ेद label"; 6.2 tick `draw`; hold |

## s096
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the SPM's monthly report brings the SO's account figures and set statistics together; it is built from daily records, so daily accounts must be right. Transition: wipe from right. Framing: wide.
Layout: term card top x 560–1360: "Monthly report" 92 px + "मासिक रिपोर्ट" red 48 px; centre `invoice-sheet` "Monthly report" (scale 1.3) base (960, 860); feeder chips left (x 160–620, y 500) "SO के हिसाब के आँकड़े" and right (x 1300–1760) "तय statistics", arrows into the sheet; bottom strip "रोज़ के records → report".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card + sheet on |
| 1.82 | | — | left chip `slide` + arrow `draw` |
| 4.24 | | — | right chip `slide` + arrow `draw` |
| 7.58 | | — | strip `reveal` |
| 10.34 | | — | `underline` "रोज़"; 11.6 grey line "रोज़ का हिसाब सही = report सही" `fade` |

## s097
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: accounts correct and on time are the SPM's personal responsibility; also in system offices. Transition: fade. Framing: wide.
Layout: red perforated stamp card (`form-number-stamp`, scale 1.6) left x 140–900, y 300–780: "SPM" white 120 px + "personal ज़िम्मेदारी" pale yellow 52 px; right list x 1000–1760 under heading "Office के accounts": "सही" ✓ y 380, "समय पर बनें" ✓ y 520, "System वाले office में भी:" y 700 + chip.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right heading on |
| 2.26 | | — | "सही" row + tick |
| 3.62 | | — | "समय पर" row + tick |
| 5.18 | | — | stamp card `stamp` |
| 7.80 | | — | "System वाले office में भी:" `fade` |
| 9.68 | | — | chip "system account बनाना" `pop` |

## s098
Continues: s097
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: …and its truthfulness; every evening before closing the SPM makes five checks. Transition: cut, then sub-shot.
Layout: shot A s097 + chip "उसकी सच्चाई". Shot `#eve` (4.20→): heading "हर शाम, office बंद करने से पहले" y 220 with a small ink clock icon; big red numeral card "5 जाँचें" centre (x 760–1160, y 400–700).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s097 layout holds |
| 0.66 | | — | "उसकी सच्चाई" chip `pop`; 1.44 tick |
| 4.20 | | — | shots `#eve`; heading `words`, clock `draw` |
| 7.84 | | — | "5 जाँचें" card `stamp` |

## s099
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the five evening checks on screen (first three here). Transition: cut. Framing: wide.
Layout: point list x 200–1720, title "SPM की 5 शाम की जाँचें" y 190; rows y 300 / 430 / 560 / 690 / 820 with red number discs; 48 px: 1 "cash गिनना" · 2 "stamps (postage + non-postal) की value" · 3 "रकमें दर्ज balance को पूरा cover करें" · 4–5 numbers only until s100.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + 5 number discs on |
| 0.88 | | — | row 1 `words` |
| 2.10 | | — | row 2 `words` |
| 5.98 | | — | row 3 `words` |
| 9.10 | | — | `highlight` "cover" in row 3 |

## s100
Continues: s099
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: checks 4 and 5; then each SO makes its monthly report in a form. Transition: cut, then sub-shot.
Layout: row 4 "deposit वाली रकम सच में cash में", row 5 "Indian Postal Orders का stock सही". Shot `#pa` (7.16→): `invoice-sheet` "Monthly report" (scale 1.4) base (560, 900), arrow to an empty `form-number-stamp` x 1080–1560, y 340–640.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 `words` |
| 4.00 | | — | row 5 `words`; all five hold to 7.16 |
| 7.16 | | — | shots `#pa`; sheet on |
| 8.18 | | — | grey "हर SO" `fade` |
| 11.06 | | — | blank stamp card `pop`; arrow `draw` |

## s101
Continues: s100
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: Form Pa-17 is made and sent to the HO; in the paper method it is filled daily from the SO account. Transition: cut.
Layout: the stamp card gets "Pa-17" white 140 px + "Monthly report" 44 px; small HO `post-office-icon` (1700, 640 base, scale 0.5) with an arrow; bottom strip y 820–940: "Paper तरीका: रोज़, SO account से" with a row of 6 small day ticks.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Pa-17" `stamp` on the card |
| 2.22 | | — | HO icon `pop`; arrow `draw` |
| 4.22 | | — | strip `reveal` |
| 6.18 | | — | day ticks `pop` stagger 0.12 |

## s102
Continues: s101
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: not rebuilt from memory at month end; statistics on the back — the full list on screen. Transition: cut, then sub-shot.
Layout: under the strip a grey line "महीने के अंत में याद से दोबारा" → slate strike. Shot `#back` (4.57→): Pa-17 reverse big x 300–1620, y 170–980 (white card, red header "Pa-17 · पीछे की ओर · statistics"), five numbered rows filled in s103–s104.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | grey line `fade` |
| 3.02 | | — | `strike` it (slate) |
| 4.57 | | — | shots `#back`; card + header on |
| 5.97 | | — | `underline` "statistics" in the header |
| 7.81 | | — | number discs 1–5 `pop` stagger |

## s103
Continues: s102
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: Pa-17 reverse statistics, rows 1–3. Transition: cut.
Layout: rows inside the card y 300 / 430 / 560 / 690 / 820, Hindi 46 px with English terms.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 "SB और NSC के लेन-देन" `words` |
| 3.66 | | — | row 2 "eMOs: जारी और चुकाए" `words` |
| 7.82 | | — | row 3 "insured letters और parcels (post हुए)" `words` |

## s104
Continues: s103
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: rows 4–5; then one special count begins. Transition: cut, then sub-shot.
Layout: row 4 "VP articles (post हुए)"; row 5 "ordinary registered letters और parcels". Shot `#count` (7.08→): sand card x 260–1660, y 240–840, kicker "एक खास गिनती" red; line 1 "पहला working day" big with a calendar icon showing "1".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 `words` |
| 2.72 | | — | row 5 `words`; five rows hold to 7.08 |
| 7.08 | | — | shots `#count`; card on; 7.98 kicker `fade` |
| 9.28 | | — | "पहला working day" `words`; calendar `draw` |

## s105
Continues: s104
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: count of registered + VP letter mail posted; split into Postal Service articles | other articles. Transition: cut.
Layout: line 2 y 460: "registered + VP letter mail"; split panel y 580–820: left column "Postal Service के articles", right "बाकी articles", ink divider.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 2 `words` |
| 4.58 | | — | "दो हिस्से" grey `fade`; divider `grow` y |
| 6.50 | | — | left column `fade` |
| 8.68 | | — | right column `fade` |

## s106
Continues: s105
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: each part also counts packets; then the dates: statistics written on the month's last date. Transition: cut, then sub-shot.
Layout: chip "+ packets की संख्या" under each column. Shot `#dates` (2.86→): date strip x 160–1760 at y 560: three stops on a track — 1 "आख़िरी तारीख़: statistics" · 2 "अगले दिन dispatch" · 3 "1 तारीख़: HO" (calendar icons above, Hindi below, 46 px).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | split panel holds |
| 0.90 | | — | both chips `pop` |
| 2.86 | | — | shots `#dates`; track and three empty calendar icons |
| 5.14 | | — | stop 1 calendar `pop`, text `words`; 6.76 `highlight` "आख़िरी" |

## s107
Continues: s106
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the report goes next day, entered on the back of the DTR, to reach the HO on the 1st. Transition: cut.
Layout: stop 2 gets a mini `invoice-sheet` "DTR" with a small "पीछे entry" note; stop 3 gets a small HO icon.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stop 1 holds |
| 0.72 | | — | track fills red to stop 2 (`grow` x); stop 2 text `words` |
| 3.04 | | — | DTR mini `pop`; 4.8 "पीछे entry" `fade` |
| 8.00 | | — | track fills to stop 3; 9.30 "1 तारीख़" `stamp` |
| 10.60 | | — | HO icon `pop`; hold |

## s108
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: every SO keeps a statistical register; entries daily from the previous day's reports. Transition: fade. Framing: wide.
Layout: `register-book` left at (520, 960 base) scale 1.1, spine label "Statistical register"; term card right x 960–1760, y 260: "Statistical register" 80 px + "सांख्यिकीय रजिस्टर"; points y 560 "आँकड़े + दूसरे ज़रूरी returns", y 700 "entries रोज़: पिछले दिन की reports से".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | point "आँकड़े + returns" on |
| 4.78 | | — | register `pop`; term `words`; 5.3 Hindi `fade` |
| 6.96 | | — | point 2 `words` |

## s109
Continues: s108
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: per the register's opening instructions; before sending, the authorised cash and stamp balances are written. Transition: cut.
Layout: point 3 y 820 "register के शुरू के निर्देशों से" (grey). At 3.58 points 1–3 leave and a heading "Report भेजने से पहले" with two chips takes their place: "authorised cash balance" / "authorised stamp balance" (English terms, Hindi "अधिकृत नकद / स्टाम्प शेष" under).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | register + term hold |
| 0.62 | | — | point 3 `fade` |
| 3.58 | | — | points 1–3 `out`; heading `fade` |
| 6.10 | | — | chip "authorised cash balance" `pop` |
| 7.84 | | — | chip "authorised stamp balance" `pop` |

## s110
Continues: s109
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: taken from the memorandum of authorised balances and written on the back of the SO account's monthly copy at a set place; then: what happens at the HO. Transition: cut, then sub-shot.
Layout: flow below the chips: small `authority-letter` "Memorandum" (x 980) → arrow → `invoice-sheet` "SO account · monthly copy" with a folded "पीछे" corner. Shot `#ho` (7.93→): HO `post-office-icon` centre (960, 700 base) scale 0.9, kicker "HO पर" above.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chips hold |
| 0.34 | | — | memorandum `pop`; label "memorandum of authorised balances" 44 px |
| 3.60 | | — | arrow `draw`; sheet `pop` |
| 5.66 | | — | "पीछे, तय जगह" `fade` |
| 7.93 | | — | shots `#ho`; HO icon `draw`; "HO पर क्या होता है" `words` |

## s111
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Component: step-list — title "HO पर: 4 कदम"; four white step cards (Hindi, 46 px, English terms inline); the last step on cream with a green tick; drop the red chip; highlight "1 तारीख़".
Idea: steps 1–2: the Sub-Account Assistant watches for each report on the 1st; checks the entries cover all the month's SO daily reports. Transition: fade. Framing: wide.
Layout: cards x 200–1720 at y 260 / 440 / 620 / 800, 160 tall.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + 4 numbered empty cards |
| 2.20 | | — | step 1 "Sub-Account Assistant: 1 तारीख़ को report पर नज़र" `words`; 3.08 `highlight` "1 तारीख़" |
| 8.22 | | — | step 2 "entries पूरे महीने की SO daily reports cover करें" `words` |

## s112
Continues: s111
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: first to last date; entries and statistics complete; the same day it is signed and stamped. Transition: cut.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–2 hold |
| 0.44 | | — | step 2 grey line "पहली → आख़िरी तारीख़ · entries + statistics पूरे" `fade` |
| 6.14 | | — | step 3 "उसी दिन sign + stamp → Head Postmaster" `words` |

## s113
Continues: s112
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the Head Postmaster ensures timely arrival; signs, stamps and sends it without delay to the Superintendent. Transition: cut.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `underline` "Head Postmaster" in step 3 |
| 2.18 | | — | step 4 "Head Postmaster: समय पर पक्का" `words` |
| 5.92 | | — | step 4 adds "sign + stamp → बिना देर Superintendent" |
| 9.34 | | — | green tick `draw` on step 4; hold |

## s114
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: in system offices the separate SO account is no longer made or checked — but the SPM's responsibility for accounts and physical balances stays. Transition: fade. Framing: wide.
Layout: top card x 200–1720, y 200–440: "System वाले offices:" + "अलग SO account बनाना और जाँचना" (slate strike + "बंद" tag); bottom: red stamp card (`form-number-stamp` scale 1.5) y 560–900: "SPM की ज़िम्मेदारी" white + pale yellow "accounts + physical balances" + green "बनी रहती है".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top card heading |
| 1.72 | | — | line `words` |
| 4.74 | | — | `strike` line (slate) + "बंद" slate tag |
| 6.64 | | — | stamp card `pop` |
| 10.60 | | — | "ख़त्म नहीं" green `stamp` |

## s115
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: in APT 2.0 the account office checks the SO Daily Account (SODA) in the Sub Accounts Module. Transition: fade. Framing: wide.
Layout: `computer-screen-panel` x 510–1410, y 200–800; title bar "APT 2.0"; screen rows: header "Sub Accounts Module", row "SODA = SO Daily Account" (Hindi "SO का दैनिक हिसाब" under), a check row "account office: जाँच". Pill "account office" outside the screen at x 300.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | monitor on; "APT 2.0" `type` |
| 1.80 | | — | pill "account office" `pop` |
| 3.08 | | — | "SO Daily Account" row `type` |
| 4.70 | | — | "SODA" `stamp` beside it |
| 6.12 | | — | `highlight` header "Sub Accounts Module" |
| 7.82 | | — | check row + green tick |

## s116
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: CBS accounting in brief: governed by the SOP of SB Order 09 of 2026, dated 24 July 2026. Transition: fade. Framing: wide.
Layout: heading "CBS का हिसाब" y 200; term "CBS" Inter 140 px left x 200–700, y 420, "कोर बैंकिंग" grey under; right: white document card x 820–1720, y 260–760 "SB Order 09/2026" heading, "SOP" line; grey round postmark "24 July 2026" at its lower right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + "CBS" on |
| 3.00 | | — | doc card `pop`; "SB Order 09 of 2026" `type` |
| 5.74 | | — | "SOP" `stamp` |
| 7.58 | | — | postmark "24 July 2026" `stamp` |

## s117
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: CBS transactions come into the accounts via the Finacle interface before APT Day End; all HO/SO transactions before CSMDAY completes in Finacle. Transition: fade. Framing: wide.
Layout: heading "CBS लेन-देन" y 200; day track x 160–1760, y 540: box "Finacle" → arrow "interface" → box "APT" with marker "Day End से पहले"; below y 820 a second track "HO + SO: सारे लेन-देन" ending at a red flag "CSMDAY".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 1.60 | | — | "Finacle" box `pop`; 2.28 arrow `draw` |
| 3.36 | | — | "APT" box `pop`; 4.52 "Day End से पहले" `fade` |
| 6.50 | | — | track 2 `grow` x |
| 11.10 | | — | "CSMDAY" flag `stamp`; 12.88 "से पहले" |

## s118
Continues: s117
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: after CSMDAY succeeds, no transactions; CBS receipts and payments must add correctly into the DTR. Transition: cut.
Layout: past the flag a slate lock icon + "कोई लेन-देन नहीं"; then the top track leaves for: chips "CBS receipts" + "CBS payments" → arrow → `invoice-sheet` "DTR" (x 1400, scale 0.9) + "सही जुड़ें".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tracks hold |
| 0.98 | | — | green tick on the flag |
| 2.46 | | — | slate lock `pop` + "कोई लेन-देन नहीं" |
| 3.60 | | — | track 1 `out`; chips `pop` stagger |
| 5.84 | | — | arrow `draw`; DTR `pop` |
| 8.22 | | — | "सही जुड़ें" `fade` |

## s119
Continues: s118
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the Postmaster or SPM checks this; missed receipts and payments go in two separate heads. Transition: cut, then sub-shot.
Layout: pill "Postmaster / SPM देखता है" above the DTR. Shot `#heads` (3.51→): two tall white cards x 200–900 and 1020–1720, y 260–900; centre grey kicker "दो अलग heads".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill `pop` |
| 3.51 | | — | shots `#heads`; cards on |
| 3.89 | | — | "छूटी receipts" `fade` in left |
| 4.79 | | — | "छूटे payments" `fade` in right |
| 5.61 | | — | kicker `fade` |

## s120
Continues: s119
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: CBS Receipt Mismatch and CBS Payment Mismatch — never netted; the example: ₹5,000 receipts missed. Transition: cut.
Layout: card headers: left "CBS Receipt Mismatch", right "CBS Payment Mismatch" (Inter bold 52); between, a slate "कभी net नहीं" tag; amount slots y 640; grey "Example" at top.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left header `words` |
| 2.40 | | — | right header `words` |
| 5.68 | | — | slate tag `pop` centre |
| 7.08 | | — | grey "Example" `fade` |
| 9.14 | | — | chip "₹5,000 receipts छूटीं" `slide` in at top-left (y 200) |

## s121
Continues: s120
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: ₹2,000 payments missed; ₹5,000 to Receipt Mismatch, ₹2,000 to Payment Mismatch; writing ₹3,000 net hides two errors. Transition: cut.
Layout: amounts land in the cards at y 640 (Inter 110, ink); bottom strip y 920: "सिर्फ ₹3,000 net" (slate), struck.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chip "₹2,000 payments छूटे" `slide` in at top-right |
| 2.40 | | — | "₹5,000" `pop` in the left card; chip 1 `out` |
| 5.74 | | — | "₹2,000" `pop` in the right card; chip 2 `out` |
| 9.08 | | — | strip `fade` |
| 10.22 | | — | `strike` slate + slate cross; 12.5 grey "दो गलतियाँ छिपीं" `fade` |

## s122
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the account office matches the lower offices' mismatch entries in the Sub Accounts Module against Finacle reports. Transition: fade. Framing: wide.
Layout: `computer-screen-panel` left x 160–1060: "Sub Accounts Module" with rows "Receipt Mismatch", "Payment Mismatch"; label "नीचे के offices की entries" above; right: `invoice-sheet` "Finacle reports" (1500, 860 base) scale 1.2; a double arrow "मिलान" between.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | monitor + label |
| 1.72 | | — | mismatch rows `type` |
| 3.06 | | — | pill "account office" `pop` above the monitor |
| 6.70 | | — | Finacle sheet `pop`; 7.4 double arrow `draw` |

## s123
Continues: s122
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: a missed transaction in neither mismatch head → the account office enters it in the Error Book and asks for reasons. Transition: cut.
Layout: a grey screen row "छूटा लेन-देन — किसी head में नहीं" with a slate "?"; then `register-book` small "Error Book" at (1500, 900 base) replaces the Finacle sheet; note "वजह माँगता है".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | monitor holds |
| 0.18 | | — | grey row `type` |
| 3.52 | | — | slate "?" `pop` |
| 4.84 | | — | Finacle sheet `out`; arrow `out` |
| 6.08 | | — | "Error Book" register `pop` |
| 7.86 | | — | note `fade` |

## s124
Continues: s123
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the account office does not make the previous day's correction in APT; the lower office brings the transaction into account at once. Transition: cut.
Layout: on the monitor, line "पिछले दिन का सुधार: account office, APT में" struck slate; under the monitor a pill "नीचे वाला office: तुरंत हिसाब में" (green tick).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | holds |
| 0.40 | | — | line `type` |
| 3.72 | | — | `strike` (slate) |
| 4.96 | | — | pill `slide` up |
| 7.98 | | — | green tick `draw` |

## s125
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Photo: ledger-cash-book-open — paper cut-out, white border, tilted −2°, left x 160–900, y 300–860, caption "HO cash book" + credit (drawn stand-in: `form-register`).
Idea: repeated errors → reported to the Divisional Head; the SBCO reconciles the HO cash book with Finacle totals daily, per account code. Transition: fade. Framing: wide.
Layout: top strip y 200: "बार-बार गलती → Divisional Head को report"; photo left; right: `invoice-sheet` "Finacle का जोड़" (scale 1.1) at (1500, 860); "=" between; pill "SBCO" above; grey "रोज़ · हर account code".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip `words` |
| 3.14 | | — | "SBCO" pill `pop` |
| 4.14 | | — | photo `slide` from left |
| 5.76 | | — | Finacle sheet `pop`; "=" `draw` |
| 7.08 | | — | grey line `fade` |

## s126
Continues: s125
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: the discrepancy register is kept permanently; a discrepancy counts as settled only after the correction is verified. Transition: cut.
Layout: strip leaves; `register-book` "Discrepancy register" scale 0.6 at (960, 1000 base) with a red postmark "हमेशा के लिए"; the right sheet stays; note bottom-left "सुधार की जाँच के बाद ही निपटी" with a green tick.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip `out` |
| 0.32 | | — | register `pop`; label `type` |
| 1.74 | | — | postmark `stamp` |
| 5.10 | | — | note `words`; 7.36 green tick |

## s127
Continues: no
Section label: PART 5 · SPM'S MONTHLY REPORT
Component: compare-cards — question line "दो monthly reports" (Hindi); left red card "Pa-17" (SPM की monthly report), right yellow card "CBS monthly reconciliation report"; facts: जाती है / तारीख़ / sign; takeaway built in s129.
Idea: options mix up two monthly reports; the CBS reconciliation report goes to the Postal Accounts Office. Transition: fade. Framing: wide.
Layout: cards x 140–900 / 1020–1780, y 260–860; fact rows y 480 / 620 / 760.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question + both empty cards |
| 1.58 | | — | grey "options में मिला दी जाती हैं" `fade` |
| 4.24 | | — | right header `words` |
| 7.04 | | — | right fact 1 "→ Postal Accounts Office (PAO)" `pop` |

## s128
Continues: s127
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: by the 4th of the next month or before; signed by the SBCO In-charge and the HO Postmaster. Transition: cut.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right fact 2 "4 तारीख़ तक" `pop`; 0.94 `highlight` "4" |
| 4.02 | | — | right fact 3 pill "SBCO In-charge" `pop` |
| 6.20 | | — | "+ HO Postmaster" `pop`; 7.72 grey "दोनों sign" |

## s129
Continues: s128
Section label: PART 5 · SPM'S MONTHLY REPORT
Idea: a copy to the Divisional Office; the SPM's Pa-17 goes to the HO on the 1st; different purpose, different date. Transition: cut.
Layout: right card grey line "copy: Divisional Office"; left card header "Pa-17" + "SPM की monthly report"; facts "→ HO" and "1 तारीख़"; takeaway band y 920: "काम अलग · तारीख़ अलग".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right grey copy line `fade` |
| 2.06 | | — | left header `words` |
| 5.12 | | — | left fact "→ HO" `pop` |
| 7.04 | | — | "1 तारीख़" `pop`; `highlight` |
| 8.44 | | — | takeaway `words`; 10.72 `highlight` "तारीख़ अलग"; hold |

## s130
Continues: no
Section label: RECAP
Idea: the recap of Part 5 opens: the envelope card, first row "Pa-17 · मासिक रिपोर्ट".
Transition: fade 0.5. Framing: wide, still.
Component: recap-card — title "Part 5 · SPM की monthly report", seal "4"; four rows built over s130–s133: (1) Monthly report / मासिक रिपोर्ट · pill "Form Pa-17 · रोज़ SO account से"; (2) Statistics / सांख्यिकी · pill "आख़िरी तारीख़ → HO, 1 तारीख़"; (3) CBS mismatch · pill "Receipt | Payment अलग"; (4) CBS reconciliation report · pill "4 तारीख़ तक".
Layout: envelope x 260–1660, y 160–980; rows at y 400, 540, 680, 820 (120 tall); `form-number-stamp` "Pa-17" small (scale 0.35) at the right of row 1.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card + flap "RECAP · दोहराव" already on screen |
| 5.62 | — | — | row 1 term `slide` up, Hindi 0.5 s later |
| 7.66 | — | — | Pa-17 stamp `pop` |
| 9.66 | — | — | row 1 pill `fade` |
| 11.30 | — | — | green tick `draw` on row 1 |

## s131
Continues: s130
Section label: RECAP
Idea: row 2: the dates, and who signs at the HO.
Transition: cut. Framing: wide.
Layout: same envelope; row 2 at y 540; a small grey line under the pill "HO: Sub-Account Assistant sign + stamp" (44 px) at y 600.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked; row 2 term "Statistics" rises in |
| 1.56 | — | — | pill "आख़िरी तारीख़" `fade` |
| 4.90 | — | — | pill extends "→ HO, 1 तारीख़" |
| 8.66 | — | — | grey sub-line `type` |
| 10.88 | — | — | green tick row 2 |

## s132
Continues: s131
Section label: RECAP
Idea: Head Postmaster → Superintendent; row 3, the two CBS mismatches kept apart.
Transition: cut. Framing: wide.
Layout: row 2's grey line swaps to "Head Postmaster → Superintendent"; row 3 at y 680: two small pills "CBS Receipt Mismatch" | "CBS Payment Mismatch" with a thin ink divider.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked; grey line `swap` |
| 3.44 | — | — | pill "CBS Receipt Mismatch" `slide` from left |
| 5.40 | — | — | pill "CBS Payment Mismatch" `slide` from right |
| 7.04 | — | — | label "हमेशा अलग" `type`; 7.94 tick row 3 |

## s133
Continues: s132
Section label: RECAP
Idea: row 4: CBS reconciliation report by the 4th.
Transition: cut. Framing: wide, slight push to 1.04 ending on the full card.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide → zoom 1.04 by 4.0 | — | row 4 term "CBS reconciliation report" rises in |
| 2.10 | — | — | pill "4 तारीख़ तक" `pop`; `highlight` "4" |
| 3.38 | — | — | green tick row 4; card holds |

## s134
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Series tag: RULES (changes here, from ACCOUNTS)
Idea: the book itself: the Suggestion and Complaint Book = MS-94, kept in every office.
Transition: wipe from right 0.6. Framing: wide.
Component: key-term — term "Suggestion and Complaint Book", Hindi "सुझाव एवं शिकायत पुस्तिका"; drop the exam pill and meaning card; the chain becomes three small `post-office-icon`s "HO", "SO", "BO".
Layout: `register-book` left at base (420, 900) scale 1.0, spine label "MS-94"; term card right x 760–1780, y 200–520; `form-number-stamp` "MS-94" (scale 0.6) at (1000, 620); three office icons at x 1100/1380/1660, base y 960, scale 0.45.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | register-book on screen; term `words` |
| 0.60 | — | — | Hindi line `fade` |
| 2.72 | — | — | MS-94 stamp `stamp`; spine label "MS-94" |
| 6.50 | — | — | HO icon `pop` |
| 7.22 | — | — | SO icon `pop` |
| 8.08 | — | — | BO icon `pop` |

## s135
Continues: s134
Section label: PART 6 · COMPLAINT RECORDS
Idea: Regulations 2024 also count the book as a way to complain; in force 16 Dec 2024.
Transition: cut. Framing: wide.
Layout: the same book left; the three office icons get green ticks, then the term card and icons leave; a round red postmark at (1300, 640) r 150 "Post Office Regulations 2024 · Reg. 82(1)(a)" with the band "16 December 2024 से लागू"; a line above it (y 300) "complaint का एक तरीका" 52 px with an arrow to the book.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three small green ticks `draw` over HO/SO/BO |
| 0.76 | — | — | term card and icons `out`; postmark ring `draw` |
| 1.46 | — | — | "Post Office Regulations 2024 · Reg. 82(1)(a)" `type` |
| 4.86 | — | — | line `words`; arrow to the book `draw` |
| 8.86 | — | — | date band `stamp` |

## s136
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: the exact rule: available in working hours, given without being asked.
Transition: fade 0.5. Framing: wide, hold the whole scene.
Component: quote-card — source label "Rule 48-B · Vol VI Part I · Post Office Regulations 2024 · Reg. 82(1)(a)"; the material's own English sentence of Rule 48-B, word for word; highlight "without their having to ask for it"; postmark "48-B"; gist "सार: working hours में book मौजूद, public को बिना माँगे; service की complaint या सुझाव".
Layout: the fixed document-card layout (x 140–1780, y 170–740; gist y 770–960).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, source label and the English sentence on screen |
| 1.44 | — | — | `underline` the "working hours" phrase (the one annotation) |
| 4.24 | — | — | `highlight` "without their having to ask for it" |
| 6.72 | — | — | gist panel `fade` |

## s137
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: a hidden book defeats its purpose (the material's picture: "The complaint book must be available during working hours"); the Head of Office checks it daily.
Transition: fade 0.5. Framing: wide → slight push right.
Layout: drawn sand counter edge y 760–820 across; `register-book` "MS-94" on the counter at (760, 760) scale 0.8; a drawer outline below the counter at (760, 900); right card x 1120–1780, y 240–700: "Head of Office" (64 px) / "कार्यालय प्रमुख" and "हर दिन के अंत में जाँच" 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | book on the counter |
| 0.50 | — | — | dashed slate ghost of the book inside the drawer `fade`; slate cross `pop` over it |
| 2.88 | — | — | slate caption "मकसद ख़त्म" 52 px under the drawer |
| 4.67 | zoom 1.08 toward the right card | — | right card `slide` in; term + Hindi |
| 5.39 | — | — | "हर दिन के अंत में जाँच" `words` |

## s138
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: the daily steps, one per beat (screen notes): end-of-day check → within powers → outside powers → final disposal recorded.
Transition: fade 0.5. Framing: wide.
Layout: title "रोज़ के कदम" y 180; point list, 4 rows (x 200–1720, rows at y 240, 420, 600, 780, 150 tall); row 1 "दिन के अंत में जाँच" already on; row 2 "अधिकार में: उसी समय निपटारा · कार्रवाई + तारीख़ के साथ sign · complainant को ख़बर" (two lines, 46 px).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + row 1 on screen; row 2 disc `pop`, "अधिकार में:" `type` |
| 1.94 | — | — | "उसी समय निपटारा" `words` |
| 3.22 | — | — | "कार्रवाई + तारीख़ के साथ sign" `words` |
| 6.06 | — | — | "complainant को ख़बर" `words` |
| 7.58 | — | — | row 3 disc + "अधिकार से बाहर:" `type` |

## s139
Continues: s138
Section label: PART 6 · COMPLAINT RECORDS
Idea: outside powers: an extract to the immediate superior, inform the complainant; the final disposal is recorded.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 + row 3 heading |
| 0.26 | — | — | row 3 continues "extract → immediate superior" |
| 2.80 | — | — | "complainant को ख़बर" `words` |
| 4.58 | — | — | row 4 disc + "आख़िरी निपटारा भी book में दर्ज" |
| 7.52 | — | — | `highlight` "दर्ज"; rows 1–2 dim to grey |

## s140
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: inspecting officers sign below the last entry; then the trap: MS-93 is wrong.
Transition: fade 0.5. Framing: wide.
Layout: an open book drawn as two cream pages x 300–1300, y 220–860 with ruled entries; a signature line under the last entry at y 700; right: badge "Inspecting officers" / "निरीक्षण अधिकारी" x 1360–1800, y 300–480. Trap banner (red, full width, y 880–1000) "EXAM TRAP · परीक्षा का जाल".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | open book with entries; badge `slide` from right |
| 3.62 | — | — | tick marks `draw` beside the entries |
| 4.72 | zoom 1.1 on the last entry | — | last entry `highlight` |
| 6.52 | — | — | signature `write` below it |
| 7.60 | back to wide | — | trap banner `slide` up |
| 10.24 | — | — | big "MS-93" (96 px, ink) `pop` at (1580, 640) |

## s141
Continues: s140
Section label: PART 6 · COMPLAINT RECORDS
Idea: MS-93 struck in slate, MS-94 in green; then two more records: the register at a First-Class HO.
Transition: cut; sub-shots `#trap` 0–4.08, `#register` 4.08→.
Layout `#register`: title "दो और records" 56 px at top; `register-book` base (560, 960) scale 1.1, spine "Complaints"; right card x 980–1780: "First-Class Head Office" / "प्रथम श्रेणी प्रधान डाकघर"; "Postmaster रखता है" below.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | MS-93 on the trap screen |
| 0.24 | — | — | slate `strike` through "MS-93", slate cross |
| 1.56 | — | — | green "MS-94" `stamp` beside it, green tick |
| 4.08 | — | — | shots `#register`; title `fade` |
| 7.12 | — | — | card "First-Class Head Office" + Hindi |
| 10.56 | — | — | register-book `draw`; "Postmaster रखता है" `fade` |

## s142
Continues: s141
Section label: PART 6 · COMPLAINT RECORDS
Idea: what goes in it: complaints direct from the public, and those from other offices.
Transition: cut. Framing: wide.
Layout: register left as before; the s141 card leaves; two arrows into the register from the right: top from an envelope icon "public से सीधे" (1500, 420); bottom from a small `post-office-icon` "दूसरे offices से" (1500, 760); note "निपटारे के लिए".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | register + card |
| 0.44 | — | — | card `out`; envelope `pop`, label `words` |
| 1.04 | — | — | arrow `draw` envelope → register |
| 3.06 | — | — | office icon `pop`, label `words` |
| 4.40 | — | — | second arrow `draw`; note `fade` |

## s143
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: the register's particulars, five rows (screen notes).
Transition: fade 0.5. Framing: wide, hold.
Layout: white table card x 200–1720, y 180–960, red header "Complaint register · हर complaint का ब्योरा"; five rows 140 tall: 1 register number · 2 मिलने की तारीख़ · 3 complainant का नाम · 4 प्रकार और category · 5 निपटारे की तारीख़ (48 px).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card + header; row 1 `slide` in |
| 1.38 | — | — | row 2 |
| 3.08 | — | — | row 3 |
| 4.70 | — | — | row 4 |
| 7.66 | — | — | row 5; holds |

## s144
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: on the 1st of every month the First-Class Postmaster makes a statement of pending cases.
Transition: fade 0.5. Framing: wide.
Layout: drawn calendar page (white, red top strip) at (560, 560), 420x460, big "1" 200 px; right card x 1020–1780: "First-Class Postmaster" and "Pending cases का statement" 56 px; under it a month bar with a yellow marker at its end.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | calendar page on screen |
| 0.90 | — | — | "1" `pop`; label "हर महीने की 1 तारीख़" |
| 2.12 | — | — | "First-Class Postmaster" `type` |
| 4.06 | — | — | "Pending cases का statement" `words` |
| 7.54 | — | — | month bar `grow`; yellow marker "पिछले महीने के अंत तक बचे" |

## s145
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: Form CPT-3 in two copies: the top stays in the office, the bottom goes to the Superintendent; pending cases keep their old serial numbers.
Transition: fade 0.5. Framing: wide.
Layout: `form-number-stamp` "CPT-3" (name "pending statement") at (420, 400) scale 0.7; two stacked `invoice-sheet`s at (960, 620) offset 30 px; top copy → label "ऊपर: office में" (y 860); bottom copy → a nameplate card "Superintendent" (1550, 700). Bottom strip y 900–980: "Pending cases: पुराने serial numbers" + a "वही serial no." pill.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | CPT-3 stamp on screen |
| 2.08 | — | — | two sheets `slide` up; "2 copies" label |
| 3.90 | — | — | arrow + label "ऊपर: office में" |
| 6.26 | — | — | bottom sheet `move` by [300, 40]; arrow to the Superintendent card |
| 8.24 | — | — | strip `fade` |
| 11.40 | — | — | "वही serial no." pill `pop` |

## s146
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: CPT-3's last page: the monthly summary in five columns (screen notes).
Transition: fade 0.5. Framing: wide, hold.
Layout: white table x 120–1800, y 260–760, red header "CPT-3 · monthly summary"; five columns 336 px each, heads in Hindi 44 px (two lines): पिछले pending · नए आए · कुल · निपटाए · बचे pending; a blank value row below; small grey "+", "=", "−", "=" signs between heads (no numbers).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table frame + header |
| 2.44 | — | — | five column outlines `draw` left to right |
| 4.82 | — | — | head 1 |
| 6.34 | — | — | head 2, "+" |
| 7.76 | — | — | head 3, "=" |
| 9.20 | — | — | head 4, "−" |
| 10.86 | — | — | head 5 `highlight` |

## s147
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: the inward correspondence register: a separate register for references on public complaints, in some HOs and SOs.
Transition: fade 0.5. Framing: wide.
Component: key-term — term "Inward correspondence register" / "आवक पत्राचार रजिस्टर"; meaning "public complaints से जुड़े references का अलग register"; drop chips and exam pill; chain → two `post-office-icon`s "HO", "SO".
Layout: `register-book` left (400, 960) scale 1.0 spine "Inward"; term card x 760–1780, y 200–520; meaning y 560–700; HO/SO icons base y 960 at x 1100, 1400.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | register-book on screen |
| 0.20 | — | — | term `words`; Hindi 0.5 s later |
| 2.98 | — | — | meaning `words` |
| 6.08 | — | — | `highlight` "अलग" |
| 9.50 | — | — | HO icon `pop` |
| 11.18 | — | — | SO icon `pop` |

## s148
Continues: s147
Section label: PART 6 · COMPLAINT RECORDS
Idea: which HOs/SOs: in-charge Gazetted, HSG or LSG; it records references with file marks.
Transition: cut. Framing: wide.
Layout: label "in-charge:" and three pills under the icons at y 820: "Gazetted" · "HSG" · "LSG" (white, red outline, 48 px); the meaning line swaps; a small sand folder tag with file-mark lines beside the register.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s147 layout |
| 0.68 | — | — | label "in-charge:" |
| 1.18 | — | — | "Gazetted" `pop` |
| 2.22 | — | — | "HSG" `pop` |
| 4.16 | — | — | "LSG" `pop` |
| 6.54 | — | — | meaning `swap` to "file marks वाले references दर्ज" |
| 7.08 | — | — | folder tag `pop` |

## s149
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: also entered: search bills, complaint reports from other offices, VP calls; Corr-9 is really the outward register's form.
Transition: fade 0.5. Framing: wide.
Layout: heading "और भी दर्ज:" y 200; left: three rows x 160–900 (y 300, 460, 620): "search bills" · "दूसरे offices की complaint reports" · "VP calls", each with a small ink icon; right: `form-number-stamp` "Corr-9" (name "Outward correspondence register") at (1360, 520) scale 0.9.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on screen |
| 0.76 | — | — | row 1 |
| 1.80 | — | — | row 2 |
| 5.22 | — | — | row 3 |
| 6.34 | — | — | Corr-9 `stamp` |
| 8.00 | — | — | name `type`; `underline` "Outward" |

## s150
Continues: s149
Section label: PART 6 · COMPLAINT RECORDS
Idea: for the inward register, Corr-9's headings are changed; the Head of Office checks it weekly.
Transition: cut. Framing: wide.
Layout: left rows leave; the Corr-9 stamp moves to (600, 520); arrow → `register-book` "Inward" at (1400, 900) scale 0.8 with caption "headings बदलकर"; bottom pill y 960 "Head of Office: हफ़्ते में एक बार".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Corr-9 stamp, left rows |
| 0.52 | — | — | rows `out`; stamp `move` by [-760, 0] |
| 1.48 | — | — | arrow `draw`; register `pop` |
| 2.52 | — | — | caption `words` |
| 4.74 | — | — | bottom pill `slide` up |
| 6.72 | — | — | `highlight` "हफ़्ते में एक बार" |

## s151
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: the purpose: quick replies; then the three-record card: MS-94, CPT-3, Corr-9 — three jobs.
Transition: fade 0.5. Framing: wide, held through s152.
Layout: y 200 line "references का जवाब जल्दी" (grey, 52 px) then the title "तीन records, तीन अलग काम" 60 px in its place; three `form-number-stamp`s at x 400 / 960 / 1520, y 520, scale 0.75 ("MS-94", "CPT-3", "Corr-9"); under each a white caption card y 700–900 (44 px).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | grey line on screen |
| 3.65 | — | — | grey line `swap` to the title |
| 6.89 | — | — | MS-94 stamp `pop` |
| 8.17 | — | — | caption "public की complaint और सुझाव की book" |

## s152
Continues: s151
Section label: PART 6 · COMPLAINT RECORDS
Idea: CPT-3 and Corr-9 complete the card.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | MS-94 stamp + caption; CPT-3 stamp `pop` |
| 1.36 | — | — | caption "pending complaints का monthly statement" |
| 4.32 | — | — | Corr-9 stamp `pop` |
| 5.44 | — | — | caption "outward register का form" |
| 7.72 | — | — | second caption line "→ inward के लिए बदला"; `highlight` "inward" |

## s153
Continues: no
Section label: PART 6 · COMPLAINT RECORDS
Idea: other ways to complain: first the web portal.
Transition: fade 0.5. Framing: wide.
Layout: title y 220 "complaint के रास्ते"; `complaint-channel-icons` across x 210–1710 at y 620; under each icon a label y 800 (44 px): book "MS-94 book" · portal "web portal" · social "social media" · phone "toll-free" · letter "लिखकर".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + #book icon with label |
| 3.58 | — | — | small label "Sender / addressee" above the row |
| 5.58 | — | — | #portal `draw`; label "Post Office web portal" |

## s154
Continues: s153
Section label: PART 6 · COMPLAINT RECORDS
Idea: social media, toll-free numbers, in writing; the Director General may decide which officers handle complaints.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | book + portal; #social `draw`; label |
| 3.40 | — | — | #phone `draw`; "toll-free numbers" |
| 4.98 | — | — | #letter `draw`; "लिखकर" |
| 5.86 | — | — | icon row `move` by [0, -120]; card `slide` up y 780–980: "Director General तय करते हैं: कौन से officers" |
| 10.84 | — | — | second line "पैसे वाले + इलाके वाले अधिकार से" `type` |

## s155
Continues: s154
Section label: PART 6 · COMPLAINT RECORDS
Idea: disposal needs written reasons and a fair hearing for the complainant.
Transition: cut. Framing: wide → push onto the card.
Layout: the s154 card stays; two green-ticked lines added in its right half: "कारण लिखित में" · "complainant को अपनी बात रखने का मौका".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | icons + DG card |
| 1.72 | zoom 1.1 on the card | — | heading "निपटारे में:" |
| 2.98 | — | — | tick + "कारण लिखित में" |
| 5.34 | — | — | tick + "complainant को सही मौका"; hold to cut |

## s156
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: emptying daily isn't enough: a late clearance misses the dispatch.
Transition: wipe from right 0.6. Framing: wide.
Photo: india-red-letter-box — cut-out standing at left (base y 960, height 760, x 260–600), white border, tilt −1.5°, credit; fallback `letter-box-hour-plate` same spot scale 1.7.
Layout: right: an ink clock face (260 px) at (1100, 460); a dispatch bar from x 900 to 1780 at y 760 with a mail-van icon at its right end, labelled "तय dispatch".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | letter box cut-out on screen |
| 0.70 | — | — | tick + "रोज़ खाली" pill beside it |
| 2.82 | — | — | grey "इतना काफ़ी नहीं" `type` |
| 4.20 | — | — | clock `draw`; dispatch bar `grow` |
| 5.02 | — | — | slate pin "देर से clearance" `pop` just past the van |
| 8.32 | — | — | slate label "डाक छूट गई" `type` |

## s157
Continues: s156
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: so the Postmaster checks the timing too; five checks coming.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | letter box + clock + "डाक छूट गई" |
| 0.46 | — | — | slate pill "नुकसान" under the bar |
| 1.82 | — | — | card `slide` in at right top y 200: "Postmaster जाँचता है:" |
| 2.80 | — | — | line "clearance ✓" |
| 4.72 | — | — | line "+ उसका समय"; `highlight` "समय" |
| 7.74 | — | — | badge "5 जाँचें" `pop` |

## s158
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: Rule 73's five checks, one per beat (screen notes), list held over s158–s160.
Transition: fade 0.5. Framing: wide, hold.
Layout: source postmark "Rule 73 · Vol VI Part I" at (1660, 240) r 110; title "Postmaster की 5 जाँचें"; point list x 200–1480, 5 rows from y 260, 140 tall: 1 office letter box · 2 test letters (Postmaster के नाम) · 3 Order Book (SO: error book) · 4 hour plates · 5 attendants का समय.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | postmark + title |
| 1.20 | — | — | row 1 "office का letter box: समय पर खाली?" |
| 5.72 | — | — | `highlight` "बार-बार" |
| 6.72 | — | — | row 2 disc + "बाहर के letter boxes" |

## s159
Continues: s158
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: test letters in the Postmaster's own name; the result in the Order Book.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2; row 2 text "test letters डालकर परखना" |
| 4.00 | — | — | small envelope icon at the row end, "Postmaster के नाम" |
| 6.70 | — | — | row 3 disc |
| 8.04 | — | — | row 3 "नतीजा → Postmaster's Order Book" |

## s160
Continues: s159
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: hour plates changed on time and correctly; attendants leave and return on time.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3; row 4 "Changeable hour plates: समय पर, सही बदली?" |
| 3.24 | — | — | `highlight` "सही" |
| 6.02 | — | — | rows 1–2 dim grey; row 5 "letter-box attendants: beat पर निकलना और लौटना" |
| 7.98 | — | — | `highlight` "तय समय" |

## s161
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: why hour plates matter: the plate tells the public the next clearance; a stale plate misleads.
Transition: fade 0.5. Framing: wide → close on the plate.
Layout: `letter-box-hour-plate` at (720, 980) scale 2.0 (plate near (720, 520)); right card x 1160–1780: "Hour plate" / "समय पट्टिका" and "अगली clearance का समय". The plate shows a small ink clock icon and "अगली clearance" (no invented time).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | letter box with plate |
| 1.41 | — | — | right card term + Hindi |
| 2.23 | — | — | "public को अगली clearance का समय" `words` |
| 5.45 | zoom 1.4 on the plate | — | label "पिछली clearance: हो गई ✓" |
| 7.37 | — | — | slate strike + slate cross over the plate |

## s162
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: results and office-control orders go in the Postmaster's Order Book.
Transition: fade 0.5. Framing: wide.
Layout: slate line at top "public को गलत जानकारी"; `register-book` at (1200, 960) scale 1.0, spine "Order Book", cover label "Postmaster's"; two arrows into it from the left: "Tests के नतीजे" (y 420), "office control के orders" (y 700); term "Postmaster's Order Book" bold under the book.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slate line on screen |
| 3.80 | — | — | register-book `draw`; arrow 1 + label |
| 5.58 | — | — | arrow 2 + label |
| 7.74 | — | — | term under the book |

## s163
Continues: s162
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: in an SO, an error book instead; then the attendant's duties begin.
Transition: cut; sub-shots `#book` 0–4.86, `#attendant` 4.86→.
Layout `#attendant`: title "Letter-box attendant" / "पत्र पेटी परिचर"; duty list x 200–1720 from y 360: 1 "अपनी beat की clearance का समय पता".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Order Book"; a smaller book `pop` at right "SO: error book"; postmark "Rule 50 · Vol VI Part I" |
| 4.86 | — | — | shots `#attendant`; title + Hindi |
| 7.38 | — | — | row 1 `words` |

## s164
Continues: s163
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: he also knows the dispatch and delivery times; clears on time; reports damage.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + row 1 |
| 0.42 | — | — | row 1 second line "+ office का dispatch और delivery समय" |
| 4.02 | — | — | row 2 "boxes समय पर खाली" |
| 6.62 | — | — | row 3 "टूट-फूट / ख़राबी दिखे" |

## s165
Continues: s164
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: report to the Postmaster; on leaving he gets three things (Rules 116 and 117): keys, hour plates, bag.
Transition: cut; sub-shots `#duties` 0–2.62, `#kit` 2.62→.
Layout `#kit`: postmark "Rules 116, 117 · Vol VI Part III" top right; heading "निकलते समय मिलता है:"; three white tiles x 300/960/1620, y 380–780: keys icon "चाबियाँ" · a small drawn hour plate "hour plates" · `insured-letter-bag` (no seal) scale 0.6 "डाक के लिए bag".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 ends "→ Postmaster को बताना" |
| 2.62 | — | — | shots `#kit`; heading |
| 3.95 | — | — | grey "Postmaster / ज़िम्मेदार Assistant से" |
| 8.86 | — | — | keys tile `pop` |
| 9.77 | — | — | hour plates tile `pop` |

## s166
Continues: s165
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: the bag; after the last box he returns at once and hands all three back.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | keys + plates tiles |
| 0.76 | — | — | bag tile `pop` |
| 2.39 | — | — | strip y 860–960 "आख़िरी box → बिना देर office" with an arrow `grow` |
| 7.54 | — | — | curved return arrows `draw` under the tiles; "वापस" |
| 9.36 | — | — | green tick on each tile, stagger 0.2 |

## s167
Continues: s166
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: between rounds the keys and plates stay in custody; given only at the set leaving time.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three tiles with ticks |
| 0.95 | — | — | bag tile dims; keys + plates tiles `move` by [0, -60] |
| 1.71 | — | — | sand locker outline `draw` round them; label "custody: Postmaster / Assistant" |
| 7.54 | — | — | strip `swap` to "Attendant को सिर्फ तय निकलने के समय पर" |
| 9.10 | — | — | `highlight` "सिर्फ" |

## s168
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: Nanyatha: electronic record and monitoring of clearance.
Transition: fade 0.5. Framing: wide.
Layout: `letter-box-hour-plate` at (560, 980) scale 1.8; term card right x 1000–1780: "Nanyatha" (96 px) and "letter box की clearance · electronic तरीके से दर्ज + नज़र"; a small white barcode sticker (black bars) at (1300, 780).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | letter box; "Nanyatha" `pop` |
| 0.90 | — | — | "letter box की clearance" `words` |
| 3.54 | — | — | "electronic तरीके से दर्ज" `words` |
| 6.40 | — | — | "+ नज़र" `words` |
| 8.44 | — | — | sticker `pop` |

## s169
Continues: s168
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: the sticker sits inside the box door, so the attendant must open it; the four steps start.
Transition: cut; sub-shots `#box` 0–8.08, `#steps` 8.08→.
Layout `#box`: a second, open door outline drawn swung out to the right with the sticker inside it. `#steps`: four stage cards in a row x 140–1780, y 300–860: 1 scan · 2 letters की संख्या · 3 GPRS → server · 4 GPS जाँच, reports; `smartphone-icon` in card 1.
Component: cause-chain — four stages, icons: open box door with sticker + phone, letters, signal tower, server; last card yellow.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.3 on the door | — | open-door outline `draw`; sticker `move` into the door |
| 5.12 | — | — | label "box खोलना ही पड़ता है" |
| 8.08 | wide | — | shots `#steps`; four empty card outlines |
| 10.44 | — | — | card 1 icon `draw` |

## s170
Continues: s169
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: scan with the Android app; enter the number of letters; the app sends box, time, count.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four cards, card 1 icon |
| 0.82 | — | — | card 1 phone + "Android app से scan" |
| 4.22 | — | — | card 2 "letters की संख्या" |
| 7.48 | — | — | card 3 header "App भेजता है:" |
| 7.76 | — | — | chips "box · समय · संख्या" at 7.76, 9.20, 10.42 |

## s171
Continues: s170
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: GPRS to the server; the server checks GPS, updates clearance information and reports.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards 1–3; card 3 footer "GPRS → central server"; arrow 3→4 `draw` |
| 2.96 | — | — | card 4 server icon |
| 3.78 | — | — | "GPS location जाँच" |
| 6.36 | — | — | "clearance जानकारी + management reports" |

## s172
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: what the record tells: where, date and time opened, how many letters, who.
Transition: fade 0.5. Framing: wide, hold.
Layout: `computer-screen-panel` at (960, 560) scale 1.4; on screen header "Clearance record" and four rows with icons: pin "कहाँ" · calendar "तारीख़ और समय" · envelope "कितने letters" · ID card "किसने".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | monitor with header |
| 1.92 | — | — | row "box कहाँ था" |
| 3.30 | — | — | row "किस तारीख़, किस समय खुला" |
| 5.64 | — | — | row "कितने letters" |
| 6.90 | — | — | row "किसने निकाले" |

## s173
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: monitoring helps, but on-time clearance and prompt return are still required; the trap opens.
Transition: fade 0.5. Framing: wide.
Component: exam-trap — banner "Nanyatha barcode ≠ account bag label"; left card "Nanyatha barcode sticker" (letter-box door); right card (the trap, yellow border) "Account bag label" with a small `barcode-label`; remember bar "Nanyatha = letter box clearance".
Layout: first two tick lines in the top half; at 7.78 the banner arrives.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line "निगरानी में मदद" |
| 1.82 | — | — | "फिर भी ज़रूरी:" + tick "समय पर clearance" |
| 3.72 | — | — | tick "डाक लेकर बिना देर लौटना" |
| 7.78 | — | — | lines `out`; banner `slide` down |
| 8.52 | — | — | left card `pop` |

## s174
Continues: s173
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: it records clearance, not an account-bag label; then the Notice of hours of business.
Transition: cut; sub-shots `#trap` 0–5.31, `#notice` 5.31→.
Layout `#notice`: `timings-notice-board` at (560, 1000) scale 1.5; term right "Notice of hours of business" / "कामकाज के समय की सूचना"; board lines: mail delivery · dispatch · public business.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap card left |
| 0.98 | — | — | left line "letter box clearance दर्ज" |
| 2.76 | — | — | right card with slate strike + cross |
| 5.31 | — | — | shots `#notice`; board `draw`; term `type` |
| 9.41 | — | — | board line 1 "mail delivery" |
| 10.49 | — | — | line 2 "dispatch" |
| 11.89 | — | — | line 3 "public business" |

## s175
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: HO and important SO: 2 notices; less important SO: one consolidated.
Transition: fade 0.5. Framing: wide.
Component: compare-cards — left (red band) "HO + important SO" → "2 notices": 1 mail delivery + dispatch, 2 public business; right (yellow band) "कम important SO" → "1 consolidated notice". Two small `timings-notice-board`s in the left card, one in the right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card header |
| 2.80 | — | — | "2 notices" `pop`; two mini boards |
| 4.18 | — | — | board 1 label "mail delivery + dispatch" |
| 6.46 | — | — | board 2 label "public business" |
| 8.34 | — | — | right card `slide` in |
| 10.30 | — | — | "1 consolidated notice" + mini board |

## s176
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: who issues: the Superintendent for HO/SO; the Inspector for a BO; power from Regulations 2024.
Transition: fade 0.5. Framing: wide.
Layout: two columns x 200–900 and 1020–1720: "HO, SO → Superintendent" with `post-office-icon`s; "BO → संबंधित Inspector". Postmarks at y 900: "Rule 51 · Part I" (left) and "Reg. 4(1) · Regulations 2024" (right).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | HO + SO icons left |
| 2.82 | — | — | arrow + "Superintendent" pill |
| 4.50 | — | — | BO icon right |
| 5.80 | — | — | "संबंधित Inspector" pill |
| 7.76 | — | — | postmark "Rule 51 · Part I" `stamp` |
| 10.16 | — | — | postmark "Reg. 4(1) · Regulations 2024" `stamp` |

## s177
Continues: s176
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: under the Regulations, Circle, Regional and Divisional Heads fix the hours, considering four factors.
Transition: cut. The "Reg. 4(1)" postmark stays at bottom right; the two columns leave for the pills below. Framing: wide.
Layout: three pills y 300: "Circle Head" · "Regional Head" · "Divisional Head"; grey "अपने इलाके के offices के लिए"; factor chips y 620, 2x2: working hours · business hours · local सुविधा · mail का आना-जाना.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | columns `out`; "Circle Head" pill |
| 1.18 | — | — | "Regional Head" |
| 2.62 | — | — | "Divisional Head" |
| 4.28 | — | — | grey line |
| 6.52 | — | — | chip "working hours" |
| 7.48 | — | — | chip "business hours" |
| 8.66 | — | — | chip "local सुविधा" |
| 10.36 | — | — | chip "mail का आना-जाना" |

## s178
Continues: s177
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: Sunday/holiday opening: the Circle or Regional Head decides, with which transactions and item limits.
Transition: cut. Framing: wide.
Layout: chips fade grey; a new card y 760–980: calendar icon "Sunday / holiday पर office खोलना" → "Circle Head या Regional Head"; lines "कौन से लेन-देन" · "items की कितनी सीमा".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 4 chips |
| 1.70 | — | — | "Divisional Head" pill dims; card `slide` up |
| 4.26 | — | — | Circle Head + Regional Head pills `pulse` |
| 7.28 | — | — | line "कौन से लेन-देन" |
| 9.84 | — | — | line "items की कितनी सीमा" |

## s179
Continues: no
Section label: PART 7 · LETTER-BOX CLEARANCE
Idea: the local official only posts the notice; he can't change the approved timetable (the material's picture: "Clearance must match the approved timetable").
Transition: fade 0.5. Framing: wide → slight push on the board.
Layout: `timings-notice-board` at (760, 1000) scale 1.6, header "मंज़ूर timetable", five lines filled with grey placeholder bars; right x 1180–1780: label "Local official", tick "notice लगाता है", and a slate struck pencil icon "अपने आप नहीं बदल सकता".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | board with placeholder bars |
| 1.20 | — | — | label "Local official" |
| 2.22 | — | — | green tick "notice लगाता है" |
| 4.10 | zoom 1.08 on the board | — | `highlight` "मंज़ूर timetable" |
| 6.12 | — | — | slate pencil + strike, "अपने आप नहीं बदल सकता" |

## s180
Continues: no
Section label: RECAP
Idea: the recap of Parts 6–7 opens; row 1 MS-94.
Transition: fade 0.5. Framing: wide, still.
Component: recap-card — title "Part 6 और 7", seal "4"; rows: (1) MS-94 / सुझाव एवं शिकायत पुस्तिका · pill "हर office, बिना माँगे; रोज़ जाँच"; (2) CPT-3 · pill "1 तारीख़ · inward register: हफ़्ते में एक बार"; (3) Test letters · pill "Postmaster के नाम → Order Book (SO: error book)"; (4) Nanyatha · pill "sticker: दरवाज़े के अंदर".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap "RECAP · दोहराव" |
| 5.66 | — | — | row 1 "MS-94" + Hindi |
| 6.50 | — | — | pill "हर post office" |
| 8.14 | — | — | pill extends "बिना माँगे" |
| 9.04 | — | — | grey sub-line "Head of Office: रोज़ दिन के अंत" |

## s181
Continues: s180
Section label: RECAP
Idea: row 1 ticks; row 2 CPT-3 + the weekly inward register; row 3 test letters.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 |
| 0.20 | — | — | green tick row 1 |
| 1.18 | — | — | row 2 "CPT-3", pill "1 तारीख़" |
| 4.84 | — | — | pill extends "inward: हफ़्ते में 1 बार"; 7.58 tick |
| 8.12 | — | — | row 3 "Test letters", pill "Postmaster के नाम" |

## s182
Continues: s181
Section label: RECAP
Idea: Order Book / error book; the Nanyatha sticker inside the door.
Transition: cut. Framing: wide, hold to cut.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 |
| 1.48 | — | — | row 3 pill extends "→ Order Book" |
| 3.64 | — | — | "(SO: error book)"; 4.96 tick row 3 |
| 5.54 | — | — | row 4 "Nanyatha", pill "barcode sticker: दरवाज़े के अंदर" |
| 9.48 | — | — | tick row 4 |

## s183
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: currency by post raises two separate questions; the first is Permission.
Transition: wipe from right (0.6). Framing: wide, still.
Photo: indian-rupee-banknotes — cut-out (white border, soft shadow, tilt −2°) at x 760–1160, y 170–420, credit beneath; drawn fallback `note-bundle-icon` at (960, 420) scale 1.1.
Layout: two-card split under it: left card "Permission" / "अनुमति" (white, red header band, x 160–920, y 480–960); right card "Insurance" / "बीमा" (white, yellow header band, x 1000–1760, y 480–960). A round postmark "2 सवाल" between them at (960, 720).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo cut-out already on screen |
| 2.08 | — | — | postmark "2 सवाल" `pop` |
| 3.82 | — | — | left card `slide` from left; "Permission" `type`, Hindi `fade` 0.5 s later |
| 5.92 | — | — | Hindi line in the card: "भेज सकते हैं या नहीं?" `fade` |
| 9.00 | — | — | `highlight` "या नहीं"; hold |

## s184
Continues: s183
Section label: PART 8 · CURRENCY NOTES
Idea: insurance is only a further condition; it never replaces permission.
Transition: cut. Framing: wide, then a slow push toward the bottom band.
Layout: s183's split stays. The right card gets "भेजने की एक और शर्त"; a sand band y 860–980 across both cards carries the material's line "Insurance does not replace permission" (Inter 48) with Hindi "बीमा, अनुमति की जगह नहीं लेता" under it (40 px). Small grey "Post Office Regulations 2024" at y 1000 right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | split card from s183 |
| 0.28 | — | — | right card line `fade` |
| 3.14 | {zoom 1.05, y 60} slow | — | sand band `slide` up; English line `words` |
| 5.40 | — | — | Hindi line `fade` |
| 10.18 | — | — | grey source `fade`; hold |

## s185
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: Reg. 25(n): coins, banknotes and valuables are prohibited, except under an allowed special process.
Transition: fade (0.5). Framing: wide.
Component: quote-card — source label "Reg. 25(n) · Post Office Regulations 2024"; the material's own English sentence of Reg. 25(n) in Georgia; postmark "25(n)". Gist "सार: coins, banknotes, कीमती चीज़ें prohibited — सिवाय इजाज़त वाले special process के".
Layout: card x 140–1780, y 170–740; gist y 770–960.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with source label and text; `highlight` the coins/banknotes phrase |
| 3.86 | — | — | `highlight` "prohibited" |
| 5.74 | — | — | postmark `stamp` "25(n)" |
| 6.84 | — | — | gist panel `reveal` from left; hold |

## s186
Continues: s185
Section label: PART 8 · CURRENCY NOTES
Idea: that special process follows RBI guidelines and the FEM (Export and Import of Currency) Regulations 2015.
Transition: cut. Framing: wide.
Layout: the s185 card stays; the gist panel gives way to a sand source row y 790–960 with three round postmarks at x 420 / 960 / 1500: "RBI · guidelines", "FEM Regulations 2015 · Export & Import of Currency", and a slot for s187.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s185 card |
| 0.30 | — | — | gist panel `out`; sand row `fade` |
| 1.16 | — | — | postmark "RBI · guidelines" `stamp` |
| 4.78 | — | — | `highlight` "currency" in the card |
| 7.32 | — | — | postmark "FEM Regulations 2015" `stamp` |
| 9.72 | — | — | `pulse` "2015"; hold |

## s187
Continues: s186
Section label: PART 8 · CURRENCY NOTES
Idea: those Regulations are made under FEMA 1999; the permission authority is RBI.
Transition: cut. Framing: wide, then a push to the postmark row.
Layout: third postmark "FEMA 1999 · Foreign Exchange Management Act" at x 1500; a thin ink arrow from it to the 2015 postmark labelled "के तहत"; grey line "+ बाकी लागू कानून" under it.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s186 layout |
| 1.16 | {zoom 1.15, y 180} slow | — | postmark "FEMA 1999" `stamp` |
| 4.12 | — | — | arrow `draw`; "के तहत" `fade` |
| 6.30 | — | — | grey line `fade` |
| 9.68 | — | — | `pulse` RBI postmark |

## s188
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: a counter accepting the item is not RBI permission; then the second condition starts.
Transition: fade (0.5). Framing: wide.
Photo: post-office-counter-scale-cutout — at left x 160–820, y 220–720, tilt 1°, credit (drawn stand-in: a sand counter with `counter-scale`).
Layout: right: red stamp card x 1040–1760, y 220–520 "Permission (RBI)"; under it a white card "Counter पर item ले लेना" with a slate "≠" between. Bottom band y 820–980: "दूसरी शर्त" + "Currency notes · coins · banknotes".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | counter photo + RBI card |
| 1.42 | — | — | white card `slide` from left |
| 5.14 | — | — | "≠" `pop`; grey "permission की जगह नहीं" under the white card |
| 7.60 | — | — | band `fade`: "दूसरी शर्त" |
| 9.84 | — | — | "Currency notes · coins · banknotes" `words` |

## s189
Continues: s188
Section label: PART 8 · CURRENCY NOTES
Idea: Reg. 25(n)'s second condition: these "invariably to travel as insured items", also outward foreign, with set exceptions.
Transition: cut. Framing: wide.
Component: quote-card (a second card) over the photo area: source "Reg. 25(n) · Post Office Regulations 2024", the material's exact sentence, highlight "invariably to travel as insured items".
Layout: card x 140–1780, y 170–700; the band from s188 stays at the bottom and gets the gist "सार: हमेशा insured; विदेश वाले items पर भी, तय अपवादों के साथ".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card `fade` over the photo area (band stays) |
| 0.74 | — | — | `highlight` "invariably to travel as insured items" |
| 3.24 | — | — | small globe icon + "विदेश भी" chip `pop` at (1600, 640) |
| 6.98 | — | — | "तय अपवादों के साथ" grey `fade`; hold |

## s190
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: insuring gives no general freedom to send currency abroad; now domestic.
Transition: fade (0.5). Framing: wide.
Layout: myth line top x 200–1720, y 220–420: "Insured = विदेश भेजने की आम छूट" (ink). Below a divider; a domestic card x 260–1660, y 560–960: India outline icon left, "Currency / banknotes · insured domestic post" right, Hindi "देश के अंदर".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | myth line present |
| 2.32 | — | — | `strike` slate the whole line; slate cross `pop` at x 1760 |
| 6.66 | — | — | domestic card `slide` up; "देश के अंदर" |
| 7.90 | — | — | "Currency / banknotes" `words` |
| 10.26 | — | — | "insured domestic post" `fade`; hold |

## s191
Continues: s190
Section label: PART 8 · CURRENCY NOTES
Idea: the domestic ceiling ₹20,000; the insured value never above the real value; the sender writes the real value.
Transition: cut. Framing: wide → push on the stamp.
Layout: the myth line leaves; a red perforated stamp card "₹20,000" (white, 140 px) at x 260–900, y 200–520 with "सीमा · Reg. 133(2)" under; right of it two rule rows x 980–1700: "Insured value ≤ असली कीमत" and "Sender: item पर असली value".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | domestic card held |
| 0.34 | — | — | myth line `out` |
| 1.52 | {zoom 1.08, on stamp} | — | stamp card `stamp` "₹20,000" |
| 2.82 | — | — | row 1 `slide` from right; `highlight` "≤ असली कीमत" |
| 7.50 | — | — | row 2 `slide` from right |
| 10.56 | — | — | `underline` "असली value"; hold |

## s192
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: two ceilings side by side: don't mix ₹20,000 with the general insurance limit ₹5,00,000 (Speed Post, chosen centres/offices).
Transition: fade (0.5). Framing: wide.
Layout: left stamp card "Currency & banknotes" ₹20,000, "Reg. 133(2)" (x 140–900, y 200–760); right stamp card "General domestic insurance" ₹5,00,000, "Speed Post · Reg. 133(1)" (x 1020–1780, y 200–760). Slate "≠" at centre. Bottom strip y 820–960 for the postmarks (s193–s194).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card ₹20,000 present |
| 1.00 | — | — | "मत मिलाइए" slate pill `pop` at centre |
| 3.88 | — | — | right card `slide` from right; title + "आम सीमा" |
| 6.90 | — | — | "₹5,00,000" `stamp` |
| 8.16 | — | — | "Speed Post" pill `fade` |
| 10.98 | — | — | grey "चुने हुए booking centres / post offices" `fade`; hold |

## s193
Continues: s192
Section label: PART 8 · CURRENCY NOTES
Idea: the ₹5,00,000 limit comes from the Third Amendment; Speed Post eligibility follows.
Transition: cut. Framing: wide.
Layout: round postmark "Third Amendment" (no dates, per the brief) under the right card at (1400, 890), arrow up to "₹5,00,000"; a second slot at (1040, 890) waits.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two ceilings |
| 1.06 | — | — | postmark "Third Amendment" `stamp`; arrow `draw` to the amount |
| 4.90 | — | — | `highlight` "Speed Post" pill |
| 8.32 | — | — | chip "eligible" `fade` beside it |

## s194
Continues: s193
Section label: PART 8 · CURRENCY NOTES
Idea: eligibility from the Fourth Amendment 2025; eligibility is one thing, the amount another; the exam trap.
Transition: cut. Framing: wide → slight push on the right card.
Layout: postmark "Fourth Amendment 2025" at (1040, 890), arrow to the "eligible" chip. Labels: "कौन सी service" by the Fourth postmark, "रकम की सीमा" by the Third.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s193 |
| 0.32 | — | — | postmark "Fourth Amendment 2025" `stamp` |
| 4.26 | — | — | label "कौन सी service" `fade` |
| 7.16 | — | — | label "रकम की सीमा" `fade` |
| 9.56 | {zoom 1.05} | — | "EXAM TRAP" yellow-triangle tag `pop` at top centre |

## s195
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: the trap: "general limit ₹5,00,000 so currency notes too" is wrong; currency keeps ₹20,000.
Transition: fade (0.5). Framing: wide.
Component: myth-fact — myth: "आम सीमा ₹5,00,000 → currency notes भी उतने तक" with slate strike and slate cross; fact (green pill): "Currency और banknotes की अलग सीमा: ₹20,000".
Layout: myth card x 200–1720, y 180–520; fact card y 580–960.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card with "Option:" kicker |
| 1.14 | — | — | myth line `words` |
| 7.40 | — | — | `strike` slate; cross `pop` |
| 8.12 | — | — | fact card `slide` up; "अपनी अलग सीमा" |
| 10.94 | — | — | "₹20,000" slot outlined |

## s196
Continues: s195
Section label: PART 8 · CURRENCY NOTES
Idea: ₹20,000 stays; then outward foreign mail: valuables can't go in uninsured letter-post.
Transition: cut; sub-shots `#fact` 0–2.77, `#abroad` 2.77→.
Layout `#abroad`: plane-envelope icon top left with "विदेश जाने वाली डाक"; white card x 200–1720, y 220–560 "Letter-post item · बिना insurance" with a slate cross and "कीमती चीज़ें नहीं"; a list frame y 600–980 headed "पूरी list · Reg. 28" (filled in s197).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fact card; "₹20,000" `stamp` into the green pill |
| 2.77 | — | — | shots `#abroad`; icon + heading present |
| 6.21 | — | — | "बिना insurance" `fade`; slate cross `pop` |
| 10.38 | — | — | list frame `draw`; header |

## s197
Continues: s196
Section label: PART 8 · CURRENCY NOTES
Idea: the Reg. 28 list, four groups: gold, silver, platinum; precious stones · jewellery · coins, banknotes, currency notes · bearer securities, travellers' cheques.
Transition: cut. Framing: wide.
Layout: the top card leaves; the list becomes a 2×2 grid x 200–1720, y 220–960, each white card with an ink icon (ingot + gem, necklace, `note-bundle-icon`, `security-certificate`), the English group big, Hindi under.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list frame; top card `out` |
| 1.28 | — | — | card 1 `pop` "Gold, silver, platinum; precious stones" |
| 3.46 | — | — | card 2 `pop` "Jewellery" |
| 4.50 | — | — | card 3 `pop` "Coins, banknotes, currency notes" |
| 5.54 | — | — | card 4 `pop` "Bearer securities, travellers' cheques" |
| 9.32 | — | — | `highlight` card 3's words; yellow outline `draw` round card 3 |

## s198
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: Reg. 140(1): such an international item is accepted only if insured for the actual value; some countries have no insurance service.
Transition: fade (0.5). Framing: wide.
Component: quote-card — source "Reg. 140(1) · Post Office Regulations 2024", the material's exact sentence, highlight "actual value of the contents"; gist "सार: अंदर की असली value का insurance हो, तभी".
Layout: card y 170–700; slot below y 740–960 for a slate "insurance service नहीं" country chip.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card present |
| 2.49 | — | — | `underline` the acceptance phrase |
| 5.03 | — | — | `highlight` "actual value of the contents" |
| 8.19 | — | — | globe chip with slate cross "insurance service नहीं" `slide` up |

## s199
Continues: s198
Section label: PART 8 · CURRENCY NOTES
Idea: to such a country (letter-post, parcel or express mail), the insurance covers the journey inside India.
Transition: cut. Framing: wide.
Layout: the globe chip gives way to a route strip y 740–980: India outline (left, x 260) → dashed line → border tick → foreign country outline (right, x 1600). Three chips above it: "letter-post · parcel · express mail".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s198 card |
| 0.44 | — | — | globe chip `out`; route icons `fade` |
| 2.78 | — | — | three chips `pop` stagger 0.6 |
| 6.18 | — | — | yellow band `grow` along the India part only (x 260–900) |
| 8.42 | — | — | label "भारत के अंदर का सफ़र" `fade` above it |

## s200
Continues: s199
Section label: PART 8 · CURRENCY NOTES
Idea: insurance on the actual value, but the country's own ban stays, and currency still needs legal permission.
Transition: cut. Framing: wide.
Layout: route strip held; a slate "रोक" barrier at the foreign border; red chip bottom right "Permission (RBI) भी ज़रूरी".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route strip |
| 1.20 | — | — | amber label "असली value पर" `fade` over the band |
| 3.46 | — | — | slate barrier `draw`, "उस देश की रोक" |
| 7.12 | — | — | red chip `slide` from right; hold |

## s201
Continues: no
Section label: PART 8 · CURRENCY NOTES
Idea: the reverse direction: an uninsured incoming item holding valuables, declared or plainly visible.
Transition: fade (0.5). Framing: wide.
Photo: customs-declaration-label-cutout — standing on a drawn parcel at x 300–860, y 260–860 (fallback: drawn parcel with a blank customs tag).
Layout: an incoming arrow from the right edge to the parcel; right column x 1000–1760: "विदेश से आया item", "बिना insurance", "कीमती चीज़ें अंदर", then two chips "Declared" | "साफ़ दिख रही".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel cut-out present |
| 1.64 | — | — | arrow `draw` right→left; "विदेश से आया item" |
| 2.48 | — | — | "बिना insurance" `fade` |
| 5.64 | — | — | "कीमती चीज़ें अंदर" `fade` |
| 7.66 | — | — | chip "Declared" `pop` |
| 9.40 | — | — | chip "साफ़ दिख रही" `pop`; hold |

## s202
Continues: s201
Section label: PART 8 · CURRENCY NOTES
Idea: it is sent on and delivered on payment of an insurance fee, on the declared or customs-assessed value.
Transition: cut. Framing: wide.
Layout: the parcel stays left; the right column gives way to "आगे भेजा → insurance fee लेकर deliver"; then a fee box y 640–960: "Fee = declared value | customs की आँकी value".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel, chips |
| 0.26 | — | — | right column `out`; "आगे भेजा" row `fade` |
| 2.66 | — | — | "insurance fee लेकर deliver" `slide` from right; green tick |
| 5.46 | — | — | fee box `pop` "Fee =" |
| 6.20 | — | — | "declared value" `fade` |
| 8.08 | — | — | "customs की आँकी value" `fade` |

## s203
Continues: s202
Section label: PART 8 · CURRENCY NOTES
Idea: whichever is higher; refused by the addressee → back to the country of origin.
Transition: cut. Framing: wide.
Layout: in the fee box a "जो भी ज़्यादा हो" chip under both values; a curved arrow from the parcel back off the right edge labelled "मूल देश को वापस".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | fee box; yellow chip "जो भी ज़्यादा हो" `pop` |
| 1.76 | — | — | slate line "Addressee मना करे" `fade` |
| 4.32 | — | — | return arrow `draw`; label `fade`; hold |

## s204
Continues: no
Section label: KEY POINTS
Idea: the key-points envelope, row 1: the HO→SO account bag needs the SO slip; SO→HO goes the DTR.
Transition: wipe from right (0.6). Framing: wide.
Component: recap-card — title "Key points · याद रखने वाली बातें", seal "8"; up to 3 rows per screen, each English term bold with Hindi beneath and a yellow fact pill, ticking green as said; rows leave with `out` to make room.
Layout: envelope x 260–1660, y 160–980; small `post-office-icon` arrows (↓ / ↑) at the rows' left.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with title; row 1 "HO → SO · Account bag / लेखा थैला" `slide` |
| 3.28 | — | — | pill "SO slip ज़रूरी" `pop`; 4.38 tick `draw` |
| 5.40 | — | — | row 2 "SO → HO" `slide` |
| 7.12 | — | — | pill "Daily transaction report" `pop`; 8.48 tick |

## s205
Continues: s204
Section label: KEY POINTS
Idea: black wax inside, red wax outside (combined duty); weight wrong → unopened to the Head Postmaster.
Transition: cut. Framing: wide.
Layout: row 3 shows two small `wax-seal` icons (black, red).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked; `color` to supporting |
| 0.62 | — | — | row 3 "Cash bag / नकदी थैला" + black `wax-seal` `pop` "काला wax" |
| 3.10 | — | — | "combined duty: account bag" + red seal `pop` "लाल wax"; 6.82 tick |
| 7.50 | — | — | rows 1–2 `out`; row 4 "वज़न न मिले" `slide` |
| 9.68 | — | — | pill "बिना खोले →" `pop` |

## s206
Continues: s205
Section label: KEY POINTS
Idea: → Head Postmaster; SO cash counts on the date actually received; account and BO bags carry red L-series barcodes.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 pill completes "Head Postmaster"; 1.02 tick |
| 1.86 | — | — | row 5 "SO से आया पैसा" `slide`; 7.00 pill "असल मिलने की तारीख़"; 8.00 tick |
| 8.32 | — | — | rows 3–4 `out`; row 6 "Account bags + BO bags" `slide` |
| 11.96 | — | — | red barcode strip + pill "red L-series" `pop` |

## s207
Continues: s206
Section label: KEY POINTS
Idea: the BO bag carries a BO slip; the SPM's Pa-17 is filled daily and reaches the HO on the 1st.
Transition: cut. Framing: wide.
Layout: row 6 ticks; row 7 "BO bag → BO slip"; row 8 `form-number-stamp` "Pa-17" mini badge + "Monthly report / मासिक रिपोर्ट" (row 5 leaves to make room).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 6 tick `draw`; row 5 `out` |
| 0.68 | — | — | row 7 `slide`; 2.22 tick |
| 2.82 | — | — | row 8 term; 4.38 Pa-17 badge `pop` |
| 4.78 | — | — | pill "रोज़ भरी" |
| 6.70 | — | — | pill "अगले महीने 1 तारीख़ → HO" `fade` |

## s208
Continues: s207
Section label: KEY POINTS
Idea: the CBS monthly reconciliation report is separate: by the 4th, to the Postal Accounts Office.
Transition: cut. Framing: wide.
Layout: row 8 ticks; rows 6–7 leave; row 9 "CBS reconciliation report", with a slate "≠" between rows 8 and 9.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 8 tick; rows 6–7 `out` |
| 1.50 | — | — | row 9 `slide` |
| 4.32 | — | — | "≠ अलग" `pop` |
| 5.46 | — | — | pill "4 तारीख़ तक → Postal Accounts Office" `fade`; 8.18 tick |

## s209
Continues: s208
Section label: KEY POINTS
Idea: the Suggestion and Complaint Book is MS-94, given without asking; test letters in the Postmaster's own name.
Transition: cut. Framing: wide.
Layout: rows 8–9 leave; rows 10 and 11; a mini `register-book` icon "MS-94" at row 10.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 8–9 `out`; row 10 "Suggestion and Complaint Book / सुझाव एवं शिकायत पुस्तिका" `slide` |
| 2.02 | — | — | pill "MS-94" `stamp` |
| 5.22 | — | — | pill "बिना माँगे"; 6.42 tick |
| 6.62 | — | — | row 11 "Test letters" `slide`; 8.38 pill "Postmaster के नाम" |

## s210
Continues: s209
Section label: KEY POINTS
Idea: the Nanyatha sticker inside the box door; currency needs RBI permission and insurance; the domestic currency limit.
Transition: cut. Framing: wide.
Layout: row 11 ticks; row 12 "Nanyatha sticker"; then rows 10–12 leave and row 13 "Currency notes" holds two pills "Permission (RBI)" + "Insurance" with "दोनों"; row 14 starts "देश के अंदर currency सीमा".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 11 tick |
| 0.58 | — | — | row 12 + pill "दरवाज़े के अंदर"; 3.70 tick |
| 4.16 | — | — | rows `out`; row 13 `slide` |
| 5.42 | — | — | pill "Permission (RBI)"; 7.96 pill "Insurance"; 9.16 "दोनों" tick |
| 9.58 | — | — | row 14 `slide` |

## s211
Continues: s210
Section label: KEY POINTS
Idea: ₹20,000 for currency; ₹5,00,000 is the general insurance limit.
Transition: cut. Framing: wide, slow push on row 14.
Layout: row 14 holds two pills: "₹20,000" (yellow) and "आम सीमा ₹5,00,000" (sand).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | {zoom 1.06} slow | — | pill "₹20,000" `stamp` |
| 1.04 | — | — | pill "₹5,00,000 · insurance की आम सीमा" `fade` |
| 4.16 | — | — | tick `draw` green; envelope seal `pulse` |

## s212
Continues: no
Section label: KEY POINTS
Idea: the closing line on a title card; hold it still to the end.
Transition: fade (0.6). Framing: wide, still.
Layout: centred: the account bag (`insured-letter-bag`, scale 1.2) and `note-bundle-icon` side by side above (y 200–520); then the close line, the narration's own words, 60 px on two lines y 620–760: "ये छोटे-छोटे नियम ही, हर रुपये और हर चिट्ठी को सही हाथ तक पहुँचाते हैं"; under it grey 44 px "आराम से दोहराइए · तैयारी जारी रखिए". Everything is on screen by 7.2 s and holds still to the end (the planned 2 s of silence closes on this frame; the app extends the last frame).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag and notes present |
| 0.70 | — | — | close line `words` (gap 0.2) |
| 4.40 | — | — | `underline` "सही हाथ तक" yellow |
| 6.54 | — | — | grey line `fade`; then hold still |

