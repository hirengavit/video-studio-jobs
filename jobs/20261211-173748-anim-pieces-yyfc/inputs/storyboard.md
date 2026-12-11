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

## s004
Continues: no
Section label: INTRODUCTION · RMS DUTIES
Idea: the whole duty as a timeline of four stages.
In: cut. Framing: wide, static.
Component: timeline — adapt: no years; four stage cards on a cream track (x 160–1760, y 420) that fills red as each arrives; card texts Hindi only with terms inline: 1 "समय पर पहुँचना + charge लेना" · 2 "थैले लेना, सँभालना, आगे भेजना" · 3 "हर काम का record" · 4 "जाँच, सुरक्षा, charge सौंपना" (yellow, last). Title "एक duty, शुरू से आख़िर तक" red y 220.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + empty track on screen |
| 0.66 | — | — | card 1 `pop`, track `grow` to 25% |
| 4.36 | — | — | card 2 `pop`, track to 50% |
| 8.38 | — | — | card 3 `pop`, track to 75% |
| 10.24 | — | — | card 4 `pop` (yellow), track to 100% (text "जाँच" lands at 11.14) |

## s005
Continues: s004
Section label: INTRODUCTION · RMS DUTIES
Idea: finish stage 4, then hand to the ten-part agenda (screen notes Ch1: all ten parts).
In: cut. Framing: wide.
Layout: 0–3.0 the s004 timeline. At 3.03 sub-shot `#agenda`: white card x 140–1780, y 180–980, title "इस lecture के 10 हिस्से" red y 250; two columns of five numbered rows (red number disc + text, 48 px): left 1 RMS की इकाइयाँ · 2 कर्तव्य और custody · 3 Mail Attendant · 4 Attendance और charge · 5 Van में प्रवेश और सुरक्षा; right 6 डाक लेना और देना · 7 Work-papers · 8 Van में post हुई डाक · 9 Computerised TMO · 10 छोड़ने से पहले. All ten rows visible from 3.03 (they are listed on screen) in grey; each turns ink as named.
Sub-shots: [0, '#timeline'], [3.03, '#agenda'].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline, card 4 `highlight` "charge सौंपना" at 1.20 |
| 3.03 | — | — | cut to agenda; rows `fade` stagger 0.08 in grey |
| 6.77 | — | — | row 1 `color` to ink + `highlight` |
| 8.83 | — | — | row 2 `color` ink |

## s006
Continues: s005
Section label: INTRODUCTION · RMS DUTIES
Idea: the agenda continues, rows 3–8 lit as named.
In: cut. Framing: wide; slow pan none.
Layout: same agenda card as s005 (rows 1–2 already ink).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | agenda as s005 ended |
| 1.08 | — | — | row 3 Mail Attendant `color` ink + `highlight` |
| 2.42 | — | — | row 4 `color` ink |
| 4.46 | — | — | row 5 `color` ink |
| 6.92 | — | — | row 6 `color` ink |
| 9.36 | — | — | row 7 `color` ink |
| 10.28 | — | — | row 8 `color` ink |

## s007
Continues: s006
Section label: INTRODUCTION · RMS DUTIES
Idea: last two rows; the whole agenda holds lit.
In: cut. Framing: wide → push 1.03 at end.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | agenda, rows 1–8 ink |
| 0.32 | — | — | row 9 Computerised TMO `color` ink + `highlight` |
| 3.74 | push-in 1.03 | — | row 10 `color` ink + `highlight` |
| 5.00 | — | — | `underline` under title; hold to cut |

## s008
Continues: no
Section label: PART 1 · RMS UNITS
Idea: Postal Manual Vol. V names three working units; the table (Ch2) comes on screen.
In: wipe from right. Framing: wide.
Layout: 0–6.2 opener: Component: chapter-title — "PART 1 · भाग 1", title "RMS Units", Hindi "RMS की इकाइयाँ और नियमों का ढाँचा", stamp icon = rms-mail-van scaled small, value "01", dots "1 / 10". Then sub-shot `#table`: table card x 120–1800, y 180–960, red header: Unit · इकाई | क्या है | In-charge; three rows (y 380, 580, 780, 190 tall), each row's term column English bold 52 + Hindi 40 beneath. Source grey: Postal Manual Vol. V.
Sub-shots: [0, '#title'], [6.2, '#table'].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter-title card shown; Hindi underline `draw` 0.4 |
| 3.58 | — | — | "3" pill `stamp` on stamp window |
| 6.20 | — | — | cut to table: header row and empty rows on screen |
| 8.32 | — | — | row 1 "Transit section" `fade`; "पारवहन अनुभाग" at 8.80 |
| 10.02 | — | — | col 2 `type` "चलता office, रेल या steamer रास्ता" |

## s009
Continues: s008
Section label: PART 1 · RMS UNITS
Idea: row 1 in-charge; row 2 TMO arrives.
In: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 1 terms and "चलता office…" |
| 0.20 | — | — | `highlight` "चलता" |
| 3.20 | — | — | row 1 in-charge "Mail Guard या Mail Agent" `fade` |
| 5.40 | — | — | row 2 "Transit Mail Office" `fade` |
| 7.42 | — | — | "TMO" red pill `pop` beside it; "पारवहन डाक कार्यालय" `fade` 7.9 |
| 9.44 | — | — | col 2 `type` "टिकी unit" |

## s010
Continues: s009
Section label: PART 1 · RMS UNITS
Idea: TMO mainly handles closed bags; in-charge Mail Agent, but the definition also counts Mail Guard.
In: cut. Framing: wide → zoom 1.15 on row 2 at 5.4, back to 1.0 at 10.6.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, row 2 "टिकी unit" |
| 1.20 | — | — | col 2 adds ", मुख्य रूप से बंद थैले" `fade` (second line) |
| 4.78 | — | — | in-charge "Mail Agent" `fade` |
| 5.40 | `{on:'#row2', zoom:1.15}` | — | — |
| 8.06 | — | — | "(Mail Guard भी)" `fade` in yellow-soft `highlight` |
| 10.60 | back to wide | — | hold |

## s011
Continues: s010
Section label: PART 1 · RMS UNITS
Idea: row 3, Sorting mail office: fixed, handles mail of its own bags plus closed forward bags.
In: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 full |
| 0.00 | — | — | row 3 "Sorting mail office" `fade`; "छँटाई डाक कार्यालय" 0.5 |
| 2.28 | — | — | col 2 `type` "टिका office" |
| 3.84 | — | — | col 2 line 2 "अपने थैलों की डाक" `fade` |
| 7.10 | — | — | "+ closed forward bags" `fade` |

## s012
Continues: s011
Section label: PART 1 · RMS UNITS
Idea: row 3 in-charge; then a key-fact stamp: transit section moves, mail office stays.
In: cut. Framing: wide.
Layout: at 3.30 sub-shot `#remember`: two key-fact stamps (form-number-stamp scale 1.5) side by side (x 260–980 and x 940–1660, y 380–830): "Transit section = चलता" and "Mail office = टिका".
Sub-shots: [0, '#table'], [3.30, '#remember'].
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | full table |
| 1.52 | — | — | row 3 in-charge "Head Sorting Assistant" `fade` |
| 3.30 | — | — | cut to remember; heading "याद रखिए" red y 240 |
| 4.64 | — | — | stamp 1 `stamp` |
| 6.88 | — | — | stamp 2 `stamp`; hold |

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

## s016
Continues: s015
Section label: PART 1 · RMS UNITS
Idea: section set = team on the whole beat both ways; numbered in order; same hours across sets.
In: cut. Framing: wide.
Layout: Set card shrinks? (no deform) — cut to sub-shot `#beat`: a horizontal beat line x 200–1720 y 520 with two station dots, double arrow ↔ drawn; above "Section set" term; three numbered set pills "Set 1 · Set 2 · Set 3" y 700; bottom y 880 "घंटे, staff, exchange — एक जैसे".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term "Section set / दल" top, beat line |
| 1.50 | — | — | double arrow `draw` (both directions) |
| 2.09 | — | — | "दोनों दिशाएँ" label `fade` |
| 4.85 | — | — | set pills `pop` stagger 0.25 |
| 8.94 | — | — | bottom line `fade` "घंटे" first |

## s017
Continues: s016
Section label: PART 1 · RMS UNITS
Idea: same hours/staff/exchange; number of sets from weekly working hours; mail office set defined.
In: cut. Framing: wide.
Sub-shots: [0, '#beat'], [8.25, '#mailset'].
Layout `#mailset`: post-office-front centre-left (x 520, scale 1.2), right card "Mail office set" / "एक ही समय पर duty करने वाला दल".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | beat; bottom line completes ", staff, exchange — एक जैसे" `fade` |
| 3.84 | — | — | note chip "कितने sets? → हफ़्ते के working hours" `fade` y 960 |
| 8.25 | — | — | cut; building + term "Mail office set" |
| 9.72 | — | — | Hindi meaning `fade` |

## s018
Continues: s017
Section label: PART 1 · RMS UNITS
Idea: mail office sets may differ; then "trip" defined.
In: cut. Framing: wide.
Sub-shots: [0, '#mailset'], [6.46, '#trip'].
Layout `#trip`: beat line x 200–1720 y 600 with end stations; term "Trip / फेरा" top y 260; rms-mail-van scale 0.35 at left end.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | mail-office set card |
| 0.68 | — | — | line "घंटे, sorting, staff — अलग हो सकते हैं" `fade` y 860 |
| 6.46 | — | — | cut to trip; term on screen |
| 7.13 | — | — | Hindi meaning "beat के एक सिरे से दूसरे सिरे तक" `fade` |
| 10.29 | — | — | van `move` by [1200,0] (dur 2.0, soft) to right end |

## s019
Continues: s018
Section label: PART 1 · RMS UNITS
Idea: TMO can also run in several sets; night sets alternate.
In: cut. Framing: wide.
Sub-shots: [0, '#trip'], [1.29, '#nights'].
Layout `#nights`: TMO label building (post-office-front sign "TMO") left x 400; right two night cards in surface #f3ead6 with moon icon: "दल A · आज रात", "दल B · अगली रात".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | van at right end of beat |
| 1.29 | — | — | cut; TMO building + "कई sets" |
| 4.89 | — | — | heading "night sets: पूरी रात" `fade` y 240 |
| 8.37 | — | — | card A `slide` from up |

## s020
Continues: s019
Section label: PART 1 · RMS UNITS
Idea: alternate nights; then supervision by Record Office.
In: cut. Framing: wide.
Sub-shots: [0, '#nights'], [4.87, '#record'].
Layout `#record`: hierarchy: top card "Record Officer" (red) y 300, line down to card "Record Office staff" y 620.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card A shown |
| 1.74 | — | — | card A `pulse` on "आज रात" |
| 3.00 | — | — | card B `slide` from up |
| 4.87 | — | — | cut; heading "निगरानी" red |
| 6.07 | — | — | staff card `fade` |

## s021
Continues: s020
Section label: PART 1 · RMS UNITS
Idea: staff is directly under the Record Officer; papers come from and return to the Record Office.
In: cut. Framing: wide.
Layout: Record Officer card top; arrow; staff card; right side post-office-front sign "Record Office" x 1450, with two arrows to a work-papers icon (registered-list-sheet scale 0.6) x 900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 0.00 | — | — | arrow Officer→staff `draw` (0.6) |
| 1.68 | — | — | "सीधे नीचे" label `fade` |
| 3.00 | — | — | Record Office building + sheet `fade`; arrow office→sheet `draw` at 5.20 |
| 8.88 | — | — | return arrow sheet→office `draw`; label "records वापस जमा" |

## s022
Continues: no
Section label: PART 1 · RMS UNITS
Idea: one word that recurs: in Vol. VII Ch. 2, Head Sorting Assistant usually means the set's in-charge.
In: cut. Framing: wide.
Layout: document-style card x 200–1720, y 240–760: "Head Sorting Assistant" (Inter bold 84) y 420; under it "= set का in-charge" (heading red 64) y 580; source grey "Postal Manual Vol. VII, Chapter 2" y 820.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + heading "बार-बार आने वाला शब्द" red y 200 |
| 3.56 | — | — | source line `fade` |
| 5.94 | — | — | "Head Sorting Assistant" `fade` |
| 7.72 | — | — | `highlight` on it; hold |

## s023
Continues: s022
Section label: PART 1 · RMS UNITS
Idea: whatever the post: HSA, Mail Agent or Mail Guard — "in-charge".
In: cut. Framing: wide.
Layout: card from s022 moves up (move by [0,-120]); three post pills y 760: Head Sorting Assistant · Mail Agent · Mail Guard, each arrow up to "set का in-charge".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card; "= set का in-charge" `fade` |
| 1.90 | — | — | card `move` up; "पद कुछ भी हो" grey `fade` y 660 |
| 3.22 | — | — | pill 1 `pop` |
| 5.00 | — | — | pill 2 `pop` |
| 6.26 | — | — | pill 3 `pop`; arrows `draw` |

## s024
Continues: no
Section label: PART 1 · RMS UNITS
Idea: where the in-charge is a selection-grade HSA, receipt, dispatch and closing transit bags fall to the Mail Sorting Assistant.
In: cut. Framing: wide.
Layout: left card "Selection grade HSA" (red, x 160–820, y 320–620) "in-charge"; red arrow → right card "Mail Sorting Assistant" (yellow border, x 1000–1760). Under right card three chips y 760–900: डाक लेना · भेजना · transit bag बंद करना.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown |
| 2.98 | — | — | arrow `draw` |
| 3.48 | — | — | chip 1 `pop` |
| 4.40 | — | — | chip 2 `pop` |
| 5.70 | — | — | chip 3 `pop` |
| 7.50 | — | — | right card `slide` from right |

## s025
Continues: s024
Section label: PART 1 · RMS UNITS
Idea: always check who a rule assigns each task to; then overtime duty.
In: cut. Framing: wide.
Sub-shots: [0, '#msa'], [5.47, '#overtime'].
Layout `#overtime`: term card centre "Overtime duty" / "समयोपरि कार्य" y 300–520; duty-hours-bar (library) y 700 with seg-end lit soft yellow.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s024 layout |
| 2.08 | — | — | line "कौन सा काम → किसे?" `fade` y 980 |
| 5.47 | — | — | cut; "Overtime duty" |
| 5.97 | — | — | Hindi `fade` |
| 7.03 | — | — | bar `draw` |
| 7.97 | — | — | seg-end fill `fade` + label "तय duty के बाद" |

## s026
Continues: s025
Section label: PART 1 · RMS UNITS
Idea: condition: on an authorised officer's order; four such officers.
In: cut. Framing: wide.
Layout: term + bar move up (by [0,-140]); four officer chips in a 2×2 grid y 620–900 (x 260 and 1000, 660 wide).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term + bar |
| 1.82 | — | — | group `move` up; "शर्त: अधिकृत officer का आदेश" `fade` y 540 |
| 7.74 | — | — | chip "Superintendent" `pop` |
| 9.04 | — | — | chip "Assistant Superintendent" `pop` |
| 10.96 | — | — | chip "Inspector" `pop` |

## s027
Continues: s026
Section label: PART 1 · RMS UNITS
Idea: fourth officer; who may do overtime.
In: cut. Framing: wide.
Sub-shots: [0, '#officers'], [1.36, '#who'].
Layout `#who`: heading "Overtime कौन कर सकता है" red y 240; five pills in two rows y 420/600: Sorting Assistant · Mail Guard · Van Peon · Porter · RMS का कोई और कर्मचारी.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three chips |
| 0.14 | — | — | chip "Record Officer" `pop` |
| 1.36 | — | — | cut; heading |
| 2.46 | — | — | pill 1 `pop` |
| 3.98 | — | — | pill 2 |
| 5.08 | — | — | pill 3 |
| 6.18 | — | — | pill 4 |
| 7.30 | — | — | pill 5 |

## s028
Continues: no
Section label: PART 1 · RMS UNITS
Idea: remember both conditions together; then lead to rest house.
In: cut. Framing: wide.
Sub-shots: [0, '#both'], [6.20, '#rest'].
Layout `#both`: two key-fact stamps side by side (form-number-stamp scale 1.4): "duty के बाद" + "आदेश पर", a "+" between. `#rest`: term "Rest house" / "विश्राम गृह" with simple ink house icon; two station chips "Terminal station" · "Changing station / बदली स्टेशन".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "याद रखिए" |
| 1.16 | — | — | stamp 1 `stamp` |
| 2.88 | — | — | stamp 2 `stamp` |
| 3.78 | — | — | "दोनों साथ" ink label `fade`, `underline` under both stamps |
| 6.20 | — | — | cut; chip "Terminal station" `pop` |
| 7.50 | — | — | chip "Changing station" `pop` |

## s029
Continues: s028
Section label: PART 1 · RMS UNITS
Idea: rest house or room for Mail Agents, Mail Guards, Van Peons — only where very necessary.
In: cut. Framing: wide.
Layout `#rest` continues: term "Rest house / विश्राम गृह" y 300 centre; three staff pills y 620; condition band y 860.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chips; term "Rest house" `fade` |
| 0.50 | — | — | Hindi + "या कमरा" `fade` |
| 3.42 | — | — | pill Mail Agents `pop` |
| 4.62 | — | — | pill Mail Guards `pop` |
| 6.10 | — | — | pill Van Peons `pop` |
| 8.70 | — | — | band "सिर्फ जहाँ बहुत ज़रूरी" `fade`; `highlight` "बहुत ज़रूरी" at 9.46 |

## s030
Continues: no
Section label: PART 1 · RMS UNITS
Idea: the legal frame: three documents read with the manual.
In: cut. Framing: wide.
Layout: heading "कानूनी ढाँचा" red y 220; three white document cards in a row y 340–760 (x 160, 700, 1240; 520 wide), each Georgia title: "Post Office Act, 2023" · "Post Office Rules, 2024" · "Post Office Regulations, 2024" (+ small chip "संशोधित"); a red bracket under them to "Postal Manual" centre y 900.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + "Postal Manual" chip bottom |
| 3.82 | — | — | card 1 `slide` up |
| 6.44 | — | — | card 2 `slide` up |
| 9.24 | — | — | "संशोधित" chip `pop` |
| 10.00 | — | — | card 3 `slide` up |
| 12.88 | — | — | bracket `draw`; "साथ पढ़े जाते हैं" grey |

## s031
Continues: no
Section label: PART 1 · RMS UNITS
Idea: the Act keeps older rules alive on conditions.
In: cut. Framing: wide.
Layout: left red stamp "Post Office Act, 2023" (form-number-stamp scale 1.3, x 120–740, y 320); right white card x 860–1800, y 260–900: "पहले के नियम और आदेश चालू — अगर:" then numbered conditions 1 Act के विषयों से जुड़े · 2 Act से मेल खाते · 3 जगह कुछ नया नहीं. Source grey: Post Office Act 2023, Section 16(2).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp + card heading |
| 3.40 | — | — | `highlight` "चालू" |
| 6.82 | — | — | condition 1 `fade` |
| 8.76 | — | — | condition 2 `fade` |

## s032
Continues: s031
Section label: PART 1 · RMS UNITS
Idea: third condition; so manual instructions are read with later changes.
In: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | conditions 1–2 |
| 1.06 | — | — | condition 3 `fade` |
| 3.66 | — | — | band y 960 "Manual + बाद के बदलाव" `fade` |
| 7.72 | — | — | `highlight` "बाद के बदलाव" |

## s033
Continues: s032
Section label: PART 1 · RMS UNITS
Idea: short tail: "read together" — hold.
In: cut. Framing: wide, push 1.02.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push 1.02 | — | s032 layout holds |
| 0.00 | — | — | "+" between "Manual" and "बदलाव" `pop` |

