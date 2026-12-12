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
## s157
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: empty bags received for use: check, turn inside out, then enter; then "when is the abstract complete?"
Transition in: cut.
Framing: wide.
Layout: three-step chain across (y 340–700): `parcel-bag` scale 0.55 at x 300 → "जाँच" label; same bag icon drawn again with ink curved "inside out" arrow loop at x 960 → "अंदर से बाहर उलटना"; register line icon (`form-register` scale 0.45) at x 1560 → "entry". Labels Hindi 50 under each (y 780). Red arrows between. At 8.39 a red question band (140–1780, 880–1000): "Abstract कब पूरा हो?" white 52.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag 1 on screen |
| 3.26 | — | — | `fade` "जाँच"; `draw` arrow 1 |
| 4.18 | — | — | `pop` bag 2; `draw` inside-out loop arrow |
| 5.16 | — | — | `fade` "अंदर से बाहर उलटना" |
| 6.16 | — | — | `draw` arrow 2; `pop` register; 6.46 `fade` "entry" |
| 8.39 | — | — | `slide` question band up; hold |

## s158
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: when the abstract is completed (section vs mail office) and that it must balance.
Transition in: cut.
Framing: wide.
Layout: Component: compare-cards, two cards, no VS disc question line replaced by "Abstract पूरा कब?" 54 red at y 220. Left card (140–930, 300–760), red band "Section": "Mail Guard या Mail Agent" + "terminal station पहुँचने से पहले" 46. Right card (990–1780), yellow band "Mail office": "in-charge" + "दिन का काम बंद करने से पहले". Bottom strip (140–1780, 820–990): "Abstract का total = balance" with ink scales icon.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + left card with band "Section" and its first line (carried from s157's spoken "Section…Mail Guard या Mail Agent") |
| 0.00 | — | — | `fade` "terminal station पहुँचने से पहले" |
| 2.80 | — | — | `pop` right card with band |
| 3.84 | — | — | `fade` "in-charge"; 4.70 `fade` "दिन का काम बंद करने से पहले" |
| 7.38 | — | — | `slide` bottom strip up |
| 8.46 | — | — | `highlight` "balance"; hold |

## s159
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: mail lists are stitched in order and attached to the abstract; then check and deposit.
Transition in: cut.
Framing: wide; push-in 1.0→1.05.
Layout: centre-left `piece:mail-abstract-form` scale 0.6 (260–1100, 300–756). To its right three `registered-list-sheet` scale 0.8 stacked fan (1200–1640, 300–700), bands lettered "mail list" white 34; a dashed ink stitch line joins their left edges; number tags 1, 2, 3 on top. Bottom (140–1780, 860–990): "फिर: जाँच → जमा" 52 with two ticks to come.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | abstract form shown |
| 0.54 | push-in starts | — | `slide` three lists from right, stagger 0.2 |
| 3.10 | — | — | `fade` order tags 1, 2, 3 (stagger 0.15) |
| 3.68 | — | — | `draw` stitch line (0.7) |
| 4.68 | — | — | lists group `move` by [-160, 0] against the form (attached) |
| 6.21 | — | — | `fade` bottom line; 6.45 `draw` tick after "जाँच"; 7.53 `draw` tick after "जमा" |

