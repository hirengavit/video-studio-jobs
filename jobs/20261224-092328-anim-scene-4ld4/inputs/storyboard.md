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

## s023
Continues: s022
Section label: PART 1 · NOMINATION
Idea: … in any case before maturity; then NRI can be a nominee (from 6 July 2023).
Transition: cut, then sub-shot. Framing: wide.
Layout: #a (0–3.29) is s022's layout; card 2 adds a yellow chip "हर हाल में maturity से पहले". #b (3.29–end): key term "NRI nominee" 80 px / "अनिवासी भारतीय नामित" 44 px (760 420), green tick "बन सकता है" (760 600); `postmark-ring` scale 1.3 at (1450 560) "NRI nominee · 6 July 2023".
shots: [[0,'#a'],[3.29,'#b']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #a: cards as s022; chip pops 1.68 |
| 3.29 | | — | #b: term "NRI nominee" on screen; Hindi 3.8 |
| 4.45 | | — | green tick + "बन सकता है" |
| 6.95 | | — | stamp postmark with "6 July 2023" |

## s024
Continues: s023
Section label: PART 1 · NOMINATION
Idea: condition: payment on non-repatriation basis; nomination doesn't itself allow sending money abroad.
Transition: cut. Framing: wide.
Layout: term + postmark shift up (move to y 260 band). New white card x 160–1760, y 480–940: "शर्त एक" red label; "Non-repatriation basis" 64 px bold / "अप्रत्यावर्तनीय आधार" 40 px; meaning line "nomination से पैसा अपने-आप विदेश नहीं भेजा जा सकता" with a small ink globe + slate crossed arrow.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | move term and postmark up; card frame with "शर्त एक" pops |
| 2.58 | | — | type "Non-repatriation basis"; Hindi 3.1 |
| 5.32 | | — | meaning words |
| 7.60 | | — | draw globe + arrow; slate cross 9.20 |

## s025
Continues: no
Section label: PART 1 · NOMINATION
Idea: the part's exam trap: joint account, one depositor dead, other alive.
Transition: fade 0.4. Framing: wide.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल", trap line "Joint खाता: एक depositor गुज़र गया, दूसरा जीवित"; below, one white option card (x 260–1660, y 560–800) "Option: अब nominee को पैसा मिलेगा"; drop the stamps; the remember bar comes in s026.
Layout: banner x 100–1820, y 170–440; two `person-icons` #adult at (1500 330) inside banner, one struck in slate.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | banner with "EXAM TRAP" on screen |
| 2.26 | | — | trap line words |
| 4.18 | | — | first adult dims slate ("गुज़र गया") |
| 5.10 | | — | second adult pulse ("जीवित") |
| 6.94 | | — | slide option card up; text words 7.78 |