## s034
Continues: no
Section label: PART 2 · DUTIES & CUSTODY
Idea: Rule 105: four duties.
In: wipe from right. Framing: wide.
Sub-shots: [0, '#title'], [6.46, '#rule'].
`#title`: Component: chapter-title — "PART 2 · भाग 2", "Duties & Custody", Hindi "कर्तव्य, custody और ज़िम्मेदारी", stamp icon special-mail-bag, value "02".
`#rule`: document card x 160–1760, y 220–900: round-postmark (x 1500, "Rule 105") ; Georgia 60 "receipt, custody, sorting and dispatch" y 480; four Hindi chips y 700: लेना · सुरक्षित रखना · छाँटना · भेजना; source "Postal Manual Vol. VII, Rule 105".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter-title |
| 4.46 | — | — | "Rule 105" postmark `stamp` on title |
| 6.46 | — | — | cut to rule card, text grey |
| 7.78 | — | — | `highlight` words 'receipt' + chip 1 |
| 8.54 | — | — | 'custody' + chip 2 |
| 9.62 | — | — | 'sorting' + chip 3 |
| 10.68 | — | — | 'dispatch' + chip 4 |

## s035
Continues: s034
Section label: PART 2 · DUTIES & CUSTODY
Idea: duties cover closed mail and articles posted in van/office; custody defined.
In: cut. Framing: wide.
Sub-shots: [0, '#rule'], [5.67, '#custody'].
`#custody`: term "Custody" / "अभिरक्षा" y 280; special-mail-bag centre with a padlock-like ink circle around it; line "जब तक डाक आपके charge में".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card; line "बंद डाक" `fade` y 950 |
| 1.94 | — | — | "+ van/office में post हुए articles" `fade` |
| 5.67 | — | — | cut; term |
| 6.17 | — | — | Hindi `fade`; bag `fade` |
| 8.09 | — | — | line `fade` |

## s036
Continues: s035
Section label: PART 2 · DUTIES & CUSTODY
Idea: custody = keep safe; sorting here may mean arranging closed bags by next destination.
In: cut. Framing: wide.
Sub-shots: [0, '#custody'], [2.00, '#sortbags'].
`#sortbags`: three special-mail-bags (scale 0.45) on a ground line, each with a tag A/B/C, arrows to three destination pills "अगली मंज़िल".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | custody; ink circle `draw` round bag; "सुरक्षित रखना" `fade` |
| 2.00 | — | — | cut; heading "Sorting = ?" |
| 3.74 | — | — | bags `pop` stagger 0.2 |
| 5.58 | — | — | arrows `draw`, pills `fade` |
| 9.14 | — | — | note "→ transit official" grey `fade` y 960 |

