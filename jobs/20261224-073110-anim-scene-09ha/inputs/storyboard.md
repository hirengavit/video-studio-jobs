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

## s027
Continues: no
Section label: PART 2 · CHANGING NOMINATION
Idea: changing a nomination = a fresh GSPR Form 10, given with the passbook, at the Accounts Office, before maturity.
Transition: wipe from right 0.5 s. Framing: wide, still.
Component: chapter-title, moulded: kicker "PART 2 · भाग 2", title "Changing nomination" / "नामांकन बदलना" left (x 120–1000); the stamp window replaced by the motif: `passbook` (scale 1.4, x 1380, base y 760) with `nomination-slip` clipped on its top edge and a yellow pen tick on the slip. Lower band y 820–960: three chips in a row "GSPR Form 10 + passbook" · "Accounts Office" · "maturity से पहले".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, passbook + slip already on |
| 0.58 | — | — | `draw` yellow tick on the slip ("बदलना") |
| 2.54 | — | — | `pop` chip 1 "GSPR Form 10" (Inter bold), Hindi "नया form" fades 0.5 s later |
| 4.28 | — | — | `fade` "+ passbook" inside chip 1 |
| 6.18 | — | — | `pop` chip 2 "Accounts Office" |
| 7.32 | — | — | `pop` chip 3 "maturity से पहले" |

## s028
Continues: no
Section label: PART 2 · CHANGING NOMINATION
Idea: one form for all three: make, change, cancel = Form 10; what the form records.
Transition: fade 0.4 s. Framing: wide.
Layout: left, `complaint-form-sheet` scale 1.5 (x 180–720, y 200–920), header writes "GSPR Form 10". Right (x 840–1800): three verb pills stacked y 230/350/470 ("करना", "बदलना", "cancel करना") joined by a bracket to "Form 10" on the form. Below y 620–940: a white card "Form में" with three rows: खाता · scheme · नए nominees की details.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form with "GSPR Form 10" header shown |
| 0.52 | — | — | `pop` pill "cancel करना" at y 470 |
| 3.40 | — | — | `pop` pills "करना", "बदलना" (stagger 0.6) |
| 5.90 | — | — | `draw` bracket from three pills to the form; `pulse` form header at 6.56 |
| 7.94 | — | — | `fade` card "Form में" |
| 8.50 | — | — | row "खाता" `words`; `highlight` form field-1 |
| 9.50 | — | — | row "scheme"; highlight field-2 |
| 11.58 | — | — | row "नए nominees की details"; highlight field-3 |

## s029
Continues: s028
Section label: PART 2 · CHANGING NOMINATION
Idea: the form also says whether this replaces an old nomination; if so, the old one's registration number and date.
Transition: cut. Framing: wide, push 5% toward the card at the end, returns by cut (s030 is fresh).
Layout: same as s028; the "Form में" card gains two more rows (y 800, 870 → card grows down to y 980), rows fade earlier items to grey.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s028's screen as it ended |
| 0.58 | — | — | earlier rows `color` to #6f6a63 |
| 1.48 | — | — | `pop` row 4 "पुराने की जगह? हाँ / नहीं"; highlight field-4 |
| 6.76 | {zoom 1.05, on card} | — | `pop` row 5 "पुराना registration number + तारीख" |
| 7.46 | — | — | `highlight` "registration number" |
| 9.12 | — | — | `highlight` "तारीख"; field-5 highlights |

