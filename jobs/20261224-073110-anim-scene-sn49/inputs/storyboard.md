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

## s031
Continues: no
Section label: PART 2 · CHANGING NOMINATION
Idea: both the account record and the passbook must show the nomination's registration number and date; then the setup for a fine distinction.
Transition: fade 0.4 s. Framing: wide.
Layout: two cards side by side y 220–760: left white card "Account record" (drawn ledger lines), right `posb-passbook` scale 1.2 (x 1050–1770). On each, a yellow-band line "Reg. No. · तारीख". Bottom band y 840–960 (envelope #f3ead6): "एक बारीक फर्क".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card "Account record" shown |
| 1.42 | — | — | `slide` passbook from right |
| 3.90 | — | — | `pop` "Reg. No." lines on both cards (stagger 0.3) |
| 5.56 | — | — | `fade` "· तारीख" on both |
| 7.22 | — | — | `reveal` bottom band "एक बारीक फर्क" |
| 9.08 | — | — | `fade` small grey line in band: "Depositor की request…" |

## s032
Continues: no
Section label: PART 2 · CHANGING NOMINATION
Idea: request ≠ recorded nomination; only what is recorded on the account counts. Then a question: when is a witness needed?
Transition: cut. Framing: wide.
Shots: [0, '#cmp'], [6.97, '#q'].
#cmp: two cards x 140–900 and 1020–1780, y 240–820: left "Depositor की request" (envelope colour, `authority-letter` scale 0.8 inside), right "खाते पर दर्ज nomination" (white, `register-book` scale 0.6). Verdict line y 900: "गिना वही, जो खाते पर दर्ज".
#q: big question card centre (x 260–1660, y 300–780): "Witness कब चाहिए?" 80 px, then "अनपढ़ depositor" line.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown |
| 1.12 | — | — | `pop` right card |
| 3.18 | — | — | left card `color` to grey; green tick `draw` on right card |
| 3.54 | — | — | `words` verdict line; `highlight` "खाते पर दर्ज" at 5.78 |
| 6.97 | — | — | shot #q: question shown |
| 8.45 | — | — | `fade` "अनपढ़ depositor nomination करे या बदले" 48 px |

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

