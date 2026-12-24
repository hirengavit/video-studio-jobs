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

## s090
Continues: s089
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: both cases; probate or legal heir certificate are not enough here; plus the usual papers.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | both pills `pulse` together; "दोनों में" fades between them |
| 1.23 | | — | slate chip "Probate" `pop` left of the office header area (x 160, y 300) |
| 2.00 | | — | slate chip "Legal heir certificate" `pop` below it |
| 3.91 | | — | `strike` both chips + slate cross; "यहाँ काफ़ी नहीं" grey `fade` |
| 5.39 | | — | bottom chip row y 940: Claim form · Original document · Death certificate · Identity proof, `fade` at 6.41, 7.53, 9.12, 10.53 |

## s091
Continues: no
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: exam trap — a small claim after a dispute still can't be paid on Forms 13–15.
Transition: fade 0.4 s. Framing: wide, push 1.00 → 1.04 at 7.23, back by the cut.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल" with line "छोटा claim + dispute"; left card (yellow border, the trap): "Form 13, 14, 15 से भुगतान" — struck slate with a slate cross; right card: "Succession certificate · उत्तराधिकार प्रमाणपत्र" with green tick; stamps "13-15" and "SC". Drop the remember bar's English; Hindi bar "Dispute के बाद: सिर्फ court का certificate".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | banner on |
| 1.47 | | — | banner line `words` |
| 3.95 | | — | left card `pop` |
| 7.59 | zoom 1.04 | — | `strike` left card text (slate) + slate cross `stamp` |
| 7.90 | | — | right card `pop`, green tick `draw`; remember bar `fade` at 8.2 |

## s092
Continues: no
Section label: RECAP
Idea: recap of Parts 3–4 on the envelope card.
Transition: wipe from right, 0.5 s. Framing: wide, still.
Component: recap-card — title "Part 3 और 4", seal "5"; five rows (Hindi 36 px, card x 260–1660, y 170–1000, rows 150 px): Form 11 / "Claim form" pill · Shares ratio / "लिखे हिस्से" pill · 6 months / "death के बाद" pill · ₹5,00,000 / "बिना evidence तक" pill · Succession certificate / "dispute पर" pill. Rows are visible from the start in grey; each turns ink and ticks green on its word.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | envelope card with flap "RECAP · दोहराव" and grey rows on |
| 5.38 | | — | row 1 `color` to ink |
| 7.26 | | — | row 1 pill `pop`; green tick `draw` at 9.08 |

