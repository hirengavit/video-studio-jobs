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
## s194
Continues: no
Section label: PART 9 · COMPUTERISED TMO
Idea: five mandatory reports before closing the set; then set closed on time, note or report sent. Shows the remaining other duties (screen 2 of 2) at the bottom.
Transition: cut. Framing: wide.
Layout: key-fact stamp (`form-number-stamp` scale 1.3) left x 120–744, y 220–610: "5 ज़रूरी reports"; right white card x 820–1800, y 180–760, five rows (Inter 46): attendance · due bags not received · due bags not dispatched · due bags missing from opened TBs · due bags not included in closed TBs. Bottom sand band x 120–1800, y 800–980 "(2/2)": कम-ज़्यादा का कारण remarks में · ज़रूरत पर अतिरिक्त खाली थैले · set समय पर बंद, note या report.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card frame + header "Set बंद करने से पहले" on |
| 2.08 | — | — | stamp `stamp` |
| 4.82 | — | — | 5 rows `fade` stagger 0.15 |
| 5.96 | — | — | band `slide` from down with its 3 items |
| 8.06 | — | — | `highlight` "set समय पर बंद, note या report" |

## s195
Continues: s194
Section label: PART 9 · COMPUTERISED TMO
Idea: who gets the note or report; if no SA, Head Mail Agent runs his options.
Transition: cut. Framing: wide.
Sub-shots: `#list` 0 (s194), `#to` 0.40, `#stand-in` 9.42.
#to: heading "note या report किसे" y 230; two white cards x 140–920 and 1000–1780, y 340–760: "Senior Superintendent / Superintendent of RMS" (Inter 52) | "Head Record Officer / Sub Record Officer" (Inter 52); grey "या" disc between.
#stand-in: two `role-badge` (scale 1.6): "System Administrator" x 260 y 440 struck slate; arrow → "Head Mail Agent" x 1100 y 440; caption "options चलाता है" y 700.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s194 layout |
| 0.40 | — | — | cut #to; heading on; card 1 `fade` |
| 5.02 | — | — | card 2 `fade` |
| 9.42 | — | — | cut #stand-in; SA badge on |
| 11.02 | — | — | `strike` SA badge (slate) |
| 12.48 | — | — | arrow `draw`; HMA badge `pop` 12.90; caption `fade` 14.22 |

## s196
Continues: s195
Section label: PART 9 · COMPUTERISED TMO
Idea: exception (login/logout details in MIS stay with SA); then Mail Agent's duties, screen A (1–4).
Transition: cut. Framing: wide.
Sub-shots: `#stand-in` 0, `#ma` 5.64.
#stand-in adds a slate chip under the caption: "छोड़कर: MIS reports में login / logout details".
#ma: term card top x 120–1800, y 170–380: "Mail Agent" / "डाक अभिकर्ता" (left) + grey "11 काम · 1/3" (right). White list card y 420–990: 1 दी गई जगह पर काम · 2 अपना password गुप्त · 3 अपने transport और service numbers से थैले लेना · 4 अपने transit bags खोलना.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stand-in layout on |
| 0.46 | — | — | slate chip `fade`; `strike` words "login / logout" 3.12 |
| 5.64 | — | — | cut #ma; term English on; Hindi `fade` 6.18 |
| 7.56 | — | — | rows 1–4 `fade` stagger 0.15 |
| 8.72 | — | — | row 1 `highlight` |

