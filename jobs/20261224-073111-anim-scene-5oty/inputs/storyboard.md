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

## s001
Continues: no
Section label: BIG PICTURE
Idea: the topic in one screen: the savings passbook at the centre, the four procedures around it. Hook: passbook + title already readable at 0.00.
Transition: cut (first scene). Framing: wide, slow push-in 1 → 1.05 (s002 starts fresh with a fade, so no return needed).
Layout: `Photo: india-post-savings-passbook` as a paper cut-out (white border, −2° tilt) centred at (960 560), 560 px wide (fallback: `passbook` scale 1.6 there). Title "Savings खाते" Hindi 64 px red at (960 230). Four term tags (English bold 52 px, Hindi 36 px grey beneath) at the corners of the passbook: Nomination/नामांकन (430 420), Deceased claims/मृत जमाकर्ता के दावे (1490 420), Transfer/अंतरण (430 760), Pledge/गिरवी (1490 760), each joined to the passbook by a short ink line.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1 → 1.05 slow | — | passbook photo and title already on screen |
| 2.44 | | — | pop Nomination tag, draw its line; Hindi fades 2.94 |
| 3.44 | | — | pop Deceased claims tag; Hindi 3.94 |
| 5.06 | | — | pop Transfer tag; Hindi 5.56 |
| 6.00 | | — | pop Pledge tag; Hindi 6.50 |
| 6.98 | | — | underline "Savings खाते" (yellow) |

## s002
Continues: no
Section label: BIG PICTURE
Idea: the law behind the accounts: one Act and its General Rules.
Transition: fade 0.4. Framing: wide, still.
Layout: two stacked red perforated stamp cards, x 260–1660. Top card y 200–520: "Government Savings Promotion Act" white 64 px, "1873" huge yellow 110 px at right, Hindi "सरकारी बचत संवर्धन अधिनियम" pale yellow 40 px. Bottom card y 600–920 (envelope colour #f3ead6, red text): "Government Savings Promotion General Rules 2018", Hindi "सरकारी बचत संवर्धन सामान्य नियम", small pill "GSPR 2018". Ink arrow between them (Act → Rules).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | top card already in, Act name types on (cps 30) |
| 2.12 | | — | pop "1873" |
| 2.62 | | — | fade Hindi Act name |
| 5.38 | | — | slide bottom card up (soft), draw arrow |
| 7.72 | | — | stamp "GSPR 2018" pill; Hindi fades 8.2 |

## s003
Continues: s002
Section label: BIG PICTURE
Idea: the layers of rules: Act → General Rules → each scheme's own rules, amendments, department orders. General Rules = shared process; some things the scheme rules decide.
Transition: cut. Framing: wide.
Layout: the two cards shrink-slide left to a column x 120–760 (move by, kept from s002 but now at left; Act y 200–400, GSPR y 440–640). Right column x 860–1800: three white cards y 200–330, 360–490, 520–650: "हर scheme के अपने नियम", "बाद के संशोधन", "विभाग के आदेश (SB Orders)" 48 px. Bottom band y 760–960 across x 120–1800: left half "General Rules → सब schemes की साझा प्रक्रिया" (green-free, ink), right half "कुछ बातें → scheme के नियम तय करते हैं" (yellow soft band).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | still | — | move both cards left (soft) — they stay readable |
| 0.60 | | — | slide card 1 (scheme rules) from right |
| 2.20 | | — | slide card 2 (amendments) |
| 4.20 | | — | slide card 3 (SB Orders) |
| 6.07 | | — | fade bottom band left half; highlight "साझा प्रक्रिया" at 8.31 |
| 10.09 | | — | fade right half; highlight "scheme के नियम" 11.05 |

