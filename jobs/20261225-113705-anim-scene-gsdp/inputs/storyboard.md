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

## s197
Continues: no
Section label: PART 10 · PASSBOOKS
Idea: A certificate issued before the 2018 rules that is lost, stolen, damaged or mutilated is replaced by a passbook.
Transition: fade 0.4 s. Framing: wide.
Photo: nsc-certificate-paper — cut-out, white border, 2° tilt, left (x 180–760, y 300–900), credit; fallback `security-certificate` scale 1.1.
Layout: postmark-ring scale 0.7 at (820, 300) "2018 से पहले". Four slate chips in a column centre (x 860–1160, y 420–840): खोया · चोरी · बिगड़ा · कटा-फटा. Arrow → `passbook` scale 1.3 at (1520, 900).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo on |
| 0.52 | — | — | postmark `stamp`s "2018 से पहले" |
| 3.26 | — | — | chip "खोया" pops |
| 4.41 | — | — | "चोरी" pops |
| 5.64 | — | — | "बिगड़ा" pops |
| 7.39 | — | — | "कटा-फटा" pops |
| 8.43 | — | — | arrow draws; passbook pops |

## s198
Continues: no
Section label: PART 10 · PASSBOOKS
Idea: Depositor gives application, fee and indemnity bond; a mutilated certificate is surrendered. But if today's passbook is lost…
Transition: cut. Framing: wide.
Layout: three items in a row on an ink ground line y 900: `complaint-form-sheet` scale 0.9 (x 360) header "Application"; rupee fee chip (x 820, y 700); `indemnity-agreement-paper` scale 0.85 (x 1220) title band "Bond of indemnity", Hindi "क्षतिपूर्ति बंधपत्र" grey under it. Right: `security-certificate` scale 0.5 (x 1620) with slate torn-edge line, label "जमा".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Depositor देता है" (y 220) on |
| 0.68 | — | — | form pops |
| 1.82 | — | — | fee chip pops |
| 2.60 | — | — | indemnity paper pops; Hindi fades at 3.3 |
| 5.00 | — | — | certificate slides in, "जमा" label |
| 7.80 | — | — | grey Caveat "पर आज की passbook?" at top right (x 1300, y 220) |

## s199
Continues: no
Section label: PART 10 · PASSBOOKS
Idea: Today's lost passbook costs ₹50 duplicate; an NSC or KVP passbook doesn't fall in the ₹10 category.
Transition: fade 0.4 s. Framing: wide.
Layout: two cards x 160–900 and 1020–1760, y 260–900. Left green-edged: `passbook` scale 0.9 + "Duplicate passbook" + "₹50" bold 96 px. Right: "₹10 category" heading, NSC / KVP passbook chips, slate cross.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card with passbook on |
| 1.32 | — | — | "₹50" pops, green tick |
| 3.16 | — | — | right card slides in, chip "NSC / KVP passbook" |
| 6.50 | — | — | "₹10 category" fades |
| 8.20 | — | — | slate `strike` on "₹10 category", slate cross draws |
| 9.45 | — | — | hold |