## s037
Continues: s036
Section label: PART 2 · DUTIES & CUSTODY
Idea: no general right to open every bag; when does responsibility begin? Occasion 1: letter-box cleared.
In: cut. Framing: wide.
Sub-shots: [0, '#sortbags'], [4.97, '#begin'].
`#begin`: heading "ज़िम्मेदारी कब शुरू?" red y 240; two panels side by side x 160–900 / 1020–1760, y 360–860: 1 letter-box icon (rms-mail-van #slot detail drawn as ink box) "Letter-box clearance"; 2 bag handed over icon.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bags; note "हर थैला खोलने का अधिकार नहीं" `fade` |
| 3.70 | — | — | `strike` (slate) "खोलने" |
| 4.97 | — | — | cut; heading |
| 6.91 | — | — | "दो मौके" pill `pop` |
| 8.19 | — | — | panel 1 `slide` from left |

## s038
Continues: s037
Section label: PART 2 · DUTIES & CUSTODY
Idea: occasion 2: closed mail handed by a section/office/carrier; lasts until delivery or dispatch.
In: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + panel 1 |
| 0.28 | — | — | panel 2 `slide` from right: "section · office · carrier → बंद डाक" |
| 5.38 | — | — | a timeline arrow y 940 from both panels to the right `draw` (dur 1.6) |
| 9.30 | — | — | end label "deliver" `fade` |

## s039
Continues: s038
Section label: PART 2 · DUTIES & CUSTODY
Idea: …or dispatched: responsibility lasts all custody; then closed mail.
In: cut. Framing: wide.
Sub-shots: [0, '#begin'], [7.41, '#closed'].
`#closed`: special-mail-bag big centre (scale 1.1) x 960 base y 880; heading "बंद डाक — बस आगे भेजनी" red y 220.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | arrow end "deliver" |
| 1.14 | — | — | "या dispatch" `fade` |
| 3.08 | — | — | key-fact band "custody पूरे समय = ज़िम्मेदारी" `fade` |
| 7.41 | — | — | cut; bag shown |
| 8.59 | — | — | heading `fade` |

## s040
Continues: s039
Section label: PART 2 · DUTIES & CUSTODY
Idea: not answerable for the articles inside; answerable for bags, their condition and onward disposal.
In: cut. Framing: wide.
Layout: bag centre; left of it slate box "अंदर के articles" with slate cross; right a list with green ticks (his responsibility): मिले थैले · उनकी हालत · सही आगे का निपटान.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag + heading |
| 1.24 | — | — | left box `fade` |
| 2.90 | — | — | slate cross `draw` |
| 4.64 | — | — | item 1 `fade` |
| 5.96 | — | — | item 2 |
| 7.48 | — | — | item 3 |

## s041
Continues: no
Section label: PART 2 · DUTIES & CUSTODY
Idea: transit bag = outer bag holding other bags; he opens the one addressed to his section/office.
In: cut. Framing: wide.
Layout: big parcel-bag (scale 1.4) centre x 760 base y 900 with three small special-mail-bags (scale 0.3) drawn inside its mouth area; term right x 1180: "Transit bag" / "पारवहन थैला". Tag on outer bag "TMO".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | outer bag on screen |
| 2.01 | — | — | term `fade`; Hindi 2.5 |
| 3.41 | — | — | label "बाहरी थैला" `fade` |
| 5.25 | — | — | inner bags `pop` stagger 0.2 |
| 9.07 | — | — | tag "उसके नाम" `pop` |

## s042
Continues: s041
Section label: PART 2 · DUTIES & CUSTODY
Idea: he opens it and disposes of the inner bags; exam trap: opening the outer bag gives no right to open each forward bag.
In: cut. Framing: wide.
Sub-shots: [0, '#transit'], [4.06, '#trap'].
Component: exam-trap (in `#trap`) — adapt: banner "बाहर का transit bag खुला ≠ अंदर के forward bags खोलो"; two cards: "Transit bag · खोलता है" (ok) and "Forward bag · नहीं खोलता" (trap, yellow border); stamps "TB" / "FB"; remember bar "अंदर के forward bags बंद ही आगे".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | transit bag; mouth `highlight` "खोलता" label |
| 1.52 | — | — | inner bags `move` by [500,0] (soft) |
| 4.06 | — | — | cut; banner `slide` from up |
| 6.52 | — | — | card 1 `fade` |
| 9.20 | — | — | card 2 `fade` |
| 11.42 | — | — | `underline` "नहीं" |

## s043
Continues: no
Section label: PART 2 · DUTIES & CUSTODY
Idea: example: a transit bag reaches a TMO with closed bags for several offices; Mail Agent opens it.
In: cut. Framing: wide.
Layout: post-office-front sign "TMO" left x 360 base y 860; parcel-bag (scale 1.0) arrives centre x 960; heading "Example" red y 220.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + TMO building |
| 2.56 | — | — | transit bag `slide` from right |
| 4.64 | — | — | three inner bags `pop` beside it with tags "Office A/B/C" |
| 7.90 | — | — | label "Mail Agent खोलता है" `fade` |
| 9.48 | — | — | outer bag tag `color` soft yellow |

## s044
Continues: s043
Section label: PART 2 · DUTIES & CUSTODY
Idea: tallies inner bags with mail list, arranges onward dispatch; letters not taken out for sorting.
In: cut. Framing: wide.
Layout: registered-list-sheet (scale 1.1) right x 1500, header "mail list"; ticks drawn beside rows.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | inner bags |
| 0.38 | — | — | sheet `slide` from right |
| 1.20 | — | — | three ticks `draw` stagger 0.25 |
| 2.68 | — | — | arrow from bags to right `draw` "आगे" |
| 6.38 | — | — | slate line "letters बाहर नहीं" `fade` y 950 |
| 9.44 | — | — | `strike` on "बाहर" (slate) |

## s045
Continues: no
Section label: PART 2 · DUTIES & CUSTODY
Idea: six checks in three groups (Ch3) — all on screen.
In: cut. Framing: wide.
Layout: three column cards x 120–640, 700–1220, 1280–1800, y 260–920, red header bands: "थैले और articles" · "बँधाई और seal" · "Records"; each holds two items (Hindi 40, wrapped): 1 ध्यान से जाँच और सही निपटान · 2 फटा या खराब थैला नहीं | 3 अपने transit bags की सही सामग्री (registration वाले TMO में registered bags और bundles भी) · 4 मज़बूत बँधाई, label और seal | 5 गलती और असामान्य घटना तुरंत पकड़ना और बताना · 6 work-papers पूरे और सही. Title "छह जाँचें" red y 200.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 3.02 | — | — | three cards `fade` stagger 0.2 with all six items in grey |
| 6.38 | — | — | card 1 items `color` ink, header `pulse` |
| 9.30 | — | — | card 2 items `color` ink |

## s046
Continues: s045
Section label: PART 2 · DUTIES & CUSTODY
Idea: records group; two points to remember.
In: cut. Framing: wide; zoom 1.2 on card 1 at 3.36, then on card 2 at 7.0.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards |
| 0.36 | — | — | card 3 items `color` ink |
| 3.36 | `{on:'#card1', zoom:1.2}` | — | `highlight` "फटा या खराब थैला नहीं" |
| 7.00 | `{on:'#card2', zoom:1.2}` | — | — |
| 8.72 | — | — | `highlight` words 'registration' in item 3 |

## s047
Continues: s046
Section label: PART 2 · DUTIES & CUSTODY
Idea: registered bags and bundles too; the six run together.
In: cut. Framing: zoomed on card 2 → back to wide at 7.48.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom card 2 | — | item 3 highlighted |
| 1.56 | — | — | `underline` "registered bags और bundles" |
| 7.48 | wide | — | — |
| 8.60 | — | — | band y 980 "छह बातें — एक साथ" `fade` |

## s048
Continues: no
Section label: PART 2 · DUTIES & CUSTODY
Idea: three "even if" lines: none of the six excuses another.
In: cut. Framing: wide.
Layout: three rows y 300, 540, 780 (x 160–1760), each: green-ticked left chip | slate-crossed right chip. 1 "गिनती सही" ✓ · "टूटी seal" ✗; 2 "थैला मज़बूत" ✓ · "गलत मंज़िल" ✗; 3 "सही काम" ✓ · "record नहीं" ✗ → "पूरा नहीं".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "माफ़ नहीं" red y 200 |
| 0.00 | — | — | row 1 left `fade` |
| 1.76 | — | — | row 1 right `fade`, cross `draw` at 2.46 |
| 3.40 | — | — | row 2 left |
| 5.20 | — | — | row 2 right, cross at 6.02 |
| 7.20 | — | — | row 3 left |
| 8.72 | — | — | row 3 right, cross at 9.80 |

## s049
Continues: no
Section label: RECAP · PARTS 1–2
Idea: recap envelope, first keyword.
In: fade. Framing: wide.
Component: recap-card — adapt: title "Parts 1–2", seal "5"; rows: 1 Transit section / पारवहन अनुभाग, pill "चलता · Mail Guard/Agent" · 2 TMO / पारवहन डाक कार्यालय, pill "बंद थैले" · 3 Sorting mail office, pill "Head Sorting Assistant" · 4 Overtime / समयोपरि कार्य, pill "duty के बाद + आदेश पर" · 5 Duties, pill "receipt · custody · sorting · dispatch". Card x 160–1760, y 170–1000; rows grey until said. Rows visible from 0 as grey placeholders (term only).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap title |
| 5.18 | — | — | row 1 `color` ink; pill `pop` at 6.06 |
| 10.04 | — | — | tick 1 `draw` (green) |

## s050
Continues: s049
Section label: RECAP · PARTS 1–2
Idea: rows 2–4.
In: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 ink; pill `pop` 1.44 |
| 2.76 | — | — | tick 2 `draw` |
| 3.32 | — | — | row 3 ink; pill `pop` 5.48 |
| 6.30 | — | — | tick 3 |
| 7.26 | — | — | row 4 ink; pill `pop` 9.10 |
| 11.54 | — | — | tick 4 |

## s051
Continues: s050
Section label: RECAP · PARTS 1–2
Idea: row 5 duties; then responsibility start (sub-shot second envelope).
In: cut. Framing: wide.
Sub-shots: [0, '#env1'], [4.74, '#env2'].
`#env2`: second recap card same style, title "ज़िम्मेदारी", seal "2": rows 1 "शुरू" pill "letter-box clearance · बंद डाक मिलना" · 2 "Transit bag" pill "बाहर खुलता, अंदर बंद".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 5 ink; pill `pop` 1.40 |
| 4.16 | — | — | tick 5 |
| 4.74 | — | — | cut to env2 |
| 6.22 | — | — | row 1 pill `pop` |

## s052
Continues: s051
Section label: RECAP · PARTS 1–2
Idea: until delivery or dispatch; transit bag opens, forward bags stay closed. 1 s hold after last.
In: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | env2 row 1; pill adds "→ delivery/dispatch तक" |
| 1.46 | — | — | tick 1 `draw` |
| 1.78 | — | — | row 2 ink; pill `pop` 4.30 |
| 7.04 | — | — | tick 2 `draw`; hold to cut (1 s) |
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

## s056
Continues: s055
Section label: PART 3 · MAIL ATTENDANT
Idea: Mail Attendant works for the post office; two skills he must have.
Transition in: cut. Framing: wide.
Layout: shot `#diff` carries on; shot `#skills` (5.18–): heading "Mail Attendant को आना चाहिए" y 220; two white cards side by side x 160–900 and 1020–1760, y 330–860: left ink seal icon + "bag seals पहचानना"; right `registered-list-sheet` (scale 0.8, band text "mail list") + "थैलों की गिनती मिलाना".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | compare cards, left filled |
| 0.24 | — | — | right card text `fade` "post office की तरफ़ से" |
| 3.80 | — | — | `highlight` "post office की तरफ़ से"; hold |
| 5.18 | cut to `#skills` | — | heading on |
| 6.76 | — | — | `pop` left card; text `fade` 7.26 |
| 9.22 | — | — | `pop` right card; text `fade` 9.64 |

## s057
Continues: s056
Section label: PART 3 · MAIL ATTENDANT
Idea: the bags can come from any of four sources; the duty is the same.
Transition in: cut. Framing: wide.
Layout: shot `#skills` held 0–1.82; shot `#from` (1.82–): `special-mail-bag` (scale 0.9) centre x 960, base y 900; four source chips in an arc above (y 260–420), each with an ink arrow into the bag: "post office", "RMS", "mail contractors", "दूसरा carrier".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#skills` cards held |
| 0.58 | — | — | `underline` "गिनती मिलाना" |
| 1.82 | cut to `#from` | — | bag on, heading "थैले कहीं से भी मिलें" y 200 |
| 2.58 | — | — | `pop` chip "post office", arrow `draw` |
| 4.26 | — | — | `pop` chip "RMS", arrow `draw` |
| 5.32 | — | — | `pop` chip "mail contractors", arrow `draw` |
| 8.30 | — | — | `pop` chip "दूसरा carrier", arrow `draw`; hold |

## s058
Continues: s057
Section label: PART 3 · MAIL ATTENDANT
Idea: he answers for count and condition; the four steps on receipt begin.
Transition in: cut. Framing: wide.
Layout: shot `#from` held, then label under bag; shot `#steps` (5.33–): heading "थैले मिलते ही · 4 कदम" y 200; four stacked white step cards x 180–1740, y 290–950 (150 tall, 20 gap), red numbered badges.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag with 4 sources |
| 0.42 | — | — | `pop` yellow chip "गिनती" left of bag |
| 1.74 | — | — | `pop` yellow chip "हालत" right of bag |
| 3.24 | — | — | `fade` line under bag "दोनों की ज़िम्मेदारी: Mail Attendant"; hold |
| 5.33 | cut to `#steps` | — | heading on, four empty step frames at 25% opacity |
| 8.31 | — | — | step 1 `fade` full: "गिनती + थैला, seal, डोरी, label" (words land: 9.05, 10.29, 11.11, 11.91, 12.87 via `words` gap 0.6) |

## s059
Continues: s058
Section label: PART 3 · MAIL ATTENDANT
Idea: step 2: any shortage reported at once.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps card, step 1 filled |
| 0.94 | — | — | step 2 frame to full; text "कमी उसी समय in-charge को" `words` |
| 3.20 | — | — | `highlight` "उसी समय" |
| 6.14 | — | — | small grey line under step 2 "(section / mail office in-charge, या संबंधित official)" `fade`; hold |

## s060
Continues: s059
Section label: PART 3 · MAIL ATTENDANT
Idea: step 3 endorsement; step 4 report on reaching the post office.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–2 filled |
| 0.86 | — | — | step 3 to full: "endorsement: mail list या memorandum" |
| 3.60 | — | — | `underline` words "mail list" |
| 5.62 | — | — | `underline` words "memorandum" |
| 6.82 | — | — | step 4 to full: "पहुँचते ही Postmaster को report"; small `post-office-front` icon (scale 0.3) at its right end `pop` 8.08 |

## s061
Continues: s060
Section label: PART 3 · MAIL ATTENDANT
Idea: steps 3 and 4 are two separate jobs; one doesn't replace the other.
Transition in: cut. Framing: wide, then push to 1.06 on steps 3–4.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all four steps |
| 1.14 | — | — | `highlight` "तुरंत" in step 4 |
| 1.80 | {on: steps 3–4 group, zoom 1.06} over 1 s | — | steps 1–2 `color` to #6f6a63 |
| 2.96 | — | — | yellow outline `draw` round step 3 |
| 4.88 | — | — | yellow outline `draw` round step 4 |
| 6.14 | — | — | between them at right, red pill "दो अलग काम" `pop` |
| 7.76 | — | — | grey line "एक, दूसरे की जगह नहीं" `fade`; hold |

## s062
Continues: no
Section label: PART 3 · MAIL ATTENDANT
Idea: the part's key rule: on the platform with the mails, 10 minutes before arrival.
Transition in: cut. Framing: wide, slow push 1.0→1.04.
Component: quote-card — source label "Postal Manual Vol. VI Part III"; Georgia: "The Mail Attendant shall be on the platform with the mails at least 10 minutes before the arrival of the train."; no postmark; gist "सार (gist): डाक के साथ platform पर, train आने से कम से कम 10 मिनट पहले।" Card x 120–1800, y 190–960. Small `clock-icon` (scale 0.6) top right of card.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "सबसे ज़रूरी नियम" y 200 and empty card on |
| 2.80 | — | — | Georgia lines `fade` |
| 3.66 | — | — | `highlight` words "with the mails" |
| 5.46 | — | — | `highlight` words "on the platform" |
| 8.54 | — | — | `highlight` words "at least 10 minutes"; clock `pop` |

## s063
Continues: s062
Section label: PART 3 · MAIL ATTENDANT
Idea: counted from arrival; empty hands don't count; key fact stamp.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | quote card, three highlights |
| 1.78 | — | — | `underline` words "arrival" (amber) |
| 3.28 | — | — | gist panel `fade`, `highlight` "डाक के साथ" |
| 5.44 | — | — | slate chip at card's lower right "खाली हाथ ✗" `pop`, slate `strike` on it 6.46 |
| 9.24 | {on: '#fact', zoom 1.05} | — | key-fact stamp (`form-number-stamp`, scale 1.4) `stamp` at x 1360, y 600: "10 मिनट · arrival से पहले" — card dims to 0.4 behind it; hold |

## s064
Continues: s063
Section label: PART 3 · MAIL ATTENDANT
Idea: with mail in hand; then the station letter-box duty.
Transition in: cut. Framing: wide.
Photo: india-post-letter-box-cutout — cut-out standing at left (x 180–620, y 260–940), `vs-cutout` filter (fallback: ink red pillar box).
Layout: shot `#fact` held 0–1.46; shot `#box` (1.46–): photo left, two-step flow right x 760–1760: "डाक निकालना" → arrow → "Postmaster के निर्देश से निपटाना".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | as s063 end | — | stamp "10 मिनट · arrival से पहले" |
| 0.34 | — | — | `pulse` stamp |
| 1.46 | cut to `#box`, wide | — | photo on; heading "Station का letter-box" y 200 |
| 4.10 | — | — | chip 1 `slide` from left |
| 6.43 | — | — | arrow `draw`, chip 2 `slide` from left; hold |

## s065
Continues: no
Section label: PART 3 · MAIL ATTENDANT
Idea: the station mail box: two locks of different pattern, fittings inside.
Transition in: cut. Framing: wide, push to the hasp at 7.48.
Layout: `station-mail-box-two-locks` scale 1.6 centred x 960, base y 930 (box ~670 wide). Heading "Station mail box" y 200. Labels at right x 1500: lock labels.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | box (locks hidden) and heading on |
| 2.26 | — | — | small `special-mail-bag` icons (scale 0.25 ×2) `fade` in a cut-away window drawn on the box front |
| 4.16 | — | — | `#lock-a` `pop`, `#lock-b` `pop` 4.38 |
| 6.36 | — | — | labels "ताला A" / "ताला B" `fade`; pill "अलग pattern" `pop` 6.58 |
| 7.48 | {on: hasp, zoom 1.12} over 1.2 s | — | callout "hasps, hinges: अंदर से लगे और कसे" `fade` 9.34; hold |

## s066
Continues: s065
Section label: PART 3 · MAIL ATTENDANT
Idea: nuts inside; with two attendants, the two keys are split.
Transition in: cut. Framing: starts at s065's zoom 1.12, returns to wide at 4.74.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.12 on hasp | — | callout held |
| 0.74 | — | — | second callout "staples के nuts: अंदर की तरफ़" `fade` under the first |
| 4.74 | back to wide over 1 s | — | callouts `color` to grey |
| 5.26 | — | — | `key-icon` A `slide` from left to x 300, y 700; key B `slide` from right to x 1620 |
| 5.56 | — | — | labels under keys "Mail Attendant 1" / "Mail Attendant 2" `fade` |
| 8.62 | — | — | dashed ink lines `draw` key A→ताला A, key B→ताला B; hold |

## s067
Continues: s066
Section label: PART 3 · MAIL ATTENDANT
Idea: no single person holds both keys: control is split.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | box, two keys apart with their labels |
| 0.74 | — | — | ghost pair of both keys together at centre-bottom (y 960) in slate, slate cross `draw` 1.64, label "दोनों चाबियाँ एक के पास ✗" |
| 3.06 | — | — | `pulse` box |
| 5.20 | — | — | grey-to-ink line under heading "पूरा control अकेले किसी के हाथ में नहीं" `fade`; hold |

## s068
Continues: no
Section label: PART 3 · MAIL ATTENDANT
Idea: three more points, in short; first: he may sell postage stamps.
Transition in: cut. Framing: wide.
Layout: white card x 160–1760, y 190–960, heading "कुछ और बातें" ; three numbered rows (y 300, 520, 740), each with a small ink icon at left.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card and heading on |
| 2.04 | — | — | row 1 `slide` up: stamp icon + "जनता को बेचने के लिए postage stamps" |
| 7.98 | — | — | grey sub-line "postmen वाली शर्तों पर" `fade`; hold |

## s069
Continues: s068
Section label: PART 3 · MAIL ATTENDANT
Idea: the condition; and a postman doing this work follows the same rules.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 with sub-line |
| 0.86 | — | — | sand chip under row 1 "शर्त: stamps cancel करने के काम पर न हो" `pop` |
| 3.64 | — | — | `highlight` words "cancel" |
| 6.34 | — | — | row 2 `slide` up: postman-bag icon (`postman-bag-icon` scale 0.35) + "postman + Mail Attendant का काम" |
| 10.82 | — | — | small green pill "यही नियम लागू" ready (shown in s070 0.00) |

## s070
Continues: s069
Section label: PART 3 · MAIL ATTENDANT
Idea: Departmental and GDS mail carriers exchange directly with RMS.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 |
| 0.20 | — | — | pill "यही नियम लागू" `pop` at row 2's right |
| 2.50 | — | — | row 3 `slide` up: van icon + "Departmental और GDS mail carriers" |
| 5.64 | — | — | sub-line "RMS sections / mail offices से सीधे डाक बदल सकते" `fade` |
| 8.40 | — | — | `highlight` words "सीधे"; hold |

## s071
Continues: s070
Section label: PART 3 · MAIL ATTENDANT
Idea: carriers may help Mail Attendants; when there's no exchange, he packs inside and delivers outside.
Transition in: cut. Framing: wide.
Layout: shot `#more` = the three-row card; shot `#spare` (3.50–): heading "RMS exchange न हो तब" y 200; `post-office-front` scale 1.2 centre x 960, base y 860; left panel x 160–620 "अंदर: packer"; right panel x 1300–1760 "बाहर: delivery"; arrows from building.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three rows |
| 0.60 | — | — | row 3 second sub-line "Mail Attendants की मदद में भी" `fade` |
| 3.50 | cut to `#spare` | — | heading + building on |
| 9.36 | — | — | left arrow `draw`, panel "अंदर: packer" `pop` 9.86 |
| 11.22 | — | — | right arrow `draw`, panel "बाहर: delivery" `pop` 11.68; hold |

## s072
Continues: no
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: Part 4 opens; Rule 33 separates two kinds of station; table frame.
Transition in: wipe from right. Framing: wide.
Component (shot `#title`, 0–2.63): chapter-title — "PART 4 · भाग 4", "Attendance & Charge", Hindi "Attendance और charge लेना", stamp icon `clock-icon`, value "04", dots 4/10.
Layout: shot `#t33` (2.63–): left stamp badge "RULE 33 · नियम" (form-number-stamp scale 0.7, x 140–476, y 180–390) with "Vol. VII"; table card x 140–1780, y 420–960: red header "Station · कब · शर्त"; three empty rows (cream/white, 170 tall). Source grey y 990 "Postal Manual Vol. VII, Rule 33".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title on |
| 1.51 | — | — | `underline` Hindi title |
| 2.63 | cut to `#t33` | — | stamp badge on |
| 5.03 | — | — | grey line beside badge "दो तरह के stations" `fade` |
| 7.73 | — | — | table card + header `reveal` from left; source `fade` |

## s073
Continues: s072
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: row 1 (changing station); row 2 begins.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | empty table |
| 0.00 | — | — | row 1 cell 1 "Changing station" `fade`, Hindi "बदली स्टेशन" 0.50 |
| 2.64 | — | — | cell 2 "train आने से पहले platform पर" `fade` |
| 5.37 | — | — | cell 3 "charge लेने को तैयार" `fade` |
| 7.23 | — | — | row 2 cell 1 "Train बनने वाला station" `fade` |

## s074
Continues: s073
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: row 2: 30 minutes before departure, time fixed by the Superintendent; row 3 begins.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1, 2(cell 1) |
| 1.03 | — | — | `pulse` row 2 cell 1 ("तय समय पर") |
| 3.57 | — | — | row 2 cell 3 "समय Superintendent का" `fade` |
| 6.29 | — | — | row 2 cell 2 "departure से कम से कम 30 मिनट पहले" `fade` |
| 7.84 | — | — | `highlight` words "30 मिनट" |
| 10.81 | — | — | row 3 cell 1 "नियमित रूप से और पहले" `fade`; cell 2 "अतिरिक्त attendance" 12.36 |

## s075
Continues: s074
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: row 3 needs the Head of the Circle; then the exam trap: two numbers.
Transition in: cut. Framing: wide.
Component (shot `#trap`, 3.24–): exam-trap — banner "दो numbers का confusion" (Hindi only, drop English); left card "Set · RMS set", stamp "30", line "departure से पहले" (trap card, yellow border); right card "Mail Attendant", stamp "10", line "arrival से पहले"; remember bar comes in s076.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, row 3 two cells |
| 0.48 | — | — | row 3 cell 3 "Head of the Circle की मंज़ूरी" `fade` |
| 1.65 | — | — | yellow outline `draw` round row 3; hold |
| 3.24 | cut to `#trap` | — | banner on |
| 6.42 | — | — | left card `slide` from left; stamp "30" `stamp` 6.74 |
| 8.38 | — | — | `underline` "departure"; hold |

## s076
Continues: s075
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: Mail Attendant's 10 before arrival; the line to remember.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap banner + left card |
| 0.00 | — | — | right card `slide` from right |
| 1.14 | — | — | stamp "10" `stamp` |
| 2.66 | — | — | `underline` "arrival" |
| 4.02 | — | — | remember bar `reveal`: "Set: departure से आधा घंटा पहले" (5.22–7.78 `words`) |

## s077
Continues: s076
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: remember line closes; the attendance register in the TMO.
Transition in: cut. Framing: wide.
Layout: shot `#reg` (2.29–): `register-book` scale 0.9 at x 260–640, y 340–950 (cover label "Attendance Register"); right, a drawn open page x 820–1760, y 300–900 with two columns "sign" | "आने का समय" and three ruled rows. Heading "TMO · attendance record" y 200.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap screen; remember bar `fade` second phrase "समय Superintendent का" 0.44 |
| 2.29 | cut to `#reg` | — | heading on |
| 4.03 | — | — | register `pop` |
| 5.07 | — | — | term "attendance register" with Hindi "उपस्थिति रजिस्टर" by the book `fade` |
| 7.27 | — | — | open page `reveal`; column head "sign" `fade` 10.35, three ink signature scribbles `draw` (stagger 0.3) |

## s078
Continues: s077
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: arrival time written; the section in-charge's four checks.
Transition in: cut. Framing: wide.
Layout: shot `#checks` (2.00–): heading "Section in-charge देखता है" y 200; 2×2 grid of white cards (x 160–940 / 980–1760, y 300–610 / 650–960), each with a red tick-circle and icon.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | register page |
| 0.30 | — | — | column "आने का समय" times-as-lines `draw`; head `fade` |
| 2.00 | cut to `#checks` | — | heading on |
| 3.26 | — | — | `clock-icon` small beside heading `pop` "तय समय पर station" |
| 6.16 | — | — | four empty card frames `fade` (stagger 0.15) |

## s079
Continues: s078
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: the four checks.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four frames |
| 0.00 | — | — | card 1 "officials समय पर" `fade` (clock icon) |
| 2.44 | — | — | card 2 "work-papers और सामान साथ" (`portfolio-case` scale 0.3) |
| 5.68 | — | — | card 3 "साफ़-सुथरे कपड़े" (folded-shirt ink icon) |
| 8.34 | — | — | card 4 "सिर्फ handbag और bedding" (`handbag-bedding-roll` scale 0.35) |

## s080
Continues: s079
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: no other private luggage; in a running section, sign in the daily report.
Transition in: cut. Framing: wide.
Layout: shot `#daily` (1.86–): heading "चलता section · register नहीं" y 200; `register-book` scale 0.8 left (cover label "Daily report"); right a drawn page x 800–1760, y 300–900 with rows "designation" | "sign".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 4 check cards |
| 0.48 | — | — | `underline` "सिर्फ" in card 4 |
| 1.86 | cut to `#daily` | — | heading on |
| 5.32 | — | — | register `pop`; term "daily report" + "दैनिक रिपोर्ट" `fade` |
| 7.50 | — | — | page `reveal`; designation column "Mail Guard · Sorting Assistant · …" rows `fade` (stagger 0.3) |

## s081
Continues: s080
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: sign in order; every SA, Mail Guard and Van Attendant gets a handbag.
Transition in: cut. Framing: wide.
Layout: shot `#bag` (2.10–): `handbag-bedding-roll` scale 1.4 left x 160–890, base y 820 (roll hidden till s082); three chips stacked right x 1000–1760: "Sorting Assistant", "Mail Guard", "Van Attendant". Heading "निजी सामान" y 200.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | daily page |
| 0.00 | — | — | signatures `draw` in order 1, 2, 3 (stagger 0.4), numbers beside them |
| 2.10 | cut to `#bag` | — | heading on |
| 3.80 | — | — | chips `pop` at 3.80, 5.48, 6.66 |
| 10.20 | — | — | handbag `pop`; label "1 handbag" under it; hold |

## s082
Continues: s081
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: Rule 24: handbag + one bedding roll, max 1 m × 1.2 m girth.
Transition in: cut. Framing: wide, push to the roll at 6.56.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | handbag, chips |
| 0.00 | — | — | small red pill "Rule 24 · Vol. VII" top left of the bag `pop` |
| 1.42 | — | — | chips `color` to grey |
| 2.82 | — | — | bedding roll `pop` beside the handbag |
| 3.56 | — | — | label "सिर्फ एक roll" `fade` |
| 6.56 | {on: roll, zoom 1.1} over 1.5 s | — | dashed girth arc `draw`; key-fact text "1 m × 1.2 m girth" big (64 px) `fade` 8.28; hold |

## s083
Continues: s082
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: girth = around; the Inspecting Officer may have it opened.
Transition in: cut. Framing: zoom 1.1 held, back to wide at 1.32.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.1 on roll | — | girth label |
| 0.42 | — | — | grey line "girth = घेरा" under it |
| 1.32 | back to wide over 1 s | — | term card right "Inspecting Officer" / "निरीक्षण अधिकारी" `pop` (Hindi 1.82) |
| 4.32 | — | — | line under term "खुलवाकर देख सकता है" `fade` |
| 8.26 | — | — | grey line "official के पास नहीं होनी चाहिए ऐसी चीज़?" `fade`; hold |

## s084
Continues: no
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: checking the van: interior, fittings, glass windows, lamps.
Transition in: cut. Framing: wide.
Layout: `rms-mail-van` scale 1.2 centred (x 240–1680), base on rail y 860. Heading "Van की जाँच" y 200. Four callout tags with ink leader lines: "अंदर का हिस्सा" (door), "fittings" (notice board), "शीशे की खिड़कियाँ" (window), "lamps" (small lamp drawn on roof).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | van and heading on |
| 1.96 | — | — | grey line "Mail Agent / Mail Guard" under heading `fade` |
| 4.56 | — | — | tag 1 + leader `draw` |
| 5.80 | — | — | tag 2 |
| 6.64 | — | — | tag 3 |
| 8.48 | — | — | tag 4 |
| 9.74 | — | — | pill "टूट-फूट?" `pop` at the van's right; hold |

## s085
Continues: s084
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: this check records the van's condition; damage can be recovered from him.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | van with four tags |
| 1.68 | — | — | stamp (`form-number-stamp` scale 0.8) at top right "charge में आई हालत" `stamp` |
| 4.50 | — | — | tags `color` grey; rupee coin ink icon `pop` above "fittings" tag |
| 6.74 | — | — | line under heading "नुकसान का पैसा: उससे भरवाया जा सकता" `fade`; hold |

## s086
Continues: no
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: two kinds of damage he pays for; three chances to report.
Transition in: cut. Framing: wide.
Layout: two white cards x 160–900 and 1020–1760, y 260–700: "1 · जो उसने खुद किया"; "2 · जो पकड़ा नहीं, बताया नहीं". Strip y 780–940: "बताने के 3 मौके".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "पैसा कब भरवाया जा सकता है" and card frames on |
| 0.48 | — | — | card 1 text `fade` |
| 3.40 | — | — | card 2 text `fade`; `underline` "बताया नहीं" 5.88 |
| 6.92 | — | — | strip `reveal` with "बताने के 3 मौके" and three empty dots |

## s087
Continues: no
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: the three moments to report: start, as soon as damaged, at the end.
Transition in: cut. Framing: wide.
Component: timeline — 3 events, no years: big red labels "शुरुआत", "नुकसान के बाद", "अंत"; cards beneath: "van जाँचते समय", "जितनी जल्दी हो सके", "van छोड़ने से पहले"; title "बताने के 3 मौके"; drop caption band. Track x 200–1720, y 520.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, track and event 1 label on |
| 1.30 | — | — | card 1 `pop`, track `grow` to 1/3 |
| 2.78 | — | — | event 2 + card `pop`, track to 2/3 |
| 6.48 | — | — | event 3 + card `pop`, track full; hold |

## s088
Continues: no
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: like a rented room; then setting up the work area: four tasks.
Transition in: cut. Framing: wide.
Layout: shot `#room` (0–7.07): ink window with a cracked pane centre (x 760–1160, y 300–700); left tag "लेते समय: बताया नहीं", right tag "छोड़ते समय: आपके नाम". Shot `#area` (7.07–): heading "काम की जगह · 4 काम" y 200, four stacked step frames x 180–1740, y 290–950 at 25%.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | window drawing on, label "किराए का कमरा" y 200 |
| 2.20 | — | — | crack lines `draw` |
| 3.36 | — | — | left tag `fade` |
| 4.66 | — | — | right tag `fade`; `underline` "आपके नाम" 5.78 |
| 7.07 | cut to `#area` | — | heading + frames |

## s089
Continues: s088
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: work-area tasks 1–3.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four frames |
| 0.00 | — | — | task 1 full: "bags और bedding दूर" (handbag icon) |
| 4.84 | — | — | task 2: "portfolio खोलकर लगाना" (`portfolio-case` scale 0.3) |
| 8.38 | — | — | task 3: "papers: MDW के हिसाब से" |
| 10.12 | — | — | grey sub-line "MDW = memorandum of distribution of work" `fade`; hold |

## s090
Continues: s089
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: task 4 empty bags ready; same in an office; then the MDW term.
Transition in: cut. Framing: wide.
Layout: shot `#mdw` (10.72–): term card centre x 360–1560, y 300–700: "Memorandum of Distribution of Work" (72 px, two lines) / "कार्य-वितरण ज्ञापन".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tasks 1–3 |
| 0.26 | — | — | task 4: "खाली थैले तैयार" (`parcel-bag` scale 0.25) |
| 3.94 | — | — | sand strip under list "office में भी: खाली थैले और सामान सही जगह" `fade` |
| 10.72 | cut to `#mdw` | — | term card `pop`; Hindi 11.22 |

## s091
Continues: s090
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: the Superintendent issues it; it holds each official's duty and hours, and for a section, how bags are laid in the van.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card |
| 0.00 | — | — | grey line "जारी करता: Superintendent" `fade` |
| 2.42 | — | — | chip 1 "हर official की duty" `pop` under card (x 360–940, y 760) |
| 4.78 | — | — | chip 2 "attendance के घंटे" `pop` (x 980–1560) |
| 6.88 | — | — | chip 3 "section: van में थैले कैसे" `pop` centred y 900 |

## s092
Continues: no
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: bags laid so weight and spread are even; then charge at a changing station.
Transition in: cut. Framing: wide.
Layout: shot `#load` (0–6.96): long ink van-floor outline x 200–1720, y 380–820 with 8 `special-mail-bag` (scale 0.3) evenly placed in two rows; a balance-beam ink line beneath with level marker. Shot `#chg` (6.96–): heading "Changing station · charge लेना" y 200; four step frames x 180–1740, y 290–950.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | van floor outline on |
| 0.74 | — | — | bags `place` onto floor positions (stagger 0.15) |
| 3.72 | — | — | label "वज़न और फैलाव बराबर" `fade`; level beam `draw` 5.46 |
| 6.96 | cut to `#chg` | — | heading + frames |

## s093
Continues: s092
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: steps 1–2 of taking charge.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four frames |
| 0.32 | — | — | step 1 "जाने वाला set: यहाँ deliver होने वाली डाक दे" `fade` |
| 5.58 | — | — | step 2 "आने वाला in-charge van में: transfer डाक ले" `fade` |
| 8.48 | — | — | `highlight` words "transfer" |

## s094
Continues: s093
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: step 3 check in front of the outgoing official; step 4 sign the lists.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps 1–2 dimmed to grey |
| 0.64 | — | — | step 3 "sign से पहले जाँच: जाने वाले official के सामने" `fade` |
| 4.98 | — | — | `underline` words "सामने" |
| 6.46 | — | — | step 4 "sign: sectional mail list (+ special mail list)" `fade`; `registered-list-sheet` scale 0.3 at its right `pop` 7.26 |

## s095
Continues: s094
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: the signature is proof of correct receipt; then the crews change.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four steps |
| 1.68 | — | — | green pill "sign = सही receipt का सबूत" `pop` right of step 4 |
| 4.24 | — | — | sand strip under steps "फिर: जाने वाले उतरें → आने वाले चढ़ें" `reveal` |
| 6.20 | — | — | `highlight` "उतरें"; 9.78 `highlight` "चढ़ें"; hold |

## s096
Continues: no
Section label: PART 4 · ATTENDANCE & CHARGE
Idea: the order in one line: check first, sign after.
Transition in: cut. Framing: wide, push 1.0→1.05.
Layout: `form-number-stamp` scale 2.4 centred (x 384–1536, y 230–950); white text two lines inside.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card on, heading "क्रम" above |
| 1.40 | — | — | "जाँच पहले," `fade` (88 px) |
| 2.24 | — | — | "sign बाद में" `fade`; hold to cut |

## s097
Continues: no
Section label: RECAP · PARTS 3–4
Idea: recap of Parts 3–4 begins: the Mail Attendant's 10 minutes.
Transition in: fade. Framing: wide.
Component: recap-card — title "Part 3 और 4", seal "5"; five rows (Hindi ≥ 40 px, so card x 160–1760, y 170–990, rows 140 tall): 1 Mail Attendant / डाक परिचर · pill "10 मिनट · arrival से पहले"; 2 Count + condition / गिनती + हालत · pill "endorsement + report"; 3 Station mail box · pill "दो अलग ताले"; 4 RMS set · pill "30 मिनट · departure से पहले"; 5 Changing station / बदली स्टेशन · pill "जाँच पहले, sign बाद".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, flap title and seal on; rows empty |
| 5.34 | — | — | row 1 term `fade` |
| 7.64 | — | — | grey sub "डाक के साथ platform पर" under term `fade` |

## s098
Continues: s097
Section label: RECAP · PARTS 3–4
Idea: row 1 pill + tick; row 2.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | recap, row 1 term |
| 0.00 | — | — | row 1 pill `pop`; green tick `draw` 0.62 |
| 1.22 | — | — | row 2 term `fade` |
| 5.12 | — | — | row 2 pill `pop` |
| 8.08 | — | — | row 2 tick `draw` |

## s099
Continues: s098
Section label: RECAP · PARTS 3–4
Idea: rows 3 and 4.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked |
| 0.00 | — | — | row 3 term `fade`; pill `pop` 1.42; tick `draw` 2.70 |
| 3.08 | — | — | row 4 term `fade` |
| 6.98 | — | — | row 4 pill `pop` |
| 9.30 | — | — | grey sub under row 4 "समय: Superintendent · पहले: Head of the Circle" `fade` |

## s100
Continues: s099
Section label: RECAP · PARTS 3–4
Idea: row 4 ticks; row 5 changing station; 1 s hold after the last tick.
Transition in: cut. Framing: wide.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 |
| 1.20 | — | — | row 4 tick `draw` |
| 2.00 | — | — | row 5 term `fade` |
| 6.18 | — | — | row 5 pill `pop` |
| 8.00 | — | — | row 5 tick `draw`; hold to cut |
## s101
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: the carrier who exchanges mail stays outside the van. The recurring van, its door crossed in slate on "चढ़ता"; who a carrier can be lands as chips.
Transition: wipe from right (new part). Framing: wide, still.
Layout: `rms-mail-van` translate(360 300) scale 1.0 (x 360–1560, y 300–660), ink rail line y 660; Hindi line "Carrier, van में नहीं चढ़ता" 60 px y 760 centred; carrier chips row y 880: four sand pills (330×90) at x 160, 560, 960, 1360.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | van and rail already drawn |
| 2.00 | — | — | `type` "Carrier" English term over door (x 470 y 250, 56 px) |
| 3.36 | — | — | `draw` slate cross over `#door` (dur 0.4); `fade` Hindi line |
| 4.91 | — | — | `pop` chip "Head Sorting Assistant" |
| 6.72 | — | — | `pop` chip "Mail Agent" |
| 7.80 | — | — | `pop` chip "Mail Peon" |

## s102
Continues: s101
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: a carrier can be any official on this work; bags pass through the door or window; office–local PO exchange at the mail office door.
Transition: cut. Framing: wide, then slow push toward door (zoom 1.06) from 5.4.
Layout: as s101; fourth chip "कोई official" at x 1360 y 880. Two red arrows (ink-line, red) from platform into `#door` and the window at 5.9 and 7.4. At 9.48 a `post-office-front` (scale 0.7) slides in at right x 1560 y 160 with sign "Mail office".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s101 layout holds |
| 1.94 | — | — | `pop` chip "कोई official" |
| 5.40 | push zoom 1.06 on van | — | `draw` arrow into door, label "दरवाज़ा" 48 px |
| 7.37 | — | — | `draw` arrow into window, label "खिड़की" |
| 9.48 | — | — | `slide` post-office-front from right; sign "Mail office" types |
| 11.70 | — | — | `type` "exchange" under it, 48 px |

## s103
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: exchange at the mail office door; exchanging mail gives no right to enter; two exceptions.
Transition: cut. Framing: wide, still.
Layout: left: `post-office-front` scale 1.2 at x 140 y 300 with sign "Mail office", red arrow pointing at its door; right: white card x 860–1780, y 220–960: line 1 "डाक बदलने से अंदर आने का हक़ नहीं" 56 px; under it heading "दो अपवाद" (red 64 px) and two numbered rows (1 "Loading / Unloading", 2 waits empty slot with grey dashes).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | building + card frame |
| 0.98 | — | — | `draw` arrow at door, "दरवाज़े पर" 48 px |
| 4.72 | — | — | `fade` line 1; 5.92 `underline` words "नहीं" |
| 7.89 | — | — | `pop` "दो अपवाद" heading |
| 9.69 | — | — | `fade` row 1 "Loading" + 10.73 "/ Unloading" |

## s104
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: exception 1: Postmaster-General may let mail-office officials into the van to help load/unload.
Transition: cut. Framing: wide.
Layout: stamp-edged card left (x 140–760, y 260–900): "अपवाद 1" kicker, "Loading / Unloading"; right: van at scale 0.8 (x 820–1780, y 420) with bag (`special-mail-bag` scale 0.4) on platform at door; a green open-door arrow. Permission pill (red) "Postmaster-General" at y 260 right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + van shown |
| 1.32 | — | — | `pop` pill "Postmaster-General" |
| 3.58 | — | — | `fade` line "mail office के officials" 48 px under pill |
| 4.28 | — | — | `draw` green arrow into door |
| 6.10 | — | — | `pop` bag on the platform, then `fade` "मदद के लिए" 48 px |

## s105
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: "Postmaster-General" in Vol. V is wide; the covered posts on screen.
Transition: cut. Framing: wide, still (hold card).
Layout: title "Postmaster-General" Inter bold 80 px y 230 centred with Hindi "बड़े अर्थ में (Volume V)" 48 px grey beneath; list card x 260–1660, y 340–860, sized for all five rows (100 px each) from the start; rows 1–3 here: "Principal Chief Postmaster-General", "Chief Postmaster-General", "Regional Postmaster-General" (Inter 52 px, red bullet).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 5.20 | — | — | `fade` Hindi sub-line; `highlight` words "बड़े अर्थ" |
| 8.34 | — | — | list card `fade` (empty rows faint) |
| 9.30 | — | — | `reveal` row 1 |
| 12.12 | — | — | `reveal` row 2 |
| 14.26 | — | — | `reveal` row 3 |

## s106
Continues: s105
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: list completes (rows 4–5); meaning: permission comes from Circle/Region office and powers.
Transition: cut. Framing: wide, push to zoom 1.05 at 4.9.
Layout: as s105; rows 4 "Director of Postal Services", 5 "ये powers चलाने वाले officers". At 7.84 a sand band below the card, y 890–980: "Head of Circle / Head of Region का office + powers".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 3 rows hold; `reveal` row 4 |
| 2.74 | — | — | `reveal` row 5 |
| 4.94 | zoom 1.05 | — | rows 1–5 `color` to #6f6a63 (dim) |
| 7.84 | — | — | `fade` band text "Head of Circle" |
| 9.18 | — | — | `fade` "/ Head of Region" |

## s107
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: Mail Guard has no power of his own to call someone in daily; then the Post Office Rules 2024 definitions begin.
Transition: cut. Framing: wide.
Layout: left half: term card "Mail Guard" / "डाक रक्षक" x 140–900 y 300–560; under it a slate-struck line "रोज़ अंदर बुलाने की power" 52 px y 700 with slate cross. Right half: document card x 1000–1780 y 260–960, header "Post Office Rules 2024 · Rule 2(1)" Georgia 44 px; empty until next scene.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Mail Guard term card shown |
| 2.80 | — | — | `fade` line "रोज़ अंदर बुलाने की power" |
| 5.34 | — | — | `strike` line (slate) + `draw` slate cross |
| 6.20 | — | — | `fade` document card + header types |

## s108
Continues: s107
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: Circle Head = Chief Postmaster General (or officer with its powers); Regional Head = Postmaster General.
Transition: cut. Framing: wide then camera `{on: '#doc', zoom 1.25}` at 0.3 (left side leaves frame edge softly; doc fully in frame).
Layout: inside document card two rows: Row 1 y 420: "Circle Head" Inter bold 56 px, "= Chief Postmaster General" Georgia 48 px, grey "(या उसकी powers वाला officer)" 44 px. Row 2 y 700: "Regional Head" / "= Postmaster General" / grey line (next scene). Source line "Post Office Rules 2024, Rule 2(1)(c), (i)" grey 36 px bottom.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s107 holds |
| 0.30 | push on doc 1.25 | — | `fade` "Circle Head" |
| 2.22 | — | — | `fade` "= Chief Postmaster General"; `highlight` it |
| 4.68 | — | — | `fade` grey line 1 |
| 7.48 | — | — | `fade` "Regional Head" |
| 9.98 | — | — | `fade` "= Postmaster General" |

## s109
Continues: s108
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: finish row 2's "or officer"; second exception: Cage TB listed in the due mail list.
Transition: cut at 0, then sub-shot at 3.86. Framing: zoomed doc, then fresh wide shot.
Sub-shots: `#doc-shot` 0, `#cage-shot` 3.86.
Layout cage-shot: left stamp card "अपवाद 2" + "Cage TB" 96 px (x 140–760, y 280–700); right `mail-van-cage-tb` scale 0.75 at x 800 y 340 (cage on right); `registered-list-sheet` scale 0.8 at x 140 y 720 band "Due mail list".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | doc zoom 1.25 | — | `fade` row 2 grey line "(या उसकी powers वाला officer)" |
| 3.86 | wide (cage-shot) | — | stamp card + cage cutaway shown |
| 5.14 | — | — | `pulse` `#cage`; `highlight` "Cage TB" |
| 6.28 | — | — | `slide` due mail list up; band text types |
| 8.98 | — | — | `fade` "खोलना / बंद करना" 48 px under stamp |

## s110
Continues: s109
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: for prescribed Cage TBs, HSA / Mail Agent / mail office official may enter — a separate rule from the loading permission.
Transition: cut. Framing: wide.
Layout: as s109 cage-shot; three role chips (300×80) below the cutaway at y 840, x 820/1150/1480. At 8.12 two small tags above the cutaway at y 200: "नियम A: Loading मदद" (grey outline) and "नियम B: Cage TB" (yellow outline).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout holds |
| 0.96 | — | — | `pop` chip "Head Sorting Assistant" |
| 3.08 | — | — | `pop` chip "Mail Agent" |
| 4.14 | — | — | `pop` chip "Mail office official" |
| 8.12 | — | — | `fade` tags A and B; `underline` words "अलग" in B |

## s111
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: the purpose of entering decides the rule; at the terminal, HSA enters the van.
Transition: cut. Framing: wide.
Layout: key-fact stamp (`form-number-stamp` scale 1.8, centred x 528–1392, y 200–740): "काम तय करता है नियम" white 64 px. Below y 820–960: "Terminal" English 56 px + "→ Head Sorting Assistant van में" Hindi 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card drawn, empty text area |
| 0.84 | — | — | `fade` "काम"; 2.00 "तय करता है नियम" `words` |
| 4.96 | — | — | `fade` "Terminal" |
| 5.90 | — | — | `fade` Hindi line |

## s112
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: at terminal: check Cage TB seal and tying → open → tally bags with mail list → take delivery; key goes on in sealed cover.
Transition: cut. Framing: wide.
Component: step-list — four steps (Hindi only, no English titles), red badges; drop the closing chip; add a small sealed-envelope icon with `key-icon` beside step 4's tail note.
Layout: title "Terminal पर Cage TB" red 64 px y 220; steps x 260–1660 at y 330/470/610/750 (120 tall); note card y 880: key icon + "चाबी → sealed cover में आगे".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 1.64 | — | — | `slide` step 1 "seal और बँधाई देखना" |
| 4.32 | — | — | step 2 "खोलना" |
| 6.22 | — | — | step 3 "थैले mail list से मिलाना" |
| 8.56 | — | — | step 4 "तब delivery लेना" + green tick |
| 10.28 | — | — | `pop` key icon; `fade` note |

## s113
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: leaving van/office: during a trip no official leaves the van at an intermediate station, except in special cases with permission.
Transition: cut. Framing: wide.
Layout: van scale 0.9 centred x 420–1500 y 260–584, rail y 584; three station dots on a grey line below y 700 (x 400, 960, 1520), middle labelled "बीच का station"; red text at y 830 "Van नहीं छोड़ता" 60 px. Permission chips y 940 appear in s114.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | van + line shown |
| 2.56 | — | — | `fade` "Trip · फेरा" term at top y 200 (English 56, Hindi 44) |
| 4.46 | — | — | `pulse` middle dot, label fades |
| 5.96 | — | — | `fade` "Van नहीं छोड़ता"; `underline` "नहीं" |
| 7.38 | — | — | `fade` "सिर्फ खास हालात में +" grey 44 px y 940 |
| 9.10 | — | — | `pop` chip "Head Sorting Assistant" y 940 right |

## s114
Continues: s113
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: …or Superintendent / Inspector permission. Mail office too: not left during working hours.
Transition: cut, sub-shot at 3.34. 
Sub-shots: `#van-shot` 0, `#office-shot` 3.34.
Layout office-shot: `post-office-front` scale 1.5 centred x 645–1275 y 230–740 sign "Mail office"; text y 830 "working hours में office नहीं छोड़ा जाता" 56 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `pop` chip "Superintendent" |
| 1.40 | — | — | `pop` chip "Inspector" |
| 3.34 | wide (office) | — | building + sign shown |
| 4.50 | — | — | `fade` "working hours" phrase |
| 7.38 | — | — | `fade` rest; `underline` "नहीं" |

## s115
Continues: s114
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: only HSA may step out to exchange mail; on the platform, after exchange the platform-side window shuts.
Transition: cut at 0 then sub-shot at 6.03.
Sub-shots: `#office-shot` 0, `#van-shot2` 6.03.
Layout van-shot2: `rms-mail-van` translate(360 320) scale 1.0, platform strip (sand) under it y 680–760 labelled "Platform"; `van-window-shutter` above the platform-side window, hidden.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` chip "बस Head Sorting Assistant" over sign area y 200 |
| 1.88 | — | — | `draw` arrow out of door, "डाक बदलने" 48 px |
| 6.03 | wide (van) | — | van + platform shown |
| 7.92 | — | — | `fade` "exchange के बाद" 52 px y 860 |
| 10.87 | push zoom 1.1 on window | — | `slide` shutter down (from up, dist 120) over window; `fade` "खिड़की बंद" |

## s116
Continues: s115
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: window stays shut till train moves; on duty no talking with passengers or acquaintances.
Transition: cut. Framing: holds zoom 1.1, returns to 1.0 at 2.8.
Layout: as s115; shutter stays down; at 2.82 a sand panel right x 1180–1780 y 820–980: "Duty पर: यात्रियों / जान-पहचान वालों से बात नहीं" (two lines 48 px) with a small slate speech-bubble icon crossed.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.1 | — | shutter shut; `fade` "train चलने तक" 48 px |
| 1.60 | — | — | `underline` "खिड़की बंद" |
| 2.82 | zoom 1.0 | — | `slide` panel up |
| 5.10 | — | — | `fade` line text |
| 7.96 | — | — | `draw` slate cross on bubble |

## s117
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: fire safety: four things strictly forbidden in a mail van.
Transition: cut. Framing: wide.
Layout: title "आग से बचाव" red 72 px y 220; subtitle "Mail van में सख़्त मना" 48 px y 300. 2×2 grid of white cards x 200–1720, y 380–960 (each 740×270) with simple ink icon left and Hindi label right: cigarette "Smoking", pot "खाना पकाना", flame "खुली लौ", gate-person-outline "अनधिकृत व्यक्ति". Slate cross on each.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 1.82 | — | — | `fade` subtitle; 3.50 `fade` empty grid outlines |
| 5.34 | — | — | `pop` card 1 + slate cross |
| 6.10 | — | — | `pop` card 2 + cross |
| 7.38 | — | — | `pop` card 3 + cross |
| 9.22 | — | — | `pop` card 4 + cross |

## s118
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: breaking it can mean removal; stove or private lamp only with the Divisional Superintendent's specific written authority.
Transition: cut. Framing: wide.
Layout: top band y 200: "सज़ा: removal तक" (red pill "removal" Inter bold). Document card x 200–1720, y 330–960: left `stove-icon` scale 0.9 at x 260 y 420 and a lamp icon; right exact text Georgia 52 px: "…only with the specific written authority of the Divisional Superintendent." Source grey: "Postal Manual Vol. VII, 9th ed." `round-postmark` hidden for s119.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | band frame + doc card shown |
| 1.52 | — | — | `pop` pill "removal" |
| 4.34 | — | — | `draw` stove icon; 5.42 lamp icon |
| 6.60 | — | — | `type` Georgia text |
| 8.66 | — | — | `highlight` words "specific written authority" |
| 9.78 | — | — | `fade` "सार (gist)" panel "सिर्फ लिखित इजाज़त से" |

## s119
Continues: s118
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: even then no fuel and never opened; exam trap: it's permission to carry a closed stove.
Transition: cut, sub-shot at 6.38.
Sub-shots: `#doc-shot` 0, `#trap-shot` 6.38.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल", trap line in Hindi "इजाज़त = बंद stove ले जाना"; two cards: "ले जाना" (green tick, correct) and "जलाना" (slate struck, tricky card yellow border); drop stamp numbers; remember bar holds key-fact "Stove: ले जाना, जलाना नहीं" (completes s120).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | doc holds; `fade` chip "जलने वाला पदार्थ नहीं" y 880 inside the card |
| 4.94 | — | — | `fade` chip "खोला नहीं जाएगा" |
| 6.38 | wide (trap) | — | banner shown |
| 8.70 | — | — | `pop` card "ले जाना" |
| 9.64 | — | — | `draw` green tick on it |

## s120
Continues: s119
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: no cooking or lighting a flame with it; compliance is the Mail Agent / Mail Guard's responsibility.
Transition: cut. Framing: wide.
Layout: trap layout; card 2 "जलाना / खाना पकाना" lands; remember bar (`form-number-stamp` style strip) "Stove: ले जाना, जलाना नहीं". At 6.53 a red pill to the right of the remember bar: "ज़िम्मेदारी: Mail Agent / Mail Guard".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap holds |
| 0.46 | — | — | `pop` card 2 "खाना पकाना / लौ जलाना" |
| 4.06 | — | — | `strike` card 2 (slate) + cross |
| 4.40 | — | — | `fade` remember bar "Stove: ले जाना, जलाना नहीं" |
| 6.53 | — | — | `fade` pill "ज़िम्मेदारी" |
| 7.51 | — | — | `fade` "Mail Agent / Mail Guard" in pill |

## s121
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: Supervising Officers check compliance, by surprise visits too, note it in their diary; act at once on lapses.
Transition: cut. Framing: wide.
Component: cause-chain — 3 stages (no English titles beyond the term): 1 "Surprise visit" (eye icon), 2 "Diary में लिखना" (`rough-notebook`-style drawn notebook icon), 3 "तुरंत कार्रवाई" (yellow, last). Title "Supervising Officers" red 64 px + "जाँच" 44 px grey.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 1.56 | — | — | `fade` subtitle "पालन जाँचते हैं" |
| 4.08 | — | — | `slide` card 1 |
| 6.34 | — | — | `draw` arrow; `slide` card 2 |
| 9.56 | — | — | `draw` arrow; `slide` card 3 |

## s122
Continues: s121
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: action also on the Mail Agent/Guard who allowed it; then: serious illness on duty.
Transition: cut, sub-shot at 4.69.
Sub-shots: `#chain-shot` 0, `#ill-shot` 4.69.
Layout ill-shot: van scale 0.85 left x 140–1160 y 300–606; white card right x 1220–1780 y 260–900: title "गंभीर बीमारी" red 64 px; empty rows for s123.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chain holds |
| 0.26 | — | — | `fade` note strip "उस Mail Agent / Mail Guard पर भी" y 900 |
| 4.69 | wide (ill) | — | van + card shown |
| 5.51 | — | — | `pop` title |
| 7.85 | — | — | `pulse` van; small red cross-mark first-aid icon on van |

## s123
Continues: s122
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: who reports to whom: Mail Agent/Guard → train's Guard + Superintendent; in mail office HSA → Superintendent.
Transition: cut. Framing: wide.
Layout: card rows (each 2 lines, 48 px): row 1 y 380 "Van: Mail Agent / Guard →", "train का Guard" chip; row 2 y 540 "→ Superintendent" chip; row 3 y 720 "Mail office: Head Sorting Assistant → Superintendent".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card holds |
| 0.30 | — | — | `fade` row 1 lead |
| 2.98 | — | — | `pop` chip "train का Guard" |
| 5.10 | — | — | `pop` chip "Superintendent" |
| 7.62 | — | — | `fade` row 3 |

## s124
Continues: no
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: if the HSA himself is ill, the senior Sorting Assistant takes charge; single-official unit sends news by telegraph or fax.
Transition: cut. Framing: wide.
Layout: two side-by-side cards x 140–940 and 980–1780, y 260–940. Left: "अगर in-charge खुद बीमार" → red pill "senior Sorting Assistant" + "charge लेता है". Right: "अकेला official" → icons: telegraph (`photo:indian-telegram-form-cutout` small, scale fit 300 wide, tilted 2°) and fax icon (ink), labels "telegraph", "fax".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both card frames + headings |
| 2.06 | — | — | `pop` pill "senior Sorting Assistant" |
| 3.48 | — | — | `fade` "charge लेता है" |
| 4.74 | — | — | `fade` right heading text |
| 8.40 | — | — | `pop` telegram cut-out |
| 9.26 | — | — | `pop` fax icon |

## s125
Continues: s124
Section label: PART 5 · VAN ENTRY & SAFETY
Idea: otherwise a letter or a quick message, as the case needs.
Transition: cut. Framing: wide.
Layout: as s124; under right icons a third icon row y 820: envelope icon "letter" + "जल्दी संदेश" 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s124 holds; `fade` "बाकी मामलों में" grey 44 px |
| 3.00 | — | — | `pop` envelope icon "letter" |
| 4.08 | — | — | `fade` "जल्दी वाला संदेश" |

## s126
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: the due mail list is the basis of exchange: for a section, the stations; for a mail office, the hours.
Transition: wipe from right (new part). Framing: wide.
Photo: indian-railway-mail-loading — paper cut-out, white border, tilted −2°, x 120–820 y 260–780, caption "RMS exchange" grey 36 px; if not found, draw van+bags (`rms-mail-van` scale 0.55 + two `special-mail-bag`).
Layout: right: `registered-list-sheet` scale 1.5 (480×630) at x 900 y 220, band "Due mail list" white; beside it x 1420–1800 two tags: "Section → stations", "Mail office → घंटे".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo + empty list sheet shown |
| 1.48 | — | — | `type` band "Due mail list"; `pulse` sheet |
| 3.20 | — | — | `fade` tag "Section" |
| 5.74 | — | — | `fade` "→ stations" |
| 7.84 | — | — | `fade` tag "Mail office" |
| 10.48 | — | — | `fade` "→ घंटे" |

## s127
Continues: s126
Section label: PART 6 · RECEIPT & DISPATCH
Idea: it also gives mail details and which mail goes closed in transit bags; next: order of exchange.
Transition: cut. Framing: wide.
Layout: list sheet rows fill: row 1 "डाक का ब्योरा" 44 px, row 2 "transit bags में बंद" with small `special-mail-bag` icon. At 7.54 heading at top y 200 "Exchange का क्रम" red 56 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout holds |
| 1.18 | — | — | `fade` row 1 |
| 4.54 | — | — | `fade` row 2 + `pop` bag icon |
| 7.54 | — | — | `fade` heading |

## s128
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: section first receives, then gives; mail office first gives, then receives.
Transition: cut. Framing: wide.
Component: compare-cards — two cards: left (red band) "Section" / "अनुभाग": "1 लेता · 2 देता"; right (yellow band) "Mail office" / "डाक कार्यालय": "1 देता · 2 लेता". Drop question line and VS disc text kept "VS"; takeaway band in s129.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards' bands shown; `type` "Section" |
| 2.72 | — | — | `fade` "1 लेता" (green-free ink), arrow into card |
| 4.80 | — | — | `fade` "2 देता" |
| 7.18 | — | — | `type` "Mail office" on right band |

## s129
Continues: s128
Section label: PART 6 · RECEIPT & DISPATCH
Idea: mail office gives first, then takes; at big stations with many bags, to make room in the van…
Transition: cut. Framing: wide.
Layout: as s128; takeaway band y 860–980: "Section पहले लेता · Mail office पहले देता" (highlight on "पहले").

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` right "1 देता" |
| 2.78 | — | — | `fade` "2 लेता" |
| 4.90 | — | — | `fade` takeaway band; `highlight` words "पहले" (both) |
| 7.40 | — | — | `pulse` left card |

## s130
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: Head of the Circle may let the section give first; where prescribed, exchange at both doors of the transit section.
Transition: cut, sub-shot at 5.22.
Sub-shots: `#perm-shot` 0, `#doors-shot` 5.22.
Layout perm-shot: red pill "Head of the Circle" 56 px y 360; under it "section पहले दे सकता है" 56 px. Doors-shot: `rms-mail-van` scale 1.0 translate(360 300); two labelled red arrows into both ends: left "main entrance", right "डाक वाला हिस्सा" (48 px, y 720).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `pop` pill |
| 2.06 | — | — | `fade` permission line |
| 5.22 | wide (doors) | — | van shown |
| 9.72 | — | — | `draw` arrow 1 + label "main entrance" |
| 10.22 | — | — | `draw` arrow 2 + label "डाक वाला हिस्सा" |

## s131
Continues: s130
Section label: PART 6 · RECEIPT & DISPATCH
Idea: so there's no detention; proof of transfer is a receipt — receipt book where no mail list.
Transition: cut, sub-shot at 2.00.
Sub-shots: `#doors-shot` 0, `#proof-shot` 2.00.
Layout proof-shot: key-fact stamp left (scale 1.4, x 140–812 y 300–720) "Transfer का सबूत = receipt"; right white card x 900–1780 y 260–960 with two rows: "Mail list नहीं → receipt book", row 2 for s132.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` "detention न हो" 52 px y 900 |
| 2.00 | wide (proof) | — | stamp shown |
| 3.36 | — | — | `fade` "= receipt" inside stamp |
| 4.58 | — | — | `fade` row 1 lead |
| 7.16 | — | — | `fade` "receipt book" |

## s132
Continues: s131
Section label: PART 6 · RECEIPT & DISPATCH
Idea: otherwise the Mail Peon's Book, MS-28; sections keep blank mail list forms for the third copy.
Transition: cut. Framing: wide.
Layout: row 2: "बाकी →" + term "Mail Peon's Book" Inter bold 52 + `form-number-stamp` scale 0.6 "MS-28". Row 3 y 800: "तीसरी copy: mail list के खाली forms" 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout holds |
| 0.56 | — | — | `fade` "Mail Peon's Book" |
| 2.30 | — | — | `stamp` MS-28 card |
| 5.42 | — | — | `fade` row 3 |
| 8.12 | — | — | `highlight` words "खाली forms" |

## s133
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: the Mail Guard/Agent opens a transit bag addressed to him himself and tallies the bags inside with its mail list.
Transition: cut. Framing: wide.
Layout: big `special-mail-bag` scale 1.2 (432×552) at x 240 y 300, tag "Transit bag"; three small bags (scale 0.35) to its right x 800–1200 y 640, hidden; `registered-list-sheet` scale 1.2 x 1400 y 300 band "Mail list". Text y 220 "अपने नाम का → खुद खोलना" 52 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | transit bag shown, tag types |
| 0.42 | — | — | `fade` header text |
| 5.86 | — | — | `out` seal on bag (seal fades); `fade` "खोला" |
| 6.74 | — | — | small bags `slide` from left, stagger 0.2 |
| 8.92 | — | — | list `slide`; 10.04 `draw` tick lines matching bags→list |

## s134
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: special care for account bags and BO bags; forward bags are arranged in a set order (table on screen); in a mail office, till dispatch…
Transition: cut, sub-shot at 4.30.
Sub-shots: `#care-shot` 0, `#table-shot` 4.30.
Layout care: two yellow-outlined chips centred y 480: "account bags" / "branch office bags" with "खास ध्यान" 56 px.
Table-shot: table card x 140–1780 y 200–980, red header "Forward bags", rows: Section group label col 260 wide: (1) "beat के stations के थैले → तुरंत तय transit bags में" (2) "transit bag तय नहीं → अलग hooks पर, stations के क्रम में" (3) "terminal station के थैले → van के एक सिरे पर, साथ-साथ" (4) Mail office: "dispatch तक in-charge की custody, ताले वाला mail box, चाबी उसी के पास". Rows 44 px, 160 tall.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `pop` chip 1 |
| 1.46 | — | — | `pop` chip 2; 3.10 `fade` "खास ध्यान" |
| 4.30 | wide (table) | — | header + "Section" group label |
| 6.52 | — | — | `reveal` row 1 |
| 8.68 | — | — | `reveal` row 2 |
| 9.48 | — | — | `reveal` row 3 |
| 10.14 | — | — | `fade` "Mail office" group label |
| 11.80 | — | — | `reveal` row 4 (first half "dispatch तक") |

## s135
Continues: s134
Section label: PART 6 · RECEIPT & DISPATCH
Idea: locked mail box, key with the in-charge; then the four steps of closing a transit bag on screen.
Transition: cut, sub-shot at 6.49.
Sub-shots: `#table-shot` 0, `#close-shot` 6.49.
Layout close-shot: Component step-list — title "Transit bag बंद करना" red 60 px; four steps all shown readable: 1 "entries से मिलान" 2 "थैला, डोरी, label, seal" 3 "थैले + mail list अंदर" 4 "label, बंद, seal"; right a `special-mail-bag` scale 0.8 x 1440 y 420.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `highlight` words "ताले वाला mail box" in row 4 |
| 2.66 | — | — | `pop` `key-icon` beside row 4; `highlight` "चाबी उसी के पास" |
| 6.49 | wide (close) | — | title + bag shown |
| 7.17 | — | — | step 1 `slide` |
| 8.19 | — | — | step 2; 8.67 step 3; 9.23 step 4 (stagger to be readable through s136) |

## s136
Continues: s135
Section label: PART 6 · RECEIPT & DISPATCH
Idea: one rule: the transit bag is closed and sealed in the presence and direct supervision of the HSA, Head Mail Guard or Mail Agent.
Transition: cut. Framing: push zoom 1.05 slowly.
Layout: steps hold (dim to #6f6a63 at 2.06); a yellow-outlined band y 860–980 across the bottom: "मौजूदगी + सीधी निगरानी" 52 px; the bag leaves (`out`) at 2.06 and three role pills stack in its place (x 1240–1780, y 300–700).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | steps hold |
| 2.06 | zoom 1.05 | — | steps `color` to grey; bag `out` |
| 3.15 | — | — | `pop` pill "Head Sorting Assistant" |
| 4.80 | — | — | `pop` "Head Mail Guard"; 6.04 `pop` "Mail Agent" |
| 7.10 | — | — | `fade` band "मौजूदगी" |
| 8.32 | — | — | `fade` "+ सीधी निगरानी"; `highlight` it |

## s137
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: checking afterwards does not meet the rule; then preparing before exchange: section sorts out that station's bags well ahead.
Transition: cut, sub-shot at 5.54.
Sub-shots: `#myth-shot` 0, `#prep-shot` 5.54.
Myth-shot: Component myth-fact — myth "बाद में बस जाँच लेना" struck slate; fact "बंद और seal: निगरानी में" with postmark "सही".
Prep-shot: heading "Exchange से पहले की तैयारी" red 60 px y 220; grey station line y 700 with a still van icon (`rms-mail-van` scale 0.4); three station dots, the next one "देने वाला station" yellow; bags group sorted at left of it.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card shown |
| 2.00 | — | — | `strike` myth (slate) + cross |
| 3.11 | — | — | `fade` fact card + `stamp` postmark |
| 5.54 | wide (prep) | — | heading + line |
| 8.30 | — | — | `fade` "Section" label on van icon |
| 11.34 | — | — | `pop` three small bags before the yellow dot; "काफ़ी पहले छाँटना" 48 px |

## s138
Continues: no
Section label: PART 6 · RECEIPT & DISPATCH
Idea: TMO does the same well before its dispatch time; loose bags on one side, transit-bag bags on the other.
Transition: cut. Framing: wide.
Layout: top pill "TMO" + `clock-icon` scale 0.6 "dispatch time से पहले" 48 px y 220–360. Floor line y 860; left group x 200–820 label "loose थैले" (three `special-mail-bag` scale 0.4); right group x 1100–1720 label "transit bags वाले" (four small bags); divider dashed line x 960.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill + floor line + divider |
| 2.26 | — | — | `pop` clock; `fade` text |
| 6.34 | — | — | left bags `fall` onto floor stagger 0.15; label fades |
| 8.86 | — | — | right group label fades |

## s139
Continues: s138
Section label: PART 6 · RECEIPT & DISPATCH
Idea: the second lot is arranged by its own transit bag; the count of bags to give is checked.
Transition: cut. Framing: wide.
Layout: right group: four bags `fall` in two clusters under two tags "TB-A" "TB-B" (white tags). At 6.76 a line at y 940: "देने वाले थैलों की गिनती" 48 px.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fall` right bags stagger 0.15 |
| 3.48 | — | — | `fade` tags under clusters |
| 6.76 | — | — | `fade` count line |
| 9.04 | — | — | `draw` a small tick by each group (stagger 0.3) |

## s140
Continues: s139
Section label: PART 6 · RECEIPT & DISPATCH
Idea: the Mail Guard / Agent personally makes sure; then an example: a section has bags for an intermediate station…
Transition: cut, sub-shot at 4.56.
Sub-shots: `#sort-shot` 0, `#ex-shot` 4.56.
Ex-shot: "Example" kicker grey 44 px y 200; station line x 200–1720 y 520: start (van icon), middle station dot "बीच का station", end dot "terminal"; bags under van: two groups — middle (yellow tag), terminal (grey tag).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` pill "Mail Guard / Mail Agent: खुद पक्का" y 230 |
| 4.56 | wide (ex) | — | kicker + line |
| 6.92 | — | — | `pop` middle dot + label |
| 8.70 | — | — | `pop` middle bag group under van |

## s141
Continues: s140
Section label: PART 6 · RECEIPT & DISPATCH
Idea: terminal bags too; middle bags set for their disposal, terminal bags kept apart.
Transition: cut. Framing: wide.
Layout: as s140; terminal bag group below van; at 3.76 middle group `move` to a spot under middle dot (by [560, 0]); terminal group `move` to far left end "अलग" (by [-80, 0]) with dashed boundary.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout holds |
| 0.40 | — | — | `pop` terminal dot + label; `pop` terminal bag group |
| 3.76 | — | — | middle group `move` toward middle dot; "निपटान" 44 px |
| 7.84 | — | — | `draw` dashed box round terminal group; "अलग" 48 px |

## s142
Continues: s141
Section label: PART 6 · RECEIPT & DISPATCH
Idea: count the bags to give before exchange: no bag left behind, none carried past its destination.
Transition: cut. Framing: push zoom 1.06 on middle group.
Layout: count label "गिनती" over middle group; two outcome lines at y 820/920 left aligned x 200: "कोई थैला पीछे नहीं छूटता" and "मंज़िल से आगे नहीं जाता", each with green tick.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.06 | — | `fade` "गिनती" label |
| 2.70 | — | — | `pulse` middle bags (stagger 0.15) |
| 4.32 | — | — | `fade` line 1; 5.78 `draw` tick |
| 6.78 | — | — | `fade` line 2; 8.72 `draw` tick |

## s143
Continues: no
Section label: RECAP · PARTS 5–6
Idea: recap begins: carrier normally outside the van; entry for loading help needs Postmaster-General's permission.
Transition: fade. Framing: wide.
Component: recap-card — title "Part 5 और 6" on the flap, seal "4"; rows (English term, Hindi, pill): 1 "Carrier" / "बाहर" pill "मदद: Postmaster-General"; 2 "Cage TB" / "अलग नियम"; 3 "Stove / lamp" / "Divisional Superintendent"; 4 "Exchange" / "Section लेता · Office देता". Card fills x 220–1700, y 180–990.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card + flap title shown |
| 5.84 | — | — | row 1 term `fade` |
| 8.24 | — | — | row 1 Hindi "van के बाहर" |
| 10.00 | — | — | row 1 pill |
| 11.04 | — | — | `draw` green tick row 1 |

## s144
Continues: s143
Section label: RECAP · PARTS 5–6
Idea: Cage TB has its own rule; stove/lamp only with Divisional Superintendent's specific written authority.
Transition: cut. Framing: wide.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows hold |
| 0.90 | — | — | row 2 "Cage TB" fades |
| 3.58 | — | — | pill "अलग नियम"; 4.52 green tick |
| 5.24 | — | — | row 3 "Stove / lamp" |
| 6.76 | — | — | pill "Divisional Superintendent" |
| 8.52 | — | — | `highlight` "specific written" line under pill (Hindi "लिखित इजाज़त") |

## s145
Continues: s144
Section label: RECAP · PARTS 5–6
Idea: only to carry; after exchange the platform window shut till train moves; section takes first, mail office gives first.
Transition: cut. Framing: wide.
Layout: row 3 pill gains "सिर्फ ले जाना"; a fifth slim row (window) appears inside the card above row 4: "Platform खिड़की" / "बंद, train चलने तक"; card rows re-spaced from the start (5 rows of 140 px, the fifth empty until now).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` "सिर्फ ले जाना"; 1.08 green tick row 3 |
| 2.24 | — | — | row "Platform खिड़की" fades |
| 6.88 | — | — | pill "बंद, train चलने तक" + tick |
| 8.66 | — | — | row 4 "Exchange" + "Section पहले लेता" |
| 10.48 | — | — | "Mail office पहले देता"; 11.90 tick |

## s146
Continues: no
Section label: RECAP · PARTS 5–6
Idea: MS-28 is the Mail Peon's Book; own transit bag: open it yourself; close it under direct supervision.
Transition: cut. Framing: wide.
Layout: left key-fact stamp (`form-number-stamp` scale 1.4, x 140–812 y 300–720): "MS-28" 120 px + "Mail Peon's Book" 44 px. Right envelope panel x 900–1780 y 260–960 two tick rows: "Transit bag: खुद खोलना", "बंद करना: सीधी निगरानी में".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp + panel frame shown |
| 0.48 | — | — | `stamp` "MS-28" |
| 1.94 | — | — | `fade` "Mail Peon's Book"; 3.30 green tick |
| 4.80 | — | — | row 1 fades; 6.28 tick |
| 7.10 | — | — | row 2 fades; 9.50 tick (holds 1 s to cut) |
## s147
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: the Record Officer hands the next trip's work-papers to the in-charge (three possible posts).
Transition in: wipe from right (new part), 0.6 s.
Framing: wide, still.
Layout: left, `piece:post-office-front` scale 1.1 at (180–640, 330–700), sign plate lettered "Record Office" (Inter 40). Ink arrow (draws) from its door to the right. Right, white card (900–1780, 260–900): heading "work-papers" Inter bold 64 red at y 340, under it Hindi "अगली trip / working hours के लिए" 44 grey; three stacked pills (red, white text 52) at y 520, 650, 780: "Mail Agent", "Head Mail Guard", "Mail Guard". Source grey 34 at y 960: "Postal Manual Vol. VII".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | building + card with heading already on screen |
| 0.42 | — | — | `fade` Hindi line under heading |
| 3.54 | — | — | `highlight` "Record Office" sign; `draw` arrow (0.7) |
| 5.58 | — | — | `slide` pill "Mail Agent" from left |
| 6.82 | — | — | `slide` pill "Head Mail Guard" |
| 8.66 | — | — | `slide` pill "Mail Guard"; hold to cut |

## s148
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: the order of work on the papers: entries → stamp → shown to the Record Officer.
Transition in: cut.
Framing: wide; slow push-in 1.0→1.04.
Layout: Component: step-list, adapted to 3 steps in a row (not stacked), no closing chip: red title "Work-papers: क्रम" at y 230. Three white step cards (x 140–660, 700–1220, 1260–1780; y 380–820), red number badges; card 1 "entries" Inter 60 + Hindi "in-charge, ज़रूरत हो तो दूसरों की मदद से" 40; card 2 a `round-postmark` (scale 0.9) lettered "STAMP" + Hindi "तैयार होने पर stamp" ; card 3 "Record Officer" 56 + Hindi "को दिखाना". Red arrows between cards draw on.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + card 1 frame with badge 1 |
| 1.40 | — | — | `words` "entries"; 2.64 `fade` Hindi line |
| 5.04 | push-in begins | — | `draw` arrow 1; card 2 `pop` |
| 6.10 | — | — | `stamp` postmark "STAMP" |
| 7.86 | — | — | `draw` arrow 2; card 3 `pop` |
| 8.30 | — | — | `words` "Record Officer"; 9.92 `fade` Hindi; hold |

## s149
Continues: s148
Section label: PART 7 · WORK-PAPERS
Idea: Record Officer stamps the set's daily report; where fixed, the in-charge collects the papers himself.
Transition in: cut.
Framing: same as s148's end (zoom 1.04), then eases back to 1.0 by 4.8.
Layout: s148 layout stays; card 3 gets a small sand chip under it (1300–1740, 700–790): "daily report पर भी stamp". At 4.84 a sand strip across the bottom (140–1780, 860–990): "जहाँ तय है: papers in-charge खुद लेता है" 46.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.04 | — | s148 frame as it ended |
| 2.26 | — | — | `pop` chip "daily report पर भी stamp" |
| 3.40 | — | — | `stamp` small copy of postmark on the chip (scale 0.5) |
| 4.84 | ease to 1.0 | — | `slide` bottom strip up (text in group) |
| 7.42 | — | — | `highlight` words "in-charge खुद" ; hold |

## s150
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: the job can't be passed to another Sorting Assistant; then the four records table starts.
Transition in: cut.
Framing: wide, still.
Layout: top band (140–1780, 180–380): key-fact stamp `piece:form-number-stamp` scale 1.0 at left (160–640) "खुद लेना" white 56; beside it "दूसरे Sorting Assistant को नहीं" 50 with a slate cross before "Sorting Assistant". Below (140–1780, 440–980): Component: compare-table, moulded into a 2-column records table: red header row "FORM · फ़ॉर्म" | "क्या है"; four empty rows waiting (row frames only, cream/white).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card "खुद लेना" already on screen |
| 2.50 | — | — | `fade` line "दूसरे Sorting Assistant को नहीं" |
| 4.62 | — | — | `draw` slate cross before it |
| 6.14 | — | — | `reveal` table card from up with header (0.6) |
| 6.98 | — | — | `fade` four empty row frames, stagger 0.12; hold |

## s151
Continues: s150
Section label: PART 7 · WORK-PAPERS
Idea: the records table fills, row by row.
Transition in: cut.
Framing: medium on the table: camera `{on: '#records', zoom: 1.15}` over first 1 s (top band leaves frame upward; table edges stay in frame).
Layout: rows at y 560, 660, 760, 860 of the table: left cell form number Inter bold 56 red; right cell Hindi 44 ink.
Row 1 "M-42" | "transit section का mail abstract"; Row 2 "M-43" | "mail office का mail abstract"; Row 3 "MS-83" | "daily report".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push to table 1.15 | — | table with header and empty rows |
| 0.00 | — | — | `type` "M-42" (cps 12) |
| 1.32 | — | — | `fade` "transit section का mail abstract" |
| 4.56 | — | — | `type` "M-43" |
| 5.74 | — | — | `fade` "mail office का mail abstract" |
| 8.26 | — | — | `type` "MS-83" |
| 10.08 | — | — | `fade` "daily report" |

## s152
Continues: s151
Section label: PART 7 · WORK-PAPERS
Idea: last row, then the mail abstract's two parts: Mails and Bags.
Transition in: cut.
Framing: table zoom 1.15 at 0; at 4.16 cut to sub-shot.
Sub-shots: `#tbl` 0.00 (the table, row 4 "MS-28" | "Mail Peon's Book"); `#abs` 4.16 (camera back to 1.0): `piece:mail-abstract-form` scale 1.1 centred (190–1730, 180–1016), title band lettered white "Mail Abstract (M-42 / M-43)" 48.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.15 | — | table rows 1–3 shown |
| 0.20 | — | — | `type` "MS-28" |
| 1.94 | — | — | `fade` "Mail Peon's Book" (whole table now read; hold 2 s) |
| 4.16 | 1.0 | — | shot `#abs`: form with title band visible |
| 8.94 | — | — | `fade` label "Mails" in #mails-label (Inter bold 52); `highlight` the Mails block |
| 10.74 | — | — | `fade` label "Bags" in #bags-label; `highlight` Bags block |

## s153
Continues: s152
Section label: PART 7 · WORK-PAPERS
Idea: Receipts and Dispatches are the two sides inside each part, not the parts; the wrong option is struck.
Transition in: cut.
Framing: wide; form shrinks left.
Layout: form stays (Mails/Bags labelled). Column heads appear: "Receipts" in each left head, "Dispatches" in each right head (Inter 40). At 7.40 sub-shot `#trap`: Component: myth-fact (myth half only, keep the fact for s154): white myth card (220–1700, 300–620) with slate pill "भ्रम", big line "Receipts और Dispatches = दो हिस्से" Inter/Hindi 60.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form with Mails, Bags labels |
| 0.00 | — | — | `fade` "Receipts" heads (both blocks) |
| 0.78 | — | — | `fade` "Dispatches" heads |
| 3.22 | — | — | `underline` the split rules (`#mails-split`, `#bags-split` highlighted soft) |
| 7.40 | — | — | shot `#trap`: myth card `pop` with pill |
| 8.88 | — | — | `words` "Receipts और Dispatches = दो हिस्से"; hold |

## s154
Continues: s153
Section label: PART 7 · WORK-PAPERS
Idea: the wrong option is struck; "Mails + Bags" is right; then the Mails part's rows go on screen.
Transition in: cut.
Framing: wide.
Sub-shots: `#trap` 0.00 (myth card from s153; below it a sand fact card 220–1700, 660–940 with `form-number-stamp` scale 0.9 "Mails + Bags" white 60 and a green round mark "सही"); `#mails` 3.40: Mails table card (140–1780, 200–1000), red head "Mails · receipt | dispatch", four rows 50 px: "due mails" · "असल receipts और dispatches" · "unusual mails" · "forward bags — total दोनों sides पर बराबर".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | myth card shown |
| 0.26 | — | — | `strike` the myth line (slate #4b4f58); `draw` slate cross |
| 0.90 | — | — | `pop` fact card; `stamp` "Mails + Bags" |
| 3.40 | — | — | shot `#mails`: card with head and rows 1–3 (`fade`, stagger 0.3) |
| 5.96 | — | — | `fade` row 4 |
| 7.20 | — | — | `highlight` "total दोनों sides पर बराबर"; hold |

## s155
Continues: s154
Section label: PART 7 · WORK-PAPERS
Idea: the Bags part's rows, then the "reason for any difference" rows and the Section rule.
Transition in: cut.
Framing: wide, still.
Layout: Mails card slides to a muted left column (140–900, 200–1000, rows in grey #6f6a63). Right card Bags (960–1780, 200–640): red head "Bags"; rows: "खाली थैले" · "खोलने और बंद करने में लगे थैले" · two coloured chips: "मिले खाली → receipt side" and "Record Office को लौटाए → dispatch side". Below (960–1780, 680–1000) sand card "फर्क का कारण": "कम या ज़्यादा receipts और dispatches" · "तय और असल थैलों के ब्योरे का फर्क" · grey line "Section: outward और inward trips अलग".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Mails card (from s154) `move` left, fades to grey; Bags card `slide` in with its two rows |
| 1.38 | — | — | `pop` chip "मिले खाली → receipt side" |
| 4.14 | — | — | `pop` chip "Record Office को लौटाए → dispatch side" |
| 7.94 | — | — | `fade` sand card with its two rows |
| 9.42 | — | — | `highlight` "कारण" ; `fade` Section line; hold |

## s156
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: before giving the abstract, the Record Officer fills in two facts.
Transition in: cut.
Framing: wide, still.
Layout: Component: step-list, two steps only, no chip: red title "Abstract देने से पहले — Record Officer भरता है" 54 at y 230. Card 1 (140–1780, 330–580): badge 1, "कौन से due bags आने या खुलने हैं" 52, `special-mail-bag` scale 0.4 at right. Card 2 (140–1780, 620–900): badge 2, "कितने खाली canvas या drill bags निकलने चाहिए" 52, `parcel-bag` scale 0.4 at right.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title already on screen |
| 2.84 | — | — | `fade` two empty card frames with badges 1, 2 |
| 4.82 | — | — | `words` card 1 text; 5.36 `pop` bag icon |
| 7.74 | — | — | `words` card 2 text |
| 9.68 | — | — | `pop` empty-bag icon; `highlight` "खाली"; hold |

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

## s160
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: the in-charge checks the set's papers in detail; staff exempt from Record Office attendance are a special case.
Transition in: cut.
Framing: wide.
Layout: left half: big ink magnifier icon over a small stack of papers (drawn, 200–860, 300–820), label "detail में जाँच" 52 at y 880 and grey "in-charge + दूसरों की मदद" 42 at y 940. Right half: white card (980–1780, 300–860), red band "Record Office attendance से छूट" white 44; inside "उनके papers…" 50 (completed in s161).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | paper stack on screen |
| 2.82 | — | — | `draw` magnifier (0.8) |
| 3.12 | — | — | `fade` "detail में जाँच" and the grey helper line |
| 5.02 | — | — | `pop` right card with band |
| 7.70 | — | — | `highlight` "छूट" |
| 8.62 | — | — | `fade` "उनके papers…"; hold |

## s161
Continues: s160
Section label: PART 7 · WORK-PAPERS
Idea: their papers are checked at duty's end and go to the Record Office in a closed bag entered in the mail list.
Transition in: cut.
Framing: wide, slight push to right card (zoom 1.05 on `#right-card`).
Layout: right card (from s160) gains: line 2 "duty के अंत में जाँच" 46; below in the card `special-mail-bag` scale 0.45 at (1120, 560–760), its tag lettered "R.O." ; `registered-list-sheet` scale 0.5 at (1500, 520–730) band "mail list"; a short ink arrow from list to bag.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push to right card | — | s160 frame |
| 0.46 | — | — | `fade` "duty के अंत में जाँच" |
| 2.78 | — | — | `fade` caption "→ Record Office" 46 under band |
| 4.46 | — | — | `pop` closed bag |
| 6.48 | — | — | `pop` mail list; 7.38 `draw` arrow list → bag; `underline` "mail list"; hold |

## s162
Continues: no
Section label: PART 7 · WORK-PAPERS
Idea: the daily report's route (Record Officer → Superintendent) and its source (rough notebooks); its entry rules come on screen.
Transition in: cut.
Framing: wide.
Layout: top row (y 260–560) a chain: `piece:register-book` scale 0.45 (spine label "MS-83") → arrow → pill "Record Officer" → arrow → pill "Superintendent / Superintendent (Sorting)". Left under it `piece:rough-notebook` scale 0.6 with arrow up into the register, label "rough notebooks" 44. From 9.98 a white rules card (900–1780, 620–1000), red band "Entry के नियम" with rows 1–2: "in-charge की देखी या set के सदस्यों की बताई गड़बड़ियाँ" · "हर entry: संबंधित office, section या official + छोटा ब्योरा" (40, wraps two lines each).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | register book "MS-83" with label "Daily report" |
| 1.02 | — | — | `draw` arrow; `pop` "Superintendent…" pill (right end) |
| 5.18 | — | — | `pop` "Record Officer" pill in the middle; `draw` arrows |
| 8.28 | — | — | `pop` rough notebook; `draw` arrow up |
| 9.98 | — | — | `reveal` rules card from up with band |
| 10.76 | — | — | `fade` rows 1–2, stagger 0.6 |

## s163
Continues: s162
Section label: PART 7 · WORK-PAPERS
Idea: entries run in serial numbers, the extract report carries the same number; then the eight occurrences go on screen.
Transition in: cut.
Framing: wide.
Sub-shots: `#rules` 0.00: rules card now full frame (140–1780, 200–1000), four rows: rows 1–2 (from s162) + "लगातार numbers" + "हर extract report पर वही number". `#occ` 8.38: white card (140–1780, 200–1000), red band "Report में आने वाली घटनाएँ · 8"; left column items 1–4 (numbered red badges, Hindi 48): "due bag गायब" · "खराब या असुरक्षित थैला" · "खराब seal" · "गलती से खुला थैला".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 shown |
| 0.46 | — | — | `fade` row 3; 1.36 `highlight` "लगातार numbers" |
| 2.91 | — | — | `fade` row 4; 4.62 `highlight` "वही number" |
| 8.38 | — | — | shot `#occ`: card with band |
| 9.47 | — | — | items 1–4 `fade`, stagger 0.3 |
| 10.81 | — | — | `highlight` "due bag गायब"; hold |

## s164
Continues: s163
Section label: PART 7 · WORK-PAPERS
Idea: the other four occurrences complete the list (all eight readable together).
Transition in: cut.
Framing: wide.
Layout: same card; right column (980–1760) items 5–8: "डाक खोना या गलत निपटान" · "staff का गलत आचरण" · "गंभीर बीमारी" · "डाक देर से आना या जाना". The list stays into s165 for reading time.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | items 1–4 shown; items 5–8 `fade`, stagger 0.25 |
| 0.48 | — | — | `highlight` "गलती से खुला थैला" |
| 2.62 | — | — | hold (all eight on screen) |

## s165
Continues: s164
Section label: PART 7 · WORK-PAPERS
Idea: how long records are kept: work-papers, attendance registers and daily reports, 18 months.
Transition in: cut.
Framing: wide.
Layout: occurrences card shrinks to the left (`move` + scale to 140–900, 200–1000; text fades to grey, still readable at ≥ 40). Right: key-fact stamp `form-number-stamp` scale 1.6 (1000–1770, 240–720) "18 महीने" white 96; under it three chips (1000–1770, 760–990): "work-papers" · "attendance registers" · "daily reports" Inter 40.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 8-item card `move` left, fades grey (0.6) |
| 1.18 | — | — | chip "work-papers" `pop` |
| 2.04 | — | — | chip "attendance registers" `pop` |
| 3.74 | — | — | chip "daily reports" `pop` |
| 4.84 | — | — | `stamp` "18 महीने" card |
| 6.80 | — | — | hold |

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

## s169
Continues: s168
Section label: PART 8 · MAIL POSTED IN VAN
Idea: one closed sorting mail bag per office; that's why "sorting" is in a TMO's duties.
Transition in: cut.
Framing: wide.
Layout: s168 layout; at each arrow tip a `special-mail-bag` scale 0.3 (x 1300) between arrow and office. Left bottom card (140–900, 820–1000): "sorting mail bag" Inter bold 52. At 3.01 a sand note (1000–1780, 820–1000): "TMO: मुख्य रूप से बंद थैले — फिर भी sorting कर्तव्य में" 42.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s168 frame |
| 0.44 | — | — | bags `pop`, stagger 0.15; `fade` "sorting mail bag" |
| 1.46 | — | — | `pulse` bags (amount 0.08) on "बंद" |
| 3.01 | — | — | `slide` sand note up |
| 9.19 | — | — | `highlight` "sorting"; hold |

## s170
Continues: no
Section label: PART 8 · MAIL POSTED IN VAN
Idea: this sorting is of posted articles; forward bags stay closed. Then four service rules; rule 1: certificate of posting withdrawn.
Transition in: cut.
Framing: wide.
Sub-shots: `#sort` 0.00: left envelopes icon "post हुए articles → sorting" (tick), right `special-mail-bag` scale 0.6 "forward bags → बंद ही आगे" (lock icon). `#rules` 6.94: Component: step-list, adapted as a 4-row list frame titled "चार service नियम" 60; row 1 "certificate of posting" Inter bold 56 + Hindi "डाक-प्रमाणपत्र" 40, status chip slate "वापस ली गई".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#sort` left half shown |
| 0.32 | — | — | `highlight` "sorting" |
| 3.12 | — | — | right half `pop` bag + caption |
| 6.94 | — | — | shot `#rules`: title + four numbered empty rows |
| 8.86 | — | — | row 1 badge `pulse` |
| 9.52 | — | — | `words` "certificate of posting"; 10.00 `fade` Hindi |
| 11.90 | — | — | `pop` slate chip "वापस ली गई"; hold |

## s171
Continues: s170
Section label: PART 8 · MAIL POSTED IN VAN
Idea: TMOs give no certificate of posting; rule 2: late fee.
Transition in: cut.
Framing: wide.
Layout: rules list from s170. Row 1 gets a second line "Transit mail offices: नहीं देते" 44 with a slate cross. Row 2 (y 520): "late fee" Inter bold 56 + Hindi "विलम्ब शुल्क" 40; under it "closing time के बाद लाया article…" 44.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rules list, row 1 filled |
| 1.46 | — | — | `fade` "Transit mail offices: नहीं देते" |
| 2.96 | — | — | `draw` slate cross |
| 4.50 | — | — | row 2 badge `pulse` |
| 5.58 | — | — | `words` "late fee"; 6.08 `fade` Hindi |
| 7.36 | — | — | `fade` "closing time के बाद लाया article…"; hold |

## s172
Continues: s171
Section label: PART 8 · MAIL POSTED IN VAN
Idea: not merely for that reason is a late fee demanded; acceptance depends on authorised hours and available dispatch.
Transition in: cut.
Framing: push-in to row 2 (`{on: '#row2', zoom: 1.12}`) over 1.5 s.
Layout: row 2 gains "सिर्फ इसलिए late fee नहीं" 48 (neutral ink, "नहीं" underlined) and a sand chip "अधिकृत घंटे + उपलब्ध dispatch पर निर्भर" 44. Source grey 34 under: "Postal Manual Vol. VII".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push-in | — | rules list |
| 1.34 | — | — | `fade` "सिर्फ इसलिए late fee नहीं" |
| 1.86 | — | — | `underline` "नहीं" |
| 5.20 | — | — | `pop` chip |
| 7.42 | — | — | `highlight` "dispatch"; hold (camera stays; s173 returns) |

## s173
Continues: s172
Section label: PART 8 · MAIL POSTED IN VAN
Idea: rule 3: registration and insurance are separate powers; a TMO may accept for registration.
Transition in: cut.
Framing: starts at s172's zoom on row 2, eases back to 1.0 over 0.8 s, then holds.
Layout: rows 3–4 now visible; row 3: two pills side by side "registration" (white, ink) and "insurance" (white, ink), each with Hindi under ("पंजीकरण", "बीमा") 40; right of row 3 "TMO:" then a green tick by registration (on 9.98).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | ease to 1.0 | — | row 3 badge `pulse` |
| 0.86 | — | — | `pop` "registration" pill; 1.30 `fade` Hindi |
| 2.14 | — | — | `pop` "insurance" pill; `fade` Hindi |
| 3.62 | — | — | `fade` "अलग-अलग अधिकार" between them |
| 6.84 | — | — | `fade` "TMO:"; 4.84 grey note "(कुछ अपवाद छोड़कर)" fades at 5.08 |
| 9.98 | — | — | `draw` green tick by registration; hold |

## s174
Continues: s173
Section label: PART 8 · MAIL POSTED IN VAN
Idea: not for insurance; key fact "Registration ≠ Insurance"; rule 4: registration service from 1 October 2025.
Transition in: cut.
Framing: wide.
Sub-shots: `#r3` 0.00 (s173 layout); `#r4` 7.36: Component: key-term — red stamp card "Registration" Inter bold 96 + "पंजीकरण" 52 (left 140–900, 280–700) with a `round-postmark` "1 OCT 2025" beside (980–1260); right side waits for s175's document card.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 shown |
| 0.32 | — | — | `draw` slate cross by "insurance" pill |
| 2.12 | — | — | `stamp` key-fact `form-number-stamp` scale 1.3 at (1100–1724, 560–950): "Registration ≠ Insurance" white 54 |
| 7.36 | — | — | shot `#r4`: stamp card "Registration" |
| 8.18 | — | — | `fade` "पंजीकरण"; `fade` caption "service" grey |
| 9.82 | — | — | `stamp` postmark "1 OCT 2025"; hold |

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

## s180
Continues: s179
Section label: PART 8 · MAIL POSTED IN VAN
Idea: so the locally authorised time is the one that counts.
Transition in: cut.
Framing: push-in 1.0→1.05.
Layout: s179 layout, the white card moves up 60 and a sand strip fills the bottom (140–1780, 880–1000): "local तौर पर अधिकृत समय ही माना जाता है" 50 with a green tick at the left.

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | push-in | — | s179 frame; card group `move` by [0, -60] |
| 1.08 | — | — | `slide` strip up |
| 2.18 | — | — | `highlight` "अधिकृत समय" |
| 3.62 | — | — | `draw` green tick; hold |

## s181
Continues: no
Section label: RECAP · PARTS 7–8
Idea: recap begins: M-42 is the section's abstract, M-43 the mail office's.
Transition in: fade, 0.5 s.
Framing: wide, still.
Layout: Component: recap-card, title "Part 7 और 8" on the flap, seal "8"; rows of 4 per screen across s181–s182, then fresh cards s183–s185. Envelope card (200–1720, 180–1000). Rows (English Inter bold 52 + Hindi 40 + yellow pill at right): "M-42" | "transit section" ; "M-43" | "mail office" ; "MS-83" ; "MS-28".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap title "RECAP · दोहराव" |
| 1.40 | — | — | four empty row lines `fade`, stagger 0.1 |
| 5.50 | — | — | `fade` row 1 "M-42" + pill "transit section का abstract"; `draw` green tick |
| 8.30 | — | — | `fade` row 2 "M-43" + pill "mail office का abstract"; `draw` tick |

## s182
Continues: s181
Section label: RECAP · PARTS 7–8
Idea: MS-83, MS-28, and the abstract's two parts Mails and Bags; due-bag info.
Transition in: cut.
Framing: wide.
Sub-shots: `#rc1` 0.00 (s181 card); `#rc2` 5.34: second envelope with rows "Abstract: Mails + Bags" and "due bags की जानकारी".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked |
| 0.00 | — | — | `fade` row 3 "MS-83" + pill "daily report"; 0.96 `draw` tick |
| 2.36 | — | — | `fade` row 4 "MS-28" + pill "Mail Peon's Book"; 4.24 `draw` tick |
| 5.34 | — | — | shot `#rc2`: new envelope, empty rows |
| 7.42 | — | — | `fade` row "Mails + Bags"; 8.24 `draw` tick |
| 9.26 | — | — | `fade` row "due bags की जानकारी" (tick in s183) |

## s183
Continues: s182
Section label: RECAP · PARTS 7–8
Idea: Record Officer fills due-bag info before giving the abstract; section abstract complete before terminal station; exempt staff's checked papers in a closed bag on the mail list.
Transition in: cut.
Framing: wide.
Layout: second envelope continues; rows 3–4: "Section abstract" + pill "terminal station से पहले"; "छूट वाले papers" + pill "बंद थैला, mail list में".

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 shown |
| 0.00 | — | — | `fade` pill "Record Officer, देने से पहले" on row 2 |
| 2.44 | — | — | `draw` tick row 2 |
| 3.36 | — | — | `fade` row 3; 6.96 `draw` tick |
| 7.32 | — | — | `fade` row 4 |
| 11.84 | — | — | `draw` tick row 4; hold |

## s184
Continues: no
Section label: RECAP · PARTS 7–8
Idea: posted unregistered articles as the Divisional Head directs; certificate of posting withdrawn; no late fee merely for coming after closing; registration powers…
Transition in: cut.
Framing: wide.
Layout: third envelope (Component: recap-card), rows: "unregistered articles" + pill "Divisional Head का तरीका"; "certificate of posting" + slate pill "वापस"; "late fee" + pill "सिर्फ देर से लाने पर नहीं"; "Registration" + pill (s185).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with four empty rows |
| 0.80 | — | — | `fade` row 1; 4.48 `draw` tick |
| 4.78 | — | — | `fade` row 2; 7.88 `draw` tick |
| 8.08 | — | — | `fade` row 3; 11.08 `draw` tick |
| 12.00 | — | — | `fade` row 4 term "Registration" |

## s185
Continues: s184
Section label: RECAP · PARTS 7–8
Idea: registration powers don't include insurance (last keyword ticks, 1 s hold).
Transition in: cut.
Framing: wide.
Layout: row 4 gets pill "≠ Insurance" (yellow).

| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked, row 4 term |
| 0.22 | — | — | `pop` pill "≠ Insurance" |
| 1.34 | — | — | `draw` green tick; hold to cut (≈1 s) |
## s186
Continues: no
Section label: PART 9 · COMPUTERISED TMO
Idea: Part 9 opens: Computerised TMO (CTMO), Rule 115-A.
Transition: wipe from right. Framing: wide, still.
Component: chapter-title — kicker "PART 9 · भाग 9", English title "Computerised TMO" (ink, 2 lines), Hindi "कंप्यूटरीकृत पारवहन डाक कार्यालय" in red with yellow underline, progress dots "9 / 10"; the stamp window holds `system-screen-icon`, value "09". Title block x 140–1060, y 260–760; stamp x 1220–1720, y 220–860.
Source line (grey, y 900): Postal Manual Vol. VII · Rule 115-A.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, stamp and English title already on |
| 0.22 | — | — | `type` Hindi title; `underline` it 1.34 |
| 3.78 | — | — | `pop` pill "CTMO" under the title (Inter bold 64) |
| 6.84 | — | — | `stamp` `round-postmark` x 1500 y 820 "Rule 115-A" |
| 7.50 | push to 1.04 by 8.64 | — | hold |

## s187
Continues: no
Section label: PART 9 · COMPUTERISED TMO
Idea: three benefits of the computer.
Transition: cut. Framing: wide.
Layout: heading "Computer से तीन फायदे" (Hindi, red 64) at y 220; three white cards 500×560 at x 140, 710, 1280, y 300–860, each with an ink icon on top (magnifier over `special-mail-bag`; `clock-icon` beside a list; a bag with a "+" mark) and a Hindi line (44 px) beneath.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on; three empty cards on |
| 1.86 | — | — | card 1 icon `draw`; text "TMO से गुज़रा थैला ढूँढना" `fade` 2.40 |
| 4.38 | — | — | card 2 icon `draw`; "due mails के आने पर नज़र" `fade` 4.80 |
| 7.06 | — | — | card 3 icon `draw`; "extra आई डाक का अंदाज़ा" `fade` 8.18 |
| 8.90 | — | — | hold |

## s188
Continues: no
Section label: PART 9 · COMPUTERISED TMO
Idea: the entry supports responsibility, it doesn't replace checking the real bag; then three people share it.
Transition: cut. Framing: wide.
Sub-shots: `#support` 0, `#roles` 8.44.
#support: `system-screen-icon` (scale 1.4) at x 520 y 560 with "entry" on its screen; `special-mail-bag` (scale 1.1) at x 1360 y 600; label under screen "सहारा" (yellow band), under bag "जाँच और सँभाल — आपकी".
#roles: big `system-screen-icon` (scale 3.2) centred x 960 y 600 (the CTMO screen); three `role-badge` stacked in the screen at y 440, 590, 740.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen with "entry" on |
| 2.80 | — | — | "सहारा" `fade`, `highlight` 3.00 |
| 4.16 | — | — | bag `pop`; its line `fade` 4.70 |
| 7.40 | — | — | `underline` "आपकी" |
| 8.44 | wide | — | cut to #roles; empty screen on; heading "ज़िम्मेदारी तीन लोगों में" `fade` 9.71 |
| 11.42 | — | — | badge 1 `slide` from left: "System Administrator" |

## s189
Continues: s188
Section label: PART 9 · COMPUTERISED TMO
Idea: three roles, then System Administrator = overall in-charge; his duties list arrives.
Transition: cut. Framing: wide.
Sub-shots: `#roles` 0 (as s188), `#sa-term` 2.84, `#sa-list` 9.96.
#sa-term: term card (stamp edge) x 360–1560, y 300–620: "System Administrator" / "प्रणाली प्रशासक"; pill "overall in-charge · CTMO" y 720.
#sa-list: white card x 120–1800, y 170–990, red header "System Administrator · 5 ज़िम्मेदारियाँ"; five rows 140 tall (Hindi 44, English terms inline): 1 system और security, passwords · 2 master data: set, staff, transport sectors, route schedules, / mail-agency profiles, due bags, due transfer bags (MDW के हिसाब से) · 3 MIS reports · 4 transmission settings, backup, restore, cleanup · 5 बाकी ज़रूरी reports.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen + badge 1 on; badge 2 "Head Mail Agent" `slide` |
| 1.52 | — | — | badge 3 "Mail Agent" `slide` |
| 2.84 | — | — | cut #sa-term: English on; Hindi `fade` 3.30 |
| 7.62 | — | — | pill `pop` |
| 9.96 | — | — | cut #sa-list: card + 5 rows `fade` stagger 0.12 |
| 12.04 | — | — | row 1 `highlight` |

## s190
Continues: s189
Section label: PART 9 · COMPUTERISED TMO
Idea: SA duties 1–2: passwords; master data and its details.
Transition: cut. Framing: wide, then push toward row 2.
Layout: as s189 #sa-list.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list on, row 1 highlighted |
| 0.50 | — | — | `underline` "passwords" (row 1) |
| 5.54 | {on: '#row-2', zoom: 1.12} by 6.3 | — | row 2 `highlight` words "master data" |
| 7.54 | — | — | `underline` "set" |
| 8.22 | — | — | `underline` "staff" |
| 9.08 | — | — | `underline` "route schedules" |
| 10.06 | — | — | `underline` "due bags"; hold (camera stays) |

## s191
Continues: s190
Section label: PART 9 · COMPUTERISED TMO
Idea: entries follow the MDW; MIS report types (7); backup, restore, cleanup.
Transition: cut. Framing: starts at s190's zoom, returns to wide at 4.0.
Sub-shots: `#sa-list` 0, `#mis` 5.16, `#sa-list` 8.38.
#mis: red title "MIS reports" (Inter 72) with "कई तरह की" (Hindi, grey) beneath, y 230–330; seven white chips (Inter 48) in a 4+3 grid, x 160–1760, y 420–860: sorting-wise · set-wise · post-office-wise · class-wise · sector-wise · mail-wise · total-weight-wise.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.12 on row 2 | — | list on |
| 1.28 | — | — | `highlight` "(MDW के हिसाब से)" |
| 4.00 | wide, ease inOut | — | — |
| 5.16 | wide | — | cut #mis: title on |
| 7.36 | — | — | 7 chips `pop` stagger 0.12 |
| 8.38 | — | — | cut back to #sa-list; row 3 shows a green tick |
| 8.80 | — | — | row 4 `highlight` words "backup" → 9.46 "restore" → 11.70 "cleanup" |

## s192
Continues: no
Section label: PART 9 · COMPUTERISED TMO
Idea: Head Mail Agent: opens the set, divides branches, watches bag distribution.
Transition: cut. Framing: wide.
Layout: term card left x 120–860, y 260–600: "Head Mail Agent" / "प्रधान डाक अभिकर्ता"; right white card x 940–1800, y 220–960 with four point rows (Hindi 46, ink dot).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term English on; Hindi `fade` 0.50; empty right card on |
| 2.72 | — | — | row 1 `fade`: "set समय पर खोलना, मौजूद Mail Agents के साथ" |
| 6.46 | — | — | row 2: "mail-agency branches बाँटना" |
| 9.14 | — | — | row 3: "थैलों के बँटवारे पर नज़र" |
| 10.30 | — | — | hold |

## s193
Continues: s192
Section label: PART 9 · COMPUTERISED TMO
Idea: he rebalances work; his other duties (screen 1 of 2: items 1–3).
Transition: cut. Framing: wide.
Sub-shots: `#hma` 0 (s192 layout), `#hma-other` 5.26.
#hma-other: white card x 120–1800, y 180–960, red header "Head Mail Agent के बाकी काम (1/2)"; rows (Hindi 44, two lines each): 1 transport बदले तो dispatch exchanges बदलना; transport न आए-जाए तो receipts या dispatches दोबारा बाँटना · 2 ज़रूरत पर dispatch हटाना; बंद transit bag दोबारा खोलकर थैले जोड़ना या हटाना · 3 बंद करने से पहले ज़रूरी reports.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s192 layout on |
| 3.50 | — | — | row 4 `fade`: "काम बराबर बँटे: बँटवारा बदलना" |
| 5.26 | — | — | cut #hma-other: header on |
| 6.76 | — | — | rows 1–3 `fade` stagger 0.15 |
| 7.88 | — | — | row 3 `highlight` (leads to the exam point) |
| 8.84 | — | — | hold |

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

## s197
Continues: s196
Section label: PART 9 · COMPUTERISED TMO
Idea: Mail Agent rows 2 and 4; then screen B (5–8).
Transition: cut. Framing: wide.
Sub-shots: `#ma` 0, `#ma-b` 5.28.
#ma-b: same term strip ("11 काम · 2/3"); list rows: 5 अंदर के थैले तुरंत संबंधित Mail Agents को · 6 दूसरे Mail Agents से मिले थैलों की acknowledgement · 7 अपने transit bags बनाना · 8 तय समय पर dispatch.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen A, row 1 highlighted |
| 0.62 | — | — | row 2 `highlight` |
| 3.40 | — | — | row 4 `highlight` |
| 5.28 | — | — | cut #ma-b, all four rows on |
| 6.42 | — | — | row 5 `highlight`; `underline` "तुरंत" 6.50 |
| 8.80 | — | — | hold |

## s198
Continues: s197
Section label: PART 9 · COMPUTERISED TMO
Idea: acknowledgement: hand to hand means a receipt in the computer too.
Transition: cut. Framing: wide, then push to row 6.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen B on, row 5 highlighted |
| 2.54 | {on: '#row-6', zoom: 1.1} by 3.4 | — | row 6 `highlight` words "acknowledgement" |
| 4.28 | — | — | key-fact stamp (`form-number-stamp` scale 1.0) `stamp` at right end of row 6: "हाथ से हाथ = पावती" |
| 6.58 | — | — | small `system-screen-icon` (scale 0.5) beside stamp `pop` |
| 8.01 | — | — | `underline` "पावती"; camera holds (s199 cuts to a new screen) |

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

## s202
Continues: no
Section label: PART 10 · BEFORE LEAVING
Idea: dispatch done ≠ duty done; what still remains.
Transition: cut. Framing: wide.
Layout: line 1 (Hindi 64) y 300: "Dispatch पूरा" with green tick; line 2 y 440: "duty पूरी?" with a slate cross; three envelope-colour chips in a row y 640–840 (x 140, 700, 1260; 520 wide): "सामान जाँचना" · "चीज़ें सुरक्षित करना" · "charge सौंपना".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 on |
| 2.72 | — | — | green tick `draw` |
| 3.70 | — | — | line 2 `fade`; slate cross `draw` 4.50 |
| 5.48 | — | — | chip 1 `pop` |
| 6.98 | — | — | chip 2 `pop`; hold |

## s203
Continues: s202
Section label: PART 10 · BEFORE LEAVING
Idea: chip 3; then the van's five end-of-duty tasks.
Transition: cut. Framing: wide.
Sub-shots: `#remain` 0, `#van5` 3.48.
#van5: left `rms-mail-van` (scale 0.5) x 140–740 y 420; white card x 820–1800, y 170–990, red header "Van छोड़ने से पहले · 5 काम", rows: 1 van की जाँच: fittings, lamps, सामान · 2 portfolio दोबारा भरना · 3 खाली थैले: label और seal · 4 deliver होने वाली डाक देना · 5 changing station: बची डाक + sectional mail list.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two chips on |
| 0.51 | — | — | chip 3 `pop` |
| 3.48 | — | — | cut #van5: van + card header on |
| 5.80 | — | — | 5 rows `fade` stagger 0.15 |
| 6.64 | — | — | row 1 `highlight`; `underline` "fittings" 7.36, "lamps" 8.34 |

## s204
Continues: s203
Section label: PART 10 · BEFORE LEAVING
Idea: rows 2 and 3.
Transition: cut. Framing: wide.
Layout: as s203 #van5; small `portfolio-case` (scale 0.35) beside row 2.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list on, row 1 highlighted |
| 0.00 | — | — | row 2 `highlight` |
| 3.58 | — | — | portfolio icon `pop` |
| 4.80 | — | — | row 3 `highlight`; small `parcel-bag` (scale 0.3) beside it `pop` 6.50 |

## s205
Continues: s204
Section label: PART 10 · BEFORE LEAVING
Idea: rows 3 (label and seal), 4, 5.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list on; `underline` "label" |
| 0.84 | — | — | `underline` "seal" |
| 2.06 | — | — | row 4 `highlight` |
| 4.46 | — | — | row 5 `highlight` words "changing station" |
| 7.24 | — | — | hold |

## s206
Continues: s205
Section label: PART 10 · BEFORE LEAVING
Idea: row 5 finished (sectional mail list); van is checked twice, on two occasions.
Transition: cut. Framing: wide.
Sub-shots: `#van5` 0, `#two-checks` 4.16.
#two-checks: heading "Van की दो जाँचें" y 230; two white cards x 140–920 and 1000–1780, y 330–900, each with `rms-mail-van` (scale 0.55) and a label below (Hindi 52): "1 · charge लेते समय" | "2 · छोड़ने से पहले".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list on |
| 1.48 | — | — | `registered-list-sheet` (scale 0.4) `pop` beside row 5; `underline` "sectional mail list" |
| 4.16 | — | — | cut #two-checks; heading on |
| 4.94 | — | — | card 1 + card 2 frames and vans `fade` |
| 7.90 | — | — | label 1 `fade`; `highlight` "charge लेते समय" 8.54 |

## s207
Continues: s206
Section label: PART 10 · BEFORE LEAVING
Idea: second check; then TMO's six tasks in three groups.
Transition: cut. Framing: wide.
Sub-shots: `#two-checks` 0, `#tmo6` 3.24.
#tmo6: header "TMO छोड़ने से पहले · 6 काम" y 220; three white columns x 120–660, 690–1230, 1260–1800, y 300–990, each a red header pill + two items (Hindi 42): सामान: List of Articles की जाँच · stationery, stamps, seals, books सँभालना | सुरक्षा: खाली थैलों का थैला: label और seal · mail box बंद | Office: झाड़ू, सब व्यवस्थित · ताला या अगले set को सौंपना.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | label 2 `fade`; `highlight` "छोड़ने से पहले" 0.94 |
| 3.24 | — | — | cut #tmo6: header on |
| 6.90 | — | — | three columns with items `fade` stagger 0.15 |
| 8.90 | — | — | "सामान" pill `pulse` |
| 10.42 | — | — | "सुरक्षा" pill `pulse` |

## s208
Continues: s207
Section label: PART 10 · BEFORE LEAVING
Idea: Office group; List of Articles (key term) most important; leave office clean.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #tmo6 on |
| 0.36 | — | — | "Office" pill `pulse` |
| 4.72 | — | — | item "List of Articles की जाँच" `highlight`; term card `slide` from down into column 1's foot, y 840–980: "List of Articles" / "वस्तुओं की सूची" (Hindi `fade` 5.20) |
| 8.40 | — | — | item "झाड़ू, सब व्यवस्थित" `highlight` |
| 10.44 | — | — | hold |

(Column 1 items sit y 360–780 so the term card at y 840–980 never overlaps them.)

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

## s212
Continues: s211
Section label: PART 10 · BEFORE LEAVING
Idea: name plate: section designation and set number; kept in HSA's or Mail Guard's personal custody.
Transition: cut. Framing: wide, push to plate.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | portfolio + key on |
| 1.18 | {on: '#plate', zoom: 1.25} by 2.2 | — | plate text "designation" `type` (Inter 30 at case scale → 48 on screen) |
| 2.44 | — | — | second line "set no." `type` |
| 3.06 | wide by 3.9 | — | — |
| 3.64 | — | — | pill under the case `fade`: "Head Sorting Assistant / Mail Guard" |
| 6.56 | — | — | line "personal custody में" `fade`; `underline` 7.00 |

## s213
Continues: s212
Section label: PART 10 · BEFORE LEAVING
Idea: kept safe at headquarters and outstations; what it holds (contents 1/2).
Transition: cut. Framing: wide.
Sub-shots: `#portfolio` 0, `#contents-a` 5.86.
#contents-a: `portfolio-case` (scale 0.8) left x 140–560 y 560; white card x 640–1800, y 180–990, header "Portfolio में (1/2)", rows: work-papers · stamps और seals · due mail list · memorandum of distribution of work · order book.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | portfolio + pills on |
| 2.40 | — | — | chip "headquarters" `pop` left of case |
| 4.26 | — | — | chip "outstations" `pop` right of case; heading "सुरक्षित इंतज़ाम" `fade` 4.40 |
| 5.86 | — | — | cut #contents-a: case + header on |
| 6.36 | — | — | five rows `fade` stagger 0.12 |
| 7.50 | — | — | hold |

## s214
Continues: s213
Section label: PART 10 · BEFORE LEAVING
Idea: contents 2/2 with Acme covers and first-aid highlighted; portfolio belongs to the set, handbag is separate.
Transition: cut. Framing: wide.
Sub-shots: `#contents-b` 0.32, `#apart` 6.04 (`#contents-a` 0).
#contents-b: same layout, header "Portfolio में (2/2)", rows: forms · लिखने का सामान · Acme covers · penknife · first-aid का सामान.
#apart: `portfolio-case` (scale 1.0) x 500 y 640, label "set का" ; ink divider x 960; `handbag-bedding-roll` (scale 1.0) x 1420 y 640, label "निजी · अलग".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | contents A on |
| 0.32 | — | — | cut #contents-b, rows on |
| 3.24 | — | — | `highlight` "Acme covers" |
| 4.72 | — | — | `highlight` "first-aid का सामान" |
| 6.04 | — | — | cut #apart: case + label on |
| 7.96 | — | — | divider `draw`; handbag `pop` 9.44; label `fade` 10.00 |

## s215
Continues: no
Section label: PART 10 · BEFORE LEAVING
Idea: exam trap: whose closing duties? Sorting office (HSA, Rule 66) vs transit.
Transition: cut. Framing: wide.
Component: exam-trap — banner "EXAM TRAP · परीक्षा का जाल" with line "आख़िरी काम: किसके?" (no English trap line); two cards: left (yellow border, the trap) "SORTING OFFICE" / Head Sorting Assistant, stamp "66", lines filled later; right "TRANSIT" / Mail Guard · Mail Agent, stamp "115"; remember bar comes in s216–s217. Banner y 170–330; cards y 370–800; bar y 830–990.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner on |
| 1.30 | — | — | `underline` "किसके?" |
| 3.76 | — | — | left card `fade` |
| 7.44 | — | — | stamp "66" `stamp` |
| 10.18 | — | — | left line 1 `fade`: "हर sorting compartment देखना" |

## s216
Continues: s215
Section label: PART 10 · BEFORE LEAVING
Idea: HSA personally checks dusters, used labels, broken seals; rule to remember begins.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner + left card on |
| 0.56 | — | — | `underline` "sorting compartment" |
| 3.04 | — | — | left line 2 `fade`: "झाड़न, labels, टूटी seals: खुद जाँच" |
| 6.80 | — | — | `underline` "खुद जाँच" |
| 8.24 | — | — | remember bar `slide` from down: "sorting compartments / झाड़न →" (Hindi 44, amber) |

## s217
Continues: s216
Section label: PART 10 · BEFORE LEAVING
Idea: those are sorting office duties; Mail Guard / Mail Agent's last tasks are transit ones.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner, left card, bar on |
| 2.63 | — | — | bar end words `fade`: "sorting office के closing duties" |
| 5.22 | — | — | right card `fade` (stamp 115 on it) |
| 8.42 | — | — | right line `fade`: "transit के काम"; `highlight` 8.60 |
| 9.84 | — | — | hold |

## s218
Continues: no
Section label: RECAP · PARTS 9–10
Idea: recap of Part 9: CTMO.
Transition: fade. Framing: wide.
Component: recap-card — envelope x 160–1760, y 170–990, flap "RECAP · दोहराव" and title "Part 9 · CTMO", seal "4"; four rows (term English bold 52 + Hindi 40, yellow fact pill right), each ticking green as said.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope, flap, title on |
| 5.76 | — | — | row 1 `fade`: "CTMO" / "कंप्यूटरीकृत TMO" |
| 7.86 | — | — | pill `pop`: "थैले ढूँढना · due mails पर नज़र" |
| 10.48 | — | — | tick `draw` row 1 |

## s219
Continues: s218
Section label: RECAP · PARTS 9–10
Idea: rows 2–3.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 `fade`: "System Administrator" / "प्रणाली प्रशासक" |
| 1.92 | — | — | pill `pop`: "system · passwords · master data" |
| 5.26 | — | — | tick `draw` row 2 |
| 6.06 | — | — | row 3 `fade`: "Head Mail Agent" / "प्रधान डाक अभिकर्ता" |
| 7.62 | — | — | pill `pop`: "काम बाँटना · set खोलना और बंद" |
| 10.90 | — | — | tick `draw` row 3 |

## s220
Continues: s219
Section label: RECAP · PARTS 9–10
Idea: row 4, then a 1 s hold.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 `fade`: "Mail Agent" / "डाक अभिकर्ता" |
| 3.80 | — | — | pill `pop`: "acknowledgement · न भेजे थैलों की lists" |
| 8.30 | — | — | tick `draw` row 4; hold to the cut |

## s221
Continues: no
Section label: RECAP · PARTS 9–10
Idea: recap of Part 10 (envelope 2).
Transition: cut. Framing: wide.
Component: recap-card — same envelope and position as s218, title "Part 10 · छोड़ने से पहले", seal "4"; rows: Van छोड़ने से पहले · TMO छोड़ने से पहले · Reliever नहीं · अगला set.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + title on; row 1 `fade`: "Van छोड़ने से पहले" |
| 1.46 | — | — | pill `pop`: "जाँच · portfolio · खाली थैले" |
| 4.08 | — | — | tick row 1 |
| 4.90 | — | — | row 2 `fade`: "TMO छोड़ने से पहले" |
| 7.14 | — | — | pill `pop`: "List of Articles · mail box · सफाई" |

## s222
Continues: s221
Section label: RECAP · PARTS 9–10
Idea: rows 2 (tick), 3, 4; 1 s hold.
Transition: cut. Framing: wide.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tick row 2 |
| 0.64 | — | — | row 3 `fade`: "Reliever नहीं" |
| 2.44 | — | — | pill `pop`: "ताला + चाबी अपने पास" |
| 4.32 | — | — | tick row 3 |
| 4.90 | — | — | row 4 `fade`: "अगला set" |
| 6.42 | — | — | pill `pop`: "deposit mails → mail list" |
| 8.88 | — | — | tick row 4; hold |

## s223
Continues: no
Section label: KEY POINTS
Idea: whole topic in brief; point 1: transit section is a moving office, in charge Mail Guard or Mail Agent.
Transition: fade. Framing: wide.
Layout: heading "पूरा topic, छोटे में" (red Hindi 64) y 230; `rms-mail-van` (scale 1.0) x 360–1560, base on rail line y 760; term "Transit section" (Inter bold 72) y 860 left, pill "in-charge: Mail Guard / Mail Agent" y 860 right.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 3.40 | — | — | rail line `draw`; van `slide` from left (dist 300, soft) |
| 4.38 | — | — | term `fade`; "चलता office" `fade` under it 4.92 |
| 6.60 | — | — | pill `pop` |
| 7.60 | — | — | hold |

## s224
Continues: no
Section label: KEY POINTS
Idea: TMO handles closed bags; HSA in charge of sorting mail office; responsibility runs from clearance / receipt…
Transition: cut. Framing: wide.
Sub-shots: `#units` 0, `#span` 8.10.
#units: two cards x 140–920 and 1000–1780, y 260–860: "TMO" with `special-mail-bag` ×3 (scale 0.45) "बंद थैले"; "Sorting mail office" with `post-office-front` (scale 0.8) and pill "Head Sorting Assistant".
#span: heading "ज़िम्मेदारी कब से कब तक" y 240; ink arrow bar x 160–1760 y 560; left end card "letter-box clearance / बंद डाक मिलना"; right end card (s225) "delivery / dispatch".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | TMO card on |
| 1.96 | — | — | bags `pop` stagger 0.12; "बंद थैले" `fade` |
| 3.88 | — | — | card 2 `fade` |
| 6.38 | — | — | pill `pop` |
| 8.10 | — | — | cut #span: heading on |
| 9.20 | — | — | left card `fade`; arrow `draw` 11.28 |

## s225
Continues: s224
Section label: KEY POINTS
Idea: …to delivery or dispatch; own transit bag opens, forward bags inside stay closed; Mail Attendant on the platform with the mail…
Transition: cut. Framing: wide.
Sub-shots: `#span` 0, `#bags` 1.46, `#attendant` 8.32.
#bags: open `parcel-bag` (scale 1.2) x 600 y 760 labelled "transit bag · खुलता है"; two `special-mail-bag` (scale 0.55) beside it, arrow → right, label "forward bags · बंद ही आगे".
#attendant: `clock-icon` x 360 y 560; key-fact stamp (`form-number-stamp` scale 1.6) x 760–1528, y 300–780: "10 मिनट" / "arrival से पहले".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card `fade`: "delivery / dispatch" |
| 1.46 | — | — | cut #bags: open bag + label |
| 4.50 | — | — | forward bags `pop`; they `move` by [380, 0] 6.80 |
| 7.00 | — | — | label 2 `fade` |
| 8.32 | — | — | cut #attendant: clock on; "Mail Attendant · platform पर" `fade` 10.52 |
| 12.10 | — | — | stamp `stamp` with "arrival से पहले" (number waits) |

## s226
Continues: s225
Section label: KEY POINTS
Idea: 10 min before arrival; 30 min before departure; at a changing station, sign only after checking the bags.
Transition: cut. Framing: wide.
Layout: the stamp from s225 moves left (x 120–888, y 260–700); second stamp right x 1032–1800 same row; sand strip y 780–960: "Changing station: जाँच पहले, sign बाद में".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp 1 on; "10 मिनट" `pop` |
| 1.34 | — | — | clock `out`; stamp 1 `move` by [-640, -40] |
| 4.42 | — | — | stamp 2 `stamp`: "departure से पहले" |
| 6.36 | — | — | "30 मिनट" `pop` |
| 7.80 | — | — | strip `slide` from down |
| 9.98 | — | — | `highlight` "जाँच पहले" |

## s227
Continues: no
Section label: KEY POINTS
Idea: van checked at charge and before leaving; stove or lamp only with the Divisional Superintendent's written permission…
Transition: cut. Framing: wide.
Sub-shots: `#vanchecks` 0, `#stove` 5.44.
#vanchecks: two `rms-mail-van` (scale 0.6) x 140–860 and 1060–1780 y 600; labels "charge लेते समय" | "छोड़ने से पहले".
#stove: `stove-icon` (scale 1.4) x 520 y 620 with small flame; document card x 920–1800, y 260–780 (Georgia 48): "specific written authority of the Divisional Superintendent"; grey source Postal Manual Vol. VII.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both vans on |
| 1.22 | — | — | label 1 `fade` |
| 4.18 | — | — | label 2 `fade` |
| 5.44 | — | — | cut #stove: stove on |
| 6.44 | — | — | small "lamp" word `fade` beside it |
| 7.28 | — | — | document card `fade`; `highlight` "written authority" 8.90 |

## s228
Continues: s227
Section label: KEY POINTS
Idea: carried only, never lit; section takes first, mail office gives first; transit bag closed and sealed under direct watch.
Transition: cut. Framing: wide.
Sub-shots: `#stove` 0, `#order` 2.36, `#seal` 6.28.
#stove adds stamp strip under the card: "Stove: ले जाना, जलाना नहीं".
#order: two rows with arrows (Hindi 60): "Section → पहले लेता है" · "Mail office → पहले देता है".
#seal: `special-mail-bag` (scale 1.4) centre; caption "सीधी निगरानी में बंद + seal".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stove + card on |
| 0.48 | — | — | slate cross `draw` over the flame; strip `fade` 0.98 |
| 2.36 | — | — | cut #order: row 1 on |
| 4.40 | — | — | row 2 `fade` |
| 6.28 | — | — | cut #seal: bag on |
| 7.20 | — | — | caption `fade`; `pulse` #seal 9.56 |

## s229
Continues: no
Section label: KEY POINTS
Idea: mail abstract has two parts, Mails and Bags; section's abstract complete before the terminal station.
Transition: cut. Framing: wide.
Layout: `mail-abstract-form` (scale 0.95) x 295–1625, y 180–902; block labels written "Mails" and "Bags" (Inter 48) in the label strips; key-fact stamp (`form-number-stamp` scale 0.8) at right top overlapping no text: "Mails + Bags"; pill below y 940: "section: terminal station से पहले पूरा".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form on; title "Mail abstract" in its band |
| 2.82 | — | — | "Mails" `fade`; `pulse` #mails |
| 4.10 | — | — | "Bags" `fade`; `pulse` #bags |
| 4.40 | — | — | stamp `stamp` |
| 6.26 | — | — | pill `fade`; `highlight` "terminal station से पहले" 7.80 |

## s230
Continues: no
Section label: KEY POINTS
Idea: three exam facts: Registration ≠ Insurance; late fee not just for bringing after closing; CTMO acknowledgement compulsory.
Transition: cut. Framing: wide.
Layout: three white rows x 140–1780, each 230 tall, y 200, 450, 700. Row 1: key-fact stamp text "Registration ≠ Insurance" (Inter 60). Row 2: "Closing time के बाद लाना" → "late fee" (slate strike). Row 3: "CTMO: acknowledgement ज़रूरी" with green tick.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 card on; "Registration" on |
| 1.98 | — | — | "≠ Insurance" `fade`; `underline` "≠" 3.38 |
| 4.06 | — | — | row 2 `fade` |
| 7.34 | — | — | `strike` words "late fee" (slate) |
| 7.96 | — | — | row 3 `fade` |
| 12.94 | — | — | green tick `draw` |

## s231
Continues: s230
Section label: KEY POINTS
Idea: duty ends with check, lock, and handing over charge through the mail list.
Transition: cut. Framing: wide.
Sub-shots: `#facts` 0 (s230 layout), `#end` 1.28. #end: heading "duty का अंत" y 240; three chips in a row y 420–760 (x 140, 700, 1260; 520 wide): "जाँच" (magnifier) · "ताला" (`key-icon`) · "mail list से charge सौंपना" (`registered-list-sheet` scale 0.35), each with a green tick as said.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s230 rows on |
| 1.28 | — | — | cut #end: heading on |
| 1.54 | — | — | chip 1 `pop`; tick 2.20 |
| 2.68 | — | — | chip 2 `pop`; tick 3.20 |
| 3.76 | — | — | chip 3 `pop`; tick 5.92; hold |

## s232
Continues: no
Section label: CLOSE
Idea: closing line: while mail is in your hands it is wholly your responsibility; count every bag in, hand over with a clean record.
Transition: fade. Framing: wide, slow push.
Photo: rms-mail-van-railway — paper cut-out with white border, tilted -1.5°, x 120–860, y 260–816 (4:3), small grey caption "RMS mail van" and credit under it. If missing, `rms-mail-van` (scale 0.6) on a rail line in the same box.
Layout: right x 960–1800: line 1 (Hindi 60) y 360 "डाक आपके हाथ में जितनी देर रहे —"; line 2 y 480 "पूरी आपकी ज़िम्मेदारी"; two green-tick rows y 640, 780: "हर थैला गिनकर लीजिए" · "साफ़ record के साथ सौंपिए".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | zoom 1.0 → 1.04 by 9.7 | — | photo and line 1 on |
| 3.10 | — | — | line 2 `fade`; `highlight` "पूरी आपकी" 3.58 |
| 5.26 | — | — | row 1 `fade`; tick 6.60 |
| 7.20 | — | — | row 2 `fade`; tick 8.94; hold to the end |
