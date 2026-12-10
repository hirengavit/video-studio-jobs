# Storyboard · Organisation of a sorting office and set (Postal Exams, Hindi)

No character anywhere: no `data-rig`, no `rigs`. The pose / face column is always `—`. Every scene is an animated lecture slide on the cream canvas `#fbf7ee` under the app's fixed frame (section label top left, series pill top right). Main content lives in the safe area x 100–1820, y 170–1000 (the header sits above y 150).

## Shared

**Series tag: RMS · SORTING** (every scene, still).

**Section labels** (the frame's `section` slot; same words in every scene of a Part, change only with the Part):
- s001–s006 `INTRO · Sorting office और set`
- s007–s026 `PART 1 · RMS, Division और mail offices`
- s027–s043 `PART 2 · Set और उसकी numbering`
- s044–s047 `RECAP · PART 1 और 2`
- s048–s072 `PART 3 · चार departments और काम का बँटवारा`
- s073–s093 `PART 4 · Head Sorting Assistant`
- s094–s096 `RECAP · PART 3 और 4`
- s097–s120 `PART 5 · Sorting Assistant का काम`
- s121–s140 `PART 6 · Mis-sending, mis-direction और misconnection`
- s141–s143 `RECAP · PART 5 और 6`
- s144–s163 `PART 7 · Registration और Parcel Department`
- s164–s186 `PART 8 · Mail Guard, Head Mail Guard और Mail Agent`
- s187–s190 `RECAP · PART 7 और 8`
- s191–s215 `PART 9 · Record Office, rough notebook और daily report`
- s216–s236 `PART 10 · मुहरें, seals, चाबियाँ और set का सामान`
- s237–s240 `RECAP · PART 9 और 10`
- s241–s257 `PART 11 · रुकावट और misconnection की reporting`
- s258–s269 `PART 12 · Train में extra reserved accommodation`
- s270–s295 `PART 13 · काम पूरा करना, custody सौंपना और records`
- s296–s302 `SUMMARY · याद रखने वाली बातें`
- s303 `CLOSE`

**Recurring picture:** `sorting-case-emblem` opens every Part (in the chapter-title stamp window) and returns small at the close.

### Pieces (made once for the library; scenes place them with one scale number)

| id | new / reuse | looks like (kit colours, 3 px ink #2b2622, rounded ends) | size | anchors | scenes |
|---|---|---|---|---|---|
| `sorting-case-emblem` | new | Postal-red #9e1b1b perforated stamp card with a white window; inside, an ink sorting case: sand #f3ead6 wooden frame, 5×4 grid of pigeon-holes (#holes), white letter ends peeking from six holes (#letters), a ledge (#ledge). No lettering. | 520×420 | base, top | s001, part openers s007 s027 s048 s073 s097 s121 s144 s164 s191 s216 s241 s258 s270, s303 |
| `sorting-case` | new | Front view of a working sorting case: sand wooden frame, 6×4 grid of pigeon-holes #hole-1…#hole-24, each with a blank white label strip at its top edge (#labels), a ledge at the bottom (#ledge), a hasp with a slate padlock at the right edge (#lock, hidden by default: opacity 0, shown when locked). No lettering. | 800×560 | base, top, ledge | s112–s117, s159–s160, s163, s278–s281 |
| `plain-envelope` | new | White envelope front, ink outline, three blank grey address lines, a small red stamp square top right; no lettering. | 300×190 | base, top | s097, s117, s121–s128, s130–s132, s137 |
| `post-office-icon` | new | Flat post office front: cream wall, postal-red roof band with a blank white sign strip (#sign), a door and two windows. | 320×260 | base, top | s002, s007–s008, s126–s128, s251–s253 |
| `river-steamer-icon` | new | Side view of a small river steamer facing right: postal-red hull, cream cabin, one slate funnel, two ink wave lines under it. | 420×240 | base, top | s007, s020, s044 |
| `mail-plane-icon` | new | Side view of a small plane facing right: cream body, postal-red tail and wing stripe, ink outline. | 420×200 | base, top | s007, s044, s125, s249 |
| `date-stamp-tool` | new | Hand date stamp: sand wooden knob handle, slate metal neck, flat base with a blank face; ink outline. | 220×300 | base, top, grip | s138, s161, s216, s222–s224, s239 |
| `brass-seal` | new | Postal bag seal: amber #8a5d00 brass body with a round blank face and a sand wooden handle. | 200×280 | base, top, grip | s216–s219, s225, s239 |
| `seal-lock-box` | new | Small box with a hinged lid (#lid) and a slate padlock (#padlock) on the front; sand body, postal-red trim. | 360×260 | base, top, mouth | s217–s218, s224–s225 |
| `key-icon` | new | Brass (amber) key on a ring with a small blank white tag (#tag). | 240×110 | base, top, grip | s160, s163, s226, s281, s283, s285 |
| `portfolio-case` | new | Postal-red document portfolio with a top handle, a slate lock plate (#lock) and a blank white name plate (#plate, 200×60 centred) for the section designation and set number. | 520×380 | base, top, grip | s228–s231, s240 |
| `mail-box-locked` | new | Slate steel strongbox with a slot on top, a hinged front and a padlock (#padlock). | 360×300 | base, top | s281, s285 |
| `check-slip` | new | Small white slip with a punched hole and four blank grey lines, ink outline. | 240×140 | base, top | s103–s104, s137 |
| `rough-notebook` | new | Pocket notebook open flat: sand cover edge, stitched spine, two white pages with blank ruled lines. | 420×300 | base, top | s135–s136, s201–s204 |
| `weighing-scale-icon` | new | Platform weighing scale: slate base, cream round dial with ink ticks (no numbers), flat platform on top. | 340×300 | base, top | s083–s084, s096 |
| `requisition-four-part` | new | White form in four parts side by side split by dotted perforations; each part its own group (#part-1…#part-4) with a blank postal-red band (#band-1…#band-4) and four blank grey lines. No lettering, no number. | 1200×520 | base, top | s261–s264, s269 |
| `special-mail-bag` | reuse | Sand mail bag, red seal, blank tag (general mail bags, transit bag). | | base, top, grip, mouth | s023–s024, s074–s080, s168–s173, s184–s186, s231, s235–s236, s280 |
| `parcel-bag` | reuse | Parcel bag, blank label tag. | | base, top, mouth | s075, s146–s147, s157–s158 |
| `insured-letter-bag` | reuse | Mail bag with wax seal and writable label (insured bags). | | base, top, mouth | s080–s084, s096 |
| `mail-bundle` | reuse | Tied stack of envelopes (station / sorting bundles). | | base, top | s100–s104, s115–s117, s137 |
| `rail-wagon-icon` | reuse | Mail rail wagon (rail; transit section; exchange). | | base, top | s007, s020, s029–s030, s044, s062–s063, s125, s128, s177–s181, s258–s260 |
| `mail-van-icon` | reuse | Red mail van (road). | | base, top | s007, s044, s125 |
| `registered-list-sheet` | reuse | List sheet with red band (mail list, registered list, parcel list, sorting list). | | base, top | s105–s109, s138–s140, s161, s184–s185, s231–s232, s273–s274 |
| `invoice-sheet` | reuse | Ruled form sheet (MS-83 daily report, abstracts, MDW, M-42/M-43). | | base, top | s064–s072, s151–s159, s204–s212, s270–s277 |
| `form-register` | reuse | Open ledger (attendance register, order book, stationery register, receipt book, Mail Peon's Book MS-28). | | base, top | s092–s093, s174, s176, s182–s183, s235, s288–s290 |
| `parcel-box-icon` | reuse | Kraft parcel. | | base, top | s052, s081–s083, s140, s146–s147 |
| `authority-letter` | reuse | Letter sheet with red strip (orders, written authority, report letter). | | base, top | s149–s150, s153–s154, s196–s197, s255–s257, s266–s268 |

### Components (starting points; each scene says how to mould it)
`chapter-title` (every Part opener), `recap-card` (recaps), `quote-card` / `rule-card` (document cards), `compare-table` (tables), `exam-trap` (traps), `step-list` (lists), `compare-cards` (pairs), `key-term` (terms), `hierarchy` (Division chain), `mail-flow` (routes and orders).

### Real photos
Library: `rms-mail-van-railway` (s001, s007, s020), `india-post-delivery-van-cutout` (s007), `india-post-letter-box-cutout` (s169, s217), `post-office-counter-scale` (s083), `parcel-sorting-hub` (s144). New (see materials.json): `post-office-sorting-case` (s114), `postal-date-stamp` (s216), `canvas-mail-bags` (s074), `sealed-mail-bag` (s186), `railway-track-flood-damage` (s241), `indian-telegram-form` (s247). Each is shown as a paper cut-out (white border, soft shadow, 1–2° tilt, small caption + credit) unless the scene says otherwise; if a new one isn't found, the scene draws the named piece in the same place.

## Continuity

- One world: the cream lecture page. No physical place, so no sets; the only "place" is the slide layout. Scenes that keep the same card (a table filling row by row, a list building item by item, a recap card ticking) **continue** with a cut and identical positions; a new idea inside a Part arrives with a cut (or a 0.4 s fade when the layout changes completely); every Part opener and every recap arrives with a `wipe` from the right (0.6 s).
- Screen direction: mail and process always flow left → right (inward on the left, outward on the right); "before" left, "after" right; the trap's wrong option on the left (slate, struck), the right rule on the right (green tick).
- Colour meanings fixed for the whole video: postal red = cards and headings; yellow band = the phrase being said / what is added; green = correct rule, recap ticks; slate + strike + slate cross = wrong option (never red).
- Every table and list named "screen पर" is shown in full (screen notes), one row per beat, split across consecutive scenes on the same card when it runs long; earlier rows fade to the supporting grey when a screen passes four or five items.
- Camera: still by default; slow push-ins (≤ 8 %) on a key phrase only, aimed with `{on:'#id'}`, and they return to wide before the cut unless the next scene says it continues from that framing.
- `state.json` is `{}`: nothing physical carries over between scenes.

## s191
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Part 9 opens: the Record Office supports the working set; it makes, checks and keeps work papers.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — kicker "PART 9 · भाग 9", English title "Record Office", Hindi title "Record Office, rough notebook और daily report" (yellow underline draws on), progress "Part 9 of 13 · भाग 9 / 13"; stamp window holds `sorting-case-emblem`, value "09". Drop the subtitle; below the title three sand chips.
Layout: title block x 120–1080, y 220–620; stamp 1200–1760, y 200–700 (emblem scale 1.0); three chips in a row x 120–1080, y 760–860, Hindi 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp, emblem, kicker and English title already on |
| 0.48 | wide | — | Hindi title fades; underline draws (0.6) |
| 2.72 | wide | — | small grey line "set का सहारा" types under the title |
| 6.20 | wide | — | chip 1 "बनाता है" pops |
| 7.38 | wide | — | chip 2 "जाँचता है" pops |
| 8.78 | wide | — | chip 3 "सुरक्षित रखता है" pops; hold |

## s192
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The Record Office also supplies forms, bags and stationery; its in-charge is the Record Officer.
In: cut · Framing: wide, still
Layout: red header card "Record Office" (x 660–1260, y 190–300, white 64 px). Three white supply cards below, each 440×340 at x 180 / 740 / 1300, y 380–720: `invoice-sheet` (scale 0.6) "forms", `special-mail-bag` (scale 0.6) "bags", drawn pencil + ink pot "stationery"; labels 52 px. Bottom: key-term pill **Record Officer** with "रिकॉर्ड अधिकारी" beneath (x 560–1360, y 790–930). Right of it at the end a yellow-edged stamp "2" with "दो खास Record Offices".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | header card on |
| 0.40 | wide | — | forms card pops |
| 1.14 | wide | — | bags card pops |
| 2.28 | wide | — | stationery card pops |
| 5.26 | wide | — | Record Officer pill slides up; Hindi fades 0.5 s later |
| 7.27 | wide | — | stamp "2" stamps at x 1440–1760, y 790–930, "दो खास Record Offices" fades beside; hold |

## s193
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The table of the two special Record Offices, row 1: Head Record Office at RMS Division HQ, also making salary and contingent bills.
In: cut · Framing: wide, still
Component: compare-table — two rows, three columns: "Record Office" | "कहाँ" | "खास काम"; red header row; title "दो खास Record Offices" with Hindi on the right; no source line; yellow outline on the row being read.
Layout: table card x 120–1800, y 200–900; column x 120–620 / 620–1140 / 1140–1800; rows 250 px tall; terms 52 px bold, Hindi 40 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title, header row, row 1 col 1 **Head Record Office** (Hindi "मुख्य रिकॉर्ड कार्यालय") on |
| 1.38 | wide | — | row 1 col 2 "RMS Division HQ" fades; "Division का headquarters" under it |
| 4.50 | wide | — | yellow outline draws round row 1 |
| 6.84 | wide | — | col 3 line "+ salary bills" fades |
| 7.82 | wide | — | "+ contingent bills" fades under it |

