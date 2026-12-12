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
## s013
Continues: no
Section label: PART 1 · RMS UNITS
Idea: a closed forward bag passes through a unit unopened.
In: cut. Framing: wide.
Layout: post-office-front (scale 1.3, sign "TMO") centre x 960, base y 820; a dashed ink path from x 160 to x 1760 at y 760 passing through its door; special-mail-bag (scale 0.45) moves along. Term top: "Closed forward bag" (Inter bold 80) y 230, "बंद आगे जाने वाला थैला" grey y 300. Bottom y 930: "डाक वहाँ नहीं छँटती".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | building + path + term "Closed forward bag" |
| 0.50 | — | — | Hindi under term `fade` |
| 3.26 | — | — | bag `fade` at x 260, `move` by [700,0] to the door (dur 1.0) |
| 4.58 | — | — | bag `move` by [700,0] out the right (still closed); arrow head `draw` |
| 6.90 | — | — | bottom line `fade`; `underline` "नहीं" at 7.86 |

## s014
Continues: no
Section label: PART 1 · RMS UNITS
Idea: two meanings of "sorting".
In: cut. Framing: wide.
Component: compare-cards — adapt: question "Sorting = ?" with Hindi "sorting शब्द के दो अर्थ"; left card red band "TMO", body: icon of three bags with arrows + "थैलों को छाँटकर आगे भेजना"; right card yellow band "Sorting mail office", body: icon-sorting-case + "अलग-अलग letters छाँटना". Drop VS disc text facts; no takeaway yet.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question line on screen |
| 1.38 | — | — | Hindi "दो अर्थ" `fade` |
| 3.06 | — | — | left card `slide` from left |
| 4.72 | — | — | left text `fade`; bags icon `draw` |
| 7.20 | — | — | right card `slide` from right |
| 9.86 | — | — | right text `fade`, sorting case `draw` |

## s015
Continues: s014
Section label: PART 1 · RMS UNITS
Idea: TMO sorts bags, not letters; then lead into set and trip.
In: cut. Framing: wide.
Layout: compare cards as s014; takeaway band y 900: "TMO: letters नहीं, थैले". At 3.96 sub-shot `#settrip`: two term cards side by side (x 160–900, x 1020–1760, y 300–700): "Set" / "दल" and "Trip" / "फेरा".
Sub-shots: [0, '#compare'], [3.96, '#settrip'].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | compare cards |
| 0.98 | — | — | band `fade`, "letters" `strike` (slate) at 1.48 |
| 2.32 | — | — | `highlight` "थैले" |
| 3.96 | — | — | cut; Set card `pop` |
| 4.84 | — | — | Trip card `pop` |
| 6.25 | — | — | Set card `pulse`; line "Section का set" grey y 800 `fade` |

