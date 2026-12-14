# Storyboard: Cash remittances, cash bags and custody limits (Postal Exams · Hindi)

No character anywhere: no rig, no person. Every scene is an animated lecture slide in the kit's colours on the cream canvas (#fbf7ee), built on the spoken word and then held still.

## Shared

**Series tag: ACCOUNTS** (top-right pill, every scene). The section label (top-left, English, grey, small yellow bar) is given per scene and changes only with the section.

**Frame and layout grid (all scenes).** The app draws the header (section label + series pill) in the top 130 px. Content lives in x 80–1840, y 160–1010. One main card fills most of that area with even margins (a full-width card is about 1680×780 at x 120, y 190). Hindi text ≥ 40 px (body 44–52, headings 64–80), English terms bold 56–96 with the Hindi translation 38–44 px directly under them. Source line under every rule card in grey 30–32 px: "Postal Manual Vol. VI, Part III, revised provisional edition, 18 May 2021". At most 4–5 items on screen; earlier items fade to grey #6f6a63 when the list grows.

**Recurring picture.** A leather cash bag (black seal dot) inside an outer account bag (sand canvas, seal hanging). Seal colours as flat dots only: black = cash seal on the cash bag; red = Treasurer's cash seal on the outer account bag (double-seal screens only); grey "insurance seal" dot on the registered bag.

**Recurring roles.** People are never drawn. Roles are `role-badge` chips (round sand badge with a simple ink icon + the role name in English, Hindi under it): Treasurer · ख़ज़ांची (cash box icon), Sub Account Assistant · उप-लेखा सहायक (ledger icon), SPM (Sub Postmaster) · उप डाकपाल (SO building icon), Head Postmaster · प्रधान डाकपाल (HO building icon), Superintendent · अधीक्षक (scales icon), Carrier · वाहक (mail bag icon), Postmaster · डाकपाल, Head of Circle · सर्कल प्रमुख, Head of Division · मंडल प्रमुख, Overseer · ओवरसियर, BPM · शाखा डाकपाल, Operator / Supervisor (APT).

**Key-term stamps** (perforated red card, English term big in white, Hindi translation under it in pale yellow): Cash Remittance · नकदी प्रेषण; Cash Office · नकदी कार्यालय; Line Limit · नकदी परिवहन सीमा; Authorised Balance · अधिकृत शेष; Excess Cash Balance (ECB) Memo · अतिरिक्त नकदी शेष ज्ञापन; Cash in Transit · मार्गस्थ नकदी; Joint Custody · संयुक्त अभिरक्षा; Treasury Passbook · कोषागार पासबुक; Monthly Drawing Limit · मासिक आहरण सीमा; Special Carrier · विशेष वाहक; Due Bag · नियत थैला.

**Library pieces reused** (all `reuse: true`): `cash-bag-icon` (cloth cash bag, black seal, weight label), `cash-bag` (small sealed pouch with rupee tag, for small icons in flows), `insured-letter-bag` (outer bag: account bag / BO bag / registered bag, label tag writable), `special-mail-bag` (mail bag), `cash-notes-icon`, `treasury-bank-icon`, `icon-village-post-office` (BO), `mail-van-icon` (MMS), `invoice-sheet` (SO slip, daily transaction report, invoice, statement), `delivery-slip` (BO slip, 6 rows), `registered-list-sheet`, `register-book` (error book, Treasurer's cash book, hand-to-hand receipt book, overseer's diary), `form-register` (open register/passbook pages), `receipt-slip`, `form-number-stamp` (Pa-14 S, Pa-3, ACG-8, ACG-13, ACG-14…), `date-name-stamps`, `treasurer-desk`, `insurance-seal-box` (packets under insurance seal in the reserve safe).

