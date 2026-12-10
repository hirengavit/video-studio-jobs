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
## s219
Continues: s218
Section label: Part 8 · कागज़ पूरे करना और जाँचना
In: cut (sub-shot). Idea: he signs the abstract as proof; then the exam trap. Framing: wide.
Sub-shots: `#ro` 0 (checklist; small `mail-abstract-form` scale 0.2 bottom right with an ink signature path), `#trap` 4.22.
Component: exam-trap — moulded: banner "HSA की जाँच ≠ Record Officer की जाँच"; two cards **Head Sorting Assistant** (stamp "1") and **Record Officer** (stamp "2"), no tricky yellow border on either; remember bar "दोनों जाँच होती हैं, अलग-अलग".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#ro`: mini form on |
| 1.88 | — | — | `write` signature on the form |
| 4.22 | wide | — | cut to `#trap`: banner on |
| 5.72 | — | — | `pop` HSA card |
| 8.08 | — | — | `pop` Record Officer card |
| 10.00 | — | — | `underline` "नहीं लेती" (banner Hindi line) |

## s220
Continues: s219
Section label: Part 8 · कागज़ पूरे करना और जाँचना
In: cut (sub-shot). Idea: both checks happen separately (hold); then the RO's job for the next duty period: hands work-papers to Mail Agent / Head Mail Guard / Mail Guard. Framing: wide.
Sub-shots: `#trap` 0, `#next` 2.98: red pill **Record Officer** left (x 140–560, y 480); `work-paper-bundle` (0.7) centre x 760; three stacked white cards right (x 1150–1800, y 260, 480, 700): **Mail Agent** · **Head Mail Guard** · **Mail Guard**; heading "अगला duty period" (red, 52 px) y 200.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` remember bar "दोनों अलग-अलग" |
| 2.23 | — | — | `highlight` "अलग-अलग" (hold ≥1 s) |
| 2.98 | — | — | cut to `#next`: heading + RO pill on |
| 6.72 | — | — | `pop` bundle; `draw` arrow → |
| 8.28 | — | — | `fade` Mail Agent; 9.28 Head Mail Guard; 11.08 Mail Guard |

## s221
Continues: s220
Section label: Part 8 · कागज़ पूरे करना और जाँचना
In: cut. Idea: for set entries and stamping; he checks the prepared papers and labels, then stamps the daily report. Framing: wide → medium on report.
Layout: under the bundle a grey line "तय entries + stamping" (40 px) y 760; `invoice-sheet` (0.7) bottom right x 1500–1710, y 700–980 with MS-83 tag "Daily report".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` "तय entries" |
| 1.36 | — | — | `fade` "+ stamping" |
| 2.88 | — | — | `pulse` bundle; `fade` "कागज़ + labels ✓" chip |
| 8.38 | {on '#report', zoom 1.15} | — | `fade` invoice-sheet |
| 9.74 | — | — | `stamp` round red postmark "जाँचा गया" on the report |

