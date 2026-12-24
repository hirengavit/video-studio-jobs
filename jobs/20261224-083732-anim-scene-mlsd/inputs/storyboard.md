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

## s219
Continues: no
Section label: PART 11 · CLOSURE
Idea: duplicate passbook or office transfer does not close an account; then all procedures on screen. Transition: fade 0.4.
Layout: shot #notclose: `passbook` (scale 1.4) centre x 960, base y 820, open state kept (no slate band); left chip "Duplicate passbook" (red Caveat "Duplicate"), right chip "Office transfer" with a small arrow; slate line "≠ खाता बंद". At 6.38 shot #changes: "What changes" card x 120–1800, y 200–1000, seven rows ~105 tall, two columns: procedure (English bold + Hindi) → what changes (Hindi): Nomination → depositor के बाद किसे मिलेगा · Deceased claim → भुगतान या खाता चलना · Office transfer → office बदलता · Holder transfer → मालिक बदलता · Pledge → खाता security बनता · Duplicate → document बदलता · Closure → खाता खत्म.
Sub-shots: #notclose 0, #changes 6.38.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | passbook shown |
| 1.20 | — | — | chip "Duplicate passbook" pops left |
| 3.06 | — | — | chip "Office transfer" pops right |
| 4.32 | — | — | "खाता बंद" text fades under passbook; strike + slate cross at 5.12 ("नहीं") |
| 6.38 | — | — | shot #changes: card + header "क्या बदलता है?" pop |
| 7.12 | — | — | all seven rows fade in together (stagger 0.08) |

## s220
Continues: s219
Section label: PART 11 · CLOSURE
Idea: seven procedures, each changes one thing; example office vs holder transfer. Transition: cut.
Layout: same card.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | seven rows held |
| 0.44 | — | — | row numbers 1–7 pulse lightly, stagger 0.1 |
| 3.00 | — | — | arrows column colour → #9e1b1b |
| 4.50 | — | — | highlight row 3 "Office transfer → office बदलता" |
| 5.88 | — | — | underline words "office" in right column |
| 7.60 | — | — | highlight row 4 "Holder transfer → मालिक बदलता" |
| 8.72 | — | — | underline words "मालिक" |

## s221
Continues: s220
Section label: PART 11 · CLOSURE
Idea: first ask what changes, then pick the form; then the nine SB Orders table. Transition: cut.
Layout: on #changes a cream band at top (y 200–270 inside card header) "पहले: क्या बदल रहा है? → फिर form और प्रक्रिया". At 5.49 shot #orders: SB Orders table x 120–1800, y 190–1000, 9 rows × 86 px, left column order number bold Inter 44 px, right column Hindi/English 36 px: 05/2019 · no-nomination, no-evidence claims की powers और time lines | 30/2020 · duplicate KVP और NSC certificates | 31/2020 · deceased claims में witnesses की हाज़िरी | 36/2020 · deceased-claim sanction सीमाएँ (6 Nov 2020) | 37/2020 · accounts transfer की नई प्रक्रिया | 12/2021 · Joint B accounts | 22/2021 · duplicate NSC, KVP के sureties के solvency certificates | 35/2021 · किसी भी CBS office से नई passbook, guardian और joint depositor बदलना | 01/2023 · deceased claims का जल्दी निपटान (9 Jan 2023).
Sub-shots: #changes 0, #orders 5.49.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | card held; band pops, "पहले: क्या बदल रहा है?" types |
| 2.68 | — | — | "→ फिर form और प्रक्रिया" fades |
| 5.49 | — | — | shot #orders: table frame + header "SB Orders · 9" pop |
| 6.49 | — | — | nine rows slide up, stagger 0.1 |

