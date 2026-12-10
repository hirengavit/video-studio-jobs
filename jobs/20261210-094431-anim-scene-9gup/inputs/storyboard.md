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
## s185
Continues: s184
Section label: Part 7 · Mail list की entries
In: cut. Idea: list goes with surplus bags into the bag given for that work; then entry 4 title.
Layout: drawn white-tag `special-mail-bag` (scale 0.7) at base (1450, 960) replaces sack; the sheet `move` down/right into its mouth? (no physics hold; use `fall` onto bag top? keep simple: sheet shrinks, arrow points into bag). At 6.68 sub-shot #four2: badge "4" + title "bundles को ढकने वाले bags".
Sub-shots: #surplus 0, #four2 6.68.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s184 held |
| 0.74 | — | — | loose icon + sack `out`; special-mail-bag `pop` 2.66 |
| 3.26 | — | — | arrow sheet → bag mouth `draw`; tag text "इसी काम का bag" `fade` 4.54 |
| 6.68 | — | — | cut #four2; badge "4" shown |
| 7.42 | — | — | title `words` |

## s186
Continues: s185
Section label: Part 7 · Mail list की entries
In: cut. Idea: bag put over paid station bundles or registered bundles → HSA is told; done by Sorting Assistant or Registration Sorting Assistant.
Layout: title up (y 220). Left: two drawn bundles (ink-tied letter stacks) labelled "Paid station bundle" and "Registered bundle" at y 560, a bag outline `insured-letter-bag` (scale 0.6) above them. Right: flow card (1000–1780, 340–900): "Sorting Assistant / Registration Sorting Assistant" → "Head Sorting Assistant को बताया".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | badge + title |
| 0.38 | — | — | bundles `pop` stagger 0.4 (0.38, 1.56) |
| 2.82 | — | — | bag `fall` onto bundles' top, bounce 0.1 |
| 4.52 | — | — | flow card `pop`; "Head Sorting Assistant को बताया" `fade` 4.52 |
| 8.36 | — | — | "Sorting Assistant" `type` |
| 10.10 | — | — | "या Registration Sorting Assistant" `type` |

## s187
Continues: s186
Section label: Part 7 · Mail list की entries
In: cut. Idea: HSA writes their count on that office's mail list — in words and in figures.
Layout: flow card stays left side (shrink: `move` to 100–700); right: `invoice-sheet` (scale 1.7) at (1080, 220) header "Mail list"; one row filled: "गिनती: ______ (शब्दों में)" and "(अंकों में)" — placeholder lines, no invented number.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s186 held |
| 0.30 | — | — | bundles + bag `out`; sheet `slide` from right |
| 3.46 | — | — | header "Mail list" `fade` |
| 4.96 | — | — | "गिनती" row `fade` |
| 6.22 | — | — | "शब्दों में" pill `pop` (yellow-soft) |
| 7.64 | — | — | "अंकों में" pill `pop`; hold |

