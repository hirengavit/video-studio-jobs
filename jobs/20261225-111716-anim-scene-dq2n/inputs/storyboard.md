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

## s102
Continues: no
Section label: PART 5 · SANCTION LIMITS
Idea: who sits in the last row: three-line card.
Transition: fade 0.4 s. Framing: wide.
Layout: left, the row-3 strip from the table as a red tag x 100–620, y 200–960: "Row 3 · ₹5,00,000" big white, Hindi "आख़िरी row" below. Right, white card x 680–1820, y 200–960, three rows (each ~240 tall): "Gazetted Group B" / "Senior Postmaster, Deputy Chief Postmaster, Superintendent, Deputy Superintendent of Post Offices" · "Gazetted Group A" / "Chief Postmaster, Senior Superintendent" · "equivalent GPO authorities" / "GPO के बराबर अधिकारी". Term 52 px bold, names 34 px grey.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | red tag and empty card frame present |
| 0.00 | — | — | card's row dividers `draw` |
| 3.38 | — | — | row 1 term + names `fade` |
| 4.94 | — | — | row 2 `fade` |
| 7.96 | — | — | row 3 `fade` |

## s103
Continues: s102
Section label: PART 5 · SANCTION LIMITS
Idea: examples named, then the takeaway: limit follows the office/post status.
Transition: cut. Framing: wide.
Layout: same card; takeaway is a perforated-edge stamp card replacing nothing: it pops over the left red tag's lower half (x 120–600, y 640–940) inside the tag group.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s102 holds |
| 0.36 | — | — | `highlight` "Superintendent" (row 1, words) |
| 1.88 | — | — | `highlight` "Senior Superintendent" (row 2, words) |
| 3.82 | — | — | stamp card `pop` in tag: "याद रखें" |
| 5.72 | — | — | line "सीमा = office / post का status" `words` |
| 7.88 | — | — | `underline` "status" |

## s104
Continues: no
Section label: PART 5 · SANCTION LIMITS
Idea: example: LSG official officiating as Postmaster in an HSG-II office → HSG limit ₹1,00,000.
Transition: fade 0.4 s. Framing: wide, push at the end.
Layout: left `person-icons` #adult (scale 1.3) at x 360, base y 760, pill "LSG official" above him (y 300). Arrow → right: building card x 900–1500 drawn as white card with red header "HSG-II office", pill "Postmaster (officiating)". Far right result chip x 1540–1820, y 420–620 (empty until s105).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "Example · उदाहरण" label y 190 and the person icon |
| 1.12 | — | — | "LSG official" pill `pop` |
| 2.68 | — | — | arrow `draw`; HSG-II card `slide` from right |
| 4.92 | — | — | "Postmaster (officiating)" pill `pop` |
| 7.84 | — | — | line under all y 880: "बिना nomination और evidence वाला claim" `words` |
| 11.94 | {zoom 1.05, on HSG card} | — | HSG card header `highlight`; "सीमा: HSG office वाली" `fade` under it |

