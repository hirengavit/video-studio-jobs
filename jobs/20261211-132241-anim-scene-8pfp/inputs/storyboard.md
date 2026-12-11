# Storyboard — Head Office: organisation, registers and preservation of records

No character anywhere (no rig, no person). A calm annotated-slide lecture: cream canvas #fbf7ee, ink #2b2622, postal red cards, yellow only for highlights, green only for correct, slate strike + slate cross only for wrong. Kit transitions only: `cut`, `fade`, `wipe`. Denied moves are never planned (no smear, ticker, scatter, spin, float, wiggle, shake, bounce, flip, letters).

## Shared

**Series tag: RECORDS** (every scene, never animated). Section label per scene is given in each section (English, uppercase, from the script's notes).

**Frame and layout grid (every scene).** The app's frame draws the section label top-left and the series pill top-right in y 0–110. Content lives in x 80–1840, y 140–1010. Main card fills that area with even margins (no small card in empty canvas). English postal terms Inter bold 64–110 px with Hindi translation 40–52 px directly beneath (Noto Sans Devanagari, line height 1.3); all other text Hindi only, ≥ 40 px (never under 32).

**Standard screens** (named in scene sections):
- **Key-term stamp**: red #9e1b1b perforated stamp card ~1100×420 centred (y 300–720): English term 100 px white `tracking` on its word, Hindi translation 48 px pale yellow `fade` ~0.5 s later, form number in a small white pill on the stamp. Holds still.
- **Doc card**: white card x 160–1760, y 170–860, #ead9a8 border 4 px, Georgia text 46–52 px, source line beneath in grey Inter 34 px, Hindi gist in a sand panel labelled "सार" (never passed off as official). The phrase being explained gets `highlight` on its word.
- **Table card**: piece `records-table-card` at full width; rows `reveal` from left about one second apart on the voice; a yellow `highlight` band moves to the row being named; never more than 6 rows on a screen (longer tables split into two screens across scenes). Period column right-aligned in a postmark-red pill.
- **Trap screen**: thin red banner "EXAM TRAP · परीक्षा का जाल" top (y 150–240); wrong option on a white card in slate #4b4f58 with `strike` + a slate cross drawn on; correct fact on a green #2e7d4f pill below, once only; then a ≥ 1 s still beat before anything else moves.
- **Compare pair**: two white cards side by side (x 120–930 and 990–1800, y 200–880), red header bands with the English form/term and Hindi beneath; one line of Hindi meaning each.
- **Recap envelope**: Component recap-card (sand envelope, fold flap, 3–5 keywords as rows; English term + Hindi beneath; each gets a green tick `pop` on its spoken word; hold one second after the last).
- **Register + postmark**: the recurring picture. `register-book` stands at left (x 140–560, y 260–960) with its spine form number; from Part 10 on, a `period-postmark` sits beside its foot stamped with the period on its word.

**Pieces (made once, for the library):**
- `register-book` (new): an ink-outlined (3 px) closed bound register standing upright, 3/4 front view, about 380×620 at scale 1: postal-red cloth spine with a blank white spine label (#spine-label, 120×300, vertical text slot) and a blank cream cover label (#cover-label 220×110); sand page edges (#pages) visible at the right; small corner guards. No lettering. Anchors: base, top, spine-label, cover-label. Parts: #cover, #spine, #spine-label, #cover-label, #pages. Used for every form-number moment (MS-11, MS-12, S-37, MS-1, MS-2, MS-104, MS-94, CPT-3, MS-13, MS-14, MS-14(a), ACG-2, ACG-4, ACG-8, ACG-91, MS-18, M-23 …): s003, s004, s028–s031, s039–s041, s044, s052–s053, s058, s064, s070–s073, s078, s085–s087, s098–s099, s103, s116, s127–s131, s155–s158, s189–s191, s218, s223, s231–s232, s235, s252, s267–s271, s284, s315–s316, s322, s324.
- `period-postmark` (new): a round postmark, 260 px across, double ring in postal red #9e1b1b (3 px), blank inner field for the period ("3 साल", "हमेशा", "18 महीने", "10 साल") and a short arc of blank space for a small form label; slightly rotated −6°. Enters with `stamp`. Anchors: base, centre. Parts: #ring-outer, #ring-inner, #field. Used Parts 10–16 and the key points: s196–s198, s205, s212–s213, s218, s223–s235, s236–s250, s252–s253, s254–s266, s267–s284, s285–s313, s315–s322.
- `records-table-card` (new): white table card 1680×800 (x 120–1800, y 180–980 when placed at translate(120 180)), #ead9a8 border 4 px, radius 14; postal-red header row (#header, 90 tall) with three blank column slots (#col-record 1060 wide, #col-office/#col-period 600 wide; scenes may merge them); six ruled body rows of 110 px (#row-1..#row-6) alternating cream #fbf7ee / white; a yellow soft band shape (#row-band, #fde9a6, one row tall) hidden by default for the moving highlight. No lettering. Anchors: base, top. Used for every on-screen table: s014–s018, s030–s036, s065–s067, s080–s082, s088–s091, s100–s102, s106–s108, s115–s116, s146–s149, s156–s157, s161–s164, s173–s174, s179–s186, s190–s191, s209–s211, s215–s216, s223–s235, s236–s250, s254–s266, s267–s275, s285–s294, s297–s311.
- `office-icons` (new): three flat ink buildings in one piece, kept as separate groups so each can enter on its word: #ho (large two-storey red-roof building with a blank sign band, 360×300), #so (medium, 240×200), #bo (small hut-like office, 170×150); 3 px ink, cream walls, postal-red roofs. Anchors: base. Used s001–s002, s010–s012, s024–s027, s047–s048, s296.
- `cash-chest` (new): flat ink iron cash chest 300×240, slate-grey body, two hinges, padlock (#lock), sand handle; rupee coin stack beside it (#coins). Anchors: base, top. Used s017–s018, s127–s131, s223.
- `calendar-leaf` (new): a tear-off calendar page 260×300: red top band (blank month slot #month), big blank date field (#date) on white, two binder rings. Scenes letter the date ("1", "4", "10"). Anchors: base, top. Used s085, s102–s104, s108–s110, s139–s140, s162–s163, s318–s319.
- `shred-bin` (new): sand waste-paper sack with torn paper strips spilling over the rim (#strips) and a small blank tag (#tag) for "रद्दी"; separate small ink brazier with a flat paper flame shape (#flame, solid yellow-amber, no glow) for burning. Anchors: base, mouth. Used s219–s221, s306.
- Library pieces reused: `invoice-sheet` (slips, daily accounts, summaries, statements: s113–s115, s120–s125, s135–s138), `complaint-form-sheet` (MS-94 page: s078–s083), `timings-notice-board` (business hours notices: s087–s091), `registered-list-sheet` (mail / registered / parcel lists: s254–s256), `system-screen-icon` (CBS, Finacle, APT, HIARM screen: s117–s119, s143–s149, s153–s154, s165–s169, s170–s188, s199), `icon-magnifier-check` (checker / SBCO verifying: s020, s159, s170, s174, s183–s184, s188), `guard-file` (sanction guard file: s196), `metal-token` (RMS token roll: s061–s063, s305), `work-paper-bundle` (RMS work papers: s303), `bo-hours-register` (open register with entries: s040–s044, s055, s066, s158), `security-certificate` (security deposits or bonds: s234), `licence-certificate` (franking licence forms: s291–s292), `delivery-slip` (despatch slips / daily docket: s292).

**Real photos** (paper cut-outs, white border, soft shadow, tilted 1–2°, small grey caption + credit; every scene that uses one also works with a drawing in its place):
- `chennai-gpo-building` (library): the GPO example, s012.
- `post-office-counter-scale` (library): a post office counter for "public business" hours, s089.
- New (materials.json): `old-bound-registers` (s004, s064, s267), `record-room-shelves` (s204–s205, s218), `iron-cash-chest-safe` (s017, s223).

## Continuity

No character, so continuity is layout: the frame (label + RECORDS pill) never moves. Within one Part, scenes that carry the same card or table `Continues:` the scene before and `cut` in with the identical layout; a new Part opens on a `wipe` from the right (the chapter turns like a page); a new idea inside a Part opens on a `fade` (0.4 s). Recaps open on a `fade` to the recap envelope and their scenes continue it. Screen direction: flows and timelines read left → right; the register book always stands at left, its content to its right. Tables that span several scenes keep the same row positions; a row named in a later scene is already on screen (it never re-enters).

## s078
Continues: no
Section label: PART 5 · COMPLAINTS
In: wipe from right 0.5 · Framing: wide, push-in to 1.05 on the stamp by 6.0, holds
Key-term stamp + register. `register-book` at left (x 140–560, y 260–960), spine "MS-94". Key-term stamp right (x 640–1780, y 260–620): "Suggestions and Complaints Book" 76 px white, "सुझाव एवं शिकायत पुस्तिका" 44 px pale yellow, white pill "MS-94". Below (y 680–900) a white doc strip: "Post Office Regulations 2024 · Regulation 82(1)(a)" grey Inter 38 px + Hindi line "complaint करने का एक तरीका".
| time | camera | pose / face | actions |
|0.00|wide|—|register-book already standing; stamp card red base present|
|0.26|—|—|`tracking` term on "Suggestions"|
|0.80|—|—|`fade` Hindi line|
|2.80|—|—|`stamp` pill MS-94; `write` "MS-94" on spine label|
|4.42|push-in 1.05 over 4 s|—|`pulse` register on "सभी"|
|6.84|—|—|`reveal` doc strip from left|
|10.44|—|—|`fade` Hindi "complaint करने का एक तरीका"; `highlight` it on "तरीका" 11.68|

## s079
Continues: s078
Section label: PART 5 · COMPLAINTS
In: cut · Framing: from 1.05 eases back to wide by 1.0
Three rules about the book, building one under another to the right of the register (stamp shrinks to a header strip y 160–280 "MS-94"). Rows y 330/520/710, each an envelope-sand pill 1100×150 with an ink icon left: clock "working hours में post office पर मौजूद", open hand "public को बिना माँगे", calendar-leaf with sun-set "Office का head — रोज़, दिन के अंत में जाँच".
| time | camera | pose / face | actions |
|0.00|ease to wide 1.0|—|register + header strip shown (carried)|
|0.20|—|—|`reveal` row 1 on "working"|
|4.44|—|—|`reveal` row 2 on "Book"|
|6.06|—|—|`highlight` words "बिना माँगे"|
|7.84|—|—|`reveal` row 3 on "Office"|
|9.34|—|—|`underline` "रोज़" in row 3|

## s080
Continues: no
Section label: PART 5 · COMPLAINTS
In: fade 0.4 · Framing: wide
Four steps of MS-94 (screen notes, exact). `complaint-form-sheet` at left (x 120–480, y 300–780, header band "MS-94"). Step list right x 560–1800: four numbered rows y 220/400/580/760, 160 tall, red number discs: 1 "अधिकार में — तुरंत निपटारा" · 2 "कार्रवाई लिखना, sign और तारीख, complainant को सूचना" · 3 "अधिकार से बाहर — immediate superior को extract, complainant को सूचना" · 4 "आख़िरी निपटारा book में". All four land early so the card isn't empty; the yellow band then follows the voice. Component: step-list, four steps, no icons, Hindi 44 px.
| time | camera | pose / face | actions |
|0.00|wide|—|form sheet + empty numbered discs 1–4 visible|
|0.45|—|—|`reveal` rows 1–4, stagger 0.25 ("चार कदम")|
|2.25|—|—|`highlight` row 1 on "मामला"|
|5.52|—|—|`pulse` disc 1|
|6.49|—|—|`highlight` row 2 on "कार्रवाई"|

