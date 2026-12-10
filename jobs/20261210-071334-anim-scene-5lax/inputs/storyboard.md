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
## s001
Continues: no · Section label: आज का topic · In: fade 0.4
Idea: the topic's three records, already on screen as the hook, and that they are the RMS's books of account.
Framing: wide, slow push-in 1.0 → 1.04 over the scene.
Layout: left title stack x 140–1080: "Mail abstract" (y 330, Inter bold 96, red) / "डाक सार" (y 400, 44, grey); "Daily report" (y 520) / "दैनिक रिपोर्ट" (y 590); "Records" (y 710) / "अभिलेख" (y 780). Right: Photo: rms-mail-van-railway-cutout, paper cut-out, white border, tilt −2°, x 1120–1800, y 260–770, grey caption "RMS mail van · Railway Mail Service" y 820. Bottom band y 880–980 (cream #f3ead6): "RMS · sorting और transit काम का हिसाब" (48).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.0 | — | all three English terms + photo already on; Hindi lines fade at 0.3 |
| 1.42 | — | — | `highlight` "Mail abstract" |
| 3.56 | — | — | `highlight` "Daily report" |
| 4.84 | — | — | `highlight` "Records" |
| 5.98 | — | — | bottom band `reveal` from left, "RMS" bold |
| 7.86 | → zoom 1.04 | — | `underline` words "transit" |

## s002
Continues: no · In: cut
Idea: what the records account for: received, sent, in hand, and what went wrong.
Framing: wide.
Layout: heading "एक set का हिसाब-किताब" y 230 (red, 64, centred). Four white tiles 380×420 at x 120, 545, 970, 1395, y 330–750: ink icons (envelope with arrow in / envelope with arrow out / stacked envelopes / slate warning triangle), word below at 52: "पाया", "भेजा", "बचा", "गड़बड़ी".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on; four tile outlines already drawn |
| 1.78 | — | — | tile 1 icon `draw` + "पाया" `fade` |
| 2.74 | — | — | tile 2 `draw` + "भेजा" |
| 4.24 | — | — | tile 3 `draw` + "बचा" |
| 7.34 | — | — | tile 4 warning icon `pop` + "गड़बड़ी" (slate) |
| 8.40 | — | — | hold |

## s003
Continues: no · In: cut
Idea: records → Department checks the work → if something goes missing, responsibility is fixed.
Framing: wide; push-in 1.0 → 1.05 on the right panel at 9.42.
Layout: left: Photo: government-files-red-tape (cut-out, tilt 1.5°, x 120–700, y 220–640; fallback `work-paper-bundle` scale 1.4) label "records" 52 below. Middle: magnifier ink icon x 860, y 380 + "Department काम जाँचता है" (44) y 600. Right panel x 1180–1800: `special-mail-bag` scale 0.6, an envelope icon, a document icon in a row y 300–520; slate "गुम?" y 620; red arrow down to stamp-edge pill "ज़िम्मेदारी तय" y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo already on |
| 1.00 | — | — | "records" `fade` |
| 3.44 | — | — | magnifier `draw`, line `fade` |
| 6.14 | — | — | bag `pop`; 7.08 envelope `pop`; 7.82 document `pop` |
| 8.22 | — | — | "गुम?" `fade` |
| 9.42 | push-in on right | — | arrow `draw`, pill `stamp` |

