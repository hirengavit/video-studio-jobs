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
## s166
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: two exceptions to the 18 months: possible loss to the department, and pending inquiries/cases.
Transition in: cut.
Framing: wide.
Layout: top small stamp "18 महीने" (scale 0.7, 140–480, 200–420) with "अपवाद" 52 red beside it. Two white cards below (140–930 and 990–1780, y 480–960). Left: rupee icon, "पैसे की ज़िम्मेदारी तय होने तक" 50. Right: padlock-on-file icon, "चल रही जाँच / अधूरा case" 48, then a yellow-bordered line "Head of the Circle की special permission बिना नष्ट नहीं" 44.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp + "अपवाद" on screen; left card `pop` with rupee icon |
| 0.32 | — | — | `fade` "पैसे की ज़िम्मेदारी तय होने तक" |
| 4.20 | — | — | right card `pop` |
| 4.68 | — | — | `fade` "चल रही जाँच / अधूरा case" |
| 8.08 | — | — | `fade` permission line; `highlight` "Head of the Circle" |
| 11.02 | — | — | `underline` "नष्ट नहीं"; hold |

## s167
Continues: no
Section label: PART 8 · MAIL POSTED IN VAN
Idea: unregistered articles posted in the van or office, or received from the Mail Peon, are sorted per instructions.
Transition in: wipe from right, 0.6 s.
Framing: wide, still.
Layout: `piece:rms-mail-van` scale 1.0 centred (360–1560, 470–830) on ink rail line y 860; three small ink envelopes enter its `slot`. Title top (y 240): term "unregistered articles" Inter bold 72, Hindi "बिना registration वाली वस्तुएँ" 44 grey under (y 310). Right bottom pill "Mail Peon से मिले" 44 (1320–1780, 900–980).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | van on rail |
| 0.46 | — | — | `words` term; 0.96 `fade` Hindi |
| 4.20 | — | — | envelopes `slide` from up into slot, stagger 0.2, then `out` at the slot (0.3) |
| 5.50 | — | — | `pop` pill "Mail Peon से मिले" |
| 8.66 | — | — | `fade` caption "निर्देशों के हिसाब से छाँटना" 48 at y 400 left; hold |

## s168
Continues: no
Section label: PART 8 · MAIL POSTED IN VAN
Idea: disposal as the Divisional Head directs: usually one sorting mail bag for each office mail is exchanged with.
Transition in: cut.
Framing: wide.
Layout: top pill (red, white 52) "Divisional Head का तरीका" (560–1360, 200–300). Centre `piece:icon-sorting-case` scale 1.2 (780–1140, 360–672). Three ink arrows fan out right to three small `post-office-front` icons scale 0.35 at x 1500, y 340 / 560 / 780 (sign plates numbered 1, 2, 3). Bottom line (y 920) Hindi 48 "जिस office से डाक बदलती है — हर एक के लिए".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sorting case shown |
| 1.36 | — | — | `pop` Divisional Head pill |
| 5.56 | — | — | three offices `fade`, stagger 0.2 |
| 6.74 | — | — | arrows `draw`, stagger 0.15 |
| 8.08 | — | — | `fade` bottom line; hold |