**New pieces** (`reuse: false`):
- `leather-cash-bag` — ink-outlined (3 px) leather pouch about 220×280, warm sand #f3ead6 fill with darker stitched seams in #6f6a63, a brass padlock (#f2b705 body, ink shackle) through the neck strap, a round seal dot on the knot (#seal, black by default; scenes recolour it), a blank white weight label (#label). Anchors: base, top, grip, seal, label. Parts: #pouch, #strap, #lock, #seal, #label. Scenes: Part 5–7, 10, recaps.
- `account-bag-nest` — the recurring picture as one piece, 520×560: a sand canvas account bag drawn cut-away (front panel lighter, dashed outline) so the `leather-cash-bag` shape sits visibly inside; outer neck cord with a hanging seal disc (#outer-seal, blank, scene colours it) and a blank white tag (#outer-tag); the inner bag's seal (#inner-seal). Anchors: base, top, outer-seal, inner-seal, tag. Parts: #outer, #inner, #outer-seal, #inner-seal, #outer-tag. Scenes: s002–s003, s094–s098, s113–s115, s128–s131, s156–s157, s191, s218, s303.
- `post-office-building-icon` — flat one/two-storey office front 360×300, cream walls, postal-red roof band, a blank white sign strip (#sign) for HO / SO / Cash Office, door and two windows, ink outline. Anchors: base, top, sign. Parts: #walls, #roof, #sign, #door. Scenes: most flow diagrams (Parts 1, 4, 8, 9, 12, 13).
- `office-safe-two-locks` — iron safe front 520×620, slate #4b4f58 body with ink outline, a heavy door with two keyholes of different shapes (#lock-1 round, #lock-2 square), a handle, and a lighter inner panel (#inside) seen when #door is hidden; two shelves inside (#shelf-top, #shelf-bottom). Anchors: base, top, lock-1, lock-2. Parts: #body, #door, #lock-1, #lock-2, #inside, #shelf-top, #shelf-bottom. Scenes: s139, s152, s220–s246, s294–s295, s305–s306.
- `safe-key` — a single ink key 200×80, brass #f2b705 fill, with a small blank white tag (#tag) on its ring. Anchors: grip, base. Parts: #key, #tag. Scenes: s226–s230, s294–s295, s305.
- `weighing-scale` — counter scale 360×300: ink base, a flat pan on top (#pan), a front dial with a blank white window (#readout) for a weight. Anchors: base, top (the pan). Parts: #base, #pan, #readout. Scenes: s123, s133, s137, s143–s146, s163–s164, s175, s189, s192, s200, s207, s304.
- `role-badge` — round sand #f3ead6 badge 200 across with a 3 px ink ring, a blank centre for a small ink icon (#icon-slot) and a white name strip below it (#name, 320×70) for the role in English with Hindi under it. Anchors: base, top. Parts: #ring, #icon-slot, #name. Scenes: every scene with a role (see Recurring roles).
- `round-postmark` — red round postmark ring 260 across with two concentric ink rings and a blank centre band (#band) for a date or verdict, wavy cancel lines at the right. Anchors: base. Parts: #ring, #band, #cancel. Scenes: s001, s068–s069, s093, s147–s150, s167, s211, s269, s280, s289–s290.
- `computer-screen-panel` — flat monitor 900×600, ink outline, white screen (#screen) with a blank grey title bar (#title-bar) and empty content area, stand at the base; for APT workflows (the scene writes the step rows on the screen). Anchors: base, top, screen. Parts: #frame, #screen, #title-bar, #stand. Scenes: s002, s115, s126, s134–s135, s139, s145, s176–s179, s263–s264, s266–s284, s290, s293.
- `calendar-page` — small calendar sheet 240×260 with a red top band (#band) and a big blank white date area (#date); ink outline, two rings. Anchors: base, top. Parts: #band, #rings, #date. Scenes: s068–s069, s093, s147–s150, s289–s290.
- `stamp-tin-box` — a small open tin box 300×180 seen at three-quarter, slate #4b4f58 outline, holding a few stamp sheets (red and yellow perforated rectangles). Anchors: base, top. Parts: #box, #sheets. Scenes: s245–s246.

**Sets:** none. These are slides, not places; continuity is carried by the same cards (scenes that keep a card say `Continues`).

**Photos already in the library** (use by name, as cut-outs with white border, 1–2° tilt, caption + credit): `photo:iron-cash-chest-safe-cutout` (s220), `photo:sealing-wax-sticks` (s122, s130), `photo:mail-bags-heap` (s099), `photo:india-post-delivery-van-cutout` (s027), `photo:rms-mail-van-railway-cutout` (s029), `photo:post-office-counter-scale` (s123), `photo:ledger-cash-book-open` (s239), `photo:branch-post-office-india` (s199). New: `photo:indian-rupee-notes` (s116, s153).

## Continuity

- No character, so continuity is about cards: a scene marked `Continues: sNNN` keeps the previous scene's card exactly (same positions, same items already shown) and adds to it; it arrives by `cut`.
- A new section starts with a `wipe` (from right) and a chapter-title stamp; a new idea inside a section arrives by `fade` (0.4 s); a continuation arrives by `cut`.
- Screen direction: money and bags always travel left → right (sender at left, receiver at right). HO sits right of SO when money goes SO → HO, and left of SO when money goes HO → SO, so the arrow always points right.
- Big tables are held across scenes: the 13-part map (s004–s008), the line-limits table (s025–s029, recalled in s041–s042), the HO→SO seven-step list (s121–s127), the five checks (s142–s146), the SO→SO six steps (s186–s190), the BO slip (s203–s205), the APT six steps (s270–s274), the forms table (s285–s290).
- Recaps (s039–s042, s091–s093, s155–s157, s216–s219, s294–s297, s298–s305) use the `recap-card` envelope, each keyword ticking green as said, one-second pause after the last keyword.
## s140
Continues: no
Section label: PART 7 · RECEIVING & OPENING THE CASH BAG
In: fade · Framing: wide
Idea: Now at the HO: mail/delivery department hands arriving account bags to the Treasurer on receipt; Treasurer checks the bag.
Layout: `post-office-building-icon` sign "HO" top-centre (x 800–1120, y 170–400) with "अब HO पर"; below a hand-over row y 560–900: badge "Mail / Delivery department" (x 160) → two `insured-letter-bag` (x 700–1100, tags "Account bag") → `receipt-slip` → `role-badge` Treasurer · ख़ज़ांची (x 1500).
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | HO building shown, "अब HO पर" |
| 1.74 | wide | — | pop department badge |
| 4.04 | wide | — | slide bags in from left |
| 6.12 | wide | — | pop receipt slip, label "receipt पर" |
| 6.96 | wide | — | pop Treasurer badge; draw arrow bags→Treasurer |
| 9.08 | wide | — | draw circle round the bags (one annotation), Hindi "थैला जाँचकर" |

## s141
Continues: no
Section label: PART 7 · RECEIVING & OPENING THE CASH BAG
In: cut · Framing: wide
Idea: Treasurer opens the account bag before the SAA and takes out the cash bag; SAA checks if the daily transaction report shows money sent; rule card "Advised cash bag missing" arrives.
Layout: left half x 120–900: `account-bag-nest` with Treasurer + SAA badges; right half x 980–1800: white document card (rule card), heading "Advised cash bag missing", Georgia text from the material: "…the Head Postmaster must be informed at once…", Hindi सार beside, source line beneath.
Component: rule-card — label "RULE · नियम", no number badge; one Georgia block, Hindi gist, no chips.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | nest + two badges shown |
| 2.12 | wide | — | `leather-cash-bag` (separate) move out of the nest by [0,-140] = taken out |
| 5.28 | wide | — | `invoice-sheet` "Daily transaction report" pops beside SAA; highlight row "पैसा भेजा" at 9.04 |
| 10.18 | wide | — | rule card reveals from left (text visible, not yet highlighted) |

## s142
Continues: s141
Section label: PART 7 · RECEIVING & OPENING THE CASH BAG
In: cut · Framing: wide
Idea: Report shows money, no cash bag → Head Postmaster on the spot (highlight "at once"); then the five checks list appears in full.
Layout: s141 kept to 6.0; at 6.16 a full-width step list replaces it (left half fades out): card x 120–1800, y 180–960, 5 numbered rows 140 px each (screen-notes, Hindi + English terms): 1 Seal, डोरी, label, ताला · 2 वज़न बनाम memo · 3 वज़न अलग → बिना खोले Head Postmaster को · 4 वज़न ठीक → खोलो, गिनो, मिलाओ · 5 रकम अलग → Head Postmaster, system remittance reject.
Component: step-list — 5 rows, numbers in red discs, no icons.
| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | rule card held |
| 1.18 | wide | — | strike on "cash bag" chip under report: "cash bag नहीं" |
| 2.70 | wide | — | highlight "at once" in Georgia; pop `role-badge` Head Postmaster beside card |
| 6.16 | wide | — | old cards out (0.3); list card fades with title "Cash bag की जाँच · पाँच कदम" |
| 7.50 | wide | — | rows 1–5 fade, stagger 0.3 (all readable by 9.0) |

