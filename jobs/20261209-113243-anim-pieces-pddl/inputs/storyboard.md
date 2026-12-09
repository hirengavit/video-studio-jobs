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

## s001
Continues: no
Section label: INTRO · Sorting office और set
Idea: Today's topic: the organisation of a sorting office and set, inside RMS (Railway Mail Service).
In: cut · Framing: wide; slow push-in to 1.04 on #title over the scene, returns at the cut
Photo: rms-mail-van-railway — paper cut-out, 1.5° tilt, right side, caption "RMS mail van · credit"
Layout: left: `sorting-case-emblem` scale 0.8 at (180, 230). Title block x 120–1000: "Sorting office और set" 84 px bold ink at y 640, "का organisation" 64 px Hindi under it (y 730). Right: photo 760×570 at (1060, 250). Bottom band y 860–960: "RMS" 72 px red bold + "Railway Mail Service" 52 px + Hindi "रेलवे मेल सेवा" 40 px grey beneath.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | emblem, title and photo already on screen (hook) |
| 1.20 | wide | — | highlight 'sorting office' words in title |
| 2.98 | wide | — | highlight 'set' |
| 5.38 | push to 1.04 | — | fade #rms-band label "RMS" |
| 7.06 | — | — | underline photo caption (अंदरूनी ढाँचा) small note under photo "अंदरूनी ढाँचा" 44 px fades |
| 9.46 | — | — | type "Railway Mail Service" + Hindi fades 0.5 s later |
| 11.0 | wide | — | hold |

## s002
Continues: no
Section label: INTRO · Sorting office और set
Idea: RMS links three jobs in one chain: collect, sort, forward.
In: cut · Framing: wide
Component: mail-flow — three stops only (collect · sort · forward), no title band; icons post box, sorting case, rail wagon; English verb with Hindi under each
Layout: three round stops r 150 at x 360, 960, 1560, y 470; labels y 700 ("Collect" / "इकट्ठा करना", "Sort" / "sort करना", "Forward" / "आगे भेजना"). Arrows between. A red chain bar "RMS" grows under all three at y 820. Bottom line y 940: "हर RMS Division → mail offices + sections" 48 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stop 1 (post box icon) visible |
| 0.18 | — | — | label "Collect / इकट्ठा करना" fades |
| 1.46 | — | — | draw arrow 1, pop stop 2 + label |
| 2.82 | — | — | draw arrow 2, pop stop 3 (rail-wagon-icon) + label |
| 4.06 | — | — | grow red chain bar "RMS · एक कड़ी" from left |
| 7.94 | — | — | hold |
| 9.90 | — | — | words: bottom line "हर RMS Division में → mail offices + sections" |
| 12.0 | wide | — | hold |

## s003
Continues: no
Section label: INTRO · Sorting office और set
Idea: The whole picture as nested boxes: Division → mail offices/sections → sets → four departments; responsibility from receipt to handover.
In: cut · Framing: wide
Layout: four nested rounded cards drawn left to right, growing smaller: "RMS Division" red card (x 120–560), "mail offices · sections" (x 600–1000), "sets" (x 1040–1380), "4 departments" (x 1420–1800, four small tiles), all y 280–640, Hindi labels beneath 40 px. Bottom strip y 760–900: arrow "mail मिलना → आगे सौंपना" with "ज़िम्मेदारी" label.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Division card + offices/sections card visible (carry from last words) |
| 2.36 | — | — | slide in "sets" card from left, "officials" icons ×3 |
| 5.04 | — | — | pop "Sorting set" card, then 4 dept tiles stagger 0.12 at 6.40 |
| 7.02 | — | — | highlight "4 departments" |
| 8.70 | — | — | fade bottom strip label "हर official की ज़िम्मेदारी" |
| 10.12 | — | — | draw arrow start "mail मिलना" |
| 12.38 | — | — | arrow end "आगे सौंपना" fades |
| 13.0 | wide | — | hold |

## s004
Continues: no
Section label: INTRO · Sorting office और set
Idea: HSA supervises everything; then the 13-part map begins (parts 1–3).
In: cut · Framing: wide
Layout: first beat: centre red stamp card "Head Sorting Assistant" 64 px white + "प्रधान छँटाई सहायक" 40 px, with an ink eye/umbrella-arc over the four dept tiles (x 560–1360, y 260–620). From 5.2: card slides up to a slim header pill at y 200 ("HSA · निगरानी") and a map card fills y 290–1000: title "13 हिस्से" left, a row of 13 small numbered stamps 01–13 across y 330, below a list area where named parts land as rows (60 px number stamp + name 48 px).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 4 dept tiles visible |
| 1.14 | — | — | draw arc over tiles |
| 2.84 | — | — | pop HSA card; Hindi fades 3.40 |
| 5.20 | — | — | HSA card moves up (shrinks into header pill); map card fades |
| 6.26 | — | — | 13 stamps pop, stagger 0.06; "13 हिस्से" count |
| 9.30 | — | — | row 1 "1 · RMS, Division और mail offices" slides, stamp 01 yellow |
| 11.06 | — | — | row 2 "2 · Set और उसकी numbering" |
| 12.04 | — | — | row 3 "3 · चार departments और काम का बँटवारा" |

## s005
Continues: s004
Section label: INTRO · Sorting office और set
Idea: Map parts 4–9, in two columns.
In: cut · Framing: wide
Layout: same map card and 13-stamp strip; rows 1–3 fade to grey and shrink into a single grey line at top of list (y 420). Two columns of three rows: left x 140–940 (parts 4–6), right x 980–1780 (parts 7–9), rows y 500, 640, 780, 48 px Hindi/English.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map card, rows 1–3 in grey |
| 0.44 | — | — | "4 · Head Sorting Assistant" slides; stamp 04 yellow |
| 2.58 | — | — | "5 · Sorting Assistant का काम" |
| 4.28 | — | — | "6 · Mis-sending, mis-direction और misconnection" |
| 5.44 | — | — | "7 · Registration और Parcel Department" (right column) |
| 7.80 | — | — | "8 · Mail Guard, Head Mail Guard और Mail Agent" |
| 9.24 | — | — | "9 · Record Office, rough notebook और daily report" |
| 10.0 | wide | — | hold |

## s006
Continues: s005
Section label: INTRO · Sorting office और set
Idea: Map parts 10–13; whole map complete.
In: cut · Framing: wide
Layout: same card; parts 4–9 fade to grey and shrink to one grey line; four rows of parts 10–13 at y 500, 610, 720, 830 (x 140–1780), 48 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | map card, 1–9 grey |
| 0.44 | — | — | "10 · मुहरें, seals, चाबियाँ और set का सामान"; stamp 10 yellow |
| 2.40 | — | — | "11 · रुकावट और misconnection की reporting" |
| 4.44 | — | — | "12 · Train में extra reserved accommodation" |
| 7.80 | — | — | "13 · काम पूरा करना, custody सौंपना और records" |
| 10.30 | — | — | all 13 stamps pulse once, stagger 0.04 |
| 11.4 | wide | — | hold |

## s007
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Part 1 opener, then mail goes four ways: rail, road, river, air.
In: wipe from right 0.6 · Framing: wide
Component: chapter-title — kicker "PART 1 · भाग 1", title "RMS, Division और mail offices", stamp window holds sorting-case-emblem, value "01", progress "Part 1 of 13"; compressed to the top third (y 170–420) so the four routes fill below
Photo: rms-mail-van-railway-cutout optional in the rail tile; else rail-wagon-icon
Layout: four tiles y 480–900, x 120/560/1000/1440 (400 wide): rail-wagon-icon "Rail", india-post-delivery-van-cutout (or mail-van-icon) "Road", river-steamer-icon "River", mail-plane-icon "Air"; English 56 px bold, Hindi 40 px below (रेल, सड़क, नदी, हवाई). post-office-icon small at bottom left y 940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title visible |
| 2.06 | — | — | pop Rail tile |
| 2.92 | — | — | pop Road tile |
| 3.70 | — | — | pop River tile |
| 4.60 | — | — | pop Air tile |
| 4.98 | — | — | underline all four "चारों रास्ते" |
| 7.24 | — | — | fade post-office-icon + "Post Offices से आई mail" 44 px |

## s008
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Mail collected and distributed through mail offices and sections; Volume V Rule 2 lists this work.
In: cut · Framing: wide
Component: quote-card — source "Postal Manual Volume V · Rule 2", postmark "RULE 2 · VOL V", Georgia line limited to the narration's content as gist: "RMS work: by rail, road, river and air" with "rail, road, river and air" on yellow band; HINDI GIST sār line "Post Offices की mail, mail offices और sections से इकट्ठी होकर बँटती है"
Layout: top row y 200–420: post-office-icon → arrow → two boxes "mail offices" / "sections" → arrow → three small envelopes (fan-out), English with Hindi beneath. Quote card y 470–1000 full width x 120–1800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | post-office-icon + mail offices / sections boxes visible |
| 2.24 | — | — | draw arrow in "इकट्ठी" |
| 3.90 | — | — | draw arrows out to envelopes "बँटती" |
| 4.92 | — | — | quote card slides up; source label types |
| 7.06 | — | — | postmark stamp "RULE 2" |
| 7.88 | — | — | highlight 'rail, road, river and air'; gist fades 8.5 |
| 9.5 | wide | — | hold |

## s009
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Exam trap: "RMS works only on trains" is wrong.
In: cut · Framing: wide
Component: exam-trap — banner "नाम में Railway है, पर काम सिर्फ trains में नहीं"; left card (trap, slate) "RMS सिर्फ trains में" struck with slate cross; right card "Rail · Road · River · Air" with green tick; remember bar "RMS = चारों रास्ते"
Layout: banner y 180–330; two cards y 380–800 (x 120–900, 1020–1800); remember bar y 840–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner with "EXAM TRAP · परीक्षा का जाल" |
| 2.12 | — | — | highlight 'Railway' in banner |
| 3.56 | — | — | left card slides from left |
| 5.74 | — | — | underline 'सिर्फ trains' |
| 8.18 | — | — | strike left text (slate), slate cross pops |
| 8.60 | — | — | right card fades with green tick |
| 9.24 | — | — | remember bar fades; hold ≥1 s after "गलत" |

## s010
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: RMS Division = administrative unit; head = Superintendent of RMS, same place as SPOs in a Postal Division.
In: cut · Framing: wide
Component: compare-cards — two cards: left red band "RMS Division" / "आरएमएस डिवीज़न", fact "प्रमुख: Superintendent of RMS"; right yellow band "Postal Division" / "डाक डिवीज़न", fact "प्रमुख: Superintendent of Post Offices"; "=" disc between instead of VS; question line "Administrative unit · प्रशासनिक इकाई"
Layout: question y 200–300; cards y 340–900 (x 120–880, 1040–1800); "=" disc at (960, 620).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card band "RMS Division" visible |
| 0.84 | — | — | type "Administrative unit"; Hindi 1.4 |
| 3.70 | — | — | fact "Superintendent of RMS" pops in left card |
| 7.88 | — | — | pop "=" disc ("वही जगह") |
| 10.08 | — | — | right card slides from right |
| 11.30 | — | — | fact "Superintendent of Post Offices" |
| 13.7 | wide | — | hold |

## s011
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Superintendent holds full administrative charge; all Division officers under him; he is directly under Head of the Circle or Region.
In: cut · Framing: wide
Component: hierarchy — single column, three levels: top "Head of the Circle / Region" (red), middle "Superintendent of RMS" (yellow key level), bottom "Division के सभी officers" (white, three small badge chips); pill at middle "पूरा administrative charge"
Layout: column centred x 560–1360, levels y 220, 480, 760 (each 200 high); elbow arrows between.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | middle card "Superintendent of RMS" visible |
| 1.22 | — | — | pill "पूरा administrative charge" pops |
| 4.22 | — | — | bottom card slides up, arrow draws to it |
| 8.70 | — | — | top card slides down "Head of the Circle" |
| 10.48 | — | — | "/ Region" fades beside (marked "जहाँ हो") |
| 11.4 | wide | — | hold |

## s012
Continues: s011
Section label: PART 1 · RMS, Division और mail offices
Idea: "Superintendent" includes Senior Superintendent, unless a rule names only one post.
In: cut · Framing: wide
Layout: same hierarchy; the middle card widens: "Superintendent" + green "= Senior Superintendent भी" pill. A cream note card sits at right x 1400–1800, y 460–680: "जब तक नियम सिर्फ एक पद न कहे" 44 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | hierarchy as s011 end |
| 0.56 | — | — | highlight 'Superintendent' |
| 2.00 | — | — | pop green pill "+ Senior Superintendent" (Hindi "वरिष्ठ अधीक्षक") |
| 4.96 | — | — | note card slides from right |
| 6.62 | — | — | underline 'सिर्फ एक पद' |
| 9.0 | wide | — | hold |

## s013
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Post Office Rules 2024, in force 16 Dec 2024, fix three post names.
In: fade 0.4 · Framing: wide
Component: rule-card — badge "RULE · नियम" number "2(1)", act "Post Office Rules, 2024" / Hindi "डाकघर नियम, 2024"; postmark "16 DEC 2024 · G.S.R. 767(E)"; document side left empty at first (filled next scene)
Layout: badge x 120–620, y 200–900; document card x 680–1800 y 200–900 with heading "तीन पदों के नाम" and three blank slots (y 380, 560, 740).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | badge with "Post Office Rules, 2024" |
| 2.40 | — | — | postmark stamps "16 DEC 2024" |
| 5.80 | — | — | document card heading "तीन पदों के नाम"; three numbered slots pop stagger 0.15 |
| 7.66 | — | — | slot 1 fades label "RMS Division का प्रमुख →" |
| 9.3 | wide | — | hold |

## s014
Continues: s013
Section label: PART 1 · RMS, Division और mail offices
Idea: Divisional Head / Circle Head = Chief Postmaster General / Regional Head = Postmaster General.
In: cut · Framing: wide
Layout: same rule card; the three slots fill as rows: bold English term 52 px left → value right 44 px. Gist line at bottom of doc card y 830: "सार (gist): तीनों नाम rule में तय" grey 36 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card; slot 1 label |
| 0.00 | — | — | type "Divisional Head" in slot 1 (Hindi "मंडल प्रमुख" 0.6 s later) |
| 2.30 | — | — | slot 2 "Circle Head" + Hindi "सर्किल प्रमुख" |
| 4.74 | — | — | "= Chief Postmaster General" slides in |
| 6.90 | — | — | slot 3 "Regional Head" + Hindi "क्षेत्रीय प्रमुख" |
| 9.44 | — | — | "= Postmaster General" slides in |
| 10.3 | — | — | gist line fades |

## s015
Continues: s014
Section label: PART 1 · RMS, Division और mail offices
Idea: Officers using their powers count under these names too; then the sorting office opens bags addressed to it.
In: cut · Framing: wide
Layout: until 5.2 the rule card holds; a green chip "इनकी powers इस्तेमाल करने वाला officer भी" pops at y 930. At 5.25 a sub-shot #sorting-office: left `sorting-case` scale 0.8 at (160, 300); right `special-mail-bag` scale 0.9 at (1300, 330), its tag "Sorting office" written; caption "अपने नाम आए sorting mail bags" y 900.
Sub-shots: #rule-card 0, #sorting-office 5.25.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card with three names |
| 0.38 | — | — | green chip slides up |
| 5.25 | — | — | shot #sorting-office: case + title "Sorting office" (Hindi "छँटाई कार्यालय") |
| 8.05 | — | — | bag slides in from right |
| 10.47 | — | — | bag's mouth: open-flap lines draw (opened), caption fades |

## s016
Continues: s015
Section label: PART 1 · RMS, Division और mail offices
Idea: It deals with their articles and takes any kind of article for sorting; three purposes, first: easier sorting elsewhere.
In: cut · Framing: wide
Layout: same case and bag; three plain-envelope pieces move from bag towards case (envelopes are new elements popped next to bag then `move` into case). At 6.46 bag and case slide up/shrink to top strip y 170–420; a purpose card list below y 460–1000, three numbered rows (row 1 now).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | case + opened bag |
| 0.98 | — | — | three envelopes pop at bag, move into case, stagger 0.2 |
| 3.96 | — | — | chip "हर तरह के articles" pops |
| 6.46 | — | — | scene moves up; card "तीन मकसद" heading |
| 8.24 | — | — | row 1 "दूसरी जगहों पर sorting आसान" with stamp "1" |
| 10.2 | wide | — | hold |

## s017
Continues: s016
Section label: PART 1 · RMS, Division और mail offices
Idea: Purposes 2 and 3 (fewer bags between offices; less weight on mail lines), then the RMS units table begins.
In: cut · Framing: wide
Layout: purpose rows 2, 3 land on the same card (y 640, 800). At 7.29 sub-shot #units-table: compare-table frame (header row only) full width.
Component: compare-table — columns "Unit · इकाई" | "Nature and work · स्वरूप और काम" | "In charge of a set · set का in-charge"; three rows; no source line; widths 520/780/420, x 100–1820, header y 200–300, rows 230 high
Sub-shots: #purposes 0, #units-table 7.29.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 visible |
| 1.56 | — | — | row 2 "Post Offices के बीच bags की गिनती कम" |
| 3.94 | — | — | row 3 "mail lines पर वज़न कम" |
| 7.29 | — | — | shot #units-table: title "RMS की तीन units" |
| 9.37 | — | — | header row grows from left |

## s018
Continues: s017
Section label: PART 1 · RMS, Division और mail offices
Idea: Row 1: Sorting Mail Office — one place; own bags' articles + closed forward bags; HSA.
In: cut · Framing: wide
Layout: same table; row 1 y 310–540: col 1 "Sorting Mail Office" bold 48 + "छँटाई डाक कार्यालय" 34; col 2 "एक जगह" + "अपने नाम के bags के articles + closed forward bags" (two lines 40 px); col 3 "Head Sorting Assistant".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table header |
| 0.00 | — | — | col 1 cell types |
| 1.48 | — | — | "एक जगह" fades with pin icon |
| 3.64 | — | — | "अपने नाम के bags के articles" |
| 6.32 | — | — | "+ closed forward bags" |
| 9.76 | — | — | col 3 "Head Sorting Assistant" pops |
| 13.0 | wide | — | hold |

## s019
Continues: s018
Section label: PART 1 · RMS, Division और mail offices
Idea: Row 2: Transit Mail Office — one place; only takes and sends closed bags; Mail Agent.
In: cut · Framing: wide
Layout: row 2 y 550–780, same columns; row 1 stays in full colour.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | col 1 "Transit Mail Office" / "पारगमन डाक कार्यालय" |
| 1.52 | — | — | "एक जगह" |
| 3.22 | — | — | "closed bags लेना और भेजना"; highlight 'सिर्फ' word "सिर्फ" |
| 7.14 | — | — | col 3 "Mail Agent" pops |
| 8.7 | wide | — | hold |

## s020
Continues: s019
Section label: PART 1 · RMS, Division और mail offices
Idea: Row 3: Transit section — moving office on a railway or river steamer line; Mail Guard or Mail Agent. Table complete.
In: cut · Framing: wide
Layout: row 3 y 790–1000, same columns.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | col 1 "Transit section" / "पारगमन अनुभाग" |
| 1.74 | — | — | "चलता office" fades |
| 3.08 | — | — | "railway" + tiny wagon icon |
| 3.88 | — | — | "या river steamer line" + tiny steamer icon |
| 6.50 | — | — | col 3 "Mail Guard या Mail Agent" |
| 8.3 | — | — | yellow outline draws round col 3 (the in-charges) |

## s021
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: RMS mail offices that stay in one place are of two kinds.
In: cut · Framing: wide
Layout: centre heading "एक जगह रहने वाले RMS mail offices" 56 px at y 260; big red stamp "2" 220 px at (960, 560); two blank card outlines left (x 200–860) and right (x 1060–1720), y 700–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading visible |
| 1.72 | — | — | highlight "RMS mail offices" |
| 3.60 | — | — | stamp "2" (`stamp` move) "दो तरह" |
| 4.30 | — | — | two card outlines draw |

## s022
Continues: s021
Section label: PART 1 · RMS, Division और mail offices
Idea: Sorting and Transit; TMO doesn't sort letters; transit sections numbered: Division designation then section number.
In: cut · Framing: wide
Layout: the two cards fill: left "Sorting Mail Office", right "Transit Mail Office" with "letters sort नहीं" slate line. At 5.42 the stamp "2" and heading shrink upward; lower band y 820–980: pill "Transit section" → "[RMS Division designation] – [section number]" e.g. two blocks with labels; use only "A-26"? not narrated here — keep generic blocks "Division" "+ number".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card "Sorting" fills |
| 1.18 | — | — | right card "Transit" fills |
| 3.48 | — | — | under right: "letters sort नहीं करता" slate with small struck envelope |
| 5.42 | — | — | lower band pill "Transit sections" |
| 7.22 | — | — | "क्रम से numbered" |
| 8.78 | — | — | block 1 "Division designation" (पहले) |
| 11.44 | — | — | block 2 "section number" (फिर) |

## s023
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Key term: closed forward bag — meant for another office; the sorting office doesn't open it, it goes on closed.
In: fade 0.4 · Framing: wide
Component: key-term — term "Closed forward bag" / "बंद अग्रेषित थैला"; meaning card "किसी दूसरे office के लिए bag; यहाँ खोला नहीं जाता"; chips drop; chain panel replaced by a small route: Sorting office → bag passes through unopened → Office B
Layout: stamp term card x 120–760 y 200–620; meaning card x 820–1800 y 200–620; route panel y 680–980: post-office-icon "Sorting office", `special-mail-bag` with tag "Closed", arrow to post-office-icon "दूसरा office".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card with "Closed forward bag" |
| 0.60 | — | — | Hindi fades |
| 2.96 | — | — | meaning line 1 "किसी दूसरे office के लिए" + route icons |
| 5.82 | — | — | bag moves along arrow past sorting office |
| 7.04 | — | — | meaning line 2 "खोला नहीं जाता"; slate struck "खोलना" chip by bag |
| 8.28 | — | — | arrow to दूसरा office draws |

## s024
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Exam trap: the Sorting Mail Office does handle closed forward bags — it just doesn't open them.
In: cut · Framing: wide
Component: exam-trap — banner "Sorting Mail Office भी closed forward bags संभालता है"; left (trap, slate struck) "closed forward bags नहीं संभालता"; right green "संभालता है · पर खोलता नहीं"; remember bar "संभालना ≠ खोलना"
Layout: as s009.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner "EXAM TRAP · परीक्षा का जाल" |
| 2.02 | — | — | banner sentence types |
| 3.40 | — | — | left slate card; strike + slate cross 5.72 |
| 5.72 | — | — | right card with green tick |
| 6.30 | — | — | underline 'खोलता नहीं' |
| 7.30 | — | — | remember bar; hold to 8.2 (1 s) |
| 8.23 | — | — | small grey next-line pill "mail office का कानूनी अर्थ →" fades bottom right |

## s025
Continues: no
Section label: PART 1 · RMS, Division और mail offices
Idea: Post Office Rules 2024: "mail office" has a wide meaning — Department's Post Offices or premises where items are handled, processed or transmitted.
In: cut · Framing: wide
Component: quote-card — source "Post Office Rules, 2024 · Rule 2(1)(e) · G.S.R. 767(E), 16 Dec 2024"; postmark "RULE 2(1)"; Georgia limited to the narrated gist: "mail office: Post Offices or premises of the Department where items are handled, processed or transmitted" labelled as gist; Hindi gist "सार (gist): Department के वो Post Offices या premises, जहाँ items handle, process या transmit होते हैं"
Layout: card x 120–1800, y 200–960; Georgia lines 52 px; Hindi gist panel y 760–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + source label |
| 2.38 | — | — | "mail office" term in red; chip "बहुत चौड़ा अर्थ" |
| 4.88 | — | — | Georgia line 1 "Post Offices or premises of the Department" |
| 7.66 | — | — | line 2 "where items are handled," ; highlight 'handled' 8.38 |

## s026
Continues: s025
Section label: PART 1 · RMS, Division और mail offices
Idea: "…processed or transmitted"; the sorting/transit split explains RMS's internal organisation.
In: cut · Framing: wide
Layout: same card; highlight extends to 'processed or transmitted'; Hindi gist panel fades. Small strip right of postmark? Instead green note chip y 970? keep within: chip inside the card bottom right "Sorting · Transit = अंदरूनी organisation".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | highlight 'processed' |
| 0.68 | — | — | highlight 'transmitted' |
| 1.54 | — | — | Hindi gist panel fades |
| 2.34 | — | — | chip "Sorting · Transit" pops |
| 5.58 | — | — | chip line 2 "RMS का अंदरूनी organisation" |
| 8.2 | wide | — | hold |

## s027
Continues: no
Section label: PART 2 · Set और उसकी numbering
Idea: Part 2 opener; Set = a group of officials working together — not a department, not a bag, not a Division.
In: wipe from right 0.6 · Framing: wide
Component: chapter-title — "PART 2 · भाग 2", title "Set और उसकी numbering", value "02", emblem in stamp; compressed to y 170–420
Layout: lower half y 470–980: key-term style card left "Set" / "सेट" with three round red "SA" badge chips (no people) ("साथ काम करने वाले officials का group"); right column three slate pills stacked: "department", "bag", "अलग Division", each struck.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title visible |
| 0.34 | — | — | Set card slides up |
| 1.18 | — | — | three "SA" badge chips pop, stagger 0.15 |
| 3.14 | — | — | meaning line types |
| 5.32 | — | — | pill "department" + strike |
| 6.82 | — | — | pill "bag" + strike |
| 8.22 | — | — | pill "अलग Division" + strike |

## s028
Continues: no
Section label: PART 2 · Set और उसकी numbering
Idea: The meaning differs for a section and a mail office; first, a section's set = group of RMS Sorting Assistants…
In: cut · Framing: wide
Layout: two-column frame: left panel "Section" (rail-wagon-icon top) x 120–900; right panel "Mail office" (post-office-icon top) x 1020–1800; y 220–960. "≠" disc between. Right panel dims to 40 % at 4.18.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both panels titles |
| 2.26 | — | — | "≠" disc pops "थोड़ा अलग" |
| 4.18 | — | — | right panel dims; left highlights yellow outline |
| 6.18 | — | — | left: "RMS Sorting Assistants का group" + 3 "SA" badge chips |
| 8.4 | wide | — | hold |

## s029
Continues: s028
Section label: PART 2 · Set और उसकी numbering
Idea: …who work together over the section's whole beat, in both directions. Beat = the stretch of railway or steamer line.
In: cut · Framing: wide
Component: key-term (inline in left panel) — "Beat" / "बीट"
Layout: left panel gets a rail line y 640 with rail-wagon-icon 0.5 scale and a double-headed arrow "दोनों दिशाएँ"; below it "Beat" stamp term card y 760–940 with meaning.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left panel as before |
| 1.52 | — | — | rail line grows (x) labelled "पूरी beat" |
| 2.20 | — | — | double arrow draws "दोनों दिशाओं में" |
| 4.92 | — | — | "Beat" term card pops; Hindi 5.4 |
| 5.90 | — | — | meaning "railway या steamer line का वो हिस्सा…" |

## s030
Continues: no
Section label: PART 2 · Set और उसकी numbering
Idea: Section sets are numbered in order: section designation first, set number after — e.g. A-26/Set No. 4.
In: cut · Framing: wide
Layout: centre: two big tiles "Section designation" (red, x 260–900) and "Set number" (yellow, x 1020–1660), y 280–560, labels "पहले" / "बाद में". Example plate y 660–900: "A-26 / Set No. 4" 120 px ink on a white plate.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Section के sets: क्रम से numbered" visible |
| 4.46 | — | — | tile 1 pops "पहले" |
| 6.52 | — | — | tile 2 pops "बाद में" |
| 8.16 | — | — | example plate slides up (blank) |
| 10.36 | — | — | type "A-26 / Set No." |

## s031
Continues: s030
Section label: PART 2 · Set और उसकी numbering
Idea: …4: the fourth set of section A-26. All sets of one section are alike.
In: cut · Framing: wide
Layout: same; "4" lands; ink brackets under "A-26" ("Section") and "4" ("चौथा set"). At 5.03 the two tiles leave and a row of four identical set cards (Set 1–4, y 300–560) takes their place with "=" signs between; the example plate stays below.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | type "4" |
| 1.16 | — | — | bracket under "A-26" + "A-26 Section" |
| 3.60 | — | — | bracket under "4" + "चौथा set" |
| 5.03 | — | — | tiles out; four set cards Set 1–4 pop stagger 0.12 with "=" between |
| 6.73 | — | — | label "सारे sets एक जैसे" |

## s032
Continues: s031
Section label: PART 2 · Set और उसकी numbering
Idea: Same working hours, same staff count, same mail-exchange arrangement; how many sets = from weekly working hours.
In: cut · Framing: wide
Layout: four set cards stay top; example plate replaced by a list card y 600–1000, three rows with green ticks then a footer pill.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list card; row 1 "Working hours एक जैसे" + clock icon |
| 1.84 | — | — | row 2 "Officials की संख्या एक जैसी" |
| 4.50 | — | — | row 3 "Mail exchange का इंतज़ाम एक जैसा" |
| 7.44 | — | — | yellow pill "कितने sets? → हफ़्ते के working hours से" |
| 11.6 | wide | — | hold |

## s033
Continues: no (rebuilds the s028 two-panel layout)
Section label: PART 2 · Set और उसकी numbering
Idea: Mail office's set = Sorting Assistants on duty at the same time in the office; numbered consecutively.
In: cut · Framing: wide
Layout: the two-panel frame of s028 returns: left "Section" dims, right "Mail office" lit with yellow outline. Right panel: a clock icon + 3 "SA" badge chips "एक ही समय पर duty"; below "Sets: लगातार क्रम" with three small numbered tiles 1·2·3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both panels, right lit |
| 2.30 | — | — | "Sorting Assistants का group" + badge chips |
| 5.72 | — | — | clock icon + "एक ही समय पर duty" |
| 8.26 | — | — | tiles 1·2·3 pop stagger 0.15 |
| 10.5 | wide | — | hold |

