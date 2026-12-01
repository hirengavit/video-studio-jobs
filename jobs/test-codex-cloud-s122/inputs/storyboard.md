# Storyboard · PLI & RPLI policy services (Postal Exams)

No character in this channel: no rig, no person. Every screen is an animated lecture slide on the cream canvas #fbf7ee, built on its spoken word and held to read. Hindi on screen in 'Noto Sans Devanagari' (≥ 32 px, 1.3× line height, never letter-spaced); postal terms in English (Inter, bold) with the Hindi translation directly beneath. Exact rule text in Georgia on white document cards (#ead9a8 border, source beneath in grey). Highlight colour only for the phrase being explained; green only for allowed/correct; slate strike + slate cross for wrong; red is the brand. Content area: below the app's header, x 100–1820, y 150–1000.

## Shared

Series tag: PLI · POLICY SERVICES

Section labels (English, uppercase, the app's header slot; they change only with the section):
- s001–s007: INTRODUCTION
- s008–s029: PART 1 · FRAMEWORK, TERMS & CPC
- s030–s054: PART 2 · FREE-LOOK & CONVERSION
- s055–s057: RECAP · PARTS 1–2
- s058–s077: PART 3 · LOAN ELIGIBILITY
- s078–s079: RECAP · PART 3
- s080–s101: PART 4 · LOAN INTEREST & FORCED SURRENDER
- s102–s130: PART 5 · SURRENDER & PAID-UP
- s131–s135: RECAP · PARTS 4–5
- s136–s165: PART 6 · NOMINATION & ASSIGNMENT
- s166–s168: RECAP · PART 6
- s169–s185: PART 7 · SERVICE STANDARDS & CPC
- s186–s195: KEY POINTS
- s196: CLOSE

No sets: there is no character, so every scene is a flat slide; props rest on cards, tracks or a drawn ledge, never float.

Library pieces reused:
- `policy-shield-icon` (reuse): the lecture's recurring policy picture; 0.4 scale at a card's top-right, or 1.0 big as a hero. Anchors base, top. Scenes s001, s003, s004, s013, s058, s080, s102, s136, s169, s194–s196 and every chapter opener.
- `pli-fact-card` (reuse): 1680×840 white card with red perforated band and five rows; the default body for lists and tables of up to 5 rows (at translate(120 170)). Anchors base, top, badge. Used across all parts (lists, tables, steps).
- `regulations-book` (reuse): red book, white title panel lettered "Post Office Regulations 2024". s002, s003, s008.
- `premium-receipt-slip` (reuse): Premium Receipt Book / Loan Repayment Receipt Book stand-in. s054, s086, s123.
- `salary-slip-icon` (reuse): pay policy / PDO certificate. s054.
- `due-date-calendar` (reuse): day counts (15 days, 21 days, 30 days). s030–s032, s094, s097, s174.
- `policy-age-track` (reuse): month/year track with the red 36-month marker; surrender 36 months, auto paid-up. s105, s120, s121.
- `age-track` (reuse): 17-tick track for policy years and entry ages (lettered by scenes). s043, s044, s070, s071, s075, s076, s111.
- `icon-umbrella` (Suraksha / Whole Life), `icon-umbrella-switch` (Suvidha / Convertible WL), `icon-maturity-flag` (Santosh / Endowment), `icon-two-figures` (Yugal Suraksha / Joint Life), `icon-child` (Bal Jeevan Bima / Children's), `rpli-policy-icon` (Gram Priya / RPLI) (all reuse): product icons, always the same icon for the same product. s038, s042, s048–s049, s062–s064, s076–s077, s105–s107, s192.
- `system-screen-icon` (reuse): the McCamish system / ECMS screen. s025, s027, s185.
- `icon-circle-office` (reuse): Head Post Office / Divisional / Circle Office building (name band lettered by the scene). s021–s023, s179, s184.
- `complaint-form-sheet` (reuse): any blank form (cancellation request, Suvidha option form, nomination form, surrender request); the header band takes the form's short name. s032, s052–s053, s122, s141–s142.
- `post-counter-icon` (reuse): the counter that accepts applications. s028, s177.

New pieces (made once):
- `stamp-term-card` (new): perforated-edge postal-red stamp card 1100×380, a white inner rule 14 px in, a small pale-yellow #fde9a6 strip at the bottom; blank (scenes letter the English term in white Inter bold ~96 px and the Hindi beneath in #fde9a6 ~52 px). Anchors base, top. Every key-term and form-name moment: s012, s013, s018, s021, s030, s037, s039, s052, s059, s061, s066, s117, s136, s141, s149, s169, s180.
- `document-card` (new): white card 1680×720, radius 18, 4 px #ead9a8 border, a thin postal-red top edge 10 px, empty source line at the bottom (y 660–700) and an empty round postmark ring (r 90) at top right; blank. For exact rule text in Georgia. Anchors base, top, postmark. s009–s011, s047, s085, s154.
- `ledger-card` (new): worked-example ledger 1500×760: cream #f3ead6 page, ink outline, a red margin rule at x 140, six ruled lines 100 apart from y 150, a double total rule above the last line; blank. Anchors base, top. s073–s074, s089–s091, s113–s116.
- `recap-envelope` (new): white envelope card 1560×800 with a soft V flap (sand #f3ead6 flap, ink outline), a small red wax-seal circle at the V tip for the point count, five ruled keyword rows below the flap with an empty tick circle at each row's right end; blank. Anchors base, top, seal. s055–s057, s078–s079, s131–s135, s166–s168.
- `part-stamp` (new): large postal-red perforated postage stamp 520×640 with a white window (400×400) for an icon and a value corner bottom-right for the part number; blank. Chapter openers s008, s030, s058, s080, s102, s136, s169.
- `icon-rupee-coin` (new): round sand coin with ink ₹, 3 px ink, 200×200 (loan). s003, s058, s080.
- `icon-cut-corner` (new): white policy sheet with its lower-right corner cut off along a dashed ink line, small scissors, 200×200 (surrender). s003, s102.
- `icon-pause-mark` (new): white policy sheet with a postal-red round badge holding two white pause bars, 200×200 (paid-up). s003, s102.
- `icon-name-tag` (new): white luggage tag on an ink string, blank name line, 200×200 (nomination). s004, s136.
- `icon-handover-arrow` (new): two blank document sheets with a curved yellow #f2b705 arrow from left to right, 260×200 (assignment; no people). s004, s149.
- `icon-claim-cheque` (new): white cheque slip with an ink ₹ and a green tick, 240×160 (claim / payment). s004, s018–s020, s195.
- `icon-aea-instalments` (new): three sand coin stacks rising left to right on a ground line, ink outline, 200×200 (Sumangal / AEA). s048–s049, s064, s106.
- `icon-keyboard`, `icon-magnifier-check`, `icon-sign-pen` (new, 200×200 each, flat ink, palette fills): CPC operator (indexing/data entry), supervisor (checks against documents), manager (approval and signature). s024–s027.
- `loan-meter` (new): horizontal track 1500×90 (cream, ink outline) with an inner bar #loan-fill (postal red, grows from the left) and three empty tick posts at 90%, 95% and 100% of the length; the 100% end is labelled by the scene as "Surrender value". Anchors base, top. s095–s097 (its fill follows state `loan_share`).

## Continuity

- No character; continuity is the slide itself. A scene that adds to the same card carries on with `Continues: sNNN` and a cut; a new part opens with a wipe (from right) on its chapter stamp; a fresh topic within a part uses a fade (0.4 s) or a cut. Recaps fade in.
- The same product always wears the same icon (umbrella = Suraksha/Whole Life, umbrella-switch = Suvidha, flag = Santosh/Endowment, two figures = Yugal Suraksha, coin stacks = Sumangal/AEA, child = Bal Jeevan Bima, hut sheet = Gram Priya).
- Time and progression run left to right (tracks, flows, ladders). Steps go top to bottom.
- Postal terms in English with Hindi beneath on stamp-term-cards; their meanings on white cards in Hindi only.
- The loan-meter's fill (`loan_share`) carries from s095 to s097: 0.80 → 0.90 → 0.95 → 1.00.
- Two-screen tables (loan waiting period, citizen charter) swap rows on the same card with a cut; the card itself never moves.

## Real photos

- `Photo: pli-policy-bond` (new; optional): s013 beside the Policy bond term. If it isn't found, s013 draws the bond (policy-shield-icon enlarged with its five fields).
- `Photo: india-post-office-front-cutout` (library): s021 (Head Post Office, CPC as its branch).
- `Photo: post-office-counter-scale` (library): s015 (premium paid at the counter) and s177 (good service starts at the counter).
## s121
Continues: s120
Section label: PART 5 · SURRENDER & PAID-UP
Idea: 12 months from the first unpaid premium with no claim or request → auto paid-up. In: cut. Framing: wide, static.
Layout: track as s120; bracket from the pin rightwards (about 25% of track) y 660–720; conditions under it y 790 (Hindi 48 px); green result arrow + label right end y 400.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, track, 36-month marker, "premium रुका" pin |
| 1.02 | — | — | relabel pin "पहला न भरा premium" (swap) |
| 1.82 | — | — | grow amber bracket from the pin; label "12 महीने" on "महीने" (2.08) |
| 3.44 | — | — | write under bracket "न claim" |
| 6.32 | — | — | write "न surrender / paid-up request" on "request" |
| 7.88 | — | — | draw green arrow from bracket end on "अपने-आप" |
| 10.42 | — | — | write green label "अपने-आप paid-up value तक चालू"; hold |

## s122
Continues: s121
Section label: PART 5 · SURRENDER & PAID-UP
Idea: condition paid-up value ≥ ₹10,000; then surrender request: written, by insurant or entitled assignee. In: cut. Framing: wide, static.
Layout: #a as s121; condition chip y 930. #b `piece:complaint-form-sheet` x 180–700, y 200–940, header band "Surrender request"; right column x 800–1760: heading "Surrender की request" y 230; row y 400 "लिखित में"; row y 520 two term chips "Insurant / बीमाकृत व्यक्ति" and "हक़दार assignee".
Sub-shots: #a 0.00, #b 5.36
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | track, bracket, conditions, green auto paid-up label |
| 1.84 | — | — | write chip "शर्त: paid-up value" |
| 3.80 | — | — | stamp "कम से कम ₹10,000" into the chip; highlight band |
| 5.36 | — | — | #b cut: form sheet; write heading on "request" (6.18) |
| 8.66 | — | — | pop "Insurant"; "बीमाकृत व्यक्ति" 0.5 s later |
| 10.82 | — | — | write "या हक़दार assignee" |
| 11.58 | — | — | write "लिखित में" row with ink underline; hold |

## s123
Continues: s122
Section label: PART 5 · SURRENDER & PAID-UP
Idea: attachments: bond / duplicate / indemnity; proof of premium; proof of loan repayment if needed. In: cut. Framing: wide, static.
Layout: form left as before; heading row and request rows compress to one line y 300 "लिखित: Insurant / हक़दार assignee"; attachment list x 800–1760, rows y 450 / 600 / 750 (Hindi 48 px, English 56 px) with small icons at row start; `piece:premium-receipt-slip` 0.35 scale beside row 2.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form, heading, request rows; rows move into one line 0.4 s; heading fades out with it |
| 0.98 | — | — | write row 1 "Policy bond" on "bond" |
| 2.62 | — | — | add "/ duplicate bond" |
| 4.52 | — | — | add "/ indemnity का कागज़" |
| 7.20 | — | — | write row 2 "Premium का सबूत"; pop receipt slip |
| 9.06 | — | — | write grey "(ज़रूरत हो तो)" at row 3 start |
| 11.12 | — | — | write row 3 "Loan चुकौती का सबूत"; hold |

