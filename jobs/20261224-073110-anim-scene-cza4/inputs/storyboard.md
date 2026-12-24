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

## s033
Continues: s032
Section label: PART 2 · CHANGING NOMINATION
Idea: illiterate depositor's thumb impression is attested by 2 witnesses; literate needs none; this 2-witness rule is only for nomination.
Transition: cut. Framing: wide.
Layout: replaces #q content in place: two columns y 220–800. Left "अनपढ़ depositor": drawn thumbprint (ink swirl) + two `person-icons` #adult at scale 0.7 labelled "2 witnesses". Right "पढ़े-लिखे depositor": signature line + "witness नहीं". Bottom stamp-edge band y 860–980: "2 witnesses = सिर्फ nomination".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left heading "अनपढ़ depositor" shown |
| 0.82 | — | — | `draw` thumbprint |
| 2.10 | — | — | `pop` two witness figures (stagger 0.25), label "2 witnesses" |
| 2.82 | — | — | `fade` "attest" tag |
| 4.50 | — | — | `fade` right column heading + signature line |
| 6.98 | — | — | `pop` "witness नहीं" with a slate cross |
| 8.62 | — | — | `reveal` bottom band; `underline` "सिर्फ nomination" at 10.32 |

## s034
Continues: no
Section label: PART 2 · CHANGING NOMINATION
Idea: deceased-claim documents/witnesses are a separate matter — don't mix; then: when does nomination cancel by itself?
Transition: fade 0.4 s. Framing: wide.
Layout: two boxes y 240–700: left "Nomination · 2 witnesses" (white), right "Deceased claim · documents, witnesses" (with `claim-envelope-black` scale 0.8). A thick slate "≠" between (x 960). Bottom y 800–960: red heading "Nomination अपने-आप cancel कब?".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left box shown |
| 0.54 | — | — | `slide` right box from right |
| 2.46 | — | — | `draw` "≠" |
| 4.62 | — | — | `pulse` "≠" ("मत मिलाइए") |
| 5.99 | — | — | `words` bottom heading |
| 7.91 | — | — | `highlight` "cancel" |

## s035
Continues: no
Section label: PART 2 · CHANGING NOMINATION
Idea: two situations that cancel a nomination automatically.
Transition: cut. Framing: wide.
Layout: heading y 200 "दो हालात" (red 64 px). Two tall cards x 140–900 / 1020–1780, y 300–900, red number badges "1", "2". Card 1: three `person-icons` #group with slate strike; "सारे nominees की death". Card 2: `passbook` scale 0.9 + `padlock-icon` scale 0.7; "security के तौर पर transfer".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + both empty card outlines with badges |
| 1.08 | — | — | card 1 group icon `fade` |
| 3.42 | — | — | `strike` group icon (slate); text "सारे nominees की death" `words` |
| 4.60 | — | — | card 2 passbook `pop` |
| 5.90 | — | — | `pop` padlock-icon on passbook |
| 7.38 | — | — | text "security के तौर पर transfer" `words` |

