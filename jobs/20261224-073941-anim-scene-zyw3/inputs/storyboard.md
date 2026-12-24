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

## s095
Continues: no
Section label: PART 5 · SANCTION LIMITS
Idea: Part 5 opener, then two different limits. Literal: two tall gate cards side by side, the first one (₹5 lakh, legal evidence) speaks now.
Transition: wipe from right 0.5 s. Framing: wide, still.
Component: chapter-title, adapted: kicker "PART 5 · भाग 5", English title "Sanction limits", Hindi "सीमा और जल्दी settlement"; stamp window holds `passbook` with `claim-envelope-black` leaning on it; drop progress dots.
Layout: title block x 140–1000, y 200–560; stamp x 1180–1720, y 180–620. Below, two cream cards y 680–980: left x 140–930 "₹5,00,000 सीमा", right x 990–1780 "Sanction limit" (dim until s096).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter-title already on screen; two cards' outlines drawn |
| 0.64 | — | — | `pulse` both cards (दो सीमाएँ) |
| 2.36 | — | — | left card text "₹5,00,000" `pop` |
| 5.28 | — | — | under it "बिना legal evidence भुगतान?" `words` |
| 6.52 | — | — | `highlight` "legal evidence" |

## s096
Continues: s095
Section label: PART 5 · SANCTION LIMITS
Idea: the second check: who may approve. Right card fills; the two cards become "जाँच 1" and "जाँच 2".
Transition: cut. Framing: wide.
Layout: as s095; right card gets `icon-sign-pen` (scale 0.6) at its right, text "कौन मंज़ूर कर सकता है?" (48 px). Pill "दो अलग जाँचें" centred at y 640, between the title block and the cards.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s095 layout holds |
| 0.00 | — | — | right card "Sanction limit" / "मंज़ूरी की सीमा" `fade` (full colour) |
| 2.06 | — | — | "कौन office या अधिकारी" `words` |
| 5.20 | — | — | `icon-sign-pen` `draw` |
| 6.88 | — | — | labels "जाँच 1" / "जाँच 2" `pop` above each card; pill "दो अलग जाँचें" `pop` |

## s097
Continues: no
Section label: PART 5 · SANCTION LIMITS
Idea: the full sanction table appears with its source; it holds through s104.
Transition: fade 0.4 s. Framing: wide.
Component: compare-table, adapted: 4 columns (Authority · Valid nomination · Legal evidence · Neither), 3 rows, no outline yet.
Layout: title "Sanction limits · मंज़ूरी की सीमाएँ" y 190. Table card x 100–1820, y 250–900: header row y 250–340 (Authority col x 100–820; three value cols 820–1820, 333 each, headers English bold 40 px with Hindi 32 px: "साथ में nomination", "legal evidence", "दोनों नहीं"). Rows (each 180 tall): 1 "Time Scale departmental SPM; LSG SPM" | No limit | ₹50,000 | ₹50,000 · 2 "SPM, DPM or PM of a non-gazetted HSG SO or HO" | No limit | No limit | ₹1,00,000 · 3 "Specified Gazetted Group B and Group A HO, GPO and Divisional authorities" | No limit | No limit | ₹5,00,000. Row labels 34 px Inter, values 52 px. Postmark-ring (scale 0.7) at x 1640, y 960 "SB Order 36/2020 · 6 Nov 2020"; grey source line x 100, y 960.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title and table card frame with header row visible |
| 1.18 | — | — | rows 1–3 `reveal` from top, stagger 0.3 |
| 4.06 | — | — | `postmark-ring` `stamp`; source line `fade` |
| 6.56 | — | — | `pulse` authority column (तीन अधिकारी) |
| 8.30 | — | — | `pulse` three value column headers (तीन claims) |

