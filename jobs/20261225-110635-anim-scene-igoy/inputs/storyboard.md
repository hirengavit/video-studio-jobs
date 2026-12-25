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

## s047
Continues: no
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: how much a claim pays: balance with accrued interest, minus the depositor's outstanding loan principal and interest.
Transition: wipe from right 0.5 s. Framing: wide.
Layout: top strip y 160–300: chapter-title mini: "PART 3 · भाग 3" kicker, "Claim with nomination", motif `passbook` 0.8 at x 1640 with `claim-envelope-black` 0.6 leaning on it. Main: `ledger-card` scale 0.95 (x 200–1625, y 330–1000): line 1 "Balance" , line 2 "+ जुड़ा ब्याज", line 3 "− बकाया loan: principal + ब्याज", total line blank (s048).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip + motif + ledger page shown |
| 1.18 | — | — | `fade` heading on ledger "claim में कितनी रकम?" |
| 4.10 | — | — | line 1 "Balance" `words` |
| 5.66 | — | — | line 2 "+ जुड़ा ब्याज" |
| 8.94 | — | — | line 3 "− बकाया loan" |
| 9.58 | — | — | `fade` "principal + ब्याज" on line 3 |

## s048
Continues: s047
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: that amount = Eligible balance / पात्र शेष राशि; triggered by single depositor's death or all joint depositors' death.
Transition: cut. Framing: wide, push 1.05 on total line, back to 1 at 6.45.
Layout: total line of ledger "= Eligible balance" bold 64 px with "पात्र शेष राशि" 40 px grey. Then ledger's heading area swaps to two chips "Single: depositor की death" · "Joint: सभी depositors की death". Source grey "GSPR 2018, Rule 3(1)(c), Rule 15".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s047 end |
| 0.00 | — | — | `draw` double total rule |
| 1.98 | {zoom 1.05, on total} | — | `type` "Eligible balance" |
| 3.92 | — | — | `fade` "पात्र शेष राशि"; source line fades 4.5 |
| 6.45 | {zoom 1} | — | chip "Single" `pop` |
| 9.47 | — | — | chip "Joint" `pop`; `highlight` "सभी" at 10.49 |

## s049
Continues: no
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: the office's first question: was there a valid nomination at the time of death?
Transition: fade 0.4 s. Framing: wide → push 1.06.
Layout: one big question card centre (x 240–1680, y 260–820): "Death के समय valid nomination था?" 72 px; below two empty outline pills "हाँ" (left) and "नहीं" (right) y 880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with small label "Office सबसे पहले देखता है" |
| 1.80 | {zoom 1.06} | — | question `words` |
| 3.12 | — | — | `highlight` "valid nomination" |
| 4.72 | — | — | pills "हाँ" / "नहीं" `pop` stagger 0.2 |

