# Storyboard · Mail abstract, daily report और records (Postal Exams, Hindi)

No character in this channel: no rigs, no sets, no person on screen. Every scene is an animated lecture slide on the cream canvas (#fbf7ee) under the app's fixed frame.

## Shared

**Series tag:** RMS RECORDS (same on every scene). The section label (top left, frame slot `section`) is the chapter heading from screen-notes, given per scene as `Section label: …`.

**Fixed places on every screen:** frame header occupies y 0–130 (label left, pill right). Content area x 100–1820, y 160–1000. Main card fills that area with even ~100 px margins. Postal terms: English bold Inter 64–96 px, Hindi beneath in Noto Sans Devanagari 36–48 px, supporting #6f6a63. Hindi body text never under 36 px. Source lines: grey 30–32 px Inter at y ≈ 1010, never animated away.

**Recurring visual language (drawn in-scene, same every time):**
- *Key-term pair*: English term types/fades on its spoken word; Hindi translation fades 0.5 s later underneath.
- *Form-number stamp* (piece `form-number-stamp`): red perforated card with a big white form number (M-9, MS-83, MS-2, M-42, M-43, MS-74) and its name in white/pale-yellow beneath.
- *सार card*: white document card, #ead9a8 border, a "सार (gist)" grey label, Hindi gist, grey source line below (Postal Manual Vol V/VII, Rule N). Never styled as an official notice.
- *Table cards*: white card, red header row (white Inter heads + Hindi), rows alternating cream/white, max 5–6 rows per screen, current row gets a `highlight` band (#fde9a6) on its spoken words; earlier rows stay full colour, older screens' rows fade to supporting grey only if busy.
- *Recap*: `Component: recap-card` (envelope) — keywords tick green as said; hold 1 s after the last.
- *Exam trap*: `Component: exam-trap` (adapted) — hold 1 s of silence after the trap line.

**Library pieces reused:** `invoice-sheet` (daily report MS-83 form, mail list sheet), `registered-list-sheet` (due mail list / sorting list M-9 with red band), `delivery-slip` (mail list with carbon copy), `rough-notebook`, `regulations-book` (Order Book, Guidance Book, Error Book, Postal Manual volumes — scene letters the title panel), `form-register` (Record Office registers), `bo-hours-register` (attendance register / arrangement register), `metal-token` (metal-token holders), `special-mail-bag` (cash / special bags), `insured-letter-bag` (registered / insured bags), `parcel-bag`, `sack-bag` (loose / transit bags), `mail-van-icon` (section van), `stationery-bundle`, `cash-bundle`, `parcel-damaged-icon` (damaged article), `sealed-insured-cover` (seals / tampering), `camp-bag` (documents case).

**New pieces (made once for the library):**
- `records-chain-strip` — horizontal ink strip of 8 rounded white boxes (each ~190×150, 3 px ink, blank) joined by 7 small red arrows, on a cream band 1720×240; each box has a small blank icon slot at top and blank label space below; boxes are its own groups #box-1..#box-8 and arrows #arrow-1..#arrow-7 so they build one by one. Scenes letter: Due mail & sorting list (M-9) → Mail lists → Mail abstract (M-42/M-43) → Rough notebook → Daily report (MS-83) → HSA check → Record Officer check & filing → Preservation. Anchors: base, top. Scenes s004–s006, s325–s326 (and a small reprise in s030/s333).
- `mail-abstract-form` — white form 1400×760 (#ead9a8 border, 3 px ink): a blank red title band (#band) and two stacked blocks #mails (top) and #bags (bottom), each with a sand label strip at left (#mails-label, #bags-label) and split down the middle by an ink rule into #mails-receipts / #mails-dispatches and #bags-receipts / #bags-dispatches, each half with 4 faint ruled lines and a blank column-head strip. No lettering. Anchors: base, top. Part 6 and Part 8 (s138–s163, s193–s225), recap s161, s222, s327.
- `portfolio-locked` — slate-brown leather portfolio case 520×380, ink outline, flap closed with a small brass padlock (#padlock) on the clasp, files' edges peeking at top, blank sand tag at right (#tag). Anchors: base, top, grip. Part 3 (s062–s080), recap s101.
- `form-number-stamp` — postal-red card 480×300 with a perforated stamp edge (#edge), inner thin #b8403a line, blank (scene writes the form number big in white and the form name beneath). Anchors: base, top. Used wherever a form number appears (M-9, MS-83, MS-2, M-42, M-43, MS-74).
- `work-paper-bundle` — a stack of papers ~360×220 tied crosswise with red tape, a blank white tag on the front (#tag) for a name stamp + date stamp, slight offset sheets (#sheets). Anchors: base, top. Part 1 (s012–s016), Part 10 filing (s256–s273), Part 11 (s274–s294).
- `tin-case` — small grey tin box 360×240 with hinged lid (#lid separate group so it can sit open), ink outline, a blank label plate on the front (#plate). Anchors: base, top, mouth. Part 5 evidence (s128–s134).
- `bag-office-ladder` — four stacked blank tier plates (#tier-1 bottom widest 1100×120 up to #tier-4 top narrowest 500×120), red outline, cream fill, joined by short upward ink arrows (#up-1..#up-3), drawn bottom to top. Anchors: base, top. Part 12 (s299–s315).

**Real photos** (library first): `photo:rms-mail-van-railway` (section = a set working in a mail van), `photo:letters-pigeonhole-rack` (sorting racks in an RMS coach), `photo:india-post-delivery-van`. New: `photo:india-post-mail-bags` (a heap of India Post mail bags), `photo:government-files-red-tape` (record bundles tied with red tape on shelves). Always as paper cut-outs (white border, slight tilt, soft shadow) with a small grey caption; each scene works if the photo is missing (fall back to `sack-bag` / `work-paper-bundle` drawings).

**State:** none (no physical level carries across scenes); `state.json` is `{}`.

## Continuity

- No character; continuity is the layout. Scenes marked `Continues: sNNN` keep the same card in the same position and cut (no fade); the first frame equals the previous scene's last frame.
- A new topic within a part: `cut`. A new part (section label changes) or a recap: `fade` 0.5 s. Recap → next part: `wipe` from right.
- Reading direction left → right: chains, arrows and routes run left to right; "receipts" always left, "dispatches" always right; bag-office ladder reads bottom → top.
- The same item keeps the same drawing everywhere: daily report = `invoice-sheet` + MS-83 stamp; mail abstract = `mail-abstract-form`; Error Book = `regulations-book` titled "Error Book"; portfolio = `portfolio-locked`.
- Highlight yellow moves only to what is being said; green only for ticks in recaps and "allowed/passed"; slate strike for wrong/"नहीं".
## s275
Continues: no
Section label: Part 11 · Records रखने की अवधि और नष्ट करना
In: cut. Wide. Idea: the preservation table in three groups; 1 साल first.
Layout: three group chips across y 170–260: "1 साल" (x 140–620, soft yellow #fde9a6), "3 साल" (x 720–1200, cream #f3ead6), "18 महीने" (x 1300–1780, sand with red outline). Below, white table card x 120–1800, y 300–990: red header row (Record · अवधि · शर्त; columns at x 160 / 1180 / 1400) and space for up to five rows of 120 px. Row group colours match chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card with header on |
| 1.96 | — | — | `pop` chip "1 साल" |
| 3.04 | — | — | `pop` chip "3 साल" |
| 4.66 | — | — | `pop` chip "18 महीने" |
| 6.35 | — | — | `pulse` chip "1 साल"; row 1 band (soft yellow) `reveal` from left |
| 7.15 | — | — | row 1 text `fade`: "inland post: डकैती, चोरी…" (44 px) |

## s276
Continues: s275
Section label: Part 11 · Records रखने की अवधि और नष्ट करना
In: cut. Same table; row 1 completes.
Layout: row 1 (y 420–540): Record "डकैती, चोरी जैसे inland-post मामलों का पत्राचार" (two lines, 40 px); अवधि "1 साल" big (56 px bold); शर्त "case बंद होने के बाद" with a small red postmark ring around it. Grey line under row: "घटना की तारीख से नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table + row 1 start as left |
| 2.30 | — | — | row 1 record text completes (`fade` second line) |
| 3.62 | — | — | `pop` "1 साल" |
| 4.44 | — | — | `fade` grey note "घटना की तारीख से" |
| 5.92 | — | — | `strike` note (slate) |
| 7.02 | push {on:'#r1-cond', zoom 1.12} | — | `fade` "case बंद होने के बाद"; `highlight` it |
| 9.38 | — | — | `draw` postmark ring |

## s277
Continues: no
Section label: Part 11 · Records रखने की अवधि और नष्ट करना
In: cut (camera back to wide). Idea: the 3-year group, four rows.
Layout: same chips (y 170–260), "3 साल" chip active (outlined in red), others dim. Fresh table card x 120–1800, y 300–990, header Record · अवधि · शर्त; rows of 130 px: r1 "Stock Depot से आए सामान के invoices | 3 साल | आम अवधि"; r2 "Stock Depot को लौटाए सामान के invoices की carbon copies | 3 साल | आम अवधि"; r3 "Mail office या section की Order Book | 3 साल | Record Office की Order Book नहीं"; r4 "Personal file पत्राचार (appointment, nomination, leave, pension, सज़ा) | 3 साल | Department छोड़ने के महीने के बाद".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chips + header on; `pulse` "3 साल" chip |
| 1.80 | — | — | r1 `reveal` |
| 3.20 | — | — | r2 `reveal`; `highlight` "invoices" in both |
| 4.74 | — | — | r3 `reveal` |
| 7.22 | — | — | `underline` r3 "3 साल" |
| 8.58 | — | — | r4 record text `fade` (first line "Personal file पत्राचार") |
| 10.64 | — | — | bracket words appear in r4: `highlight` words 'appointment' then 'nomination' 11.68, 'leave' 12.96 |

