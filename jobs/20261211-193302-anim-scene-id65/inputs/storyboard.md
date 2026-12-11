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
## s189
Continues: s188
Section label: PART 9 · COMPUTERISED TMO
Idea: three roles, then System Administrator = overall in-charge; his duties list arrives.
Transition: cut. Framing: wide.
Sub-shots: `#roles` 0 (as s188), `#sa-term` 2.84, `#sa-list` 9.96.
#sa-term: term card (stamp edge) x 360–1560, y 300–620: "System Administrator" / "प्रणाली प्रशासक"; pill "overall in-charge · CTMO" y 720.
#sa-list: white card x 120–1800, y 170–990, red header "System Administrator · 5 ज़िम्मेदारियाँ"; five rows 140 tall (Hindi 44, English terms inline): 1 system और security, passwords · 2 master data: set, staff, transport sectors, route schedules, / mail-agency profiles, due bags, due transfer bags (MDW के हिसाब से) · 3 MIS reports · 4 transmission settings, backup, restore, cleanup · 5 बाकी ज़रूरी reports.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen + badge 1 on; badge 2 "Head Mail Agent" `slide` |
| 1.52 | — | — | badge 3 "Mail Agent" `slide` |
| 2.84 | — | — | cut #sa-term: English on; Hindi `fade` 3.30 |
| 7.62 | — | — | pill `pop` |
| 9.96 | — | — | cut #sa-list: card + 5 rows `fade` stagger 0.12 |
| 12.04 | — | — | row 1 `highlight` |

## s190
Continues: s189
Section label: PART 9 · COMPUTERISED TMO
Idea: SA duties 1–2: passwords; master data and its details.
Transition: cut. Framing: wide, then push toward row 2.
Layout: as s189 #sa-list.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list on, row 1 highlighted |
| 0.50 | — | — | `underline` "passwords" (row 1) |
| 5.54 | {on: '#row-2', zoom: 1.12} by 6.3 | — | row 2 `highlight` words "master data" |
| 7.54 | — | — | `underline` "set" |
| 8.22 | — | — | `underline` "staff" |
| 9.08 | — | — | `underline` "route schedules" |
| 10.06 | — | — | `underline` "due bags"; hold (camera stays) |

## s191
Continues: s190
Section label: PART 9 · COMPUTERISED TMO
Idea: entries follow the MDW; MIS report types (7); backup, restore, cleanup.
Transition: cut. Framing: starts at s190's zoom, returns to wide at 4.0.
Sub-shots: `#sa-list` 0, `#mis` 5.16, `#sa-list` 8.38.
#mis: red title "MIS reports" (Inter 72) with "कई तरह की" (Hindi, grey) beneath, y 230–330; seven white chips (Inter 48) in a 4+3 grid, x 160–1760, y 420–860: sorting-wise · set-wise · post-office-wise · class-wise · sector-wise · mail-wise · total-weight-wise.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.12 on row 2 | — | list on |
| 1.28 | — | — | `highlight` "(MDW के हिसाब से)" |
| 4.00 | wide, ease inOut | — | — |
| 5.16 | wide | — | cut #mis: title on |
| 7.36 | — | — | 7 chips `pop` stagger 0.12 |
| 8.38 | — | — | cut back to #sa-list; row 3 shows a green tick |
| 8.80 | — | — | row 4 `highlight` words "backup" → 9.46 "restore" → 11.70 "cleanup" |

