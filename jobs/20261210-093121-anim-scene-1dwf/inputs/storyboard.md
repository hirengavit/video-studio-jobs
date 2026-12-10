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
## s066
Continues: s065 · In: cut · Section label: Part 3 · Set की books, portfolio और stationery
Idea: pages are numbered in order; Guidance Book 100; removing a page = serious offence, up to dismissal.
Layout: #numbers as s065; warning strip x 260–1660, y 880–990 (cream #f3ead6, slate outline).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both books, Order Book "200 pages" stamp |
| 0.54 | — | — | "क्रम से numbered" grey 40 `fade` under it |
| 1.38 | — | — | Guidance stamp `pop`; 2.44 "100 pages" `type` |
| 3.96 | — | — | warning strip `reveal` from left: "page निकालना = गंभीर अपराध" |
| 7.78 | — | — | "dismissal तक" `stamp` in slate at right of strip |
| 9.70 | {zoom 1.04} | — | slow push, hold |

## s067
Continues: s066 · In: cut · Section label: Part 3 · Set की books, portfolio और stationery
Idea: serial numbers show a missing page; remember the pair 200 / 100.
Layout: the strip swaps to a row of five small page tiles "1 2 3 _ 5" (white, ink) at y 900; camera returns to 1.0.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {zoom 1.04} | — | as s066 end |
| 0.40 | {zoom 1} | — | strip `out`; tiles `pop` stagger 0.1 |
| 2.36 | — | — | gap tile outline `color` to highlight #f2b705; "?" `pop` |
| 3.56 | — | — | `pulse` Order Book stamp |
| 4.94 | — | — | `pulse` Guidance stamp |
| 6.84 | — | — | `underline` both stamps' numbers (one annotation) ; hold to cut |

## s068
Continues: no · In: cut · Section label: Part 3 · Set की books, portfolio और stationery
Idea: extra books for Record Offices and SROs: the list, all items.
Layout: two columns. Left card x 120–1060, y 200–980: head "Record Office और SRO" red 52 + key terms "Record Office / अभिलेख कार्यालय", list rows (48 px English + Hindi 36 where needed): Postal Manual Volumes II, III, IV, V, VII · Book of Standard Printed Forms · Fundamental और Supplementary Rules · General Provident Fund Rules. Right card x 1120–1800 (cream) reserved for Head Record Office (s069). Three `regulations-book` small (0.45) stacked icon at card top right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card + head shown |
| 2.04 | — | — | "Sub-record Office / उप अभिलेख कार्यालय" `fade` under head |
| 5.98 | — | — | list rows 2–4 `fade` (dimmed grey, waiting) stagger 0.2 |
| 8.00 | — | — | row 1 "Postal Manual Volumes II, III, IV, V, VII" `fade` full ink |
| 9.06 | — | — | `highlight` "5 volumes" chip |

