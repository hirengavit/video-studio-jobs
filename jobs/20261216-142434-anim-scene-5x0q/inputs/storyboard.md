# Storyboard: IT · Computer Basics (Postal Exams, Hindi voice, 363 scenes, ~65 min)

No character in this channel: no rig, no person on screen. Every scene is an animated lecture slide in the kit's
cream / postal-red / India Post yellow look. Language on screen: postal, IT and exam terms in English (Inter Bold)
with the Hindi meaning fading in under it about 0.5 s later; every other word is Hindi only (Noto Sans
Devanagari, never under 32 px, no letter-spacing). Text at least 44 px wherever possible.

## Shared

**Frame (drawn by the app, never in the scene):** section label top-left, series pill top-right.
Series tag: IT · COMPUTER BASICS

Section labels (English, uppercase) used by the scene sections:
- s001–s005 INTRODUCTION · s006–s012 LECTURE MAP
- s013–s030 PART 1 · COMPUTER, DATA AND CPU · s031–s049 PART 2 · INPUT, OUTPUT AND PERIPHERALS · s050–s052 RECAP · PARTS 1 AND 2
- s053–s075 PART 3 · SOFTWARE, OS AND FILES · s076–s093 PART 4 · MEMORY AND STORAGE · s094–s114 PART 5 · BITS, BYTES AND CONVERSIONS · s115–s118 RECAP · PARTS 3 TO 5
- s119–s139 PART 6 · NETWORK AND BANDWIDTH · s140–s162 PART 7 · INTERNET AND WEB ADDRESSES · s163–s166 RECAP · PARTS 6 AND 7
- s167–s185 PART 8 · EMAIL · s186–s201 PART 9 · OFFICIAL EMAIL ACCOUNTS · s202–s205 RECAP · PARTS 8 AND 9
- s206–s227 PART 10 · PASSWORD, OTP AND PHISHING · s228–s254 PART 11 · MALWARE AND ENCRYPTION · s255–s258 RECAP · PARTS 10 AND 11
- s259–s277 PART 12 · POSTAL APPLICATIONS · s278–s299 PART 13 · POSTAL DEVICES AND ACRONYMS · s300–s303 RECAP · PARTS 12 AND 13
- s304–s321 PART 14 · PAYMENTS AND E-GOVERNANCE · s322–s343 PART 15 · PORTALS, APPS AND HELPLINES · s344–s348 RECAP · PARTS 14 AND 15
- s349–s362 KEY TAKEAWAYS · s363 CLOSE

**Content area:** below the header, x 80–1840, y 150–1000. Main card fills it with even margins.

**House layouts (drawn in the scene, the same every time):**
- *Term pair*: English term centred or left, Inter Bold 96–120 px ink; full form under it Inter 52 px ink; Hindi
  meaning under that, Devanagari 48 px #6f6a63, fading in 0.5 s after the term. Often on `term-stamp-card`.
