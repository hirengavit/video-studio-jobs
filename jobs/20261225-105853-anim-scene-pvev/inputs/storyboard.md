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

## s015
Continues: s014
Section label: PART 1 · NOMINATION
Idea: trustee meaning; then: nominee need not be the spouse — any individual.
Transition: cut. Framing: wide.
Layout: Trustee card gets its meaning "depositor के legal heirs के फ़ायदे के लिए रखता है". Then a sand band across x 100–1820, y 870–970: "Nominee: spouse होना ज़रूरी नहीं → कोई भी individual" with "spouse" struck slate.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | as s014; highlight Trustee card border |
| 1.04 | | — | Trustee meaning words; highlight "legal heirs" 2.82 |
| 5.92 | | — | slide sand band up with "Nominee: spouse होना ज़रूरी" |
| 7.48 | | — | strike "ज़रूरी" in slate, add "नहीं" |
| 8.60 | | — | fade "→ कोई भी individual" (green tick) |

## s016
Continues: no
Section label: PART 1 · NOMINATION
Idea: a company or institution is not an individual nominee; then minor nominee is allowed.
Transition: fade 0.4. Framing: wide.
Layout: sub-shots. #a (0–4.75): two cards side by side x 160–900 and 1020–1760, y 240–900: left "Individual · व्यक्ति" with `person-icons` #adult and a green tick; right "Company / संस्था" with a flat ink office-block outline (drawn), a slate cross, "individual nominee नहीं" struck. #b (4.75–end): key term "Minor nominee" 80 px / "नाबालिग नामित" 44 px at (960 360), `person-icons` #child scale 1.2 at (960 760) with green tick "बन सकता है".
shots: [[0,'#a'],[4.75,'#b']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #a: individual card with tick visible |
| 0.20 | | — | pop company card |
| 2.18 | | — | strike "individual nominee" in slate; slate cross pops 3.38 |
| 4.75 | | — | #b: term "Minor nominee" visible; Hindi fades 5.4 |
| 6.91 | | — | pop child icon |
| 7.81 | | — | green tick + "बन सकता है" fades |

## s017
Continues: s016
Section label: PART 1 · NOMINATION
Idea: with a minor nominee, the depositor appoints another person in Form 10, who receives the money if the nominee is still minor at the death.
Transition: cut. Framing: wide.
Layout: term moves up to y 220 (smaller 60 px); child icon shifts to (620 700); `complaint-form-sheet` scale 0.9 "Form 10" at (1500 560); a second adult (`person-icons` #adult) at (1100 700) labelled "नियुक्त व्यक्ति"; an ink arrow from the form to the adult. Bottom line y 900: "death के समय nominee minor → पैसा नियुक्त व्यक्ति लेगा".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | move term up and child left |
| 1.20 | | — | pop form with "Form 10" header |
| 3.26 | | — | pop adult; draw arrow form → adult; label fades 3.68 |
| 5.86 | | — | bottom line words |
| 8.44 | | — | highlight "पैसा नियुक्त व्यक्ति लेगा" |

