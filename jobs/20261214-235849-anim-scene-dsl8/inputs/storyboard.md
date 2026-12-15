# Storyboard · Data Centre, Disaster Recovery Centre and network (Postal Exams, Hindi)

## Shared

**Series tag:** POSTAL IT (every scene, top right, set by the frame).

**Section labels** (English, uppercase, set on the frame; they change only with the part):
- s001–s007 `IT MODERNISATION PROJECT`
- s008–s010 `LECTURE MAP`
- s011–s025 `PART 1 · THREE NEEDS AND 8 SEGMENTS`
- s026–s052 `PART 2 · DATA CENTRE AND DRC`
- s053–s056 `RECAP · PARTS 1 AND 2`
- s057–s079 `PART 3 · NETWORK INTEGRATOR AND WAN`
- s080–s083 `RECAP · PART 3`
- s084–s124 `PART 4 · LINKS, EQUIPMENT, BANDWIDTH`
- s125–s129 `RECAP · PART 4`
- s130–s150 `PART 5 · CHANGE MANAGEMENT`
- s151–s171 `PART 6 · RIGHT ROLE, RIGHT DATE`
- s172–s185 `SUMMARY`
- s186–s187 `CLOSE`

**Canvas and conventions (every scene):** cream canvas #fbf7ee; the frame draws the header (label + pill) in y 0–130, so content lives in x 100–1820, y 170–1000. No character, no person. Postal/IT terms in English first (Inter Bold, 72–96 px, ink or red) with the Hindi beneath (Noto Sans Devanagari, 44–52 px, supporting grey), Hindi fading in ~0.5 s after the English lands. Everything else on screen is Hindi only (≥ 40 px). Exact definitions: white document card, #ead9a8 border, Georgia 50–56 px, source under it in grey, Hindi "सार (gist)" line beneath; `highlight` sweeps the phrase being explained. Wrong options: slate #4b4f58 `strike` + a slate cross, once each. Dates and figures sit in round postmarks (red ring) or perforated red stamps with their source in grey. Yellow only for highlight/lit; green only for correct/ticks. Moves allowed: draw, write, pop, fade, slide, grow, type, words, reveal, stamp, tracking, count, highlight, underline, strike, swap, color, pulse, out, move (no float/spin/wiggle/shake/bounce/flip/letters/scatter/smear/ticker). Transitions: `cut` inside a part when the layout carries on, `fade` (0.5 s) for a new screen in the same part, `wipe` (from right, 0.6 s) at a new part's first scene.

