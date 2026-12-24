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

## s084
Continues: s083
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: who attests: 13 and 14 by Oath Commissioner or Notary; 15 carries heirs' and sureties' undertaking.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | all three rows on |
| 0.00 | | — | small amber brace joining papers 1–2 `draw` |
| 2.20 | | — | footnote part 1 "13, 14: Oath Commissioner या Notary Public" `fade` (y 985) |
| 5.06 | | — | red ink seal stamped on papers 1 and 2 (`stamp`, stagger 0.2) |
| 6.74 | | — | footnote part 2 " · 15: heirs + sureties" `fade` |
| 8.78 | | — | two small signature scribbles on paper 3's sign line `draw` |

## s085
Continues: s084
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: Form 15 also notarised; above ₹5,00,000 this easy route is shut — one of the four legal documents needed.
Sub-shots: `#forms3` 0.00 → `#above` 2.74.
Layout (#above): left: big amount "₹5,00,000 से ऊपर" (Inter bold 80, slate, x 140, y 380); under it route-2 pill "आसान रास्ता" with slate strike; right: white card x 1000–1800, y 220–940 "चार legal documents में से एक" with four compact rows (Probate · Letters of administration · Succession certificate · Legal heir certificate), 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | footnote "+ notary" `fade` at 0.60 |
| 2.74 | | — | shot → #above: amount on |
| 5.98 | | — | pill "आसान रास्ता" `pop`; `strike` + slate cross at 7.01 |
| 7.74 | | — | right card `pop`; four rows `fade` stagger 0.15 at 8.43 |

## s086
Continues: s085
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: plus the usual four papers; then the exact boundary — ₹5,00,000 is inside.
Sub-shots: `#above` 0.00 → `#boundary` 6.61.
Layout (#above add): a chip row under the left side, y 760: "Claim form · Original document · Death certificate · Identity proof" as 4 sand chips (2×2, 44 px).
Layout (#boundary): a horizontal ink number line x 160–1760 at y 560 with a red vertical boundary mark at x 960 labelled "सीमा"; left green card x 240–900, y 640–860; right slate card x 1020–1680, y 640–860.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | chip 1 `pop`; chips 2–4 at 1.53, 3.39, 4.83 |
| 6.61 | | — | shot → #boundary: line and mark `draw` (0.8) |
| 9.77 | | — | green card "₹5,00,000 ✓" `pop`; "अंदर" fades at 11.09 |

