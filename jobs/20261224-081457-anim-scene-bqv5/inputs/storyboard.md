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

## s135
Continues: no
Section label: PART 7 · OFFICE TRANSFER
Idea: part opener, then the passbook motif: the same passbook rides the van from Office A to Office B (same depositor, new office). Component: chapter-title (PART 7 · भाग 7, title "Office Transfer" / "एक office से दूसरे office में"; stamp icon = `passbook`, value "07") shown only 0–1.5 s as a sub-shot, then the motif.
Transition: wipe from right 0.5 s. Framing: wide, still.
Layout: sub-shot #title (0–1.5). Sub-shot #route (1.5–end): `post-office-icon` A at (380, 820 base) sign "Office A", B at (1540, 820) sign "Office B"; ink ground line y 820; `mail-van-icon` at (560, 820) with `passbook` (scale 0.5) on its top; caption at y 230: "उसी depositor का खाता" 52 px. `postmark-ring` (scale 0.9) at (960, 470): "Rule 13 · Transfer between Accounts Offices" (two lines, 30 px Inter).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[1.5,'#route']]; chapter-title already drawn, stamp icon drawn on |
| 1.50 | — | — | offices A, B and van with passbook shown |
| 1.60 | — | — | caption "उसी depositor का खाता" fade |
| 4.28 | — | — | "authorised Accounts Office" label pops under A (40 px) |
| 6.28 | — | — | van move by [880,0] spring soft (dur ~1.2), passbook rides on it |
| 10.78 | — | — | postmark-ring stamp |

## s136
Continues: s135
Section label: PART 7 · OFFICE TRANSFER
Idea: what does NOT change, and where it can happen. Same route slide (van now at B); above it two slate-crossed lines appear, then "पूरे India में कहीं भी".
Transition: cut. Framing: wide.
Layout: route row stays (y 820). Postmark stays. Left panel at x 140–900, y 200–420: line 1 "पैसा किसी और को नहीं" with slate cross; line 2 "अवधि फिर से शुरू नहीं" with slate cross (48 px). Right panel x 1020–1780: envelope-coloured pill "पूरे India में कहीं भी" (52 px), under it "Government Savings Bank के अंदर / दूसरे Government Savings Bank" (44 px, two lines).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route, van at B, postmark shown |
| 0.24 | — | — | line 1 words; slate cross draw at 1.36 |
| 2.46 | — | — | line 2 words; slate cross draw at 3.52 |
| 5.80 | — | — | "पूरे India में कहीं भी" pill pop |
| 8.32 | — | — | "उसी Government Savings Bank के अंदर" fade |
| 12.44 | — | — | "या दूसरे Government Savings Bank" fade |

## s137
Continues: no
Section label: PART 7 · OFFICE TRANSFER
Idea: PPF, SSA, SCSS move between bank and post office. Three scheme stamps, a bank and a post office with a two-way arrow.
Transition: fade 0.4. Framing: wide, slow push 1→1.04.
Layout: top row three perforated red stamp cards 380×200 at x 240, 770, 1300 (y 220): "PPF" / "लोक भविष्य निधि", "SSA" / "सुकन्या समृद्धि खाता", "SCSS" / "वरिष्ठ नागरिक बचत योजना" (English 80 px white, Hindi 36 px pale yellow). Below (y 600–900): `icon-bank-building` (scale 1.2) at x 520, `post-office-icon` (scale 1) at x 1400, two-way ink arrow between, label "bank ↔ post office" 48 px at y 960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | bank and post office icons shown (anchor) |
| 1.16 | — | — | PPF stamp pop; Hindi fade 1.66 |
| 2.32 | — | — | SSA stamp pop; Hindi fade 2.82 |
| 4.08 | — | — | SCSS stamp pop; Hindi fade 4.58 |
| 5.96 | — | — | arrow draw dur 0.9 |
| 8.26 | zoom 1.04 by 9.88 | — | label fade |