**Library items (made once, shared):**
- `itmp-network-map` (NEW piece, 1640×640, place at translate(140 260)) — the lecture's recurring ink diagram: upper left, a sand server building with two racks and red status dots (#dc) with a blank white label plate under it (#dc-label); lower left, a second smaller sand building (#drc) with plate #drc-label; centre, ink WAN lines (#wan-links, solid) running from #dc to four small post-office fronts (#office-1…#office-4, red roofs) plus one dashed line (#backup-link); far right a PC on a desk beside a small easel with a tick (#cm, no people). Each of the four areas has a hidden yellow band behind it (#dc-lit, #drc-lit, #ni-lit, #cm-lit, #fde9a6 with a #f2b705 ring, opacity 0) to fade in for the part being taught; others can `color` to warm grey. Anchors: base, top, dc, drc, ni, cm. Scenes: s001, s026, s027, s057, s084, s130, s151, s186 (and the scenes that continue them). Exact scene lists for every item are in shared.json.
- `segment-tiles-8` (library, reuse) — the 8 stamp tiles (DCF NI | FSI CSI RSI | RH MOH | CM) with lit bands. Scenes: s013, s014, s016, s017, s019, s025, s165, s166, s173.
- `segment-table-card` (library, reuse) — the 8-row segment table, header Segment · पूरा नाम · काम. Scenes: s014, s015, s016.
- `data-centre-icon`, `network-links-icon`, `training-board-icon` (library, reuse) — the three needs / three segments as icons. Scenes: s005–s007, s011, s012, s015, s016, s053, s054, s147, s148, s151, s152, s173.
- `po-building-icon` (library, reuse) — a post office (blank name band). Scenes: s011, s012, s029, s030, s031, s058, s063, s068, s069, s091–s093, s113, s158, s186.
- `rmfs-server` (library, reuse) — a server tower (local server, central systems). Scenes: s026, s028, s029, s038, s039, s069.
- `computer-screen-panel` (library, reuse) — monitor for application screens (booking app, APT). Scenes: s004, s022, s030, s031, s132, s133, s137, s138.
- `satellite-dish-icon` (library, reuse) — VSAT. Scenes: s089, s090.
- `bank-office-icon` (library, reuse) — IPPB (plate lettered "IPPB"). Scenes: s050, s051, s056, s074, s082, s169, s178.
- `mobile-phone-icon` (library, reuse) — mobile network for RF/dongle context. Scene: s089.
- `usb-dongle-icon` (NEW piece, 300×120) — flat ink USB data dongle: sand body, slate cap, small red LED dot, 3 px ink. Anchors: base, centre. Scenes: s071, s073, s089, s093, s176.
- `router-icon`, `modem-icon`, `network-switch-icon`, `exchange-icon`, `desktop-pc-icon` (NEW pieces, each 260×200, flat ink, sand fills, 3 px ink, no lettering): router = box with two antennas and port dots; modem = small upright box with three lights; switch = flat wide box with a row of 8 ports; exchange = a tall cabinet with a red door panel and cable bundle; PC = monitor + tower. Anchors: base, centre, left, right (where the chain arrows join). Scenes: s094–s098, s122, s126, s177.
- `data-packet-icon` (NEW piece, 180×120) — a small sand parcel-like data box with a red tag (#label) on its corner for a short label word. Anchors: base, centre. Scenes: s085, s086.

**Components used:** `recap-card` (s053–s056, s080–s083, s125–s129), `timeline` (s033–s034, s041, s060, s159–s163), `compare-cards` (s024–s025, s070–s073, s114), `compare-table` (s111–s112), `glossary-list` (s099–s102), `exam-trap` (s037, s064, s073, s086, s144, s164), `key-term` (s026, s057, s061, s084, s087, s130).

**Photos used** (all as paper cut-outs with white border, tilted 1–2°, small grey credit; every scene still works drawn): `data-centre-server-room` (library), `server-racks-aisle`, `network-router-cables`, `network-switch-ports`, `vsat-antenna-dish`, `post-office-computer-counter`, `usb-mobile-dongle`, `optical-fibre-cable` (new).

## Continuity

No character in this video. Each part opens on the recurring `itmp-network-map` with its own area lit (DC/DRC in Part 2, NI in Part 3–4, CM in Part 5, all in Part 6/summary), so the viewer always knows where they are. Scenes that keep a card cut to each other (`Continues: sNNN`) and keep every element in the same place; the outgoing scene never clears its card. Diagram direction stays fixed in every scene: centres on the left (Data Centre, Navi Mumbai, upper left; DRC, Mysore, lower left), offices on the right, links running between them; equipment chains run left → right from Exchange to PC. Primary link always solid ink, backup link always dashed. Tables build row by row and keep their row positions across continued scenes.
## s036
Continues: no
Section label: PART 2 · DATA CENTRE AND DRC
Idea: the DRC sits on the Department's own campus — CEPT Mysore, inside the PTC campus: two names, one place.
Transition: fade 0.4. Framing: wide.
Layout: big sand campus outline (rounded rect 1400×560, dashed ink) at (260 300) labelled "PTC Mysore campus" Inter Bold 48 top-left inside; inside it a smaller white building (`po-building-icon` scale 0.9, name band "CEPT") at (960 560). Two name tags at the bottom y 920: "CEPT Mysore" and "PTC Mysore" Inter Bold 52 with a brace "= एक ही जगह" Noto 44. Top line Noto 46 y 230: "Department का अपना परिसर".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top line + campus outline shown |
| 2.46 | | — | pop building; words "CEPT" on band |
| 5.66 | | — | words campus label |
| 8.68 | | — | words tag "CEPT Mysore" |
| 10.56 | | — | words tag "PTC Mysore" |
| 11.92 | | — | draw brace; words "= एक ही जगह" |

## s037
Continues: no
Section label: PART 2 · DATA CENTRE AND DRC
Idea: DRC full form; "Data Recording Centre" is wrong; then what DRC protects — usable backup.
Transition: fade 0.4. Framing: wide.
Component: exam-trap — trimmed: banner with "EXAM TRAP · परीक्षा का जाल"; two cards: green "Disaster Recovery Centre" (tick) vs slate "Data Recording Centre" (strike + cross); drop stamps and bottom bar.
Layout: sub-shots #trap (0) and #protect (8.38). #protect: heading "DRC किससे बचाता है?" Noto 54 red at y 230; two stacked white cards at (360 320) 1200×200: "central data का usable backup"; card 2 empty (s038).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner + "DRC" big shown |
| 1.92 | | — | left card pop; words "Disaster Recovery Centre"; tick |
| 4.50 | | — | right card pop; 5.00 words "Data Recording Centre" |
| 7.32 | | — | strike (slate) + cross |
| 8.38 | cut to #protect | — | heading shown |
| 11.00 | | — | card 1 slide; words "central data का usable backup"; 12.38 highlight "backup" |

## s038
Continues: s037
Section label: PART 2 · DATA CENTRE AND DRC
Idea: plus a recovery arrangement — a big failure stops the primary, services restart from DRC; a separate site cuts single-site dependence.
Transition: cut. Framing: wide.
Layout: card 2 "recovery की व्यवस्था". Sub-shot #sites (2.30): left `rmfs-server` (scale 0.7) at (500 620) labelled "Primary · Navi Mumbai"; right `rmfs-server` at (1420 620) "DRC · Mysore"; a dashed link between. Bottom line y 940 Noto 44: "एक site पर निर्भरता कम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 1 shown |
| 0.68 | | — | card 2 slide; words |
| 2.30 | cut to #sites | — | both servers + labels shown |
| 4.66 | | — | primary color to slate; slate cross pops |
| 5.92 | | — | DRC status dot color green; arrow draws to it |
| 8.74 | | — | pulse DRC |
| 10.88 | | — | words bottom line |

