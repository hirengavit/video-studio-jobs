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

## s109
Continues: s108
Section label: PART 5 · SANCTION LIMITS
Idea: others 7 working days; Divisional Office 7 working days from receipt; clock starts after complete documents.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tiles 1 filled, tile 2 label |
| 0.00 | — | — | tile 2 "7 working days" `pop` |
| 1.78 | — | — | tile 3 label "Divisional Office" `pop` |
| 5.02 | — | — | tile 3 "7 working days" `pop`, small "मिलने की तारीख से" beneath |
| 7.36 | — | — | strip y 870–970 `reveal`: "गिनती: पूरे documents + शर्तें पूरी होने के बाद" |
| 8.80 | — | — | `highlight` words "पूरे documents" |

## s110
Continues: no
Section label: PART 5 · SANCTION LIMITS
Idea: the trap: 7 days doesn't remove the 6-month condition.
Transition: fade 0.4 s. Framing: wide.
Component: exam-trap, adapted: banner "Trap · परीक्षा का जाल" with "7 working days ≠ 6 महीने की शर्त हटाना"; two cards: left "7 working days" (settlement time), right (yellow border, trick) "6 months" stamp "6"; remember bar "बिना legal evidence: death से 6 महीने पूरे"; no slate.
Layout: banner y 160–360, cards y 400–800 (x 100–940, 980–1820), bar y 830–990.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner present |
| 1.90 | — | — | left card `slide` from left |
| 3.90 | — | — | right card `slide` from right |
| 5.55 | — | — | `underline` "नहीं हटाता" in banner Hindi line |
| 6.70 | — | — | remember bar `reveal` |
| 10.27 | — | — | `highlight` words "6 महीने" |

## s111
Continues: no
Section label: PART 6 · LOSS AND FRAUD
Idea: Part 6 opener: deceased claim vs loss/fraud claim are different things.
Transition: wipe from right 0.5 s. Framing: wide.
Component: compare-cards, adapted: no question line; left red band "Deceased claim" / "मृत्यु दावा" with `passbook` + `claim-envelope-black`; right yellow band "Loss / fraud claim" / "हानि / धोखा दावा" with `passbook` and a grey dashed rupee sign drifting out of it. No VS disc; a "≠" ink sign between.
Layout: cards x 100–900 and 1020–1820, y 200–940; icons centred y 420; lines under.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card with passbook + envelope present |
| 2.08 | — | — | left line "गुज़रे depositor का पैसा किसे" `words` |
| 5.08 | — | — | right card `slide` from right |
| 6.36 | — | — | "≠" `draw` |
| 9.34 | — | — | right line "खोया · हड़पा ·" `words` |

