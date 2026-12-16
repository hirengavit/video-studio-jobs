# Storyboard: Universal Postal Union and Asian-Pacific Postal Union (Postal Exams, Hindi)

No character in any scene (no rig, no person). Every scene is an animated lecture slide in the kit's look:
cream canvas #fbf7ee, ink #2b2622, postal red cards, yellow only for highlights, green only for correct,
slate + strike for wrong. Postal and exam terms in English (Inter, bold) with the Hindi translation beneath
(Noto Sans Devanagari, smaller, lighter); every other line in Hindi only (≥ 40 px body, ≥ 32 px small, line
height 1.3×). No English labels such as MEANING / KEY TERM / EXAM TRAP: component labels are Hindi only
("परीक्षा का जाल", "दोहराव", "सार (gist)"). At most five items on a screen. No quick checks or MCQs.

## Shared

**Series tag:** INTERNATIONAL POST (on every scene).

**Section labels** (English, top-left frame slot; the same for every scene of a chapter):
| scenes | Section label |
|---|---|
| s001–s005 | TOPIC |
| s006–s010 | MAP |
| s011–s024 | PART 1 · UPU BASICS |
| s025–s045 | PART 2 · INDIA'S FRAMEWORK |
| s046–s048 | RECAP |
| s049–s072 | PART 3 · ACTS OF THE UNION |
| s073–s074 | RECAP |
| s075–s097 | PART 4 · TRANSIT AND PAYMENTS |
| s098–s100 | RECAP |
| s101–s120 | PART 5 · TECHNOLOGY AND EXEMPTIONS |
| s121–s137 | PART 6 · SDR AND CN 22 |
| s138–s140 | RECAP |
| s141–s154 | PART 7 · RESTRICTED UNIONS |
| s155–s170 | PART 8 · APPU ORGANS |
| s171–s173 | RECAP |
| s174–s187 | PART 9 · APPU SERVICES |
| s188–s190 | UPU VS APPU |
| s191–s203 | KEY POINTS |
| s204–s205 | CLOSE |

**The frame.** The app draws the header (section label top-left, series pill top-right, y 0–130). Content
lives in x 80–1840, y 160–1000; main cards fill it with even ~100 px side margins.

**Library pieces and new pieces** (full list in shared.json):
- `globe-route` (new, place, 1400×720): flat ink globe (cream sea, sand land, faint grid), a grey dotted route
  arcing left to right across it through three round sand pins with blank white tags beneath: India (left),
  Country B (middle), Country C (right). Anchors: base, india, country-b, country-c. Parts: #globe, #land,
  #route, #route-1 (India→B), #route-2 (B→C), #pin-india, #pin-b, #pin-c, #tag-india, #tag-b, #tag-c.
  Placed at translate(260 220) scale 1 in wide use (fills x 260–1660, y 220–940). Scenes s001–s004,
  s081–s086, s098–s099, s204–s205. The recurring picture: one small `airmail-envelope` travels the route.
- `airmail-envelope` (library, reuse): the travelling letter (scale 0.22 on the globe) and the big letter
  in letter-post cards. Scenes s001–s002, s035, s081–s086, s204–s205.
- `round-postmark` (new, symbol, 260×260): postal-red double-ring round postmark with three wavy cancel
  lines to its right, centre blank for one or two words lettered by the scene (BERN, BANGKOK, IMF · 1969,
  CAIRO, 1 JAN 2026, 1 JULY 2022). Anchors: base, centre. Enters with `stamp`. Scenes s001, s020–s021,
  s039, s068, s078, s114, s123, s151–s154, s172, s188–s189, s201.
- `hq-building` (new, prop, 380×320): flat ink columned building, sand walls, four white columns, red roof
  line, steps, no flag or emblem; a blank white plate above the door for a word. Anchors: base, top, plate.
  Headquarters / International Bureau / Bureau. Scenes s020–s021, s068–s072, s151–s154, s165–s168, s188.
- `treaty-scroll` (new, prop, 360×300): a parchment-white unrolled document with rolled ends, four grey
  lines, a postal-red ribbon and round seal at lower right; no lettering. Anchors: base, top. Treaty of
  Bern, Constitution, Acts. Scenes s012–s013, s049–s053, s064, s174–s176.
- `day-calendar` (new, prop, 300×340): tear-off calendar page, postal-red top band (blank for the month),
  white body (blank for the big day). Anchors: base, top. World Post Day. Scenes s016–s019, s047, s192.
- `mail-bag-sealed` (new, prop, 300×380): sand canvas mail bag, neck tied with ink cord, a round postal-red
  seal tag hanging from the cord. Anchors: base, top, grip. Closed transit. Scenes s083–s086, s099.
- `mail-bag-open` (new, prop, 340×360): the same bag open, mouth wide, three envelopes and a postcard
  standing out of it. Anchors: base, top, mouth. Open transit (a découvert). Scenes s085–s086, s099.
- `ship-icon` (new, symbol, 380×240): flat ink cargo ship on two wave lines, white hull, postal-red trim,
  no names. Anchors: base. Maritime transit (with library `transport-strip` for land and air). Scenes
  s086–s087, s177–s178.
- `plain-envelope` (new, prop, 640×380): white envelope, 3 px ink outline, back-flap V faint, three grey
  address rules lower right, the top-right corner left clear (for SERVICE DES POSTES). Anchors: base, top,
  corner (top-right clear area centre). Scenes s106, s113–s114, s139, s199–s200.
- `sdr-basket` (new, prop, 560×400): woven sand basket (ink weave lines) holding five round white coins in a
  row along its rim, each coin's face blank for the scene's currency code. Anchors: base, top, coin-1 … coin-5.
  Scenes s124–s126, s140, s198.
- `cn23-form` (new, prop, 420×560): white customs form, slate-grey top band (blank for "CN 23"), a grid of
  grey boxes and lines, a signature line; no other lettering. Anchors: base, top. Scenes s130–s132, s140, s199.
- `balance-scale-icon` (new, symbol, 340×300): flat ink balance scale on a stand, two round pans level.
  Anchors: base, pan-left, pan-right. Reciprocal duties (s076); SDR vs rupee as two measures (s126).
- Library reuse: `parcel-box-icon` (s037, s110–s117), `braille-book-icon` (s118–s120, s137),
  `system-screen-icon` (s101–s104), `transport-strip` (s086–s087, s177–s179), `booking-counter`
  (s129, s184–s187), `globe-parcel-icon` (s037).

**Real photos** (materials.json for new ones; library ones by name). Every photo scene also works with the
drawn piece in its place. Treatment by default: paper cut-out (white border, soft shadow, tilt 1–2°) with a
small Hindi caption and credit line.
- Library: `photo:india-post-postcard` (s035), `photo:newspapers-and-magazines` (s036),
  `photo:india-post-parcel` (s037), `photo:braille-book-open` (s118), `photo:indian-rupee-banknotes` (s126),
  `photo:customs-declaration-label` (s129–s130), `photo:rms-mail-van-railway` (s087),
  `photo:mobile-payment-app` (s065), `photo:post-office-counter-scale` (s185).
- New: `upu-headquarters-bern` (s020, s068), `upu-monument-bern` (s012), `appu-bangkok-office` (s151),
  `ems-envelope` (s037).

**Recurring layouts** (every scene writer keeps these positions so the look stays one system):
- **Chapter opener** (first scene of each Part: s011, s025, s049, s075, s101, s121, s141, s155, s174):
  sub-shot `#opener` 0.00–~2.4 s = Component: chapter-title moulded: red kicker "PART n · भाग n", the Hindi
  chapter title in ink (from the [section] line), a part progress line "भाग n / 9", the red perforated stamp
  at right (x 1300–1700, y 260–760) with the part's icon and the value "0n"; then a hard sub-shot cut to the
  first content group on the first content word. Held at least 2 s, never while the term it introduces is
  already spoken past.
- **Key term** (Component: key-term): left red perforated stamp card x 100–860, y 220–780: English term
  bold white 84–96 px, Hindi beneath 52 px pale yellow; right white meaning card x 920–1820, y 220–780 with
  the meaning in Hindi (44–48 px, English terms inline), up to two yellow fact chips. No exam pill, no
  chain panel unless the scene says.
- **Gist source card** (Component: quote-card or rule-card): white document card x 140–1780, y 190–900,
  #ead9a8 border, red source label at top (e.g. "UPU Constitution · Art. 1"), the gist in Hindi 46–50 px
  (it is a सार, not official text, so the sand panel label reads "सार (gist) · आधिकारिक पाठ नहीं"), English
  terms inline, grey reference line beneath; a `round-postmark` at right only for an in-force date.
- **Exam trap** (Component: exam-trap): postal-red banner x 100–1820, y 170–320 with yellow warning triangle,
  label "परीक्षा का जाल", the trap line in white Hindi; below, two white cards x 100–930 and 990–1820,
  y 370–850 (the tricky one with a yellow border), the wrong option slate with strike and slate cross, the
  right fact with a green tick; a sand remember bar y 880–990. Leave a one-second breath (hold, no new
  element) before each trap line and after the trap's correct fact.
- **Table** (Component: compare-table): white table card x 100–1820, y 180–1000, red header row 96 px
  (column heads in Hindi, white 40 px), rows 150–180 px built one per spoken line; the row being said gets a
  soft yellow band behind it; earlier rows stay full colour, rows not yet said are absent.
- **Timeline** (Component: timeline): red title (Hindi) at y 200; cream track y 470 from x 160 to 1760
  filling red; up to five slots at x 260 / 590 / 920 / 1250 / 1580: year 64 px red above (y 420), white
  event card 300×300 below (y 510–810) with day/month grey caps, event in English + Hindi; key event yellow.
- **Recap envelope** (Component: recap-card): envelope card x 240–1680, y 170–1000, flap with "दोहराव" and the
  red Hindi title, wax seal with the count; rows (English term bold + Hindi beneath, yellow pill with the key
  fact, green tick drawn on as said); 4–5 rows → row height 140 px.
- **Key points** (s191–s203): seven perforated stamp-edged cards. Each "बात" is its own big stamp card
  (red perforated edge, number 1–7 in a white disc top-left, Hindi heading "पहली बात · UPU" etc.), x 140–1780,
  y 190–990, with 3–4 fact lines built on their words (English terms bold, Hindi), each ticking green as
  said; card 2 = "भारत के नियम"; card 7 carries Bangkok · 32 · 3 organs · APPC · 85% "may".
- **Globe route**: `globe-route` at translate(260 220); the travelling envelope moves pin to pin with `move`;
  tags under pins lettered "भारत", "Country B", "Country C" (48 px).

## Continuity
- No character anywhere; the "place" is the slide. Scenes inside one chapter cut (`data-in="cut"`); the first
  scene of each chapter, recap and the key points arrives with `wipe` (from right, 0.5 s); the close fades.
- A scene marked `Continues: sNNN` keeps the previous scene's card(s) exactly in place on its first frame and
  builds onto it (cards, tables, timelines and term cards often run across 2–5 scenes because the narration
  splits mid-sentence). It starts with what the previous scene ended on, so nothing pops back in.
- Screen direction: the route always runs left (India / origin) to right (destination); timelines run left
  to right; UPU is always on the left and APPU on the right in any compare (BERN postmark left, BANGKOK right).
- Colour meaning fixed across the video: yellow band = the phrase being said; green tick = correct/allowed;
  slate strike + cross = wrong option or what is not included (small packets, air surcharge not exempt).
- Camera: mostly still; a slow 5–8% push-in on a held card is allowed; any zoom returns to wide before the cut
  unless the next scene is marked to continue from it.
## s001
Continues: no
Section label: TOPIC
Transition: cut (first scene). Framing: wide, slow push-in 1.00→1.05 over the scene.
Idea: the two unions of this lecture, on the recurring globe. Hook: globe with the envelope and both postmarks readable at 0.00.
Layout: `globe-route` at translate(540 230) scale 0.6 (x 540–1380, y 230–660), small `airmail-envelope` (scale 0.14) on the India pin; `round-postmark` BERN at (300 440) left, BANGKOK at (1620 440) right, both scale 0.9. Two term cards below: UPU card x 140–920, y 700–980 (red perforated, "Universal Postal Union" 60 px bold white, "विश्व डाक संघ" 44 px pale yellow); APPU card x 1000–1780, same style ("Asian-Pacific Postal Union", "एशिया-प्रशांत डाक संघ").
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | push-in starts | — | globe, envelope, BERN and BANGKOK postmarks already on |
| 1.14 | — | — | `slide` UPU card from left; `reveal` its English then Hindi (1.64) |
| 4.48 | — | — | `slide` APPU card from right; Hindi at 4.98 |
| 7.30 | — | — | "UPU" 96 px red bold `pop` above BERN postmark (300 270); `pulse` UPU card |
| 8.98 | — | — | "APPU" `pop` above BANGKOK (1620 270); `pulse` APPU card; hold |

