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

## s192
Continues: no
Section label: PART 10 · PASSBOOKS
Idea: Office's five checks: 1 all joint holders sign; 2 match signature with Finacle specimen.
Transition: fade 0.4 s. Framing: wide.
Component: step-list — five rows, no closing chip, Hindi rows.
Layout: title "Office की पाँच जाँचें" y 210. Card left x 160–1180, y 270–990, five rows 140 px: 1 सभी joint holders के signature · 2 Signature Finacle specimen से मिलाना · 3 Register of Undeliverable Passbooks देखना · 4 SO दर्ज करके HO को recommend · 5 Duplicate: इस साल के लेन-देन, initials, लाल "Duplicate". Right illustration panel x 1240–1760: `person-icons` #group scale 0.6 (row 1).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, card with five number badges on |
| 1.18 | — | — | `pulse` badges |
| 2.46 | — | — | row 1 fades; group icon pops right |
| 6.54 | — | — | green tick on row 1 |
| 7.38 | — | — | row 2 fades; `icon-sign-pen` replaces group (group `out`, pen pops) |
| 10.08 | — | — | highlight words "Finacle specimen" |

## s193
Continues: s192
Section label: PART 10 · PASSBOOKS
Idea: Check 3: Register of Undeliverable Passbooks; the "lost" passbook may be resting in the office's register.
Transition: cut. Framing: wide.
Layout: right panel: `register-book` scale 0.8 at (1500, 960 base), spine label "RUP"; key term over it "Register of Undeliverable Passbooks" (bold 44 px) / "अवितरित पासबुकों का रजिस्टर" (36 px grey), y 330–420.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 held; pen `out` |
| 0.44 | — | — | row 3 fades; register-book pops; term fades |
| 2.72 | — | — | Hindi translation fades |
| 6.10 | — | — | small `passbook` scale 0.35 slides out of the register's top edge (place on #register top) |
| 9.52 | — | — | Caveat amber note "आराम कर रही!" beside it |

## s194
Continues: s193
Section label: PART 10 · PASSBOOKS
Idea: Check 4: SO records it and recommends to HO; check 5: duplicate shows this year's transactions with Postmaster's initials and "Duplicate" in red ink.
Transition: cut. Framing: wide.
Layout: right panel: register `out`; `posb-passbook` scale 0.85 at (1500, 860) with red Caveat "Duplicate" across the right page.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 held |
| 0.72 | — | — | row 4 fades |
| 4.74 | — | — | row 5 fades; register out, open passbook pops |
| 7.40 | — | — | ink rows on the left page draw ("लेन-देन") |
| 8.72 | — | — | Caveat "initials" scribble in ink |
| 11.48 | — | — | "Duplicate" `write`s in red; green tick row 5 |

