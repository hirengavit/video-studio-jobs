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
## s132
Continues: s131
Section label: PART 6 · RECEIPT & DISPATCH
Idea: otherwise the Mail Peon's Book, MS-28; sections keep blank mail list forms for the third copy.
Transition: cut. Framing: wide.
Layout: row 2: "बाकी →" + term "Mail Peon's Book" Inter bold 52 + `form-number-stamp` scale 0.6 "MS-28". Row 3 y 800: "तीसरी copy: mail list के खाली forms" 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout holds |
| 0.56 | — | — | `fade` "Mail Peon's Book" |
| 2.30 | — | — | `stamp` MS-28 card |
| 5.42 | — | — | `fade` row 3 |
| 8.12 | — | — | `highlight` words "खाली forms" |

## s133
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: the Mail Guard/Agent opens a transit bag addressed to him himself and tallies the bags inside with its mail list.
Transition: cut. Framing: wide.
Layout: big `special-mail-bag` scale 1.2 (432×552) at x 240 y 300, tag "Transit bag"; three small bags (scale 0.35) to its right x 800–1200 y 640, hidden; `registered-list-sheet` scale 1.2 x 1400 y 300 band "Mail list". Text y 220 "अपने नाम का → खुद खोलना" 52 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | transit bag shown, tag types |
| 0.42 | — | — | `fade` header text |
| 5.86 | — | — | `out` seal on bag (seal fades); `fade` "खोला" |
| 6.74 | — | — | small bags `slide` from left, stagger 0.2 |
| 8.92 | — | — | list `slide`; 10.04 `draw` tick lines matching bags→list |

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

