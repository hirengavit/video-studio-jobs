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

## s140
Continues: no
Section label: PART 7 · OFFICE TRANSFER
Idea: Fee ₹100 + tax; the tax is 18% GST; asked in 2021 and 2022 papers. Key fact on a perforated stamp card.
Transition: fade 0.4. Framing: wide, push to 1.05 on "18 percent".
Layout: red perforated stamp card 900×520 centred at (760, 560): "Fee" 48 px pale yellow top, "₹100" 180 px white, "+ लागू tax" 52 px. Right (x 1330–1780): yellow-bordered white card "Tax = 18% GST" (72 px bold) with "GST" Hindi "माल एवं सेवा कर" 36 px under; below, postmark-ring (scale 0.8) "Papers · 2021, 2022".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card with "Fee" shown |
| 0.18 | — | — | "₹100" pop |
| 1.12 | — | — | "+ लागू tax" fade |
| 3.06 | zoom 1.05 on card right, by 4.5 | — | GST card slide from right; text "18% GST" words |
| 4.56 | — | — | Hindi line fade |
| 5.66 | — | — | postmark stamp, "2021" then "2022" (7.36) fade in it |
| 8.9 | back to zoom 1 by 9.8 | — | hold |

## s141
Continues: no
Section label: PART 7 · OFFICE TRANSFER
Idea: the application can be given at two places: the old office or the new one; if new, it forwards the request.
Transition: fade 0.4. Framing: wide.
Layout: `post-office-icon` A at (480, 760) sign "पुराना office" (44 px), B at (1440, 760) sign "नया office"; ink ground y 760. `complaint-form-sheet` scale 0.5 icons appear above each (y 380). Heading y 210: "Application: दो जगह" 56 px. Dashed red arrow B → A at y 560 labelled "request भेजता है".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two offices shown |
| 0.54 | — | — | heading words |
| 2.94 | — | — | form icon pop above A; A pulse |
| 5.44 | — | — | form icon pop above B; B pulse |
| 8.38 | — | — | B highlight (yellow soft band behind sign) |
| 9.88 | — | — | dashed arrow draw B→A dur 1.2; label fade 11.0 |

## s142
Continues: no
Section label: PART 7 · OFFICE TRANSFER
Idea: Form 5 holds 3 specimen signatures with the Postmaster's or Manager's countersign.
Transition: cut. Framing: medium, push 1→1.04.
Layout: `complaint-form-sheet` scale 1.7 at (640, 1000 base), header "GSPR Form 5"; on its fields three ink signature scribbles (drawn) labelled 1, 2, 3; `icon-sign-pen` scale 1.2 at (1080, 900). Right column x 1220–1800: "3 specimen signatures" 64 px bold, "3 नमूना हस्ताक्षर" 40 px grey; then "+ Postmaster / Manager का countersign" 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 | — | form shown |
| 2.66 | — | — | signatures write stagger 0.35; "3 specimen signatures" words |
| 3.20 | — | — | Hindi fade |
| 5.22 | — | — | sign-pen pop; countersign line fade |
| 7.02 | zoom 1.04 by 8.5 | — | underline "countersign" |

