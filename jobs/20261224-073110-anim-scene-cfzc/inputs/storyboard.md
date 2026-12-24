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

## s054
Continues: no
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: office matches nomination details with the account record; holding the passbook doesn't make anyone entitled.
Transition: fade 0.4 s. Framing: wide.
Shots: [0, '#match'], [4.62, '#trap'].
#match: `nomination-slip` 1.6 left (x 300) ↔ white "Account record" card right (x 1100–1700); a two-headed arrow with "मिलान" between.
#trap: `passbook` 1.4 centre-left on its own, label "गुज़रे depositor की passbook"; right: "हक़दार?" with slate cross; line "passbook हाथ में = हक़ नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slip + record card |
| 0.57 | — | — | "nomination की details" label fades |
| 2.26 | — | — | arrow `draw` + "मिलान"; green tick at 3.57 |
| 4.62 | — | — | #trap: passbook + label shown |
| 9.28 | — | — | "हक़दार" `fade`, slate cross `draw` at 9.80 |

## s055
Continues: no
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: ID and address documents must be the real claimant's; then: how the money splits among nominees.
Transition: cut. Framing: wide.
Shots: [0, '#id'], [5.12, '#split'].
#id: card "Identity + address" with two drawn ID slips, label "असली claimant के ही"; green tick.
#split: heading "पैसा nominees में कैसे बँटे?" y 220; three `person-icons` #adult row y 340–600 with "nominee" labels (lower half left free for s056's rules card).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #id card with "Identity" |
| 0.97 | — | — | "+ address" fade |
| 2.52 | — | — | `highlight` "असली claimant"; tick at 3.62 |
| 5.12 | — | — | #split heading shown |
| 7.58 | — | — | figures `pop` stagger 0.2 |
| 8.98 | — | — | label "2+ जीवित" pill |

## s056
Continues: s055
Section label: PART 3 · CLAIM WITH NOMINATION
Idea: three rules: written shares; if none written, equal; a dead nominee's share goes to the others.
Transition: cut. Framing: wide.
Layout: #split heading stays; the figures row sits at y 380–560 (laid out there from s055's #split shot); below a three-row card y 620–990: 1 "लिखे हिस्सों में" · 2 "हिस्से नहीं लिखे → बराबर" · 3 "गुज़रे nominee का हिस्सा → बाकी nominees को".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s055 end |
| 1.26 | — | — | row 1 `words` |
| 2.32 | — | — | row 2 `words`; `highlight` "बराबर" 4.48 |
| 5.58 | — | — | row 3 `words`; figure 1 `strike` slate at 6.58 |

