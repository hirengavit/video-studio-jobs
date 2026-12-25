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

## s144
Continues: no
Section label: PART 7 · OFFICE TRANSFER
Idea: the 7 transfer papers on screen, all rows, bracketed "Record" (1–6) and "Balance" (7). Held over s144–s145.
Transition: cut. Framing: wide.
Layout: white document card x 120–1500, y 160–1000; heading "पुराना office भेजता है" 48 px red. Rows (40 px Inter, Hindi none needed; terms English): 1 Account Opening Form, or certificate of non-availability (GSPR Form 16) · 2 Specimen signatures · 3 Nomination particulars · 4 Identity documents · 5 Updated account statement or ledger · 6 Certified copy of savings certificate, where applicable · 7 Pay order or demand draft in favour of the transferee Accounts Office (rows 100 px apart from y 270). Right x 1540–1800: brace over rows 1–6 "Record · पूरा record", brace over row 7 "Balance".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading + rows 1–7 shown (list stays readable for both scenes) |
| 1.52 | — | — | rows pulse stagger 0.1 (list on screen) |
| 3.40 | — | — | brace "Record" draw; label fade |
| 4.94 | — | — | brace "Balance" draw; label fade |
| 6.52 | — | — | highlight row 7 "Pay order or demand draft" |

## s145
Continues: s144
Section label: PART 7 · OFFICE TRANSFER
Idea: the draft is made in favour of the new Accounts Office, not the depositor; if the Account Opening Form isn't found, the old office checks its details.
Transition: cut. Framing: wide, then push on row 1.
Layout: same card. Small slate side note x 1540–1800 y 860: "depositor के नाम ✗" (slate strike).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list, braces shown; row 7 highlighted |
| 0.56 | — | — | side note fade, strike on "depositor के नाम" at 2.06 |
| 2.82 | — | — | highlight row 7 words "in favour of the transferee Accounts Office" (deeper amber) |
| 5.55 | zoom 1.06 on row 1, by 6.6 | — | highlight row 1 "Account Opening Form" |
| 7.75 | — | — | underline "certificate of non-availability (GSPR Form 16)" |
| 11.5 | holds zoom 1.06 | — | next scene is a fresh card (fade), so zoom ends here |

## s146
Continues: no
Section label: PART 7 · OFFICE TRANSFER
Idea: GSPR Form 16 card with all 8 rows (holder to nominees); then the new office takes ID documents.
Transition: fade 0.4. Framing: wide.
Layout: left: `complaint-form-sheet` scale 1.4 at (420, 980 base) header "GSPR Form 16". Right white card x 760–1800, y 170–1000: title "GSPR Form 16" 60 px + "from 6 July 2023" grey; 8 rows in two columns (44 px): Holder · Joint holders · Address · Scheme | Account number · Opening date · Extensions · Nominees. Source grey at bottom: "GSPR 2018, Form 16, from 6 July 2023".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form sheet shown |
| 0.38 | — | — | card fade with title |
| 2.84 | — | — | 8 rows fade stagger 0.15 (all readable by 4.2) |
| 3.32 | — | — | highlight "Holder" |
| 3.98 | — | — | highlight "Nominees" |
| 8.02 | — | — | source line fade |
| 10.74 | — | — | small ID-card chip "पहचान के documents" pops under form (y 1000 area, x 420, 40 px) |

