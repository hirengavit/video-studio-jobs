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

## s170
Continues: no
Section label: PART 9 · PLEDGE
Idea: Part 9 opener. Pledge = the account transferred as security for an obligation; the one who takes it is the pledgee.
Transition: wipe from right, 0.5 s. Framing: wide, still.
Component: chapter-title — kicker "PART 9 · भाग 9", English title "Pledge", Hindi "खाते का pledge" in red with yellow underline; drop the subtitle; the stamp window holds the motif instead of an icon.
Layout: title block x 140–960, y 220–560. Motif right: `passbook` scale 1.4 at (1380, 820) base on an ink ground line y 820, `padlock-icon` hooked on its top-right corner. Key-term strip below the title (x 140–960, y 640–960): "Pledge" 72 px bold / "गिरवी" 40 px grey; then "Pledgee" / "गिरवी स्वीकार करने वाला".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, "Pledge" term and passbook already on |
| 0.50 | — | — | "गिरवी" fades in under Pledge |
| 2.94 | — | — | `padlock-icon` pops onto the passbook ("security") |
| 4.42 | — | — | Hindi line "दायित्व के लिए खाता security बनाकर transfer" types in (48 px, y 800) |
| 9.30 | push to 1.04 on terms | — | "Pledgee" pops, 0.5 s later its Hindi fades |
| 10.4 | return to 1 | — | hold |

## s171
Continues: no
Section label: PART 9 · PLEDGE
Idea: Pledge only where the scheme allows it: TD, NSC, KVP have clear rules; don't assume it for every savings product.
Transition: fade 0.4 s. Framing: wide.
Layout: heading "Pledge सिर्फ तब, जब scheme इजाज़त दे" (52 px, x 960, y 230). Three `security-certificate` pieces scale 0.7 in a row at x 420 / 960 / 1500, y 560, each with its term written in its band: "TD", "NSC", "KVP" (bold 56 px) and a green tick chip beneath (y 760). Bottom band (y 860–960, envelope panel): "हर savings product" with a slate cross.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading already on |
| 3.68 | — | — | TD certificate pops |
| 4.42 | — | — | NSC certificate pops |
| 5.22 | — | — | KVP certificate pops |
| 7.32 | — | — | three green ticks draw, stagger 0.15 |
| 9.08 | — | — | bottom band slides up: "हर savings product पर अपने-आप नहीं" |
| 10.64 | — | — | `strike` on "अपने-आप" in slate, slate cross draws |

## s172
Continues: no
Section label: PART 9 · PLEDGE
Idea: Under the General Rules: application in GSPR Form 7 with the pledgee's acceptance letter; fee ₹100 + 18% GST.
Transition: fade 0.4 s. Framing: wide, slight push at the fee.
Layout: left `complaint-form-sheet` scale 1.35 at (520, 960 base) header "GSPR Form 7" white 44 px; plus sign; right `authority-letter` scale 1.1 at (1100, 960 base) strip "Acceptance letter", grey label below "pledgee का" (40 px). Fee pill right (x 1360–1800, y 380–620): postal-red rounded card "Fee ₹100" white 72 px, under it "+ 18% GST (लागू tax)" 44 px. Heading top: "General Rules · application" (y 220).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading and the blank form on |
| 2.12 | — | — | "GSPR" types on the form header |
| 4.06 | — | — | "Form 7" completes; `pulse` |
| 5.00 | — | — | `authority-letter` slides in from right, strip text "Acceptance letter" |
| 7.42 | — | — | "+" draws between them |
| 8.40 | push to 1.05 on pill | — | fee pill pops, "₹100" |
| 11.54 | — | — | "+ 18% GST" fades in, highlight on "18%" |
| 13.4 | return to 1 | — | hold |

