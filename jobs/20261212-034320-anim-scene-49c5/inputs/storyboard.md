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
## s053
Continues: no
Section label: PART 3 · MAIL ATTENDANT
Idea: Part 3 opens: the Mail Attendant, the official seen at the station.
Transition in: wipe from right. Framing: wide, static.
Component: chapter-title — kicker "PART 3 · भाग 3", English title "Mail Attendant", Hindi "डाक परिचर" in red with yellow underline, subtitle "Station का official", dots "3 / 10". Replace the right-hand stamp's icon window with the photo (fallback: stamp with ink `rms-mail-van` icon).
Photo: indian-railway-mail-loading — paper cut-out, white border, 2° tilt, right half (x 1060–1780, y 220–760), credit beneath.
Layout: title block x 140–980, y 260–760.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, title block and photo frame already on |
| 3.46 | — | — | `pulse` "Mail Attendant"; Hindi `fade` 3.96 |
| 4.62 | — | — | `underline` under Hindi (dur 0.5) |
| 7.48 | push-in to 1.04 on photo over 1.2 s | — | `fade` caption "post office · station" under photo; hold to cut |

## s054
Continues: no
Section label: PART 3 · MAIL ATTENDANT
Idea: where Mail Attendants are posted; then their three jobs begin.
Transition in: cut. Framing: wide.
Layout: shot `#where` (0–7.20): `post-office-front` (scale 1.1, x 420, base y 760) beside a drawn platform line with a station-name board (x 1000–1700); green tick chip "station पर या पास post office ✓" under the PO; slate chip "mail office ✗" right; source "Postal Manual Vol. VI Part III" grey y 940. Shot `#jobs` (7.20–): white card x 160–1760, y 180–960, heading "Mail Attendant के 3 काम", rows 1–3 numbered red badges.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | PO front and platform on; tick chip on |
| 0.42 | — | — | `pop` slate chip "mail office ✗" with slate cross `draw` 1.06 |
| 2.38 | — | — | `fade` term "Mail Attendants" big centre-top y 220, Hindi "डाक परिचर" 2.88 |
| 4.68 | — | — | `fade` source line |
| 7.20 | cut to `#jobs` | — | card + heading on |
| 8.56 | — | — | `slide` up row 1 "post office ↔ station: डाक ले जाना" with ink icon PO→station arrow; hold |

## s055
Continues: s054
Section label: PART 3 · MAIL ATTENDANT
Idea: jobs 2 and 3, then the difference: RMS set in-charge vs Mail Attendant.
Transition in: cut. Framing: wide.
Component (shot `#diff`): compare-cards — left red band "Mail Guard / Mail Agent", Hindi "डाक रक्षक / डाक अभिकर्ता", fact "RMS set का in-charge"; right yellow band "Mail Attendant", "डाक परिचर", fact "post office की तरफ़ से"; drop takeaway.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | jobs card with row 1 |
| 0.98 | — | — | `slide` up row 2 "RMS से थैले बदलना" (bag ⇄ bag icon) |
| 2.52 | — | — | `slide` up row 3 "station letter-boxes से डाक निकालना" |
| 5.71 | cut to `#diff` | — | question "फर्क साफ़ रखिए" (Hindi only) and both card frames on |
| 6.83 | — | — | left card text `fade` |
| 9.85 | — | — | `highlight` "RMS set का in-charge"; hold |

