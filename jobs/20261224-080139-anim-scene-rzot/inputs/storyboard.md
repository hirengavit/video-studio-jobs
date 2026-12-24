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

## s005
Continues: no
Section label: BIG PICTURE
Idea: facility of one scheme ≠ automatically another; then the whole picture in two lines: Nomination says who, deceased claim pays.
Transition: fade 0.4. Framing: wide.
Layout: sub-shots. #a (0–3.94): two `passbook`s scale 1.2 at (640 560) "Scheme A" and (1280 560) "Scheme B", a green tick label "सुविधा" on A, a slate dashed arrow A→B with slate cross and "अपने-आप लागू नहीं". #b (3.94–end): heading "पूरी तस्वीर" 56 px red (960 220); two big rows x 160–1760: row 1 y 360–560 "Nomination/नामांकन" red card left + "depositor के बाद पैसा किसे मिलेगा" right; row 2 y 620–820 "Deceased claim/मृत जमाकर्ता का दावा" + "वो पैसा दिलाता है" with `claim-envelope-black` icon scale 0.5.
shots: [[0,'#a'],[3.94,'#b']]
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | #a: both passbooks and tick on A visible |
| 1.40 | | — | draw slate arrow A→B |
| 2.56 | | — | pop slate cross + "अपने-आप लागू नहीं" |
| 3.94 | | — | #b: heading on screen |
| 6.00 | | — | slide row 1 term; Hindi 6.5; meaning words 7.66 |
| 10.56 | | — | slide row 2 term + envelope; meaning 11.86 |

## s006
Continues: s005
Section label: BIG PICTURE
Idea: rest of the picture: Transfer moves it, Pledge makes it security, Closure ends it.
Transition: cut. Framing: wide.
Layout: the #b rows from s005 move up and tighten (rows now y 200–320 and 340–460, 44 px meanings, dimmed slightly). Three new rows y 500–620, 660–780, 820–940: Transfer/अंतरण + "दूसरे office या दूसरे holder तक" with a tiny `post-office-icon` scale 0.3; Pledge/गिरवी + "security बनाता है" with `padlock-icon` 0.4; Closure/खाता बंद + "खत्म करता है" with `passbook` 0.3 and a slate band. Five rows total.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | move rows 1–2 up (soft); slide Transfer term |
| 0.88 | | — | Transfer meaning words; office icon pops 1.54 |
| 4.32 | | — | slide Pledge row; padlock pops 5.30 |
| 7.18 | | — | slide Closure row; meaning 8.06 |

## s007
Continues: no
Section label: BIG PICTURE
Idea: the lecture map: 11 parts in 5 groups, all on screen; group 1 highlighted.
Transition: fade 0.4. Framing: wide.
Layout: five columns x 100–1820 (each 320 wide, 24 gap), y 200–960. Each column: red header card with group name (Nomination · Deceased claims · Loss and fraud · Transfer · Pledge, passbook, closure; Hindi below 34 px), then white item cards with red number badge: 1 Nomination: कौन, कितने, किस form में · 2 बदलना, cancel, record | 3 Nomination वाला claim · 4 बिना nomination claim · 5 Sanction सीमा, settlement | 6 Loss और fraud claims | 7 Office से office · 8 दूसरे holder को, death के बाद | 9 Pledge · 10 Passbook, duplicate · 11 Closure और मेल. Items 36 px, wrap to 2 lines.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | title "11 हिस्से · 5 groups" 48 px at top (960 170) and the column headers already in |
| 0.94 | | — | items fade in column by column (stagger 0.25) |
| 2.96 | | — | pulse the five headers (stagger 0.12) |
| 4.24 | push 1.06 on column 1 | — | highlight column 1 header (yellow) |
| 5.78 | | — | highlight item 1; 6.52 item 2 (cancel words 7.78) |

