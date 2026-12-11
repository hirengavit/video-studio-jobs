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
## s209
Continues: no
Section label: PART 10 · BEFORE LEAVING
Idea: the two endings, as a table.
Transition: cut. Framing: wide.
Layout: heading "दो हालात" y 230; table card x 120–1800, y 300–900: col A (520 wide, red header "हालत") | col B ("क्या करना"). Row 1: "Reliever नहीं" | "कमरा बंद, चाबी personal custody में" + `key-icon`. Row 2: "अगला set" | "deposit mails mail list में, charge सौंपना".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 1.54 | — | — | table with both rows `fade` |
| 2.80 | — | — | row 1 `highlight` words "Reliever नहीं" |
| 6.12 | — | — | `underline` "कमरा बंद" |
| 7.38 | — | — | key icon `pop`; `underline` "personal custody" 8.18 |
| 9.58 | — | — | row 2 `highlight` words "अगला set" |

## s210
Continues: s209
Section label: PART 10 · BEFORE LEAVING
Idea: row 2; then the key term Deposit mails.
Transition: cut. Framing: wide.
Sub-shots: `#ends` 0, `#deposit` 5.92.
#deposit: term card x 360–1560, y 260–600: "Deposit mails" / "जमा डाक"; white meaning card y 660–900: "वो डाक जो बाद में निपटाने के लिए office में रखी है".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table on |
| 0.18 | — | — | `underline` "deposit mails" |
| 1.36 | — | — | `highlight` "mail list में" |
| 4.20 | — | — | `underline` "charge सौंपना" |
| 5.92 | — | — | cut #deposit: English on; Hindi `fade` 6.48 |
| 7.70 | — | — | meaning `fade`; `highlight` "बाद में निपटाने" 9.20 |

## s211
Continues: no
Section label: PART 10 · BEFORE LEAVING
Idea: lying in the room ≠ handed over; handover = mail list entry. Then the portfolio.
Transition: cut. Framing: wide.
Sub-shots: `#handover` 0, `#portfolio` 7.45.
#handover: two rows (Hindi 60): y 380 "कमरे में पड़ी डाक = सौंपना" ; y 620 "सौंपना = mail list की entry" with `registered-list-sheet` (scale 0.45) at right.
#portfolio: `portfolio-case` (scale 1.6) centred x 960 y 620; label "Section का portfolio" y 230; `key-icon` at x 1500 y 700.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 on |
| 1.46 | — | — | `strike` row 1 (slate); slate cross `draw` 2.52 |
| 3.28 | — | — | row 2 `fade`; sheet `pop` 4.98 |
| 5.90 | — | — | green tick `draw` by row 2 |
| 7.45 | — | — | cut #portfolio: case on; label `fade` 9.77 |
| 10.95 | — | — | `pulse` #lock |
| 12.21 | — | — | key `pop` |