## s034
Continues: no
Section label: PART 2 · Set और उसकी numbering
Idea: Set No. 1 starts at zero hours or just after; e.g. Nagpur RMS/1 = first set of Nagpur RMS.
In: cut · Framing: wide
Layout: left: a big 24-hour clock face x 160–760 y 240–840 with "00:00" at top; ink arrow "Set No. 1". Right: example plate x 900–1780, y 360–640 "Nagpur RMS/1" 96 px; under it y 700–860 "= Nagpur RMS का पहला set" 52 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | clock + label "Set No. 1" |
| 1.46 | — | — | 00:00 mark highlighted yellow "zero hours" |
| 2.98 | — | — | short arc just after 00:00 draws "या ठीक बाद" |
| 5.48 | — | — | plate slides in, types "Nagpur RMS/1" |
| 7.88 | — | — | meaning line fades; underline "/1" |
| 11.0 | wide | — | hold |

## s035
Continues: no
Section label: PART 2 · Set और उसकी numbering
Idea: Opposite of section: mail-office sets differ in working hours, mail/sorting pattern, and staff count.
In: cut · Framing: wide
Component: compare-cards — left "Section के sets": three rows "एक जैसे" (green ticks dimmed); right "Mail office के sets": three rows "अलग" with yellow highlights; "उल्टा" disc between
Layout: cards x 120–880 and 1040–1800, y 220–960; rows: Working hours · Mail/sorting pattern · Staff संख्या.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card full (three "एक जैसे" rows) |
| 1.44 | — | — | disc "उल्टा" pops; right card slides |
| 3.81 | — | — | right row 1 "Working hours: अलग" |
| 5.85 | — | — | right row 2 "Mail + sorting pattern: अलग" |
| 8.56 | — | — | right row 3 "Staff की संख्या:" (value next scene) |

## s036
Continues: s035
Section label: PART 2 · Set और उसकी numbering
Idea: …staff count may differ. Then Batch A and Batch B: two groups working alternate nights.
In: cut · Framing: wide
Layout: first beat completes right row 3 "अलग हो सकती". At 3.01 sub-shot #batch: two cards "Batch A" (red) and "Batch B" (yellow) x 200–880 / 1040–1720, y 260–620; below a strip of night icons (moon tiles) Night 1 A, Night 2 B, Night 3 A, Night 4 B y 700–880.
Sub-shots: #compare 0, #batch 3.01.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 value "अलग हो सकती" |
| 3.01 | — | — | shot #batch; "Batch A" card |
| 4.51 | — | — | "Batch B" card |
| 5.41 | — | — | "दो groups" label |
| 7.17 | — | — | moon tiles pop stagger 0.2 with A/B "बारी-बारी की रातें" |
| 9.59 | — | — | "=" chip between cards: "staff एक जैसा" |
| 11.35 | — | — | chip line 2 "mail + sorting pattern एक जैसा" |

## s037
Continues: s036
Section label: PART 2 · Set और उसकी numbering
Idea: So both keep the same set number with Batch A / Batch B added — e.g. Nagpur RMS/Set No. 3 Batch A, and Set No. 3 Batch B.
In: cut · Framing: wide
Component: key-term — term "Batch A / Batch B" (stamp card, top-left, small), meaning in Hindi
Layout: moon strip fades; two example plates y 640–760 and 800–920 x 260–1660: "Nagpur RMS/Set No. 3 Batch A", "Set No. 3 Batch B"; the "3" in each on yellow band.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | cards and chip |
| 2.38 | — | — | chip "set number एक ही" pops |
| 5.12 | — | — | "+ Batch A / Batch B" chip |
| 8.06 | — | — | plate 1 types |
| 11.0 | — | — | highlight '3' on plate 1 |
| 12.48 | — | — | plate 2 begins "Set No." |

## s038
Continues: s037
Section label: PART 2 · Set और उसकी numbering
Idea: …3 Batch B. Some offices get suffixes that name their work: Parcel, PSO, Regd. Packet, TMO.
In: cut · Framing: wide
Layout: plate 2 completes; at 1.91 sub-shot #suffix: heading "काम बताने वाले suffix" y 220; four big suffix tiles 2×2 grid (x 200–940, 980–1720; y 340–600, 640–900) each English 64 px bold.
Sub-shots: #batch 0, #suffix 1.91.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | plate 2 "3 Batch B" types; highlight '3' |
| 1.91 | — | — | shot #suffix heading |
| 6.25 | — | — | tile "Parcel" pops |
| 7.03 | — | — | tile "PSO" |
| 8.23 | — | — | tile "Regd. Packet" |
| 9.87 | — | — | tile "TMO" |

## s039
Continues: s038
Section label: PART 2 · Set और उसकी numbering
Idea: These sets may have a separate number series: Chennai Sorting Parcel Set 2, Bangalore City TMO Set 1.
In: cut · Framing: wide
Layout: tiles shrink to a row at top y 200–320; two example plates y 460–640 and 720–900: "Chennai Sorting Parcel Set 2" (with "Parcel" on yellow band), "Bangalore City TMO Set 1" ("TMO" on yellow band). Label "अलग series" left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tiles move up (shrink) |
| 1.60 | — | — | label "अलग series भी" |
| 4.14 | — | — | plate 1 types; highlight 'Parcel' 5.26 |
| 6.98 | — | — | plate 2 types; highlight 'TMO' 7.74 |
| 9.5 | wide | — | hold |

## s040
Continues: no
Section label: PART 2 · Set और उसकी numbering
Idea: Term 1: Sorting Assistant = RMS officials who are not Supervising Officers, Mail Guards or support staff.
In: cut · Framing: wide
Component: key-term — term "Sorting Assistant" / "छँटाई सहायक"; meaning built as exclusion: three slate pills struck "Supervising Officers", "Mail Guards", "support staff"
Layout: term card x 120–760 y 220–620; meaning card x 820–1800 y 220–620 "RMS के वो officials, जो… नहीं"; exclusion pills row y 700–860.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "दो terms" + empty term card |
| 1.36 | — | — | term types; Hindi 1.9 |
| 3.66 | — | — | meaning line fades |
| 6.26 | — | — | pill "Supervising Officers" + strike |
| 8.06 | — | — | pill "Mail Guards" + strike |
| 9.22 | — | — | pill "support staff" + strike |

## s041
Continues: s040
Section label: PART 2 · Set और उसकी numbering
Idea: Manual calls support staff "Class IV servants". Term 2: Subsidiary Sorting Assistant works only a few hours a day in a sorting office.
In: cut · Framing: wide
Component: key-term — "Subsidiary Sorting Assistant" / "सहायक (अंशकालिक) छँटाई सहायक"? use "सहायक छँटाई सहायक"; meaning "दिन के कुछ ही घंटे काम"
Layout: chip under "support staff" pill: "= Class IV servants" until 4.6; then sub-shot #term2: term card left, meaning card right with a clock showing a short yellow arc.
Sub-shots: #term1 0, #term2 4.62.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term 1 card |
| 2.14 | — | — | chip "= Class IV servants" pops |
| 4.62 | — | — | shot #term2; term types |
| 7.20 | — | — | meaning "sorting office में" |
| 8.84 | — | — | clock arc grows "दिन के कुछ ही घंटे" |

## s042
Continues: s041
Section label: PART 2 · Set और उसकी numbering
Idea: …to help when the set's work is heavy; "Subsidiary" = limited-time help. Then: one mail office can have many sets.
In: cut · Framing: wide
Layout: meaning card line 2 "काम भारी हो, तब मदद"; chip "Subsidiary = सीमित समय की मदद" highlighted. At 8.28 sub-shot #nest: big post-office-icon frame x 200–1720 y 240–960 labelled "Mail office", inside three set boxes "Set 1 · Set 2 · Set 3".
Sub-shots: #term2 0, #nest 8.28.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term 2 card |
| 0.90 | — | — | line "काम भारी हो, तब मदद" |
| 3.70 | — | — | chip; highlight 'सीमित समय' 5.6 |
| 8.28 | — | — | shot #nest: "एक बात साफ़" pill |
| 10.28 | — | — | office frame draws |
| 11.26 | — | — | three set boxes pop stagger 0.15 "कई sets" |

## s043
Continues: s042
Section label: PART 2 · Set और उसकी numbering
Idea: Each sorting set contains departments; office, set, department are three different things.
In: cut · Framing: wide
Layout: Set 1 box grows (others dim); four department tiles appear inside it. At 3.66 three labelled bracket tags at right column x 1480–1800: "Office", "Set", "Department" (English bold + Hindi), each pointing to its level.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | nest |
| 0.48 | — | — | Set 1 outline yellow; others dim |
| 1.88 | — | — | four tiles pop inside Set 1 stagger 0.1 |
| 3.66 | — | — | tag "Office" |
| 4.26 | — | — | tag "Set" |
| 5.28 | — | — | tag "Department" |
| 6.24 | — | — | chip "तीन अलग चीज़ें" stamps |