- *Term table*: a white card (#ffffff, 3 px #ead9a8 border, radius 18) x 100–1820; a postal-red header row
  (white caps, e.g. TERM · शब्द / FULL FORM / अर्थ); rows 96–110 px tall alternating white / #f3ead6; English
  term Inter Bold 50 px, full form Inter 40 px, Hindi meaning Devanagari 40 px. At most 6 rows per screen
  (split longer lists as screen-notes say). Rows arrive on their spoken words (rows the voice doesn't read arrive
  together with the first read row, or right after, so the whole table is up within ~2 s of the voice
  pointing at it); the row being spoken gets a `highlight` (#fde9a6). The table holds still through the
  next scenes (Continues) until its rows are said; a split table's second half is a hard cut to a new card with
  the same header.
- *Key-fact stamp*: `fact-stamp-card` centred, the 3–5 word fact in white Inter Bold 110 px, Hindi line under it
  on the cream strip; lands with `stamp` on its word; holds ≥4 s.
- *Trap*: the wrong option in slate #4b4f58 with `strike` and a slate cross; the right fact on a green #2e7d4f pill.
  Paper wordings ("Some papers write: …") as a small grey note beside the correct term, never green.
- *Chapter opener*: Component `chapter-title` (PART n · भाग n, English title, Hindi title in red with a yellow
  underline drawn on, "Part n of 15 · भाग n / 15", stamp icon fitting the part). Arrives with `wipe` from right.
- *Recap*: Component `recap-card` (envelope, RECAP · दोहराव, 3–5 keyword rows, English term + Hindi, ticking green
  as said, hold 1 s after the last). Arrives with `fade`.

**Transitions:** same part, same card or a new beat → `cut`. New part opener → `wipe` (from right, 0.6).
Recap and takeaways → `fade` (0.5). No other transitions (kit allows cut, fade, wipe only).
Denied moves: smear, ticker, scatter, spin, float, wiggle, shake, bounce, flip, letters.

**Rhythm:** a new picture about every 4.5 s: either a new card build on the same layout or a sub-shot. Terms land
on their spoken word, Hindi 0.5 s later, then hold. Tables and rule cards hold for the whole explanation with the
highlight moving row to row.

### Library items reused
`system-screen-icon`, `desktop-pc-icon`, `computer-screen-panel`, `mobile-phone-icon`, `router-icon`,
`rmfs-server`, `browser-window`, `document-folder-icon`, `peripheral-icon-set`, `handheld-device`,
`android-handheld`, `handheld-device-icon`, `epod-device`, `atm-card`, `finacle-screen`, `cbs-counter-terminal`,
`app-menu-frame`, `itmp-network-map`, set `csi-module-map`, `complaint-channel-icons`, `service-icon-tiles`.

### New pieces (made once for the library; no lettering unless stated, 3 px ink, round ends, kit palette)
- `term-stamp-card` (1200×440): perforated white stamp tile with a postal-red 10 px inner frame and a cream
  window (1080×320) for a term pair; hidden yellow band `#lit` behind (opacity 0). Anchors base, top, centre.
- `fact-stamp-card` (1300×460): perforated postal-red stamp with a #b8403a inner line, an open red area for one
  white fact line (y 60–260) and a cream strip at the bottom (y 300–420) for the Hindi line. Anchors base, top, centre.
- `postmark-round` (380×380): round postal-red postmark ring, blank centre and blank curved band, four wavy cancel
  lines to its right (`#cancel`). For dates, sources, verdicts. Anchors centre.
- `ipos-cycle-cards` (1640×680): four perforated stamp cards in a clockwise loop (top-left Input, top-right
  Processing, bottom-right Output, bottom-left Storage) with ink icons — `#ic-input` keyboard and a parcel on a
  small scale, `#ic-process` processor chip with gear, `#ic-output` receipt slip, `#ic-storage` folder with a
  disk — each card with a blank white label plate (`#plate-1..4`, 420×80) and a hidden yellow band `#lit-1..4`;
  red curved arrows `#arrow-1..4` between them (drawable). Anchors base, top, card-1..4, plate-1..4, centre.
- `computer-cabinet-cutaway` (900×760): sand monitor with keyboard on the left (`#monitor`, `#keyboard`, `#mouse`),
  a desktop cabinet on the right with its side open: motherboard, processor chip under a heat-sink `#cpu` (hidden
  yellow ring `#cpu-lit`), two RAM sticks `#ram` (`#ram-lit`), a drive `#storage` (`#storage-lit`), power box
  `#psu`, fan `#fan`. Anchors base, top, cpu, ram, storage, cabinet, monitor.
- `memory-ladder` (1500×720): four stacked ink plates widening downward like a pyramid (`#step-1` small at top …
  `#step-4` widest), each with a blank label area and a hidden yellow band `#lit-1..4`; a slim arrow up the left
  side `#arrow-fast` and down the right `#arrow-big`. Anchors step-1..4, base, top.
- `office-network-chain` (1700×440): five ink icons on one cable line — `#provider` (tower with signal arcs),
  `#modem` (box with lights), `#router` (box with two antennas), `#switch` (wide box with eight ports), `#pc`
  (monitor and tower); cable segments `#link-1..4` (drawable); blank plates `#plate-1..5` under each; hidden
  yellow bands `#lit-1..5`. Anchors stop-1..5, plate-1..5, base.
- `dns-flow-chain` (1700×440): five stops on an arrow line — `#name` (address bar with a cursor), `#dns` (open
  directory book on a small server), `#address` (number tag), `#server` (server rack), `#page` (browser page);
  arrows `#arrow-1..4`; blank plates `#plate-1..5`; hidden yellow bands `#lit-1..5`. Anchors stop-1..5, plate-1..5, base.
- `email-flow-chain` (1700×560): `#sender` PC with an envelope, arrow `#send-arrow` up to `#mail-server` (server
  with an inbox tray), then two paths: `#pop-arrow` down to `#reader-pc` (envelope arrives, server tray empties)
  and `#imap-arrows` double-headed to `#reader-phone` and `#reader-pc2` (same mail on both); blank plates
  `#plate-send`, `#plate-server`, `#plate-pop`, `#plate-imap`; hidden yellow bands `#lit-send/server/pop/imap`.
  Anchors sender, server, reader-pc, reader-phone, base.
- `email-client-window` (1500×860): flat mail app window: sand title bar, left sidebar with six folder rows
  `#folder-1..6` (small ink icons: inbox tray, outbox arrow, paper plane, pencil page, warning shield, bin;
  hidden yellow bands `#flit-1..6`), right compose pane with seven blank field rows `#field-1..7` (label column
  x 560–760, value line to 1440; hidden bands `#lit-1..7`), a paper-clip attachment chip `#attach`, a blank red
  send button `#send`. Anchors folder-1..6, field-1..7, base.
- `it-device-icons` (1440×720): 24 flat ink icons 140×140 on a 6×4 grid, each its own group with a centre anchor of
  the same name: #i-keyboard, #i-mouse, #i-scanner, #i-barcode, #i-mic, #i-webcam, #i-joystick, #i-stylus,
  #i-remote, #i-monitor, #i-printer, #i-projector, #i-speakers, #i-headphones, #i-plotter, #i-hdd, #i-ssd,
  #i-pendrive, #i-sdcard, #i-cd, #i-dvd, #i-ram, #i-chip, #i-touchpad. Scenes `<use>` single icons by part.
- `it-security-icons` (1440×720): 24 flat ink icons 140×140 (same grid and anchor rule): #i-padlock, #i-key,
  #i-shield, #i-otp-phone, #i-hook, #i-hook-mail, #i-bug, #i-worm, #i-trojan, #i-eye, #i-ransom, #i-globe,
  #i-cloud, #i-envelope, #i-at, #i-folder, #i-bin, #i-tray, #i-warning, #i-fingerprint, #i-sms, #i-call,
  #i-mask, #i-rupee.
- `network-coverage-icons` (1600×380): four panels in a row, no people — `#pan` phone, watch and earbuds;
  `#lan` office building with three linked PCs; `#man` city skyline with linked towers; `#wan` globe with linked
  dots; blank plates `#plate-1..4`; hidden bands `#lit-1..4`. Anchors stop-1..4, base.
- `sepm-hub-diagram` (1600×680): a central manager server (`#manager`, slate with green dot) at top centre linked
  by ink lines to a small office of three PCs (`#office-small`) and a big office of twelve small PCs
  (`#office-big`) that receives updates through a relay box `#gup` (hidden yellow ring `#gup-lit`); shield
  badges on PCs `#shields` (hidden until drawn). Anchors manager, gup, office-small, office-big, base.
- `bit-byte-boxes` (1600×300): eight square cells in a row (`#bit-1..8`), a bracket under the first four
  (`#nibble-1`), a bracket under the last four (`#nibble-2`), one long bracket over all eight (`#byte`), all
  drawable; cells blank for the scene to write 0/1. Anchors bit-1..8, base, top.

## Continuity

No character and no set with spots: continuity is the card. Inside a part, a scene that keeps the previous
scene's card (table, cycle, chain, cabinet) says `Continues: sNNN` and opens on exactly that last frame (same
positions, same highlights), then builds on it; it cuts. A new card in the same part also cuts. A new part opens
with a wipe from the right on its chapter-title; recaps and takeaways fade in. Screen direction: processes and
chains always read left → right (or clockwise for the cycle); later items stack downward. Camera mostly still;
gentle push-ins (≤10%) on a highlighted row or element, always returned or continued by the next scene as its
section says. No state changes across scenes (`state.json` is `{}`).
## s142
Continues: no
Section label: PART 7 · INTERNET AND WEB ADDRESSES
Pieces: browser-window
Idea: three words in one picture: a web page (one sheet), a website (a stack of linked pages), the home page (the first, marked). Transition: cut. Framing: wide, slight push 4% to home page at the end.
Layout: three white columns x 140–620, 720–1200, 1300–1780, y 280–860; each holds an ink drawing (single page / five linked pages / house-marked page at front of a stack); term in Inter Bold 64 px on top, Hindi 40 px under the drawing.
| time | camera | actions |
|---|---|---|
| 0.00 | wide | three column cards visible, empty |
| 0.00 | – | "Web page" `words`; single page `draw` 0.4 |
| 0.50 | – | Hindi "एक अकेला resource" `fade` |
| 3.00 | – | "Website" `words`; five pages `pop` stagger 0.15, link lines `draw` 4.44 |
| 3.50 | – | Hindi "जुड़े pages का संग्रह" `fade` |
| 6.36 | – | "Home page" `words`; front page with house icon `pop` |
| 6.86 | – | Hindi "मुख्य या पहला page" `fade`; 8.28 `highlight` on "मुख्य या पहला" |
| 8.30 | {on:'#col-3', zoom:1.04} | slow push, kept for the cut |

## s143
Continues: no
Section label: PART 7 · INTERNET AND WEB ADDRESSES
Pieces: browser-window
Idea: hyperlink joins one resource to another; a search engine helps find resources; the browser shows the search engine's page and results. Transition: cut. Framing: wide.
Sub-shots: #link @0, #search @3.48
Layout (#link): two page cards x 300 and x 1200 (500×560), underlined blue-ink link word on the left page, curved red arrow between. (#search): browser-window centred (x 510, y 300); left label tags pointing in: "Browser" (window frame), "Search engine" (search box + results inside).
| time | camera | actions |
|---|---|---|
| 0.00 | wide | two page cards shown; "Hyperlink" 96 px top centre `words` |
| 0.50 | – | Hindi "एक resource को दूसरे से जोड़ता है" `fade` |
| 1.78 | – | link word `underline`; arrow `draw` to the second page 2.48 |
| 3.48 | cut to #search | browser-window shown; "Search engine" tag `pop` at 3.48 |
| 3.98 | – | Hindi "resources खोजने में मदद" under tag `fade`; search box text line `reveal` 4.72 |
| 7.72 | – | "Browser" tag `pop` pointing at the frame; Hindi "page और results दिखाता है" `fade` 8.2 |
| 11.24 | – | three result rows `fade` stagger 0.15 |

## s144
Continues: s143
Section label: PART 7 · INTERNET AND WEB ADDRESSES
Pieces: browser-window
Idea: browser and search engine are two different jobs; then the 9-name table opens (first 5 rows). Transition: cut. Framing: wide.
Sub-shots: #search @0, #table-a @6.40
Layout (#table-a): term table x 100–1820, y 170–940, header TERM · शब्द / FULL FORM / अर्थ; rows: URL — Uniform Resource Locator — resource की जगह · DNS — Domain Name System — domain name से IP address · HTTP — Hypertext Transfer Protocol — web requests और responses · HTML — Hypertext Markup Language — web content का ढाँचा · HTTPS — Hypertext Transfer Protocol Secure — encryption से सुरक्षा. Small grey "1–5 / 9" at bottom right.
| time | camera | actions |
|---|---|---|
| 0.00 | wide | s143 end frame (browser, two tags) |
| 2.10 | – | Hindi "दो अलग काम" 60 px at bottom `fade`; both tags `pulse` 2.8 |
| 6.40 | cut to #table-a | card + header shown |
| 6.40 | – | five rows `fade` stagger 0.25 (whole table up by 7.6) |
| 8.68 | – | "1–5 / 9" `fade` |

