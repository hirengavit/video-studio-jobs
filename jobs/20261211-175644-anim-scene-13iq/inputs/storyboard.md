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
## s177
Continues: no
Section label: PART 8 · MAIL POSTED IN VAN
Idea: the two usual posting times, as exact words on two document cards with gists.
Transition in: cut.
Framing: wide.
Layout: title "आम समय: दो" 56 red at y 220. Two white document cards side by side (140–930 and 990–1780, y 300–880), each with a small `clock-icon` scale 0.5 top-right. Left Georgia 54: "6 p.m. for night mails" + gist panel "सार (gist): night mails — शाम 6 बजे" 40. Right Georgia 50: "30 minutes before mail closing for day mails" + gist "सार (gist): day mails — बंद होने से 30 मिनट पहले" 40. Source grey 34 at y 950: "Postal Manual Vol. VII".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + both empty cards |
| 1.92 | — | — | left: `fade` Georgia line |
| 3.58 | — | — | `highlight` "6 p.m."; `fade` gist |
| 4.62 | — | — | right: `fade` Georgia line |
| 6.82 | — | — | `highlight` "30 minutes before"; `fade` gist + source; hold |

## s178
Continues: s177
Section label: PART 8 · MAIL POSTED IN VAN
Idea: these usual times are not every office's fixed closing time; Post Office Regulations 2024 in force from 16 December 2024.
Transition in: cut.
Framing: wide.
Layout: the two cards shrink up (140–1780, 200–560, scale 0.6), a grey note under them "हर office का पक्का closing time नहीं" 48 ("नहीं" underlined). Bottom: term card "Post Office Regulations 2024" Inter bold 64 + Hindi "डाकघर विनियम 2024" 44 (140–1300, 700–960) and `round-postmark` "16.12.2024" (1400–1640, 700–940).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards `move` up, scale to 0.6 |
| 1.42 | — | — | `fade` note; 3.22 `underline` "नहीं" |
| 4.18 | — | — | `pop` term card; `words` name; 5.10 `fade` Hindi |
| 7.40 | — | — | `stamp` postmark "16.12.2024" |
| 9.66 | — | — | `fade` "लागू" caption under postmark; hold |

## s179
Continues: s178
Section label: PART 8 · MAIL POSTED IN VAN
Idea: under these Regulations, Circle, Regional and Divisional Heads may fix public business hours and delivery/dispatch times locally.
Transition in: cut.
Framing: wide.
Layout: Regulations term card shrinks to top-left (140–800, 190–320). Three red pills in a row (y 380–480): "Circle Head", "Regional Head", "Divisional Head" (white 46). Below a white card (140–1780, 560–960) titled "अपने इलाके में तय कर सकते हैं" 48: two rows with icons: building icon "public business के घंटे"; van icon "delivery और dispatch का समय" (Hindi 46). Source grey 32 y 990: "Post Office Regulations 2024, Regulation 4".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card moves to top-left |
| 0.30 | — | — | `pop` "Circle Head" |
| 1.30 | — | — | `pop` "Regional Head" |
| 2.68 | — | — | `pop` "Divisional Head" |
| 3.60 | — | — | `fade` white card with title |
| 5.02 | — | — | `fade` row 1; 7.16 `fade` row 2 + source; hold |

