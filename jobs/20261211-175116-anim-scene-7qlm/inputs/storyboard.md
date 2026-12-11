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
## s001
Continues: no
Section label: INTRODUCTION · RMS DUTIES
Idea: the topic, hooked at once: a real RMS mail coach with the two titles beside it.
In: cut (video start). Framing: wide; slow push-in 1.0→1.05 over the scene.
Layout: Photo: rms-mail-van-railway as a paper cut-out (white border, `vs-cutout`, tilted −2°) left, x 120–900, y 260–840, grey credit under it. Right column x 1000–1800: "Mail Guard" (Inter bold 96) y 400 with "डाक रक्षक" (56, grey) y 470; "Mail Agent" y 640 with "डाक अभिकर्ता" y 710; "के कर्तव्य" (red heading, 64) y 840. "RMS" red pill y 220 right.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide, push-in starts | — | photo + "Mail Guard & Mail Agent" headings already on screen (hook) |
| 0.50 | — | — | Hindi lines fade under each term |
| 3.90 | — | — | "के कर्तव्य" words in |
| 6.56 | — | — | "RMS" pill pops; `type` "Railway Mail Service" under it (grey 44) |
| 7.80 | — | — | hold to cut |

## s002
Continues: no
Section label: INTRODUCTION · RMS DUTIES
Idea: RMS carries mail by four routes; its offices receive, exchange and send mail on.
In: cut. Framing: wide, static.
Layout: four icon tiles in a row y 260–560 (x 160, 580, 1000, 1420; 340 wide): rail (piece rms-mail-van at scale 0.25), road (ink truck), river (ink boat), air (ink plane); Hindi labels रेल · सड़क · नदी · हवाई (52) under each. Lower band y 700–900: three verbs in a chain with red arrows: लेना → बदलना → आगे भेजना.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | रेल tile already shown (carried from s001's last word) |
| 0.00 | — | — | सड़क tile `pop` |
| 0.64 | — | — | नदी tile `pop` |
| 1.34 | — | — | हवाई tile `pop` |
| 6.76 | — | — | "लेना" `fade` |
| 7.68 | — | — | arrow `draw`, "बदलना" `fade` |
| 9.36 | — | — | arrow `draw`, "आगे भेजना" `fade`; hold |

## s003
Continues: no
Section label: INTRODUCTION · RMS DUTIES
Idea: mail handed into a set's charge is the Mail Guard's and Mail Agent's responsibility.
In: cut. Framing: wide; camera eases to zoom 1.04 on the bag at 4.6.
Layout: special-mail-bag (scale 0.9) centre-left x 520, base y 860, with a red tag "charge"; right x 1000–1800: two term cards stacked (Mail Guard / डाक रक्षक y 330; Mail Agent / डाक अभिकर्ता y 600), joined to the bag by a red bracket.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag on screen, ink ground line |
| 0.58 | — | — | tag "set का charge" `pop` on the cord |
| 3.94 | — | — | Hindi "ज़िम्मेदार" (heading red 60) `fade` above cards y 220 |
| 4.80 | — | — | Mail Guard card `slide` from right |
| 6.00 | — | — | Mail Agent card `slide` from right; bracket `draw` |
| 7.61 | zoom 1.0 | — | grey line "एक duty के क्रम में" `fade` y 920; hold |

