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
## s175
Continues: s174
Section label: PART 8 · MAIL POSTED IN VAN
Idea: the registration document card: value-added service on Speed Post Documents and Parcels, delivery to the addressee only, fee ₹5 + GST per item over postage.
Transition in: cut.
Framing: wide.
Layout: Component: quote-card, adapted: left stays the "Registration" stamp (shrunk, 140–560). Document card (620–1780, 200–1000): source label "Registration · from 1 October 2025" red 36; Georgia 48 lines: "Value-added service on Speed Post Documents and Parcels." · "Delivery to the addressee only." · "Rs. 5 plus applicable GST per item, in addition to postage." Sand gist panel: "सार (gist): हर item पर ₹5 + GST, postage के ऊपर" 42. Source grey 32: "India Post · 1 October 2025".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card shrinks left; document card `reveal` from left with source label |
| 0.38 | — | — | `fade` line 1; 1.54 `highlight` "Documents and Parcels" |
| 5.34 | — | — | `fade` line 2; 6.84 `highlight` "addressee" |
| 8.46 | — | — | `fade` line 3 |
| 9.98 | — | — | `highlight` "Rs. 5 plus applicable GST" |
| 11.70 | — | — | `fade` gist panel + source; hold |

## s176
Continues: no
Section label: PART 8 · MAIL POSTED IN VAN
Idea: each dispatch has a notified latest posting time; the letter-box is cleared at that time.
Transition in: cut.
Framing: wide.
Layout: left `piece:clock-icon` scale 1.4 (200–508, 300–608). Centre-right term "latest posting time" Inter bold 76 (640, 380) + Hindi "अंतिम डाक-समय" 48 grey (y 450). Below: red pill "notify" 48 (640–900, 540–620). Bottom: an ink letter-box icon (200–480, 680–960) with an arrow out to an envelope; caption "उसी समय letter-box से निकासी" 48 (560, 860).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | clock shown; caption "posting का समय" 52 red at top |
| 2.78 | — | — | `words` "latest posting time"; 3.30 `fade` Hindi |
| 4.24 | — | — | `pop` pill "notify" |
| 6.06 | — | — | `draw` letter-box icon + arrow |
| 6.72 | — | — | `fade` caption; hold |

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

