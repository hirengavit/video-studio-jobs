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

## s204
Continues: no
Section label: PART 11 · CLOSURE
Idea: Part 11 opens; the two kinds of closure. Transition: wipe from right 0.5. Framing: wide, still.
Layout: left, red perforated stamp card (x 120–620, y 200–940) with "PART 11 · भाग 11", `passbook` (scale 1.4) closed with a slate band across it (motif: closed). Right, white term cards stacked x 720–1800: card A y 210–520, card B y 600–910. Card A: "Maturity closure" 64 px bold / "परिपक्वता पर बंद" 40 px grey; under it a thin track "अवधि" with a short yellow tail "+ authorised extension". Card B: "Premature closure" / "समय से पहले बंद".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card + passbook shown; card A pops, "Maturity closure" types |
| 0.52 | — | — | Hindi "परिपक्वता पर बंद" fades |
| 2.12 | — | — | track "अवधि" grows (x) |
| 2.82 | — | — | yellow tail "+ authorised extension" grows on |
| 4.86 | — | — | tick at track end draws ("पूरी होने पर") |
| 6.50 | — | — | card B pops, "Premature closure" types |
| 7.08 | — | — | "समय से पहले बंद" fades |
| 7.90 | — | — | small marker "पहले" draws before the track's end on card B |

## s205
Continues: s204
Section label: PART 11 · CLOSURE
Idea: premature only on scheme terms; Rule 19 gives no blanket right; what the office checks. Transition: cut.
Layout: same two cards. At 2.58 a shot change: shot #rule (same left stamp kept as background): top white strip x 720–1800, y 200–400: postmark-ring (scale 0.7) "Rule 19" + "हर fixed-term खाता जब चाहे बंद ✗" (slate cross). Below, white card "Office देखता है" x 720–1800, y 440–960, five row slots (y 500, 590, 680, 770, 860), 44 px Hindi with English terms.
Sub-shots: #cards 0, #rule 2.58.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards from s204 hold; card B underline "scheme की शर्तों पर" note fades under it |
| 1.36 | — | — | highlight "scheme की शर्तों" |
| 2.58 | — | — | shot #rule: strip pops, postmark-ring stamps "Rule 19" |
| 3.76 | — | — | "हर fixed-term खाता जब चाहे बंद" types |
| 6.56 | — | — | slate cross draws, strike on "जब चाहे" |
| 7.78 | — | — | "Office देखता है" card pops with header |
| 9.20 | — | — | row 1 "Scheme" slides in |
| 10.12 | — | — | row 2 "खुलने की तारीख" |
| 11.88 | — | — | row 3 "Maturity या extension की तारीख" |

## s206
Continues: s205
Section label: PART 11 · CLOSURE
Idea: last two checks, then the closure forms begin. Transition: cut.
Layout: shot #rule continues (rows 4 y 770, 5 y 860). At 4.66 shot #forms: forms table x 120–1800, y 200–900, red header row (Source · Final · Premature), three body rows 200 tall: GSPR 2018 · Form 9 · Form 8 | Departmental · SB-7A · SB-7B | POSA Scheme 2019 · Form 2 (closure). Values bold Inter 60 px, row labels with Hindi 36 px grey (सामान्य नियम / विभागीय / योजना).
Sub-shots: #rule 0, #forms 4.66.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Office checks card, 3 rows held |
| 0.00 | — | — | row 4 "बंद करने का कारण" slides in |
| 2.04 | — | — | row 5 "ब्याज या कटौती" slides in |
| 4.66 | — | — | shot #forms: table frame + red header pop; title "Closure forms / बंद करने के forms" |
| 6.48 | — | — | row 1 label "GSPR 2018 / General Rules" fades |
| 7.60 | — | — | header "Final" highlights |
| 8.82 | — | — | "Form 9" pops in row 1, Final column |

