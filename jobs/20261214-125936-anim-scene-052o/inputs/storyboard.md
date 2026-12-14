# Storyboard: DoP IT Modernisation Project 2012 (IT 1.0) and APT (IT 2.0)

No character in any scene (no rig, no person). Calm annotated slides on the cream canvas #fbf7ee, ink #2b2622.
The app draws the fixed frame (section label top-left, series pill top-right); scenes keep content in
x 80–1840, y 150–1010 so nothing touches the header.

## Shared

**Series tag:** `POSTAL IT` (every scene, never animated).

**Section labels** (English, grey, set on each scene with `data-section`):
s001–s006 `TODAY'S TOPIC` · s007–s009 `LECTURE MAP` · s010–s031 `PART 1 · APPROVAL, COVERAGE, OBJECTIVES` ·
s032–s035 `RECAP · PART 1` · s036–s069 `PART 2 · 8 SEGMENTS AND AGENCIES` · s070–s085 `PART 3 · FSI` ·
s086–s089 `RECAP · PARTS 2 AND 3` · s090–s103 `PART 4 · CSI` · s104–s128 `PART 5 · RURAL ICT, DARPAN, MOH` ·
s129–s132 `RECAP · PARTS 4 AND 5` · s133–s154 `PART 6 · GOVERNANCE AND CONSULTANTS` ·
s155–s170 `PART 7 · PHASES AND MILESTONES` · s171–s175 `RECAP · PARTS 6 AND 7` · s176–s192 `PART 8 · IT 2.0 AND APT` ·
s193–s207 `KEY POINTS` · s208 `CLOSE`.

### New pieces (made once for the library)