## s002
Continues: no
Section label: TOPIC
Transition: cut. Framing: wide.
Idea: one letter from India crosses several countries before delivery.
Layout: `globe-route` full at translate(260 220); tags "भारत", "Country B", "Country C" (48 px); `airmail-envelope` scale 0.22 on the India pin.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | globe with route, India pin and tag "भारत" lit (`color` disc to #fde9a6) |
| 1.84 | — | — | envelope `pop` on India pin |
| 3.80 | — | — | `draw` #route-1; envelope `move` to Country B pin (dur ~1.2); tag "Country B" `fade` |
| 4.86 | — | — | `draw` #route-2; envelope `move` on toward Country C (arrives 5.9); tag "Country C" `fade` |
| 6.04 | — | — | small white pill above each pin `pop` with stagger 0.4: "postal administration" (English, 36 px) |
| 7.76 | — | — | `underline` the middle pill; hold |

## s003
Continues: s002
Section label: TOPIC
Transition: cut. Framing: wide.
Idea: each country has its own law; UPU makes them work on shared rules.
Layout: as s002; three small grey document chips "अपने कानून" under the pills; then a red band "UPU" with the Hindi line spanning the route above the globe (x 360–1560, y 160–260).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s002's last frame: globe, envelope at Country C, three pills |
| 0.48 | — | — | three chips "अपने कानून" (Hindi 36 px, grey) `pop` under each pill, stagger 0.2 |
| 1.32 | — | — | red band `reveal` from left: "UPU" bold white 60 px |
| 3.44 | — | — | on the band after UPU: "intergovernmental संस्था" `fade` (white, 44 px) |
| 7.04 | — | — | dotted links `draw` pill-to-pill along the top (networks joining) |
| 7.64 | — | — | under the band a soft yellow pill "साझा नियम" `pop` (Hindi 44 px); hold |

## s004
Continues: s003
Section label: TOPIC
Transition: cut. Framing: wide, then a sub-shot.
Idea: APPU is a regional union of Asia-Pacific countries, working inside UPU's frame.
Sub-shots: `#route` 0.00 (s003's frame); `#nest` 1.06.
Layout `#nest`: one big red-outlined frame x 140–1780, y 190–980 labelled top-left "UPU · विश्व डाक संघ" (red, 52/40 px) with BERN postmark at its top-right corner; inside, lower right, a yellow-bordered white panel x 900–1700, y 470–920: "APPU" 88 px bold, "Asian-Pacific Postal Union" 40 px, "Asia और Pacific के देश" Hindi 44 px, BANGKOK postmark small at its corner.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s003 frame holds ("मिलकर काम करते हैं") |
| 1.06 | cut | — | `#nest`: UPU frame and its label already on; APPU panel `pop` |
| 2.06 | — | — | "Asia और Pacific के देश" `reveal` |
| 4.68 | — | — | pill "regional union · क्षेत्रीय संघ" `pop` under the panel's title |
| 7.62 | — | — | `highlight` the UPU frame label (yellow band); APPU panel `pulse`; hold |

## s005
Continues: no
Section label: TOPIC
Transition: cut. Framing: wide.
Idea: the lecture's order in three steps: world frame → India's rules → the regional union.
Layout: three white cards with red tops x 120–660, 690–1230, 1260–1800, y 260–860, joined by red arrows; each with an ink icon (globe-route mini globe / white document / BANGKOK postmark) and a Hindi line 52 px; a red title "इस lecture का क्रम" at y 200.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title on; card 1 frame on |
| 1.52 | — | — | card 1 icon `draw`, "1 · दुनिया का ढाँचा" `reveal` |
| 2.58 | — | — | arrow 1 `draw`; card 2 `pop`, "2 · भारत के नियम" (3.06) |
| 4.56 | — | — | arrow 2 `draw`; card 3 `pop`, "3 · region का union" (5.62) |
| 6.44 | — | — | card 3 `pulse`; hold |

## s006
Continues: no
Section label: MAP
Transition: wipe from right. Framing: wide.
Idea: nine parts in three groups, built one group at a time.
Component: none (custom map). Layout: Hindi heading "नौ हिस्से · तीन groups" red 56 px at (960 210). Three white group cards x 100–660, 680–1240, 1260–1820, y 260–1000, each with a red header bar (110 px, Hindi title white 44 px, number disc 1/2/3) and three part rows (~210 px): "Part n" red bold 44 px, then its topics (Hindi 38 px, English terms inline, two lines). The row being said gets a soft yellow band.
Rows (from screen notes): G1 "UPU की बुनियाद": Part 1 स्थापना, headquarters, World Post Day · Part 2 भारत का कानूनी ढाँचा, Foreign Post · Part 3 Acts of the Union.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "नौ हिस्से" on |
| 1.50 | — | — | three empty card frames `draw`, stagger 0.2 (number discs on) |
| 3.72 | — | — | G1 header text "UPU की बुनियाद" `reveal` |
| 6.22 | — | — | Part 1 row `reveal`; `highlight` it |
| 9.24 | — | — | hold |

## s007
Continues: s006
Section label: MAP
Transition: cut. Framing: wide.
Idea: Part 2 and Part 3 fill group 1; group 2 opens.
Layout: as s006. G2 "UPU का काम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s006 frame (Part 1 row highlighted) |
| 0.94 | — | — | Part 2 row `reveal` "भारत का कानूनी ढाँचा, Foreign Post"; band moves to it |
| 5.12 | — | — | Part 3 row `reveal` "Acts of the Union"; band moves |
| 8.22 | — | — | G2 header "UPU का काम" `reveal`; hold |

## s008
Continues: s007
Section label: MAP
Transition: cut. Framing: wide.
Idea: Parts 4 and 5 in group 2.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Part 4 row `reveal` "Single postal territory, transit, भुगतान"; band on it |
| 5.22 | — | — | Part 5 row `reveal` "Technology, postage में छूट"; band moves; hold |

## s009
Continues: s008
Section label: MAP
Transition: cut. Framing: wide.
Idea: Part 6 closes group 2; group 3 is APPU; Part 7.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Part 6 row `reveal` "SDR, CN 22, EAD"; band on it |
| 5.08 | — | — | G3 header "APPU" `reveal`; BANGKOK postmark (scale 0.4) `stamp` at its right end |
| 7.52 | — | — | Part 7 row `reveal` "Restricted Unions, APPU की शुरुआत"; band moves; hold |

## s010
Continues: s009
Section label: MAP
Transition: cut. Framing: wide, gentle push-in 1.00→1.04 from 6.0.
Idea: Parts 8 and 9 complete the map; all nine visible.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Part 8 row `reveal` "सदस्यता, organs, training"; band on it |
| 5.52 | push-in starts | — | Part 9 row `reveal` "सेवा व्यवस्थाएँ, दोनों unions आमने-सामने"; band moves |
| 9.80 | — | — | small "UPU ⇄ APPU" pill `pop` inside the Part 9 row; hold to the cut (map complete) |

## s011
Continues: no
Section label: PART 1 · UPU BASICS
Transition: wipe from right. Framing: wide.
Idea: the full name, then the purpose from the UPU Constitution.
Sub-shots: `#opener` 0.00; `#term` 1.86.
`#opener`: Component: chapter-title moulded: "PART 1 · भाग 1", Hindi title "UPU: स्थापना, headquarters और World Post Day", "भाग 1 / 9", stamp value "01" with a mini globe.
`#term`: Component: key-term, left stamp x 100–860, y 220–780: "UPU" 120 px, "Universal Postal Union" 60 px, "विश्व डाक संघ" 52 px; right white card x 920–1820: red label "मकसद", grey source "UPU Constitution · Art. 1 · सार (gist)", three numbered Hindi purpose lines 46 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | opener on (title, stamp) |
| 1.86 | cut | — | `#term`: stamp card on; "Universal Postal Union" `reveal`, Hindi 2.4 |
| 4.20 | — | — | right card `slide` from right with "मकसद" |
| 5.12 | — | — | source line `fade` |
| 7.68 | — | — | line 1 "Postal services को व्यवस्थित करना" `reveal`; `highlight` it |
| 10.70 | — | — | line 2 "उन्हें बेहतर बनाना" `reveal`; band moves |

## s012
Continues: s011
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: third purpose; then the five-date timeline opens on Treaty of Bern.
Sub-shots: `#term` 0.00 (s011 layout); `#timeline` 3.26.
`#timeline`: Component: timeline, five slots (x 260/590/920/1250/1580, cards 300×330, y 510–840), red title "UPU: पाँच तारीख़ें" at y 200, cream track y 470. Slot 1: "9 OCT" grey caps, "Treaty of Bern" bold, "बर्न संधि" 34 px.
Photo: upu-monument-bern, paper cut-out (tilt −1.5°) in the empty right part x 1180–1760, y 500–930, caption "Bern · UPU स्मारक" + credit; drawn fallback: `treaty-scroll` there instead.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s011 card; line 3 "देशों के बीच सहयोग बढ़ाना" `reveal` at 0.62, band moves |
| 3.26 | cut | — | `#timeline`: title and empty track on |
| 6.36 | — | — | track `grow` to slot 1; "1874" `pop` (red 64 px) at 7.50; card 1 `slide` up with "9 OCT" |
| 9.60 | — | — | "Treaty of Bern / बर्न संधि" `reveal` |
| 10.56 | — | — | photo `slide` from right; hold |

## s013
Continues: s012
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: the treaty made the General Postal Union with 22 countries; India joined later, 1 July 1876.
Layout: s012 timeline; slot 1 card grows lines; slot 2 is the key event (yellow card, larger 320×360).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s012 frame (slot 1, photo) |
| 0.54 | — | — | slot 1 line "General Postal Union" `reveal` |
| 3.70 | — | — | slot 1 chip "22 देशों के प्रतिनिधि" (34 px) `pop` |
| 5.76 | — | — | track `grow` toward slot 2 |
| 7.50 | — | — | "1876" `pop` over slot 2; yellow card `slide` up: "1 JULY", "भारत member बना" (8.28) |
| 9.48 | — | — | `pulse` slot 2; hold |

## s014
Continues: no
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: exam confusion: UPU formed 1874, India became member 1876.
Component: exam-trap: banner "परीक्षा का जाल" + "UPU 1874 में बना, भारत 1876 में member बना"; left white card "UPU की स्थापना" (Hindi 48 px) with red stamp "1874"; right card, yellow border (the trap), "भारत member बना" with stamp "1876"; sand remember bar empty until s015.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner with triangle and "परीक्षा का जाल" on |
| 1.22 | — | — | banner line `reveal` |
| 2.76 | — | — | left card `slide` up; stamp "1874" `stamp` at 3.54 |
| 6.00 | — | — | right card `slide` up; stamp "1876" `stamp` at 6.58 |
| 8.08 | — | — | hold |

## s015
Continues: s014
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: two different years; "India a founding member" is wrong; then 1878 on the timeline.
Sub-shots: `#trap` 0.00; `#timeline` 5.52 (s013 timeline: slots 1–2 on, photo gone).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s014 frame |
| 0.40 | — | — | `underline` both stamps (yellow); "दो अलग साल" `fade` between the cards |
| 1.70 | — | — | remember bar `reveal`: "भारत = founding member" (slate) |
| 4.84 | — | — | `strike` that line (slate) + slate cross `pop`; breath to 5.52 |
| 5.52 | cut | — | `#timeline`: track `grow` to slot 3; "1878" `pop`; card "नाम बदला" |
| 7.72 | — | — | "Universal Postal Union" `reveal` on card 3 |

## s016
Continues: s015
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: 1948 UN specialised agency; 1969 Tokyo Congress declared World Post Day.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | track `grow` to slot 4; "1948" `pop`; card 4 `slide` up |
| 1.46 | — | — | "UN की specialised agency" `reveal` |
| 5.08 | — | — | track `grow` to slot 5 (track full); "1969" `pop`; card 5 `slide` up |
| 6.74 | — | — | "Tokyo Congress" `reveal` |
| 9.48 | — | — | "World Post Day घोषित" `reveal`; `highlight` it |
| 11.06 | — | — | hold (all five dates on screen) |

## s017
Continues: no
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: World Post Day is every 9 October, because the Union was formed that day in 1874.
Layout: `day-calendar` at translate(150 300) scale 1.2 (band "OCT", body "9" 160 px red); white card x 700–1800, y 220–900: "World Post Day" 88 px bold, "विश्व डाक दिवस" 52 px, rule, lines below (Hindi 50 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with "World Post Day / विश्व डाक दिवस" on |
| 1.00 | — | — | "हर साल" `reveal`; calendar `pop` at 2.06, "9" lands with it |
| 5.36 | — | — | "9 October ही क्यों?" `reveal` (red) |
| 6.36 | — | — | answer `reveal`: "1874 में इसी दिन Union बना"; `highlight` "इसी दिन" (8.32) |
| 8.94 | — | — | arrow `draw` from the line to the calendar; hold |

## s018
Continues: no
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: founding and the declaration are two events.
Layout: two white cards x 140–920 and 1000–1780, y 220–900, red tops: left "स्थापना", right "World Post Day की घोषणा"; each with a big year (red 120 px) and a place line; `round-postmark` BERN at left card's lower right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both empty card frames on, "≠" disc between them |
| 0.38 | — | — | left header "स्थापना · एक घटना" `reveal` |
| 2.62 | — | — | right header "World Post Day की घोषणा · दूसरी" `reveal` |
| 5.90 | — | — | "1874" `pop` left |
| 7.32 | — | — | "Bern" `reveal`; BERN postmark `stamp` |
| 9.00 | — | — | "1969" `pop` right |
| 10.38 | — | — | "Tokyo" `reveal` |

## s019
Continues: s018
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: what the day reminds us: mail matters in daily life, business, society and economy.
Sub-shots: `#events` 0.00; `#why` 0.70.
`#why`: red Hindi title "World Post Day याद दिलाता है" y 210; three white icon cards x 140–660, 700–1220, 1260–1780, y 330–900: envelope+house "रोज़ की ज़िंदगी", parcel "Business", building+rupee "समाज और अर्थव्यवस्था का विकास" (Hindi 48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | right card ", Japan" `reveal` after Tokyo |
| 0.70 | cut | — | `#why` title on |
| 2.76 | — | — | card 1 `pop`, icon `draw`, "रोज़ की ज़िंदगी" |
| 6.62 | — | — | card 2 `pop`, "Business" |
| 8.06 | — | — | card 3 `pop`, icon `draw` (label waits) |

## s020
Continues: s019
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: UPU headquarters is Bern, Switzerland; "Berne" is the same city.
Sub-shots: `#why` 0.00; `#hq` 2.44.
`#hq`: Photo: upu-headquarters-bern, paper cut-out x 140–1000, y 230–875 (tilt 1°), caption "UPU headquarters, Bern" + credit (fallback `hq-building` scale 2 there, plate "UPU"). Right white card x 1060–1800, y 230–900: "Headquarters" 64 px, "मुख्यालय" 44 px, "Bern, Switzerland" 72 px bold, `round-postmark` BERN; chip "Berne = Bern".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 3 label "समाज और अर्थव्यवस्था का विकास" `reveal`; hold |
| 2.44 | cut | — | `#hq`: right card with "Headquarters / मुख्यालय" on |
| 4.22 | — | — | photo `slide` from left |
| 6.14 | — | — | "Bern, Switzerland" `reveal`; BERN postmark `stamp` (6.84) |
| 8.56 | — | — | chip "Berne = Bern · वही शहर" `pop` (yellow) |
| 11.60 | — | — | hold (one-second breath before the trap) |

## s021
Continues: no
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: trap: Bern is UPU, Bangkok is APPU; swapped = wrong. Then UPU's 192 members.
Sub-shots: `#trap` 0.00; `#count` 9.71.
`#trap` Component: exam-trap: banner "परीक्षा का जाल · Bern = UPU, Bangkok = APPU"; left card "UPU" with BERN postmark, right card (yellow border) "APPU" with BANGKOK postmark; remember bar for the swapped option.
`#count`: red perforated stamp card x 360–1560, y 220–900: "192" 220 px white, "UPU member countries" 56 px, "सदस्य देश" 44 px pale yellow; BERN postmark small at its corner.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner with "परीक्षा का जाल" on |
| 1.10 | — | — | left card `slide` up; "UPU" 1.60; BERN `stamp` 1.10 |
| 4.14 | — | — | right card `slide` up; BANGKOK `stamp`; "APPU" 4.46 |
| 6.36 | — | — | bar `reveal`: "UPU = Bangkok, APPU = Bern" (slate) |
| 8.72 | — | — | `strike` it + slate cross; breath |
| 9.71 | cut | — | `#count`: stamp card on with label |
| 10.67 | — | — | "192" `pop`; hold |

## s022
Continues: no
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: India's designated operator is India Post; what the term means.
Component: key-term: left stamp x 100–860, y 220–780: "Designated Operator" 80 px white, "नियुक्त डाक प्रचालक" 52 px pale yellow; under it a white pill "भारत = India Post". Right white card x 920–1820: meaning in Hindi 46 px, built phrase by phrase.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card on with a small "भारत" chip at its top |
| 0.86 | — | — | "Designated Operator" `reveal`; Hindi 1.6 |
| 2.72 | — | — | pill "भारत = India Post" `pop` |
| 4.04 | — | — | right card `slide` from right, label "मतलब" (red Hindi) |
| 6.10 | — | — | "वो संस्था, जिसे member देश ने" `reveal` |
| 8.36 | — | — | "postal services चलाने के लिए" `reveal` |

## s023
Continues: s022
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: officially chosen; carries the country's international duties. Membership is big, but not every territory is its own member.
Sub-shots: `#term` 0.00; `#members` 5.64.
`#members`: red Hindi title "Membership बहुत बड़ी" y 220 with BERN postmark right; white statement card x 140–1780, y 300–560: "हर देश या territory अपने-आप अलग member नहीं" (Hindi 52 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "officially चुना" `reveal`; `highlight` "officially" |
| 1.62 | — | — | yellow chip "देश की international postal ज़िम्मेदारियाँ निभाती है" `pop` |
| 5.64 | cut | — | `#members` title on |
| 7.64 | — | — | statement card `slide` up; "हर देश या territory" `reveal` (7.90) |
| 9.18 | — | — | "अपने-आप" `reveal` |

## s024
Continues: s023
Section label: PART 1 · UPU BASICS
Transition: cut. Framing: wide.
Idea: the statement ends; five example members in a pill row.
Layout: s023 `#members`; below, label "Members के कुछ उदाहरण" (Hindi 44 px, grey) at y 640; one row of five white pills with red outline, y 700–820, centred (English 52 px): India · Australia · Tuvalu · Tunisia · Burkina Faso.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "अलग member नहीं" `reveal`; `underline` "नहीं" (0.84) |
| 1.54 | — | — | label `fade` |
| 3.34 | — | — | "India" pill `pop` |
| 4.26 | — | — | "Australia" `pop` |
| 5.74 | — | — | "Tuvalu" `pop` |
| 6.44 | — | — | "Tunisia" `pop` |
| 7.84 | — | — | "Burkina Faso" `pop`; hold to the cut |
## s025
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: wipe (from right, 0.5). Framing: wide, still.
Idea: Part 2 opens; the legal root is Post Office Act 2023, Section 6.
Layout: #opener = chapter opener (head). #act: Component: rule-card moulded, upper band y 190–640: left red stamp badge x 100–700 ("Section" / "धारा", huge white "6", "Post Office Act 2023" / "डाकघर अधिनियम 2023"); right white document card x 760–1820: red heading "नियम बनाने का अधिकार", gist line "Central Government को rules बनाने का अधिकार" 48 px, grey "सार (gist) · Post Office Act 2023, Section 6". No chips; y 680–980 kept clear for s026.
Sub-shots: #opener 0.00, #act 3.86.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #opener shown: "PART 2 · भाग 2", stamp "02" with a scales icon |
| 0.24 | — | — | type opener Hindi title "भारत का कानूनी ढाँचा और Foreign Post" |
| 3.86 | — | — | cut to #act: badge pops (snap) |
| 6.22 | — | — | pulse the big "6" |
| 7.36 | — | — | document card slides from right; gist line words (gap 0.12) |
| 9.70 | — | — | highlight words "rules बनाने का अधिकार" |

## s026
Continues: s025
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: these rules carry out postal arrangements with foreign countries; under the Act sits Rule 12.
Layout: s025's #act stays (y 190–640). Second gist line under the first in the document card. Lower band y 700–960: a red stamp chip x 560–1360 "Rule 12" / "Post Office Rules 2024 · डाकघर नियम 2024", joined to the badge by an ink arrow from (400 650) down.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s025 card as it ended |
| 1.02 | — | — | words: gist line 2 "विदेशी देश या territory के साथ postal व्यवस्थाएँ लागू करने के लिए" |
| 4.72 | — | — | underline words "लागू करने" |
| 6.28 | — | — | draw arrow down (dur 0.6) |
| 6.84 | — | — | slide up Rule 12 chip (soft) |
| 9.20 | — | — | pulse "12" |

## s027
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: Rule 12 = framework of international postal cooperation; Central Government works with partners.
Layout: Component: quote-card moulded to a short top strip x 140–1780, y 180–400: red source label "Post Office Rules 2024 · Rule 12", gist "अंतरराष्ट्रीय डाक सहयोग का ढाँचा" 52 px, grey "सार (gist)". Below a hub: red disc "Central Government" / "केंद्र सरकार" at (960 700) r 150; four white pills around it, linked by pale ink lines: (420 560) "दूसरे देश और territories", (1500 560) "UPU", (420 880) "दूसरे postal unions", (1500 880) for s028.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top strip card with source label shown |
| 0.38 | — | — | words: gist line |
| 1.82 | — | — | highlight words "सहयोग" |
| 4.36 | — | — | pop hub disc |
| 6.58 | — | — | draw the four link lines (stagger 0.15) |
| 8.48 | — | — | pop pill "दूसरे देश और territories" |
| 10.62 | — | — | pop pill "UPU" |
| 11.70 | — | — | pop pill "दूसरे postal unions" |

## s028
Continues: s027
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: last partner; then cooperation must follow three things (on screen).
Layout: #partners = s027's layout; fourth pill at (1500 880) "public या private संस्थाएँ". #follows: white card x 140–1780, y 180–990: red heading "सहयोग इनके हिसाब से चलेगा", grey "Rule 12"; three numbered rows (red number discs, 52 px text) at y 360 / 540 / 720; sand footer y 840–960 reserved for s029.
Sub-shots: #partners 0.00, #follows 2.62.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | hub and three pills shown |
| 0.74 | — | — | pop pill "public या private संस्थाएँ" |
| 2.62 | — | — | cut to #follows: card and heading shown |
| 3.58 | — | — | pop the three number discs 1 2 3 (stagger 0.15) |
| 7.16 | — | — | words: row 1 "UPU Convention Manual और Regulations" |
| 8.30 | — | — | highlight words "Convention Manual" |

## s029
Continues: s028
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: rows 2 and 3 complete the list; Director General issues the regulations.
Layout: #follows as left by s028. Footer sand bar y 840–960: "इन कामों के regulations → Director General" (Director General / महानिदेशक in bold).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 shown; words: row 2 "Bilateral या Multilateral agreements" |
| 4.22 | — | — | words: row 3 "National और international कानून" |
| 6.66 | — | — | slide up footer bar (from down) |
| 7.86 | — | — | type footer text (cps 26) |
| 9.58 | — | — | highlight words "Director General" |

## s030
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide, slow push-in to 1.05 by end.
Idea: the order to remember: Act → Central Government's rules → Director General's regulations.
Layout: grey Hindi heading "क्रम याद रखिए" y 230. Three cards left to right, y 380–820, each 460 wide at x 120 / 730 / 1340, joined by red arrows: 1 red stamp "Act" / "अधिनियम" (sub "Post Office Act 2023"); 2 white "Rules" / "नियम" with pill "Central Government"; 3 white "Regulations" / "विनियम" with pill "Director General".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {zoom 1} | — | heading shown |
| 1.50 | — | — | pop card 1 |
| 2.28 | — | — | draw arrow 1 |
| 2.68 | — | — | pop card 2 |
| 3.94 | — | — | highlight words "Rules" |
| 5.38 | — | — | draw arrow 2 |
| 5.94 | — | — | pop card 3 |
| 6.58 | — | — | pulse pill "Director General" |
| 8.94 | {zoom 1.05} | — | hold |

## s031
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: two words cleared: bilateral (two parties) vs multilateral (more than two).
Layout: Component: compare-cards moulded: Hindi heading "दो शब्द" y 220 (no English question); left card x 120–900, y 320–820, red band "Bilateral" / "द्विपक्षीय", two ink dots joined by one line, meaning "दो पक्षों के बीच"; right card x 1020–1800, yellow band "Multilateral" / "बहुपक्षीय", four dots all linked, meaning "दो से ज़्यादा पक्षों के बीच". No VS disc; takeaway band y 860–980 reserved for s032.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading shown |
| 1.92 | — | — | slide left card (from left) |
| 2.54 | — | — | draw two-dot icon |
| 3.54 | — | — | words: "दो पक्षों के बीच" |
| 5.40 | — | — | slide right card (from right) |
| 5.96 | — | — | draw four-dot network |
| 6.96 | — | — | words: "दो से ज़्यादा पक्षों के बीच"; underline words "दो से ज़्यादा" at 7.60 |

## s032
Continues: s031
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: union membership ≠ a service agreement; then Foreign Post defined.
Layout: #words = s031 plus takeaway sand band y 860–980: "Union का member होना ≠ खास सेवा का agreement". #foreign: Component: key-term (head layout): stamp "Foreign Post" / "विदेश डाक"; meaning card "वो postal services जो inland post की परिभाषा में नहीं आतीं"; chip row y 620–760 reserved for s033–s034.
Sub-shots: #words 0.00, #foreign 6.53.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both compare cards shown |
| 0.26 | — | — | slide up takeaway band; words its line |
| 5.02 | — | — | highlight "≠" phrase "अलग" |
| 6.53 | — | — | cut to #foreign: stamp card and empty meaning card shown |
| 6.77 | — | — | pop term "Foreign Post"; fade Hindi at 7.30 |
| 9.81 | — | — | words: meaning line |
| 11.85 | — | — | highlight words "inland post" |

## s033
Continues: s032
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: foreign articles split into two.
Layout: #foreign as s032 ended. Under the meaning, grey label "Foreign articles: दो भाग" y 600; two chip slots y 660–780 (sand, then soft yellow) at x 960–1360 and 1400–1800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | key-term screen as before |
| 0.24 | — | — | underline words "नहीं आतीं" |
| 1.26 | — | — | fade label "Foreign articles: दो भाग" |
| 3.38 | — | — | pop the two empty chips (stagger 0.15) |

## s034
Continues: s033
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: letter post and parcel post, classified by the amended Post Office Regulations 2024.
Layout: chips filled: "Letter post" / "पत्र डाक", "Parcel post" / "पार्सल डाक". Sand source bar across the bottom y 860–980: "वर्गीकरण: Post Office Regulations 2024 (संशोधित)".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | type "Letter post"; fade Hindi 0.40 |
| 1.20 | — | — | type "Parcel post"; fade Hindi 1.60 |
| 2.48 | — | — | slide up source bar |
| 3.70 | — | — | words its line |
| 5.62 | — | — | highlight words "Post Office Regulations 2024" |

## s035
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: international letter post has seven items; screen 1 of 2 shows four.
Layout: title "International letter post" (Inter bold 64) / "अंतरराष्ट्रीय पत्र डाक" y 200–280, red "7" stamp disc at x 1720; grey "Reg. 107 · Post Office Regulations 2024". White list card x 100–1180, y 340–990, four rows 150 px: Letters / पत्र · Postcards / पोस्टकार्ड · Aerogrammes / एयरोग्राम · Printed papers / मुद्रित सामग्री. Right x 1260–1800, y 380–900: Photo: india-post-postcard-cutout as a paper cut-out tilted −2°, caption "पोस्टकार्ड" (fallback: drawn postcard).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 1.74 | — | — | pop "7" disc |
| 3.40 | — | — | slide list card up with its four rows (stagger 0.3) |
| 6.54 | — | — | highlight row "Letters" |
| 7.46 | — | — | highlight row "Postcards"; pop postcard photo |
| 8.60 | — | — | highlight row "Printed papers" |

## s036
Continues: s035
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: printed papers include books and registered newspapers; screen 2 lists the other three incl. ITPS.
Layout: #list1 = s035, with a grey sub-line under Printed papers "(books, registered newspapers)"; Photo: newspapers-and-magazines-cutout replaces the postcard at the same spot. #list2: same title, list card x 100–1180 "(2/2)" with rows 5–7: Literature for the blind / दृष्टिबाधितों के लिए साहित्य · M-Bag या Bulk Bag · ITPS; right red stamp card x 1260–1800, y 360–900: "ITPS" 110 px, "International Tracked Packet Service" 40 px white.
Sub-shots: #list1 0.00, #list2 4.42 (screen 1 held ≥ 4 s since 3.40).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list 1 shown, Printed papers highlighted |
| 1.34 | — | — | fade sub-line; out postcard photo (0.3) |
| 2.02 | — | — | pop newspapers photo |
| 4.42 | — | — | cut to #list2: rows 5–7 slide up (stagger 0.25); pop ITPS stamp |
| 6.08 | — | — | type full form (cps 26) |
| 7.98 | — | — | highlight row "ITPS" |

## s037
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: international parcel post = air parcels + EMS (International Speed Post).
Layout: title "International parcel post" / "अंतरराष्ट्रीय पार्सल डाक" y 200–280. Two white cards y 340–900: left x 100–900 "International air parcels" / "अंतरराष्ट्रीय हवाई पार्सल" with Photo: india-post-parcel-cutout (fallback `globe-parcel-icon`); right x 1000–1820 "EMS" 96 px, "Express Mail Service", green-free "= International Speed Post" line, Photo: ems-envelope framed small (fallback `airmail-envelope`). y 920–990 reserved for s038's note.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown |
| 2.30 | — | — | slide left card; pop parcel photo at 3.48 |
| 5.18 | — | — | slide right card with "EMS" |
| 6.64 | — | — | type "Express Mail Service" |
| 7.44 | — | — | pop EMS photo |
| 9.38 | — | — | words "= International Speed Post"; highlight it at 10.54 |

## s038
Continues: s037
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: EMS is the fastest for documents and merchandise; then an important point about India's categories.
Layout: #parcel = s037 plus sand note y 920–990 under the EMS card: "documents और merchandise के लिए सबसे तेज़". #notice: white card x 140–1780, y 190–990, heading "भारत की international letter post categories" y 260; seven grey chips in two rows y 360–600 (Letters, Postcards, Aerogrammes, Printed papers / Literature for the blind, M-Bag, ITPS); slate row y 700–860 reserved for s039.
Sub-shots: #parcel 0.00, #notice 5.21.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel cards shown |
| 0.64 | — | — | slide up note; underline words "सबसे तेज़" at 2.38 |
| 5.21 | — | — | cut to #notice: card shown |
| 7.01 | — | — | type heading |
| 9.35 | — | — | pop seven chips (stagger 0.08) |

## s039
Continues: s038
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: small packets are not in India's letter post, from 1 January 2026.
Layout: slate row y 700–860: "Small packets" 60 px slate with slate cross at its right, Hindi "भारत की international letter post में नहीं · 1 Jan 2026 से"; `round-postmark` "1 JAN 2026" at (1600 500); grey source y 930: "Post Office Sixth Amendment Regulations 2025".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pop "Small packets" |
| 1.02 | — | — | strike it (slate); draw slate cross |
| 1.56 | — | — | words Hindi line |
| 2.94 | — | — | stamp postmark "1 JAN 2026" |
| 5.94 | — | — | reveal source line (from left) |

## s040
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: trap — a name in UPU vocabulary doesn't make it an Indian product.
Layout: Component: exam-trap (head layout): banner "परीक्षा का जाल", line "UPU की शब्दावली में नाम ≠ भारत का product". Left card (yellow border, the trap): "UPU शब्दावली" / "Small packets", slate line "भारत का product?". Right card (s041): "भारत के regulations". Remember bar later.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner with triangle and "परीक्षा का जाल" shown |
| 2.28 | — | — | words: trap line (white) |
| 5.00 | — | — | slide left card up |
| 7.86 | — | — | words its line "भारत का product?" |
| 8.68 | — | — | strike words "भारत का product" (slate); slate cross |

## s041
Continues: s040
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: India's regulations decide products; then: inland regulations apply to foreign articles too.
Layout: #trap = s040 plus right card "भारत के regulations" / "कौन-सा product मिलता है" with green tick. #order: white card x 140–1780: heading "National नियम कब?" y 230; statement card y 290–420 "Foreign articles पर भी inland regulations"; space y 440–980 for s042.
Sub-shots: #trap 0.00, #order 5.27.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap screen as left |
| 0.82 | — | — | slide right card up |
| 3.32 | — | — | words its lines; tick draws at 4.48 (green) |
| 4.48 | — | — | hold (breath) |
| 5.27 | — | — | cut to #order: heading shown |
| 7.81 | — | — | words statement |
| 9.29 | — | — | highlight words "inland regulations" |

## s042
Continues: s041
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: except where Foreign Post has a special provision: special first, then general.
Layout: exception line y 460–560 "सिवाय: जहाँ Foreign Post का खास provision हो". Component: step-list moulded to two steps y 600–980: 1 "पहले: खास provision" (yellow), 2 "फिर: आम घरेलू नियम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | statement shown; words exception line |
| 3.20 | — | — | underline words "खास provision" |
| 4.84 | — | — | slide step 1 up |
| 6.92 | — | — | slide step 2 up |
| 8.26 | — | — | hold |

## s043
Continues: no
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: destination country's law decides delivery method and detention period.
Layout: red heading "Destination देश के कानून तय करते हैं" y 230. Two white icon rows x 140–1780: y 320–520 house icon + "Delivery का तरीका"; y 560–760 small calendar icon + "Undeliverable article कितने दिन रुकेगा". Grey source y 800 "Reg. 122 · Post Office Regulations 2024". Sand bar y 860–980 reserved for s044.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading shown |
| 0.70 | — | — | slide row 1; draw house icon |
| 1.44 | — | — | highlight words "Destination" |
| 5.06 | — | — | slide row 2; draw calendar icon |
| 6.32 | — | — | underline words "कितने दिन" |
| 8.16 | — | — | fade source line |

## s044
Continues: s043
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: following those rules, India Post isn't responsible; last point: membership ≠ every service.
Layout: #dest = s043 plus sand bar y 860–980: "India Post उन नियमों पर चले → ज़िम्मेदारी उसकी नहीं". #last: heading "आख़िरी बात" y 230; white card y 300–520 "UPU membership ≠ हर optional service हर देश में"; y 560–980 for s045.
Sub-shots: #dest 0.00, #last 5.92.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | slide up bar; words its line |
| 5.10 | — | — | draw green tick at the bar's end |
| 5.92 | — | — | cut to #last: heading shown |
| 7.38 | — | — | slide card; words its line |

## s045
Continues: s044
Section label: PART 2 · INDIA'S FRAMEWORK
Transition: cut. Framing: wide.
Idea: e.g. insured items: UPU framework exists, but not every country accepts them.
Layout: two white cards y 580–960: left x 140–920 `parcel-box-icon` with a small red seal, "Insured items: UPU ढाँचा है" with green tick; right x 1000–1780 three small country pins, one slate with cross, "हर देश insured articles नहीं लेता".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card shown |
| 0.52 | — | — | highlight words "हर optional service" |
| 4.08 | — | — | slide left card; draw tick at 6.24 |
| 7.48 | — | — | slide right card; pins pop (stagger 0.12) |
| 9.72 | — | — | slate cross on one pin |

## s046
Continues: no
Section label: RECAP
Transition: wipe (from right, 0.5). Framing: wide.
Idea: recap of Parts 1–2, page 1 (UPU).
Layout: Component: recap-card (head layout): flap "दोहराव", red title "Part 1 और 2", seal "1/2". Four rows 150 px: "Treaty of Bern" / "बर्न संधि" pill "1874"; "India joined" / "भारत जुड़ा" pill "1876"; "Headquarters" / "मुख्यालय" pill "Bern · 192 members"; "World Post Day" / "विश्व डाक दिवस" pill "स्थापना का दिन · घोषणा Tokyo".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card, flap and title shown |
| 1.56 | — | — | pop seal |
| 5.60 | — | — | slide row 1 in |
| 6.68 | — | — | pop pill "1874" |
| 9.10 | — | — | draw green tick row 1 |

## s047
Continues: s046
Section label: RECAP
Transition: cut. Framing: wide.
Idea: India 1876, Bern and 192, World Post Day on founding day.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked; slide row 2 in |
| 0.60 | — | — | pop pill "1876"; tick at 2.06 |
| 3.22 | — | — | slide row 3; pop pill "Bern · 192 members" at 4.32 |
| 5.10 | — | — | tick row 3 |
| 5.94 | — | — | slide row 4; pop pill first part "स्थापना का दिन" at 8.32 |

## s048
Continues: s047
Section label: RECAP
Transition: cut. Framing: wide.
Idea: Tokyo declaration; then page 2: rules, regulations, small packets.
Layout: #page1 = s047. #page2: same envelope, seal "2/2", three rows: "Act → Central Government" pill "rules"; "Director General" / "महानिदेशक" pill "regulations"; "Small packets" pill "letter post में नहीं".
Sub-shots: #page1 0.00, #page2 1.82.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | page 1 shown |
| 0.94 | — | — | fade pill part "घोषणा Tokyo"; tick row 4 at 1.32 |
| 1.82 | — | — | cut to #page2: envelope shown; slide row 1 |
| 4.20 | — | — | pop pill "rules"; tick at 5.22 |
| 6.26 | — | — | slide row 2; pop pill "regulations"; tick at 8.28 |
| 11.36 | — | — | slide row 3; pop pill; tick at 12.54 |
## s049
Continues: no
Section label: PART 3 · ACTS OF THE UNION
Transition: wipe (from right, 0.5). Framing: wide, still.
Idea: Acts of the Union = UPU's legal documents.
Layout: sub-shot `#opener` (chapter-title: kicker "PART 3 · भाग 3", title "Acts of the Union", Hindi "संघ के अधिनियम" with yellow underline, "भाग 3 / 9", red stamp x 1300–1700 y 260–760 holding a `treaty-scroll` icon, value "03"). Sub-shot `#term` = Key term: left stamp "Acts of the Union" / "संघ के अधिनियम"; right meaning card: "UPU के कानूनी दस्तावेज़" (48 px), chips "UPU इन्हीं से चलता है" and "international सेवाएँ भी"; grey reference under card "UPU Constitution · Art. 21".
Component: chapter-title (opener only), key-term (no exam pill, no chain).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#opener'],[2.32,'#term']]; opener title shown, stamp icon `draw` |
| 0.88 | — | — | underline under Hindi title |
| 2.32 | — | — | term stamp card shown; `fade` meaning card |
| 3.64 | — | — | `words` "UPU के कानूनी दस्तावेज़" |
| 5.86 | — | — | `pop` chip 1 |
| 8.52 | — | — | `pop` chip 2; `fade` reference line |

## s050
Continues: no
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide; slow 5% push-in to 10.3.
Idea: The Constitution is at the top; adopted Vienna 1964, in force 1966.
Layout: left, a stack of four flat tiers x 140–860, y 230–900 (top tier red, the other three blank sand, unlabelled); top tier reads "Constitution" / "संविधान". Right: white fact card x 940–1800, y 230–900 with `treaty-scroll` (scale 0.7) at top, row "Vienna · 10 July 1964" + "अपनाया गया", row "लागू · 1 January 1966"; `round-postmark` "1 JAN 1966" at x 1560 y 760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four tiers shown (blank) |
| 0.48 | — | — | `highlight` top tier band, `type` "Constitution" + Hindi `fade` |
| 1.92 | — | — | `pop` fact card with scroll |
| 2.58 | — | — | `words` "Vienna · 10 July 1964" |
| 5.52 | — | — | `fade` "अपनाया गया" |
| 7.04 | — | — | `words` "लागू · 1 January 1966" |
| 9.40 | — | — | `stamp` postmark |

## s051
Continues: no
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide, still.
Idea: A question: Union 1874, Constitution 1964 — why?
Layout: question line in Hindi at top y 230 (56 px, centred). Two big perforated stamp tiles: left x 260–860, y 330–860 "1874" (96 px white) with "Union" beneath; right x 1060–1660 "1964" with "Constitution" beneath. A large ink "?" (140 px) between them at x 960 y 600.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question line `words` "यहाँ एक सवाल" (rest added below) |
| 2.28 | — | — | `pop` left tile "1874 · Union" |
| 4.86 | — | — | `pop` right tile "1964 · Constitution" |
| 6.52 | — | — | `pop` "?"; `words` second question line "तो Constitution 1964 का क्यों?" (48 px, under the first) |

## s052
Continues: s051
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The Union came from the 1874 treaty; today's basic document is the 1964 Constitution.
Layout: same tiles. Under left tile, white caption card x 260–860, y 880–990: "Treaty of Bern से Union बना" with a small `treaty-scroll` (scale 0.35) on the tile's corner. Under right: "आज का बुनियादी दस्तावेज़". The "?" leaves.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s051 frame |
| 2.64 | — | — | `pop` small scroll on left tile; `fade` left caption |
| 3.80 | — | — | "?" `out` |
| 4.68 | — | — | `fade` right caption, `highlight` words "बुनियादी दस्तावेज़" |
| 7.04 | — | — | `pulse` "1964" |
| 9.14 | — | — | `draw` green tick on right tile |

## s053
Continues: no
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The Constitution is a living document changed by Additional Protocols; then the four-Acts table opens.
Layout: sub-shot `#living`: `treaty-scroll` scale 1.4 centre-left (x 300–800, y 300–720) labelled "Constitution"; three small white sheets with yellow edges ("Additional Protocol") step in to its right x 980–1700. Sub-shot `#table`: Table layout, header row only: "Act" · "काम" · "किस पर binding" (columns x 100–700 / 700–1360 / 1360–1820).
Component: compare-table (three columns, four rows, no source line).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#living'],[6.95,'#table']]; scroll + label shown |
| 0.44 | — | — | `fade` line "चलता रहने वाला दस्तावेज़" under scroll |
| 3.00 | — | — | three protocol sheets `slide` from right, stagger 0.25; label "Additional Protocols" `fade` |
| 5.30 | — | — | `highlight` "बदलाव" chip |
| 6.95 | — | — | table card + header shown |
| 7.15 | — | — | `pop` small red chip "4 Acts" at header left |

## s054
Continues: s053
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Row 1 Constitution (basic Act); row 2 General Regulations.
Layout: rows 1–2 of the table, 175 px each (English Act bold 44 px, Hindi beneath 34 px; काम column Hindi 40 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `reveal` row 1 "Constitution / संविधान"; yellow band on row 1 |
| 2.12 | — | — | `pop` binding cell "Basic Act" |
| 3.76 | — | — | `words` काम "बुनियादी ढाँचा और सिद्धांत" |
| 6.08 | — | — | band moves to row 2; `reveal` "General Regulations / सामान्य विनियम" |
| 7.66 | — | — | `words` काम "Constitution लागू करना, Union का काम" |

## s055
Continues: s054
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: General Regulations bind all; row 3 the Convention.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table as s054 |
| 0.64 | — | — | `pop` row 2 binding "सभी members" |
| 2.32 | — | — | band to row 3; `reveal` "Universal Postal Convention और Regulations / सार्वभौमिक डाक अभिसमय" |
| 6.22 | — | — | `words` काम "international डाक सेवाएँ" |
| 9.18 | — | — | `fade` second काम line "letter post + parcels दोनों" |

## s056
Continues: s055
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The Convention binds all; Agreements bind only parties.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, three rows |
| 1.22 | — | — | `pop` row 3 binding "सभी members" |
| 3.00 | — | — | band to row 4; `reveal` "Agreements of the Union और Regulations / संघ के करार" |
| 5.54 | — | — | `words` काम "खास सेवाएँ" |
| 7.86 | — | — | `pop` binding "सिर्फ पक्षकार देश" |
| 10.52 | — | — | `underline` "सिर्फ" |

## s057
Continues: s056
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Key point: Convention binds all, Agreements only parties; then Reservation defined.
Layout: sub-shot `#table` (the full table); sub-shot `#reserve` Key term: stamp "Reservation" / "आरक्षण"; meaning card "मंज़ूर की गई एक शर्त" (52 px).
Component: key-term.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#table'],[7.29,'#reserve']]; full table, band off |
| 1.60 | {on:'#row3', zoom 1.05} | — | yellow outline draws round row 3 binding cell |
| 3.88 | — | — | yellow outline round row 4 binding cell |
| 7.29 | wide | — | reserve stamp card shown |
| 8.67 | — | — | `fade` meaning card |
| 9.97 | — | — | `words` "मंज़ूर की गई एक शर्त" |

## s058
Continues: s057
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: What a reservation does; none allowed on Constitution and General Regulations.
Layout: `#reserve` meaning card gains two bullet lines. Sub-shot `#noreserve`: two white cards x 160–900 and 1020–1760, y 260–700 ("Constitution / संविधान", "General Regulations / सामान्य विनियम"); a slate line beneath across both, y 780: "इन पर reservation नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#reserve'],[6.66,'#noreserve']] |
| 1.36 | — | — | `fade` bullet "provision लागू नहीं" |
| 4.50 | — | — | `fade` bullet "या बदले रूप में लागू" |
| 6.66 | — | — | both cards shown |
| 8.84 | — | — | `fade` slate line; slate cross `draw` on each card corner at 9.20 |

## s059
Continues: s058
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Other Acts' reservations sit in Final Protocols; who makes the detailed Regulations? POC.
Layout: `#noreserve` gains a third card below, x 460–1460, y 840–990, sand: "बाकी Acts → Final Protocols में" with green tick. Sub-shot `#poc`: question in Hindi y 230 "Detailed Regulations कौन बनाता है?"; Key-term stamp below left "Postal Operations Council / डाक प्रचालन परिषद".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#noreserve'],[6.67,'#poc']] |
| 0.50 | — | — | `slide` up third card |
| 3.92 | — | — | `highlight` "Final Protocols"; tick `draw` 5.28 |
| 6.67 | — | — | `words` question |
| 9.27 | — | — | `pop` stamp card "Postal Operations Council" |

## s060
Continues: s059
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: POC makes Regulations for the Convention and Agreements, following Congress decisions.
Layout: question stays at top; stamp card moves left (x 100–640, y 330–760) with "POC" in big white; a chain to its right: white box "Congress के फ़ैसले" (x 700–1160) → arrow → white box "Regulations" (x 1260–1820) with two chips under it "Convention" "Agreements".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s059 end frame |
| 0.58 | — | — | `pop` "POC" on the stamp |
| 2.46 | — | — | `fade` box "Congress के फ़ैसले"; arrow `draw` 4.46 |
| 4.98 | — | — | `pop` chip "Convention" |
| 6.12 | — | — | `pop` chip "Agreements" |
| 7.72 | — | — | `fade` box "Regulations बनाती है" |

## s061
Continues: s060
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Member countries see that their designated operators carry out duties; the Convention gives shared rules.
Layout: `#poc` adds a sand strip y 860–990: "Member देश देखें: designated operators ज़िम्मेदारियाँ निभाएँ". Sub-shot `#conv`: big white card x 140–1780 y 190–990; `treaty-scroll` left (x 200–560) labelled "Convention / अभिसमय"; right a title "साझा international नियम" (56 px) with empty list area below.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#poc'],[6.75,'#conv']] |
| 0.26 | — | — | `slide` up strip, `words` its text |
| 2.96 | — | — | `highlight` words "designated operators" |
| 6.75 | — | — | conv card with scroll shown |
| 7.77 | — | — | `words` "साझा international नियम" |

## s062
Continues: s061
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The Convention covers parcels and insurance-type supplementary services; whether an optional service is offered depends on two things.
Layout: `#conv` list right x 640–1720: item 1 "postal parcels" y 420, item 2 "insurance जैसी supplementary सेवाएँ" y 540; below a sand panel y 700–960: "optional service मिलेगी?" with two empty numbered slots.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | conv card |
| 0.54 | — | — | `fade` item 1 + parcel tick |
| 2.62 | — | — | `fade` item 2 |
| 6.64 | — | — | `slide` up sand panel; `words` "optional service मिलेगी?" |
| 9.78 | — | — | `pop` slots "1" "2" |

## s063
Continues: s062
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The two conditions; then the three texts made binding.
Layout: slots fill: "1 · उपलब्धता", "2 · संबंधित देशों की मानी हुई शर्तें". Sub-shot `#protocol`: Gist source card: label "Sixth Additional Protocol"; three white document tiles in a row (x 200–700 / 710–1210 / 1220–1720, y 330–640): "Convention", "Letter Post Regulations", "Parcel Post Regulations"; empty space below for the date.
Component: quote-card moulded (no Georgia quote; tiles; "सार (gist)" panel).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#conv'],[4.46,'#protocol']] |
| 0.52 | — | — | `fade` slot 1 text |
| 1.84 | — | — | `fade` slot 2 text |
| 4.46 | — | — | card shown; `pop` tile "Convention" |
| 5.72 | — | — | `pop` tile 2 |
| 7.88 | — | — | `pop` tile 3 |

## s064
Continues: s063
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Binding on all members from 1 Jan 2001 via the Sixth Additional Protocol; then the 27th Congress (after a breath).
Layout: under the tiles, `round-postmark` "1 JAN 2001" at x 420 y 800; sand gist panel x 640–1720 y 700–900 "सभी members पर binding · Sixth Additional Protocol से". Sub-shot `#congress`: white card x 300–1620 y 260–880 with a small `treaty-scroll`, "27th Universal Postal Congress" (64 px bold) and Hindi "27वीं सार्वभौमिक डाक कांग्रेस".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#protocol'],[6.80,'#congress']]; tiles held |
| 0.82 | — | — | `stamp` postmark "1 JAN 2001" |
| 2.16 | — | — | `fade` gist line "सभी members पर binding" |
| 4.62 | — | — | `highlight` "Sixth Additional Protocol"; then nothing new until 6.80 (breath) |
| 6.80 | — | — | congress card shown, `type` "27th Universal Postal Congress" |

## s065
Continues: s064
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Abidjan 2021, the milestone behind today's consolidated texts; then money-transfer agreements.
Layout: `#congress` adds a pill "Abidjan · 2021" and a line "आज के consolidated texts के पीछे · बड़ा पड़ाव". Sub-shot `#money`: Photo: mobile-payment-app as a paper cut-out, 900×600 centred at x 960 y 560, tilt -1.5°, caption "पैसे भेजने के agreements" beneath (fallback: drawn rupee + envelope icon). Sub-shot `#ppsa`: key-term stamp "Postal Payment Services Agreement" / "डाक भुगतान सेवा करार".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#congress'],[8.19,'#money'],[10.61,'#ppsa']]; `pop` pill "2021" |
| 1.72 | — | — | `fade` "Abidjan" in pill |
| 3.66 | — | — | `words` consolidated-texts line |
| 6.60 | — | — | `highlight` "बड़ा पड़ाव" |
| 8.19 | — | — | photo shown, caption `fade` 8.37 |
| 10.61 | — | — | ppsa stamp card shown |

## s066
Continues: s065
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The PPSA binds only participating countries; UPU membership doesn't create every money arrangement.
Layout: Key-term right meaning card: line "सिर्फ भाग लेने वाले देशों पर लागू"; below a sand strip "UPU member ≠ पैसे भेजने की हर व्यवस्था अपने-आप".
Component: key-term.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card held; `fade` meaning card |
| 1.92 | — | — | `words` "सिर्फ भाग लेने वाले देशों पर लागू" ; `underline` "सिर्फ" at 2.36 |
| 5.38 | — | — | `slide` up strip, `words` its line |
| 9.22 | — | — | `strike` (slate) words "अपने-आप" |

## s067
Continues: no
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Postal orders and COD go by special bilateral agreements; India's foreign MO rules name bilateral or multilateral agreements.
Layout: left sand panel x 100–820, y 200–980: chips "Postal orders", "Cash on delivery" → arrow down → red chip "खास bilateral agreements". Right: Gist source card x 880–1820 y 200–820: label "Post Office Regulations 2024 · Reg. 166(2)", gist "foreign money order: bilateral या multilateral agreements से" (46 px), "सार (gist)" tag.
Component: quote-card (gist, no postmark).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left panel shown; `pop` chip "Postal orders" |
| 1.44 | — | — | `pop` chip "Cash on delivery" |
| 3.94 | — | — | arrow `draw`; `pop` red chip |
| 6.30 | — | — | `fade` right card + label |
| 7.12 | — | — | `words` gist |
| 9.14 | — | — | `highlight` words "bilateral या multilateral" |

## s068
Continues: s067
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Central Government can start or stop a foreign MO agreement; then the International Bureau, UPU's central office in Bern.
Layout: right card adds a chip y 860–980 "Central Government: चालू / बंद". Sub-shot `#bureau`: Photo: upu-headquarters-bern as cut-out x 100–860 y 230–800, tilt 1.5°, caption "UPU भवन, Bern" + credit (fallback `hq-building` scale 1.6); right Key-term-style stamp card x 940–1820 y 230–640 "International Bureau" / "अंतरराष्ट्रीय ब्यूरो"; `round-postmark` "BERN" x 1100 y 800; line "UPU का central office" x 1260–1820 y 800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#mo'],[5.88,'#bureau']] (#mo = the s067 layout); `slide` up chip |
| 3.56 | — | — | `highlight` "चालू"; 4.24 `highlight` "बंद" |
| 5.88 | — | — | photo shown (cut-out) |
| 6.60 | — | — | `pop` stamp card "International Bureau" |
| 9.90 | — | — | `stamp` postmark "BERN" |
| 11.52 | — | — | `words` "UPU का central office" |

## s069
Continues: s068
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: Head is the Director General; under the Council of Administration; its five functions.
Layout: `#bureau` postmark and office line give way by sub-shot to `#who` (same photo left; right white card x 940–1820 y 230–960: "Head · Director General", "Council of Administration के control में"). Sub-shot `#work`: five white chips in a row of 3 + 2 (x 200–1720, y 380–820): execution, support, liaison, जानकारी, सलाह, under the heading "International Bureau के काम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#who'],[6.56,'#work']]; photo + empty right card |
| 0.68 | — | — | `words` "Head · Director General" |
| 2.98 | — | — | `words` "Council of Administration के control में" |
| 6.56 | — | — | heading shown |
| 7.58 | — | — | `pop` "execution" |
| 8.38 | — | — | `pop` "support" |
| 9.82 | — | — | `pop` "liaison" |
| 10.82 | — | — | `pop` "जानकारी"; 11.94 `pop` "सलाह" |

## s070
Continues: no
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The International Bureau publishes postal compendia and the parcels reference book, Recueil.
Layout: `hq-building` scale 1.0 left x 120–500, y 380–700, plate lettered "International Bureau" (label beneath 40 px); ink arrow to centre; drawn stack of three books x 740–1140 y 420–720 labelled "postal compendia"; under it "हर देश की operational जानकारी"; right an open book (drawn) x 1380–1780 y 420–720 with a sand tag "Recueil" and label "Parcels की reference book".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | building + label shown |
| 1.76 | — | — | arrow `draw`; `pop` books + label at 2.18 |
| 4.26 | — | — | `words` "हर देश की operational जानकारी" |
| 6.86 | — | — | `pop` open book; `fade` its label |
| 8.76 | — | — | `type` "Recueil" on the tag |

## s071
Continues: s070
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The spelling "Recuell" also appears; the publisher is the International Bureau; then the trap.
Layout: under Recueil a grey line "कहीं spelling: Recuell"; a yellow bracket from building to both publications "Publisher". Sub-shot `#trap`: Exam trap banner "परीक्षा का जाल" + line "International Bureau एक office है"; left card "International Bureau" with small `hq-building` icon, Hindi "office · दफ़्तर".
Component: exam-trap.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots [[0,'#pubs'],[7.96,'#trap']] |
| 2.04 | — | — | `fade` "Recuell" line (supporting grey) |
| 4.48 | — | — | `draw` bracket; `fade` "Publisher" |
| 6.00 | — | — | `highlight` building label |
| 7.96 | — | — | banner shown (breath held to 9.50) |
| 9.50 | — | — | `pop` left card; 11.42 `underline` "office", green tick `draw` |

## s072
Continues: s071
Section label: PART 3 · ACTS OF THE UNION
Transition: cut. Framing: wide.
Idea: The Convention is a legal document; calling it the central office is wrong.
Layout: right card "Convention" with small `treaty-scroll`, Hindi "कानूनी दस्तावेज़"; remember bar y 880–990 holds the wrong option "Convention = central office" in slate.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap frame from s071 |
| 0.58 | — | — | `pop` right card "Convention" |
| 1.84 | — | — | `fade` "कानूनी दस्तावेज़"; green tick |
| 3.74 | — | — | `fade` bar with "Convention = central office" |
| 7.30 | — | — | `strike` slate on bar text; slate cross `draw` |

## s073
Continues: no
Section label: RECAP
Transition: wipe (from right, 0.5). Framing: wide.
Idea: Recap of Part 3, first keyword: Constitution 1964.
Layout: Recap envelope x 240–1680 y 170–1000; flap "दोहराव" + title "Acts of the Union", seal "4"; four rows 150 px: Constitution / संविधान · Convention / अभिसमय · POC / डाक प्रचालन परिषद · International Bureau / अंतरराष्ट्रीय ब्यूरो (rows appear as said).
Component: recap-card (4 rows).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope + flap + title shown |
| 0.84 | — | — | `pop` seal "4" |
| 5.62 | — | — | `reveal` row 1 "Constitution / संविधान" |
| 6.78 | — | — | `pop` pill "basic Act" |
| 8.12 | — | — | pill gains "Vienna 1964" (`fade`) |
| 10.90 | — | — | `fade` "लागू 1966"; tick `draw` 11.56 |

## s074
Continues: s073
Section label: RECAP
Transition: cut. Framing: wide.
Idea: Convention binds all, Agreements only parties; POC makes Regulations; International Bureau in Bern.
Layout: rows 2–4; row 2 pill two lines "सब पर binding" / "Agreements: सिर्फ पक्षकार".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `reveal` row 2 "Convention" |
| 1.42 | — | — | `pop` pill "सब पर binding" |
| 2.18 | — | — | `fade` pill line 2 "Agreements: सिर्फ पक्षकार"; tick 4.74 |
| 5.28 | — | — | `reveal` row 3 "POC"; `pop` pill "Regulations बनाती है" 6.34; tick 6.96 |
| 7.90 | — | — | `reveal` row 4 "International Bureau" |
| 8.98 | — | — | `pop` pill "Bern · central office"; tick 10.00 |
## s075
Continues: no
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: wipe (from right, 0.5). Framing: wide
Idea: chapter opener, then many national networks become one postal territory.
Component: chapter-title — kicker "PART 4 · भाग 4", title "Single postal territory, transit और भुगतान", "भाग 4 / 9", stamp icon a small globe with envelope, value "04".
Layout: sub-shot #opener (chapter-title). Sub-shot #territory: five small sand country blobs, each with its own ink outline and a mini post-box icon, spread x 240–1680, y 300–720; a postal-red rounded border (#one) draws round all of them; term pill below at y 820–960: "Single postal territory" bold 64 px + "एकल डाक क्षेत्र" 40 px. Reciprocal line at y 900 replaced by a two-arrow ⇄ icon between blobs 2 and 3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #opener at 0; opener stamp + title already set, kicker `fade` |
| 1.42 | wide | — | shots: #territory at 1.42; blobs `pop` {stagger 0.12} on "national networks" |
| 3.14 | wide | — | `draw` #one (dur 1.0) on "single" |
| 4.16 | — | — | term pill `pop` |
| 7.82 | slow push to 1.05 | — | ⇄ arrows `draw` between blobs on "reciprocal"; arrow pair `highlight`-coloured yellow |

## s076
Continues: s075
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide (returns from 1.05 at 0–0.6)
Idea: reciprocal = equal duties to each other; countries don't merge.
Layout: territory group shrinks left (move by [-420, 0], scale kept) ; right white card x 1000–1820, y 220–620: "Reciprocal" bold 64 px + "पारस्परिक" 44 px, `balance-scale-icon` (scale 0.8) under the word, Hindi line "एक-दूसरे के प्रति बराबर ज़िम्मेदारी" 44 px. Lower card y 680–960: "देश या postal administrations मिलकर एक नहीं होते" 44 px with slate cross before "एक".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | territory group `move` by [-420,0]; right card `pop` with "Reciprocal" |
| 0.88 | — | — | balance scale `draw` |
| 3.70 | — | — | meaning line `fade`; `highlight` words "बराबर ज़िम्मेदारी" at 4.42 |
| 5.80 | — | — | lower card `slide` from down |
| 9.68 | — | — | `strike` words "मिलकर एक" (slate) ; slate cross `draw` |

## s077
Continues: s076
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: what the union creates: duty to cooperate, and no discrimination against foreign mail in transit.
Layout: territory + reciprocal cards `out` at 0.00–0.3 replaced (new group, cut composition): two green-ticked duty rows on a white card x 160–1760, y 220–760: row 1 "सहयोग की ज़िम्मेदारी" 52 px; row 2 "transit में विदेशी डाक से भेदभाव नहीं" 52 px with sub-line "Acts of the Union के अधीन" grey 40 px. At bottom y 800–960, `treaty-scroll` (scale 0.5) at x 300 with label "Constitution के provisions" 44 px.
Sub-shots: #prev (s076 composition) 0–0.44, #duties from 0.44.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #prev at 0, #duties at 0.44; card present |
| 0.44 | — | — | row 1 `fade`; tick `draw` at 1.90 |
| 3.06 | — | — | row 2 `fade`; `highlight` words "भेदभाव नहीं" at 4.96; tick `draw` 5.8 |
| 6.92 | — | — | sub-line `fade` |
| 9.30 | — | — | scroll `pop`, label `fade` 10.48 |

## s078
Continues: s077
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: in force via Eleventh Additional Protocol from 1 July 2022; then two words: Country of origin.
Layout: #protocol: scroll from s077 bottom-left grows into a gist source card (Component: quote-card) x 140–1780, y 190–640: source label "UPU Constitution · Eleventh Additional Protocol, Abidjan", Hindi gist "single postal territory, सहयोग और transit के provisions" 46 px; `round-postmark` at x 1500, y 420 lettered "1 JULY 2022". #origin from 6.12: left half key term: red stamp card x 100–860, y 220–780 "Country of origin" 84 px + "मूल देश" 52 px; right white card x 920–1820: `airmail-envelope` (0.5) dropping into a post-box icon, Hindi "जहाँ article पहली बार post हुआ" 46 px.
Component: key-term (only stamp + meaning, no chain).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #protocol at 0; card `pop`, source label `type` |
| 2.74 | — | — | postmark `stamp` on "1 July" |
| 4.86 | — | — | gist `fade` |
| 6.12 | — | — | shots: #origin at 6.12 (empty-card anchor: stamp card shown) |
| 7.40 | — | — | "Country of origin" `words`; Hindi `fade` 7.9 |
| 8.92 | — | — | meaning `fade`; envelope `move` by [0,120] into box at 10.96 |

## s079
Continues: s078
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: Country of destination; then Freedom of transit begins.
Layout: #dest: origin card shrinks to x 100–860 y 220–480 (grey); new red stamp card x 100–860, y 520–780 "Country of destination" 64 px + "गंतव्य देश" 44 px; right white card x 920–1820, y 220–780: house icon with envelope at door, Hindi "जहाँ के पते पर deliver होना है" 46 px. #fot from 4.45: key term card "Freedom of Transit" 88 px + "पारवहन की स्वतंत्रता" 52 px left; right card starts with three pins India → B → C (small route strip), B pin ringed yellow.
Component: key-term.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | origin card `move` up/shrinks; dest stamp `pop` on "Country" |
| 1.40 | — | — | house icon `draw`; meaning `fade` 2.0 |
| 4.45 | — | — | shots: #fot at 4.45; stamp card present |
| 5.05 | — | — | "Freedom of Transit" `words`; Hindi `fade` 5.6 |
| 6.85 | — | — | route strip `draw`; B pin ring `pop` on "member देश" 7.49 |

## s080
Continues: s079
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: transit country forwards others' mail by the same fastest routes and safest means it uses for its own.
Layout: term card stays left. Right card lines (Hindi 44 px, each with green tick): 1 "दूसरे member की डाक आगे भेजेगा" y 470; 2 "वही सबसे तेज़ रास्ते, जो अपनी डाक के लिए" y 590; 3 "वही सबसे सुरक्षित साधन" y 710. Route strip at top y 260–400: an envelope moves B → C.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | as s079 end |
| 1.34 | — | — | envelope `pop` at B, `move` by [260,0] on "आगे" 2.12 |
| 2.12 | — | — | line 1 `fade`; tick `draw` 2.9 |
| 5.72 | — | — | line 2 `fade`; `highlight` words "सबसे तेज़ रास्ते" 6.20 |
| 10.32 | — | — | line 3 `fade`; `highlight` words "सबसे सुरक्षित" 11.22 |

## s081
Continues: no
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: rule covers missent / misrouted too; example: a letter posted in India for Country C.
Layout: #missent: white card x 160–1760, y 220–560: two pills "missent items" and "misrouted mails" (English bold 56 px, Hindi "गलत भेजी डाक" / "गलत रास्ते गई डाक" 38 px) with green ticks. #example from 6.48: `globe-route` at translate(260 220); tags "भारत", "Country B", "Country C" 48 px; `airmail-envelope` scale 0.22 at the India pin.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #missent; card shown with title "ये नियम इन पर भी" 48 px |
| 0.74 | — | — | pill 1 `pop`; pill 2 `pop` 2.56; ticks `draw` 4.04 |
| 5.20 | — | — | shots: #example at 5.2; globe present |
| 6.48 | — | — | India pin `pulse`; tag-india `fade` |
| 7.38 | — | — | tag-c `fade`; envelope `pop` at India pin on "letter" 8.50 |

## s082
Continues: s081
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide → push to 1.12 on Country B
Idea: it passes through Country B, the transit country.
Layout: globe as s081. Label pill above pin B: "Transit country" 52 px + "पारवहन देश" 38 px (y 250–360, x 760–1160).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | globe, envelope at India |
| 0.36 | — | — | tag-b `fade`; #route-1 `draw` (dur 1.0) |
| 1.20 | — | — | envelope `move` to pin B (dur via spring soft) |
| 3.20 | {on:'#pin-b', zoom:1.12} slow | — | transit pill `pop`; `highlight` it on "country" |
| 5.32 | — | — | small operator badge (building icon) `pop` beside pin B on "operator" |

## s083
Continues: s082
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: continues 1.12 on B, back to wide by 2.4
Idea: B forwards to C; transit has two kinds; closed transit starts.
Layout: globe; at 4.69 a heading card top-right x 1320–1820, y 170–330 "Closed Transit" 52 px + "बंद पारवहन" 38 px. `mail-bag-sealed` (scale 0.45) appears at pin India, seal tag "Country C" written 28 px on tag.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {on:'#pin-b', zoom:1.12} | — | #route-2 `draw` |
| 0.38 | → wide by 2.4 (inOut) | — | envelope `move` to pin C; tag-c `pulse` 0.84 |
| 3.10 | — | — | two-kind chips "1 · बंद" "2 · खुला" `pop` top-left (x 160–700, y 170–260) |
| 4.69 | — | — | closed heading `pop`; chip 1 `highlight` |
| 6.31 | — | — | mail bag `pop` at India pin on "destination"; seal `pulse` on "dispatch" 7.96 |

## s084
Continues: s083
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: closed dispatch passes through B unopened.
Layout: same globe; bag travels; at B a small grey "sorting" table icon with a slate crossed open-hand sign appears below pin B (y 700–820); Hindi note "खोलता नहीं, बस आगे भेजता है" 44 px at y 880–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bag at India, heading shown |
| 1.37 | — | — | bag `move` to pin B on "बंद" |
| 4.95 | — | — | sorting icon `fade`, slate cross `draw` on "नहीं" 6.37 |
| 6.37 | — | — | note `fade` |
| 7.23 | — | — | bag `move` to pin C on "आगे"; seal still intact, `pulse` 8.49 |

## s085
Continues: s084
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: open transit — loose items sent to B, sorted and forwarded; term a découvert.
Layout: closed heading dims to grey and moves to top-left small. New heading top-right "Open Transit" 52 px + "खुला पारवहन" 38 px. `mail-bag-open` (0.45) at pin B; three small envelopes leave it toward C. Label card y 820–960 centred: "a découvert" bold 64 px (Inter italic) + "खुला पारवहन का प्रचलित शब्द" 38 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | open heading `pop`; closed card `move` & `color` grey |
| 1.83 | — | — | three loose envelopes `pop` {stagger .12} at India pin, `move` to pin B on "बीच" 2.62 |
| 3.38 | — | — | open bag `pop` at B |
| 5.99 | — | — | envelopes `move` (small offsets, sorting into a row) on "sort" |
| 6.77 | — | — | envelopes `move` to pin C on "आगे" |
| 10.81 | — | — | label card `pop`; `underline` "a découvert" 11.1 |

## s086
Continues: s085
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: the difference in one line, then transit can go by land, sea or air.
Layout: #diff: two-column compare x 160–1760, y 200–760: left `mail-bag-sealed` (0.8) "बंद dispatch" 52 px; right `mail-bag-open` (0.8) "खुले items" 52 px; "a découvert" chip under right. #modes from 6.05: three white tiles x 160–1760, y 300–760: lorry (from `transport-strip` #road) "ज़मीन", `ship-icon` "समुद्र", plane (`transport-strip` #air) "हवा", labels 52 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #diff at 0; both bags and headings shown ("फ़र्क एक line में" title 48 px `type`) |
| 3.00 | — | — | `highlight` "बंद dispatch" |
| 4.89 | — | — | `highlight` "खुले items" |
| 6.05 | — | — | shots: #modes at 6.05; title "बीच की सेवा" shown |
| 7.25 | — | — | land tile `pop`; sea 8.36 `pop`; air 9.55 `pop` |

## s087
Continues: s086
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: territorial and maritime transit; freedom of transit works within the Convention.
Photo: rms-mail-van-railway — small cut-out (380 wide) under land tile with caption "डाक ज़मीन से" and credit; drawn tile alone if missing.
Layout: tiles from s086; term pills under land "Territorial transit" 48 px + "स्थलीय पारवहन" 36 px, under sea "Maritime transit" + "समुद्री पारवहन". Bottom band y 860–980: "Freedom of transit · Convention की शर्तों के अंदर" 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | land tile `pulse` |
| 1.67 | — | — | territorial pill `pop`; photo `pop` 2.6 |
| 5.00 | — | — | maritime pill `pop` |
| 6.79 | — | — | bottom band `slide` from down |
| 9.31 | — | — | `highlight` words "शर्तों के अंदर" |

## s088
Continues: no
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: a country that doesn't handle infectious/radioactive substances may refuse them in open transit.
Layout: white card x 160–1760, y 200–960. Title "Open transit में मना कर सकता है" 52 px. Two item tiles x 300–860 / 1060–1620, y 340–640: biohazard-style ink drop icon "infectious substances" 48 px, radiation trefoil ink icon "radioactive substances" 48 px; slate cross on each; Hindi line y 760: "जो देश इनका लेन-देन नहीं करता" 46 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + title shown |
| 0.86 | — | — | tile 1 `pop` |
| 2.04 | — | — | tile 2 `pop` |
| 3.30 | — | — | Hindi line `fade` |
| 7.78 | — | — | slate crosses `draw` {stagger .2} on "मना" |

## s089
Continues: s088
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: it may also refuse some printed matter, small packets and M-Bags — on a condition.
Layout: card keeps title; tiles shrink to a top row (y 300–440, grey). Five pills in two rows y 520–760: "printed papers", "periodicals", "magazines" / "small packets", "M-Bags" (56 px bold). Condition strip y 820–960 sand: "शर्त:" amber + text arriving in s090.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tiles `move` up & dim (`color` grey) |
| 0.26 | — | — | pills `pop` on own words: 0.26, 1.44, 2.40, 3.36, 5.12 |
| 7.26 | — | — | condition strip `slide` from down with "शर्त:" |
| 8.60 | — | — | condition text "सामग्री उस देश के" `type` |

## s090
Continues: s089
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: condition: content fails that country's printing/circulation law; parcels too get a clear transit guarantee.
Layout: #cond: s089 screen, condition strip completes "…छपाई या प्रसार के कानून पर खरी न उतरे" 44 px. #parcel from 3.88: `parcel-box-icon` (0.9) left x 300, y 360–640; right text "Parcels के लिए भी" 56 px, green postmark-style seal "freedom of transit की guarantee" 46 px with green tick.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #cond; strip text `type` |
| 1.90 | — | — | `highlight` words "छपाई या प्रसार के कानून" |
| 3.88 | — | — | shots: #parcel at 3.88; parcel shown |
| 3.88 | — | — | "Parcels के लिए भी" `fade` |
| 7.96 | — | — | guarantee line `fade`, tick `draw` 8.54 |

## s091
Continues: no
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: a member breaking transit rules can be cut off; then money: who fixes postage.
Layout: #cut: globe-style three pins strip (India, B, C) y 300–600; pin B slate; the dotted lines to B get slate breaks; Hindi "दूसरे members postal services बंद कर सकते हैं" 46 px y 720. #money from 7.02: Component: key-term: red stamp left "Postage" 96 px + "डाक शुल्क" 52 px; rupee icon; right white card "कौन तय करता है?" then "भेजने वाला देश या उसका designated operator" 46 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #cut; strip shown, B pin `color` slate on "माने" 2.0 |
| 2.48 | — | — | slate breaks `draw` on links to B |
| 4.08 | — | — | Hindi line `fade` |
| 7.02 | — | — | shots: #money at 7.02 ("अब पैसा") |
| 8.00 | — | — | "Postage" `words`; Hindi `fade` 8.5 |
| 8.78 | — | — | answer line `fade`; `highlight` words "भेजने वाला देश" 9.56 |

## s092
Continues: s091
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: postage follows national law and Convention principles; each operator keeps what it collects.
Layout: right card adds two lines (44 px): "national कानून + Convention के सिद्धांत" y 560; sand box y 660–780 "हर operator अपना वसूला charge रखता है" with a small rupee coin dropping into a till icon. Grey footnote "(जब तक Acts कुछ और न कहें)" 34 px y 800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | as s091 end |
| 0.52 | — | — | line `fade` |
| 5.12 | — | — | footnote `fade` |
| 7.04 | — | — | sand box `pop` |
| 8.62 | — | — | coin `move` by [0,90] into till on "वसूला" |

## s093
Continues: no
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: work for each other is still paid; the three payments table, row 1 Postage.
Component: compare-table — 3 columns: "भुगतान" | "किस लिए" | "किसे"; three rows only; no source line (gist: "Convention · Art. 15, 27, 28" grey under table y 990).
Layout: #lead: Hindi line big centred "एक-दूसरे के काम का भुगतान फिर भी होता है" 56 px with two ⇄ rupee arrows. #table from 4.50: table card x 100–1820, y 180–980; header 96 px; rows 200 px each; col x centres 380 / 1000 / 1540.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #lead; line shown |
| 1.50 | — | — | arrows `draw` on "भुगतान" 2.50 |
| 4.50 | — | — | shots: #table at 4.5; header row `pop` |
| 7.80 | — | — | row 1 cell "Postage" (bold 52 px, "डाक शुल्क" 36 px) `fade`; row band yellow |
| 8.70 | — | — | "customer की सेवा" `fade` |
| 10.26 | — | — | "वसूलने वाला operator" `fade` |

## s094
Continues: s093
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: rows 2 and 3: Transit charges, Terminal dues.
Layout: same table. Row 2 "Transit Charges" + "पारवहन प्रभार" | "बीच का transport" | "transit देने वाला operator". Row 3 "Terminal Dues" + "गंतव्य प्रचालक को देय शुल्क" (32 px) | "आई international letter post की लागत" | (filled s095).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 label `fade`; yellow band moves to row 2 |
| 1.38 | — | — | "बीच का transport" `fade` |
| 3.06 | — | — | "transit देने वाला operator" `fade` |
| 5.66 | — | — | row 3 label `fade`; band to row 3 |
| 6.96 | — | — | "आई international letter post की लागत" `fade` |

## s095
Continues: s094
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: terminal dues go to the receiving designated operator, who has the right to them, with some exemptions.
Layout: row 3 third cell "receiving designated operator" 44 px. Below table (inside card, y 900–970) a note strip: "भेजने वाले operator से पाने का अधिकार · कुछ छूटों के साथ" 40 px; yellow outline round row 3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 cell 3 `fade` |
| 2.60 | — | — | yellow outline `draw` round row 3 |
| 3.50 | — | — | note strip `fade` |
| 8.34 | — | — | `highlight` words "अधिकार" |
| 9.62 | — | — | `underline` words "कुछ छूटों" |

## s096
Continues: s095
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: third-party payments for closed mails and open transit sit in a separate article; then the trap.
Component: exam-trap — banner "परीक्षा का जाल"; left card (trap, yellow border, slate) "transit का सारा काम बिना भुगतान"; right card filled in s097; remember bar in s097.
Layout: #note: table stays; note strip swaps (`swap`) to "Closed mails + open transit · third-party भुगतान → Convention का अलग article" 40 px. #trap from 8.23: trap layout per head.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #note; `swap` note strip text |
| 4.52 | — | — | `highlight` words "अलग article" |
| 7.42 | — | — | hold (one-second breath) |
| 8.23 | — | — | shots: #trap at 8.23; banner shown, triangle `pop` |
| 9.93 | — | — | left card `slide` from left |
| 11.53 | — | — | trap line "transit का सारा काम बिना भुगतान" `type` |

## s097
Continues: s096
Section label: PART 4 · TRANSIT AND PAYMENTS
Transition: cut. Framing: wide
Idea: that's wrong: freedom of transit is a duty; the work is paid by transit charges.
Layout: trap screen; right card "Freedom of transit = आगे भेजने की ज़िम्मेदारी" / "भुगतान → Transit Charges" 46 px, green tick; sand remember bar y 880–990 "ज़िम्मेदारी मुफ़्त सेवा नहीं: भुगतान transit charges से" 40 px amber.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card shown |
| 1.36 | — | — | `strike` left line (slate); slate cross `draw` on "गलत" |
| 2.38 | — | — | right card `slide` from right; line 1 `fade` |
| 7.26 | — | — | line 2 `fade`; `highlight` words "Transit Charges" 7.82; tick `draw` |
| 9.06 | — | — | remember bar `fade` (held as one-second breath to cut) |

## s098
Continues: no
Section label: RECAP
Transition: wipe (from right, 0.5). Framing: wide
Idea: Part 4 recap, row 1 Freedom of transit.
Component: recap-card — title "Part 4 · दोहराव", seal "4"; four rows (140 px): Freedom of Transit / पारवहन की स्वतंत्रता · pill "आगे भेजने की ज़िम्मेदारी"; a découvert / खुला पारवहन · pill "खुले items"; Transit Charges / पारवहन प्रभार · pill "बीच की सेवा"; Terminal Dues / गंतव्य प्रचालक को देय शुल्क · pill "आई letter post".
Layout: envelope card x 240–1680, y 170–1000; row 1 present from 0 in grey outline (term only), pills and ticks on words.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card with flap title shown; flap seal `stamp` 0.4 |
| 1.46 | — | — | four term lines `fade` {stagger .15} (grey, not yet ticked) |
| 5.58 | — | — | row 1 term `color` ink; pill `pop` on "आगे" 8.66 |
| 9.88 | — | — | row 1 tick `draw` |

## s099
Continues: s098
Section label: RECAP
Transition: cut. Framing: wide
Idea: rows 2–3: closed vs open (a découvert), transit charges.
Layout: row 2 pill shows small `mail-bag-sealed` icon "बंद dispatch" | `mail-bag-open` icon "खुले items" (two mini icons 60 px inside pill row).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | as s098 end |
| 0.00 | — | — | sealed-bag mini `pop` on "Closed"; "बंद dispatch" `fade` 1.54 |
| 4.62 | — | — | row 2 term `color` ink on "a decouvert"; open-bag mini + "खुले items" `pop` 6.06; tick `draw` 6.48 |
| 7.28 | — | — | row 3 term `color` ink; pill `pop` 8.12; tick `draw` 9.2 |

## s100
Continues: s099
Section label: RECAP
Transition: cut. Framing: wide
Idea: row 4: terminal dues for incoming letter post; whole recap holds.
Layout: same envelope; all four rows ticked at end.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 4 term `color` ink on "terminal" |
| 0.84 | — | — | pill "आई letter post" `pop` |
| 2.00 | — | — | row 4 tick `draw`; card holds to cut |
## s101
Continues: no
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: wipe (from right, 0.5). Framing: wide; slow push-in 4% on the term card.
Idea: UPU's Postal Technology Centre builds and supports systems so mail and information travel together.
Layout: sub-shot #opener 0–2.54 (Component: chapter-title: "PART 5 · भाग 5", Hindi title "Technology और postage में छूट", "भाग 5 / 9", stamp x 1300–1700 with `system-screen-icon` drawn in, value "05"). Sub-shot #ptc from 2.54: Component: key-term: left stamp card "Postal Technology Centre" white 84 px, "डाक प्रौद्योगिकी केंद्र" pale yellow 52 px, "PTC" pill under it; right white card: `system-screen-icon` (scale 0.8, x 1180 y 250) with two lines beneath: "operators के लिए systems बनाता है", "और उन्हें support करता है"; bottom yellow chip "डाक + जानकारी साथ-साथ".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #opener shown: kicker, title, stamp already in place; icon `draw` (0.8) |
| 2.54 | wide | — | shot #ptc: stamp card + term already in |
| 3.20 | wide | — | `pop` PTC pill |
| 4.18 | push to 1.04 (to 13.4) | — | `draw` monitor |
| 5.64 | — | — | `words` line 1 |
| 7.98 | — | — | `words` line 2 |
| 10.16 | — | — | `pop` chip |
| 11.64 | — | — | `highlight` "जानकारी" in chip |

## s102
Continues: no
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: the two PTC systems, IPS and IFS, side by side (split card from screen notes).
Layout: Hindi title "PTC के दो systems" y 200 (52 px, red). Two white cards y 260–990: IPS x 100–930, IFS x 990–1820, each with a `system-screen-icon` (scale 0.55) at its top, then the abbreviation 96 px bold red, full English name 48 px, then two Hindi role lines (44 px). Both card frames and monitors present at 0.00, empty.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + both empty cards with monitors shown |
| 1.82 | — | — | `pop` "IPS" |
| 3.64 | — | — | `type` "International Postal System" (cps 30) |
| 6.22 | — | — | IPS screen: `draw` small envelope icon on its screen |
| 7.44 | — | — | `words` IPS line 1 "international mail का management," |
| 7.76 | — | — | `words` IPS line 2 "processing की जानकारी," |

## s103
Continues: s102
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: IPS also does track and trace; IFS handles payment and money-order data.
Layout: as s102; IPS gets a third line; IFS fills the right card the same way.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s102's end state |
| 0.38 | — | — | `words` IPS line 3 "track and trace" (English term bold) |
| 2.46 | — | — | `pop` "IFS" |
| 4.06 | — | — | `type` "International Financial System" (cps 30) |
| 6.54 | — | — | IFS screen: `draw` rupee-note icon; `words` IFS line 1 "postal payment," |
| 7.82 | — | — | `words` IFS line 2 "international money order की" |
| 9.48 | — | — | `words` IFS line 3 "electronic जानकारी" |

## s104
Continues: s103
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide.
Idea: one-line takeaway (IPS = mail, IFS = money info), then PosTransfer as a foreign money order category.
Layout: shot #split (s103's cards) to 5.58, each card gets a yellow takeaway chip at its foot (y 900): "डाक का काम" / "पैसे की जानकारी". Shot #pos from 5.58: Component: quote-card moulded as gist card x 140–1780, y 190–900: red source label "भारत के foreign money order नियम"; centred term "PosTransfer" 96 px bold with Hindi "पोस्ट ट्रांसफ़र" 48 px; Hindi line "एक category"; sand panel "सार (gist) · आधिकारिक पाठ नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | split cards as s103 ended |
| 0.48 | — | — | `pulse` "IPS" |
| 1.04 | — | — | `pop` IPS chip "डाक का काम" |
| 3.28 | — | — | `pulse` "IFS" |
| 4.04 | — | — | `pop` IFS chip "पैसे की जानकारी" |
| 5.58 | — | — | shot #pos: card + source label in |
| 8.70 | — | — | `pop` "PosTransfer" + Hindi |
| 10.04 | — | — | `words` "एक category"; `highlight` it |

## s105
Continues: s104
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide.
Idea: PosTransfer runs over IFS or the UPU Interconnection Platform; then the new topic: exemptions depend on two things.
Layout: shot #pos (s104 card) gains, under the term, two route chips with ink arrows from "PosTransfer": "IFS" (left, x 520 y 700) and "UPU Interconnection Platform" (right, x 1240 y 700), "या" between. Shot #two from 5.78: heading "Postage में छूट" (English term bold 72 px + Hindi "डाक-शुल्क में छूट" 44 px) y 230; two white slot cards x 160–900 and 1020–1760, y 420–900, each with a red number disc 1 / 2, empty.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | PosTransfer card as s104 ended |
| 0.46 | — | — | `draw` left arrow; `pop` "IFS" chip |
| 1.42 | — | — | `fade` "या" |
| 2.02 | — | — | `draw` right arrow; `pop` "UPU Interconnection Platform" chip |
| 5.78 | — | — | shot #two: heading shown |
| 6.84 | — | — | `underline` "छूट" (only annotation) |
| 7.88 | — | — | `pop` both slot cards with discs 1, 2 (stagger 0.2) |

## s106
Continues: s105
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: exemption depends on the item and on who sends to whom; a postal worker's private letter is not free.
Layout: shot #two: slot 1 "item किस तरह का है" with small `parcel-box-icon`/envelope ink icon; slot 2 "कौन → किसको भेज रहा है" with two small person-less building icons and arrow. Lower band y 920–1000 shifts: slots end y 760; below, a `plain-envelope` (scale 0.35, x 300 y 790) with Hindi line "postal कर्मचारी की निजी चिट्ठी" and a slate chip "मुफ़्त नहीं" struck.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + slots; `words` slot 1 text |
| 0.38 | — | — | `draw` slot 1 icon |
| 1.81 | — | — | `words` slot 2 text; `draw` its arrow |
| 3.61 | — | — | `slide` envelope from left; `words` employee line |
| 7.22 | — | — | `pop` slate chip "मुफ़्त" |
| 7.62 | — | — | `strike` chip (slate); `fade` "नहीं" beside it |

## s107
Continues: no
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still (table holds 107–109 and 112).
Idea: exemption table, three situations; row 1 begins.
Layout: Component: compare-table, three columns: red header row y 180–276 "कौन भेजे" (x 100–1000) | "छूट" (x 1000–1420) | "Air surcharge" with "हवाई अधिभार" under (x 1420–1820). Three rows y 276–520 / 520–760 / 760–1000, each with a red number disc at left. Row 1 col 1: "Designated operators या उनके offices" (44 px, terms bold) + grey line "postal service की letter post".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card + header row shown, rows empty |
| 1.78 | — | — | `draw` row dividers |
| 2.52 | — | — | `pop` disc 1; `highlight` row 1 band (soft yellow) |
| 3.30 | — | — | `words` grey line "postal service की letter post" |
| 5.62 | — | — | `words` "Designated operators या उनके offices" |

## s108
Continues: s107
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: row 1 is exempt from every postal charge including air surcharge; row 2 begins.
Layout: as s107. Row 1 col 2 "सभी postal charges"; col 3 green pill "छूट" with green tick. Row 2 col 1: grey line "postal service की letter post" + "UPU bodies और restricted-union bodies".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table as s107 ended |
| 0.72 | — | — | `words` row 1 col 2 "सभी postal charges" |
| 2.64 | — | — | `pop` row 1 col 3 green "छूट" pill; `draw` green tick |
| 4.12 | — | — | `pop` disc 2; row 2 band highlight (row 1 band fades by `color` to white) |
| 5.06 | — | — | `words` row 2 grey line |
| 7.58 | — | — | `words` "UPU bodies और" |
| 9.70 | — | — | `words` "restricted-union bodies" |

## s109
Continues: s108
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: row 2: between those bodies or from them to members/operators; postage exempt, but not the air surcharge.
Layout: as s108. Row 2 col 1 gains a third grey line "→ member देश, operators, offices" (36 px). Col 2 "postage"; col 3 slate pill "छूट नहीं" with slate cross.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table as s108 ended |
| 2.08 | — | — | `words` row 2 line "→ member देश, operators, offices" |
| 8.08 | — | — | `words` row 2 col 2 "postage" |
| 9.64 | — | — | `pop` row 2 col 3 slate pill "छूट नहीं" |
| 11.24 | — | — | `draw` slate cross on it |

## s110
Continues: s109
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide.
Idea: row 3, postal service parcels, exempt in four kinds of exchange; the four lanes start.
Layout: shot #table to 5.94: row 3 col 1 "Postal service parcels" + small `parcel-box-icon` (scale 0.22); col 2 "postage". Shot #lanes from 5.94: title "Parcels: चार लेन-देन" y 200; `parcel-box-icon` (scale 0.5) at left x 120–300, y 480; four lane rows y 300 / 470 / 640 / 810 (x 380–1800), each a white pill left end, a double-headed ink arrow, white pill right end, 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table; `pop` disc 3, row 3 band |
| 1.12 | — | — | `words` "Postal service parcels"; `draw` parcel icon |
| 5.10 | — | — | `words` row 3 col 2 "postage" |
| 5.94 | — | — | shot #lanes: title + parcel icon shown |
| 6.88 | — | — | lane 1: `pop` "Designated operator" pill, `draw` arrow |
| 8.66 | — | — | `pop` lane 1 right "Designated operator" |
| 9.56 | — | — | lane 2: `pop` "Member देश / operators" pill |

## s111
Continues: s110
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still; all four lanes hold ≥ 3 s at the end.
Idea: the other three parcel lanes.
Layout: as s110 #lanes.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | lanes 1 and half of 2 as s110 ended |
| 0.56 | — | — | lane 2: `draw` arrow; `pop` "International Bureau" |
| 2.86 | — | — | lane 3: `pop` "Operator", `draw` arrow, `pop` "उसके post offices" |
| 5.88 | — | — | lane 4: `pop` "Post offices", `draw` arrow |
| 7.38 | — | — | `pop` lane 4 right "Operators" |

## s112
Continues: s111
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide.
Idea: air parcels also skip the air surcharge, except ones from the International Bureau; trap: postage exemption ≠ air surcharge exemption.
Layout: shot #table (s109's table, rows 1–3) to 7.68: row 3 col 3 green pill "air parcels: छूट" and a grey line under it "International Bureau से चले parcels को छोड़कर". Shot #trap from 7.68: Component: exam-trap: banner "परीक्षा का जाल: postage की छूट = air surcharge की छूट?"; left card (slate, struck) "हर बार air surcharge भी माफ़"; right card (green tick) "UPU bodies की letter post: postage छूट, air surcharge नहीं"; remember bar "postage छूट ≠ हर बार air surcharge छूट".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table rows 1–3, col 3 of row 3 empty |
| 1.06 | — | — | `pop` row 3 green pill "air parcels: छूट" |
| 3.52 | — | — | `words` exception line; `underline` "International Bureau" |
| 7.68 | — | — | shot #trap: banner + both empty cards |
| 9.12 | — | — | `words` banner line |
| 11.00 | — | — | `fade` left card text |
| 11.96 | — | — | `fade` right card text; `draw` green tick |
| 13.28 | — | — | `strike` left card (slate); `pop` slate cross |
| 13.72 | — | — | `reveal` remember bar (from left) |

## s113
Continues: no
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, push-in 6% toward the corner by 11.
Idea: such items carry "Service des postes" (Postal service) on the address side, top right.
Layout: `plain-envelope` big, x 260–1500, y 220–960 (scale ≈ 1.95), address side facing us. Handstamp text "SERVICE DES POSTES" (slate-ink rectangle mark, 48 px caps) in its top-right corner (anchor corner). Right of envelope x 1540–1820: Hindi meaning "= Postal service" (44 px) and grey "या ऐसा ही निशान".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope shown |
| 1.14 | — | — | `draw` handstamp frame |
| 2.46 | — | — | `stamp` "SERVICE DES POSTES" |
| 4.62 | — | — | `words` "= Postal service" |
| 6.36 | — | — | `fade` grey "या ऐसा ही निशान" |
| 8.34 | {on: '#corner', zoom 1.06} slow | — | `fade` small label "address वाली तरफ़" under envelope |
| 9.34 | — | — | `draw` hand-drawn circle round the handstamp (only annotation) |

## s114
Continues: s113
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide (camera returns from s113's push over 0–0.8).
Idea: the parcel dispatch note is marked too; source of these rules; then humanitarian relief for prisoners of war.
Layout: shot #mark to 8.19: envelope shifts left (as s113 end, camera back to 1); small dispatch-note card (white, 380×260, label "Dispatch note") at x 1420–1800, y 300 with a mini "SERVICE DES POSTES" mark; source strip y 880–990: "Convention Regulations · Art. 16-001, 16-002" grey + `round-postmark` "1 JULY 2022" at right. Shot #pow from 8.19: humanitarian card: title "मानवीय आधार पर राहत" (red, y 210); two term rows left x 140–1000: "Prisoners of war / युद्धबंदी", "Civilian internees / नज़रबंद नागरिक"; right side reserved for kg stamps (s116).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | ease back to wide by 0.8 | — | envelope with circled mark |
| 0.74 | — | — | `slide` dispatch-note card from right |
| 2.04 | — | — | `stamp` its mini mark |
| 6.00 | — | — | `reveal` source strip |
| 7.18 | — | — | `stamp` postmark "1 JULY 2022" |
| 8.19 | — | — | shot #pow: title shown |
| 10.21 | — | — | `pop` "Prisoners of war" + Hindi |
| 11.81 | — | — | `pop` "Civilian internees" + Hindi |

## s115
Continues: s114
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: postage relief both ways, also via authorised information bodies.
Layout: #pow: under the two terms, two arrow chips at y 560: "→ उन्हें भेजे items" and "← उनके भेजे items"; green chip "postage में राहत" y 470 right of title; at y 680 a chip "Authorised information bodies के ज़रिए भी".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #pow as s114 ended |
| 0.72 | — | — | `pop` green chip "postage में राहत" |
| 1.96 | — | — | `slide` chip "→ उन्हें भेजे items" (from left) |
| 4.64 | — | — | `slide` chip "← उनके भेजे items" (from right) |
| 6.22 | — | — | `pop` "Authorised information bodies के ज़रिए भी" |

## s116
Continues: s115
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: no air surcharge relief; free postage up to 5 kg, 10 kg in two cases.
Layout: #pow: left column chips stay (earlier chips fade to supporting grey at 3.4 to keep ≤ 5 strong items); slate chip "air surcharge में राहत नहीं" y 800 left. Right half x 1080–1800: `parcel-box-icon` (scale 0.7) at x 1180 y 300; two perforated red stamp tiles beside/below it: "5 kg" (white 80 px) y 620 and "10 kg" y 620 at x 1560, with Hindi under each "तक मुफ़्त" / "दो हालात में".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #pow as s115 ended |
| 1.00 | — | — | `pop` slate chip; `strike` "राहत" (slate) |
| 3.44 | — | — | `color` earlier chips → #6f6a63; `draw` parcel |
| 5.60 | — | — | `stamp` "5 kg" tile; `fade` "तक मुफ़्त" |
| 8.34 | — | — | `stamp` "10 kg" tile; `fade` "दो हालात में" |

## s117
Continues: s116
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still; holds ≥ 3 s at end.
Idea: the two cases for 10 kg.
Layout: under the 10 kg tile, two numbered Hindi lines in a soft yellow-bordered panel x 1080–1820, y 780–990: "1. सामान बाँटा न जा सके", "2. camp या representatives को, बाँटने के लिए".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | as s116 ended; `fade` panel frame |
| 0.20 | — | — | `words` line 1 |
| 2.38 | — | — | `words` line 2 (gap 0.18) |
| 6.60 | — | — | `highlight` "बाँटने के लिए" |

## s118
Continues: no
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: India's international literature for the blind service and what it carries.
Layout: Photo: braille-book-open-cutout as a paper cut-out (`url(#vs-cutout)`, tilt −1.5°) left x 120–820, y 260–780, caption "Braille" + credit beneath (drawn `braille-book-icon` if no photo). Right column x 900–1820: term "Literature for the blind" 64 px bold + "दृष्टिबाधितों के लिए साहित्य" 44 px (y 220–360); grey line "Braille या खास लिखावट में" y 420; five chips in two rows y 480–640: papers · letters · periodicals · books · plates.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo cut-out shown |
| 1.28 | — | — | `words` term + Hindi |
| 4.66 | — | — | `fade` grey "Braille या खास लिखावट में" |
| 7.48 | — | — | `pop` "papers" |
| 8.46 | — | — | `pop` "letters" |
| 9.44 | — | — | `pop` "periodicals" |
| 10.62 | — | — | `pop` "books" |
| 11.24 | — | — | `pop` "plates" |

## s119
Continues: s118
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still.
Idea: sound records only from or to a recognised blind institution; maximum 7 kg.
Layout: as s118; chips fade to grey; row y 680–780: "Sound records" bold + "सिर्फ मान्य blind institution से या उसे" (44 px). Bottom left of right column y 820–990: perforated red stamp tile "7 kg" + Hindi "अधिकतम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s118 end; `pop` "Sound records" |
| 0.80 | — | — | `color` five chips → supporting grey |
| 2.12 | — | — | `words` condition line |
| 2.56 | — | — | `highlight` "मान्य blind institution" |
| 8.80 | — | — | `stamp` "7 kg" tile; `fade` "अधिकतम" |

## s120
Continues: s119
Section label: PART 5 · TECHNOLOGY AND EXEMPTIONS
Transition: cut. Framing: wide, still (holds to the cut).
Idea: postage is free; by air, air surcharge must be paid.
Layout: as s119; right of the 7 kg tile (x 1180–1820, y 820–990) two lines: green-ticked "Postage माफ़" and "Air से: air surcharge देना होगा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s119 end state |
| 0.54 | — | — | `words` "Postage माफ़"; `draw` green tick |
| 1.66 | — | — | `words` "Air से: air surcharge देना होगा" |
| 3.56 | — | — | `highlight` "air surcharge" (soft yellow) |
## s121
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: wipe (from right, 0.5). Framing: wide
Idea: SDR = Special Drawing Right, UPU's shared accounting unit.
Layout: `#opener` chapter-title (kicker "PART 6 · भाग 6", title "SDR, CN 22 और EAD", "भाग 6 / 9", red stamp x 1300–1700 y 260–760 with a coin icon, value "06"). `#term`: key-term: red stamp card x 100–860 y 220–780 "SDR" 120 px white, "Special Drawing Right" 52 px white, "विशेष आहरण अधिकार" 48 px pale yellow; white meaning card x 920–1820: plural line, then meaning.
Component: chapter-title (as Shared); key-term (no exam pill, no chain; one yellow chip).
Sub-shots: [0, '#opener'], [1.08, '#term'].
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#opener` on screen: kicker, title, stamp already drawn |
| 1.08 | wide | — | cut to `#term`: red card in; "SDR" pop; "Special Drawing Right" words |
| 2.18 | — | — | Hindi "विशेष आहरण अधिकार" fade |
| 2.68 | — | — | meaning card fade; "बहुवचन: Special Drawing Rights" type (44 px) |
| 5.08 | — | — | `highlight` words "Rights" |
| 5.90 | — | — | line 2 "UPU की साझा accounting unit" words (48 px) |
| 8.84 | — | — | yellow chip "accounting unit · हिसाब की इकाई" pop; hold to cut |

## s122
Continues: s121
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: why: amounts not in one country's currency; Constitution: monetary unit = IMF's unit.
Layout: key-term stays in place; meaning card rows replaced below (y 520–760). Then gist card slides over: `#gist` white document card x 140–1780 y 190–900.
Component: quote-card moulded as Shared gist card: source label "UPU Constitution · Art. 8", gist "monetary unit = International Monetary Fund की accounting unit", panel "सार (gist) · आधिकारिक पाठ नहीं".
Sub-shots: [0, '#term'], [5.24, '#gist'].
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s121 term card as it ended |
| 0.34 | — | — | meaning row "ताकि रकम किसी एक देश की currency में न लिखनी पड़े" words (44 px) |
| 3.40 | — | — | `highlight` words "currency" |
| 5.24 | — | — | cut to `#gist`: card + red label "UPU Constitution · Art. 8" already in |
| 7.92 | — | — | gist line "monetary unit =" type |
| 8.84 | — | — | "International Monetary Fund की accounting unit" words |
| 10.88 | — | — | `highlight` words "accounting unit"; sand panel "सार (gist)" fade; hold |

## s123
Continues: s122
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: IMF expanded; Convention Regulations name the unit SDR; IMF created SDR in 1969.
Layout: gist card stays; second source row added in the card (y 560–760): "Convention Regulations · Art. 17-001" → "वो unit = SDR"; round-postmark at right x 1460–1720 y 560–820 "IMF · 1969".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | gist card from s122 held |
| 0.00 | — | — | "IMF" label pill under "International Monetary Fund" pop (English, bold) |
| 3.88 | — | — | divider draw; red label "Convention Regulations · Art. 17-001" fade |
| 6.86 | — | — | "वो unit =" type |
| 7.20 | — | — | big "SDR" 96 px red pop |
| 8.42 | — | — | earlier rows `color` to supporting grey |
| 10.82 | — | — | `round-postmark` "IMF · 1969" stamp at right |
| 12.36 | — | — | hold |

## s124
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: SDR is a reserve asset and a unit of account; value from a basket of five currencies.
Layout: left: two stacked white fact cards x 100–820 (y 220–480, 520–780): "international reserve asset" + Hindi "अंतरराष्ट्रीय आरक्षित संपत्ति"; "unit of account" + "हिसाब की इकाई". Right: `sdr-basket` at x 980–1780 y 360–940 (scale 1.4), coins blank; title over it "पाँच currencies की basket" y 260. Postmark "IMF · 1969" small (scale 0.6) at x 1580 y 190.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "SDR" red stamp tag at top-left (x 100–420 y 160–200 band) and postmark shown |
| 0.44 | — | — | card 1 slide up; "reserve asset" words |
| 1.64 | — | — | Hindi line fade |
| 3.40 | — | — | card 2 slide up; "unit of account" words; Hindi fade 3.90 |
| 5.76 | — | — | basket draw (0.9) |
| 6.54 | — | — | title "पाँच currencies की basket" words |
| 7.44 | — | — | `underline` words "basket"; hold |

## s125
Continues: s124
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide → push to basket
Idea: the five currencies named one by one; IMF sets the value daily.
Layout: basket stays; coin codes lettered (56 px bold): USD, EUR, CNY, JPY, GBP; names beneath the basket in a row y 900–960 (40 px): US dollar · Euro · Chinese renminbi · Japanese yen · Pound sterling. Line at bottom-left "IMF कीमत रोज़ तय करता है" in left column y 840.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s124 layout held; coin 1 "USD" pop + name "US dollar" fade |
| 1.40 | — | — | "EUR" pop + "Euro" |
| 2.34 | — | — | "CNY" pop + "Chinese renminbi" |
| 4.16 | — | — | "JPY" pop + "Japanese yen" |
| 5.70 | — | — | "GBP" pop + "Pound sterling" |
| 6.60 | — | — | postmark "IMF · 1969" `pulse` |
| 7.42 | — | — | left line "IMF कीमत रोज़ तय करता है" words; `highlight` words "रोज़" at 8.26; hold |

## s126
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: rupee equivalent is always taken with its date and purpose; SDR and rupee are two different measures.
Layout: top: white card x 140–1780 y 190–470: "₹ में बराबर रकम = तारीख़ + काम के साथ" (52 px). Bottom: `balance-scale-icon` centre x 960 y 560–960 (scale 1.3); left pan "SDR" coin (white disc, red text), right pan Photo: indian-rupee-banknotes-cutout (300 wide) over a "₹" label; caption "कीमत नापने के दो अलग पैमाने" (48 px) right of the scale x 1300–1780 y 700.
Photo: indian-rupee-banknotes-cutout, small cut-out on the right pan, credit beneath (drawn ₹ disc if missing).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top card with "₹ में बराबर रकम" already shown |
| 2.56 | — | — | "= तारीख़ + काम के साथ" words; `highlight` words "तारीख़" at 3.52, "काम" at 4.50 (one band each, swept on) |
| 6.44 | — | — | scale draw; "SDR" disc pop on left pan |
| 8.30 | — | — | rupee cut-out pop on right pan |
| 9.56 | — | — | caption "कीमत नापने के दो अलग पैमाने" words; hold |

## s127
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: postal work uses only the officially adopted equivalent or the notified tariff; then an example (only to understand).
Layout: white card x 140–1780 y 190–620: two rows with green ticks: "officially अपनाई गई बराबर रकम" / "notified tariff". Below y 680–960: sand panel "सिर्फ example · समझने के लिए" (the example card's header, arrives at 6.83).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with heading "Postal काम में लगता है:" (red, 48 px) |
| 1.28 | — | — | row 1 "officially अपनाई गई बराबर रकम" words |
| 3.22 | — | — | green tick draw row 1 |
| 4.18 | — | — | "या" grey; row 2 "notified tariff" words; tick draw at 5.40 |
| 6.83 | — | — | sand panel slide up; "सिर्फ example" label pill (yellow-bordered) pop |
| 8.09 | — | — | "समझने के लिए" fade; hold |

## s128
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: worked example: 1 SDR = ₹100 assumed → 20 × 100 = ₹2,000; rate is only for this example.
Layout: white card x 240–1680 y 190–960 with yellow-bordered pill "सिर्फ example" top-left (x 280 y 220). Georgia working lines centred, 72 px: "1 SDR = ₹100 (मान लें)" y 400; "20 SDR = 20 × 100" y 560; "= ₹2,000" y 700 (gets a yellow highlight band, not green). Bottom grey note y 860 (44 px): "असली हिसाब: official बराबर रकम से".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card and "सिर्फ example" pill already shown |
| 0.80 | — | — | "1 SDR = ₹100" type; "(मान लें)" fade 2.70 |
| 3.56 | — | — | "20 SDR" type |
| 5.32 | — | — | "= 20 × 100" type |
| 7.80 | — | — | "= ₹2,000" pop; `highlight` 8.10 |
| 9.30 | — | — | `underline` "सिर्फ example" pill |
| 11.30 | — | — | grey note "असली हिसाब: official बराबर रकम से" words; hold |

## s129
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: at the counter: an item whose electronic advance data is given needs the right UPU customs declaration.
Layout: left: `booking-counter` x 100–900 y 340–900 (scale 1.25) with `parcel-box-icon` (scale 0.7) on its ledge. Right: Photo: customs-declaration-label (paper cut-out, tilt -2°, x 1040–1780 y 220–940 — 1641×1680 keeps 740×758), caption "UPU customs declaration" + credit. Header line left y 210: "counter पर SDR का काम" (48 px).
Photo: customs-declaration-label, cut-out treatment with white border and shadow (drawn `cn23-form` with pale green band if missing).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | counter + parcel on ledge; header "counter पर SDR का काम" |
| 2.90 | — | — | small chip over parcel "electronic advance data" (white pill, 40 px) fade at 4.98 |
| 7.56 | — | — | photo slide from right |
| 8.60 | — | — | caption "सही UPU customs declaration" words |
| 9.56 | — | — | `highlight` words "customs declaration"; hold |

## s130
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: declared value ≤ 300 SDR → CN 22; above 300 SDR → CN 23 too.
Layout: table: white card x 100–1820 y 180–1000; red header y 180–276: "Declared value" | "कौन-सी form". Row 1 y 300–560: "300 SDR या कम" | CN 22 (green-tinted small label, Photo cut-out customs-declaration-label-cutout small 180 px or drawn) "CN 22". Row 2 y 590–860: "300 SDR से ज़्यादा" | `cn23-form` (scale 0.45) + "CN 23 भी".
Component: compare-table moulded to 2 columns × 2 rows, no source line.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card + header row shown |
| 1.00 | — | — | row 1 left "300 SDR" pop; "या कम" words at 2.72 |
| 4.10 | — | — | row 1 right "CN 22" pop + small label icon fade |
| 5.12 | — | — | row 2 left "300 SDR" pop; "से ज़्यादा" words 6.28 |
| 7.66 | — | — | `cn23-form` pop; "CN 23" pop |
| 8.50 | — | — | "भी" words beside it; `highlight` words "भी"; hold |

## s131
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: number line: 200 and exactly 300 are in the CN 22 zone; only above 300 is CN 23.
Layout: number line x 160–1760 at y 600 (ink, 6 px), tick labels 0 (x 160), 300 (x 1120), 450+ end arrow. Zone band under line: green #2e7d4f at 20% x 160–1120 labelled "CN 22" (64 px green) y 720; slate-tinted? (CN 23 is not wrong: use sand zone x 1120–1760) labelled "CN 23 भी" y 720. Markers (red pins with value tags above, y 440–560): 200 at x 800, 300 at x 1120.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | number line with 0 and 300 ticks drawn; title "Declared value (SDR)" y 220 |
| 0.46 | — | — | pin "200" pop at x 800 |
| 2.40 | — | — | green zone `grow` (axis x, origin left); "CN 22" fade |
| 5.20 | — | — | pin "300" pop on the 300 tick; tag "ठीक 300" |
| 6.44 | — | — | green tick draw beside "300" tag |
| 8.28 | — | — | sand zone `grow` from 1120; arrow on right |
| 10.28 | — | — | "CN 23 भी" pop; hold |

## s132
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: trap: exactly 300 and more than 300 are two different cases; then EAD = Electronic Advance Data.
Layout: exam-trap: banner y 170–320 "परीक्षा का जाल: ठीक 300 ≠ 300 से ज़्यादा"; two cards y 370–850: left "ठीक 300 SDR" → "CN 22" green tick; right (yellow border) "300 से ज़्यादा" → "CN 23 भी". Sub-shot `#ead` key-term: red card "EAD" 120 px, "Electronic Advance Data" 52 px white, Hindi "इलेक्ट्रॉनिक अग्रिम डेटा" pale yellow; right meaning card empty except heading (meaning arrives in s133).
Component: exam-trap (no remember bar; stamp numbers "300"); key-term.
Sub-shots: [0, '#trap'], [6.93, '#ead'].
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner with triangle and "परीक्षा का जाल" shown |
| 1.64 | — | — | left card slide up; "ठीक 300" words |
| 3.20 | — | — | right card slide up; "300 से ज़्यादा" words |
| 4.54 | — | — | left "CN 22" + green tick; right "CN 23 भी"; `highlight` "दो अलग हालात" line in banner (5.14) |
| 6.93 | — | — | cut `#ead`: "EAD" stamp card |
| 8.71 | — | — | "Electronic Advance Data" words; Hindi fade 10.21; hold |

## s133
Continues: s132
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: EAD sends information to destination customs and security before the goods arrive; it must match the customs declaration.
Layout: EAD red card stays left; right white card x 920–1820 y 220–780: row 1 mini route: small parcel icon left → dotted arrow → small ink building "destination customs" right; text under "सामान से पहले जानकारी"; row 2 (y 560–760): "EAD = customs declaration" with ink "=" and two small form icons.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#ead` term card from s132 |
| 0.42 | — | — | meaning card fade; "destination की customs और security" words |
| 3.42 | — | — | arrow draw from parcel to building (dur 1.0) |
| 4.78 | — | — | "सामान पहुँचने से पहले" words; `highlight` words "पहले" at 5.22 |
| 6.94 | — | — | row 2 fade: "EAD जानकारी" |
| 8.44 | — | — | "= customs declaration जैसी" words; `underline` words "जैसी ही" at 10.64; hold |

## s134
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: booking merchandise abroad: sender gives KYC or eKYC documents; the dataset is called "7 + 1".
Layout: left half: `booking-counter` x 100–820 y 340–880 (scale 1.1) with `parcel-box-icon` on the ledge; two document chips above x 180–760 y 200–300: "KYC" | "eKYC". Right: perforated red stamp card x 1000–1780 y 230–850: heading "ज़रूरी dataset" pale yellow 44 px, huge "7 + 1" white 200 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | counter, parcel; label over parcel "Merchandise" tag |
| 2.24 | — | — | grey line "book करते समय भेजने वाला देता है" (44 px) under chips area words |
| 4.52 | — | — | chip "KYC" pop |
| 5.48 | — | — | chip "eKYC" pop; "documents" fade 6.30 |
| 7.80 | — | — | stamp card slide from right; heading "ज़रूरी dataset" |
| 9.52 | — | — | "7 + 1" stamp; hold |

## s135
Continues: no
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: the eight items of the 7+1 dataset, two screens of four, in three groups.
Layout: small red stamp tag "7 + 1" top-left of content (x 100–360 y 160–240). Screen 1 `#list1` white card x 140–1780 y 270–980: group header "पहचान" (red), 4 numbered rows 150 px: 1 Consignor का नाम · 2 Consignor का पता · 3 Consignee का नाम · 4 Consignee का पता. Screen 2 `#list2` same card: headers "सामान का ब्योरा" rows 5 Packages की संख्या · 6 कुल gross weight (unit के साथ) · 7 सामान का छोटा ब्योरा; header "Identifier" row 8 Identifier (yellow band). Screen 2 holds into s136 (≥ 5 s total).
Sub-shots: [0, '#list1'], [7.72, '#list2'].
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tag "7 + 1" and card with title "आठ बातें" shown |
| 0.50 | — | — | `count` "8" in title pulse |
| 1.46 | — | — | rows 1–4 `slide` up, stagger 0.25 (all in by 2.5) |
| 4.90 | — | — | group header "पहचान" fade + bracket draw by rows 1–4 |
| 6.92 | — | — | `highlight` header "पहचान"; screen 1 held 6.3 s |
| 7.72 | — | — | cut `#list2`: rows 5–7 already in with header "सामान का ब्योरा" |
| 9.44 | — | — | row 8 "Identifier" pop; header "Identifier" fade; hold into s136 |

## s136
Continues: s135
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: consignor = sender, consignee = receiver; then: some items are exempt from EAD.
Layout: `#list2` from s135 held until 4.56 (≈ 8 s total with s135), with a small glossary strip at bottom y 870–980 (sand): "Consignor = भेजने वाला · Consignee = पाने वाला". Sub-shot `#exempt`: white card x 140–1780 y 190–980, red header "EAD से छूट" (Hindi), the list arrives in s137.
Sub-shots: [0, '#list2'], [4.56, '#exempt'].
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | screen 2 of the list held |
| 0.00 | — | — | sand strip slide up; "Consignor = भेजने वाला" words |
| 2.48 | — | — | "Consignee = पाने वाला" words |
| 4.56 | — | — | cut `#exempt`: card with header shown |
| 5.72 | — | — | header "EAD से छूट" `highlight` words "छूट" at 6.94 |
| 7.52 | — | — | five empty row rules draw (stagger 0.1); hold |

## s137
Continues: s136
Section label: PART 6 · SDR AND CN 22
Transition: cut. Framing: wide
Idea: the five EAD exemptions, each landing on its words.
Layout: `#exempt` card; five rows y 300–960 (125 px each, 46 px text), each with a small ink icon at left (envelope, postcard, printed sheet, letter, `braille-book-icon` scale 0.15): बिना duty वाले letters · Postcards · Books के अलावा printed papers · Correspondence items · Blind के लिए items.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + header + rules from s136 |
| 0.82 | — | — | row 1 "बिना duty वाले letters" words + icon pop |
| 2.50 | — | — | row 2 "Postcards" |
| 3.58 | — | — | row 3 "Books के अलावा printed papers" |
| 6.16 | — | — | row 4 "Correspondence items" |
| 8.30 | — | — | row 5 "Blind के लिए items" + braille icon pop; hold |

## s138
Continues: no
Section label: RECAP
Transition: wipe (from right, 0.5). Framing: wide
Idea: recap Parts 5–6 begins: PTC's two systems IPS (mail) and IFS (money information).
Layout: recap envelope x 240–1680 y 170–1000, flap "दोहराव" + red title "भाग 5 और 6", wax seal "5". Five rows 140 px each (y 400–1000): IPS · IFS · Service des postes · SDR · CN 22; each row English term bold + Hindi beneath, yellow pill fact right. Rows arrive on their words; ticks green.
Component: recap-card moulded to five rows.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap and title shown |
| 1.60 | — | — | wax seal "5" pop |
| 5.58 | — | — | small grey "PTC के दो systems" note above rows fade |
| 7.66 | — | — | row 1 "IPS · International Postal System" slide up; pill "डाक का" at 8.10 |
| 9.06 | — | — | tick row 1 draw (green) |
| 9.56 | — | — | row 2 "IFS · International Financial System"; pill "पैसे की जानकारी" 10.20 |
| 11.18 | — | — | tick row 2; hold |

## s139
Continues: s138
Section label: RECAP
Transition: cut. Framing: wide
Idea: postage exemption doesn't always mean air surcharge exemption; Service des postes top right.
Layout: same envelope; the note line under the flap (y 330, 44 px, replacing "PTC के दो systems" via `swap`) reads "postage की छूट ≠ हर बार air surcharge की छूट"; row 3 "Service des postes" (Hindi "Postal service") with pill "ऊपर दाएँ कोने में" and a tiny `plain-envelope` icon (scale 0.15) with a red mark in its top-right corner beside the pill.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 ticked, held |
| 0.00 | — | — | note line `swap` to "postage की छूट ≠ हर बार air surcharge की छूट" |
| 3.72 | — | — | `underline` words "हर बार" (slate) |
| 5.10 | — | — | row 3 "Service des postes" slide up |
| 6.66 | — | — | pill "ऊपर दाएँ कोने में" + envelope icon pop |
| 7.62 | — | — | tick row 3; hold |

## s140
Continues: s139
Section label: RECAP
Transition: cut. Framing: wide
Idea: SDR = IMF's accounting unit, basket of five; up to 300 SDR CN 22, above it CN 23 too.
Layout: same envelope; row 4 "SDR" with Hindi "विशेष आहरण अधिकार" and pill "IMF · 5 currencies की basket"; row 5 "CN 22" with Hindi "customs declaration" pill "300 SDR तक · ऊपर CN 23 भी".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked; note line `color` to supporting grey |
| 0.00 | — | — | row 4 "SDR" slide up |
| 1.08 | — | — | pill "IMF की accounting unit" fade |
| 2.68 | — | — | second pill "5 currencies की basket" pop beside it |
| 4.22 | — | — | tick row 4 |
| 5.02 | — | — | row 5 "CN 22" slide up; pill "300 SDR तक" |
| 7.58 | — | — | second pill "ऊपर CN 23 भी" pop |
| 9.02 | — | — | tick row 5; hold |
## s141
Continues: no
Section label: PART 7 · RESTRICTED UNIONS
Transition: wipe (from right, 0.5). Framing: wide, still.
Idea: Chapter opener, then the term Restricted Union and its purpose.
Component: chapter-title (kicker "PART 7 · भाग 7", Hindi title "Restricted Unions और APPU की शुरुआत", "भाग 7 / 9", red stamp x 1300–1700 with two linked envelopes icon, value "07"), shot `#opener`. Then Component: key-term in `#term`: left stamp "Restricted Union" / "सीमित संघ"; right white card: line 1 "UPU के दो या ज़्यादा member देशों का समूह", line 2 (two chips): "ज़्यादा करीबी postal सहयोग" · "जनता को बेहतर सुविधा".
Shots: [0, '#opener'], [1.8, '#term'].
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | opener shown complete (title, stamp) |
| 1.80 | wide | — | cut to `#term`: stamp card present, term text `fade` |
| 2.10 | — | — | Hindi "सीमित संघ" fade |
| 3.42 | — | — | meaning card `slide` up, line 1 `words` |
| 7.64 | — | — | chip 1 `pop` |
| 10.00 | — | — | chip 2 `pop` |
| 10.70 | — | — | `highlight` "बेहतर सुविधा" in chip 2 |

## s142
Continues: no
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: The source: UPU Constitution Art. 9 lets members form restricted unions and special agreements.
Component: rule-card moulded: left stamp "ARTICLE · अनुच्छेद", huge "9", "UPU Constitution" in white, "UPU संविधान" pale yellow (x 100–700, y 200–900). Right white document card x 760–1820, y 200–900: red heading "सार (gist) · आधिकारिक पाठ नहीं"; two Hindi gist lines (48 px): "member देश restricted unions बना सकते हैं" and "खास postal agreements भी कर सकते हैं"; grey reference "UPU Constitution · Art. 9". No postmark, no chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left stamp card visible with "UPU Constitution" |
| 1.98 | — | — | "9" `pop` on its word |
| 3.20 | — | — | right document card `slide` from right, heading fades |
| 4.42 | — | — | gist line 1 `words`; `highlight` "restricted unions" at 5.00 |
| 7.48 | — | — | gist line 2 `words`; `highlight` "खास postal agreements" at 8.44 |
| 9.48 | — | — | grey reference `fade` |

## s143
Continues: s142
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: Designated operators may too (if national law allows); the one condition begins.
Layout: s142's card stays; its two gist lines fade to supporting grey at 0.00. A third gist line under them; a sand condition bar x 760–1820, y 760–880 inside the card area.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s142 card as it ended; lines 1–2 `color` to #6f6a63 (0.4) |
| 0.34 | — | — | line 3 `words`: "national कानून इजाज़त दे, तो designated operators भी" |
| 2.92 | — | — | `highlight` "designated operators" |
| 6.08 | — | — | condition bar `reveal` from left: "शर्त एक है" (amber, 44 px) |
| 7.36 | — | — | bar text continues as second line `words`: "जनता के लिए UPU Acts से कम फ़ायदा …" (ends on "कम फ़ायदा") |
| 10.60 | — | — | `underline` "कम फ़ायदा" (slate) |

## s144
Continues: no
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: The condition lands (no less favourable provision), then: restricted unions may send observers to UPU meetings.
Layout: top strip x 100–1820, y 180–360: white card with slate-struck line "UPU Acts से कम फ़ायदे वाला provision" + slate cross, and green line "नहीं हो सकता ✓". Lower: left a red "Restricted Union" pill (x 140–560, y 560) with eye icon "observers" arrow → right column of four meeting cards (x 960–1780, y 440–980, each 110 px): "Congress", "Council of Administration", "Postal Operations Council", "बाकी बैठकें".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top card with the line "UPU Acts से कम फ़ायदे वाला provision" |
| 0.60 | — | — | `strike` that line (slate); slate cross `pop` |
| 1.12 | — | — | green "नहीं हो सकता" `fade` + tick `draw` |
| 1.90 | — | — | "Restricted Union" pill `pop` |
| 4.44 | — | — | label "UPU की बैठकें" over the right column `fade` |
| 5.36 | — | — | arrow `draw` with label "observers भेज सकते हैं" |
| 7.80 | — | — | card "Congress" `slide` up |
| 8.30 | — | — | "Council of Administration" `slide` up |
| 10.42 | — | — | "Postal Operations Council" `slide` up |
| 12.60 | — | — | "बाकी बैठकें" `slide` up |

## s145
Continues: s144
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut (sub-shot inside). Framing: wide.
Idea: It goes both ways (UPU sends observers too); then the APPU term.
Shots: [0, '#both'], [5.14, '#appu'].
`#both`: s144's lower layout; a second arrow back from the column to a red "UPU" pill. `#appu`: Component: key-term: left stamp "APPU" (120 px) then "Asian-Pacific Postal Union" beneath (52 px white), Hindi "एशिया-प्रशांत डाक संघ" pale yellow; right white card empty frame at first with a small `round-postmark` "BANGKOK" at its lower right (fills next scene).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s144 lower layout as it ended (top strip stays) |
| 0.54 | — | — | "UPU" pill `pop` under Restricted Union pill |
| 3.06 | — | — | return arrow `draw` (column → UPU), label "observers" `fade` |
| 5.14 | wide | — | cut to `#appu`: stamp card shows "APPU" |
| 8.72 | — | — | "Asian-Pacific Postal Union" `words` |
| 10.16 | — | — | Hindi line `fade` |

## s146
Continues: s145
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: APPU = restricted union of Asia-Pacific countries, inside the UPU frame; its purpose in its Constitution.
Layout: s145 key term; right card x 920–1820, y 220–780: line 1 "Asia और Pacific के देशों का restricted union"; below it a nested drawing: a large grey outline ring labelled "UPU" holding a smaller red ring labelled "APPU" (x 1040–1700, y 430–700); a small grey tag "APPU Constitution · Art. 1" at the card foot.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | APPU stamp card complete; right card blank |
| 0.26 | — | — | right card `fade`; line 1 `words` |
| 2.72 | — | — | `highlight` "restricted union" |
| 4.42 | — | — | big "UPU" ring `draw` + label |
| 5.78 | — | — | small "APPU" ring `pop` inside it |
| 7.56 | — | — | tag "APPU Constitution · Art. 1" `fade` |

## s147
Continues: no
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: APPU's purpose in four verbs, then the timeline is announced.
Component: quote-card moulded: white document card x 140–1780, y 190–820, red source label "APPU Constitution · Art. 1", sand panel "सार (gist) · आधिकारिक पाठ नहीं"; four gist rows (Hindi 48 px, red dot each): "postal रिश्ते बढ़ाना", "आसान करना", "बेहतर करना", "postal सेवाओं में सहयोग बढ़ाना". Below, a red title strip y 860–960 "APPU की कहानी" (preview of the timeline).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with source label and gist panel |
| 1.06 | — | — | row 1 `fade` |
| 2.72 | — | — | row 2 `fade` |
| 3.98 | — | — | row 3 `fade` |
| 5.56 | — | — | row 4 `fade`; `highlight` "सहयोग" at 6.72 |
| 8.36 | — | — | title strip "APPU की कहानी" `reveal` |
| 10.70 | — | — | small timeline icon in strip `draw` |

## s148
Continues: no
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: APPU timeline, event 1: 1961 Manila Postal Conference, 18 countries invited.
Component: timeline, moulded to five slots (x 260 / 590 / 920 / 1250 / 1580), red title "APPU की कहानी" at y 200; events: 1961 · Manila Postal Conference, 18 देश बुलाए | 1 April 1962 · Asian-Oceanic Postal Convention लागू, AOPU बना (key, yellow) | 1973 · भारत member | 1981 · Yogyakarta Congress, नाम APPU | 2002 · Headquarters Bangkok. Track fills slot by slot.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + empty cream track |
| 0.00 | — | — | year "1961" `pop` (slot 1) |
| 0.74 | — | — | track `grow` to slot 1 |
| 3.29 | — | — | card 1 `slide` up: "Manila Postal Conference" |
| 3.80 | — | — | Hindi "Philippines सरकार ने बुलाई" `fade` |
| 5.38 | — | — | chip "18 देश बुलाए" `pop` |
| 7.88 | — | — | hold |

## s149
Continues: s148
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: Event 2: Convention in force 1 April 1962, AOPU formed (the key event).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline as s148 ended; card 1 adds line "काम: Asian-Oceanic Postal Convention तैयार करना" (`fade`) |
| 3.94 | — | — | year "1962" `pop` (slot 2), track `grow` to slot 2 |
| 4.50 | — | — | card 2 (yellow, larger) `slide` up, day caps "1 APRIL" |
| 6.16 | — | — | "Convention लागू" `fade` |
| 8.38 | — | — | "Asian-Oceanic Postal Union" `words` |
| 11.20 | — | — | red pill "AOPU" `pop` |

## s150
Continues: s149
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: 1961 = preparation, 1962 = legal start; India joins 1973.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline as s149 ended |
| 0.40 | — | — | small grey tag under card 1 "तैयारी का सम्मेलन" `fade` |
| 3.54 | — | — | tag under card 2 "कानूनी शुरुआत" `fade`; `underline` it (yellow) at 4.04 |
| 6.54 | — | — | year "1973" `pop` (slot 3), track `grow` |
| 7.16 | — | — | card 3 `slide` up: "भारत member बना" |

## s151
Continues: s150
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut (sub-shot). Framing: wide.
Idea: Event 4: 1981 Yogyakarta, name APPU; HQ Bangkok, Thailand.
Shots: [0, '#tl'] (the timeline), [8.54, '#hq'].
`#hq`: Photo: appu-bangkok-office as paper cut-out (x 160–1000, y 220–900, tilt −1.5°, caption "APPU headquarters, Bangkok" + credit); fallback `hq-building` (scale 1.8) with plate "APPU". Right: `round-postmark` "BANGKOK" (x 1180–1560, y 300) and text "Bangkok, Thailand" 72 px ink + "headquarters · मुख्यालय" grey below (x 1100–1780, y 700).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline; year "1981" `pop` slot 4, track `grow` |
| 1.91 | — | — | card 4 `slide` up: "Yogyakarta Congress", grey "Indonesia" |
| 5.41 | — | — | line "नाम: APPU" `fade`, `highlight` "APPU" at 6.62 |
| 8.54 | wide | — | cut to `#hq`: photo cut-out shown |
| 10.02 | — | — | postmark `stamp` |
| 10.69 | — | — | "Bangkok, Thailand" `words`, label `fade` |

## s152
Continues: no
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut (sub-shot). Framing: wide.
Idea: Event 5 (2002, headquarters Bangkok) closes the timeline; then the AOPU/APPU trap.
Shots: [0, '#tl'], [3.43, '#trap'].
`#tl`: the full five-event timeline (as s151's first shot) plus slot 5. `#trap`: Component: exam-trap: banner "परीक्षा का जाल", trap line "AOPU और APPU दो अलग संस्थाएँ?"; left card (tricky, yellow border) "AOPU" / "1962"; right card "APPU" / "1981"; between them a red "=" sign; remember bar comes next scene.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | five-slot timeline with events 1–4; year "2002" `pop`, track `grow` to end |
| 0.39 | — | — | card 5 `slide` up: "Headquarters Bangkok" |
| 3.43 | wide | — | cut to `#trap`: banner present |
| 4.46 | — | — | trap line `fade` |
| 4.78 | — | — | card "AOPU" `slide` from left |
| 7.36 | — | — | card "APPU" `slide` from right |
| 9.24 | — | — | `underline` "दो अलग" in the trap line (yellow) |

## s153
Continues: s152
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut (sub-shot). Framing: wide.
Idea: Wrong → same union renamed; then the Arab Postal Union is introduced.
Shots: [0, '#trap'], [1.44, '#arab'].
`#trap`: remember bar "एक ही संस्था: AOPU का नाम 1981 में APPU हुआ" (amber). `#arab`: two stamp cards side by side: left white card with `round-postmark` "CAIRO" + "Arab Postal Union" 64 px bold + "Cairo, Egypt" grey (x 120–930, y 220–900); right white card x 990–1820 kept for dates (fills s154).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap as ended; `strike` trap line "दो अलग संस्थाएँ" (slate), slate cross `pop` |
| 0.46 | — | — | red "=" `pulse`; remember bar `reveal` |
| 1.44 | wide | — | cut to `#arab`: left card frame shown with heading "परीक्षा में एक और नाम" |
| 4.66 | — | — | "Arab Postal Union" `words` |
| 6.74 | — | — | postmark "CAIRO" `stamp` |
| 7.28 | — | — | "Cairo, Egypt" `fade` |

## s154
Continues: s153
Section label: PART 7 · RESTRICTED UNIONS
Transition: cut. Framing: wide.
Idea: Arab Postal Union 1955–1992; later the Arab Permanent Postal Commission (Cairo). Cairo ≠ Bangkok.
Layout: right card x 990–1820: rows "1955 · बना", "1992 · भंग", then "Arab Permanent Postal Commission" (48 px bold) + "headquarters: Cairo" grey. Bottom band y 920–1000 (sand) spanning both cards: "CAIRO → Arab Postal Union" | "BANGKOK → APPU" with a small "BANGKOK" `round-postmark` (scale 0.4).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left Arab card; right card frame; row "1955 · बना" `fade` |
| 1.52 | — | — | row "1992 · भंग" `fade` |
| 4.04 | — | — | "Arab Permanent Postal Commission" `words` |
| 6.94 | — | — | "headquarters: Cairo" `fade` |
| 8.26 | — | — | band half 1 "CAIRO → Arab Postal Union" `reveal` |
| 11.06 | — | — | band half 2 "BANGKOK → APPU" `reveal`; small BANGKOK postmark `stamp` at 11.96 |

## s155
Continues: no
Section label: PART 8 · APPU ORGANS
Transition: wipe (from right, 0.5). Framing: wide.
Idea: Opener, then all 32 APPU members in eight rows of four.
Shots: [0, '#opener'], [1.28, '#members'].
`#opener`: Component: chapter-title (kicker "PART 8 · भाग 8", "APPU की सदस्यता, organs और training", "भाग 8 / 9", stamp value "08", icon three linked figures-free circles). `#members`: left red perforated stamp card x 100–520, y 200–990: "32" 200 px white, "member countries" white, "सदस्य देश" pale yellow. Right white table card x 580–1820, y 180–1000: 8 rows × 4 columns (row 98 px, English names 40 px Inter, alternating cream/white): Afghanistan, Australia, Bangladesh, Bhutan | Brunei Darussalam, Cambodia, China, Fiji | India, Indonesia, Iran, Japan | Republic of Korea, Laos, Malaysia, Maldives | Mongolia, Myanmar, Nauru, Nepal | New Zealand, Pakistan, Papua New Guinea, Philippines | Samoa, Singapore, Solomon Islands, Sri Lanka | Thailand, Tonga, Vanuatu, Vietnam.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | opener complete |
| 1.28 | wide | — | cut to `#members`: stamp card with "32" shown |
| 2.22 | — | — | "member countries / सदस्य देश" `fade` |
| 5.08 | — | — | table card `fade`; rows `reveal` from left, `stagger: 0.35` (all eight in by ~7.9) |
| 7.36 | — | — | row "India…" gets soft yellow band (`highlight`) |

## s156
Continues: s155
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide, still (table held for reading).
Idea: "Korea" = Republic of Korea; eligibility is in the APPU Constitution.
Layout: s155 table unchanged. Under the stamp "32", a small grey note card x 110–510, y 820–980: "APPU Constitution · Art. 6".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | full table of 32 as it ended |
| 0.98 | — | — | `highlight` "Republic of Korea" cell (yellow band) |
| 2.56 | — | — | `underline` "Republic" (amber) |
| 6.75 | — | — | note card "APPU Constitution · Art. 6" `slide` up |

## s157
Continues: no
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: Who can join: a sovereign UPU member whose whole territory lies in five regions.
Component: eligibility-card moulded: left red stamp x 100–760, y 200–990: "APPU" 110 px, "सदस्यता की शर्त" pale yellow, pill "APPU Constitution · Art. 6". Right white card x 820–1820, y 200–990 titled "कौन member बन सकता है": tick row 1 "UPU का sovereign member देश"; tick row 2 "पूरा इलाका इन पाँच regions में:"; then a 5-chip area (filled in s158).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left stamp + right card with title |
| 1.02 | — | — | row 1 `fade`; `highlight` "sovereign member" at 2.06 |
| 3.34 | — | — | green tick 1 `draw` |
| 4.22 | — | — | row 2 `fade`; `underline` "पूरा इलाका" at 4.54 |
| 6.04 | — | — | five empty sand chip outlines `fade` |

## s158
Continues: s157
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: The five regions; Asia means Iran and east of it.
Layout: chips in two lines inside the right card (y 560–760): Asia · Australasia · Melanesia / Micronesia · Polynesia (English 48 px bold). Below, a sand note y 820–960: "यहाँ Asia = Iran और उसके पूरब के देश".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card as s157; chip "Asia" `pop` |
| 0.94 | — | — | "Australasia" `pop` |
| 2.42 | — | — | "Melanesia" `pop` |
| 3.94 | — | — | "Micronesia" `pop` |
| 5.44 | — | — | "Polynesia" `pop`; green tick 2 `draw` at 6.0 |
| 6.98 | — | — | chip "Asia" `pulse`; note `reveal` |
| 8.24 | — | — | `highlight` "Iran और उसके पूरब" |

## s159
Continues: no
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: Membership is decided by the union's list, not by how Asian a country looks.
Layout: myth-fact feel without labels: top white card x 140–1780, y 200–520: slate line "देश Asian लगता है / Pacific के पास है" with slate cross; bottom sand card y 580–960: "membership = union की list" 64 px with a small drawn list sheet icon (ink lines) at right and green round tick.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bottom sand card frame with list icon shown |
| 0.30 | — | — | "membership = union की list" `words` |
| 2.40 | — | — | `highlight` "union की list"; green tick `draw` |
| 3.42 | — | — | top card `fade`, line "देश Asian लगता है" `words` |
| 5.56 | — | — | "/ Pacific के पास है" `fade` |
| 7.88 | — | — | `strike` the top line (slate); slate cross `pop` at 9.52 |

## s160
Continues: no
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: Two groups: members of both unions vs UPU only; trap: Australia is in both.
Layout: two white cards: left x 100–930, y 200–990, green border, heading "दोनों unions" with small BERN + BANGKOK postmarks (scale 0.3); nine names in two columns (44 px): India, Australia, Japan, New Zealand, Singapore, Pakistan, Bangladesh, Bhutan, Thailand. Right x 990–1820, slate border, heading "सिर्फ UPU" + BERN postmark; seven names: Germany, France, Italy, Norway, Russia, Israel, Morocco.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both card frames with their headings |
| 1.98 | — | — | left names `fade` `stagger: 0.12` |
| 4.48 | — | — | right names `fade` `stagger: 0.12` |
| 6.94 | — | — | small red tag "परीक्षा का जाल" `pop` top centre (x 960, y 175) |
| 8.38 | — | — | `highlight` "Australia" (left) + green tick `draw` |
| 10.00 | — | — | `underline` "Germany" (slate) |

## s161
Continues: s160
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: Germany, Russia, Israel not in APPU; Afghanistan, Pakistan, Bhutan, Bangladesh all are.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | as s160 ended; slate cross `pop` beside "Germany" |
| 0.00 | — | — | `underline` "Russia" (slate) + cross |
| 1.14 | — | — | `underline` "Israel" (slate) + cross |
| 2.02 | — | — | label under right card "APPU में नहीं" `fade` (slate) |
| 3.72 | — | — | Afghanistan: a green pill "Afghanistan" `pop` added to the left card's foot (only APPU list has it; sits under the left card, labelled "APPU member") |
| 4.68 | — | — | `highlight` "Pakistan" |
| 5.48 | — | — | `highlight` "Bhutan" |
| 6.30 | — | — | `highlight` "Bangladesh" |
| 7.20 | — | — | green ring `draw` around the four (one annotation) with "चारों member" |

## s162
Continues: no
Section label: PART 8 · APPU ORGANS
Transition: cut (sub-shot). Framing: wide.
Idea: None of the four is a non-member; then APPU's three organs.
Shots: [0, '#four'], [4.30, '#organs'].
`#four`: four green-bordered pills in a row (x 140–1780, y 420): Afghanistan · Pakistan · Bhutan · Bangladesh, each with a green tick; line below "इनमें कोई non-member नहीं" 56 px. `#organs`: Component: compare-table moulded: columns "organ" | "काम" | "बैठक / रचना"; three rows Congress / Executive Council / Bureau (English bold 52 px with Hindi beneath: "कांग्रेस", "कार्यकारी परिषद", "ब्यूरो"); only the first column visible now.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four pills with ticks shown |
| 1.88 | — | — | line "इनमें कोई non-member नहीं" `words` |
| 4.30 | wide | — | cut to `#organs`: table header + title "APPU के तीन organs" |
| 7.50 | — | — | row 1 label "Congress" `fade` |
| 8.46 | — | — | row 2 label "Executive Council" `fade` |
| 10.16 | — | — | row 3 label "Bureau" `fade` |

## s163
Continues: s162
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: Congress: the highest organ, members' representatives, meets within 2 years after each UPC.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | organs table; row 1 band soft yellow |
| 0.42 | — | — | row 1 col 2 "सबसे ऊँचा organ" `fade` |
| 2.48 | — | — | col 2 second line "member देशों के प्रतिनिधि" `fade` |
| 5.82 | — | — | col 3 "हर UPC के बाद" `fade` |
| 8.92 | — | — | col 3 second line "2 साल के अंदर" `fade`; `highlight` "2 साल" |

## s164
Continues: s163
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: Executive Council: continuity between Congresses, all members, usually once a year.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 band clears (`color` to white), row 2 band yellow |
| 1.12 | — | — | row 2 col 2 "Congress के बीच निरंतरता" `fade` |
| 5.04 | — | — | col 3 "सभी members" `fade` |
| 7.28 | — | — | col 3 second line "साल में 1 बार" `fade`; `highlight` "1 बार" at 9.18 |

## s165
Continues: s164
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: …unless the majority decides otherwise; Bureau: liaison, information, enquiries, training.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table as ended |
| 0.60 | — | — | small grey note under "साल में 1 बार": "(बहुमत और तय न करे)" `fade` |
| 3.10 | — | — | row 2 band clears; row 3 band yellow |
| 3.90 | — | — | row 3 col 2 "liaison" `fade` |
| 5.06 | — | — | "· जानकारी" `fade` |
| 6.16 | — | — | "· पूछताछ" `fade` |
| 7.52 | — | — | "· training" `fade` |

## s166
Continues: s165
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: Bureau's two sections; the training section is the Asian-Pacific Postal College.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table; row 3 col 3 empty |
| 1.58 | — | — | row 3 col 3 chip "Administrative section" `pop` |
| 3.72 | — | — | chip "Training section" `pop` |
| 4.92 | — | — | `highlight` "Training section" |
| 7.00 | — | — | under it "Asian-Pacific Postal College" `words` (40 px bold) |

## s167
Continues: no
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: APPC as a key term: training and advice for the region; Bureau under the Executive Council's general supervision.
Component: key-term: left stamp "APPC" 120 px, "Asian-Pacific Postal College" white, Hindi "एशिया-प्रशांत डाक महाविद्यालय" pale yellow (x 100–860, y 220–780). Right white card x 920–1820, y 220–780: "region में postal सेवाएँ सुधारने के लिए training और सलाह". Bottom strip y 830–990, full width: small `hq-building` (plate "Bureau") ← arrow "आम देखरेख" ← pill "Executive Council".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp card with "APPC" |
| 0.56 | — | — | full name + Hindi `fade` |
| 2.26 | — | — | right card `slide`; line `words` |
| 4.94 | — | — | `highlight` "training और सलाह" |
| 7.26 | — | — | bottom strip building `draw` |
| 7.62 | — | — | "Executive Council" pill `pop`; arrow `draw` at 9.36 with "आम देखरेख" |

## s168
Continues: no
Section label: PART 8 · APPU ORGANS
Transition: cut (sub-shot). Framing: wide.
Idea: The training section is run by its Governing Board; the top post is Secretary-General.
Shots: [0, '#board'], [4.30, '#sg'].
`#board`: white card x 300–1620, y 300–800: chip "Training section (APPC)" ← arrow ← red pill "Governing Board" with "चलाता है". `#sg`: Component: profile-card moulded (no person, no photo): left red stamp x 100–760 with a simple ink badge icon (star on a pin) and "सबसे ऊँचा पद"; right white card x 820–1820: label "APPU", name "Secretary-General" 72 px, Hindi "महासचिव" red; three fact strips (filled s169).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#board` card with "Training section (APPC)" chip |
| 2.18 | — | — | "Governing Board" pill `pop`, arrow `draw` |
| 4.30 | wide | — | cut to `#sg`: stamp card shown |
| 5.74 | — | — | "सबसे ऊँचा पद" `fade` |
| 7.80 | — | — | "Secretary-General" `words`; "महासचिव" `fade` at 8.6 |

## s169
Continues: s168
Section label: PART 8 · APPU ORGANS
Transition: cut (sub-shot). Framing: wide.
Idea: Elected by Congress, 4 years, max 2 terms; then official language: APPU English.
Shots: [0, '#sg'], [5.37, '#lang'].
`#lang`: two cards side by side: left (UPU, x 140–930, y 260–900, white): BERN postmark, "UPU", language slot empty; right (APPU, x 990–1780): BANGKOK postmark, "APPU", language "English" 96 px. Title "official language · आधिकारिक भाषा" at y 200.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#sg` as ended; strip 1 "Congress चुनती है" `fade` |
| 1.32 | — | — | strip 2 "4 साल" `fade`; `highlight` "4" |
| 3.78 | — | — | strip 3 "अधिकतम 2 terms" `fade`; `highlight` "2 terms" |
| 5.37 | wide | — | cut to `#lang`: title + both card frames with names and postmarks |
| 10.45 | — | — | right card "English" `pop` |

## s170
Continues: s169
Section label: PART 8 · APPU ORGANS
Transition: cut. Framing: wide.
Idea: UPU's official language: French.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | language cards as ended, "English" on the right |
| 2.08 | — | — | left card "French" `pop` (96 px) |

## s171
Continues: no
Section label: RECAP
Transition: wipe (from right, 0.5). Framing: wide.
Idea: Recap of Parts 7–8: row 1, restricted union rule.
Component: recap-card moulded: envelope x 240–1680, y 170–1000, flap "दोहराव", red title "Part 7 और 8", wax seal "5". Five rows (140 px): Restricted Union (सीमित संघ) · pill "UPU से कम फ़ायदा नहीं" | AOPU → APPU (एशिया-प्रशांत डाक संघ) · pill "1962 · भारत 1973 · Bangkok" | 32 members (सदस्य) | 3 organs (तीन अंग) · pill "Congress · Executive Council · Bureau" | APPC (एशिया-प्रशांत डाक महाविद्यालय) · pill "Secretary-General: 4 साल, 2 terms". Rows appear on their words.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card with flap, title, seal |
| 5.32 | — | — | row 1 "Restricted Union / सीमित संघ" `fade` |
| 8.20 | — | — | pill "UPU से कम फ़ायदा नहीं" `pop` |
| 10.80 | — | — | green tick row 1 `draw` |

## s172
Continues: s171
Section label: RECAP
Transition: cut. Framing: wide.
Idea: Rows 2–4: AOPU → APPU 1962, India 1973, Bangkok; 32 members; three organs.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | recap as ended (row 1 ticked); row 2 "AOPU → APPU" `fade` |
| 2.20 | — | — | row 2 pill `pop` "1962" segment |
| 4.52 | — | — | pill text extends "· भारत 1973" (`fade`) |
| 6.88 | — | — | "· Bangkok" `fade`; tick row 2 `draw` at 7.4 |
| 8.00 | — | — | row 3 "32 members / सदस्य" `fade`; tick `draw` at 8.6 |
| 8.98 | — | — | row 4 "3 organs / तीन अंग" `fade` |
| 10.70 | — | — | row 4 pill "Congress · Executive Council · Bureau" `pop` |
| 13.20 | — | — | tick row 4 `draw` |

## s173
Continues: s172
Section label: RECAP
Transition: cut. Framing: wide.
Idea: Row 5: APPC is the Bureau's training section; Secretary-General 4 years, max 2 terms.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | recap as ended; row 5 "APPC" `fade` |
| 1.30 | — | — | Hindi under it "Bureau का training section" `fade` |
| 3.38 | — | — | pill "Secretary-General: 4 साल, 2 terms" `pop` |
| 7.30 | — | — | tick row 5 `draw`; seal `pulse` |
## s174
Continues: no
Section label: PART 9 · APPU SERVICES
Transition: wipe (from right, 0.5). Framing: wide, still.
Idea: APPU's legal papers — Constitution is the basic Act, General Regulations bind all members.
Layout: `#opener` = chapter opener (PART 9 · भाग 9, "APPU की सेवा व्यवस्थाएँ, और दोनों unions आमने-सामने", भाग 9 / 9, stamp "09" with `treaty-scroll` icon). `#acts`: red title "APPU के कानूनी दस्तावेज़" y 210; three stacked white document rows x 140–1780 (y 290–470, 500–680, 710–890), each with a small `treaty-scroll` (scale 0.4) at left x 200, English name bold 60 px, Hindi line 44 px at x 520.
Component: chapter-title (opener only).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#opener` shown: kicker, title, stamp already in; `draw` underline 0.3 |
| 2.20 | wide | — | shot `#acts`; `fade` title; `slide` row 1 up: "Constitution" / "basic Act · बुनियादी Act" |
| 3.28 | — | — | `stamp` small red pill "basic Act" on row 1 |
| 4.60 | — | — | `slide` row 2: "General Regulations" / "सभी members पर binding" |
| 7.36 | — | — | `highlight` words 'binding' |
| 8.84 | — | — | row 2 gets grey line `fade`: "Union का काम · members के बीच international postal रिश्ते" (40 px) |

## s175
Continues: s174
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: When the Permanent General Regulations were adopted and came into force.
Layout: rows 1–2 stay; row 3 slot (y 710–890) holds a sand panel: "Permanent General Regulations" bold 52 px left; right two date pills: "Singapore · 12 Sep 1995" (अपनाए गए) and "लागू · 1 July 1997"; `round-postmark` "1 JULY 1997" at x 1600, y 800 scale 0.55.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 as s174 ended; `highlight` row 2 name 'General Regulations' |
| 0.66 | — | — | `slide` sand panel up into row 3 slot with "Permanent General Regulations" |
| 2.04 | — | — | `pop` pill "Singapore" |
| 3.06 | — | — | `type` "12 Sep 1995" in pill + Hindi "अपनाए गए" `fade` at 5.68 |
| 7.20 | — | — | `pop` pill "1 July 1997" + "लागू" |
| 9.46 | — | — | `stamp` postmark "1 JULY 1997" |

## s176
Continues: s175
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: The three legal documents of APPU, as one list.
Layout: sub-shot `#three`: same title; three white cards side by side x 140–640 / 710–1210 / 1280–1780, y 300–860, each a `treaty-scroll` (scale 0.7) on top, name bold 52 px, Hindi 40 px beneath: Constitution / संविधान · General Regulations / सामान्य विनियम · Additional Protocols / अतिरिक्त प्रोटोकॉल; green tick under each.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s175 layout holds (rows + dates) |
| 1.74 | — | — | shot `#three`: title "APPU के कानूनी दस्तावेज़" and card 1 shown (no tick yet) |
| 3.66 | — | — | `draw` green tick card 1 |
| 4.82 | — | — | `pop` card 2; `draw` tick 5.32 |
| 7.24 | — | — | `pop` card 3; `draw` tick 7.62 |

## s177
Continues: no
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Free transit between APPU members by land, river and sea.
Layout: red title "region के अंदर transit" y 210; key line card x 140–1780, y 270–420: "General Regulations: members के बीच **मुफ़्त transit**" 52 px. Below on one ground line y 820: lorry/train from `transport-strip` (road + rail parts, x 180–900), a river boat = `ship-icon` scale 0.6 at x 1000–1230, `ship-icon` scale 0.9 at x 1350–1700; labels beneath y 900: "ज़मीन", "नदी", "समुद्र" (48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title shown; key-line card `fade` with "General Regulations" |
| 3.76 | — | — | `type` rest of line; 4.68 `highlight` words 'मुफ़्त transit' |
| 7.15 | — | — | `draw` road/rail icons + label "ज़मीन" |
| 8.13 | — | — | `draw` river boat + "नदी" |
| 9.28 | — | — | `draw` ship + "समुद्र" |
| 10.76 | — | — | `fade` "territorial" English 40 px under "ज़मीन" |

## s178
Continues: s177
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Who can't give free transit may charge — possibly less than the Convention charge.
Layout: s177 picture holds; English terms "river", "maritime" fade under "नदी", "समुद्र". A sand note card slides into y 430–620, x 300–1620: "मुफ़्त transit न दे सके → charge ले सकता है" (48 px); a second line "Universal Postal Convention वाले charge से कम भी" (44 px, 'कम' amber).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` "river" under नदी |
| 0.85 | — | — | `fade` "maritime" under समुद्र |
| 2.20 | — | — | `slide` note card up with line 1 |
| 5.20 | — | — | `highlight` words 'charge ले सकता है' |
| 7.64 | — | — | `fade` line 2 |
| 10.31 | — | — | `highlight` words 'कम' |

## s179
Continues: s178
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Air carriage is not free; APPU uses UPU's meaning of letter post items.
Layout: sub-shot `#air` (s178's picture until then): the plane from `transport-strip` (air part, x 260–700, y 360–680) with slate cross, Hindi "हवाई ढुलाई मुफ़्त नहीं" 56 px slate at x 780. Then sub-shot `#def`: two cards: left "APPU" red card x 140–860, right "UPU" white card x 1060–1780, y 380–780; between them an ink arrow ←; above "Letter post items का मतलब" title; under APPU card "वही परिभाषा" in green.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s178 layout holds |
| 1.30 | — | — | shot `#air`: plane shown |
| 3.72 | — | — | `type` "हवाई ढुलाई" line |
| 4.70 | — | — | `draw` slate cross on plane; `strike` words 'मुफ़्त' |
| 5.99 | — | — | shot `#def`: title `fade` |
| 8.09 | — | — | `pop` APPU card |
| 10.17 | — | — | `pop` UPU card; `draw` arrow UPU→APPU 11.13; `fade` "वही परिभाषा" 11.83 |

## s180
Continues: s179
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Which rules govern APPU letter-post exchange, and where UPU Acts fill the gaps.
Layout: sub-shot `#rules`: title "Letter post का लेन-देन" y 210; two white stacked cards x 240–1680: y 290–450 "General Regulations" / सामान्य विनियम, y 480–640 "Executive Council के international service नियम"; ink arrow down; sand card y 720–900 "जो इनमें नहीं → UPU Acts लागू" (52 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `#def` cards hold (APPU ← UPU) |
| 1.36 | — | — | shot `#rules`: title shown |
| 2.08 | — | — | `slide` card 1 |
| 3.82 | — | — | `slide` card 2 |
| 7.76 | — | — | `draw` arrow; `fade` sand card first half "जो इनमें नहीं" |
| 10.22 | — | — | `fade` "→ UPU Acts लागू"; `highlight` words 'UPU Acts' 10.98 |

## s181
Continues: no
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: APPU sits inside the UPU framework; it doesn't replace it.
Layout: a large red-outlined frame x 140–1780, y 220–960 labelled "UPU का ढाँचा" (red tab top-left); inside at left a smaller filled red card "APPU" x 220–760, y 330–620 with "membership" white; right column inside frame: two white chips x 900–1700: y 360–500 "Convention के parcel provisions", y 560–700 "बाकी सेवाओं के agreements".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `draw` UPU frame; tab shown |
| 0.90 | — | — | `pop` APPU card inside frame |
| 3.54 | — | — | `fade` Hindi under APPU card "जगह नहीं लेती" 44 px |
| 4.82 | — | — | `slide` chip 1 from right |
| 7.40 | — | — | `slide` chip 2 from right |

## s182
Continues: s181
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Reduced rates for surface letters and postcards, between domestic and 85% of international.
Layout: frame holds until 3.65; then sub-shot `#rates`: red title "कम दरें" y 210; white card x 140–1780, y 270–520: "Surface letters और postcards" bold 60 px + Hindi "surface से भेजे letters, postcards" 44 px; below, a horizontal ink scale y 700 from x 240 to 1680: left mark "domestic दर" (grey), right mark "international दर का 85%" (amber); a soft yellow band grows between them = allowed range.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s181 frame + chips; 1.02 `highlight` frame tab 'UPU' |
| 3.65 | — | — | shot `#rates`: title shown |
| 4.67 | — | — | `slide` card with "Surface letters" |
| 6.95 | — | — | `fade` "और postcards" + Hindi line |
| 9.73 | — | — | `draw` scale line |
| 10.47 | — | — | `pop` left mark "domestic दर" |
| 13.07 | — | — | `pop` right mark "85%"; `grow` yellow band from left 13.3 |

## s183
Continues: s182
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Special cases extend it; the key word is "may" — a permission.
Layout: s182 card + scale stay; sand chip x 240–1680, y 790–880 "खास हालात में: दूसरी letter post categories, airmail भी" 44 px; a white document strip y 900–990 in Georgia: rates "**may** be…" with Hindi "हो सकती हैं"; the "may" on a yellow band.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | scale + band held |
| 0.30 | — | — | `pulse` yellow band |
| 1.54 | — | — | `fade` sand chip "खास हालात में:" |
| 2.88 | — | — | `type` "दूसरी letter post categories" ; 5.32 "airmail भी" |
| 7.06 | — | — | `fade` Georgia strip |
| 7.80 | — | — | `highlight` words 'may' (#f2b705) |
| 9.30 | — | — | `fade` "हो सकती हैं"; `underline` it |

## s184
Continues: s183
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: A permission, not an automatic counter discount.
Layout: sub-shot `#counter`: `booking-counter` scale 1.4 at x 300–1200, y 260–850; right card x 1280–1800, y 300–760: "इजाज़त ✓" green pill, then "अपने-आप discount" slate. Sub-shot `#india` at 8.06: title "भारत में booking की दर" y 220 (anchors s185).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s183 card held |
| 1.44 | — | — | shot `#counter`: counter shown; `pop` green pill "इजाज़त" |
| 3.02 | — | — | `pulse` counter opening |
| 5.83 | — | — | `type` "अपने-आप discount" (slate) |
| 6.44 | — | — | `strike` it; `draw` slate cross |
| 8.06 | — | — | shot `#india`: title shown with `booking-counter` small at left (scale 0.8, x 140–650, y 330–870) |

## s185
Continues: s184
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: In India: air adds a surcharge; real booking uses the notified Indian rate.
Layout: `#india` layout: title; small counter left replaced at 0 by Photo: post-office-counter-scale (cut-out, white border, tilt −1.5°, x 140–720, y 320–760, caption "post office counter"). Right: two white rows x 800–1780: y 330–520 "Air → notified दर + surcharge" ; y 580–800 "असली booking: destination + product की notified Indian दर"; 'surcharge' and 'notified Indian दर' highlighted.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title held; photo `fade` (drawn counter if no photo) |
| 1.38 | — | — | `slide` row 1 "Air से" |
| 4.42 | — | — | `highlight` words 'surcharge' |
| 6.26 | — | — | `slide` row 2 |
| 9.34 | — | — | `highlight` words 'notified Indian दर' |

## s186
Continues: s185
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Special arrangements with Bhutan, Bangladesh, Nepal — but no single common rate.
Layout: sub-shot `#neighbours`: three white pills x 180–700 / 700–1220 / 1220–1740 at y 300–440 with names 72 px bold; beneath a sand card y 520–700 "खास व्यवस्थाएँ · बेहतर शर्तें" 52 px; slate line y 780–880 "तीनों के लिए एक ही दर" struck.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot `#neighbours`; `pop` "Bhutan" |
| 1.02 | — | — | `pop` "Bangladesh" |
| 2.16 | — | — | `pop` "Nepal" |
| 3.10 | — | — | `fade` sand card "खास व्यवस्थाएँ" |
| 6.22 | — | — | `fade` "· बेहतर शर्तें" |
| 8.56 | — | — | `type` slate line |
| 10.64 | — | — | `strike` it; `draw` slate cross |

## s187
Continues: s186
Section label: PART 9 · APPU SERVICES
Transition: cut. Framing: wide.
Idea: Booking uses the rate of that product and destination; then the head-to-head table opens.
Layout: s186 screen gets a green-edged bar y 900–990 "Booking = उस product और destination की लागू दर" 48 px. At 4.66 sub-shot `#table`: compare-table header only (see s188).
Component: compare-table (header row: blank | UPU | APPU; UPU column left with `round-postmark` "BERN" mini, APPU right with "BANGKOK").
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s186 held; `slide` green bar up |
| 2.74 | — | — | `highlight` words 'लागू दर' |
| 4.66 | — | — | shot `#table`: title "दोनों unions आमने-सामने" `fade` |
| 5.36 | — | — | `reveal` table card + red header "UPU · विश्व डाक संघ" left / "APPU · एशिया-प्रशांत डाक संघ" right |
| 6.46 | — | — | `stamp` mini postmarks BERN, BANGKOK on header |

## s188
Continues: s187
Section label: UPU VS APPU
Transition: cut. Framing: wide.
Idea: UPU vs APPU, row by row (years only).
Layout: table card x 100–1820, y 180–900: header y 180–270; six rows of 105 px (y 270–900): label column x 100–600 (Hindi/English 44 px), UPU column centre 960, APPU column centre 1500, values 56 px bold. Rows: दायरा | दुनिया भर | region · शुरुआत | 1874 | 1962 · Headquarters | Bern | Bangkok (2002 से) · भारत | 1876 | 1973 · Members | 192 | 32 · Official language | French | English. Active row on a soft yellow band.
Component: compare-table, six rows, three columns.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | header held; row 1 `fade` label "दायरा" + UPU "दुनिया भर" |
| 2.10 | — | — | row 2 "शुरुआत" + UPU `pop` "1874" |
| 4.24 | — | — | row 3 "Headquarters" + UPU "Bern" |
| 5.36 | — | — | row 4 "भारत member" + UPU "1876" |
| 8.12 | — | — | `highlight` APPU column header |
| 8.98 | — | — | APPU "region" `pop` (row 1) |
| 11.20 | — | — | APPU "1962" `pop` (row 2) |

## s189
Continues: s188
Section label: UPU VS APPU
Transition: cut. Framing: wide.
Idea: The rest of the table, plus what both share: SDR.
Layout: as s188; sand band y 915–995 under the table: "SDR · विशेष आहरण अधिकार — साझा accounting unit" 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | APPU row 4 `pop` "1973" |
| 2.28 | — | — | APPU row 3 `pop` "Bangkok (2002 से)" |
| 4.04 | — | — | row 5 label "Members" `fade` |
| 5.04 | — | — | UPU `pop` "192" |
| 6.38 | — | — | APPU `pop` "32"; row 6 "Official language · French | English" `fade` 6.9 |
| 7.28 | — | — | `slide` sand band up "SDR" |
| 9.10 | — | — | `highlight` words 'accounting unit' |

## s190
Continues: s189
Section label: UPU VS APPU
Transition: cut. Framing: wide.
Idea: Two payments to keep apart: terminal dues and transit charges.
Layout: full table held (all six rows readable, 12+ s total). Sand band swaps text: left half "Terminal Dues → आई letter post", right half "Transit Charges → बीच की सेवा" (each 40 px, English bold).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table + SDR band held; `swap` band text #sdr-line to #dues-line ("Terminal Dues → आई letter post") |
| 1.60 | — | — | `highlight` words 'आई letter post' |
| 3.20 | — | — | `fade` right half "Transit Charges → बीच की सेवा" |
| 4.30 | — | — | `highlight` words 'बीच की सेवा' |

## s191
Continues: no
Section label: KEY POINTS
Transition: wipe (from right, 0.5). Framing: wide.
Idea: Key point 1 — UPU.
Layout: stamp card 1 (key-points layout): red perforated card x 140–1780, y 190–990; white number disc "1" top-left; heading "पहली बात · UPU" white 60 px; inner white panel x 200–1720, y 330–950 holding up to five fact lines (52 px, 110 px apart), each with a green tick at left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title strip "याद रखने वाली बातें" (red 64 px, y 560) shown alone on cream |
| 2.88 | — | — | `pop` card 1 (title strip `out` as card arrives) with disc + heading |
| 5.00 | — | — | line 1 `fade`: "1874 · Treaty of Bern से बना" |
| 5.92 | — | — | `highlight` words '1874' |
| 8.26 | — | — | `draw` green tick line 1 |

## s192
Continues: s191
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 1 builds: India joins; World Post Day.
Layout: as s191; lines 2–3; small `day-calendar` (scale 0.45, "9 OCT") at right end of line 3, x 1560.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 2 `fade`: "भारत जुड़ा · 1876" |
| 2.06 | — | — | `draw` tick line 2 |
| 2.80 | — | — | line 3 `fade`: "World Post Day = स्थापना वाला दिन" |
| 5.10 | — | — | `pop` calendar "9 OCT" |
| 6.64 | — | — | line 4 `fade`: "घोषणा · 1969 · Tokyo" |
| 8.66 | — | — | `draw` ticks lines 3–4 |

## s193
Continues: s192
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 1 closes (Bern, 192); card 2 "भारत के नियम" opens.
Layout: card 1 line 5 "Headquarters Bern, Switzerland · 192 members". Sub-shot `#card2` at 5.11: same stamp card style, disc "2", heading "दूसरी बात · भारत के नियम".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 5 `fade` "Headquarters Bern, Switzerland" |
| 3.34 | — | — | `fade` "· 192 members"; `draw` tick 3.9 |
| 5.11 | — | — | shot `#card2`: card + disc + heading |
| 7.69 | — | — | line 1 `fade`: "Act → Central Government rules बनाती है" |

## s194
Continues: s193
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 2 builds: regulations by DG; UPU term ≠ Indian product; destination rules.
Layout: card 2 lines 2–4 (52 px, 120 px apart).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `draw` tick line 1 |
| 0.26 | — | — | line 2 `fade`: "Regulations → Director General" ; tick 2.44 |
| 3.44 | — | — | line 3 `fade`: "UPU शब्दावली में नाम ≠ भारत का product" |
| 7.22 | — | — | `underline` words 'नहीं' (line reads "…product नहीं"); tick 7.74 |
| 8.46 | — | — | line 4 `fade`: "Delivery और रोकने की अवधि → destination देश के नियम" |
| 12.22 | — | — | `draw` tick line 4 |

## s195
Continues: s194
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 3 — Acts.
Layout: sub-shot `#card3`: disc "3", heading "तीसरी बात · Acts"; five lines.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 2 held complete |
| 0.42 | — | — | shot `#card3`: card + heading |
| 2.48 | — | — | line 1 `fade`: "Constitution = basic Act"; tick 3.84 |
| 4.54 | — | — | line 2 `fade`: "Convention + Regulations → सभी members पर binding" |
| 7.68 | — | — | `highlight` words 'सभी members'; tick 8.0 |

## s196
Continues: s195
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 3 closes: Agreements, International Bureau, POC.
Layout: card 3 lines 3–5.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 3 `fade`: "Agreements → सिर्फ शामिल देश" |
| 0.46 | — | — | `highlight` words 'सिर्फ'; tick 2.26 |
| 3.16 | — | — | line 4 `fade`: "International Bureau = Bern का central office" ; tick 5.7 |
| 6.50 | — | — | line 5 `fade`: "POC → Regulations बनाती है"; tick 8.4 |

## s197
Continues: s196
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 4 — transit and payments.
Layout: sub-shot `#card4`: disc "4", heading "चौथी बात · transit और भुगतान"; lines below.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 3 held complete |
| 0.40 | — | — | shot `#card4`: card + heading |
| 2.78 | — | — | line 1 `fade`: "Freedom of transit = डाक आगे भेजने की ज़िम्मेदारी" |
| 6.16 | — | — | `highlight` words 'ज़िम्मेदारी'; tick 6.78 |
| 7.26 | — | — | line 2 `fade`: "काम का भुगतान → Transit Charges"; tick 9.42 |

## s198
Continues: s197
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 4 closes with terminal dues; card 5 — SDR.
Layout: card 4 line 3; sub-shot `#card5` at 5.35: disc "5", heading "पाँचवीं बात · SDR", small `sdr-basket` (scale 0.5) at right x 1380–1660, y 380–580.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 3 `fade`: "Terminal Dues → आई letter post · receiving operator को" |
| 3.00 | — | — | `highlight` words 'receiving operator'; tick 4.38 |
| 5.35 | — | — | shot `#card5`: card + heading |
| 7.69 | — | — | `pop` basket |
| 9.05 | — | — | line 1 `fade`: "SDR = IMF की accounting unit"; tick 10.77 |

## s199
Continues: s198
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 5 closes (CN 22 / CN 23); card 6 — exemptions opens.
Layout: card 5 lines 2–3: "300 SDR तक → CN 22" (green pill), "300 से ऊपर → CN 23 भी". Sub-shot `#card6` at 4.74: disc "6", heading "छठी बात · छूट"; `plain-envelope` scale 0.9 at x 300–880, y 380–720 with lines to its right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 2 `fade` "300 SDR तक"; 1.12 `pop` pill "CN 22"; tick 1.46 |
| 2.28 | — | — | line 3 `fade` "उसके ऊपर"; 3.04 `pop` "CN 23 भी"; tick 3.78 |
| 4.74 | — | — | shot `#card6`: card + heading |
| 5.78 | — | — | `draw` envelope |
| 6.44 | — | — | `type` "SERVICE DES POSTES" (44 px, ink) in envelope's top-right corner |
| 8.06 | — | — | `fade` line "address वाली तरफ़" at x 960, y 440 |

## s200
Continues: s199
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 6 closes; card 7 (APPU) opens.
Layout: card 6: line beside envelope "ऊपर दाएँ कोने में"; line 2 below envelope y 800: "Postage छूट ≠ हर बार air surcharge छूट". Sub-shot `#card7a` at 6.91: disc "7", heading "आख़िरी बात · APPU".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `fade` "ऊपर दाएँ कोने में"; `draw` circle round the corner stamp 0.52; tick 1.24 |
| 1.66 | — | — | line 2 `fade` "Postage छूट" |
| 3.40 | — | — | `fade` "≠ हर बार air surcharge छूट"; `underline` words 'हर बार' 5.08; tick 5.84 |
| 6.91 | — | — | shot `#card7a`: card + heading |
| 8.27 | — | — | `pulse` heading 'APPU' |

## s201
Continues: s200
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 7 (page 1): AOPU = APPU, India 1973, Bangkok.
Layout: card 7a lines; `round-postmark` "BANGKOK" (scale 0.6) at x 1560, y 700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 1 `fade`: "AOPU" |
| 1.90 | — | — | `fade` "= APPU · एक ही संस्था" |
| 5.12 | — | — | `highlight` words 'एक ही संस्था'; tick 5.4 |
| 5.84 | — | — | line 2 `fade`: "भारत जुड़ा · 1973"; tick 7.6 |
| 8.48 | — | — | line 3 `fade`: "Headquarters Bangkok, Thailand"; `stamp` postmark 8.92; tick 10.26 |

## s202
Continues: s201
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 7: 32 members, Australia in both; page 2: 3 organs, APPC.
Layout: card 7a lines 4–5; sub-shot `#card7b` at 4.28: same card, disc "7", heading "आख़िरी बात · APPU (2)"; lines.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 4 `fade`: "32 members"; `pulse` '32' 0.18; tick 0.74 |
| 1.72 | — | — | line 5 `fade`: "Australia → दोनों unions में"; tick 3.78 |
| 4.28 | — | — | shot `#card7b`: line 1 `fade` "3 organs: Congress · Executive Council · Bureau"; tick 5.1 |
| 5.98 | — | — | line 2 `fade`: "Bureau का training section = APPC" |
| 7.46 | — | — | `highlight` words 'APPC'; tick 8.46 |

## s203
Continues: s202
Section label: KEY POINTS
Transition: cut. Framing: wide.
Idea: Card 7 closes: 85% "may"; languages.
Layout: card 7b lines 3–4; line 4 is two pills side by side: "APPU · English" / "UPU · French".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | line 3 `fade`: "कम दरें → international दर के 85% तक" |
| 2.34 | — | — | `highlight` words '85%' |
| 3.94 | — | — | `fade` "\"may\" · सिर्फ इजाज़त" ; `highlight` words 'may' 4.82; tick 5.5 |
| 5.96 | — | — | `pop` pill "APPU · English" 7.66 text in |
| 8.98 | — | — | `pop` pill "UPU · French"; tick 9.9 |

## s204
Continues: no
Section label: CLOSE
Transition: fade (0.6). Framing: wide, slow push-in 1 → 1.05 over the scene, centred on the globe; s205 continues from it.
Idea: One letter crosses borders and reaches the right door — the two unions behind it.
Layout: `globe-route` at translate(260 220); tags "भारत", "Country B", "Country C" (48 px); `airmail-envelope` scale 0.22 at the India pin; `round-postmark` "BERN" (scale 0.6) at x 140, y 820 and "BANGKOK" at x 1780, y 820 (UPU left, APPU right).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {zoom:1} → {zoom:1.05} by 10.5 | — | globe, route, tags and envelope at India already shown |
| 0.51 | — | — | `move` envelope to Country B pin (by [~560, −60], soft, 1.6 s) along route-1 |
| 2.49 | — | — | `move` envelope to Country C pin (by [~560, 60], soft) |
| 5.66 | — | — | `pulse` pin C; `pop` green tick beside it |
| 7.75 | — | — | `stamp` BERN postmark; `stamp` BANGKOK 8.0 |
| 8.93 | — | — | `fade` line at y 990: "पहले ढाँचा…" (Hindi 48 px) |

## s205
Continues: s204
Section label: CLOSE
Transition: cut. Framing: holds the s204 push-in (zoom 1.05), still.
Idea: Understand the framework and the dates fall into place.
Layout: s204 picture; the bottom line completes "पहले ढाँचा, फिर तारीख़ें अपने-आप जगह पकड़ लेंगी"; small year chips 1874 · 1962 settle near the postmarks.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {zoom:1.05} | — | everything from s204 held |
| 0.29 | — | — | `fade` "फिर तारीख़ें…" completing the line |
| 1.57 | — | — | `pop` chip "1874" under BERN, chip "1962" under BANGKOK (stagger 0.2) |
