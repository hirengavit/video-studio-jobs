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
## s134
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: special care for account bags and BO bags; forward bags are arranged in a set order (table on screen); in a mail office, till dispatch…
Transition: cut, sub-shot at 4.30.
Sub-shots: `#care-shot` 0, `#table-shot` 4.30.
Layout care: two yellow-outlined chips centred y 480: "account bags" / "branch office bags" with "खास ध्यान" 56 px.
Table-shot: table card x 140–1780 y 200–980, red header "Forward bags", rows: Section group label col 260 wide: (1) "beat के stations के थैले → तुरंत तय transit bags में" (2) "transit bag तय नहीं → अलग hooks पर, stations के क्रम में" (3) "terminal station के थैले → van के एक सिरे पर, साथ-साथ" (4) Mail office: "dispatch तक in-charge की custody, ताले वाला mail box, चाबी उसी के पास". Rows 44 px, 160 tall.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `pop` chip 1 |
| 1.46 | — | — | `pop` chip 2; 3.10 `fade` "खास ध्यान" |
| 4.30 | wide (table) | — | header + "Section" group label |
| 6.52 | — | — | `reveal` row 1 |
| 8.68 | — | — | `reveal` row 2 |
| 9.48 | — | — | `reveal` row 3 |
| 10.14 | — | — | `fade` "Mail office" group label |
| 11.80 | — | — | `reveal` row 4 (first half "dispatch तक") |

## s135
Continues: s134
Section label: PART 6 · RECEIPT & DISPATCH
Idea: locked mail box, key with the in-charge; then the four steps of closing a transit bag on screen.
Transition: cut, sub-shot at 6.49.
Sub-shots: `#table-shot` 0, `#close-shot` 6.49.
Layout close-shot: Component step-list — title "Transit bag बंद करना" red 60 px; four steps all shown readable: 1 "entries से मिलान" 2 "थैला, डोरी, label, seal" 3 "थैले + mail list अंदर" 4 "label, बंद, seal"; right a `special-mail-bag` scale 0.8 x 1440 y 420.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `highlight` words "ताले वाला mail box" in row 4 |
| 2.66 | — | — | `pop` `key-icon` beside row 4; `highlight` "चाबी उसी के पास" |
| 6.49 | wide (close) | — | title + bag shown |
| 7.17 | — | — | step 1 `slide` |
| 8.19 | — | — | step 2; 8.67 step 3; 9.23 step 4 (stagger to be readable through s136) |

## s136
Continues: s135
Section label: PART 6 · RECEIPT & DISPATCH
Idea: one rule: the transit bag is closed and sealed in the presence and direct supervision of the HSA, Head Mail Guard or Mail Agent.
Transition: cut. Framing: push zoom 1.05 slowly.
Layout: steps hold (dim to #6f6a63 at 2.06); a yellow-outlined band y 860–980 across the bottom: "मौजूदगी + सीधी निगरानी" 52 px; the bag leaves (`out`) at 2.06 and three role pills stack in its place (x 1240–1780, y 300–700).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps hold |
| 2.06 | zoom 1.05 | — | steps `color` to grey; bag `out` |
| 3.15 | — | — | `pop` pill "Head Sorting Assistant" |
| 4.80 | — | — | `pop` "Head Mail Guard"; 6.04 `pop` "Mail Agent" |
| 7.10 | — | — | `fade` band "मौजूदगी" |
| 8.32 | — | — | `fade` "+ सीधी निगरानी"; `highlight` it |