## s044
Continues: no
Section label: RECAP · PART 1 और 2
Idea: Recap 1 begins: RMS carries mail by rail, road, river and air.
In: wipe from right 0.6 · Framing: wide
Component: recap-card — five rows (moulded from 3–4: rows 64 px high, English term 44 px bold, Hindi 34 px under, fact pill right); flap title "Part 1 और 2" + "RECAP · दोहराव"; seal "5"; rows: 1 "Rail · Road · River · Air" (pill "चारों रास्ते"); 2 "2 kinds of mail office" (pill "Sorting · Transit"; Superintendent / Sr. Superintendent on its Hindi line? no—keep head in row 2's pill? see s045); 3 "Both directions" (pill "Section set · पूरी beat"); 4 "Set No. 1 · zero hours" (pill "या ठीक बाद"); 5 "Batch A · Batch B" (pill "बारी-बारी की रातें")
Layout: envelope card x 160–1760, y 180–1000; flap y 180–330; rows y 360–980, 5 × 124.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap title, rows blank |
| 5.66 | — | — | row 1 text fades |
| 6.76 | — | — | pill parts light: Rail |
| 7.60 | — | — | Road |
| 8.40 | — | — | River |
| 9.10 | — | — | Air; green tick draws on row 1 at 10.0 |

## s045
Continues: s044
Section label: RECAP · PART 1 और 2
Idea: Division head = Superintendent or Senior Superintendent; two kinds of RMS mail offices; the Sorting Mail Office…
In: cut · Framing: wide
Layout: same card; row 2 holds "2 kinds of mail office" with pill "Sorting · Transit". The Superintendent point goes as a small chip on the flap's right "Division head: Superintendent / Sr. Superintendent" (keeps rows at five).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked |
| 0.60 | — | — | flap chip "Division head" fades |
| 2.18 | — | — | "Superintendent" + "/ Sr. Superintendent" 3.66; small green tick on chip 4.6 |
| 5.52 | — | — | row 2 text fades |
| 6.90 | — | — | pill "Sorting · Transit"; tick 7.6 |
| 8.32 | — | — | sub-line under row 2 (Hindi 34 px) "Sorting Mail Office →" fades |

## s046
Continues: s045
Section label: RECAP · PART 1 और 2
Idea: …handles closed forward bags too; a section set works the beat both directions; Set No. 1 at zero hours or just after.
In: cut · Framing: wide
Layout: same card; row 2 sub-line completes "closed forward bags भी (बिना खोले)"; rows 3 and 4.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sub-line completes "closed forward bags भी" |
| 2.60 | — | — | row 3 "Both directions" + Hindi "दोनों दिशाएँ" |
| 4.02 | — | — | pill "Section set · पूरी beat"; tick 6.6 |
| 7.40 | — | — | row 4 "Set No. 1 · zero hours" |
| 10.30 | — | — | pill "या ठीक बाद"; tick 11.6 |

## s047
Continues: s046
Section label: RECAP · PART 1 और 2
Idea: Batch A and Batch B: alternate-night groups of one set.
In: cut · Framing: wide
Layout: same card; row 5.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 5 "Batch A · Batch B" fades |
| 2.20 | — | — | Hindi line "एक ही set के groups" |
| 4.30 | — | — | pill "बारी-बारी की रातें" |
| 5.46 | — | — | green tick row 5; seal pulses |
| 6.6 | wide | — | hold (to cut, ≥1 s after last tick) |

## s048
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Part 3 opens: every set of a Sorting Mail Office has four departments (Vol. VII Rule 1).
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — kicker "PART 3 · भाग 3", title "Four departments" / Hindi "चार departments और काम का बँटवारा", progress "Part 3 of 13 · भाग 3 / 13"; stamp window holds `sorting-case-emblem`, value "03". Second sub-shot: quote-card moulded as a source card (no English quote: Hindi lines only, labelled सार).
Layout: shot #open: title block x 140–1080, stamp x 1200–1720, y 220–860. Shot #rule (4.56): white document card x 160–1760, y 200–900; red source label "Postal Manual Volume VII · Rule 1"; line 1 (52 px) "Sorting Mail Office का हर set → 4 departments"; sand gist panel "सार (gist): मकसद — काम और ज़िम्मेदारी साफ़ बाँटना"; red postmark "RULE 1" right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #open shown: kicker, title, stamp with emblem |
| 1.95 | wide | — | Hindi title underline draws (चार departments) |
| 4.56 | wide | — | cut to #rule: card + line 1 shown |
| 5.38 | wide | — | gist panel fades in; "काम और ज़िम्मेदारी" highlight at 6.25 |
| 8.50 | wide | — | source label highlight; postmark stamps at 10.47 |

## s049
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: The four-departments table begins: Mail Department, in charge HSA.
In: cut · Framing: wide, still
Component: compare-table — three columns (Department · विभाग | In charge · प्रभारी | Main work · मुख्य काम), four rows, no source line; room left below for the trap pill.
Layout: title "Four departments · चार departments" y 210. Table card x 120–1800, y 260–820: header 90 px, rows 4×115 px (y 350–810). Column x: 140–560, 560–1100, 1100–1780. English 44 px bold, Hindi 34 px under. Reserved: pill zone y 860–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + table card with header row shown |
| 0.52 | wide | — | four empty row bands draw (cream/white) |
| 2.68 | wide | — | row 1 col 1: **Mail** / मेल विभाग (words) |
| 3.96 | wide | — | row 1 col 2: **Head Sorting Assistant (HSA)** fades in |

## s050
Continues: s049
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Mail's work; row 2 Sorting Department.
In: cut · Framing: wide, still
Layout: same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table as s049 end |
| 0.66 | wide | — | row 1 col 3: "Receipt · custody · dispatch of mails" / "mails की receipt, custody, dispatch" |
| 2.74 | wide | — | row 2 col 1: **Sorting** / छँटाई विभाग |
| 4.18 | wide | — | row 2 col 2: **Sorting Assistant (SA)** |
| 6.26 | wide | — | row 2 col 3 line 1: "Unregistered articles की sorting" |
| 8.92 | wide | — | row 2 col 3 line 2: "+ उसे दिए गए bags की तैयारी" |

## s051
Continues: s050
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Row 3: Registration Department.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, rows 1–2 filled |
| 0.00 | wide | — | row 3 col 1: **Registration** / रजिस्ट्री विभाग |
| 1.70 | wide | — | row 3 col 2: **Registration Sorting Assistant** |
| 4.42 | wide | — | row 3 col 3: "Registered articles:" |
| 5.84 | wide | — | "receipt · custody · sorting · dispatch" words in, gap 0.7 to match 5.84/6.58/7.48/8.42 |

## s052
Continues: s051
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Row 4: Parcel Department; then the trap starts.
In: cut · Framing: wide, still
Layout: trap pill y 870–950, x 360–1560, sand with slate outline.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table, rows 1–3 filled; row 4 col 1 **Parcel** / पार्सल विभाग |
| 1.44 | wide | — | row 4 col 2: **Parcel Sorting Assistant** |
| 3.30 | wide | — | row 4 col 3: "Parcel mail: receipt · custody · sorting · dispatch" |
| 5.80 | wide | — | "यही चार काम" yellow highlight on row 4 col 3 |
| 7.62 | wide | — | small slate tag "Exam में trap" pops above pill zone |
| 9.92 | wide | — | pill: "Insurance" fades in |

## s053
Continues: s052
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Insurance, Philately, Money Order are not departments.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table full; pill grows: "· Philately" |
| 0.92 | wide | — | "· Money Order — department नहीं" |
| 3.16 | wide | — | slate strike through the three names + slate cross at pill right (गलत); hold 1 s |
| 4.90 | wide | — | grey line under pill: "Insured articles संभालना ≠ अलग department" (fade) |
| 6.74 | wide | — | underline "≠ अलग department" |

## s054
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: 6 Aug 2025: the Department announced one processing for Registered Post and Speed Post.
In: fade 0.4 · Framing: wide, still
Layout: white document card x 160–1760, y 200–940, red top edge; source label "Post Office (Fourth Amendment) Regulations, 2025 · Reg. 2(1)(ma)". Left: two pills y 520 "Registered Post" (x 300) and "Speed Post" (x 900); right: grey postmark slot (x 1500, y 400).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + source label; heading "Registration · रजिस्ट्री" |
| 2.82 | wide | — | line "Department की घोषणा" fades |
| 3.68 | wide | — | red postmark stamps "6 AUG 2025" |
| 6.40 | wide | — | pill **Registered Post** pops |
| 8.00 | wide | — | pill **Speed Post** pops |
| 8.96 | wide | — | both pills move toward centre, join under one bracket "processing एक" |

## s055
Continues: s054
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: From 1 Oct 2025 Registration is a value-added service of Speed Post.
In: cut · Framing: wide, still
Layout: second postmark below the first; key line y 720, 56 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card as before, joined pill |
| 1.52 | wide | — | postmark "1 OCT 2025 · लागू" stamps |
| 3.98 | wide | — | key line **Registration** = |
| 5.18 | wide | — | "Speed Post documents और parcels" types after it |
| 7.86 | wide | — | "की value-added service" fades; highlight band sweeps "value-added service" |

## s056
Continues: s055
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: It gives addressee-specific delivery; department names only show division of work.
In: cut · Framing: wide, still
Layout: chip y 820; gist panel replaced? no — sand bar at y 880–950 inside card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card as s055 end |
| 2.68 | wide | — | soft-yellow chip "addressee-specific delivery · सिर्फ पाने वाले को" |
| 4.70 | wide | — | sand bar slides up: "सार (gist): Departments के नाम = सिर्फ काम का बँटवारा" |
| 7.68 | wide | — | highlight "काम का बँटवारा" |

## s057
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Four departments do not need four officials; work follows the sanctioned establishment.
In: fade 0.4 · Framing: wide, still
Layout: four red department tiles in a row y 240–380 (Mail, Sorting, Registration, Parcel; x 160–1760). Below y 460–600 four grey round "SA" badges. Key-term stamp card x 360–1560, y 680–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | four department tiles shown |
| 2.36 | wide | — | four "SA" badges pop, stagger 0.1 |
| 3.66 | wide | — | slate strike across the badge row + Hindi "4 अलग officials ज़रूरी नहीं" |
| 5.26 | wide | — | line "Sorting Assistants कम हों तो…" fades |
| 7.72 | wide | — | key-term stamp card: **Sanctioned establishment** (words) |

## s058
Continues: s057
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Sanctioned establishment = approved staff; one official can hold two or more departments.
In: cut · Framing: wide, still
Component: key-term — term only (no exam pill, no chain), meaning line under it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout as s057 end |
| 2.00 | wide | — | under term: "मंज़ूर किया गया staff" (44 px Hindi) |
| 4.20 | wide | — | one green-outlined "SA" badge pops at y 530 centre (old row faded) |
| 5.34 | wide | — | ink arrows draw from it to Registration and Parcel tiles |
| 6.18 | wide | — | chip "2 या ज़्यादा departments" |

## s059
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Three cases on screen; case 1: no Parcel SA → Registration SA does Parcel.
In: fade 0.4 · Framing: wide, still
Component: step-list — three numbered white case cards (no green last step), each: condition (left) → who does what (right).
Layout: title "तीन हालात · Fewer officials" y 210. Cards x 140–1780: #c1 y 270–490, #c2 y 520–740, #c3 y 770–990. Condition x 240–900, arrow, result x 1000–1760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + three empty numbered card frames |
| 1.96 | wide | — | #c1 condition: "अलग **Parcel SA** नहीं" |
| 4.88 | wide | — | arrow draws; result "**Registration SA** करता है Parcel का काम" |

## s060
Continues: s059
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Case 2: only two SAs → HSA does Mail + Sorting.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #c1 filled |
| 0.98 | wide | — | #c2 condition: "सिर्फ 2 Sorting Assistants" |
| 2.94 | wide | — | arrow; result line 1 "**HSA:** Mail" |
| 6.30 | wide | — | "+ Sorting" adds after it (highlight) |

## s061
Continues: s060
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: The second SA does Registration + Parcel; case 3: selection-grade HSA → Mail Sorting Assistant.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #c1–#c2 |
| 0.00 | wide | — | #c2 result line 2: "दूसरा SA:" |
| 1.90 | wide | — | "Registration + Parcel" |
| 5.14 | wide | — | #c3 condition: "**HSA** selection grade का" |
| 8.48 | wide | — | arrow; result "**Mail Sorting Assistant** बनाया जाता है" |

## s062
Continues: s061
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Who the Mail SA is and what he gets; then: no sorting on trains.
In: cut · Framing: wide, still
Layout: shot #cases (s061 layout); shot #train (10.07): `rail-wagon-icon` scale 2.2 centred x 960, y 620; small `sorting-case-emblem` scale 0.5 above it at x 1300, y 330.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #cases; #c3 small grey line "senior SA या SA" at 0.56 |
| 3.78 | wide | — | #c3 chips: "receipt + dispatch" |
| 6.66 | wide | — | chip "bags खोलना-बंद करना" |
| 10.07 | wide | — | cut to #train: wagon shown |
| 11.19 | wide | — | emblem fades beside it |
| 12.95 | wide | — | slate cross over emblem; caption "Trains में sorting नहीं" |

## s063
Continues: s062
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Moving transit work ≠ stationary sorting office work; then MDW introduced.
In: cut · Framing: wide, still
Component: key-term — term **MDW**, full name, translation "कार्य वितरण ज्ञापन"; no chain.
Layout: shot #split: wagon left x 200–760 "चलता transit", emblem right x 1160–1720 "एक जगह · sorting office", big ≠ centre. Shot #mdw (6.35): key-term stamp card x 300–1620, y 300–800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #split: wagon left (moved from centre), caption "चलता transit" |
| 2.24 | wide | — | emblem right + caption "एक जगह · sorting office" |
| 4.76 | wide | — | ≠ pops |
| 6.35 | wide | — | cut to #mdw: stamp card |
| 6.49 | wide | — | "Memorandum of Distribution of Work" words |
| 9.81 | wide | — | **MDW** stamps big; translation fades at 10.3 |

## s064
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: MDW says what each official does; Superintendent issues it when there is more than one official.
In: fade 0.4 · Framing: wide, still
Layout: `invoice-sheet` scale 1.6 at x 200–680, y 230–870, header "MDW". Right text column x 820–1760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | MDW sheet shown |
| 1.64 | wide | — | right line 1: "हर official को क्या करना है" |
| 3.90 | wide | — | line 2: "Office / section में 1 से ज़्यादा official" |
| 7.40 | wide | — | arrow; red postmark "जारी · Superintendent" stamps at 8.82 |

## s065
Continues: s064
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: For a single-official office: memorandum of duties if needed; then what MDW contains (items 1–2).
In: cut · Framing: wide, still
Layout: shot #single as s064 with a third line; shot #list (7.52): white card x 160–1760, y 220–960 titled "MDW में क्या?" with three rows of 160 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s064 layout; line 3 "अकेला official → ज़रूरत हो तो" |
| 4.38 | wide | — | "**memorandum of duties**" chip |
| 7.52 | wide | — | cut to #list: title card |
| 9.52 | wide | — | row 1: "हर official की duties" |
| 11.86 | wide | — | row 2: "Sets के attendance hours" |

## s066
Continues: s065
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Item 3: for a section starting at a station, the set's arrival time at the station.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #list rows 1–2 |
| 0.00 | wide | — | row 3 label pill "Section (station से train)" |
| 4.48 | wide | — | row 3 text "set के station पहुँचने का समय" |
| 7.16 | wide | — | small grey "Sorting office के लिए →" at card foot |

## s067
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: MDW for a sorting office: which SA checks and packs which bags; important bags to seniors.
In: cut · Framing: wide, still
Layout: two-column white card x 140–1780, y 220–960: left "Sorting office के लिए" (x 160–950), right "Section के लिए" (x 970–1760, empty header now). `special-mail-bag` ×3 scale 0.35 in left column y 420.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with both column headers |
| 0.58 | wide | — | left item 1: "कौन-सा SA, किन bags" + three bags pop |
| 3.08 | wide | — | "जाँचे + pack करे" |
| 5.38 | wide | — | item 2: "ज़्यादा ज़रूरी bags →" |
| 7.32 | wide | — | "senior SAs" highlight |

## s068
Continues: s067
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Including HSA; for a section: van weight balanced and cage transit bags listed.
In: cut · Framing: wide, still
Layout: right column: small `rail-wagon-icon` scale 0.6 at y 450.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left column full; "(HSA समेत)" appends at 0.00 |
| 2.10 | wide | — | right column: wagon draws |
| 3.08 | wide | — | item 1: "van में वज़न बराबर, bags का इंतज़ाम" |
| 7.38 | wide | — | item 2: "**prescribed cage transit bags** का ब्योरा" |

## s069
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Who drafts MDW: for mail office/section, Inspector drafts and sends to Superintendent.
In: fade 0.4 · Framing: wide, still
Component: mail-flow — two rows of three stops instead of five: row A "Mail office / section → Inspector (draft) → Superintendent", row B "Record Office → Record Officer (draft)".
Layout: question y 220; row A y 380–560; row B y 680–860; stops x 300, 960, 1620.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question "MDW का पहला draft कौन बनाता है?" |
| 3.16 | wide | — | row A stop 1 "Mail office / section" |
| 5.34 | wide | — | stop 2 **Inspector** + chip "draft" |
| 7.24 | wide | — | arrow draws; stop 3 **Superintendent** |
| 9.38 | wide | — | row B stop 1 "Record Office" |

## s070
Continues: s069
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: For a Record Office the Record Officer drafts it; its contents.
In: cut · Framing: wide, still
Layout: row B chips y 900 (four small sand chips x 400–1760); row A dims to grey.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row B stop 2 **Record Officer** + "draft" |
| 2.50 | wide | — | chip "office hours" |
| 3.76 | wide | — | chip "office duties" |
| 5.02 | wide | — | chip "attend की trains" |
| 7.02 | wide | — | chip "platform duties" |

## s071
Continues: no
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Copies go to three places; exam trap: Inspector drafts.
In: cut · Framing: wide, still
Layout: shot #copies: `invoice-sheet` "MDW" centre-left x 220; three arrows to tiles x 1150–1750 at y 300, 540, 780. Shot #trap (7.31) — Component: exam-trap — banner "Draft ≠ Issue"; two cards: **DRAFT · मसौदा** = Inspector, **ISSUE · जारी** = Superintendent (yellow border = trap); no stamp numbers.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #copies: MDW sheet |
| 0.86 | wide | — | tile "Record Office" + arrow |
| 2.14 | wide | — | tile "Mail office / section" |
| 4.34 | wide | — | tile "संबंधित Inspector" |
| 7.31 | wide | — | cut to #trap: banner |
| 10.47 | wide | — | DRAFT card fills **Inspector** |

## s072
Continues: s071
Section label: PART 3 · चार departments और काम का बँटवारा
Idea: Issue is by the Superintendent; making and issuing are two responsibilities.
In: cut · Framing: wide, still
Layout: sand remember bar y 880–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap layout |
| 0.94 | wide | — | ISSUE card fills **Superintendent**; yellow border draws |
| 2.86 | wide | — | remember bar: "Draft: Inspector · Issue: Superintendent" |
| 4.70 | wide | — | Hindi under it: "बनाना ≠ जारी करना"; hold 1 s to cut |

## s073
Continues: no
Section label: PART 4 · Head Sorting Assistant
Idea: Part 4: HSA, head of the sorting set, usually holds the Mail Department.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — "PART 4 · भाग 4", title "Head Sorting Assistant", Hindi "प्रधान छँटाई सहायक (HSA)", progress 4 / 13; stamp window `sorting-case-emblem`, value "04".
Layout: title x 140–1080; stamp x 1200–1720; chips y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, English title, stamp shown |
| 2.04 | wide | — | **HSA** pill pops next to title |
| 3.44 | wide | — | subtitle "sorting set का मुखिया" |
| 6.32 | wide | — | chip "आम तौर पर: **Mail Department**" |

## s074
Continues: no
Section label: PART 4 · Head Sorting Assistant
Idea: HSA's main work: receive, keep safe, send; open inward bags, close the set's bags.
In: cut · Framing: wide, still
Photo: canvas-mail-bags — paper cut-out x 140–760, y 240–700, tilt -1.5°, caption "Mail bags". If missing: three `special-mail-bag` scale 0.7 there.
Layout: right x 860–1780: three verb pills y 260 (लेना → सुरक्षित रखना → भेजना); two cards y 480–900: "Office के नाम आए bags: खोलना" / "Set के बनाए bags: बंद करना".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | photo + heading "HSA का मुख्य काम" |
| 1.38 | wide | — | pill "लेना" |
| 2.64 | wide | — | arrow + "सुरक्षित रखना" |
| 4.38 | wide | — | arrow + "भेजना" |
| 5.18 | wide | — | card 1 "आए bags → खोलना" |
| 7.92 | wide | — | card 2 "Set के bags → बंद करना" |

## s075
Continues: no
Section label: PART 4 · Head Sorting Assistant
Idea: HSA does not open or close registered, registered packet and parcel bags; they belong to their departments.
In: cut · Framing: wide, still
Layout: three bags in a row y 300–680: `special-mail-bag` tag "Regd." (x 380), `special-mail-bag` tag "Regd. Packet" (x 960), `parcel-bag` tag "Parcel" (x 1540), scale 0.8. Department labels y 760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "HSA नहीं खोलता" shown |
| 0.28 | wide | — | bag 1 pops |
| 1.84 | wide | — | bag 2 pops |
| 3.96 | wide | — | bag 3 pops |
| 5.48 | wide | — | slate crosses draw on each tag; "न खोलना, न बंद करना" |
| 8.74 | wide | — | labels: "Registration" under 1–2, "Parcel" under 3 |

## s076
Continues: s075
Section label: PART 4 · Head Sorting Assistant
Idea: Head of the Circle may relax this; question: when does HSA's responsibility begin?
In: cut · Framing: wide, still
Layout: shot #bags (s075) + red postmark slot x 1600, y 900; shot #q (4.82): question card x 260–1660, y 380–700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three bags with crosses |
| 1.34 | wide | — | postmark "Head of the Circle · ढील दे सकता है" stamps |
| 4.82 | wide | — | cut to #q: "HSA की ज़िम्मेदारी" |
| 6.52 | wide | — | "कब शुरू होती है?" fades |

## s077
Continues: no
Section label: PART 4 · Head Sorting Assistant
Idea: Responsibility begins when mail comes from a section/carrier or the set makes it.
In: cut · Framing: wide, still
Component: timeline — one horizontal bar x 200–1720, y 540; START card above left, END card above right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bar + "HSA की ज़िम्मेदारी" label; START flag |
| 0.48 | wide | — | START card line 1: "section या carrier से mail मिले" |
| 3.74 | wide | — | line 2: "या set खुद बनाए" |
| 5.70 | wide | — | bar grows to the right (dur 2) |
| 7.28 | wide | — | END flag; card line 1 "दूसरे department को सौंपे" at 9.38 |

## s078
Continues: s077
Section label: PART 4 · Head Sorting Assistant
Idea: …or sent towards destination; then nine points in three groups.
In: cut · Framing: wide, still
Layout: shot #line (s077); shot #nine (4.58): title y 210 "HSA पक्का करे: 9 बातें"; three column cards x 140–700, 680–1240, 1220–1780 → (spaced 140–680, 690–1230, 1240–1780), y 290–980, headers red / amber / deep red.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline |
| 1.62 | wide | — | END line 2: "या destination की ओर भेजी जाए" |
| 4.58 | wide | — | cut to #nine: title |
| 10.24 | wide | — | three column headers pop, stagger 0.3: "1 जाँच + पहुँचाना", "2 Sorting + packing", "3 बंदी, report, papers" |

## s079
Continues: s078
Section label: PART 4 · Head Sorting Assistant
Idea: The nine points land group by group (full list).
In: cut · Framing: wide, still
Layout: items 36 px Hindi, two lines max, 120 px apart. Earlier group dims to supporting grey when the next starts.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.72 | wide | — | col 1: "आए bags की पूरी जाँच" |
| 2.60 | wide | — | col 1: "Regd., regd. packet, parcel, insured bags तुरंत सही department को" |
| 5.32 | wide | — | col 1 dims; col 2: "अपने unregistered articles की सही sorting" |
| 6.08 | wide | — | col 2: "लौटे bags सही outward bags में" |
| 7.46 | wide | — | col 2: "Mail सही packed, transit bags में सही bags" |
| 9.32 | wide | — | col 2 dims; col 3: "Bags मज़बूती से बंद, सही label, सही seal" |
| 9.94 | wide | — | col 3: "फटा या बेकार bag नहीं" |
| 11.14 | wide | — | col 3: "Irregularity तुरंत पकड़ना और report" |

## s080
Continues: s079
Section label: PART 4 · Head Sorting Assistant
Idea: Last point (work papers); then insured bags: HSA present at every opening.
In: cut · Framing: wide, still
Layout: shot #nine; shot #ins (3.45): `insured-letter-bag` scale 1.3 at x 360–830, y 300–870; right x 960–1780 text and chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all three columns (cols 1–2 grey) |
| 1.06 | wide | — | col 3: "Work papers पूरे और सही"; all items back to ink at 1.6 |
| 3.45 | wide | — | cut to #ins: insured bag + heading **Insured bags** |
| 6.09 | wide | — | line "खुद मौजूद रहना ज़रूरी" |
| 7.69 | wide | — | line "हर आए insured bag खुलते समय" |
| 9.91 | wide | — | green chip "**HSA** मौजूद" |

## s081
Continues: s080
Section label: PART 4 · Head Sorting Assistant
Idea: Or the insured parcel branch's in-charge, the LSG Supervisor, who checks the parcel count.
In: cut · Framing: wide, still
Layout: second chip under the first; three `parcel-box-icon` scale 0.35 at y 780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #ins as before |
| 2.28 | wide | — | chip "या insured parcel branch का in-charge" |
| 3.02 | wide | — | **Lower Selection Grade Supervisor** (44 px) |
| 6.10 | wide | — | "= **LSG Supervisor**" pill |
| 9.56 | wide | — | three parcels pop, stagger 0.2; green tick "गिनती सही" at 10.78 |

## s082
Continues: s081
Section label: PART 4 · Head Sorting Assistant
Idea: Parcel SA checks them at once; every outward insured bag is closed and sealed in his presence.
In: cut · Framing: wide, still
Layout: right side clears to a new card (old chips dim); second `insured-letter-bag` scale 0.8 at x 1500, y 450 with arrow → (outward).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | as s081 end |
| 0.36 | wide | — | line "**Parcel SA**: तुरंत जाँच" under parcels |
| 3.98 | wide | — | outward bag + arrow "outward" |
| 6.26 | wide | — | "उसके सामने बंद + seal" ; seal pulse at 7.58 |
| 8.48 | wide | — | green tick "Contents सही" |
| 10.88 | wide | — | green tick "कोई छेड़छाड़ नहीं" |

## s083
Continues: no
Section label: PART 4 · Head Sorting Assistant
Idea: Weighing rule: Parcel SA weighs every insured bag, inward and outward, and every parcel taken out.
In: cut · Framing: wide, still
Photo: post-office-counter-scale — small cut-out x 140–560, y 640–960, tilt 2°, caption "Counter scale" (optional; drop if it crowds).
Layout: `weighing-scale-icon` scale 1.5 at x 620–1130, y 380–830 with `insured-letter-bag` scale 0.6 on its platform. Right column x 1250–1780: three tick rows.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Weighing का नियम · तौलना" + scale |
| 2.86 | wide | — | "**Parcel SA** तौलता है"; bag placed on platform (place) |
| 6.78 | wide | — | row "आने वाला bag" + green tick |
| 7.82 | wide | — | row "जाने वाला bag" + tick |
| 9.14 | wide | — | row "निकला हर parcel" + tick; `parcel-box-icon` small beside it |

## s084
Continues: s083
Section label: PART 4 · Head Sorting Assistant
Idea: All in the presence of HSA or LSG Supervisor; then general supervision: every SA answerable for his own work.
In: cut · Framing: wide, still
Layout: shot #weigh (s083) + postmark slot bottom right; shot #sup (5.84): heading y 230, statement card x 260–1660, y 420–780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #weigh |
| 0.90 | wide | — | red postmark "Weighed before HSA · या LSG Supervisor" stamps (rot -6) |
| 5.84 | wide | — | cut to #sup: "General supervision · सामान्य निगरानी" |
| 7.54 | wide | — | card: "हर Sorting Assistant →" |
| 8.86 | wide | — | "अपने सौंपे काम के लिए खुद जवाबदेह"; underline "खुद" at 10.58 |

## s085
Continues: s084
Section label: PART 4 · Head Sorting Assistant
Idea: HSA supervises all departments; the set must run by the rules.
In: cut · Framing: wide, still
Layout: card moves up to y 230–400 (smaller); HSA red badge x 960, y 520; four department tiles y 760 (x 300, 740, 1180, 1620).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | SA statement card |
| 0.88 | wide | — | **HSA** badge pops |
| 1.88 | wide | — | four tiles + ink lines draw from badge, stagger 0.15 |
| 5.72 | wide | — | sand bar "Set नियमों से चले — HSA की ज़िम्मेदारी" y 930 |

## s086
Continues: s085
Section label: PART 4 · Head Sorting Assistant
Idea: Delegating work doesn't end supervision; HSA/LSG Supervisor test SAs' sorting-list knowledge.
In: cut · Framing: wide, still
Layout: shot #tree (s085); shot #test (5.38): `registered-list-sheet` scale 1.4 at x 700–1150, y 260–850, band "SORTING LIST"; left label HSA / LSG Supervisor pills.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tree; line "काम सौंपा" on one tile (fade) |
| 2.06 | wide | — | chip "supervision की ज़िम्मेदारी खत्म नहीं" ; underline "नहीं" at 4.10 |
| 5.38 | wide | — | cut to #test: pill **HSA** |
| 7.08 | wide | — | pill "या **LSG Supervisor**" |
| 9.84 | wide | — | list sheet draws; caption "समय-समय पर जाँच: sorting list का ज्ञान" at 11.36 |

## s087
Continues: no
Section label: PART 4 · Head Sorting Assistant
Idea: A new assistant (temporary or permanent): HSA explains duties before work starts and ensures B orders are known.
In: cut · Framing: wide, still
Layout: grey round "नया SA" badge x 300, y 450; tags under it; right step cards x 720–1780 y 280, 520, 760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | badge "नया assistant" |
| 1.74 | wide | — | tags "temporary" / "permanent" (2.82) |
| 3.70 | wide | — | card 1: "काम शुरू करने से पहले" |
| 5.36 | wide | — | "**HSA** duties समझाता है" |
| 10.08 | wide | — | card 2: "**Guidance book** · B orders" |

## s088
Continues: s087
Section label: PART 4 · Head Sorting Assistant
Idea: …and the needed TB orders of guard books; HSA/LSG Supervisor directly answerable for Sorting Department.
In: cut · Framing: wide, still
Layout: shot #new; shot #direct (4.31): red tile "Sorting Department" x 960, y 330; two pills under y 560; stamp slot y 800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #new cards 1–2 |
| 0.82 | wide | — | card 3: "**Guard books** · ज़रूरी TB orders" |
| 4.31 | wide | — | cut to #direct: Sorting Department tile |
| 6.93 | wide | — | pill **HSA** |
| 8.85 | wide | — | pill "या **LSG Supervisor**" |
| 10.53 | wide | — | line "सीधे और खास तौर पर" |

## s089
Continues: s088
Section label: PART 4 · Head Sorting Assistant
Idea: Directly answerable; when free, he helps sort unregistered articles; MDW may give HSA some bags.
In: cut · Framing: wide, still
Layout: right of #direct: small `sorting-case` scale 0.45 at x 1500, y 470; bottom `invoice-sheet` "MDW" scale 0.6 at x 300, y 760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #direct |
| 0.50 | wide | — | red postmark "जवाबदेह" stamps |
| 1.42 | wide | — | sorting case draws; caption "फ़ुर्सत में: unregistered sorting में हाथ बँटाना" at 4.08 |
| 7.90 | wide | — | MDW sheet + arrow "कुछ bags → HSA" at 9.78 |

## s090
Continues: s089
Section label: PART 4 · Head Sorting Assistant
Idea: He is personally responsible for those bags; SA rules apply unless clearly inconsistent.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | layout as s089 end |
| 2.08 | wide | — | beside MDW arrow: "**personally** ज़िम्मेदार" (highlight) |
| 4.74 | wide | — | line "उस काम पर: SA के नियम लागू" |
| 7.48 | wide | — | grey "(जहाँ साफ़ तौर पर बेमेल न हों)" |

## s091
Continues: no
Section label: PART 4 · Head Sorting Assistant
Idea: Attendance: HSA arrives on time and sees staff arrive on time.
In: fade 0.4 · Framing: wide, still
Layout: in-scene ink clock icon (cream face, no numbers, two hands) x 480, y 520, r 200; right list x 900–1780 y 340, 540, 740.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Attendance · हाज़िरी" + clock |
| 1.80 | wide | — | row 1 "**HSA** तय समय पर office" + green tick |
| 6.24 | wide | — | row 2 "staff समय पर" + tick |

## s092
Continues: s091
Section label: PART 4 · Head Sorting Assistant
Idea: Neatly dressed; each set has an attendance register with names and posts in MDW order.
In: cut · Framing: wide, still
Layout: shot #att (s091 + row 3); shot #reg (1.36): `invoice-sheet` "MDW" x 160–560, y 280–820; `form-register` scale 1.6 x 760–1660, y 260–870, header-left "Attendance Register"; rows 1–4 numbered in both.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 "साफ़-सुथरे कपड़े" + tick |
| 1.36 | wide | — | cut to #reg: register draws |
| 4.76 | wide | — | register rows "नाम · पद" 1–4 |
| 6.38 | wide | — | MDW fades in left; dotted lines join rows 1–4, stagger 0.2 |
| 8.50 | wide | — | caption "उसी क्रम में, जो MDW में" |

## s093
Continues: s092
Section label: PART 4 · Head Sorting Assistant
Idea: Officials sign against their names, and on the daily report in the same order.
In: cut · Framing: wide, still
Layout: small `invoice-sheet` "Daily report" scale 0.8 at x 1700, y 600.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #reg |
| 1.80 | wide | — | ink sign scribbles write on rows 1–4, stagger 0.15 |
| 3.30 | wide | — | daily report sheet slides from right; same four scribbles write at 4.72 |

## s094
Continues: no
Section label: RECAP · PART 3 और 4
Idea: Recap 2 card; keyword 1: the four departments.
In: wipe from right 0.6 · Framing: wide, still
Component: recap-card — five rows (screen notes allow 4–5), seal "5", title "PART 3 और 4"; each row: English term bold + Hindi beneath, yellow fact pill right, green tick.
Layout: envelope card x 140–1780, y 180–1000; flap y 180–300; rows 130 px (y 320–970).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card, flap, "RECAP · दोहराव", seal |
| 5.80 | wide | — | row 1: **4 departments** / चार विभाग |
| 8.12 | wide | — | pill "Mail · Sorting · Registration · Parcel" reveals left→right to 10.60 |
| 10.60 | wide | — | row 1 tick draws |

## s095
Continues: s094
Section label: RECAP · PART 3 और 4
Idea: Keywords 2–3: two-SA set; MDW draft vs issue.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, row 1 ticked |
| 0.38 | wide | — | row 2: **2 SAs वाला set** / दो सहायक |
| 2.66 | wide | — | pill "HSA: Mail + Sorting"; tick at 5.08 |
| 6.34 | wide | — | row 3: **MDW** / कार्य वितरण ज्ञापन |
| 7.78 | wide | — | pill "Draft: Inspector · Issue: Superintendent"; tick at 10.94 |

## s096
Continues: s095
Section label: RECAP · PART 3 और 4
Idea: Keywords 4–5: HSA supervises and helps; insured bags weighed before HSA or LSG Supervisor.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked |
| 0.00 | wide | — | row 4: **HSA** / सभी departments की supervision |
| 3.84 | wide | — | pill "फ़ुर्सत में sorting"; tick at 6.24 |
| 6.48 | wide | — | row 5: **Insured bags + parcels** / तौले जाते हैं |
| 9.92 | wide | — | pill "HSA या LSG Supervisor के सामने" |
| 15.02 | wide | — | row 5 tick; hold to cut |
## s097
Continues: no
Section label: PART 5 · Sorting Assistant का काम
Idea: Part 5 opens; the Sorting Assistant sorts unregistered articles, which come from three places.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — 'PART 5 · भाग 5', English title "Sorting Assistant" with Hindi "का काम" in red, subtitle "Unregistered articles · sorting और bags", dots "Part 5 of 13"; stamp window holds `sorting-case-emblem`, value '05'.
Layout: sub-shot #opener (title left x 140–1040, stamp right x 1180–1700, y 240–900). Sub-shot #sources: header "Unregistered articles" bold 64 px (Hindi "बिना registration वाले articles" 44 px) top y 220; three white source cards 480×300 at x 140 / 720 / 1300, y 420, each an ink icon + Hindi line 48 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shots: #opener at 0; title, stamp, emblem already on; yellow underline `draw` under Hindi title 0.3 |
| 1.24 | wide | — | `highlight` "Sorting Assistant" title line |
| 4.04 | wide | — | shot #sources: header on; `pop` badge "3 जगह से" at 4.34 |
| 5.84 | wide | — | card 1 `pop`: post-box icon + "office में post हुए" |
| 7.18 | wide | — | card 2 `pop`: HSA desk icon (sand pill "HSA") + "HSA के सौंपे" |

## s098
Continues: s097
Section label: PART 5 · Sorting Assistant का काम
Idea: The third source, his second job (preparing his mail bags), and where his responsibility begins.
In: cut · Framing: wide, still
Layout: same #sources layout; third card at x 1300. At 2.64 sub-shot #job: left a `mail-bundle` (scale 0.9) at x 240–560, arrow right to two `special-mail-bag` (scale 0.6) at x 1300–1700, y 420–760; caption under "अपने हिस्से के mail bags, dispatch के लिए" 48 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | two source cards still on |
| 0.44 | wide | — | card 3 `pop`: special-mail-bag icon + "office के नाम आए bags में" |
| 2.64 | wide | — | shot #job: bundle on; caption "साथ में" kicker 44 px grey |
| 4.66 | wide | — | bags `pop` stagger 0.2 |
| 5.76 | wide | — | arrow `draw` bundle → bags, label "dispatch" bold |
| 8.27 | wide | — | caption line 2 `fade`: "ज़िम्मेदारी: articles मिलने से…" 48 px, `highlight` words "articles मिलने से" at 9.55 |

## s099
Continues: no
Section label: PART 5 · Sorting Assistant का काम
Idea: His responsibility runs from receiving articles to handing them to HSA for dispatch — on time.
In: cut · Framing: wide, still
Layout: responsibility bar across the frame: white card x 140–1780, y 300–620; left end green dot "शुरू: articles मिलना" (Hindi 48 px), right end red flag "खत्म: HSA को सौंपना" with sand pill "HSA"; bar `grow` between. Below y 700–900: two chips, "सही sorting ✓" and "समय पर HSA तक ✓".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card and left end "articles मिलना" already on |
| 0.30 | wide | — | bar `grow` x origin left dur 2.0 |
| 2.08 | wide | — | right end `pop` "HSA को सौंपना (dispatch के लिए)" |
| 4.50 | wide | — | chip 1 `pop`: "सही sorting" + green tick `draw`; under it grey "काफ़ी नहीं" at 4.82 |
| 6.08 | wide | — | chip 2 `pop`: clock icon + "dispatch के समय पर HSA तक" |
| 9.32 | wide | — | `underline` "समय पर" yellow |

## s100
Continues: no
Section label: PART 5 · Sorting Assistant का काम
Idea: Key term Station bundle: articles all delivered by the office the bundle goes to; made when more than 15.
In: fade 0.4 · Framing: wide, ends push-in 1.05 on #count, returns at cut (s101 continues at wide)
Component: key-term — left red stamp card "Station bundle" (Hindi "स्टेशन बंडल"), right white meaning card; replace the chain with a `mail-bundle` going to a `post-office-icon`.
Layout: stamp card x 120–720, y 230–620; meaning card x 780–1800, y 230–620 (2 Hindi lines 46 px); bottom band y 680–960: `mail-bundle` (scale 0.8) at x 300, arrow → `post-office-icon` (scale 0.8) at x 900, big count badge #count "15 से ज़्यादा" at x 1300–1780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "अब bundles" 56 px red top-left of content |
| 1.24 | wide | — | stamp card `pop` "Station bundle", Hindi fades 1.74 |
| 3.10 | wide | — | meaning line 1 `fade`: "वो articles जो उसी office से deliver होंगे…" |
| 4.98 | wide | — | bundle `pop`, arrow `draw` 6.50, post office `pop` 6.80 "जहाँ bundle जा रहा है" |
| 9.88 | wide | — | meaning line 2 `fade`: "unregistered letter mail, एक Post Office के लिए" |
| 11.68 | {on:'#count', zoom:1.05} | — | #count `stamp` "15 से ज़्यादा" yellow band |
| 13.80 | wide | — | camera back to wide |

## s101
Continues: s100
Section label: PART 5 · Sorting Assistant का काम
Idea: Paid or unpaid alike makes a station bundle; the wording is "15 से ज़्यादा", not "15 या ज़्यादा".
In: cut · Framing: wide, still
Layout: same key-term layout; at 6.80 sub-shot #trap replaces the bottom band only (bottom y 680–960): left slate card "15 या ज़्यादा" (to be struck), right green card "15 से ज़्यादा"; the upper cards stay.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | all of s100 on |
| 0.40 | wide | — | meaning chips `pop` stagger 0.9: "paid" · "unpaid / कम paid" under the meaning card |
| 5.06 | wide | — | `pulse` stamp card |
| 6.80 | wide | — | shot #trap: green card "15 से ज़्यादा" (#more) on at right with kicker "शब्द याद रखिए" |
| 8.02 | wide | — | `highlight` "से ज़्यादा" on #more |
| 9.96 | wide | — | slate card "15 या ज़्यादा" `fade` at left |

## s102
Continues: s101
Section label: PART 5 · Sorting Assistant का काम
Idea: "15 या ज़्यादा" is wrong; paid and unpaid station bundles stay separate; express and deferred bundles where prescribed.
In: cut · Framing: wide, still
Layout: at 0.68 strike on slate card; hold ≥1 s; then sub-shot #kinds (fresh full layout): two side cards "Paid" / "Unpaid" each with a `mail-bundle` (scale 0.6) x 160–860 and x 1060–1760, y 260–640 with a vertical divider; bottom row y 720–960: two pills "Express" (Hindi "एक्सप्रेस") and "Deferred" (Hindi "डेफ़र्ड").
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | trap band on |
| 0.68 | wide | — | `strike` slate "15 या ज़्यादा" + slate cross `draw`; green tick `draw` on #more |
| 1.80 | wide | — | hold (trap pause ≥1 s) |
| 2.96 | wide | — | shot #kinds: Paid card + bundle on, Unpaid card `pop` 3.10 |
| 4.66 | wide | — | divider `draw`, label "अलग-अलग" 52 px |
| 7.70 | wide | — | pill "Express sorting bundle" `pop` |
| 8.68 | wide | — | pill "Deferred sorting bundle" `pop`; small grey "जहाँ prescribed हो" |

## s103
Continues: s102
Section label: PART 5 · Sorting Assistant का काम
Idea: Express is sorted on arrival, deferred can wait; every bundle is tied firmly with a check-slip on top.
In: cut · Framing: wide, still
Layout: sub-shot #kinds as s102 but meanings appear under the two pills (Hindi 46 px). At 7.08 shot #tie: one big `mail-bundle` (scale 1.6) centred x 960, y 640, a `check-slip` (scale 1.4) to land on top; caption "मज़बूती से बँधा" 52 px under.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #kinds on, Express pill `pulse` |
| 1.28 | wide | — | under Express `fade` "मिलते ही sort" |
| 3.36 | wide | — | `pulse` Deferred pill |
| 4.76 | wide | — | under Deferred `fade` "बाद में निपटाया जा सकता है" |
| 7.08 | wide | — | shot #tie: big bundle on |
| 7.64 | wide | — | string `pulse`; caption `fade` "मज़बूती से बँधा" |
| 9.72 | wide | — | `fall` #check-slip onto bundle top, by 220 |

## s104
Continues: s103
Section label: PART 5 · Sorting Assistant का काम
Idea: The check-slip must be correctly filled; with two or more SAs these general duties belong to the Senior Sorting Assistant.
In: cut · Framing: wide, still
Layout: #tie layout moved to the left half (new shot #duty: bundle scale 1.2 at x 520, check-slip on it with handwritten Caveat lines, label "Check-slip" bold + "चेक-स्लिप"); right half x 1020–1800, y 280–900 a white card: "Set में 2+ Sorting Assistants" → red pill "Senior Sorting Assistant" with Hindi "वरिष्ठ छँटाई सहायक".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot #duty: bundle + slip on left |
| 0.32 | wide | — | slip lines `write` dur 0.9 |
| 1.36 | wide | — | label "Check-slip · सही भरी" `fade`, green tick |
| 2.84 | wide | — | right card `pop` "2 या ज़्यादा Sorting Assistants" |
| 5.94 | wide | — | line "general duties" `fade` |
| 7.28 | wide | — | red pill "Senior Sorting Assistant" `pop`, Hindi under 7.80 |

## s105
Continues: no
Section label: PART 5 · Sorting Assistant का काम
Idea: The sorting list: every SA must know it fully, starting with which mails come and go at each receipt and dispatch.
In: fade 0.4 · Framing: wide, still
Layout: left `registered-list-sheet` (scale 1.6, x 160–680, y 220–900), band lettered "Sorting list"; right a content card x 780–1800 with up to four numbered items (Hindi 46 px), built over s105–s107.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list sheet on, band words "Sorting list" |
| 0.60 | wide | — | Hindi "छँटाई सूची" `fade` under the band |
| 3.02 | wide | — | heading on right card "पूरी तरह आनी चाहिए" 56 px, `underline` "पूरी" |
| 6.00 | wide | — | item 1 `pop`: "हर receipt और dispatch पर कौन-सी mails आनी-जानी हैं" |

## s106
Continues: s105
Section label: PART 5 · Sorting Assistant का काम
Idea: The list also holds all Head Post Offices of India and the Sub and Branch Offices of the Division's HO groups.
In: cut · Framing: wide, still
Layout: same as s105; items 2 and 3 below item 1 (row height 150).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sheet, heading, item 1 on |
| 1.93 | wide | — | item 2 `pop`: "भारत के सभी Head Post Offices के नाम" |
| 4.12 | wide | — | item 3 `pop` line 1: "Divisional Superintendent के तय HO groups के…" |
| 6.78 | wide | — | `highlight` "HO groups" |

## s107
Continues: s106
Section label: PART 5 · Sorting Assistant का काम
Idea: …their Sub and Branch Offices, and PIN Codes of all PIN sorting districts; each assistant gets his own copy on receipt.
In: cut · Framing: wide, still
Layout: same; item 3 gains line 2; item 4 added; items 1–3 fade to grey at 5.97; a small receipt chip (sand slip, "receipt") slides beside the sheet.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | items 1–3 on |
| 0.01 | wide | — | item 3 line 2 `fade`: "…Sub और Branch Offices" |
| 2.95 | wide | — | item 4 `pop`: "सभी PIN sorting districts के PIN Codes" |
| 5.97 | wide | — | items 1–4 `color` to #6f6a63 |
| 6.29 | wide | — | sheet `pulse`; label "अपनी copy" 48 px beside it `fade` 8.59 |

## s108
Continues: s107
Section label: PART 5 · Sorting Assistant का काम
Idea: Copy given on receipt; he keeps it correct and updated; the Record Officer checks it at Record Office attendance.
In: cut · Framing: wide, still
Layout: right card's items replaced by a new shot #care: three stacked rows x 780–1800 (receipt chip row, "सही और updated" row, "Record Officer जाँचता है" row with a round postmark "CHECK").
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot #care: sheet stays left; row 1 sand slip `slide` from right "receipt पर मिलती है" |
| 2.50 | wide | — | row 2 `pop` "सही और updated रखनी है", green tick at 3.84 |
| 4.98 | wide | — | row 3 `fade` "Record Office की attendance पर" |
| 6.98 | wide | — | red pill "Record Officer" `pop`; postmark `stamp` "जाँच" 8.44 |

## s109
Continues: s108
Section label: PART 5 · Sorting Assistant का काम
Idea: Return the list, get the receipt back; lose it and pay a ₹1 nominal recovery before a new list.
In: cut · Framing: wide, ends push-in 1.06 on #rupee, s110 continues from it
Layout: new shot #recover: left half "लौटाने पर" — sheet (scale 1.0) with arrow back, receipt chip returning; right half x 1000–1780: dashed-outline sheet (lost) + big perforated red stamp #rupee "₹1" with "nominal recovery" bold and Hindi "नाम मात्र वसूली".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left sheet and caption "List लौटाने पर" on |
| 1.58 | wide | — | receipt chip `slide` from right, "receipt वापस" |
| 3.74 | wide | — | right: dashed sheet `draw`, caption "List खो जाए" |
| 5.36 | wide | — | small grey "नई list से पहले" `fade` |
| 6.84 | {on:'#rupee', zoom:1.06} | — | #rupee `stamp` "₹1" |
| 7.90 | — | — | "nominal recovery" `fade` + Hindi |

## s110
Continues: s109
Section label: PART 5 · Sorting Assistant का काम
Idea: Small sum, but keep the list safe; officers may call SAs for practice sorting in rest time.
In: cut · Framing: starts at s109's push-in, returns to wide at 3.84
Layout: s109 shot; at 3.84 shot #practice: three red officer pills in a row y 300 (Superintendent · Inspector · Record Officer, each with Hindi beneath), below a clock icon + "आराम के समय में" (Hindi 50 px) y 620.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {on:'#rupee', zoom:1.06} | — | ₹1 stamp on; caption "रकम छोटी" `fade` 0.42 |
| 1.52 | — | — | `underline` "list संभालकर" line `fade` 1.84 |
| 3.84 | wide | — | shot #practice: pill 1 "Superintendent" `pop` |
| 5.08 | wide | — | pill 2 "Inspector" `pop` |
| 6.28 | wide | — | pill 3 "Record Officer" `pop` |
| 7.40 | wide | — | clock icon `draw` + "आराम के समय में" `fade` |

## s111
Continues: s110
Section label: PART 5 · Sorting Assistant का काम
Idea: In the Record Office: practice sorting with a practice sorting case and cards, to learn the working arrangement.
In: cut · Framing: wide, still
Layout: #practice stays until 3.72, then shot #room: a `sorting-case` (scale 1.0, x 200–1000, y 300–860) with label "practice sorting case"; right x 1100–1780 a fan of three white cards (drawn, 200×130 each, Caveat place names as blank lines) + caption.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #practice still on; heading "Record Office में" `fade` 0.24 |
| 1.12 | wide | — | `highlight` heading line "practice sorting" |
| 3.72 | wide | — | shot #room: sorting-case on; label `fade` 4.44 |
| 5.78 | wide | — | three cards `slide` from right stagger 0.15, label "cards" |
| 6.96 | wide | — | caption `fade`: "duty पर चलने वाली व्यवस्था सीखना" 50 px |

## s112
Continues: no
Section label: PART 5 · Sorting Assistant का काम
Idea: Eight things ready before sorting (list on screen): first the three references.
In: fade 0.4 · Framing: wide, still
Layout: heading "Sorting से पहले · 8 चीज़ें" 60 px y 220. Left column card x 120–880, y 300–960 "3 reference" (red header) with three rows (icon + English bold 50 px + Hindi 38 px). Right column card x 960–1800 "5 काम का सामान" (sand header), empty rows ready but only the header on.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on; left card outline on |
| 1.98 | wide | — | "8" `pulse` |
| 4.46 | wide | — | right card header `fade` "5 काम का सामान" |
| 6.02 | wide | — | left header "3 reference" `pop` |
| 7.20 | wide | — | row 1 `pop`: "Sorting list" / "छँटाई सूची" |
| 8.44 | wide | — | row 2 `pop`: "PIN Code Directory" / "पिन कोड निर्देशिका" |

## s113
Continues: s112
Section label: PART 5 · Sorting Assistant का काम
Idea: The third reference, then all five work materials, in full.
In: cut · Framing: wide, still
Layout: same; right card holds five rows of 120 px (icon + English bold 46 px + Hindi 34 px): Sorting-case labels, Check-slips, Tying material, Scissors, Labelled outward bags. Left card dims to grey at 3.00.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 2 reference rows on |
| 0.38 | wide | — | row 3 `pop`: "List of Indian Post Offices" / "भारतीय डाकघरों की सूची" |
| 3.00 | wide | — | left card `color` grey; right rows 1–3 `pop` stagger 0.5: "Sorting-case labels / खानों के labels", "Check-slips / चेक-स्लिप", "Tying material / बाँधने का सामान" |
| 4.74 | wide | — | row 4 `pop` "Scissors / कैंची" |
| 6.26 | wide | — | `highlight` "Check-slips" |
| 7.22 | wide | — | row 5 `pop` "Labelled outward bags / label लगे outward bags"; `highlight` |

## s114
Continues: no
Section label: PART 5 · Sorting Assistant का काम
Idea: The Superintendent fixes the sorting-case diagram; each article goes into its pigeon-hole after reading the address.
In: cut · Framing: wide, still
Photo: post-office-sorting-case — paper cut-out, tilted −1.5°, at x 1180–1780, y 260–760, caption "Sorting case" + credit; if missing, a second `sorting-case` drawn smaller.
Layout: left `sorting-case` (scale 1.25, x 120–1120, y 230–930) with Caveat labels on six hole strips; a `plain-envelope` (scale 0.6) for the slotting; red pill "Superintendent तय करता है" under photo y 840.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sorting-case on; label "diagram" grey |
| 0.60 | wide | — | photo `slide` from right |
| 2.06 | wide | — | pill "Superintendent" `pop`, "तय करता है" 2.74 |
| 4.32 | wide | — | envelope `pop` at x 1000 y 880, address lines `highlight` "पता" 4.60 |
| 6.24 | wide | — | envelope `move` by [-460,-320] into hole-9 (soft) |
| 8.26 | wide | — | hole-9 label `highlight` "खाने में" |

## s115
Continues: s114
Section label: PART 5 · Sorting Assistant का काम
Idea: No official changes the arrangement on his own; forward station bundles and territorial bundles stay closed.
In: cut · Framing: wide, still
Layout: s114 drawing kept; a Hindi rule line under the case "अपनी मर्ज़ी से बदलाव नहीं" with a slate cross icon. At 4.26 shot #closed: two `mail-bundle` (scale 1.0) with padlock-free red "बंद" tags at x 300 and 1100, labels "Forward station bundles" / "Territorial bundles" with Hindi beneath.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | case + photo on |
| 1.50 | wide | — | rule line `fade` |
| 2.82 | wide | — | slate cross `draw` beside "बदलाव" |
| 4.26 | wide | — | shot #closed: bundle 1 `pop`, label "Forward station bundles" |
| 6.26 | wide | — | bundle 2 `pop`, "Territorial bundles" |
| 7.64 | wide | — | both "बंद" tags `stamp` stagger 0.2 |

## s116
Continues: s115
Section label: PART 5 · Sorting Assistant का काम
Idea: Sorting bundles are opened for sorting; when unsure of a destination, ask HSA or check the List of Indian Post Offices.
In: cut · Framing: wide, still
Layout: #closed stays (left 2/3); a third bundle "Sorting bundles · खुलते हैं" at x 1500 in green. At 3.30 shot #doubt: centre a big "?" envelope (`plain-envelope` scale 1.2 with Caveat "?"), two options right: sand pill "HSA से पूछें" and a document card "List of Indian Post Offices".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | 2 closed bundles on; 3rd `pop` "Sorting bundles" |
| 2.04 | wide | — | its tag "खोले जाते हैं" green `stamp` |
| 3.30 | wide | — | shot #doubt: envelope on, "Destination पर शक?" 56 px |
| 5.52 | wide | — | option 1 `pop` "HSA से पूछना" |
| 7.80 | wide | — | option 2 `pop` "List of Indian Post Offices देखना" |

## s117
Continues: no
Section label: PART 5 · Sorting Assistant का काम
Idea: After sorting: check, face, bundle; key term Facing begins: the address side up…
In: cut · Framing: wide, still
Layout: top row y 220–420: three step chips joined by arrows ("जाँचना" → "Facing" → "Bundle") x 200–1720. Bottom y 480–980: key term card left (stamp edge, "Facing" bold 72 px, Hindi "पता-ऊपर सजाना" 44 px) x 140–760; right x 860–1780: five `plain-envelope` (scale 0.5) scattered at odd angles to be aligned.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three chip outlines on, step text hidden |
| 1.96 | wide | — | chip 1 "जाँचना" `pop` |
| 3.54 | wide | — | chip 2 "face करना" `pop`, arrow `draw` |
| 5.40 | wide | — | chip 3 "bundle करना" `pop` |
| 6.82 | wide | — | key card "Facing" `pop`; envelopes `fade` (some upside down = drawn face-down) |
| 8.88 | wide | — | line "पते वाली side ऊपर" `fade` on card |

## s118
Continues: s117
Section label: PART 5 · Sorting Assistant का काम
Idea: …all addresses one direction; when time is very short, the assistant asks HSA for another SA's help.
In: cut · Framing: wide, still
Layout: at 0.32 the five envelopes are replaced by a new aligned stack (new elements, all facing the same way, arrow "→" above). At 3.12 shot #help: clock icon left with red hand, text "समय बहुत कम"; centre "जाँच + packing अधूरी"; right a sand pill "HSA" → second pill "दूसरा Sorting Assistant".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s117 screen |
| 0.32 | wide | — | aligned envelope stack `pop` (stagger 0.08), arrow `draw`, line 2 "सारे पते एक दिशा में" 1.28 |
| 3.12 | wide | — | shot #help: clock `draw`, "समय बहुत कम" |
| 5.34 | wide | — | "bags की जाँच और packing अधूरी" `fade` |
| 9.46 | wide | — | "HSA से" pill `pop` |
| 11.68 | wide | — | arrow + pill "दूसरा Sorting Assistant" `pop`; "मदद" 12.80 |

## s119
Continues: s118
Section label: PART 5 · Sorting Assistant का काम
Idea: The helper answers for what he handled; ready bags go to HSA well before dispatch time.
In: cut · Framing: wide, still
Layout: #help kept; under the helper pill a green line "अपने संभाले articles · ज़िम्मेदार". At 6.43 shot #handover: three `special-mail-bag` (scale 0.6) left, arrow to sand pill "HSA" right; above, a timeline bar with marker "dispatch का तय समय" at right and a yellow span "काफ़ी पहले" ending before it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #help on |
| 1.24 | wide | — | helper line `fade`, `underline` "ज़िम्मेदार" at 4.82 |
| 6.43 | wide | — | shot #handover: bags `pop` stagger 0.15 |
| 7.85 | wide | — | timeline `grow` x; marker "dispatch का तय समय" `pop` 9.07 |
| 9.69 | wide | — | yellow span `grow` + "काफ़ी पहले" |

## s120
Continues: s119
Section label: PART 5 · Sorting Assistant का काम
Idea: Bags handed to HSA; no fixed number of minutes — an option giving fixed minutes is wrong.
In: cut · Framing: wide, still
Layout: #handover; arrow to HSA draws. Bottom band y 760–980: slate card left "Option: fixed minutes" with a blank "__ minutes पहले" (no number invented); right green card "No fixed minutes" with Hindi "कोई तय minutes नहीं".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | arrow bags → HSA `draw` |
| 1.50 | wide | — | HSA pill `pulse`, "सौंपे जाते हैं" |
| 4.10 | wide | — | green card `pop` "No fixed minutes" |
| 6.94 | wide | — | slate card `fade` "Option: fixed minutes" |
| 9.78 | wide | — | `strike` slate card + slate cross; hold to cut (trap pause) |

## s121
Continues: no
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Part 6 opens: three similar-sounding words, three different mistakes; first, Mis-sent.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — 'PART 6 · भाग 6', title "Mis-sending, mis-direction" / Hindi "और misconnection", subtitle "तीन मिलते-जुलते शब्द", stamp window `sorting-case-emblem`, value '06'.
Layout: shot #opener 0–5.92; shot #three: three white cards 520×640 at x 120 / 700 / 1280, y 260–900, each a red header band for its term; only card 1 filled now: "Mis-sent" bold 64 px, Hindi "गलत भेजा गया" 44 px, a `plain-envelope` (scale 0.6) with arrow to a wrong `post-office-icon`.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot #opener: title + stamp on; underline `draw` 0.3 |
| 2.40 | wide | — | `highlight` title words |
| 5.92 | wide | — | shot #three: three card outlines on; card 1 header "Mis-sent" `pop` |
| 6.90 | wide | — | envelope `pop` in card 1 |
| 8.34 | wide | — | small office "सही destination" (green outline) `fade` |

## s122
Continues: s121
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Mis-sent = sent to another office, or by another route than prescribed — Volume V Rule 57.
In: cut · Framing: wide, still
Layout: #three; in card 1: arrow from envelope bends to a slate office "दूसरा office" (0.56); a second line "या दूसरा route" with a dashed detour path (2.38). Red postmark ribbon at the foot of card 1 "Vol. V · Rule 57".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 1 with envelope + right office |
| 0.56 | wide | — | arrow `draw` to "दूसरा office", Hindi line "किसी दूसरे office भेज दिया" |
| 2.38 | wide | — | dashed detour path `draw`, line "या तय route छोड़कर दूसरा route" |
| 6.44 | wide | — | postmark `stamp` "Postal Manual Vol. V · Rule 57" |

## s123
Continues: s122
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Wrong route is also mis-sending; Mis-directed has a narrower meaning.
In: cut · Framing: wide, still
Layout: #three; card 2 header "Mis-directed" bold, Hindi "गलत पता लिखा गया" 44 px; card 2 body empty until s124.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 1 complete |
| 1.06 | wide | — | `highlight` "दूसरा route" line yellow |
| 3.30 | wide | — | chip "= mis-sending" green under the line |
| 4.99 | wide | — | card 2 header `pop` "Mis-directed" |
| 7.61 | wide | — | grey line "अर्थ छोटा" in card 2 `fade`, `underline` "छोटा" |

## s124
Continues: s123
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Mis-directed: article addressed in an Indian language; the posting office wrote the wrong destination in English.
In: cut · Framing: wide, ends push-in 1.05 on card 2, returns at 12.0
Layout: card 2 body: `plain-envelope` (scale 0.6) with a Devanagari Caveat address "पता: हिंदी में"; at 5.36 a red-ink Caveat English word written on it (destination crossed? no: written wrong — slate underline) "English: गलत destination".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | {on:'#card2', zoom:1.05} | — | card 2 envelope `pop` |
| 0.76 | — | — | address "भारतीय भाषा में पता" `write` |
| 3.10 | — | — | small post-office tag "post करने वाला office" `fade` |
| 5.36 | — | — | English label `write` on envelope, slate `underline` "गलत destination" at 6.44 |
| 8.52 | — | — | caption at card foot "हर sorting गलती ≠ mis-direction" |
| 12.00 | wide | — | camera back to wide |

## s125
Continues: s124
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Misconnection: mail missed the onward bus, train or air service; address and sorting right, still delayed.
In: cut · Framing: wide, still
Layout: card 3 header "Misconnection" bold, Hindi "connection छूटना"; body: three small icons in a row (`mail-van-icon` 0.3, `rail-wagon-icon` 0.3, `mail-plane-icon` 0.3) moving away; a `special-mail-bag` 0.35 left behind; two green ticks "पता सही" "sorting सही"; clock "देरी".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 3 header `pop` |
| 2.84 | wide | — | bag on |
| 4.62 | wide | — | van `pop`; train `pop` 5.28; plane `pop` 6.36 |
| 7.14 | wide | — | the three `move` by [120,0] (soft); slate "छूटी" label |
| 8.38 | wide | — | tick "पता सही" `draw`; tick "sorting सही" 10.26 |
| 12.10 | wide | — | clock icon + "फिर भी देरी" `pop` |

## s126
Continues: no
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: One letter, three mistakes: a letter rightly addressed to Office A goes into Office B's dispatch — mis-sent.
In: fade 0.4 · Framing: wide, still
Layout: a single story strip: big `plain-envelope` (scale 1.0) centre-left x 260–560, y 420; two `post-office-icon` (scale 0.8): "Office A" right top x 1400, y 260, "Office B" right bottom x 1400, y 680; result pill area under, y 920.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "एक letter, तीन गलतियाँ" 56 px |
| 0.42 | wide | — | envelope `pop` |
| 2.44 | wide | — | Office A `pop`, envelope address `write` "Office A" 3.54, green tick |
| 5.98 | wide | — | Office B `pop`, arrow `draw` envelope → Office B 6.96 |
| 8.92 | wide | — | result pill "Mis-sent" `stamp` (slate border) |

## s127
Continues: s126
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Second case: the posting office wrote the destination wrongly in English.
In: cut · Framing: wide, still
Layout: same strip; a small posting office icon left of the envelope "post करने वाला office"; English label on the envelope.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s126 screen; `pulse` envelope |
| 0.48 | wide | — | posting office tag `fade` |
| 2.66 | wide | — | Caveat "English: ___" `write` on envelope, slate `underline` 3.24 |

## s128
Continues: s127
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: That may be mis-direction; a ready bag missing the train is misconnection; trap: mis-sending and misconnection are separate events.
In: cut · Framing: wide, still
Component: exam-trap (from 7.60) — banner "Mis-sending ≠ misconnection", two cards "Mis-sending · गलत जगह/route" and "Misconnection · connection छूटा"; remember bar "दो अलग घटनाएँ".
Layout: 0–7.6 strip: result pill 2 "Mis-direction" at y 920 middle; `special-mail-bag` + `rail-wagon-icon` (0.5) leaving, pill 3 "Misconnection". Then shot #trap full frame.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill "Mis-direction" `stamp` 0.52 |
| 2.36 | wide | — | bag `pop` "सही तैयार bag" |
| 4.60 | wide | — | rail wagon `move` by [300,0]; "छूट गया" slate |
| 6.48 | wide | — | pill "Misconnection" `stamp` |
| 7.60 | wide | — | shot #trap: banner on |
| 9.36 | wide | — | card 1 `pop` "Mis-sending" |
| 10.60 | wide | — | card 2 `pop` "Misconnection" |
| 12.28 | wide | — | remember bar `fade` "दो अलग घटनाएँ"; hold ≥1 s to cut |

## s129
Continues: no
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Why sorting matters: Volume VII calls sorting of unregistered articles RMS's most important work.
In: fade 0.4 · Framing: wide, ends push-in 1.05 on highlighted line, returns before cut
Component: quote-card — source label "Postal Manual Volume VII", gist-style line (no exact quote given): big Hindi line "Unregistered articles की sorting = RMS का सबसे ज़रूरी काम" with "सबसे ज़रूरी काम" on a yellow band; drop the postmark number, keep a postmark "Vol. VII".
Layout: card x 140–1780, y 260–860; question heading above "Sorting इतनी ज़रूरी क्यों?" 56 px.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 3.16 | wide | — | card `pop`, source label "Volume VII" |
| 4.36 | wide | — | line `fade` |
| 8.00 | {on:'#line', zoom:1.05} | — | `highlight` "सबसे ज़रूरी काम" |
| 9.70 | wide | — | camera back |

## s130
Continues: s129
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: SA sorts with full care, especially avoiding mis-sending — when Post-town or PIN is printed or clearly written…
In: cut · Framing: wide, still
Layout: shot #clear: left a big `plain-envelope` (scale 1.6, x 160–640, y 320–620) with Caveat address showing "Post-town" and a 6-box PIN; right x 780–1780 a list card: "पूरी सावधानी", "mis-sending से खास बचाव", "Post-town / PIN Code छपा या साफ़ लिखा".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot #clear: envelope on |
| 1.28 | wide | — | line 1 `pop` "पूरी सावधानी" |
| 3.92 | wide | — | line 2 `pop` "mis-sending से खास बचाव" |
| 6.94 | wide | — | `highlight` "Post-town" on envelope; PIN boxes `highlight` 7.68 |
| 8.26 | wide | — | line 3 `pop` "छपा या साफ़ लिखा" |

## s131
Continues: s130
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: …and still mis-sent: no excuse. Then the exact Rule 68 words begin: a SA who habitually mis-sends.
In: cut · Framing: wide, still
Component: quote-card — source "Postal Manual Volume VII · Rule 68", Georgia lines: "A Sorting Assistant who habitually mis-sends articles, especially those clearly addressed, … is unfit for the post … liable to removal or reduction to a lower grade." (render only the words given; ellipses kept); postmark "RULE 68"; sand panel "सार (gist): आदतन mis-sending → post के लिए unfit → removal या lower grade".
Layout: 0–5.25 #clear with slate pill "कोई बहाना नहीं" at y 900; 5.25 shot #rule: card x 120–1800, y 220–760; gist panel y 800–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #clear on |
| 1.48 | wide | — | envelope gains slate arrow "mis-sent" |
| 2.84 | wide | — | pill "कोई बहाना नहीं" `stamp` |
| 5.25 | wide | — | shot #rule: card + source label on; Georgia lines `fade` 6.06 |
| 9.75 | wide | — | `highlight` "habitually mis-sends" |

## s132
Continues: s131
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: …especially clearly-addressed ones: unfit for the post; liable to removal or reduction to a lower grade.
In: cut · Framing: wide, still
Layout: same #rule card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card with first highlight |
| 1.00 | wide | — | `underline` "especially those clearly addressed" |
| 3.40 | wide | — | `highlight` "unfit for the post" |
| 5.60 | wide | — | `highlight` "liable to removal or reduction to a lower grade" |
| 7.96 | wide | — | gist panel `fade` |

## s133
Continues: s132
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Remember all three parts together: the three-part consequence card.
In: cut · Framing: wide, still
Layout: new shot #three-part: three stamp-edged cards in a row joined by arrows, x 120–1800, y 300–820: "Habitual mis-sending" / "आदतन mis-sending" → "Unfit for the post" / "post के लिए unfit" → "Removal or reduction to a lower grade" / "removal या lower grade में reduction" (English bold 48 px, Hindi 40 px). Heading "तीनों हिस्से साथ" y 220.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading on |
| 2.33 | wide | — | card 1 `pop` |
| 4.00 | wide | — | arrow `draw`, card 2 `pop` |
| 5.66 | wide | — | arrow `draw`, card 3 `pop` |
| 7.62 | wide | — | hold the full card to the cut (consequence pause) |

## s134
Continues: s133
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Not automatic removal for a single mistake, no fixed fine per article; then: recording a mistake.
In: cut · Framing: wide, still
Layout: #three-part stays in place (cards end at y 820); bottom band y 860–990: two slate struck chips "एक गलती = अपने-आप removal" and "हर article पर तय fine". At 8.39 shot #record: heading "गलती दर्ज करना" and a magnifier icon "irregularity पकड़ने वाला official".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three-part card on |
| 1.18 | wide | — | chip 1 `fade`, `strike` slate at 2.78 + slate cross |
| 4.74 | wide | — | chip 2 `fade`, `strike` at 7.34 |
| 8.39 | wide | — | shot #record: heading `fade` |
| 10.45 | wide | — | magnifier `draw` + "irregularity पकड़ने वाला" `fade` |

## s135
Continues: s134
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Recorded at once: in a Post Office in the Error Book; an RMS SA in his rough notebook.
In: cut · Framing: wide, still
Component: key-term (right) — "Rough notebook" with Hindi "रफ़ नोटबुक".
Layout: #record; "उसी समय" clock chip; two panels y 400–940: left sand panel "Post Office" → `form-register` (scale 0.6) labelled "Error Book"; right white panel "RMS Sorting Assistant" → `rough-notebook` (scale 1.0) with key term label.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #record on |
| 0.52 | wide | — | chip "उसी समय" `pop` |
| 2.70 | wide | — | left panel `pop`, register + "Error Book" 3.98 |
| 5.04 | wide | — | right panel `pop` |
| 7.44 | wide | — | rough-notebook `pop`, "Rough notebook" bold + Hindi |

## s136
Continues: s135
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Special care for mis-sending/mis-direction entries; these entries form HSA's daily report.
In: cut · Framing: wide, still
Layout: panels stay; notebook page lines `write` two entries in Caveat "mis-sent", "mis-directed"; arrow from notebook down-right to `invoice-sheet` (scale 0.7) titled "Daily report · HSA" at x 1500, y 700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | entry "mis-sent" `write` |
| 1.22 | wide | — | entry "mis-directed" `write` |
| 3.08 | wide | — | "खास सावधानी" pill `pop` |
| 5.60 | wide | — | arrow `draw` |
| 6.96 | wide | — | invoice-sheet `pop`, header "Daily report", label "आधार" 7.98 |

## s137
Continues: no
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Handling mis-sent articles: when a sorting bundle opens, its check-slip goes underneath; mis-sent articles are kept under it.
In: fade 0.4 · Framing: wide, still
Layout: step strip of 4 numbered chips across the top y 200–300 (built s137–s139: "check-slip नीचे" · "date-stamp" · "पते से sort" · "registered: list पर note"). Main stage y 360–980: `mail-bundle` (scale 1.4) at x 500 with `check-slip` on top; right x 1100–1700 the slip lying flat with `plain-envelope`s (scale 0.5) stacking under it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bundle with slip on; heading "Mis-sent articles का क्या?" |
| 0.92 | wide | — | string `out` (open) |
| 2.80 | wide | — | slip on the bundle `out`; a new flat slip at right `slide` from left; chip 1 `pop` "check-slip नीचे" |
| 5.16 | wide | — | envelope 1 `pop` tucked under slip, slate tag "mis-sent" |
| 7.54 | wide | — | envelopes 2–3 `pop` stagger 0.6 |

## s138
Continues: s137
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Then the set's date-stamp, sorted by their addresses; a mis-sent registered article is noted on its registered list.
In: cut · Framing: wide, still
Layout: same; `date-stamp-tool` (scale 0.8) above the envelopes; round postmark marks appear on envelopes. At 6.91 shot #regd: `registered-list-sheet` (scale 1.4) left with band "Registered list", Caveat note line; right a registered envelope (plain-envelope + red "R" Caveat tag).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp tool `slide` from up |
| 1.66 | wide | — | postmarks `stamp` on envelopes stagger 0.2; chip 2 `pop` "date-stamp" |
| 4.54 | wide | — | chip 3 `pop` "पते के हिसाब से sort" |
| 6.91 | wide | — | shot #regd: registered envelope on |
| 9.49 | wide | — | list sheet `pop` |
| 10.71 | wide | — | note line `write`; chip 4 `pop` "list पर note" |

## s139
Continues: s138
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Registered: note on its list, stamp, show HSA, send on; a mis-sent parcel is treated the same way.
In: cut · Framing: wide, still
Layout: #regd; under it a 4-step row y 760–960: "list पर note ✓" · "stamp" · "HSA को दिखाना" · "सही जगह भेजना". At 6.80 a `parcel-box-icon` (scale 0.6) slides in at the top right x 1500, y 240 with label "Mis-sent parcel".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | step 1 on |
| 2.10 | wide | — | step 2 `pop` + round postmark |
| 2.86 | wide | — | step 3 `pop` "HSA को दिखाना" |
| 5.14 | wide | — | step 4 `pop` arrow "सही जगह" |
| 6.80 | wide | — | parcel `slide` from right, label "भी ऐसे ही" 8.00 |

## s140
Continues: s139
Section label: PART 6 · Mis-sending, mis-direction और misconnection
Idea: Parcel: note on parcel list, stamp, show HSA, onward to the right destination.
In: cut · Framing: wide, still
Layout: new shot #parcel: same 4-step row (repeated as new elements for parcel), `parcel-box-icon` (scale 1.0) left with `registered-list-sheet` (0.8) band "Parcel list".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | parcel + "Parcel list" sheet on |
| 1.22 | wide | — | step 1 `pop` "list पर note" |
| 1.84 | wide | — | step 2 `pop` "stamp" |
| 2.76 | wide | — | step 3 `pop` "HSA को दिखाना" |
| 5.34 | wide | — | step 4 `pop` "सही destination की ओर"; parcel arrow `draw` |

## s141
Continues: no
Section label: RECAP · PART 5 और 6
Idea: Recap 3 opens: SA's responsibility runs from receiving articles to handing them to HSA.
In: wipe from right 0.6 · Framing: wide, still
Component: recap-card — title "Part 5 और 6" on the flap, seal "4"; four keyword rows of 150 px (English term bold 46 px, Hindi 36 px, yellow fact pill right): 1 "SA responsibility" / "articles मिलना → HSA को सौंपना"; 2 "Station bundle" / pill "15 से ज़्यादा"; 3 "Ready bags" / "dispatch से काफ़ी पहले HSA को"; 4 "Mis-sending · Misconnection" / "गलत route भी mis-sending; misconnection अलग · आदतन → removal / reduction".
Layout: envelope card x 200–1720, y 190–990; rows built over s141–s143.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card + "RECAP · दोहराव" flap on |
| 5.39 | wide | — | row 1 `pop` "Sorting Assistant" |
| 7.62 | wide | — | pill "articles मिलना → HSA को सौंपना" `fade` |
| 10.24 | wide | — | tick 1 `draw` green |

## s142
Continues: s141
Section label: RECAP · PART 5 और 6
Idea: Station bundle on more than 15; ready bags well before dispatch time.
In: cut · Framing: wide, still
Layout: same card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 2 `pop` "Station bundle" |
| 1.28 | wide | — | pill "15 से ज़्यादा" `fade` |
| 3.62 | wide | — | tick 2 `draw` |
| 4.46 | wide | — | row 3 `pop` "Ready bags · तैयार bags" |
| 7.65 | wide | — | pill "dispatch से काफ़ी पहले" `fade` |

## s143
Continues: s142
Section label: RECAP · PART 5 और 6
Idea: …to HSA; wrong route is mis-sending, misconnection separate; habitual mis-sending → removal or reduction.
In: cut · Framing: wide, still
Layout: same card; row 4 has two lines in its pill area (second line appears at 6.88).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | tick 3 `draw` on "HSA को" |
| 1.38 | wide | — | row 4 `pop` "Mis-sending · Misconnection"; pill "गलत route भी mis-sending" |
| 4.32 | wide | — | pill 2 "misconnection अलग घटना" `fade` |
| 6.88 | wide | — | line "आदतन → removal / lower grade reduction" `fade` |
| 10.87 | wide | — | tick 4 `draw`; hold to cut (last tick + 1 s) |
## s144
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: Part 7 opens: Registration and Parcel work needs special care — four things it demands.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — kicker "PART 7 · भाग 7", English title "Registration and Parcel Department", Hindi line "Registration और Parcel Department" with yellow underline, progress "Part 7 of 13 · भाग 7 / 13"; stamp window holds `sorting-case-emblem`, value "07". Replace the grey subtitle with a row of four small sand chips that build on the words.
Layout: title block x 120–1080, y 260–620; stamp (emblem scale 1.0) x 1240–1760, y 260–680; chips row y 760–860, x 120–1080, each 220×90, Hindi 40 px: पूरी जाँच · सुरक्षित custody · सही sorting · dispatch के records.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | kicker, title, stamp with emblem already on |
| 0.40 | wide | — | draw Hindi underline (0.6) |
| 3.18 | wide | — | pulse "Registration and Parcel" title (सावधानी) |
| 4.70 | wide | — | pop chip 1 पूरी जाँच |
| 5.82 | wide | — | pop chip 2 सुरक्षित custody |
| 7.44 | wide | — | pop chip 3 सही sorting |
| 9.12 | wide | — | pop chip 4 dispatch के records; hold |

## s145
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: Responsibility moves with the handover — table: Official | Begins | Continues until; Registration SA row starts.
In: cut · Framing: wide, still
Component: compare-table — 3 columns, 2 body rows; header row red: "OFFICIAL · अधिकारी", "BEGINS · कब शुरू", "CONTINUES UNTIL · कब तक"; no source line, no outline yet.
Layout: heading "ज़िम्मेदारी सौंपने के साथ चलती है" (Hindi 52 px, red) y 210; table card x 110–1810, y 290–900; columns 110–560, 560–1190, 1190–1810; rows 300 px tall; row text Hindi 40 px with English terms bold.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading line "Manual ये काम अलग-अलग assistants को देता है" (Hindi 44, grey) visible |
| 3.95 | wide | — | swap grey line to red heading "ज़िम्मेदारी सौंपने के साथ चलती है" |
| 6.61 | wide | — | reveal table card with header row from left (0.6) |
| 8.11 | wide | — | type row 1 col 1 "**Registration SA**" with Hindi "Registration Sorting Assistant" beneath |
| 11.27 | wide | — | fade col 2 text "HSA से registered और registered packet bags मिलना" (lands by 14.85, highlight "registered packet" at 14.33) |

## s146
Continues: s145
Section label: PART 7 · Registration और Parcel Department
Idea: Registration SA's responsibility ends at handing ready bags back to HSA; Parcel SA row begins.
In: cut · Framing: wide, still
Layout: same table as s145; row 2 in the second body row.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 1 cols 1–2 as left |
| 0.26 | wide | — | highlight row 1 col 2 "मिलना" (शुरू) |
| 2.04 | wide | — | fade row 1 col 3 "तैयार bags HSA को सौंपना"; highlight "HSA को सौंपना" at 5.12 |
| 6.88 | wide | — | row 1 text colour to supporting grey (0.4); type row 2 col 1 "**Parcel SA**" with Hindi "Parcel Sorting Assistant" |
| 9.98 | wide | — | fade row 2 col 2 "HSA से parcel articles, bags में या खुले" (words "bags में या खुले" a separate text, held for next scene) |

## s147
Continues: s146
Section label: PART 7 · Registration और Parcel Department
Idea: Parcel SA's responsibility ends at returning to HSA; then the duties list is announced.
In: cut · Framing: wide, still
Layout: same table; under it at y 930 a sand strip "दोनों के काम, HSA जैसे — list screen पर" (Hindi 40).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table with row 2 cols 1–2 |
| 0.00 | wide | — | fade "bags में या खुले" in row 2 col 2 |
| 2.04 | wide | — | fade row 2 col 3 "Parcel bags में या खुले, HSA को लौटाना"; highlight "HSA को लौटाना" at 5.42 |
| 7.59 | wide | — | row 1 back to ink (0.3); both rows readable together |
| 8.73 | wide | — | slide up sand strip "दोनों के काम, HSA जैसे" from down |
| 11.23 | wide | — | pulse strip; hold to cut |

## s148
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: Registration and Parcel SAs must — 7 duties in full, outward work to HSA in time.
In: fade 0.4 · Framing: wide, still
Component: step-list — re-shaped into two columns of numbered white cards (1–4 left, 5–7 right), red number badges, no Hindi sub-line (items are Hindi with English terms inline), no tick badge; a red chip bar under it for the outward rule.
Layout: title "Registration और Parcel SA को पक्का करना है" red 48 px y 200; left column x 110–930, right x 990–1810, cards 140 tall from y 270, Hindi 40 px: 1 Bags और articles की पूरी जाँच · 2 Articles से सही काम · 3 तैयार bags में सही articles · 4 Bags मज़बूती से बंद और seal · 5 फटा या बेकार bag नहीं · 6 Irregularity की तुरंत report · 7 Work papers पूरे और सही. Red bar y 900–990: "Outward काम, dispatch के समय पर HSA तक" (white 44, "dispatch के समय पर" yellow band).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + cards 1–3 already in (items were announced) |
| 0.66 | wide | — | highlight card 1 (जाँच) |
| 2.04 | wide | — | pop cards 4, 5 (stagger 0.3); highlight card 4 at 2.44 |
| 3.54 | wide | — | pop cards 6, 7 (stagger 0.3); highlight card 7 at 4.06 |
| 5.50 | wide | — | slide up red bar |
| 7.46 | wide | — | highlight "dispatch के समय पर"; hold |

## s149
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: When a set has two or more Registration SAs, Head of the Circle may give general duties to the senior one.
In: cut · Framing: wide, still
Layout: left: three white badge tiles (a round red "SA" chip in each, no people, 180×220 each) at x 160–760, y 360–600, labelled "Registration SA" (bold 36) — the first gets a yellow "Senior" pill; right: `authority-letter` scale 1.2 at x 1150–1610, y 250–830, its red strip reading "**Head of the Circle**" (white 40) with Hindi "सर्कल प्रमुख" beneath on the sheet. Bottom line y 920: "बहुत ज़रूरी हो, तब" (Hindi 44 grey).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "जब assistants एक से ज़्यादा हों" (red 52, y 220) visible |
| 4.24 | wide | — | pop tile 1, then tiles 2–3 (stagger 0.25) at 5.20 |
| 7.82 | wide | — | fade bottom line "बहुत ज़रूरी हो, तब" |
| 9.40 | wide | — | slide in authority-letter from right |
| 10.90 | wide | — | pop "Senior" pill on tile 1; draw ink arrow letter → tiles at 12.44 |

## s150
Continues: s149
Section label: PART 7 · Registration और Parcel Department
Idea: The authority is for general duties; MDW tells who opens and closes which bags.
In: cut · Framing: wide, still
Layout: same as s149; letter sheet gets "general duties की authority" (Hindi 40, ink) on its rule lines; under the tiles a sand MDW card x 160–760, y 660–860: "**MDW**: कौन-से bags खोलेगा, बंद करेगा" (Hindi 40).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s149 layout as it ended |
| 0.26 | wide | — | type "general duties" on the letter; highlight at 2.18 (authority) |
| 4.08 | wide | — | slide up MDW card; bag icons (small special-mail-bag scale 0.25) beside each tile pop at 6.92 (stagger 0.2) |
| 7.18 | wide | — | highlight "खोलेगा"; then "बंद करेगा" at 8.28; hold |

## s151
Continues: s150
Section label: PART 7 · Registration और Parcel Department
Idea: Each keeps a separate registered abstract; big offices may allow bulk-entry transfers.
In: cut · Framing: wide, still
Layout: tiles stay top-left; under each tile an `invoice-sheet` scale 0.45, header written "Regd. abstract" (bold 30 — inside a red tag 44 px tall, white Inter 34) at y 640–820; MDW card and letter go (cut to this layout). Right half: new heading "बड़े offices में" (Hindi 48 red) x 1080, y 330; sand card x 1060–1810, y 420–640: "**Head of the Circle**" bold 44 + "officials के बीच registered transfer" Hindi 40.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three tiles visible |
| 1.66 | wide | — | pop three abstracts under tiles (stagger 0.2); highlight label "अलग" text above them at 2.08 |
| 4.65 | wide | — | fade heading "बड़े offices में" |
| 5.97 | wide | — | slide up the Head of the Circle card |
| 8.63 | wide | — | highlight "registered transfer"; hold |

## s152
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: Registered articles may go on bulk entry; insured articles always on detailed entry.
In: cut · Framing: wide, ends pushed 5 % on the right card, holds into the cut
Component: compare-cards — question "Transfer की receipt" (Hindi 48) ; left card band red "Registered" with Hindi "रजिस्टर्ड" and value "bulk entry" (with permission); right card band yellow "Insured" with Hindi "बीमित" and value "detailed entry · हमेशा"; no VS disc; takeaway "Insured: हमेशा detailed entry" with yellow band on "हमेशा".
Layout: cards x 120–900 and 1020–1800, y 280–820; takeaway y 900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question + left card with "Registered" band |
| 0.00 | wide | — | type "bulk entry की receipt" on left card |
| 3.62 | wide | — | slide in right card from right; its "bulk entry" line written then strike in slate at 5.20 (नहीं) |
| 7.44 | wide | — | pop "detailed entry" big (green) below the struck line |
| 8.22 | {on:'#right-card', zoom:1.05} | — | fade takeaway; highlight "हमेशा" at 8.22; hold |

## s153
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: Separate registered abstracts are combined into one branch summary; then Parcel SAs: same authority, different officer.
In: cut · Framing: wide, still
Layout: left: three `invoice-sheet` (scale 0.5, red tag "Regd. abstract") stacked x 140–540, y 300–760; arrow to one larger `invoice-sheet` scale 0.9 x 800–1070, y 300–660 with tag "**Branch summary**" + Hindi "शाखा सारांश" (36) under it; under the summary a label "तय official जोड़ता है" (Hindi 40). Right column x 1260–1800: sand card "**Parcel SA** दो या ज़्यादा" (Hindi 44) y 360–560, empty grey "authority →" line below it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three abstracts visible |
| 3.64 | wide | — | fade label "तय official जोड़ता है" |
| 4.70 | wide | — | draw arrow (0.6); pop branch summary at 5.14 |
| 7.62 | wide | — | slide up Parcel SA card from right |
| 11.46 | wide | — | fade "यही authority →" line under it; hold |

## s154
Continues: s153
Section label: PART 7 · Registration और Parcel Department
Idea: For Parcel SAs, the authority lies with Head of the Division.
In: cut · Framing: wide, still
Layout: as s153; under the Parcel SA card a `authority-letter` scale 0.9 x 1340–1700, y 620–1000 — strip reads "**Head of the Division**" (white 34), Hindi "डिवीज़न प्रमुख" (36) on the sheet.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s153 end state |
| 0.00 | wide | — | slide up authority-letter |
| 0.70 | wide | — | highlight "Division" on the strip |
| 3.98 | wide | — | type "senior assistant + साथी" on the sheet |
| 6.12 | wide | — | type "general duties" under it; hold |

## s155
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: MDW names each official's bags; parcel abstracts kept separately; exam confusion warning.
In: cut · Framing: wide, still
Layout: top half: sand MDW card x 120–900, y 260–520 "**MDW**: हर official के bags" (Hindi 44); beside it three `invoice-sheet` scale 0.45 with red tags "Parcel abstract" x 1000–1800, y 230–560. Bottom: postal-red banner x 120–1800, y 700–860, yellow warning triangle at left, "Exam में यहीं confusion" (white Hindi 52).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | MDW card visible |
| 1.60 | wide | — | highlight "bags" |
| 3.46 | wide | — | pop three parcel abstracts (stagger 0.25); "अलग-अलग" label pops over them at 5.50 |
| 7.13 | wide | — | slide red banner up; pulse at 8.23 (confusion) |

## s156
Continues: s155
Section label: PART 7 · Registration और Parcel Department
Idea: Remember the pair: Circle → Registration, Division → Parcel; then receipts & abstracts begin.
In: cut · Framing: wide, still
Component: exam-trap — banner kept from s155 ("जोड़ी याद रखिए" replaces subtext); two white cards: left "REGISTRATION DEPT" → "**Head of the Circle**" Hindi "सर्कल प्रमुख", stamp "C"; right "PARCEL DEPT" → "**Head of the Division**" Hindi "डिवीज़न प्रमुख", stamp "D"; sand remember bar "Circle: Registration · Division: Parcel".
Layout: banner y 180–330; cards x 120–930, 990–1800, y 380–780; bar y 830–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner visible (moved up to y 180) |
| 0.48 | wide | — | type "जोड़ी याद रखिए" in banner |
| 2.06 | wide | — | pop left card; type "Head of the Circle" at 3.58 |
| 5.00 | wide | — | pop right card; type "Head of the Division" at 6.28 |
| 7.99 | wide | — | slide up remember bar; underline "Circle"/"Division" in yellow; hold to cut (1 s hold covered, the next topic is only spoken) |

## s157
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: HSA hands over registered bags and parcel articles against receipt in the abstracts.
In: fade 0.4 · Framing: wide, still
Component: mail-flow — two lanes, left → right: HSA tile → item → abstract; no numbers, no cream band.
Layout: HSA tile (red circle with "**HSA**" white 48) x 160–400, y 440–680 shared by both lanes. Lane 1 y 300–480: `special-mail-bag` scale 0.4 "registered bags" → `invoice-sheet` scale 0.45 tag "Regd. abstract" + "receipt" chip. Lane 2 y 620–860: `parcel-box-icon` scale 0.5 + `registered-list-sheet` scale 0.35 tag "parcel list" → `invoice-sheet` tag "Parcel abstract" + "receipt" chip. Lane labels Hindi 40.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | HSA tile + lane 1 bag visible ("आए registered bags" from s156) |
| 0.52 | wide | — | draw arrow; pop Regd. abstract |
| 1.68 | wide | — | stamp "receipt" chip on it |
| 3.44 | wide | — | pop parcel box; list sheet pops at 5.46 |
| 7.12 | wide | — | draw arrow; pop Parcel abstract; stamp "receipt" at 8.74; hold |

## s158
Continues: s157
Section label: PART 7 · Registration और Parcel Department
Idea: Ready registered and parcel bags return to HSA on the same abstract, well before dispatch.
In: cut · Framing: wide, still
Layout: same lanes; a return arrow (green-free, ink) from each abstract back to the HSA tile drawn below the lanes; red chip bottom y 930: "dispatch से काफ़ी पहले" (white Hindi 44).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s157 end state |
| 0.54 | wide | — | pop a second small bag "तैयार" beside each abstract (stagger 0.6) |
| 3.60 | wide | — | highlight "उसी abstract" (both abstract tags pulse) |
| 4.60 | wide | — | draw return arrows to HSA (0.8) |
| 5.44 | wide | — | slide up red chip; highlight "काफ़ी पहले" at 6.82; hold |

## s159
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: Abstracts must be complete and balanced; idle Reg. and Parcel sorting cases stay locked.
In: cut · Framing: wide, still
Layout: left: big `invoice-sheet` scale 1.5 x 140–590, y 230–830, header "Abstract"; two column heads written "Receipts" | "Issues" (bold 36) with Hindi "प्राप्ति" | "जारी" (32); a balance mark "=" between totals at the bottom. Right: `sorting-case` scale 1.0 x 1000–1800, y 300–860, two small tags above it "Registration" · "Parcel" (bold 36).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | abstract sheet visible |
| 1.58 | wide | — | type "Receipts"; "Issues" at 2.60 |
| 5.18 | wide | — | pop "पूरे" chip under sheet |
| 6.16 | wide | — | pop green "= balanced" on totals |
| 8.08 | wide | — | slide in sorting-case from right; tags pop at 8.08 / 9.22 |
| 11.22 | wide | — | fade caption "sorting न हो रही हो" (Hindi 40) under the case |

## s160
Continues: s159
Section label: PART 7 · Registration और Parcel Department
Idea: Idle cases locked; in working hours each key with its department's assistant; abstracts completed before closing.
In: cut · Framing: wide, still
Layout: same; `key-icon` scale 0.8 appears right of the case; abstract sheet stays left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | case + abstract as in s159 |
| 0.34 | wide | — | fade #lock on the sorting case; caption swaps to "ताले में" (swap) |
| 1.88 | wide | — | caption swaps to "Working hours: चाबी assistant के पास" |
| 3.68 | wide | — | pop key-icon; tag written "Dept. assistant" at 5.50 |
| 7.80 | wide | — | fade heading over abstract "दिन बंद होने से पहले" (Hindi 40 red) |
| 12.72 | wide | — | highlight "पूरे" chip; hold |

## s161
Continues: s160
Section label: PART 7 · Registration और Parcel Department
Idea: Totals of both sides matched; incoming registered/parcel lists checked complete and stamped.
In: cut · Framing: wide, still
Layout: abstract left as before; right side: case cuts out for `registered-list-sheet` scale 1.1 x 1100–1460, y 280–760, band "Regd. / Parcel list" (white 34), and `date-stamp-tool` scale 0.8 standing on the page's base line beside it at x 1550, y 520–760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | abstract with totals |
| 1.10 | wide | — | highlight both totals; green tick at 1.54 |
| 2.46 | wide | — | slide list sheet in from right |
| 4.64 | wide | — | pop "पूरी ✓" label above list |
| 7.16 | wide | — | stamp a round red postmark (no date) onto the list's corner (stamp word); date-stamp-tool fades in beside it just before (6.8) |

## s162
Continues: no
Section label: PART 7 · Registration और Parcel Department
Idea: At close, four things go to HSA: work papers, empty spare bags, stationery to return, sorting-case key.
In: cut · Framing: wide, still
Layout: HSA tile at right x 1480–1760, y 360–640 (red circle "**HSA**"). Four white item cards stacked left x 140–1300, each 150 tall from y 260: 1 Department के work papers (`invoice-sheet` 0.3 icon) · 2 खाली spare bags (`special-mail-bag` 0.25) · 3 लौटाई जाने वाली stationery (ink pencil+pad icon in-scene) · 4 Sorting case की चाबी (`key-icon` 0.4). Hindi 42, red number badges. Arrows card → HSA.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "काम बंद होने पर → HSA" (red 50, y 190) + HSA tile |
| 3.16 | wide | — | pop four empty number badges 1–4 (stagger 0.15) |
| 5.30 | wide | — | slide card 1 text |
| 7.48 | wide | — | slide card 2 |
| 9.14 | wide | — | slide card 3 |

## s163
Continues: s162
Section label: PART 7 · Registration और Parcel Department
Idea: The fourth: the sorting case key.
In: cut · Framing: wide, still
Layout: same as s162.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards visible |
| 0.60 | wide | — | slide card 4 "Sorting case की चाबी" with key icon |
| 1.66 | wide | — | highlight "चाबी"; hold to cut |

## s164
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Part 8 opens: transit work belongs to the Mail Guard or Mail Agent — Volume VII Rule 105; "Head Mail Guard" in common rules.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — kicker "PART 8 · भाग 8", title "Mail Guard, Head Mail Guard and Mail Agent", Hindi line "Transit का काम", stamp with `sorting-case-emblem`, value "08", progress "Part 8 of 13". Then a document card replaces the subtitle area.
Layout: title x 120–1100, y 230–520; stamp x 1260–1760, y 230–620; white document card x 120–1800, y 680–960: source label "Postal Manual Volume VII · Rule 105" (red 40, no quoted English text since the narration gives none) + "सार (gist): Transit का काम, Mail Guard या Mail Agent की ज़िम्मेदारी" (Hindi 40 grey).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + stamp |
| 1.28 | wide | — | highlight "Mail Guard"; "Mail Agent" at 2.68 |
| 5.32 | wide | — | slide up document card; stamp red postmark "Rule 105" at 6.58 |
| 8.48 | wide | — | fade small sand chip under title "Common rules: **Head Mail Guard** = ?" (Hindi 40) at x 120, y 560; hold |

## s165
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: "Head Mail Guard" in common rules means the set's in-charge for that duty; Volume VII Chapter II gives general rules.
In: cut · Framing: wide, still
Component: key-term — term "**Head Mail Guard**", translation "हेड मेल गार्ड"; meaning card "उस duty के लिए set का in-charge official"; replace chain panel with a rule chip "Volume VII · Chapter II: general rules"; no exam pill.
Layout: stamp term card x 120–820, y 260–700; meaning card x 900–1800, y 260–700 (Hindi 46); chip x 120–1800, y 780–920.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card visible |
| 0.42 | wide | — | slide in meaning card; type meaning |
| 2.50 | wide | — | highlight "in-charge official" |
| 4.27 | wide | — | slide up Chapter II chip |
| 6.73 | wide | — | highlight "general rules"; hold |

## s166
Continues: s165
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Chapter II applies everywhere — transit sections, sorting and transit mail offices — except where a rule clearly can't apply.
In: cut · Framing: wide, still
Layout: Chapter II chip stays at top (moved y 200–330 via a cut layout); term cards gone. Three white tiles x 120–1800, y 420–720: "**Transit sections**" (`rail-wagon-icon` 0.5) · "**Sorting Mail Offices**" (`sorting-case-emblem` 0.3) · "**Transit Mail Offices**" (`special-mail-bag` 0.35); each with Hindi 36 beneath. Bottom slate-grey note y 820–940: "अपवाद: जहाँ नियम लागू ही न हो" (Hindi 42).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Chapter II chip |
| 0.20 | wide | — | pop tile 1 |
| 2.16 | wide | — | pop tile 2 |
| 2.96 | wide | — | pop tile 3 |
| 4.82 | wide | — | green "सब पर लागू" tick bar under tiles |
| 6.10 | wide | — | fade exception note |

## s167
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: In that chapter, "Head Sorting Assistant" means the set's in-charge: HSA, Mail Agent or Mail Guard.
In: cut · Framing: wide, still
Layout: top card x 120–1800, y 220–420: "Chapter II में **Head Sorting Assistant** =" (Hindi/English 50) ; "set का in-charge official" yellow-band below y 470. Three red pills y 640–800: "**HSA**" · "**Mail Agent**" · "**Mail Guard**" (white 52), x 200, 760, 1320, each 400 wide.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | "अपवाद…" exception line from s166 replaced; top card visible with "Chapter II में" |
| 2.44 | wide | — | type "Head Sorting Assistant" |
| 5.20 | wide | — | fade "set का in-charge official"; highlight at 6.26 |
| 7.96 | wide | — | pop pill HSA |
| 9.28 | wide | — | pop pill Mail Agent |

## s168
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Mail Guard / Mail Agent handles receipt, custody and dispatch of closed mails, plus articles posted in the van or office.
In: cut · Framing: wide, still
Layout: new layout, anchored at 0.00 by the red pill "**Mail Guard / Mail Agent**" top-left x 120–820, y 220–320. Centre: `special-mail-bag` scale 0.9 (sealed closed mail) x 260–580, y 380–800; three chips right of it x 700–1250: "receipt" · "custody" · "dispatch" (bold 44, Hindi beneath 34: प्राप्ति · सुरक्षा · भेजना). Right x 1350–1800: `rail-wagon-icon` 0.9 with a small envelope slot icon, caption "van/office में post हुए articles" (Hindi 38).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill visible (completes "या Mail Guard") |
| 3.86 | wide | — | pop closed bag; label "closed mails" at 4.30 |
| 5.00 | wide | — | slide chip receipt |
| 5.90 | wide | — | slide chip custody |
| 6.60 | wide | — | slide chip dispatch |
| 9.24 | wide | — | fade wagon + caption |

## s169
Continues: s168
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: His responsibility starts when articles are taken out of letter boxes, or when closed mails are handed over.
In: cut · Framing: wide, still
Photo: india-post-letter-box-cutout — cut-out standing on the page, paper edge (`vs-cutout`), 1° tilt, caption "Letter box · लेटर बॉक्स" + credit.
Layout: chips and bag from s168 fade to supporting grey (keep them, 0.4 opacity) at top row y 200–380 shrunk? Keep positions; new "शुरू कब?" row below: photo x 160–520, y 480–1000; centre timeline arrow y 720 from x 600 to 1780 with two start markers: "letter box से निकलना" (Hindi 40) and "section / office / carrier closed mails सौंपे" (Hindi 40).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s168 layout |
| 0.00 | wide | — | earlier chips colour to grey (0.4) |
| 3.12 | wide | — | fade heading "ज़िम्मेदारी शुरू" (red 44) at x 600, y 520 |
| 4.24 | wide | — | pop letter box photo |
| 5.76 | wide | — | draw arrow; marker 1 text at 6.56 |
| 7.86 | wide | — | marker 2 "या" + text, the three words section · office · carrier landing at 8.72/9.64/10.58 |

## s170
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: It lasts until bags are delivered or dispatched; contents of closed forward mails are not his concern.
In: cut · Framing: wide, still
Layout: left half: timeline bar "शुरू → **deliver / dispatch** तक" (Hindi 44) x 120–900, y 260–420. Right half: big `special-mail-bag` scale 1.2 x 1150–1580, y 330–880 tagged "closed forward" (bold 34 on its tag); inside-bag hint: three small envelope outlines drawn over the bag body, slate; a slate cross circle over them comes later.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline bar with "शुरू" |
| 1.32 | wide | — | type "deliver / dispatch तक" |
| 4.34 | wide | — | pop bag; tag text at 4.74 |
| 6.44 | wide | — | draw the three envelope outlines inside |
| 8.04 | wide | — | caption under bag "उसका कोई…" (Hindi 40) fades |

## s171
Continues: s170
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: No concern with articles inside; but a transit bag addressed to his section/office he opens and deals with the bags inside.
In: cut · Framing: wide, still
Layout: s170 right side; left side now a transit bag (`special-mail-bag` 1.2, tag "transit · उसके नाम") x 220–650, y 330–880 with three small bags (`special-mail-bag` 0.3) that rise out of its mouth onto the floor line y 900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | closed forward bag with envelopes |
| 0.28 | wide | — | slate cross over the envelopes; caption swaps to "लेना-देना नहीं" |
| 1.00 | wide | — | timeline bar out (0.35) |
| 1.30 | wide | — | pop transit bag at left; tag text at 2.64 |
| 4.78 | wide | — | highlight tag "खोलता है" label beside it |
| 6.74 | wide | — | three inner bags move out to the floor line (stagger 0.2); arrow "आगे" at 7.42 |

## s172
Continues: s171
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Opening the outer transit bag doesn't allow opening forward bags inside; his duties list follows.
In: cut · Framing: wide, still
Layout: s171; the inner bags on the floor carry tags "forward"; a slate "खोलना मना" bar under them y 960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | transit bag + inner bags |
| 0.60 | wide | — | pulse transit bag |
| 2.92 | wide | — | tags "forward" pop on inner bags |
| 3.60 | wide | — | slate cross on the inner bags; slate bar "अंदर के forward bags खोलने की इजाज़त नहीं" at 4.30 |
| 6.12 | wide | — | fade grey heading top "उसके काम: list screen पर" (Hindi 42) y 200; hold |

## s173
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Mail Guard or Mail Agent must — 7 duties in full; plus registered bags closed by an authorised TMO.
In: fade 0.4 · Framing: wide, still
Component: step-list — two columns, red number badges, Hindi items 40 px with English inline.
Layout: title "Mail Guard या Mail Agent को पक्का करना है" red 46 y 200; cards 130 tall from y 260: left x 110–930: 1 Bags और articles की जाँच · 2 सही disposal · 3 Transit bags में सही contents · 4 सही बंद और label; right x 990–1810: 5 सही seal · 6 फटा या बेकार bag नहीं · 7 Irregularity की report और पूरे work papers. Sand strip y 860–980: "Authorised **TMO** के बंद किए registered bags की ज़िम्मेदारी भी" (Hindi 40).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + cards 1–2 |
| 0.70 | wide | — | highlight card 1 |
| 1.54 | wide | — | pop cards 3, 4 (stagger 0.4); highlight 3 at 3.10 |
| 3.48 | wide | — | pop cards 5, 6, 7 (stagger 0.35); highlight 7 at 4.86 |
| 6.04 | wide | — | slide up sand strip |
| 10.54 | wide | — | highlight "registered bags" |

## s174
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: (…and bundles.) Attendance in a Transit Mail Office: sign the register and write arrival time.
In: cut · Framing: wide, still
Layout: top grey line continuing the strip: "… और bundles की भी" (Hindi 42) y 200 for the first 3 s; heading "Attendance · Transit Mail Office" (red 48) y 260 from 3.18. Centre `form-register` scale 2.2 x 340–1570, y 340–1000; left header written "Attendance register" (bold 34), right header "आने का समय" (Hindi 34); one row filled with an ink signature scribble and a time "—:—" placeholder (no invented time; draw "समय" tick box).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | carry-over line "… और bundles की भी" |
| 3.18 | wide | — | fade heading |
| 4.32 | wide | — | slide up register |
| 8.34 | wide | — | type header "Attendance register" |
| 9.68 | wide | — | draw signature scribble in row 1 |
| 11.04 | wide | — | draw time tick in "आने का समय" column; hold |

## s175
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: In a section, the in-charge reaches the railway station on time and checks officials, work papers and equipment are present.
In: cut · Framing: wide, still
Layout: left `rail-wagon-icon` scale 1.4 at x 120–650, y 350–750 on a platform line y 760, caption "railway station · तय समय" (Hindi 40). Right: checklist card x 820–1800, y 300–860 with three rows and empty tick boxes: "बाकी officials" · "Work papers" · "ज़रूरी सामान" (Hindi/English 46).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Section में in-charge" (red 48, y 210) + wagon |
| 1.96 | wide | — | fade caption "तय समय पर station" |
| 4.82 | wide | — | slide in checklist card |
| 6.68 | wide | — | green tick row 1 |
| 7.82 | wide | — | tick row 2 |
| 9.22 | wide | — | tick row 3; hold |

## s176
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: In a running section without an attendance register, officials sign the daily report against their duties, in order.
In: cut · Framing: wide, still
Layout: left: small `form-register` 0.8 with slate cross x 160–610, y 380–600, caption "attendance register नहीं" (Hindi 40). Right: `invoice-sheet` scale 1.8 x 900–1440, y 240–960, header "Daily report" (bold 34); rows show "duty 1 … sign", "duty 2 … sign", "duty 3 … sign" (Inter 32 grey) with signature scribbles.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "चलता section" (red 48, y 210) + register icon |
| 2.22 | wide | — | slate cross on register; caption fades |
| 3.78 | wide | — | slide up daily report sheet |
| 5.66 | wide | — | type "duty" labels on rows |
| 7.10 | wide | — | draw signatures in order (stagger 0.3); hold |

## s177
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Exchange order: at an exchange station the section's official first takes inward mails.
In: fade 0.4 · Framing: wide, still
Component: compare-cards — two side-by-side cards; left red band "**Section**" (Hindi "सेक्शन") with "Section receives first" English line + steps "1 inward लेना · 2 outward देना"; right yellow band "**Mail office**" with "Mail office delivers first" + "1 outward देना · 2 inward लेना"; no VS disc; takeaway "क्रम उल्टा मत कीजिए".
Layout: heading "Exchange का क्रम" (red 52) y 200; left card x 120–900, y 280–900: `rail-wagon-icon` 0.8 top, arrow into the wagon (inward) ink. Right card x 1020–1800 waits.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading + slate warning chip "उल्टा मत कीजिए" (right of heading) |
| 4.96 | wide | — | slide in left card with wagon |
| 6.30 | wide | — | fade line "Section receives first" |
| 6.84 | wide | — | draw arrow into wagon labelled "1 inward लेना" |

## s178
Continues: s177
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Then the section gives outward; the mail office does the reverse.
In: cut · Framing: wide, still
Layout: same; right card x 1020–1800 with `post-office-icon` 0.8 at top.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card with inward arrow |
| 0.28 | wide | — | draw arrow out of wagon "2 outward देना" |
| 1.80 | wide | — | slide in right card |
| 2.82 | wide | — | pulse warning chip "उल्टा" |

## s179
Continues: s178
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Mail office first gives outward, then takes inward; Head of the Circle may let the section give first at big exchange stations.
In: cut · Framing: wide, still
Layout: same; right card gets "Mail office delivers first" + arrows "1 outward देना", "2 inward लेना". Sand strip y 930: "बड़े exchange station: **Head of the Circle** section को पहले देने दे सकता है" (Hindi 38).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 0.00 | wide | — | fade "Mail office delivers first" |
| 0.44 | wide | — | draw arrow "1 outward देना" |
| 2.52 | wide | — | draw arrow "2 inward लेना"; hold |
| 3.86 | wide | — | slide up sand strip |
| 8.80 | wide | — | highlight "पहले देने"; hold |

## s180
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: (so there's room in the van.) Carrier stays outside the van; exchange with local PO happens at the mail office door.
In: cut · Framing: wide, still
Layout: left: `rail-wagon-icon` scale 1.6 x 120–720, y 300–700 with a sand "जगह" box appearing inside door; a small sand "Carrier" pill tag with an outward arrow outside the door at x 790, y 560–720. Right: `post-office-icon` 1.2 x 1180–1560, y 330–650, door highlighted, label "**Local Post Office** ↔ mail office का दरवाज़ा" (Hindi 38) y 760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | wagon visible; caption "ताकि van में जगह बने" (Hindi 42, y 220) |
| 1.16 | wide | — | pop sand "जगह" box inside wagon |
| 2.43 | wide | — | pop carrier icon outside; label "Carrier: van के बाहर" at 4.43 |
| 5.71 | wide | — | slide in post office icon |
| 8.75 | wide | — | highlight door; label fades in |

## s181
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Who may enter the van: mail office staff (by PMG) for loading/unloading; authorised officials for cage transit bags.
In: cut · Framing: wide, still
Layout: centre `rail-wagon-icon` 1.5 x 610–1310, y 260–620. Two cards below y 680–960: left x 120–900 "**Postmaster-General** की इजाज़त: loading / unloading में मदद" (Hindi 40); right x 1020–1800 "**Prescribed cage transit bags** खोलना / बंद करना" (Hindi 40).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | wagon + heading "Van में कौन जा सकता है?" (red 48, y 200) |
| 0.00 | wide | — | slide left card (PMG) |
| 3.22 | wide | — | highlight "loading"; "unloading" at 4.04 |
| 5.94 | wide | — | draw arrow from card into van door |
| 8.12 | wide | — | slide right card; highlight "cage" at 8.78 |

## s182
Continues: s181
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Authorised officials too; then: where is receipt taken? Without a mail list, in a receipt book.
In: cut · Framing: wide, still
Layout: s181 for 3.9 s, then cut sub-shot `#receipt` (cut at 3.91): heading "Receipt कहाँ?" (red 52, y 200); left `registered-list-sheet` 0.8 x 200–460, y 330–670 crossed in slate ("mail list नहीं"); right `form-register` 1.4 x 900–1680, y 320–850, left header "Receipt book" (bold 34), row "bag receipt" (Inter 32).
Sub-shots: `#van` 0, `#receipt` 3.91.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #van: right card; arrow into van draws (0.6) "authorised officials" |
| 3.91 | wide | — | #receipt: heading + list sheet |
| 6.39 | wide | — | slate cross on list sheet; caption "mail list नहीं" |
| 9.71 | wide | — | slide up receipt book |
| 11.13 | wide | — | type "bag receipt" in row 1 |

## s183
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: In other set cases the carrier takes receipt in the Mail Peon's Book, Form MS-28; then closing a transit bag.
In: cut · Framing: wide, still
Component: key-term — term "**Form MS-28**", translation "Mail Peon's Book · मेल पियन बुक"; meaning card "बाकी तय मामलों में carrier की receipt"; chain panel replaced by `form-register` 0.8 with header "MS-28"; exam pill kept "Exam".
Layout: stamp term x 120–800, y 250–700; meaning x 880–1800, y 250–700; bottom sand chip y 800–940 "आख़िर में: transit bag बंद करना" (Hindi 44).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | meaning card "बाकी तय मामलों में" visible |
| 1.60 | wide | — | type "carrier की receipt" |
| 3.08 | wide | — | pop stamp card with "Mail Peon's Book" |
| 5.36 | wide | — | stamp "Form MS-28" big on the term card; highlight |
| 7.69 | wide | — | slide up bottom chip |

## s184
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Closing a transit bag, step 1: due and unusual bags matched with the mail list; condition, cord, labels, seals checked.
In: cut · Framing: wide, still
Layout: left `registered-list-sheet` 1.3 x 140–560, y 260–810, band "Mail list" (white 34). Centre row of three `special-mail-bag` 0.55 x 700–1300, y 360–640 with tags "due" · "due" · "unusual" (Inter 32). Right checklist card x 1380–1800, y 260–860: "हालत" · "डोरी" · "labels" · "seals" (Hindi/English 44) with tick boxes.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "1 · मिलान और जाँच" (red 46, y 200) + mail list |
| 0.58 | wide | — | pop bags 1–2 "due"; bag 3 "unusual" at 1.46 |
| 3.02 | wide | — | draw dotted match lines list → bags (0.6) |
| 5.56 | wide | — | tick "हालत" |
| 6.44 | wide | — | tick "डोरी" |
| 6.92 | wide | — | tick "labels" |
| 7.82 | wide | — | tick "seals"; hold |

## s185
Continues: no
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Step 2: bags and mail list go into the transit bag; it is always closed in front of HSA, Head Mail Guard or Mail Agent.
In: cut · Framing: wide, still
Layout: centre-left big `special-mail-bag` 1.4 x 300–800, y 280–920, tag "transit"; small bags and a mini list sheet at its left drop in via `place` into its mouth. Right: three red pills stacked x 1100–1780, y 330–750: "**HSA**", "**Head Mail Guard**", "**Mail Agent**" (white 44) with header "सामने" (Hindi 44).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "2 · Transit bag में" + transit bag, two small bags + list beside it |
| 0.30 | wide | — | fall small bags into the transit bag mouth (stagger 0.3) |
| 1.16 | wide | — | fall mail list in |
| 5.46 | wide | — | fade header "हमेशा … के सामने" |
| 6.10 | wide | — | pop pill HSA |
| 7.52 | wide | — | pop pill Head Mail Guard |
| 9.06 | wide | — | pop pill Mail Agent |

## s186
Continues: s185
Section label: PART 8 · Mail Guard, Head Mail Guard और Mail Agent
Idea: Closed and sealed under their direct supervision; another member closing it unsupervised breaks the rule.
In: cut · Framing: wide, still
Photo: sealed-mail-bag — small framed cut-out top right x 1450–1800, y 760–1000 with caption "Sealed bag · सील बंद" + credit (drawn seal on the bag if not found).
Layout: same; below the pills a green bar "सीधी निगरानी में बंद + seal ✓" (Hindi 40) y 800–900 x 900–1400; slate bar "बिना निगरानी = नियम पूरा नहीं" y 940–1020 x 900–1400 with slate cross.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | transit bag + three pills |
| 0.64 | wide | — | highlight "सामने" header (सीधी निगरानी) |
| 1.90 | wide | — | pop red seal circle on the bag neck (stamp) |
| 2.60 | wide | — | slide up green bar; photo pops |
| 5.58 | wide | — | slide up slate bar; slate cross at 8.94; hold (trap-like hold) |

## s187
Continues: no
Section label: RECAP · PART 7 और 8
Idea: Recap 4 opens; keyword 1: many Registration SAs → Head of the Circle.
In: wipe from right 0.6 · Framing: wide, still
Component: recap-card — title "Part 7 और 8", seal "5"; five rows (row height 130, English 40 / Hindi 34): 1 **Registration SAs** "कई Registration SA" → pill "Head of the Circle"; 2 **Parcel SAs** → pill "Head of the Division"; 3 **Insured transfer** "बीमित transfer" → pill "detailed entry"; 4 **Exchange** → pill "section पहले लेता · mail office पहले देता", with a small sub-chip under it "Carrier receipt: **MS-28**"; 5 **Transit bag** → pill "in-charge की सीधी निगरानी".
Layout: envelope card x 160–1760, y 190–1010.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card with flap, title, seal |
| 5.58 | wide | — | slide row 1 term |
| 9.12 | wide | — | pop pill "Head of the Circle"; draw green tick at 9.82 |

## s188
Continues: s187
Section label: RECAP · PART 7 और 8
Idea: Parcel SAs → Head of the Division; insured transfer always on detailed entry.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 ticked |
| 0.32 | wide | — | slide row 2 |
| 2.96 | wide | — | pill "Head of the Division"; green tick |
| 3.76 | wide | — | slide row 3 |
| 6.56 | wide | — | pill "detailed entry"; green tick at 8.08 |

## s189
Continues: s188
Section label: RECAP · PART 7 और 8
Idea: Exchange: section takes first, mail office gives first; carrier receipt in Form MS-28.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked; slide row 4 "Exchange" |
| 0.84 | wide | — | pill part "section पहले लेता" |
| 2.60 | wide | — | pill part "mail office पहले देता"; green tick at 4.02 |
| 4.44 | wide | — | fade sub-chip "Carrier receipt:" |
| 7.90 | wide | — | type "**MS-28**" in sub-chip; small green tick at 8.30 |

## s190
Continues: s189
Section label: RECAP · PART 7 और 8
Idea: Transit bag closed and sealed under the in-charge's direct supervision.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–4 ticked; slide row 5 "**Transit bag**" |
| 0.86 | wide | — | pill "in-charge की सीधी निगरानी" |
| 4.04 | wide | — | green tick row 5; hold to cut (≥ 1 s after tick) |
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

## s194
Continues: s193
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Row 1 finishes (accounts); row 2: Sub-Record Office at a mail-office station, for that office and its attached sections.
In: cut · Framing: wide, still
Layout: same table; row 2 y 620–870.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table as s193 ended |
| 0.92 | wide | — | "+ accounts" fades under the bills lines |
| 2.76 | wide | — | outline moves: row 1 outline out, row 2 col 1 **Sub-Record Office** (Hindi "उप रिकॉर्ड कार्यालय") pops; new yellow outline draws round row 2 |
| 4.58 | wide | — | col 2 "mail office वाले station पर" fades |
| 7.36 | wide | — | col 3 "उस office" fades |
| 9.44 | wide | — | "+ attached sections के लिए" fades; hold to cut (full table readable ~2 s) |

## s195
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: A Sub-Record Officer may also do the work of HSA, Sub-Sorting Assistant or Mail Agent; Record Office staff are directly under the Record Officer.
In: cut · Framing: wide, still
Layout: left red card **Sub-Record Officer** (x 120–820, y 220–440, white 56 px, Hindi beneath). Right: heading "साथ में ये काम भी" (x 920, y 250, 48 px) and three white pills stacked x 920–1780, y 320–620: **HSA**, **Sub-Sorting Assistant**, **Mail Agent**. Bottom band (y 720–940): sand chain card "Record Office staff → सीधे Record Officer के नीचे" with an ink arrow.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Sub-Record Officer card on |
| 0.92 | wide | — | heading "साथ में ये काम भी" fades |
| 2.30 | wide | — | pill HSA pops |
| 4.02 | wide | — | pill Sub-Sorting Assistant pops |
| 5.56 | wide | — | pill Mail Agent pops |
| 8.45 | wide | — | bottom card slides up with "Record Office staff" |
| 10.31 | wide | — | arrow draws; "सीधे Record Officer के नीचे" fades; "सीधे" underlined at 10.97; hold |

## s196
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The Superintendent's instructions usually reach the HSA through the Record Officer, e.g. sorting-list changes, departmental procedure.
In: cut · Framing: wide, still
Component: mail-flow — three round stops only, left → right: Superintendent → Record Officer → HSA (English bold, Hindi beneath); no cream band.
Layout: stops at x 330 / 960 / 1590, y 440 (r 130); a document `authority-letter` (scale 0.35) rides above the first arrow as "निर्देश". Two sand example chips below, x 360–940 and 980–1560, y 760–880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Superintendent stop on, letter beside it |
| 1.12 | wide | — | label "निर्देश" fades over the letter |
| 1.86 | wide | — | HSA stop pops (right) |
| 4.10 | wide | — | Record Officer stop pops in the middle; both arrows draw (0.8); "आम तौर पर" grey under the middle |
| 6.94 | wide | — | chip "sorting list के बदलाव" pops |
| 8.82 | wide | — | chip "departmental procedure" pops; hold |

## s197
Continues: s196
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Exception: where the mail office's head is himself the Sub-Record Officer, instructions come straight from the Superintendent. Then: one personal duty.
In: cut · Framing: wide, still
Layout: top chain as s196 (chips fade to grey). Second row y 640: sand card "mail office का head = Sub-Record Officer" (x 120–900) and a direct green arrow Superintendent → HSA curving under the middle stop. Bottom-right yellow-edged pill "एक personal duty" (x 1280–1800, y 880–970).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chain and chips on; chips colour to grey |
| 1.90 | wide | — | sand card slides up |
| 4.14 | wide | — | direct arrow draws Superintendent → HSA; "सीधे" label at 4.68 |
| 7.04 | wide | — | "एक personal duty" pill pops; hold |

## s198
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The HSA himself collects the set's work papers from the Record Officer; it can't be delegated to another Sorting Assistant.
In: cut · Framing: wide, ends pushed in 5 % on #khud, returns before cut
Layout: Record Officer card left (x 120–600, y 330–560), HSA card right (x 1320–1800); `invoice-sheet` stack (scale 0.7) travels the arrow between them. Under HSA a big word "खुद" (64 px, red) with underline. Bottom: slate pill "दूसरा Sorting Assistant" (x 560–1360, y 800–900).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards on |
| 2.06 | wide | — | work-papers stack pops at centre, label "set के work papers" |
| 3.10 | wide | — | arrow draws Record Officer → HSA |
| 4.22 | push 1.05 on #khud | — | "खुद" fades; underline draws |
| 8.32 | wide | — | slate pill fades |
| 9.44 | wide | — | strike on slate pill; slate cross pops; "नहीं सौंपा जा सकता" grey under; hold |

## s199
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: For transit staff the Record Officer hands over the next trip's papers to Mail Agent, Head Mail Guard or Mail Guard.
In: cut · Framing: wide, still
Layout: right column three pills x 1180–1780, y 260 / 420 / 580: **Mail Agent**, **Head Mail Guard**, **Mail Guard**. Left: Record Officer card (x 120–620, y 380–600). `invoice-sheet` (scale 0.7) between with tag "अगला trip / working period". Bottom note y 820: "ज़रूरी entries".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill Mail Agent on, Record Officer card on |
| 1.14 | wide | — | Head Mail Guard pill pops |
| 2.44 | wide | — | Mail Guard pill pops |
| 4.06 | wide | — | papers pop with tag |
| 6.14 | wide | — | arrow draws Record Officer → papers → pills |
| 8.98 | wide | — | "ज़रूरी entries" fades at bottom; hold |

## s200
Continues: s199
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Completed, stamped papers return to the Record Officer, who stamps the set's daily report.
In: cut · Framing: wide, still
Layout: as s199; a return arrow under the first (right → left, green). A second `invoice-sheet` (scale 0.7) "daily report" at x 1000, y 780, with a red round postmark landing on it.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s199 layout |
| 1.02 | wide | — | small round stamp mark pops on the papers |
| 2.40 | wide | — | return arrow draws to Record Officer; label "पूरे, stamp लगे" |
| 6.54 | wide | — | daily-report sheet slides up, label "daily report" |
| 7.58 | wide | — | red postmark stamps on it (word "Record Officer" round it); hold |

## s201
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Every RMS Sorting Assistant keeps a rough notebook: every irregularity goes in at once — mis-sending, damage, tampering marks.
In: cut · Framing: wide, still
Component: key-term — term **Rough notebook**, Hindi "रफ़ नोटबुक" beneath; drop the chain panel and chips; the meaning card becomes the open `rough-notebook`.
Layout: stamp-edged term card x 120–760, y 220–520. `rough-notebook` (scale 2.2) x 860–1780, y 230–890; handwritten entries (Caveat-free: Noto Devanagari 44 px) on its lines.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | term card on |
| 2.44 | wide | — | term underline; notebook draws on (0.8) |
| 4.05 | wide | — | heading on page "हर irregularity · दिखते ही" types |
| 8.14 | wide | — | line 1 "Mis-sending" types |
| 9.44 | wide | — | line 2 "damage" types |
| 10.42 | wide | — | line 3 "छेड़छाड़ के निशान" types; hold |

## s202
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Whose initials on an entry? The official who detects it; on an assistant's entry also the Postmaster or HSA.
In: cut · Framing: wide, still
Layout: left: `rough-notebook` (scale 1.5) x 120–760, y 300–760 with one entry line highlighted. Heading "Entry पर initials किसके?" x 860, y 250 (52 px). Right three initial pills stacked x 860–1780, y 360 / 540 / 720 (each 150 tall) with a small ink initial scribble at their left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | notebook and heading on |
| 0.66 | wide | — | highlight sweeps the entry line |
| 1.76 | wide | — | pill 1 "पकड़ने वाला official" slides in |
| 4.84 | wide | — | pill 2 label "Assistant की entry पर" fades |
| 6.36 | wide | — | pill 2 "+ Postmaster या HSA" types; hold |

## s203
Continues: s202
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: If the entry is against an official of the same office or section, he initials too; these notebooks make the set's daily report.
In: cut · Framing: wide, still
Layout: as s202; pill 3 at y 720. Arrow from the notebook down-right to a small `invoice-sheet` "daily report" (scale 0.5) at x 1500–1660, y 860 — pills 1–2 fade to grey first.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s202 layout |
| 2.98 | wide | — | pill 3 "जिसके खिलाफ़ entry, वो official भी" slides in |
| 6.74 | wide | — | pills colour to grey |
| 7.24 | wide | — | arrow draws from notebook |
| 9.28 | wide | — | daily-report sheet pops at arrow end, label "daily report"; hold |

## s204
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The daily report is Form MS-83; the HSA writes it from his and the other assistants' rough notebooks.
In: cut · Framing: wide, still
Component: key-term — term **Form MS-83**, Hindi "दैनिक रिपोर्ट (daily report)" beneath; meaning card → "HSA लिखता है"; chain panel → two small notebooks feeding the form.
Layout: stamp card x 120–760, y 220–560. `invoice-sheet` (scale 1.4) x 960–1380, y 230–790, header written "MS-83". Red pill "HSA लिखता है" x 1440–1800, y 330. Two `rough-notebook` (scale 0.5) at x 140 and 470, y 720 with arrows to the form.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form sheet with "Daily report" label on |
| 1.78 | wide | — | stamp card pops with **Form MS-83** |
| 3.10 | wide | — | pill "HSA" pops; "लिखता है" types at 5.14 |
| 6.10 | wide | — | notebook 1 "अपनी" pops |
| 6.96 | wide | — | notebook 2 "बाकी assistants" pops |
| 8.32 | wide | — | both arrows draw to the form; hold |

## s205
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The HSA sends MS-83 through the Record Officer to the Superintendent or Superintendent (Sorting). Then the trap begins.
In: cut · Framing: wide, still
Component: mail-flow — three stops: HSA → Record Officer → Superintendent / Superintendent (Sorting); then exam-trap banner slides down over the top band.
Layout: stops x 330 / 960 / 1590, y 560; MS-83 sheet (scale 0.4) rides the first arrow. Trap banner full width y 180–330.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | HSA stop with MS-83 sheet on |
| 0.52 | wide | — | Record Officer stop pops; arrow draws; "के ज़रिए" grey |
| 2.40 | wide | — | Superintendent stop pops; arrow draws |
| 3.48 | wide | — | "या Superintendent (Sorting)" fades under it |
| 6.22 | wide | — | exam-trap banner slides down: "EXAM TRAP · परीक्षा का जाल" |
| 7.46 | wide | — | banner line "Record Officer report आगे भेजता है" types; hold |

## s206
Continues: s205
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Trap: the HSA writes, the RO forwards (wrong option struck). Then what goes into the report.
In: cut · Framing: wide, still
Component: exam-trap — two cards under the banner: left slate card "Record Officer writes MS-83" (struck, slate cross), right card with green tick "HSA writes · RO forwards".
Layout: sub-shots `shots: [[0,'#trap'],[2.71,'#contents']]`. #trap: banner y 180–330; cards x 120–900 and 1020–1800, y 400–760. #contents: MS-83 sheet (scale 1.2) x 120–560; two sources cards right x 700–1800, y 300 / 560.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #trap: banner + both cards on; strike draws on left card |
| 0.54 | wide | — | green tick on right card; "HSA writes" highlighted; hold 1 s+ |
| 2.71 | wide | — | cut to #contents: MS-83 sheet on, heading "Report में" |
| 3.73 | wide | — | card 1 "HSA की देखी irregularities" slides in |
| 7.43 | wide | — | card 2 "दूसरे assistants की बताई irregularities" slides in |

## s207
Continues: s206
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Both kinds go in; each entry starts with the office or section's name, then a short statement.
In: cut · Framing: wide, still
Layout: #contents as s206; the two cards fade to grey; bottom band y 780–940: one entry row drawn on the form style: red tag "office / section का नाम" (x 700–1160) + white box "छोटा statement" (x 1200–1800).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | contents on; "दोनों" bracket draws round both cards |
| 1.76 | wide | — | cards colour to grey; label "हर entry" at y 740 fades |
| 2.64 | wide | — | red tag pops |
| 6.94 | wide | — | statement box pops; "ज़रूरी ब्योरा" grey inside; hold |

## s208
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Entries are numbered in one continuous series; an extract report keeps the same number; any fax or urgent message sent is copied into the report.
In: cut · Framing: wide, still
Layout: daily report sheet (drawn white card) x 120–760, y 220–900 with entry numbers 1, 2, 3 on its left margin (60 px). Extract report card x 860–1300, y 300–700 with entry "3". Message slip (white, red edge) x 1380–1800, y 560–880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | report card on with title "Daily report" |
| 2.40 | wide | — | numbers 1, 2, 3 pop, stagger 0.2; "लगातार numbering" label |
| 4.20 | wide | — | extract card slides from right, title "Extract report" |
| 6.46 | wide | — | "3" on extract highlights; entry 3 on report highlights |
| 8.60 | wide | — | message slip pops: "fax / urgent message" |
| 11.86 | wide | — | arrow draws slip → report; "copy" label; hold |

## s209
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: A sent message's copy carries time, class and sending station; incoming messages are attached in original, with the action taken.
In: cut · Framing: wide, still
Layout: two cards side by side x 120–920 and 1000–1800, y 220–900. Left "भेजा गया message · copy" with three chips stacked; right "आया message · original" with a paper-clip and a line "की गई कार्रवाई".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card with title on |
| 1.15 | wide | — | chip "भेजने का समय" pops |
| 1.77 | wide | — | chip "class" pops |
| 3.59 | wide | — | chip "भेजने वाला station" pops |
| 4.38 | wide | — | right card slides in, title "आया message" |
| 5.88 | wide | — | "original" stamp lands with a clip |
| 8.34 | wide | — | line "की गई कार्रवाई" types; hold |

## s210
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: If extra train space was requisitioned, its carbon copy goes with the report; where extra LSG Supervisors are sanctioned…
In: cut · Framing: wide, still
Layout: daily report sheet (invoice-sheet, scale 1.3) x 260–650, y 250–770; carbon copy: part 3 of `requisition-four-part` drawn alone as a grey-blue sheet (scale 0.5) clipping onto it. Right half reserved for the LSG chain: red pill **LSG Supervisor** with "निम्न चयन ग्रेड पर्यवेक्षक" beneath at x 1100–1780, y 300.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | report sheet on, label "daily report" |
| 0.68 | wide | — | small rail-wagon-icon (scale 0.4) with "+ extra जगह" at top left |
| 2.78 | wide | — | carbon copy slides in, label "requisition · carbon copy" |
| 5.76 | wide | — | it moves onto the sheet edge; "साथ" |
| 8.04 | wide | — | LSG pill pops; "sanctioned" grey at 9.86 |

## s211
Continues: s210
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Each extra LSG Supervisor gives the HSA a daily note; the HSA sends it with his report through the Record Officer to the Divisional Office.
In: cut · Framing: wide, still
Layout: right half chain, vertical: LSG pill (y 300) → note slip "daily note" → HSA (y 520) → Record Officer (y 700) → Divisional Office (y 880); arrows down. Left sheet stays.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s210 layout |
| 0.70 | wide | — | HSA card pops; note slip slides between, label "daily note" at 2.04 |
| 5.92 | wide | — | arrow from report sheet joins the note; "साथ" |
| 7.66 | wide | — | Record Officer card pops, arrow |
| 9.30 | wide | — | Divisional Office card pops, arrow; hold |

## s212
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The Speed Post Centre Supervisor also uses MS-83, sending it to the Manager, Speed Post. Then: checks before sending.
In: cut · Framing: wide, still
Layout: `shots: [[0,'#sp'],[8.45,'#check']]`. #sp: three stops left → right x 330 / 960 / 1590, y 520: **Speed Post Centre Supervisor** → MS-83 sheet → **Manager, Speed Post**. #check: heading card "भेजने से पहले जाँच" x 120–1800, y 200–320; HSA card centre x 760–1160, y 400; three "assistants" circles below.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #sp: Supervisor stop on |
| 2.10 | wide | — | MS-83 sheet pops, arrow |
| 5.38 | wide | — | Manager stop pops, arrow; hold |
| 8.45 | wide | — | cut to #check: heading on |
| 10.67 | wide | — | HSA card pops |
| 12.53 | wide | — | three assistant circles pop, stagger 0.15; "मदद" |

## s213
Continues: s212
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: Receipt and dispatch lists are matched with the abstracts; checked papers go into the bag entered in the mail list.
In: cut · Framing: wide, still
Layout: #check: under HSA, row y 640–860: `registered-list-sheet` "receipt list" (x 160) + "dispatch list" (x 520) "=" green sign, `invoice-sheet` "abstracts" (x 980). Right: `special-mail-bag` (scale 0.8) x 1500, tag "mail list में दर्ज".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #check on; receipt list pops |
| 1.02 | wide | — | dispatch list pops |
| 2.26 | wide | — | abstracts sheet pops |
| 3.82 | wide | — | green "=" draws between |
| 7.12 | wide | — | bag pops, tag types "mail list में दर्ज" |
| 8.24 | wide | — | arrow draws papers → bag |

## s214
Continues: s213
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: The bag goes to the Record Office; staff attending it can do this work in rest time before attendance, or at the Record Office.
In: cut · Framing: wide, still
Layout: lists and abstracts fade to grey; a small Record Office building card right of the bag (x 1560–1800, y 360). Bottom two option chips x 160–900 and 980–1720, y 860–960 under the label "Record Office attend करने वाला staff".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Record Office card pops; arrow bag → card |
| 2.06 | wide | — | earlier rows colour to grey; label fades |
| 6.94 | wide | — | chip 1 "attendance से पहले, आराम का समय" pops |
| 8.72 | wide | — | chip 2 "या Record Office में" pops; hold |

## s215
Continues: no
Section label: PART 9 · Record Office, rough notebook और daily report
Idea: A set exempt from Record Office attendance does it at the end of duty hours; then the papers go in a closed bag invoiced in the mail list.
In: cut · Framing: wide, still
Layout: sand card left "Record Office attendance से छूट वाला set" x 120–860, y 260–500; clock icon + pill "duty hours के अंत में" x 120–860, y 560–700. Right: papers → `special-mail-bag` (scale 1.0, closed, red seal) x 1300–1700, y 300–800; tag on bag "mail list में invoiced".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | sand card on |
| 3.68 | wide | — | clock pill pops |
| 6.36 | wide | — | papers stack pops (x 1000) |
| 8.46 | wide | — | bag pops; tag types "mail list में invoiced" |
| 9.42 | wide | — | arrow papers → bag; label "closed bag"; hold |

## s216
Continues: no
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: Part 10 opens; every set gets four stamps and seals: Date-stamp, Name-stamp, Date-seal, Detained Late Fee Not Paid stamp.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — "PART 10 · भाग 10", English "Stamps, seals & keys", Hindi "मुहरें, seals, चाबियाँ और set का सामान", stamp window `sorting-case-emblem`, value "10".
Photo: postal-date-stamp — paper cut-out, white border, 2° tilt, caption "Postal date stamp", right column.
Layout: `shots: [[0,'#title'],[3.40,'#list']]`. #list: white list card x 120–1180, y 200–960, four rows 180 px: icon left (date-stamp-tool scale 0.45; ink name-stamp drawn; brass-seal scale 0.45; drawn stamp), English bold 50 px, Hindi 38 px. Photo x 1260–1780, y 230–760.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #title fully on |
| 3.40 | wide | — | cut to #list: card + title "4 stamps और seals"; photo slides in |
| 4.50 | wide | — | **Date-stamp** "दिनांक मुहर" + tool icon |
| 5.54 | wide | — | **Name-stamp** "नाम मुहर" |
| 6.64 | wide | — | **Date-seal** "दिनांक सील" + brass-seal |
| 7.66 | wide | — | **Detained Late Fee Not Paid stamp** "विलंब शुल्क न चुकाने पर रोकी डाक" |

## s217
Continues: s216
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The last stamp belongs to offices/sections doing letter-box clearance; every sorting set also gets an insurance seal.
In: cut · Framing: wide, still
Photo: india-post-letter-box-cutout — small cut-out (h 220) in a sand chip, standing on the chip's floor line.
Layout: `shots: [[0,'#list'],[5.32,'#seal']]`. #list as s216 (its photo sits at y 230–760 so there is room below); the sand chip sits x 1260–1780, y 790–960 under the photo. #seal: key-term style card **Insurance seal** "बीमा सील" x 120–860, y 260–560; brass-seal (scale 1.3) right x 1100–1500, y 300–780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list on; rows 1–3 colour to grey, row 4 highlights |
| 1.22 | wide | — | chip with letter-box cut-out pops; "letter-box clearance वाले offices / sections" |
| 5.32 | wide | — | cut to #seal: brass-seal on, label "हर sorting set" |
| 7.18 | wide | — | term card pops **Insurance seal**; Hindi 0.5 s later |

## s218
Continues: s217
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The insurance seal is kept in a lock-and-key box; separate Registration and Parcel departments get special date-seals.
In: cut · Framing: wide, still
Layout: #seal: term card moves nowhere; `seal-lock-box` (scale 1.0) at x 1000–1360, base y 820; brass-seal placed into it. Right column two white cards x 1440–1800, y 260 / 480: **Registration** "रजिस्ट्रेशन", **Parcel** "पार्सल", each with a small date-seal icon; caption "खास date-seals" y 700.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #seal on |
| 0.28 | wide | — | seal-lock-box pops on the floor line |
| 1.04 | wide | — | `fall` brass-seal onto box mouth (into it) |
| 1.50 | wide | — | key-icon pops by the padlock; padlock pulse |
| 3.52 | wide | — | Registration card slides in |
| 4.84 | wide | — | Parcel card slides in |
| 6.38 | wide | — | caption "खास date-seals" fades |

## s219
Continues: s218
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: Also the Mail Department whose exchange work is done by someone other than the HSA; every date-stamp and seal comes with a type-box.
In: cut · Framing: wide, still
Layout: `shots: [[0,'#seal'],[7.59,'#typebox']]`. #seal: third card at y 700 **Mail Department** with "exchange: HSA के अलावा कोई और" (caption moves under at y 900). #typebox: date-stamp-tool (x 300) and brass-seal (x 700) on a floor line y 820; drawn type-box (sand wooden box, open lid, rows of small grey type blocks) x 1100–1700, y 420–820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #seal as s218 ended |
| 0.36 | wide | — | Mail Department card slides in |
| 3.82 | wide | — | its line "HSA के अलावा कोई और" types |
| 7.59 | wide | — | cut to #typebox: stamp + seal on |
| 10.93 | wide | — | type-box draws on; label **type-box** |

## s220
Continues: s219
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: Its lid carries the section/office and set number; unused type-boxes and name-stamps are kept…
In: cut · Framing: wide, ends pushed in 6 % on #lid at 1.30, back to wide at 5.44
Layout: #typebox; lid label "A-26 · Set No. 4" (example, Inter 48 px) on the lid. Right: small Record Office building card x 1500–1800, y 260; spare type-box + name-stamp icons at x 1100–1400, y 260.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #typebox on |
| 1.30 | push 1.06 on #lid | — | "A-26" types on the lid |
| 3.58 | — | — | "Set No. 4" types |
| 5.44 | wide | — | heading "बिना इस्तेमाल" fades top |
| 7.58 | wide | — | spare type-boxes pop |
| 9.20 | wide | — | name-stamps pop; arrow starts toward Record Office card |

## s221
Continues: s220
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: They stay at the Record Office, except for offices/sections exempt from Record Office attendance. Then: which date goes on the stamp?
In: cut · Framing: wide, still
Layout: `shots: [[0,'#typebox'],[6.99,'#q']]`. #q: red question card x 260–1660, y 300–780: "stamp पर तारीख कौन-सी?" white 72 px, date-stamp-tool (scale 0.8) at its left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Record Office card pops; arrow completes; "Record Office में" |
| 2.00 | wide | — | sand chip "छोड़कर: attendance से छूट वाले offices / sections" slides up y 880 |
| 6.99 | wide | — | cut to #q: card on |
| 8.73 | wide | — | question types; "तारीख" highlighted at 9.49 |

## s222
Continues: no
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: Stamps and seals carry the date on which the set's working hours began; e.g. a set starting 12 June, 22:00.
In: cut · Framing: wide, still
Layout: rule strip top x 120–1800, y 200–330: "तारीख = set के working hours शुरू होने का दिन". Timeline y 600: ink line x 160–1760; "12 June" left half, "13 June" right half; midnight tick at x 960 "00:00". Set bar (red) will grow from x 780 (22:00).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | timeline with day labels on |
| 1.54 | wide | — | rule strip slides down; types |
| 5.02 | wide | — | "शुरू" highlights in the strip |
| 7.16 | wide | — | "12 June" label pulses |
| 8.72 | wide | — | marker "22:00" pops at x 780; bar starts growing (axis x, origin left) |

## s223
Continues: s222
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The set ends on 13 June after midnight, but its date is 12 June: the end date doesn't decide it. Then: custody rules one by one.
In: cut · Framing: wide, still
Layout: as s222; bar to x 1280 with end marker "13 June · खत्म". Red round postmark card "12 June 22:00 → 12 June" x 760–1160, y 740–960. Small pill "Custody के नियम" bottom right x 1400–1800, y 900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | bar grows across midnight (dur 1.4) |
| 1.60 | wide | — | end marker "13 June · खत्म" pops |
| 4.90 | wide | — | postmark stamps (stamp, rot -6) |
| 7.66 | wide | — | strike (slate) on the end-marker text |
| 9.81 | wide | — | "Custody के नियम" pill fades; hold |

## s224
Continues: no
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: Unused stamps and seals stay locked; before closing the office the HSA collects them and locks them up.
In: fade 0.4 · Framing: wide, still
Layout: left custody card x 120–900, y 220–900, title "Custody · सुरक्षा", rules as numbered rows. Right: date-stamp-tool and brass-seal standing on floor y 820 at x 1050 and 1300; `seal-lock-box` x 1460–1800 base y 820.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card title, stamp and seal on |
| 1.38 | wide | — | row 1 "इस्तेमाल न हों → ताले में" types |
| 3.40 | wide | — | box pops; padlock pulse |
| 6.66 | wide | — | row 2 "office बंद करने से पहले: HSA इकट्ठा करता है" types |
| 9.22 | wide | — | `fall` stamp and seal onto the box mouth, stagger 0.3; hold |

## s225
Continues: s224
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The insurance seal stays with the HSA, who answers for its safety and misuse — unless closing insured bags is given to the LSG Supervisor…
In: cut · Framing: wide, still
Layout: rows 1–2 fade grey; row 3 card: brass-seal icon + "Insurance seal → HSA" with two chips "सुरक्षा" "गलत इस्तेमाल का जवाब". Right side: branch arrow from box to pill **LSG Supervisor** x 1400–1800, y 300, caption "insured bags बंद करने का काम मिला हो" y 420.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 colour to grey; row 3 "Insurance seal" types |
| 1.18 | wide | — | "→ HSA" pops |
| 3.92 | wide | — | chip "सुरक्षा" pops |
| 5.54 | wide | — | chip "गलत इस्तेमाल का जवाब" pops |
| 8.62 | wide | — | caption types right |
| 11.14 | wide | — | LSG Supervisor pill pops |

## s226
Continues: s225
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: …then the seal stays with him. Office keys stay with the HSA; in working hours departmental sorting-case keys…
In: cut · Framing: wide, still
Layout: `shots: [[0,'#custody'],[2.26,'#keys']]`. #keys: key-icon (scale 1.5) left with tag "Office" → HSA card x 120–860, y 300–560; below key-icon (scale 1.2) with tag "sorting case" + `sorting-case` (scale 0.4) x 120–860, y 640–940; right column reserved.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #custody; arrow draws seal → LSG pill; "seal उसी के पास" |
| 2.26 | wide | — | cut to #keys: Office key on |
| 3.72 | wide | — | "→ HSA" pops |
| 6.52 | wide | — | label "Working hours में" fades |
| 8.60 | wide | — | sorting-case key + case pop |

## s227
Continues: s226
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: …stay with the assistants concerned. Registered journal books, in use and in stock, stay with the HSA, who checks the receipts…
In: cut · Framing: wide, still
Layout: `shots: [[0,'#keys'],[2.32,'#journal']]`. #journal: `form-register` (scale 1.1) header "Registered journal" twice: "इस्तेमाल वाली" x 160–780, "stock वाली" x 860–1480 (scale 0.8 stack), y 300–700; HSA pill x 1540–1800; checklist strip y 800–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #keys; "→ संबंधित assistants" pops |
| 2.32 | wide | — | cut to #journal: title "Registered journal books" |
| 4.28 | wide | — | "इस्तेमाल वाली" register pops |
| 6.06 | wide | — | "stock वाली" stack pops |
| 7.28 | wide | — | HSA pill pops, arrows |
| 10.40 | wide | — | check 1 "receipts पूरी" ticks green |

## s228
Continues: s227
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: Numbered and bound, issued only when needed. Then: every section set gets a lockable portfolio.
In: cut · Framing: wide, still
Layout: `shots: [[0,'#journal'],[5.59,'#portfolio']]`. #portfolio: key-term card **Portfolio** "पोर्टफोलियो (ताले वाला बस्ता)" x 120–760, y 260–560; `portfolio-case` (scale 1.6) x 900–1730, y 260–870.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #journal; check 2 "सही numbered" ticks at 0.48 |
| 1.56 | wide | — | check 3 "bound" ticks |
| 3.66 | wide | — | check 4 "ज़रूरत पर ही" ticks |
| 5.59 | wide | — | cut to #portfolio: case on |
| 5.88 | wide | — | term card pops |
| 7.11 | wide | — | line "Section के हर set को" fades under card |
| 9.45 | wide | — | lock plate pulses; key-icon pops beside |

## s229
Continues: s228
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The portfolio's plate names the section and set number; it carries work papers, books, stamps, seals and working kit.
In: cut · Framing: wide, still
Layout: plate on case reads "A-26 · Set No. 4" (example); under the term card five chips in two rows x 120–860, y 620–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #portfolio |
| 0.57 | wide | — | "A-26" types on plate |
| 2.70 | wide | — | "Set No. 4" types |
| 5.24 | wide | — | chip "work papers" |
| 6.34 | wide | — | chip "books" |
| 7.07 | wide | — | chip "stamps" |
| 8.03 | wide | — | chip "seals" |
| 9.05 | wide | — | chip "काम का सामान"; hold |

## s230
Continues: no
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The portfolio is in the HSA's or Mail Guard's personal custody; at HQ and outstation it must be kept locked or safe.
In: cut · Framing: wide, still
Layout: `portfolio-case` (scale 1.1) centre x 760–1160, y 230–550. Two pills under it x 420–900 / 1020–1500, y 600: **HSA**, **Mail Guard**; "personal custody" label y 700. Bottom two cards x 160–900 and 1020–1760, y 780–960: "Headquarters" and "Outstation", each with a padlock icon.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | portfolio on |
| 1.11 | wide | — | HSA pill pops |
| 2.76 | wide | — | Mail Guard pill pops |
| 3.72 | wide | — | "personal custody" fades, underline |
| 5.88 | wide | — | Headquarters card slides up |
| 7.26 | wide | — | Outstation card slides up |
| 9.48 | wide | — | padlocks pop on both; "बंद या सुरक्षित"; hold |

## s231
Continues: no
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: Portfolio, the sack of empty bags and the prescribed sealed supply bag are mentioned by remark in the mail list when sent or received.
In: cut · Framing: wide, still
Layout: three items on a floor line y 560: `portfolio-case` (scale 0.6) x 240, `special-mail-bag` (scale 0.7) "खाली bags की बोरी" x 820, `special-mail-bag` (scale 0.7, seal on) "sealed supply bag" x 1400. `registered-list-sheet` drawn wide as "mail list" x 260–1660, y 640–960 with a "remark" column at its right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | portfolio on |
| 0.84 | wide | — | empty-bags sack pops |
| 2.96 | wide | — | supply bag pops |
| 4.72 | wide | — | mail-list card slides up, title "mail list" |
| 7.98 | wide | — | "remark" column highlights; three small ticks appear in it, stagger 0.2 |

## s232
Continues: s231
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: They are not added to the total at the foot of the mail list. Then stationery: the Superintendent issues the stationery rate list.
In: cut · Framing: wide, still
Layout: `shots: [[0,'#list'],[4.59,'#stationery']]`. #list: total line at the bottom of mail list, grey bracket "total में नहीं जुड़ते". #stationery: `invoice-sheet` (scale 1.5) header "Stationery rate list" x 220–670, y 220–820; Superintendent pill x 900–1500, y 300.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #list; total line draws |
| 2.50 | wide | — | bracket + "total में नहीं जुड़ते" fades |
| 4.59 | wide | — | cut to #stationery: heading "Stationery" |
| 6.07 | wide | — | rate-list sheet pops |
| 7.87 | wide | — | Superintendent pill pops; "जारी करता है" |

## s233
Continues: s232
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: It fixes each set's quantity; in a mail office, at the start of the day the HSA gives out only that day's…
In: cut · Framing: wide, still
Layout: right of the sheet two panels x 760–1260 and 1320–1800, y 420–960: "Mail office" (left), "Section sets" (right, blank until s234).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #stationery |
| 1.28 | wide | — | "हर set की मात्रा" highlights on sheet rows |
| 2.74 | wide | — | Mail office panel slides up |
| 6.22 | wide | — | "HSA" pill in panel pops |
| 7.18 | wide | — | "सिर्फ उस दिन की ज़रूरत" types |

## s234
Continues: s233
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: …need, the rest locked; section sets get a month's stationery from the Record Officer on the 1st of every month.
In: cut · Framing: wide, still
Layout: Mail office panel gets a padlock line "बाकी ताले में"; Section sets panel: Record Officer pill, calendar icon "1", line "एक महीने की stationery".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s233 |
| 1.26 | wide | — | padlock + "बाकी ताले में" pops |
| 2.56 | wide | — | Section sets panel slides up |
| 4.24 | wide | — | Record Officer pill pops |
| 6.08 | wide | — | calendar "1" pops; "हर महीने की 1 तारीख" |
| 8.36 | wide | — | "एक महीने की stationery" types |

## s235
Continues: s234
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The HSA gives a receipt in the stationery register; after the trip's needs, leftover stock goes into a spare bag.
In: cut · Framing: wide, still
Layout: `shots: [[0,'#stationery'],[4.30,'#spare']]`. #stationery: small `form-register` (scale 0.5) "stationery register" in the Section panel. #spare: stationery heap (drawn pencils, pads) x 200–700 → `special-mail-bag` (scale 1.1) "spare bag" x 1000–1400, y 300–800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #stationery |
| 1.06 | wide | — | register pops in Section panel |
| 3.10 | wide | — | "HSA · receipt" tag types on it |
| 4.30 | wide | — | cut to #spare: heap on, label "Trip की ज़रूरत के बाद" |
| 6.40 | wide | — | "बचा stock" label |
| 7.62 | wide | — | spare bag pops; arrow heap → bag |

## s236
Continues: s235
Section label: PART 10 · मुहरें, seals, चाबियाँ और set का सामान
Idea: The bag, closed and sealed with the set's date-seal, stays locked at the Record Office; at month-end the leftovers are listed and deposited.
In: cut · Framing: wide, still
Layout: #spare; brass-seal (scale 0.6) at the bag's neck; Record Office building card x 1500–1800, y 300 with padlock; month-end sheet `invoice-sheet` (scale 0.6) "महीने के अंत में · ब्योरा" x 1500–1780, y 620–900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | #spare |
| 1.96 | wide | — | brass-seal pops at the neck, label "date-seal" |
| 3.32 | wide | — | red seal on bag pulses |
| 4.20 | wide | — | Record Office card pops, arrow bag → card |
| 5.68 | wide | — | padlock pops |
| 9.30 | wide | — | month-end sheet pops |
| 10.84 | wide | — | "जमा" stamp lands on it; hold |

## s237
Continues: no
Section label: RECAP · PART 9 और 10
Idea: Recap 5 opens; keyword 1: the HSA himself takes the set's work papers from the Record Officer.
In: wipe from right 0.6 · Framing: wide, still
Component: recap-card — title "Part 9 और 10", seal number 5; five rows (shrink row height to 140, English 44 px bold, Hindi 34 px) with pills: 1 **Work papers** "HSA खुद · सौंपा नहीं"; 2 **MS-83** "HSA writes · RO forwards"; 3 **Stamp date** "set शुरू होने का दिन"; 4 **Insurance seal** "HSA · या LSG Supervisor"; 5 **Portfolio · Stationery** "personal custody · 1 तारीख".
Layout: envelope card x 160–1760, y 180–1000; flap y 180–300.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope with flap title and seal on |
| 5.40 | wide | — | row 1 term "Work papers" slides in |
| 7.06 | wide | — | row 1 pill "HSA खुद" pops |

## s238
Continues: s237
Section label: RECAP · PART 9 और 10
Idea: Not delegable; MS-83 is written by the HSA and goes through the Record Officer to the Superintendent.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card as s237 ended |
| 0.98 | wide | — | "· सौंपा नहीं" joins pill 1; row 1 tick draws green |
| 2.42 | wide | — | row 2 "MS-83" slides in |
| 4.04 | wide | — | pill "HSA writes" pops |
| 5.98 | wide | — | "· RO forwards" types into the pill |
| 7.52 | wide | — | row 2 tick draws green |

## s239
Continues: s238
Section label: RECAP · PART 9 और 10
Idea: Stamp date = the day the set started; insurance seal with the HSA, or the LSG Supervisor if given closing of insured bags.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 3 "Stamp date" slides in |
| 2.94 | wide | — | pill "set शुरू होने का दिन" pops |
| 4.22 | wide | — | row 3 tick draws green |
| 4.48 | wide | — | row 4 "Insurance seal" slides in |
| 5.80 | wide | — | pill "HSA" pops |
| 10.22 | wide | — | "· या LSG Supervisor" types into the pill |

## s240
Continues: s239
Section label: RECAP · PART 9 और 10
Idea: …then with him; portfolio in HSA/Mail Guard's personal custody; section sets' stationery on the 1st of each month.
In: cut · Framing: wide, still
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card as before |
| 0.88 | wide | — | row 4 tick draws green |
| 1.26 | wide | — | row 5 "Portfolio · Stationery" slides in |
| 5.08 | wide | — | pill "personal custody" pops |
| 7.82 | wide | — | "· 1 तारीख" types into the pill |
| 10.06 | wide | — | row 5 tick draws green; hold to cut (≈1.3 s) |
## s241
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Part 11 opens; Interruption = रुकावट in the normal movement of mail, with its four causes.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — kicker 'PART 11 · भाग 11', English title "Interruption & misconnection reporting", Hindi title "रुकावट और misconnection की reporting", progress 'Part 11 of 13 · भाग 11 / 13', stamp window holds sorting-case-emblem, value '11'. Compress it into the left 60 % so a photo fits right.
Photo: railway-track-flood-damage — paper cut-out 620×420 at right (x 1180–1800, y 520–940), tilted 1.5°, caption "Railway breach · बाढ़" + credit (if missing: rail-wagon-icon on a broken ink rail line).
Layout: title block x 120–1100, y 190–560; stamp x 1340–1760, y 190–480; term card "Interruption / रुकावट" (stamp edge) x 120–1060, y 620–760; four cause chips y 820–930.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | Title block + emblem stamp visible |
| 0.00 | | | term card pops: **Interruption** (72 px), 0.5 s later "रुकावट" (48 px) |
| 1.41 | | | "mail की सामान्य आवाजाही में रुकावट" fades under it (44 px) |
| 4.65 | | | photo slides up; chip "Railway breach" |
| 5.82 | | | chip "बाढ़" |
| 6.71 | | | chip "accident" |
| 7.93 | | | chip "कोई और वजह"; hold |

## s242
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: The HSA of the set on duty reports an interruption to three places.
In: cut · Framing: wide, still
Layout: left: stamp card "HSA" + "Duty पर मौजूद set का" (x 120–620, y 380–700); ink arrows fan right to three white cards stacked at x 900–1780: y 220–400, 440–620, 660–840.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "रुकावट की report" (red, 56 px) at y 200 left; HSA stamp card already there |
| 1.85 | | | "HSA" pulses once |
| 3.20 | | | label "report" on the arrow root draws |
| 4.45 | | | "तीन जगह" pill pops under heading |
| 5.51 | | | arrow 1 draws → card **Superintendent** |
| 6.83 | | | arrow 2 → card **Inspector** |
| 8.18 | | | arrow 3 → card **Record Office** (its sub-line arrives next scene) |

## s243
Continues: s242
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Third place completed; then who gets the URGENT report depends on the likely detention.
In: cut · Framing: wide; camera eases to x +480 by 6.4 to the right half (returns? no — next scene continues this framing)
Layout: same three cards; Record Office card gains "जिससे set जुड़ा है" (44 px). New on right half (x 960–1820 after pan, world x 1440–2300 hidden off-frame at start): a horizontal clock timeline 0 h → 6 h → 12 h with a tick at 6 h (world x 1500–2260, y 560).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | three cards from s242 |
| 0.00 | | | "जिससे set जुड़ा है" types into Record Office card |
| 1.96 | | | card group fades to supporting grey; "urgent report?" question pill pops top right |
| 4.58 | pan x +480 (to 6.4) | | word **detention** (60 px) + "रुकावट से देरी" beneath |
| 6.38 | | | icons: broken rail "Breach" · "accident" |
| 8.40 | | | timeline grows (axis x); "6 घंटे" tick pops |
| 9.74 | | | label "Likely more than 6 hours" appears above the right half of the timeline, yellow band behind "Likely" |

## s244
Continues: s243
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Over 6 h likely → immediate report to Superintendent AND Record Office; under 6 h → rapid report.
In: cut · Framing: continues panned view, returns to wide at 4.7
Layout: after return: two side-by-side cards (x 120–940 and 980–1800, y 260–760): left red-band "> 6 घंटे (संभावना)", right sand-band "< 6 घंटे".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | panned | — | timeline + "Likely more than 6 hours" visible |
| 0.24 | | | "तुरंत report" stamps on the right of the timeline |
| 1.30 | | | chip **Superintendent** |
| 2.82 | | | chip **Record Office**; "दोनों को" underline |
| 4.38 | return to wide (to 5.0) | | left card ("> 6 घंटे (संभावना)" with both chips) fades in at left |
| 4.76 | | | right card band "< 6 घंटे" pops |
| 7.38 | | | in right card: "rapid report" (bold 56 px) |

## s245
Continues: s244
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Rapid report only to Record Office; the test is "likely more than 6 h" — don't wait for 6 hours.
In: cut · Framing: wide, still
Layout: same two cards; below them a full-width sand band y 820–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 0.00 | | | right card: chip **Record Office** + "सिर्फ" in amber |
| 1.66 | | | sand band appears: "कसौटी:" |
| 3.00 | | | "Likely more than 6 hours" in band; highlight sweeps "Likely" (4.76) |
| 6.68 | | | small hourglass icon + "6 घंटे बीतने का इंतज़ार" |
| 8.64 | | | slate strike through "इंतज़ार" phrase, slate cross; hold |

## s246
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Keep apart: the general report's three places vs who gets the urgent message.
In: cut · Framing: wide, still
Component: compare-cards — left red band "General report" (Hindi "सामान्य report"), facts: three chips Superintendent · Inspector · Record Office; right yellow band "Urgent message", facts: "> 6 घंटे: Superintendent + Record Office", "< 6 घंटे: सिर्फ Record Office". Drop the VS disc question line; takeaway "दो अलग बातें".
Layout: cards x 120–930 / 990–1800, y 220–860; takeaway y 900–980.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "अलग रखिए" (red 60 px) |
| 1.76 | | | left card with its three chips (stagger 0.3) |
| 4.22 | | | pill "एक बात" on left |
| 5.26 | | | right card with its two rows |
| 7.14 | | | pill "दूसरी बात"; takeaway line fades; hold |

## s247
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Telegram ended (BSNL, 15 July 2013), so the urgent report goes by any available authorised official means.
In: cut · Framing: wide, still
Photo: indian-telegram-form — paper cut-out 640×440 at left (x 140–780, y 300–740), tilted −1.5°, caption "Telegram" + credit (fallback: an ink telegram envelope drawn in scene).
Layout: question at top y 190–260; right column x 900–1800: postmark + text lines.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | question "Urgent report किस माध्यम से?" (56 px, red) |
| 2.42 | | | **BSNL** label pops right; telegram photo slides in at 3.46 |
| 4.70 | | | round grey postmark "15 July 2013" stamps on the photo's corner |
| 6.94 | | | slate strike across the photo + slate cross; "बंद" in slate |
| 7.90 | | | right card: "urgent report:" heading |
| 9.60 | | | "उपलब्ध **authorised official** माध्यम" (52 px), green tick at 12.78; hold |

## s248
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: The duty to report at once stays the same; then a new topic: misconnection — mail misses its onward service.
In: cut · Framing: wide, still
Layout: top band y 180–330 (duty line); below, a route: rail-wagon-icon at left (x 160–560, y 520–760) → gap → three onward icons right (mail-van-icon as "bus", rail-wagon-icon, mail-plane-icon) x 1000–1800, y 480–800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top band: "तुरंत report की duty" with green tick |
| 3.86 | | | "वैसी ही" pill pops beside it |
| 5.90 | | | key term **Misconnection** (64 px) + "connection छूटना" beneath, x 160, y 420 |
| 7.76 | | | left wagon + mail-bag dot draws |
| 9.04 | | | "bus" van icon fades |
| 9.60 | | | wagon icon fades |
| 10.52 | | | plane icon fades |
| 11.52 | | | dashed arrow from left draws and stops short; slate "छूट गई" label; hold |

## s249
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: The Record Office at the junction station or airport reports to the Superintendent as soon as possible; air-to-air misconnection adds the Head of the Circle.
In: cut · Framing: wide, still
Layout: flow left→right: left card "junction station / airport" with rail and mail-plane-icon (x 120–620, y 300–700); arrow to center card **Record Office** (x 760–1160); arrow to right card **Superintendent** (x 1300–1800, y 300–500). A lower row y 760–940 for the air case.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card with the two icons |
| 2.16 | | | arrow + **Record Office** card |
| 3.08 | | | arrow + **Superintendent** card |
| 4.32 | | | chip "जल्द से जल्द" under it |
| 6.36 | | | lower row: two mail-plane-icon tiny + "दो air services के बीच" |
| 9.58 | | | **Record Officer** chip in lower row, arrow begins (completes next scene) |

## s250
Continues: s249
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Air-to-air: also Head of the Circle by first post; the office that opens misconnected mails informs two sides.
In: cut · Framing: wide, still
Layout: same; lower-row arrow ends at card **Head of the Circle** (x 1300–1800, y 760–940).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s249 layout |
| 0.00 | | | **Head of the Circle** card pops at the lower arrow's end |
| 1.52 | | | chip "first post से" |
| 4.49 | | | whole upper layout fades to supporting grey; a central post-office-icon ("Misconnected mails खोलने वाला office") rises at centre-bottom x 800–1120, y 640–900 |
| 9.05 | | | two arrows draw from it, left and right, labelled "1" and "2"; hold (the cards arrive next scene) |

## s251
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Tell both sides — side 1: those from whom the mails were due (their Record Offices + Post Office).
In: cut · Framing: wide, still
Layout: heading "Misconnection: दोनों sides को खबर" (red 52 px) y 200; centre post-office-icon (x 810–1110, y 640–900) with arrows to two cards: card 1 left x 120–860, y 290–600; card 2 right x 1060–1800 (blank stamp-number tile '2' only for now, next scene fills).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading, centre office and both arrows |
| 1.20 | | | card 1 pops with red number badge "1" |
| 2.02 | | | "जिनसे mails मिलनी थीं" (48 px) |
| 7.04 | | | "→ उनके **Record Offices** + **Post Office**" line; highlight on "मिलनी थीं" |
| 10.06 | | | card 2 shell + badge "2" pops (end) |

## s252
Continues: s251
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Side 2: those who closed the bags — their Record Offices + Post Offices.
In: cut · Framing: wide, still
Layout: same; card 2 fills.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards, card 2 empty with badge |
| 0.86 | | | "जिन्होंने bags बंद किए" (48 px) |
| 4.96 | | | highlight on "bags बंद किए" |
| 6.68 | | | "→ उनके **Record Offices** + **Post Offices**" |
| 9.10 | | | hold |

## s253
Continues: s252
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Why: the receiving side can trace late mail; the sending side learns what happened to its bags.
In: cut · Framing: wide, still
Layout: same two cards; a "क्यों?" result strip under each card (y 640–780).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both filled cards |
| 0.54 | | | under card 1: label "पाने वाली side" |
| 1.52 | | | "देर से आई mail ढूँढ पाती है" + small magnifier icon |
| 4.22 | | | under card 2: "भेजने वाली side" |
| 5.42 | | | "bags का क्या हुआ, बता पाती है"; hold |

## s254
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Exam trap: reporting only the missed connection is not enough; the disposal of the mails must be reported too.
In: cut · Framing: wide, still
Component: exam-trap — banner "सिर्फ connection छूटने की report काफ़ी नहीं"; two cards: left (trap, slate) "Report: connection छूटा" ; right "Report: connection + mails का disposal" with green tick; drop stamp numbers; remember bar "Disposal की खबर भी".
Layout: banner y 180–330; cards y 380–760; remember bar y 800–940.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | banner "EXAM TRAP · परीक्षा का जाल" |
| 1.54 | | | left card "सिर्फ connection छूटा" |
| 3.92 | | | slate strike + slate cross on left card |
| 4.72 | | | right card "mails का **disposal** भी", green tick 7.14 |
| 7.46 | | | remember bar; hold ≥1 s |
| 8.24 | | | small grey caption at bottom right: "आगे: section और set की पहचान" |

## s255
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Naming a section in a letter: designation, then its beat in brackets; if several share a beat, the train's railway designation the first time.
In: cut · Framing: wide, still
Layout: authority-letter piece scale 1.6 at left (x 140–750, y 200–970), strip label "Letter"; right panel x 860–1800: pattern line built in parts.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | letter with grey lines |
| 2.30 | | | right: tile "**Section designation**" (52 px) |
| 4.38 | | | "( beat )" tile reveals after it, Hindi "brackets में beat" beneath |
| 7.18 | | | lower card: "कई sections, एक beat?" |
| 9.64 | | | "पहली बार: + train का **railway designation**" with yellow band on "पहली बार"; hold |

## s256
Continues: s255
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Not needed within the same Division; then a report against a section needs three things.
In: cut · Framing: wide, still
Layout: same; a sand note under the right panel y 800–920.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | letter + pattern |
| 0.64 | | | sand note: "उसी **Division** के अंदर:" |
| 5.06 | | | "ज़रूरी नहीं" in grey; the bracket tile dims |
| 6.38 | | | letter's strip label swaps to "Report: section के खिलाफ़" (swap) |
| 8.04 | | | hold |

## s257
Continues: no
Section label: PART 11 · रुकावट और misconnection की reporting
Idea: Report against a section: section designation, set number, set's date — they identify the group responsible.
In: cut · Framing: wide, still
Layout: three big stamp-edged tiles in a row x 120–1800, y 300–640 (numbered 1–3); a result strip y 740–920.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Report में तीन चीज़ें" (red 56 px) |
| 1.16 | | | tile 1 **Section designation** |
| 3.14 | | | tile 2 **Set number** |
| 4.64 | | | tile 3 **Set की तारीख** |
| 5.78 | | | result strip: "→ उस working period का ज़िम्मेदार group" |
| 9.04 | | | yellow band on "ज़िम्मेदार group"; hold |

## s258
Continues: no
Section label: PART 12 · Train में extra reserved accommodation
Idea: Part 12 opens; when the train's normal space is too small, extra reserved accommodation can be asked for by the transit section's in-charge.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — 'PART 12 · भाग 12', English "Extra reserved accommodation", Hindi "Train में extra reserved accommodation", 'Part 12 of 13', emblem in the stamp, value '12'. Keep it to the top 45 %.
Layout: title y 180–520; below: rail-wagon-icon (x 160–760, y 620–940) overfilled with mail bags (special-mail-bag ×3 small); right x 900–1800 term card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title + emblem stamp |
| 1.74 | | | wagon with bags piled above its roof line |
| 3.60 | | | "कम पड़े" slate label by the wagon |
| 4.78 | | | key-term card **Extra reserved accommodation** / "अतिरिक्त आरक्षित जगह" (Hindi 0.5 s later) |
| 8.24 | | | chip "Transit section in-charge" |
| 10.00 | | | **Mail Agent** · **Mail Guard** chips (11.64) |

## s259
Continues: no
Section label: PART 12 · Train में extra reserved accommodation
Idea: He asks the Railway authorities; the space is for the Post Office's exclusive use. Where a Record Officer or Mail Agent is at the station…
In: cut · Framing: wide, still
Component: quote-card — source label "Postal Manual Vol. VII · Rule 8"; Georgia lines in the narration's words only: "extra reserved accommodation … for the exclusive use of the Post Office"; highlight "exclusive use"; postmark "RULE 8"; gist "सार (gist): ये जगह सिर्फ Post Office के इस्तेमाल के लिए".
Layout: card x 120–1800, y 200–700; lower row y 760–950: station icon + two chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | quote card with source label |
| 0.52 | | | line "माँग: **Railway authorities** से" |
| 3.60 | | | Georgia line; highlight sweeps "exclusive use" at 5.06 |
| 5.60 | | | gist panel fades |
| 7.76 | | | lower row: station sign icon + "station पर मौजूद:" |
| 8.66 | | | chips **Record Officer** · **Mail Agent** (9.98) |

## s260
Continues: s259
Section label: PART 12 · Train में extra reserved accommodation
Idea: There, he makes the request after himself confirming it is truly needed; authority is tied to the officer present.
In: cut · Framing: wide, still
Layout: same card; lower row extends right.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card + lower row |
| 0.56 | | | arrow from chips → "request वही करता है" |
| 2.24 | | | step 1 tick-box: "पहले खुद पक्का: extra जगह सच में ज़रूरी" (green tick at 6.00) |
| 7.06 | | | lower summary pill "**authority** = station पर मौजूद officer"; yellow band on "मौजूद" at 9.48 |

## s261
Continues: no
Section label: PART 12 · Train में extra reserved accommodation
Idea: …and the section's immediate need; the requisition is made by the Record Officer or HSA on a fixed form.
In: cut · Framing: wide, still
Layout: top line y 190–280; requisition-four-part piece scale 1.35 centred (x 150–1770, y 360–1060 → use scale 1.3: x 180–1740, y 380–1056); bands blank for now.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top: "authority = मौजूद officer + section की तुरंत ज़रूरत" (ज़रूरत arrives 1.42 with band) |
| 3.04 | | | key term **Requisition** / "माँग-पत्र" over the form; form draws |
| 4.10 | | | chips **Record Officer** · **HSA** (5.86) above form right |
| 6.84 | | | "तय form" label; hold |

## s262
Continues: s261
Section label: PART 12 · Train में extra reserved accommodation
Idea: Four parts; the rule gives no form number; part 1 → Station Master where the space was reserved from.
In: cut · Framing: wide, still
Layout: same form; each band gets a white number "1"–"4"; destination line inside each part.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form |
| 0.00 | | | perforations pulse; bands show 1 2 3 4 (stagger 0.15) |
| 2.16 | | | grey note above right: "Form No. —" then slate strike on "No." + "नियम में कोई number नहीं" (3.22) |
| 4.48 | | | "चारों हिस्से कहाँ?" heading |
| 7.28 | | | part 1 tints soft yellow; text "**Station Master**" |
| 10.66 | | | "जहाँ से reserve" beneath; hold |

## s263
Continues: s262
Section label: PART 12 · Train में extra reserved accommodation
Idea: Part 2 → the station up to which it is reserved; a carbon copy with the daily report → Superintendent.
In: cut · Framing: wide, still
Layout: same; part 1 back to white (text stays).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form, part 1 filled |
| 0.00 | | | part 2 tints yellow; "जहाँ तक reserve, उस station पर" |
| 4.30 | | | part 3 tints; "**Carbon copy**" |
| 5.88 | | | "+ **Daily report**" |
| 7.68 | | | "→ **Superintendent**"; hold |

## s264
Continues: s263
Section label: PART 12 · Train में extra reserved accommodation
Idea: The remaining part stays for record with the Record Officer / Mail Agent / Mail Guard, who also writes the reason in the daily report.
In: cut · Framing: wide; push-in to 1.05 on part 4 at 1.4, back to 1.0 by 7.6
Layout: same; below the form, nothing new until 7.77: then invoice-sheet "Daily report" small at right bottom is not possible (form fills) — instead the reason line appears as a sand strip over the bottom of parts 3–4 (y 960–1040).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | form, parts 1–3 filled |
| 0.50 | push in on #part-4 (1.05) | | part 4 tints; "record के लिए" |
| 2.70 | | | "**Record Officer** / **Mail Agent** / **Mail Guard** के पास" |
| 7.77 | return wide | | sand strip: "Daily report में: **वजह**" |
| 11.95 | | | yellow band on "वजह"; hold |

## s265
Continues: no
Section label: PART 12 · Train में extra reserved accommodation
Idea: The reason (why extra space was needed) supports the requisition and lets the Superintendent account for its use.
In: cut · Framing: wide, still
Layout: invoice-sheet piece scale 1.6 at left (x 160–640, y 260–900), header "Daily report"; right x 820–1800 two result cards.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | daily report sheet; its row 1 handwritten "वजह:" |
| 0.48 | | | row 2: "किन हालात में extra जगह ज़रूरी हुई" |
| 2.88 | | | arrow → card 1 "**Requisition** को सहारा" |
| 5.28 | | | arrow → card 2 "**Superintendent**: इस्तेमाल का हिसाब" |
| 9.02 | | | hold |

## s266
Continues: no
Section label: PART 12 · Train में extra reserved accommodation
Idea: Superintendent's monthly return to the Head of the Circle on the 10th of every month.
In: cut · Framing: wide, still
Layout: left: Superintendent card (x 120–620, y 380–700); arrow; right: Head of the Circle card (x 1300–1800); centre: a calendar page (x 760–1160, y 300–720) with big "10".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "**Monthly return**" / "मासिक return" |
| 2.96 | | | **Superintendent** card |
| 4.62 | | | calendar page pops; "10" stamps at 5.30; label "10th" |
| 6.44 | | | **Head of the Circle** card |
| 7.82 | | | arrow draws Superintendent → calendar → Head of the Circle; hold |

## s267
Continues: s266
Section label: PART 12 · Train में extra reserved accommodation
Idea: Built from requisition copies and daily reports; covers the preceding month; contains three things — first, extra space used on each railway.
In: cut · Framing: wide, still
Layout: top row shrinks to y 180–400 (same pieces, scale 0.6); lower area y 460–980: sources left (two mini sheets), return card right (invoice-sheet look, x 1000–1800) with 3 numbered rows.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s266 row, now compact |
| 0.56 | | | mini sheet "Requisition copies" |
| 2.68 | | | mini sheet "Daily reports"; arrows into return card |
| 4.98 | | | on-screen words "**10th · preceding month**" under the calendar; Hindi "पिछले महीने का" |
| 8.14 | | | return card header "तीन बातें" |
| 9.54 | | | row 1: "हर railway पर इस्तेमाल हुई extra जगह" |

## s268
Continues: s267
Section label: PART 12 · Train में extra reserved accommodation
Idea: Rows 2 and 3: bags carried each time, and why the space was needed; then three linked records to remember.
In: cut · Framing: wide, still
Layout: same.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | return card with row 1 |
| 0.00 | | | row 2: "हर बार गए **bags** की संख्या" |
| 3.56 | | | row 3: "extra जगह क्यों ज़रूरी थी" |
| 7.26 | | | everything fades to supporting grey except the "10th · preceding month" words |
| 7.91 | | | heading swap: "तीन जुड़े records"; hold |

## s269
Continues: no
Section label: PART 12 · Train में extra reserved accommodation
Idea: Three linked records: four-part requisition, reason in the daily report, preceding month's return on the 10th.
In: cut · Framing: wide, still
Layout: three linked cards x 120–1800, y 300–800, chained by ink links; small requisition-four-part (scale 0.35) in card 1, invoice-sheet in card 2, calendar "10" in card 3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "तीन जुड़े records" + card 1 shell |
| 0.00 | | | card 1: "चार हिस्सों वाली **Requisition**" |
| 2.14 | | | card 2: "**Daily report** में वजह"; link draws |
| 3.82 | | | card 3: "पिछले महीने का **return**" |
| 5.82 | | | "10th · preceding month" chip in card 3; hold |

## s270
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Part 13 opens; a set's work ends by completing the mail abstract; transit sections use Form M-42.
In: wipe from right 0.6 · Framing: wide, still
Component: chapter-title — 'PART 13 · भाग 13', English "Closing work, custody & records", Hindi "काम पूरा करना, custody सौंपना और records", 'Part 13 of 13', emblem, value '13'; top half only.
Layout: title y 180–520; key-term stamp card **M-42** left lower (x 120–860, y 600–960).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | chapter title + emblem |
| 1.00 | | | invoice-sheet (scale 0.9) at right lower x 1300–1570, header "Mail abstract" |
| 2.16 | | | green tick on the sheet: "पूरा → काम बंद" |
| 4.88 | | | label "**Transit sections**" in left lower area |
| 7.52 | | | key term **Form M-42** (72 px) / "mail abstract (transit sections)"; hold |

## s271
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: M-42 (transit sections) vs M-43 (mail offices), both in two parts: Mails and Bags; the section abstract by the Mail Guard / Mail Agent.
In: cut · Framing: wide, still
Component: compare-cards — left red band **M-42** "Transit sections"; right yellow band **M-43** "Mail offices"; each card's two facts: "दो हिस्से: Mails · Bags", "कौन पूरा करे" (filled in s272).
Layout: cards x 120–930 / 990–1800, y 200–900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left M-42 card |
| 1.73 | | | right **M-43** card pops; "Mail offices" |
| 3.49 | | | both cards: "दो हिस्से" row |
| 5.21 | | | chips **Mails** (both cards) |
| 6.45 | | | chips **Bags** |
| 7.82 | | | left card "कौन:" row: **Mail Guard** / **Mail Agent** (9.58) |

## s272
Continues: s271
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Section abstract done before reaching the terminal station; mail office abstract by HSA before closing the day's work.
In: cut · Framing: wide, still
Layout: same cards; "कब:" row added at the bottom of each.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 0.00 | | | left "कब: terminal station पहुँचने से पहले" |
| 5.66 | | | right "कौन: **HSA**" |
| 6.94 | | | right "कब: दिन का काम बंद करने से पहले"; hold |

## s273
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: The abstract shows the differences of actual receipts/dispatches from due figures, with mail lists as proof; forward mails in and out must be equal.
In: cut · Framing: wide, still
Layout: big invoice-sheet (scale 2.0) left x 140–740, y 180–980 headed "Mail abstract"; right x 860–1800 comparison: "Due" vs "Actual" columns; balance scale icon bottom right (drawn).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | abstract sheet |
| 0.48 | | | right: column "असली receipts · dispatches" |
| 2.30 | | | column "**Due figures**"; "फ़र्क" arrow between them (3.34) |
| 5.58 | | | registered-list-sheet (scale 0.5) "Mail lists = सबूत" clips to abstract |
| 7.72 | | | bottom: "Forward mails: आए = भेजे" with an ink "=" |
| 10.60 | | | green highlight on "="; hold |

## s274
Continues: s273
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Bags too must balance, counting bags in hand; mail lists are stitched in order of receipt or dispatch.
In: cut · Framing: wide, still
Layout: same; right lower block replaced by a bag-balance line; mail lists stack.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s273 layout |
| 0.00 | | | right block: "**Bags**: receipt − dispatch = हाथ में बचे bags" |
| 2.66 | | | three special-mail-bag icons (scale 0.25) "हाथ में" |
| 4.88 | | | "balance" stamp green |
| 6.40 | | | three registered-list-sheets stack beside the abstract, numbered 1–3 |
| 10.02 | | | ink stitch line draws down their edge ("सिलकर") |

## s275
Continues: s274
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Lists are attached to the abstract; then another personal duty of the HSA — before closing he takes the Registration and Parcel Departments' papers.
In: cut · Framing: wide, still
Layout: stitched lists move onto the abstract; then right side clears to grey; new right card x 900–1800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stitched lists move by [-260, 0] onto the abstract (attach) |
| 2.42 | | | left area fades to supporting grey |
| 2.66 | | | stamp card "**HSA** · personal duty" right top |
| 6.02 | | | "काम बंद करने से पहले" line |
| 8.58 | | | two folders slide in: **Registration** papers, **Parcel** papers (9.64) |

## s276
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: HSA checks four things: papers complete, abstract totals agree, assistants checked their papers, every irregularity reported to him.
In: cut · Framing: wide, still
Component: step-list — title "HSA देखता है", four cards with green tick badges; Hindi only (English terms inline).
Layout: list x 300–1620, cards y 220–360, 400–540, 580–720, 760–900.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title + card shells 1 |
| 1.50 | | | 1 "papers पूरे" |
| 2.84 | | | 2 "हर **abstract** के receipt और issue totals मिलते" |
| 6.76 | | | 3 "Assistants ने अपने papers जाँचे" |
| 9.22 | | | 4 "हर irregularity उसकी जानकारी में" (text completes, holds into s277) |

## s277
Continues: s276
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: As proof of checking, HSA signs the abstracts and bundles those papers with his own.
In: cut · Framing: wide, still
Layout: list fades to grey and shifts left (move by [-240,0]); right: invoice-sheet "Abstract" (scale 1.1) x 1300–1630, y 300–740.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | list with 4 items |
| 0.76 | | | item 4 ticks green |
| 2.58 | | | list dims; abstract sheet appears right |
| 5.94 | | | signature scribble writes on its signature line; label "sign = जाँच का सबूत" |
| 7.50 | | | second sheet "HSA के papers" slides behind it (stack) |

## s278
Continues: s277
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Bundled with string — before assistants leave; then the final check: HSA looks at every sorting compartment.
In: cut · Framing: wide; at 8.4 camera moves to centre on sorting-case (cut to new shot)
Layout: shot A = s277 layout; shot B (from 6.98) = sorting-case piece scale 1.5 centred (x 360–1560, y 200–1040).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot A: stack |
| 0.00 | | | red string cross draws round the stack ("bundle") |
| 2.08 | | | chip "assistants के जाने से पहले" with clock icon |
| 6.98 | | | shot B: "आख़िरी जाँच" heading + sorting case |
| 8.48 | | | **HSA** tag top left |
| 10.12 | | | an ink magnifier ring moves across holes (move by [600,0], soft) |

## s279
Continues: s278
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: No article left unsorted; checks the listed items; stationery, stamps, seals, books…
In: cut · Framing: wide, still
Layout: sorting case shrinks? (no) — stays; right strip x 1580–1840 for a checklist would crowd; instead case moves left (move by [-380,0]) at 3.26 and a checklist card appears x 1240–1800, y 220–960.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | case + magnifier |
| 0.90 | | | "कोई article **unsorted** नहीं" banner over case, green tick at 2.54 |
| 3.26 | | | case moves left; checklist card "List वाला सामान" |
| 5.78 | | | row **Stationery** |
| 6.74 | | | row **Stamps** (date-stamp-tool icon) |
| 7.62 | | | row **Seals** (brass-seal icon) |
| 8.68 | | | row **Books** |

## s280
Continues: s279
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Kept in proper custody; empty bags and the bag of surplus unusual bags to be returned are sealed and labelled.
In: cut · Framing: wide, still
Layout: checklist card stays; case area replaced (case fades grey) by a special-mail-bag scale 1.0 at x 300–660, y 420–880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | checklist with 4 rows |
| 0.82 | | | all four rows tick green; label "सही custody" |
| 2.64 | | | case dims; bag appears: tag "खाली bags" |
| 4.22 | | | second smaller bag beside it, tag "surplus unusual bags" |
| 8.38 | | | seal pulses on the bag; tag gets "label" check at 9.34 |

## s281
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Mail box and sorting cases locked and safe; office swept and left in order.
In: cut · Framing: wide, still
Layout: left: mail-box-locked (scale 1.2, x 160–590, y 420–780); centre: sorting-case (scale 0.9, x 700–1420, y 330–840); right x 1500–1800: line items.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | mail box + sorting case |
| 2.58 | | | padlocks: mail-box #padlock pulses; sorting-case #lock fades in |
| 3.30 | | | label "बंद और सुरक्षित" green |
| 4.28 | | | right: broom icon (drawn ink) + "झाड़ू" |
| 6.92 | | | "office व्यवस्थित" with tick; hold |

## s282
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Sweepings, used labels and broken seals are checked by HSA himself before going into their own bag.
In: cut · Framing: wide, still
Layout: left: three small heaps on a floor line (drawn: dust heap "झाड़न", label scraps "labels", broken red seal halves "टूटी seals") x 140–980, y 520–860; right: HSA stamp card + bag.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heap "झाड़न" |
| 0.70 | | | "इस्तेमाल हुए **labels**" heap |
| 2.77 | | | "टूटी **seals**" heap |
| 3.94 | | | HSA card: "खुद जाँचता है" + magnifier |
| 5.79 | | | "उसके बाद ही" pill |
| 7.35 | | | special-mail-bag (scale 0.8) tag "इनका bag"; arrow from heaps into its mouth |

## s283
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Two handover cases; case 1: next set not coming at once → close office, key in personal custody.
In: cut · Framing: wide, still
Layout: two cards x 120–930 / 990–1800, y 230–920; card 1 left.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "सौंपने के दो हालात" |
| 1.72 | | | card 1 header "अगला set तुरंत नहीं" |
| 3.92 | | | door icon closes (drawn): "office बंद" |
| 5.46 | | | key-icon pops; "चाबी: **personal custody**" |
| 7.72 | | | card 2 header "अगला set duty पर" |

## s284
Continues: s283
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Case 2: office and deposit mails to the next HSA by entry in the mail list; then loose forward bags and forward bags taken out of transit bags.
In: cut · Framing: wide; shot B from 7.51
Layout: shot A = two cards; shot B = special-mail-bag (scale 0.9) at left with smaller bags (drawn) pulled out, x 160–760; right text block x 900–1800.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both cards |
| 0.20 | | | card 2: "office + **deposit mails**" |
| 2.16 | | | "→ अगले set का **HSA**" |
| 4.24 | | | registered-list-sheet icon "**Mail list** में entry" |
| 7.51 | | | shot B: heading "**Forward bags**" |
| 7.85 | | | chip "Loose मिले" |
| 9.67 | | | chip "transit bags से निकाले" + small bags moving out of the big bag (move by [0,-60]) |

## s285
Continues: s284
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Until dispatch they stay in the in-charge's custody: locked in the mail box, key with that official.
In: cut · Framing: wide, still
Layout: shot B; mail-box-locked appears centre-right x 1040–1470, y 440–800; key-icon at x 1540–1780.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | forward bags + chips |
| 0.00 | | | "Dispatch तक" label |
| 1.72 | | | "**in-charge official** की custody" |
| 4.60 | | | mail box pops; bags move into it (move by [700,0]) |
| 5.52 | | | padlock pulses "ताले में" |
| 6.48 | | | key-icon pops: "चाबी: उसी के पास"; hold |

## s286
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: In common rules this falls on whoever is in charge — HSA, Mail Agent or Mail Guard; then: how long to keep records.
In: cut · Framing: wide, still
Layout: three chips in a row x 200–1720, y 360–520 under "Common rules: in-charge"; then the table shell (x 120–1800, y 600–1000).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | heading "Common rules" |
| 1.72 | | | chip **HSA** |
| 3.36 | | | chip **Mail Agent** |
| 4.62 | | | chip **Mail Guard** |
| 6.64 | | | "जो भी **in-charge**" band |
| 7.72 | | | heading of a new white card: "Records कितने समय?" |

## s287
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Preservation table (card 1 of 2: rows 1–3); row 1: RMS office and section work papers.
In: cut · Framing: wide, still
Component: compare-table — 2 columns: "RECORD · रिकॉर्ड" | "KEEP · कब तक"; rows 1–3 on this card; no source line; outline the row being said.
Layout: table x 120–1800, header y 190–290, rows y 300–520, 530–750, 760–980; record column 1100 wide, keep column 580.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | table card with header row |
| 1.23 | | | row 1: "**RMS office** और **section** के work papers" |
| 4.12 | | | keep cell empty, yellow outline on row 1 |

## s288
Continues: s287
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Row 1 = 18 months; row 2: Arrangement Register, Attendance Register, Daily Report.
In: cut · Framing: wide, still
Layout: same table.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | row 1 |
| 0.00 | | | row 1 keep: "18 महीने" (count 18, 64 px) |
| 1.54 | | | row 2: **Arrangement Register** · **Attendance Register** · **Daily Report** (two lines, 46 px); outline moves to row 2 |

## s289
Continues: s288
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Row 2 = 18 months too, longer if monetary responsibility is still to be fixed; row 3: Order Book of a mail office or section.
In: cut · Framing: wide, still
Layout: same.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–2 |
| 0.97 | | | row 2 keep: "18 महीने" |
| 2.23 | | | under it, amber small line (36 px): "+ ज़्यादा, जब monetary responsibility तय होनी हो" |
| 8.27 | | | row 3: "**Order Book** (mail office / section)"; outline to row 3 |

## s290
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Row 3 = 3 years; then card 2 (rows 4–6): three records never destroyed without the Head of the Circle's special permission.
In: cut · Framing: wide; sub-shot B from 1.22
Component: compare-table (card 2) — same header; rows 4–6; the keep column merged into one tall cell "Head of the Circle की special permission के बिना नष्ट नहीं".
Layout: shot A = card 1 (rows 1–3); shot B = card 2, rows y 300–980 (same geometry).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | shot A: card 1 |
| 0.00 | | | row 3 keep: "3 साल" |
| 1.22 | | | shot B: card 2 header; merged keep cell "**Head of the Circle** की **special permission** के बिना नष्ट नहीं" fades (3.70 highlight on special permission) |
| 6.82 | | | row 4: "**Order Book** (Record Office)" |
| 9.22 | | | row 5: "**Nominal roll** of token-holders" |

## s291
Continues: s290
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Row 6: papers of an inquiry or pending case; exam trap: even after the normal period they are not destroyed.
In: cut · Framing: wide, still
Layout: card 2; a slim trap banner strip across the bottom y 1000–1060 is too low — instead row 6 gets a slate/green trap pair inside its own cell after 4.26.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 4–5 |
| 0.66 | | | row 6: "जाँच या अधूरे case के papers"; outline on row 6 |
| 4.26 | | | yellow triangle "EXAM TRAP" tag pops at row 6's left |
| 5.58 | | | slate struck chip "अवधि पूरी → नष्ट" |
| 9.62 | | | green "कभी नहीं" stamp in row 6's keep area; hold ≥1 s |

## s292
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: Records approved for destruction are torn into useless pieces before the Record Officer, then sold as waste paper.
In: cut · Framing: wide, still
Layout: three-step strip left→right x 120–1800, y 320–860: sheet → torn pieces → bundle "waste paper".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | step 1: invoice-sheet + "नष्ट के लिए मंज़ूर" |
| 2.66 | | | label "**Record Officer** के सामने" |
| 4.58 | | | step 2: torn-paper pieces (drawn, 6 shards) fade + "बेकार टुकड़े" |
| 7.02 | | | step 3: tied paper heap + "**waste paper**: बिकते हैं" |

## s293
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: The Head of the Circle may order special correspondence kept longer; then: the whole organisation together.
In: cut · Framing: wide, still
Layout: authority-letter (scale 1.3, x 160–650) with strip "Head of the Circle"; right: arrow extending a timeline bar past "सामान्य अवधि".
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | letter, strip "**Head of the Circle**" |
| 2.02 | | | "खास correspondence" |
| 3.24 | | | bar "सामान्य अवधि" grows; then an extension in yellow grows past it at 4.64 ("ज़्यादा") |
| 7.15 | | | everything fades grey; heading "पूरा **organisation**, एक साथ" pops centre |

## s294
Continues: no
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: A well-run set: mail in → right department → sort or forward → every handover recorded → papers complete before closing.
In: fade 0.4 · Framing: wide, still
Component: mail-flow — five stops: special-mail-bag "Mail लेना", sorting-case-emblem "सही department", mail-bundle "sort / forward", registered-list-sheet "handover दर्ज", invoice-sheet "papers पूरे" (soft yellow); arrows draw between.
Layout: route y 420–760 across x 120–1800; top band y 200–330 left empty for s295's HSA bar.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | title "सही चलता set" + route line |
| 1.44 | | | stop 1 |
| 2.58 | | | arrow + stop 2 |
| 4.88 | | | arrow + stop 3 |
| 7.34 | | | arrow + stop 4 |
| 9.94 | | | arrow + stop 5; hold |

## s295
Continues: s294
Section label: PART 13 · काम पूरा करना, custody सौंपना और records
Idea: HSA supervises the whole work; each assistant answers for his own assigned work.
In: cut · Framing: wide, still
Layout: red bar over the route y 200–330 "HSA: पूरे काम की निगरानी" with ink brackets down to all five stops; under each stop small grey "assistant" chips y 800–880.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | route |
| 0.00 | | | red **HSA** bar grows (axis x) across the top |
| 1.50 | | | "निगरानी" label; bracket lines draw down |
| 3.08 | | | chips "assistant" under stops (stagger 0.15) |
| 4.06 | | | strip under: "अपने सौंपे काम का ज़िम्मेदार" with green tick at 5.84; hold |

## s296
Continues: no
Section label: SUMMARY · याद रखने वाली बातें
Idea: Summary card 1 opens: two kinds of RMS mail office; Sorting Mail Office…
In: wipe from right 0.6 · Framing: wide, still
Component: recap-card — envelope card, title "याद रखने वाली बातें · 1", seal "5"; five keyword rows (sized to fit: rows 120 px, English 46 px bold, Hindi 34 px, fact pill right): 1 **Sorting · Transit** / "दो तरह के mail offices", pill "closed forward bags: बिना खोले"; 2 **4 departments**; 3 **2 SAs → HSA**, pill "Mail + Sorting"; 4 **MDW**, pill "Draft: Inspector · Issue: Superintendent"; 5 **Station bundle**, pill "15 से ज़्यादा".
Layout: card x 160–1760, y 170–1010.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | envelope card, flap title, empty rows |
| 3.98 | | | row 1 term "Sorting · Transit" |
| 5.78 | | | row 1 Hindi line |

## s297
Continues: s296
Section label: SUMMARY · याद रखने वाली बातें
Idea: …handles closed forward bags unopened; four departments; in a two-official set HSA does Mail and Sorting.
In: cut · Framing: wide, still
Layout: same card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card, row 1 |
| 0.00 | | | row 1 pill "closed forward bags: बिना खोले"; tick green at 1.82 |
| 3.24 | | | row 2 "**4 departments**"; tick at 4.52 |
| 5.34 | | | row 3 "**2 SAs → HSA**" |
| 8.58 | | | row 3 pill "Mail + Sorting"; tick at 9.84 |

## s298
Continues: s297
Section label: SUMMARY · याद रखने वाली बातें
Idea: MDW drafted by the Inspector, issued by the Superintendent; station bundle on more than 15 articles; ready bags…
In: cut · Framing: wide, still
Layout: same card.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rows 1–3 ticked |
| 0.00 | | | row 4 "**MDW**" |
| 1.12 | | | pill "Draft: Inspector · Issue: Superintendent"; tick at 4.36 |
| 5.70 | | | row 5 "**Station bundle**" |
| 6.86 | | | pill "15 से ज़्यादा"; tick at 8.38 |
| 9.32 | | | hold (card complete; held until cut, last tick + 1 s satisfied) |

## s299
Continues: no
Section label: SUMMARY · याद रखने वाली बातें
Idea: Summary card 2: bags well before dispatch to HSA; habitual mis-sending → removal or reduction; misconnection is separate; Registration → Head of the Circle…
In: cut · Framing: wide, still
Component: recap-card — title "याद रखने वाली बातें · 2", seal "5"; rows: 1 **Ready bags**, pill "dispatch से काफ़ी पहले HSA को"; 2 **Habitual mis-sending**, pill "removal / lower grade"; 3 **Misconnection**, pill "अलग घटना"; 4 **Registration · Parcel**, pill "Circle · Division"; 5 **Insured transfer**, pill "detailed entry".
Layout: as card 1.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 2 with row 1 term |
| 0.82 | | | row 1 pill; tick at 1.86 |
| 3.54 | | | row 2 term; pill 5.42; tick at 7.22 |
| 8.46 | | | row 3; tick at 10.16 |
| 11.08 | | | row 4 term; pill "Circle" half (Registration → Circle) at 12.30 |

## s300
Continues: s299
Section label: SUMMARY · याद रखने वाली बातें
Idea: Parcel → Head of the Division; insured transfer always by detailed entry; then card 3: MS-83 written by HSA; transit bag closed under the in-charge's direct supervision.
In: cut · Framing: wide; sub-shots: #card2 at 0, #card3 at 5.12
Component: recap-card (card 3) — title "याद रखने वाली बातें · 3", seal "5"; rows: 1 **MS-83**, pill "HSA लिखता"; 2 **Transit bag**, pill "in-charge की सीधी निगरानी"; 3 **Detention**, pill "> 6 घंटे की संभावना"; 4 **18 months**, pill "work papers · registers · daily report"; 5 **Inquiry papers**, pill "special permission के बिना कभी नहीं".
Layout: same card geometry.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 2, rows 1–4 |
| 0.00 | | | row 4 pill completes "Circle · Division"; tick at 1.46 |
| 2.28 | | | row 5 term + pill; tick at 4.30 |
| 5.12 | | | cut to card 3 (rows empty); row 1 "**MS-83**" |
| 6.94 | | | pill "HSA लिखता"; tick at 8.00 |
| 8.98 | | | row 2 "**Transit bag**"; pill at 10.28; tick at 12.04 |

## s301
Continues: s300
Section label: SUMMARY · याद रखने वाली बातें
Idea: Detention likely over 6 h → immediate report to Superintendent and Record Office; work papers, attendance register, daily report: 18 months.
In: cut · Framing: wide, still
Layout: card 3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 3, rows 1–2 ticked |
| 0.00 | | | row 3 "**Detention**"; pill "> 6 घंटे की संभावना" at 0.76 |
| 4.10 | | | small line under pill "तुरंत: Superintendent + Record Office"; tick at 6.04 |
| 7.02 | | | row 4 "**18 months**" term; pill "work papers · registers · daily report" |
| 10.80 | | | tick row 4 at 11.36 |

## s302
Continues: s301
Section label: SUMMARY · याद रखने वाली बातें
Idea: Inquiry papers: never without special permission.
In: cut · Framing: wide, still
Layout: card 3.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | card 3, rows 1–4 ticked |
| 0.00 | | | row 5 "**Inquiry papers**" / "जाँच वाले papers" |
| 1.60 | | | pill "special permission के बिना कभी नहीं" |
| 3.16 | | | tick row 5; seal pulses; hold to cut (≥1 s) |

## s303
Continues: no
Section label: CLOSE
Idea: A good set is known by right custody of every bag and a clear record of every handover.
In: fade 0.4 · Framing: wide; slow push-in 1.00 → 1.04 over the whole scene, ends pushed in (video ends)
Layout: sorting-case-emblem scale 1.3 centred (x 622–1298, y 170–716); two lines below centred: line 1 y 800, line 2 y 900 (52 px Hindi, key words bold).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide → push to 1.04 by 8.1 | — | emblem centred |
| 0.20 | | | line 1 left half: "हर **bag** की सही **custody**" |
| 2.38 | | | line 1 right half: "· हर **handover** का साफ़ **record**" |
| 4.42 | | | line 2: "एक अच्छा set, इसी से पहचाना जाता है" |
| 5.06 | | | yellow band sweeps "अच्छा set"; hold to end |
