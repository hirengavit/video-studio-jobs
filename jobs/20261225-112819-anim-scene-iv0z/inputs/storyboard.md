# Storyboard: POSB — nomination, deceased claims, transfer, pledge, passbook, closure

Hindi lecture, 230 scenes, about 40 min. No character, no rigs. Calm annotated slides on the cream canvas (#fbf7ee).

## Shared

**Series tag:** POSB (set once; the app's frame draws it top right).

**Section labels** (frame slot, English, top left): s001–s009 BIG PICTURE · s010–s026 PART 1 · NOMINATION · s027–s043 PART 2 · CHANGING NOMINATION · s044–s046 RECAP · s047–s067 PART 3 · CLAIM WITH NOMINATION · s068–s091 PART 4 · CLAIM WITHOUT NOMINATION · s092–s094 RECAP · s095–s110 PART 5 · SANCTION LIMITS · s111–s130 PART 6 · LOSS AND FRAUD · s131–s134 RECAP · s135–s147 PART 7 · OFFICE TRANSFER · s148–s165 PART 8 · CHANGE OF HOLDER · s166–s169 RECAP · s170–s186 PART 9 · PLEDGE · s187–s200 PART 10 · PASSBOOKS · s201–s203 RECAP · s204–s223 PART 11 · CLOSURE · s224–s230 KEY POINTS.

**Content area:** the frame header takes y 0–130. Main cards sit in x 100–1820, y 160–1000 (even 100 px side margins). Hindi text ≥ 36 px (body 44–52 px), English terms bold Inter 56–80 px with the Hindi translation 40 px grey beneath, appearing ~0.5 s later. Exact rule text in Georgia on white document cards (#ead9a8 border) with the source in grey beneath and a "सार (gist)" Hindi line.

**Library pieces (reused):** `passbook` (the recurring icon) · `posb-passbook` (open, entries) · `person-icons` (depositor, nominees, heirs, guardian) · `complaint-form-sheet` (any GSPR / SB form; the scene writes the form number on its red header) · `indemnity-agreement-paper` (Forms 13/14/15) · `authority-letter` (requisition, pledgee's written authority) · `security-certificate` (NSC/KVP/TD) · `icon-claim-cheque` (payment) · `icon-bank-building` (bank pledgee) · `icon-sign-pen` (sanction / signature) · `register-book` (registers) · `system-screen-icon` (Internet Banking) · `ledger-card` (shares sum).

**New pieces (make once):**
- `nomination-slip`: white slip 180×120, red top rule, grey lines, ink paper clip at top-left that hooks over the passbook's top edge. Anchors base, top, grip. Parts 1–2.
- `claim-envelope-black`: cream envelope 280×180 with a 10 px black border band, V flap. Anchors base, top. Parts 3–6.
- `post-office-icon`: flat ink post office 300×260, cream wall, red roof band, blank sign strip, door, small red post box. Anchors base, top. Part 7.
- `mail-van-icon`: red van 340×190 facing right, yellow stripe, flat roof (passbook rests on its top). Anchors base, top. Part 7.
- `padlock-icon`: amber padlock 170×210, grey shackle. Anchors base, top. Part 9.
- `postmark-ring`: round red double-ring postmark 240×240 with wavy cancel lines, blank centre for two short lines. For dates and SB Orders.

**Recurring passbook motif** (each part's opener, `passbook` at scale ~1.4 standing on a thin ink ground line): P1 nomination slip clipped on · P2 slip with a yellow "changed" pen tick · P3–6 black-edged claim envelope leaning on it · P7 passbook riding the van between two post office icons · P8 passbook passing between two person icons · P9 padlock hooked on · P10 red Caveat "Duplicate" mark · P11 passbook closed with a slate band.

**Photos:** `Photo: nsc-certificate-paper` (NSC scenes), `Photo: post-office-counter-scale` (counter / settlement), `Photo: ledger-cash-book-open` (ledger), and new `india-post-savings-passbook`, `kisan-vikas-patra-certificate`. Each is a paper cut-out with white border, 1–2° tilt, small grey credit; every such scene also works with the drawn `passbook` / `security-certificate` if the photo isn't found.

**Components used:** chapter-title (each part opener), quote-card (exact rule text), compare-table (sanction table, continuation, pledge forms), step-list (settlement, pledge steps, checks), recap-card (recaps), exam-trap (three traps), compare-cards (GSPR Form 5 vs TD Form 5, NSC vs KVP), key-term (first time a term lands), syllabus-map style map card (lecture map).

## Continuity

- No character anywhere; one flat slide world. Every scene is either a fresh slide or continues the previous slide (`Continues: sNNN` → `cut`, same card positions, items added or highlighted).
- Transitions: `cut` inside a topic and when continuing; `fade` (0.4 s) for a new topic within a part; `wipe` from right (0.5 s) only at each part opener and recap.
- Long tables (lecture map, documents list, sanction table, transfer papers, passbook entries, SB Orders) stay at the same position across the scenes that read them, highlights moving through; nothing leaves before the cut.
- Screen direction: flows read left → right (depositor → nominee, Office A → Office B, old holder → new holder).
- Camera: mostly still; slow 4–8% push-ins on a key fact; any camera move returns to zoom 1 before the cut unless the next scene says it continues from it.

## s157
Continues: s156
Section label: PART 8 · CHANGE OF HOLDER
Idea: if not continued, that scheme's death-closure rules apply; interest by that scheme.
Transition: cut. Framing: wide, push 1→1.03.
Layout: table rows dim to grey; overlay white card x 360–1560, y 400–700, yellow border: "न चलाया जाए →" "उस scheme के death-closure नियम" (52 px), second line "ब्याज: उसी scheme के हिसाब से" 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | table shown |
| 0.46 | — | — | table text color #6f6a63; overlay pop |
| 0.62 | — | — | "न चलाया जाए →" words |
| 2.20 | — | — | "death-closure नियम" words; highlight 3.02 |
| 4.92 | — | — | interest line words |
| 7.24 | zoom 1.03 by 8.9 | — | underline "उसी scheme" |

## s158
Continues: no
Section label: PART 8 · CHANGE OF HOLDER
Idea: no single interest rule for every deceased account; then the trap: don't mix two numbers. Nominees up to 4. Component: exam-trap (adapted).
Transition: fade 0.4. Framing: wide.
Layout: first line y 220 "एक ही ब्याज नियम नहीं" 52 px with slate cross. exam-trap banner x 120–1800, y 330–470: "दो numbers मत मिलाइए". Two white cards below (y 520–940): left card "Nominees · नामित व्यक्ति" with red stamp "4" ("4 तक"); right card (yellow border, trap) "Continue · खाता चलाने वाले" stamp "3" (empty number until next scene).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line "हर गुज़रे depositor का खाता" shown |
| 2.38 | — | — | "एक ही ब्याज नियम नहीं" words; slate cross at 3.84 |
| 5.40 | — | — | trap banner slide down; text words |
| 7.38 | — | — | left card pop; "Nominees" + Hindi |
| 7.88 | — | — | stamp "4" stamp |
| 8.78 | — | — | right card outline fade (labels shown, stamp empty) |

## s159
Continues: s158
Section label: PART 8 · CHANGE OF HOLDER
Idea: at most 3 continue; 4 nominees doesn't raise it. Key-fact stamp "Nominees 4 · Continue 3". Then turn: joint holder alive — RD, TD.
Transition: cut. Framing: wide.
Sub-shots: #trap (0–8.0), #alive (8.0–end): heading "Joint holder जीवित हो" 56 px, four scheme pills RD, TD, NSC, KVP (red, 72 px) in a row y 520, two `person-icons` #adult at y 880 (one in slate tint = deceased, one sand = surviving).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#trap'],[8.0,'#alive']]; trap cards shown |
| 2.12 | — | — | right stamp "3" stamp |
| 3.84 | — | — | sand bar bottom "4 nominees से 3 वाली सीमा नहीं बढ़ती" words |
| 5.52 | — | — | key-fact postmark "Nominees 4 · Continue 3" stamp at right of bar |
| 8.00 | — | — | heading + figures shown |
| 10.11 | — | — | RD pill pop |
| 11.09 | — | — | TD pill pop |

