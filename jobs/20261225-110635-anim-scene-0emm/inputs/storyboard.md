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

## s040
Continues: s039
Section label: PART 2 · CHANGING NOMINATION
Idea: the fee was removed from 2 April 2025; SB Order 05/2025 sent it on 3 April.
Transition: cut. Framing: continues zoom 1.05, returns to 1 at 2.52.
Layout: postmark-ring scale 1.2 at x 1340, y 820: "Fee removed · 2 April 2025"; small grey "SB Order 05/2025 · 3 April 2025" beside it x 1500–1800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.05 | — | s039 end frame |
| 0.52 | — | — | `stamp` postmark "Fee removed · 2 April 2025" |
| 2.52 | {zoom 1} | — | `highlight` "2 April 2025" |
| 4.70 | — | — | `fade` grey "SB Order 05/2025" |
| 6.96 | — | — | `fade` "· 3 April 2025" + "सबको भेजा" |

## s041
Continues: s040
Section label: PART 2 · CHANGING NOMINATION
Idea: rule applies from 2 April, not the order's date; then Internet Banking from 4 May 2026.
Transition: cut. Framing: wide.
Shots: [0, '#eff'], [4.95, '#net'].
#eff: s040 layout, "3 April" grey line gets a slate strike; "लागू: 2 April" pill green under the postmark.
#net: `system-screen-icon` scale 1.8 left (x 160–880, y 200–900), screen shows "Internet Banking" + "+ nominee"; right postmark-ring "Internet Banking · 4 May 2026"; caption "SB Order 04/2026" grey reserved for s043.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #eff |
| 0.62 | — | — | `highlight` "2 April 2025" again |
| 2.78 | — | — | `strike` "3 April" (slate) |
| 4.00 | — | — | `pop` green pill "लागू: 2 April से" |
| 4.95 | — | — | #net: monitor shown |
| 5.15 | — | — | `stamp` postmark "4 May 2026" |
| 7.39 | — | — | `type` "Internet Banking" on screen |
| 9.21 | — | — | `pop` "+ nominee जोड़ें" button |

## s042
Continues: s041
Section label: PART 2 · CHANGING NOMINATION
Idea: add/change/remove online; no visit; equally valid as paper, per system record; paper forms continue.
Transition: cut. Framing: wide.
Layout: #net stays; screen buttons "+ जोड़ें · बदलें · हटाएँ". Right column under the postmark: "Post office जाने की ज़रूरत नहीं"; then a balance "Online = Paper form" with "valid" green; small `complaint-form-sheet` 0.5 "Form 10" with "चलते रहते हैं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s041 end |
| 0.00 | — | — | button "बदलें" `pop`; 0.74 "हटाएँ" `pop` |
| 2.14 | — | — | `words` "Post office जाने की ज़रूरत नहीं" |
| 4.88 | — | — | `pop` "Online = Paper" row; `highlight` "valid" (green text) at 7.26 |
| 8.18 | — | — | `fade` "system record के हिसाब से" grey |
| 10.44 | — | — | `pop` form 0.5 + "paper forms भी चलते रहते हैं" |

