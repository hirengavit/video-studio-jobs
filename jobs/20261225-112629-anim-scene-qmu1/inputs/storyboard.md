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

## s151
Continues: s150
Section label: PART 8 · CHANGE OF HOLDER
Idea: new holder must meet scheme eligibility; a mere name-change request can't hand over the account.
Transition: cut. Framing: wide.
Layout: grid stays, its text dims to grey; a white overlay card (yellow border, soft shadow) x 260–1660, y 380–720 sits over the dimmed grid: line 1 "नए holder को scheme की पात्रता भी" with a green tick; line 2 "सिर्फ नाम बदलने की request" with slate strike + slate cross (48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four cards shown |
| 0.38 | — | — | cards color #6f6a63 (fade 0.4) ; overlay card pop |
| 1.62 | — | — | "नए holder को scheme की पात्रता भी" words; green tick draw 3.3 |
| 4.42 | — | — | line 2 "सिर्फ नाम बदलने की request" words |
| 7.62 | — | — | strike line 2; slate cross pop |

## s152
Continues: no
Section label: PART 8 · CHANGE OF HOLDER
Idea: continuation after death: not every account closes at death; after a valid, sanctioned claim some accounts continue in entitled people's names.
Transition: fade 0.4. Framing: wide.
Layout: heading y 210 "Death के बाद खाता चलाना" 60 px red. Centre: `passbook` scale 1.3 at (760, 820 base) with `claim-envelope-black` 0.8 leaning at its left. Right x 1180–1800: line "हर खाता तुरंत बंद नहीं" 48 px (slate cross on "बंद" via strike words "तुरंत बंद"), then three steps chain "Claim मान्य → sanction → हक़दार के नाम चलता" (44 px, arrows).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + passbook with envelope shown |
| 2.38 | — | — | "हर खाता तुरंत बंद नहीं" words; strike words "तुरंत बंद" at 4.32 |
| 5.38 | — | — | "Claim मान्य" fade |
| 6.32 | — | — | arrow draw + "sanction" fade |
| 7.82 | — | — | arrow + "हक़दार के नाम चलता" fade; highlight 9.39 |

## s153
Continues: s152
Section label: PART 8 · CHANGE OF HOLDER
Idea: the investment stays; closure money needn't be paid at once. Four schemes have it: table comes on screen.
Transition: cut. Framing: wide.
Layout: right column lines fade to grey; new line under chain "निवेश बचा रहता है" with green tick and "closure की रकम तुरंत नहीं" grey. On "table screen पर" the continuation table card (white, x 120–1800, y 160–1000, red header: Scheme | कितने लोग | शर्त) slides up over the whole area, covering the earlier elements (they stay underneath).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, passbook, chain shown |
| 0.37 | — | — | "निवेश बचा रहता है" words; tick draw 1.6 |
| 2.08 | — | — | "closure की रकम तुरंत नहीं" fade |
| 5.04 | — | — | "चार schemes" pill pop under heading |
| 7.32 | — | — | table card slide up (covers area), header row + 4 row labels RD, TD, NSC, KVP fade stagger 0.1 |

