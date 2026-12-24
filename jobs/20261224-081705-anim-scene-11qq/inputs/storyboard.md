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

## s161
Continues: no
Section label: PART 8 · CHANGE OF HOLDER
Idea: then no payment to nominee at all. RD's extra relief: under 60 monthly deposits, survivors may close at once.
Transition: cut. Framing: wide.
Sub-shots: #nominee (0–2.4), #rd (2.4–end).
Layout #nominee: `person-icons` #adult labelled "nominee" at x 960, y 820; "nominee को भुगतान" 56 px y 300 with slate strike + "सवाल ही नहीं". #rd: red stamp card left (x 140–760, y 220–960) "RD" 160 px, "Recurring Deposit / आवर्ती जमा" 40 px; right white card x 840–1800: "एक और छूट" 48 px red; big "60 monthly deposits से कम" (60 in 120 px); then "→ बचा joint holder तुरंत बंद कर सकता" 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#nominee'],[2.4,'#rd']]; nominee figure + caption shown |
| 0.72 | — | — | strike caption, slate cross pop at 1.8 |
| 2.40 | — | — | RD stamp + right card shown |
| 3.24 | — | — | "एक और छूट" fade |
| 4.70 | — | — | "60" pop; rest of line words |
| 7.78 | — | — | "बंद कर सकता" line words |

## s162
Continues: s161
Section label: PART 8 · CHANGE OF HOLDER
Idea: they then get the scheme's death-repayment amount. Turn: guardian's death is different; guardian runs a minor's or unsound-mind person's account.
Transition: cut. Framing: wide.
Sub-shots: #rd (0–4.6), #guardian (4.6–end): `person-icons` #guardian scaled 1.6 at (700, 900 base); `passbook` 0.7 at (1100, 900); right x 1240–1800: "Guardian · अभिभावक" 72 px bold + 40 px grey Hindi; then "minor · अवयस्क" and "unsound mind · विकृत चित्त" chips (44 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#rd'],[4.6,'#guardian']] ; RD card shown |
| 0.72 | — | — | green pill "death-repayment रकम" pop on right card |
| 4.60 | — | — | guardian figure + passbook shown |
| 4.95 | — | — | "अलग बात" amber note fade above figure |
| 8.15 | — | — | "Guardian" term words; Hindi fade 8.65 |
| 8.99 | — | — | "minor" chip pop |
| 10.17 | — | — | "unsound mind" chip pop |

## s163
Continues: s162
Section label: PART 8 · CHANGE OF HOLDER
Idea: guardian's death is not the holder's death; on guardian's death or a court-ordered change…
Transition: cut. Framing: wide.
Layout: #guardian layout (one shot only now). Chips fade grey. Card over right column? Place statement band y 220–330 full width: "Guardian की death ≠ खाताधारक की death" 56 px, "≠" in red-free ink, "खाताधारक" highlighted. Two condition pills under figure-right y 760: "Guardian की death" | "court के आदेश से बदला".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | guardian, passbook, term, chips shown |
| 0.38 | — | — | band words |
| 2.02 | — | — | highlight "खाताधारक" |
| 4.12 | — | — | pill 1 pop |
| 5.98 | — | — | pill 2 pop |

