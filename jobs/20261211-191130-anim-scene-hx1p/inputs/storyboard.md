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
## s199
Continues: no
Section label: PART 9 · COMPUTERISED TMO
Idea: Mail Agent screen C (9–11): close-day function, reports, mail-agency summary to Head Mail Agent.
Transition: cut. Framing: wide.
Layout: term strip as s196 ("11 काम · 3/3") y 170–380; list card y 420–990: 9 अगले set के थैले sector-wise या Mail-Agent-wise · 10 close-day function · 11 reports और mail-agency summary → Head Mail Agent.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip + rows 9–11 on |
| 1.08 | — | — | row 10 `highlight` words "close-day function" |
| 4.26 | — | — | row 11 `highlight` words "reports" |
| 6.50 | — | — | `underline` "mail-agency summary" |
| 8.00 | — | — | small `role-badge` "Head Mail Agent" `slide` from right at row 11's end |
| 10.76 | — | — | "+ दो lists" amber pill `pop` under row 11 |

## s200
Continues: s199
Section label: PART 9 · COMPUTERISED TMO
Idea: the two lists with the summary.
Transition: cut. Framing: wide.
Layout: replaces the list area (y 420–990) with two white document cards x 140–920 and 1000–1780: "due bags not dispatched" (Inter 52) / "भेजे नहीं गए due bags" (Hindi 42 grey); "bags received but not dispatched" / "आए, पर भेजे नहीं गए थैले". Term strip stays.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | strip on; card 1 `fade` with its English |
| 0.66 | — | — | card 1 Hindi `fade` |
| 2.96 | — | — | card 2 `fade`; Hindi 3.44 |
| 4.80 | — | — | `underline` "not dispatched" on both, stagger 0.2; hold |

## s201
Continues: no
Section label: PART 10 · BEFORE LEAVING
Idea: Part 10 opens: end-of-duty work, Rule 115, for mail van and TMO.
Transition: wipe from right. Framing: wide.
Component: chapter-title — kicker "PART 10 · भाग 10", English "Before leaving", Hindi "Van या office छोड़ने से पहले" red with yellow underline, dots "10 / 10"; stamp icon `portfolio-case`, value "10". Under the title two chips (y 760): "mail van" with small `rms-mail-van` (scale 0.2) · "TMO". Source grey y 900: Postal Manual Vol. VII · Rule 115.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, title, stamp on |
| 1.11 | — | — | Hindi title `type`; `underline` 2.59 |
| 4.53 | — | — | `round-postmark` `stamp` x 1500 y 820 "Rule 115" |
| 6.31 | — | — | chip "mail van" `pop` |
| 7.57 | — | — | chip "TMO" `pop`; hold |

