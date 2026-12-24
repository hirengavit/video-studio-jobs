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

## s147
Continues: s146
Section label: PART 7 · OFFICE TRANSFER
Idea: new office may take a fresh Account Opening Form; it needs the whole record, not only balance; nomination travels with the transfer.
Transition: cut. Framing: wide.
Layout: Form 16 card fades to grey text; bottom band (envelope colour) y 860–990, x 760–1800: "सिर्फ balance नहीं · पूरा record भी" 48 px. Then `nomination-slip` (scale 1) clipped on the form sheet at left top with label "nomination साथ जाता है" 44 px green-free (ink), yellow highlight.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Form 16 card + ID chip shown |
| 0.66 | — | — | "नया Account Opening Form" line fade under ID chip |
| 3.49 | — | — | Form 16 rows color #6f6a63 |
| 4.61 | — | — | band slide up; "सिर्फ balance नहीं" words |
| 6.51 | — | — | "पूरा record भी" highlight |
| 10.95 | — | — | nomination-slip pop on form; label fade, highlight |

## s148
Continues: no
Section label: PART 8 · CHANGE OF HOLDER
Idea: opener; office transfer keeps the depositor, holder transfer changes him; only if the scheme allows. Motif: passbook passes between two person icons.
Transition: wipe from right 0.5. Framing: wide.
Sub-shots: #title (0–1.2) chapter-title (PART 8 · भाग 8, "Change of Holder" / "दूसरे holder को transfer", stamp icon passbook, value "08"); #compare (1.2–end).
Layout #compare: left half x 120–900: two `post-office-icon` small (0.55) with one `person-icons` #adult between, caption "Office transfer · depositor वही" 44 px. Right half x 1020–1800: `person-icons` #adult (sand) at 1180 and another #adult at 1640, `passbook` scale 0.6 moving between, caption "Holder transfer · holder बदलता है". Bottom band y 900: "सिर्फ जब scheme इजाज़त दे".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#title'],[1.2,'#compare']]; title shown |
| 1.20 | — | — | left half shown |
| 1.76 | — | — | "depositor वही" highlight |
| 3.04 | — | — | right figures pop |
| 5.10 | — | — | passbook move by [460,0] spring soft |
| 6.08 | — | — | "holder बदलता है" highlight |
| 9.10 | — | — | bottom band fade; underline "scheme" at 9.7 |

## s149
Continues: no
Section label: PART 8 · CHANGE OF HOLDER
Idea: NSC and KVP 2019 schemes allow holder transfer in four situations; case 1 lands. A 2×2 grid of four cards, filled over s149–s150.
Transition: fade 0.4. Framing: wide.
Layout: heading y 200: "NSC · KVP Schemes 2019" 60 px bold + "चार हालात" 44 px red. Grid cards 780×330 at (140,300), (1000,300), (140,660), (1000,660). Card 1: number badge 1, "Sole / सभी joint holders की death" → "nominees या legal heirs को" (44 px), small `person-icons` #group scaled 0.3 at card right. Cards 2–4 empty outlines with numbers 2, 3, 4 (sized for what comes; filled next scene). Photo: nsc-certificate-paper as a small paper cut-out (height 150, tilt 2°, white border, grey credit) at the heading's right, x 1580–1730, y 165–315 (cards start y 330); if missing, `security-certificate` at scale 0.3 there.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "NSC · KVP" shown, four numbered outlines |
| 0.42 | — | — | NSC photo cut-out pop |
| 3.64 | — | — | "चार हालात" fade |
| 6.76 | — | — | card 1 text words |
| 9.50 | — | — | highlight "death" |
| 10.14 | — | — | "nominees या legal heirs को" fade; group icon pop |

