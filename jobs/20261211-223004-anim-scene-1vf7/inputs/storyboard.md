# Storyboard: Mail Guard और Mail Agent के कर्तव्य (RULES · RMS)

No character anywhere: no host rig, no person on screen. Every scene is an animated lecture slide on the cream canvas (#fbf7ee) under the kit's fixed frame (grey section label top left, red series pill top right; the app draws both). Usable area under the frame: x 100–1820, y 160–1000. Postal terms in English (Inter bold) with the Hindi translation 0.5 s later beneath (Noto Sans Devanagari, ≥ 40 px, lighter); everything else in Hindi only. Text ≥ 44 px. Allowed transitions: cut, fade, wipe. Denied moves: smear, ticker, scatter, spin, float, wiggle, shake, bounce, flip, letters.

## Shared

**Series tag:** RULES · RMS (every scene).

**Section labels** (English, per part; set as `Section label:` in each scene):
- s001–s007: INTRODUCTION · RMS DUTIES
- s008–s033: PART 1 · RMS UNITS
- s034–s048: PART 2 · DUTIES & CUSTODY
- s049–s052: RECAP · PARTS 1–2
- s053–s071: PART 3 · MAIL ATTENDANT
- s072–s096: PART 4 · ATTENDANCE & CHARGE
- s097–s100: RECAP · PARTS 3–4
- s101–s125: PART 5 · VAN ENTRY & SAFETY
- s126–s142: PART 6 · RECEIPT & DISPATCH
- s143–s146: RECAP · PARTS 5–6
- s147–s166: PART 7 · WORK-PAPERS
- s167–s180: PART 8 · MAIL POSTED IN VAN
- s181–s185: RECAP · PARTS 7–8
- s186–s200: PART 9 · COMPUTERISED TMO
- s201–s217: PART 10 · BEFORE LEAVING
- s218–s222: RECAP · PARTS 9–10
- s223–s231: KEY POINTS
- s232: CLOSE

**Recurring card styles** (drawn in scenes, same every time):
- *Term card*: English term Inter bold 96 px ink, Hindi translation 56 px #6f6a63 under it, on a white card with a perforated red stamp edge; Hindi fades 0.5 s after the English lands.
- *Document card*: white card, #ead9a8 border, exact English in Georgia 50–56 px, source in grey 36 px beneath, "सार (gist)" Hindi line in a sand (#f3ead6) panel under it; phrase being explained gets `highlight` (#fde9a6) on its word.
- *Key-fact stamp*: `piece:form-number-stamp` at scale 1.4–1.8, 3–5 words in white Inter/Devanagari inside.
- *Table card*: white card, red (#9e1b1b) header row with white heads, cream/white alternating rows, Hindi ≥ 40 px; rows arrive on their spoken words.
- *Recap envelope*: Component `recap-card`, 3–5 rows, green tick (#2e7d4f) drawn on each keyword as said, 1 s hold after the last.
- Wrong versions: slate #4b4f58 strike-through + slate cross. Red is never "wrong".
- Sources in grey 34–36 px under each card (Postal Manual Vol. V / VII / VI Part III, Post Office Act 2023 s.16(2), Post Office Rules 2024, Post Office Regulations 2024, as the scene's rule is from).

**Pieces** (library reuse unless marked NEW; details in shared.json):
- `rms-mail-van` (reuse) — THE recurring picture: red RMS coach, side view, facing right, door `#door` at left, platform-side barred window, slot, blank `#notice`. Shown at scale 1.0–1.3, base on a thin ink rail line at y 860. Same size and place (centred, x 360–1560) in every scene that uses it full-frame.
- `van-window-shutter` (NEW) — sand slatted shutter that slides down over the van's window on "खिड़की बंद".
- `mail-van-cage-tb` (reuse) — inside the coach: hooks, Cage TB, locked mail box.
- `special-mail-bag` (reuse) — sealed closed bag / transit bag / forward bag. `parcel-bag` (reuse) — open/empty bag.
- `portfolio-case` (reuse) — the set's portfolio. `mail-abstract-form` (reuse) — M-42/M-43. `form-number-stamp` (reuse) — form numbers and key-fact stamps. `register-book` (reuse) — daily report / order book. `registered-list-sheet` (reuse) — mail list, due mail list. `system-screen-icon` (reuse) — CTMO computer. `post-office-front` (reuse) — station post office / mail office.
- Also reused: `form-register`, `rough-notebook`, `icon-sorting-case`, `postman-bag-icon`, `duty-hours-bar` (overtime, s025–s026).
- NEW: `station-mail-box-two-locks`, `handbag-bedding-roll`, `stove-icon`, `round-postmark`, `role-badge`, `clock-icon`, `key-icon`.

No sets (no character, no place he stands in). Photos: `photo:rms-mail-van-railway` (library, s001/s008 opener and s232), `photo:mail-bags-heap` (library), `photo:post-office-counter-scale` is not Indian TMO: not used. New: `indian-railway-mail-loading` (materials.json); scenes that use it draw the van with bags instead if it is not found.

## Continuity

- No character. The "world" is the slide canvas; the recurring mail van always faces right, mail and arrows move left → right (receipt on the left, dispatch on the right) throughout.
- Scenes that build on the same card or table carry on with `Continues: sNNN` and a `cut`; a new idea in the same part enters with a `cut` too (fast, lecture-deck rhythm); a new part starts with a `wipe` from right on its chapter-title scene; a recap enters with a `fade`.
- The van's state carries: window shut (s115–s116) and the carrier's slate cross at the door only within Part 5; every later van starts with door and window in their normal drawn state (a new scene, a new moment).
- Nothing leaves before the cut; every 0.00 row shows the scene's anchor (title, card or carried-over layout).
## s181
Continues: no
Section label: RECAP · PARTS 7–8
Idea: recap begins: M-42 is the section's abstract, M-43 the mail office's.
Transition in: fade, 0.5 s.
Framing: wide, still.
Layout: Component: recap-card, title "Part 7 और 8" on the flap, seal "8"; rows of 4 per screen across s181–s182, then fresh cards s183–s185. Envelope card (200–1720, 180–1000). Rows (English Inter bold 52 + Hindi 40 + yellow pill at right): "M-42" | "transit section" ; "M-43" | "mail office" ; "MS-83" ; "MS-28".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap title "RECAP · दोहराव" |
| 1.40 | — | — | four empty row lines `fade`, stagger 0.1 |
| 5.50 | — | — | `fade` row 1 "M-42" + pill "transit section का abstract"; `draw` green tick |
| 8.30 | — | — | `fade` row 2 "M-43" + pill "mail office का abstract"; `draw` tick |

## s182
Continues: s181
Section label: RECAP · PARTS 7–8
Idea: MS-83, MS-28, and the abstract's two parts Mails and Bags; due-bag info.
Transition in: cut.
Framing: wide.
Sub-shots: `#rc1` 0.00 (s181 card); `#rc2` 5.34: second envelope with rows "Abstract: Mails + Bags" and "due bags की जानकारी".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked |
| 0.00 | — | — | `fade` row 3 "MS-83" + pill "daily report"; 0.96 `draw` tick |
| 2.36 | — | — | `fade` row 4 "MS-28" + pill "Mail Peon's Book"; 4.24 `draw` tick |
| 5.34 | — | — | shot `#rc2`: new envelope, empty rows |
| 7.42 | — | — | `fade` row "Mails + Bags"; 8.24 `draw` tick |
| 9.26 | — | — | `fade` row "due bags की जानकारी" (tick in s183) |

## s183
Continues: s182
Section label: RECAP · PARTS 7–8
Idea: Record Officer fills due-bag info before giving the abstract; section abstract complete before terminal station; exempt staff's checked papers in a closed bag on the mail list.
Transition in: cut.
Framing: wide.
Layout: second envelope continues; rows 3–4: "Section abstract" + pill "terminal station से पहले"; "छूट वाले papers" + pill "बंद थैला, mail list में".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 shown |
| 0.00 | — | — | `fade` pill "Record Officer, देने से पहले" on row 2 |
| 2.44 | — | — | `draw` tick row 2 |
| 3.36 | — | — | `fade` row 3; 6.96 `draw` tick |
| 7.32 | — | — | `fade` row 4 |
| 11.84 | — | — | `draw` tick row 4; hold |

