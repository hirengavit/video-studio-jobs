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

## s068
Continues: no
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: part opener — the passbook with the black-edged claim envelope, but no nomination slip.
Transition: wipe from right, 0.5 s. Framing: wide, still.
Component: chapter-title — kicker "PART 4 · भाग 4", English title "Claim without Nomination", Hindi "बिना nomination वाला deceased claim" (yellow underline), dots "भाग 4 / 11"; the stamp window holds `passbook` (scale 0.7) with `claim-envelope-black` (0.5) leaning on its right; stamp value "04".
Layout: title block x 140–1000, y 300–760; stamp x 1180–1720, y 220–900.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | title block, stamp and passbook already on |
| 0.00 | | — | `fade` Hindi title; `underline` it (dur 0.5) |
| 1.12 | | — | small slate dashed outline where the slip would clip, `draw`, slate cross `pop` (no slip) |
| 2.14 | | — | `fade` grey line "office पहले देखता है…" under the title (y 820) |

## s069
Continues: no
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: claimant's basis decides the route — two roads.
Transition: cut. Framing: wide, still.
Layout: top question line "claimant किस आधार पर माँग रहा है?" (52 px, y 220, centred). A fork drawn from a start dot (960, 330) into two big cards: left card x 120–900, y 420–940 (red header "रास्ता 1"), right card x 1020–1800, y 420–940 (sand header "रास्ता 2").

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | question line `words` (gap 0.1) |
| 3.34 | | — | fork path `draw` (dur 0.8) |
| 4.90 | | — | left card `pop`; its header "रास्ता 1" |
| 5.58 | | — | left body "Legal evidence" (Inter bold 64) + "कानूनी सबूत के साथ" (44 grey) `fade` |
| 8.14 | | — | right card `pop`; header "रास्ता 2" |
| 8.94 | | — | right body "कानूनी सबूत के बिना" `fade` |
| 10.72 | | — | yellow chip "एक तय रकम तक" `pop` under it (y 760) |

## s070
Continues: s069
Section label: PART 4 · CLAIM WITHOUT NOMINATION
Idea: route 2 is officer's discretion; then the four kinds of legal evidence on a document card.
Transition: cut. Framing: wide.
Sub-shots: `#roads` (s069 layout) 0.00 → `#evidence` 1.92.
Layout (#evidence): white document card x 140–1780, y 170–980, header "Legal evidence · कानूनी सबूत" (Inter bold 56 + Hindi 40) at y 240; four numbered Georgia rows at y 380, 520, 660, 800 (48 px), source "GSPR 2018, Rule 15(6), as substituted w.e.f. 6 July 2023" grey 32 px at y 940. Red count badge "4" top-right of the card.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | (#roads) chip "officer के विवेक से" `pop` under "एक तय रकम तक" |
| 1.92 | | — | shot → #evidence: card and header on, rows still hidden |
| 4.88 | | — | badge "4" `stamp` |
| 6.98 | | — | row 1 "1 · Probate of the will" `reveal`; Hindi "वसीयत का probate" 40 px grey `fade` 0.5 s later |

