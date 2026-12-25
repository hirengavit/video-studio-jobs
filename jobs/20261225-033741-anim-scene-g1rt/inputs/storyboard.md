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

## s183
Continues: s182
Section label: PART 9 · PLEDGE
Idea: Then a fresh nomination. Next point: a blind or physically unable depositor can also pledge.
Transition: cut. Sub-shots: `#steps` 0.00, `#blind` 3.35.
Layout #blind: title "Blind / physically unable depositor" (English bold 60 px, y 240) with Hindi "खुद खाता न चला पाने वाला" grey 40 px beneath. Left `person-icons` #adult scale 1.7 at (500, 940); right: three-row card x 900–1760, y 400–940 (filled in s184).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #steps: row 6 highlighted |
| 1.00 | — | — | green tick on "नया nomination" |
| 3.35 | cut | — | #blind: title, adult icon, empty card frame on |
| 3.85 | — | — | Hindi line fades in |
| 9.09 | — | — | `padlock-icon` scale 0.5 pops beside the adult ("भी pledge") |

## s184
Continues: s183
Section label: PART 9 · PLEDGE
Idea: Through a literate person with written authority stating its limits, plus that person's attested specimen signature and photo.
Transition: cut. Framing: wide.
Layout #blind card rows (Hindi 44 px, 160 px each): 1 पढ़ा-लिखा व्यक्ति, लिखित authority · 2 Authority में उसकी हद · 3 Attested specimen signature + photo. Second `person-icons` #adult scale 1.2 at (720, 940) beside the depositor (the literate person).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #blind held |
| 1.40 | — | — | second figure slides in from left beside the depositor |
| 4.28 | — | — | row 1 fades in |
| 6.44 | — | — | row 2 fades; `highlight` words "हद" |
| 10.68 | — | — | row 3 "Attested specimen signature" fades |

## s185
Continues: s184
Section label: PART 9 · PLEDGE
Idea: (The first words finish s184's row 3, so this scene opens on s184's layout as sub-shot `#blind` 0.00, then `#closure` 2.13.) Pledge is not premature closure; in NSC/KVP a Gazetted Officer pledgee may close prematurely on forfeiture.
Transition: cut. Sub-shots: `#blind` 0.00 (s184's layout with row 3 "+ photo" completing), `#closure` 2.13. Framing: wide.
Layout: top card x 160–1760, y 200–520: `passbook` scale 0.8 with padlock at left (x 380); text "Pledge ≠ premature closure" (English bold 60 px) and Hindi "security बनाने से खाता बंद नहीं होता" (44 px). Bottom card x 160–1760, y 580–990: `security-certificate` scale 0.6 with "NSC · KVP" in its band at left (x 420); right text: "Gazetted Officer pledgee" bold 52, "forfeiture पर premature closure" 44 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #blind: s184's card; row 3 "+ photo" fades at 1.14 |
| 2.13 | cut | — | #closure: top card with passbook + padlock on |
| 2.35 | — | — | "Pledge ≠ premature closure" types |
| 5.09 | — | — | Hindi line fades; green tick by passbook (still open) |
| 8.23 | — | — | bottom card slides up with NSC·KVP certificate |
| 10.17 | — | — | "Gazetted Officer pledgee" fades |
| 12.15 | push 1.04 on bottom card | — | "forfeiture पर premature closure" fades, highlight on "forfeiture" |
| 15.0 | return to 1 | — | hold |

