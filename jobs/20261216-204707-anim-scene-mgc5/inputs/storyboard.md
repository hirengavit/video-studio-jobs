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

