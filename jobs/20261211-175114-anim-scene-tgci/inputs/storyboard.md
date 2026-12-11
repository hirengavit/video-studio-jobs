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
## s161
Continues: s160
Section label: PART 7 · WORK-PAPERS
Idea: their papers are checked at duty's end and go to the Record Office in a closed bag entered in the mail list.
Transition in: cut.
Framing: wide, slight push to right card (zoom 1.05 on `#right-card`).
Layout: right card (from s160) gains: line 2 "duty के अंत में जाँच" 46; below in the card `special-mail-bag` scale 0.45 at (1120, 560–760), its tag lettered "R.O." ; `registered-list-sheet` scale 0.5 at (1500, 520–730) band "mail list"; a short ink arrow from list to bag.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push to right card | — | s160 frame |
| 0.46 | — | — | `fade` "duty के अंत में जाँच" |
| 2.78 | — | — | `fade` caption "→ Record Office" 46 under band |
| 4.46 | — | — | `pop` closed bag |
| 6.48 | — | — | `pop` mail list; 7.38 `draw` arrow list → bag; `underline` "mail list"; hold |

## s162
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: the daily report's route (Record Officer → Superintendent) and its source (rough notebooks); its entry rules come on screen.
Transition in: cut.
Framing: wide.
Layout: top row (y 260–560) a chain: `piece:register-book` scale 0.45 (spine label "MS-83") → arrow → pill "Record Officer" → arrow → pill "Superintendent / Superintendent (Sorting)". Left under it `piece:rough-notebook` scale 0.6 with arrow up into the register, label "rough notebooks" 44. From 9.98 a white rules card (900–1780, 620–1000), red band "Entry के नियम" with rows 1–2: "in-charge की देखी या set के सदस्यों की बताई गड़बड़ियाँ" · "हर entry: संबंधित office, section या official + छोटा ब्योरा" (40, wraps two lines each).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | register book "MS-83" with label "Daily report" |
| 1.02 | — | — | `draw` arrow; `pop` "Superintendent…" pill (right end) |
| 5.18 | — | — | `pop` "Record Officer" pill in the middle; `draw` arrows |
| 8.28 | — | — | `pop` rough notebook; `draw` arrow up |
| 9.98 | — | — | `reveal` rules card from up with band |
| 10.76 | — | — | `fade` rows 1–2, stagger 0.6 |

## s163
Continues: s162
Section label: PART 7 · WORK-PAPERS
Idea: entries run in serial numbers, the extract report carries the same number; then the eight occurrences go on screen.
Transition in: cut.
Framing: wide.
Sub-shots: `#rules` 0.00: rules card now full frame (140–1780, 200–1000), four rows: rows 1–2 (from s162) + "लगातार numbers" + "हर extract report पर वही number". `#occ` 8.38: white card (140–1780, 200–1000), red band "Report में आने वाली घटनाएँ · 8"; left column items 1–4 (numbered red badges, Hindi 48): "due bag गायब" · "खराब या असुरक्षित थैला" · "खराब seal" · "गलती से खुला थैला".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 shown |
| 0.46 | — | — | `fade` row 3; 1.36 `highlight` "लगातार numbers" |
| 2.91 | — | — | `fade` row 4; 4.62 `highlight` "वही number" |
| 8.38 | — | — | shot `#occ`: card with band |
| 9.47 | — | — | items 1–4 `fade`, stagger 0.3 |
| 10.81 | — | — | `highlight` "due bag गायब"; hold |