- **segment-tiles-8** (symbol, 1640×520). The lecture's recurring picture: eight perforated stamp tiles
  (340×130, postal-red #9e1b1b perforated edge, cream #fbf7ee window, 3 px ink outline) in four columns at
  x 0 / 420 / 840 / 1260 (380 wide): col 1 DCF, NI · col 2 FSI, CSI, RSI · col 3 RH, MOH · col 4 CM, tiles
  stacked from y 90 with 20 px gaps. Lettering: only the abbreviation in Inter Bold 72 px ink, centred in
  each window. Blank label row y 0–70 above each column for the scene's group word (नींव · software ·
  hardware · लोग). Each tile is its own group `#tile-dcf … #tile-cm` with a window `#tile-X-window` and a hidden
  yellow fill `#tile-X-lit` (#fde9a6, 4 px #f2b705 ring, opacity 0) that scenes `fade` in to mark the current
  segment. Anchors: base, top, group-1-label…group-4-label, tile-dcf…tile-cm (centres). Full width: translate(140 330).
- **segment-table-card** (prop, 1760×860). White card, #ead9a8 border, radius 16. Red header row (90 px)
  with three blank cells (widths 560 / 740 / 460). Eight body rows 86 px, alternating cream / white
  (`#row-1…#row-8`), each with a hidden highlight band `#row-N-band` (#fde9a6, opacity 0); thin #b8403a
  dividers after rows 2, 5 and 7 (`#divider-1…3`, the four groups); a blank footer strip (70 px). No lettering.
  Anchors: base, top, header, row-1…row-8 (left edge, row middle), footer.
- **dates-table-card** (prop, 1760×820). Same look: red header row with three blank cells (560 / 600 / 600),
  seven body rows 88 px (`#row-1…#row-7`, bands `#row-N-band`), blank footer strip. No lettering.
  Anchors: base, top, header, row-1…row-7, footer.
- **postmark-round** (symbol, 620×360). A postal-red round postmark (double ring: outer r 170 at 6 px, inner
  r 128 at 3 px, centre 180,180) with blank centre for 2–3 short lines, and wavy cancel lines `#cancel`
  (x 380–610). Recolourable stroke (green #2e7d4f for a verdict). Anchors: centre, base. Parts: #ring-outer,
  #ring-inner, #cancel.
- **stamp-frame-red** (symbol, 900×500). Perforated postal-red stamp card with a 3 px #b8403a inner line,
  blank: the key-term card (term in white Inter 84–96 px, official Hindi in #fde9a6 44 px). Anchors: centre,
  base. (Other sizes are drawn in the scene with the same perforated edge.)
- **point-stamp-tile** (symbol, 300×360). Small perforated red stamp, cream window, blank value corner:
  the Key Points tiles (seven in a row, the current one large). Anchors: centre, base.
- **Icons** (symbols, 240×240 each, flat ink 3 px rounded, palette fills, no text; anchors base, centre):
  `data-centre-icon` (sand building with two server racks, red status dots) · `network-links-icon` (three
  linked boxes) · `passbook-icon` (red passbook with ₹ sign) · `gear-brain-icon` (brain outline with a gear,
  CSI) · `village-hut-solar-icon` (red-roof hut, solar panel on a pole) · `mailbag-handheld-icon` (mail bag
  with a handheld in front, MOH) · `scales-icon` (balance scales, governance) · `training-board-icon` (easel
  board with a tick and two chairs, CM; no people) · `insurance-umbrella-icon` (red umbrella over a ₹ coin)
  · `document-folder-icon` (folder with pages, ECMS) · `barcode-article-icon` (envelope with a barcode strip).

### Library pieces reused
`handheld-device-icon` (Postman handheld, RH/MOH) · `handheld-device` (biometric terminal, DARPAN/RH) ·
`mobile-phone-icon` (smartphone: MOH, Dak Sewa) · `atm-card` · `finacle-screen` (CBS) · `computer-screen-panel`
(SAP / APT screen) · `system-screen-icon` · `post-office-building-icon` · `icon-circle-office`.

### Photos (paper cut-outs with white border, 1–2° tilt, small caption + credit; every scene works drawn too)
Library: `photo:branch-post-office-india` (rural BO, s015/s020/s104/s119), `photo:mobile-payment-app` (mobile
banking, s083). New (materials.json): `post-office-atm`, `data-centre-server-room`, `darpan-handheld-device`,
`postman-handheld-device`, `post-office-counter-computer`.

### Screen grammar (all scenes use these, so the video looks like one deck)
- **Key term:** stamp-frame-red left (x 120–1020, y 260–760): English term big, Hindi under it ~0.5 s later;
  white meaning card right (x 1080–1800), Hindi meaning 40–44 px, 2–3 lines, English terms inline.
- **Points list:** white card x 120–1800; up to 5 rows, each a red number badge + one line (Hindi 40 px,
  English terms inline); rows build on their words; earlier rows fade to #6f6a63 when a 5th arrives.
- **Document card:** white, #ead9a8 border, Georgia for exact names/titles, highlight band sweeps on the word.
- **Compare / trap:** Component compare-cards or exam-trap; wrong = slate strike + slate cross, right = green.
- **Dates:** postmark-round for one date; Component timeline for several.
- **Recap:** Component recap-card (envelope), up to 5 keyword rows (term in English bold, Hindi beneath), green
  tick on each as said; no dates except November 2012.
- Text never under 44 px English / 40 px Hindi on screen (tables 34–38 px are read with a camera push-in to
  ≥1.3 on the active rows). One annotation per screen.

## Continuity
- No character; screen direction left → right (things build left to right, timelines run left to right).
- Same layout across scenes = `Continues:` + `cut` (no fade). A new part opens with `wipe` (from right);
  a new screen inside a part opens with `cut`, or `fade` (0.4 s) when the topic turns.
- The segment-tiles-8 diagram always sits at the same place (translate(140 330), scale 1) when shown full,
  so its returns in Parts 2–5 and Key Points cut cleanly; the current tile is lit yellow.
- The segment-table-card holds from s038 to s051 (groups, then agencies), the dates-table-card from
  s158 to s160 (about 21 s). Table text is never under 30 px in the drawing, and the camera sits at
  zoom 1.3 on the active rows (1.5 for a long agency name) so it reads ≥ 40 px on screen.
- `state.json` is empty: nothing physical changes level across scenes.
## s134
Continues: s133
Section label: PART 6 · GOVERNANCE AND CONSULTANTS
Idea: fourth role, it's the 2012 set-up, then "the picture at the top": three bodies. Transition: cut. Framing: wide.
Shots: #term (0) = s133 layout; #top (7.53) = three tall white cards in a row (x 120–1800, each 520×560, y 260–820), red header bars: "Steering Committee" · "PMU" · "Project Review Committee" (Inter 48 px), Hindi job line under each (दिशा · monitoring · समीक्षा, 44 px), icon in each (scales-icon / network-links-icon / document-folder-icon). Small postmark-round (scale 0.5) on the term card: "2012 · original".

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | s133 screen holds |
| 1.48 | | — | pop chip "स्वीकार" |
| 3.82 | | — | stamp postmark "2012 · original" (bottom-right of meaning card) |
| 7.53 | | — | shot #top: three empty card outlines drawn |
| 10.07 | | — | middle card fills: "PMU" + "monitoring" fade, highlight PMU |

## s135
Continues: s134
Section label: PART 6 · GOVERNANCE AND CONSULTANTS
Idea: Steering Committee gives direction; Project Review Committee reviews progress. Transition: cut. Framing: wide, slow push 1.04 at end toward a kicker.
Layout: s134 #top cards. Kicker line at bottom (y 900–980): "अब Department की bodies, एक-एक करके" in #6f6a63 44 px.

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | left card fills: "Steering Committee" |
| 1.02 | | — | fade "दिशा" |
| 2.14 | | — | right card fills: "Project Review Committee" |
| 4.46 | | — | fade "समीक्षा" |
| 5.99 | zoom 1.04 | — | words: kicker line |

## s136
Continues: no
Section label: PART 6 · GOVERNANCE AND CONSULTANTS
Idea: the governance chart, built body by body. Transition: cut. Framing: wide; camera stays wide through s140.
Component: hierarchy — one left column of 3 levels + a right branch; no postmark; drop the elbow arrow.
Layout: slim top strip (y 160–240): three grey pills "Steering Committee: direction · PMU: monitoring · Project Review Committee: review" (Inter 34 px, #6f6a63; read in s134–135). Left column x 120–900: Postal Services Board (red card, y 290–450) → Project Coordination Committee (white, y 520–700) → 5 Project Implementation Committees (yellow-edged white, y 770–990), ink arrows between. Right x 1000–1800: PMU card (y 290–450) with Circle PMU sub-card (y 480–590); approval panel y 640–990 (s138–140).

| time | camera | pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | top strip present; PSB card slides from up: "Postal Services Board" 48 px |
| 1.80 | | — | Hindi "सबसे ऊपर की management body" 40 px fades |
| 5.10 | | — | pill "head: Secretary (Posts)" pops on card |
| 7.00 | | — | PMU card slides from right: "PMU" |
| 8.50 | | — | "Project Management Unit" fades; 11.18 "monitoring" pill |

