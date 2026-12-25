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

## s061
Continues: no
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: minor nominee: pay the person the depositor appointed; if none, the minor's guardian.
Transition: fade 0.4 s. Framing: wide.
Layout: left `person-icons` #child 2.0 "Minor nominee" (x 200–500, y 400–900). Right two stacked option cards x 700–1780: 1 "Depositor ने नियुक्त किया व्यक्ति" (`authority-letter` 0.5), 2 "कोई नियुक्त नहीं → guardian" (`person-icons` #guardian 0.6). Arrows from child to each.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | child icon + "Minor nominee" |
| 1.12 | — | — | arrow 1 `draw`; card 1 `slide` from right |
| 3.88 | — | — | `highlight` "नियुक्त" |
| 6.50 | — | — | card 2 `slide` + arrow 2 (dashed) |
| 9.50 | — | — | `highlight` "guardian" |

## s062
Continues: no
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: special rule for armed forces: depositor in Army, Air Force or Navy dies or deserts.
Transition: fade 0.4 s. Framing: wide.
Layout: red heading y 200 "सेना वालों का खास नियम". Three tiles x 260/760/1260 (w 400, y 320–620) with simple ink icons: helmet "Army", plane "Air Force", anchor "Navy". Below y 700–960 two condition chips: "death" · "desert".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading |
| 3.32 | — | — | tile Army `pop` |
| 4.14 | — | — | tile Air Force `pop` |
| 5.08 | — | — | tile Navy `pop` |
| 6.68 | — | — | chip "death" `pop` |
| 8.08 | — | — | chip "desert" `pop` |

## s063
Continues: s062
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: desert = leaving service without permission; then CO or Committee of Adjustment can send a payment demand to the Accounts Office.
Transition: cut. Framing: wide.
Layout: "desert" chip gains a grey meaning line "बिना इजाज़त service छोड़ना"; tiles `color` grey. Shots: [0, '#mean'], [3.92, '#req'].
#req: left card "Commanding Officer / Committee of Adjustment" (x 140–760), `authority-letter` 1.0 travelling arrow → right `post-office-icon` 0.9 "Accounts Office" (x 1350).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #mean (s062 end) |
| 1.24 | — | — | `fade` meaning line under "desert" |
| 3.92 | — | — | #req: left card + office shown |
| 4.24 | — | — | "Commanding Officer" `words`; "Committee of Adjustment" 5.56 |
| 6.78 | — | — | `pop` authority-letter in middle, strip "भुगतान की माँग" |
| 9.00 | — | — | arrow `draw` to office |

