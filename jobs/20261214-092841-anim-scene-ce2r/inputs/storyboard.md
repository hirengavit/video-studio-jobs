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
## s180
Continues: no
Section label: PART 8 · IT 2.0 AND APT
Idea: That day's figures, not a daily target. Transition `cut`. Framing wide.
Layout: header pill top x 560–1360, y 180–260: "5 August 2025 · उस दिन" (Hindi 44). Two big perforated red stamp cards drawn in scene, x 160–900 and 1020–1760, y 300–760: "20 lakh+" (Inter Bold 110 white) / "article bookings" (Inter 44 white) / "बुकिंग" (#fde9a6 44); "25 lakh+" / "deliveries" / "डिलीवरी". Bottom band y 820–960: "रोज़ का कोई minimum target नहीं" (Hindi 44), slate strike on "minimum target".
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | pill + empty left stamp |
| 1.96 | — | — | `pop` "20 lakh+", `fade` labels 3.58 |
| 5.46 | — | — | right stamp `pop` with "25 lakh+", labels 7.18 |
| 8.06 | — | — | `fade` band "ये उस दिन के आँकड़े हैं" |
| 10.24 | — | — | `swap` band to "रोज़ का कोई minimum target नहीं"; 11.24 `strike` words "minimum target" (slate) |

## s181
Continues: no
Section label: PART 8 · IT 2.0 AND APT
Idea: What helped the rollout; what APT gives. Transition `cut`.
Layout: left small sand panel x 120–760, y 220–960: "Rollout में मदद" (Hindi 44 red) and two rows with icons: "dedicated support teams", "real-time monitoring" (Inter 44). Right white points card x 820–1800, y 220–960 titled "APT से" (Hindi 48 red), four rows built over s181–s182: "तेज़ transactions" · "digital payment integration" · "real-time tracking" · "बेहतर user experience". Photo: post-office-counter-computer small cut-out (scale to 380 wide) at left-bottom if found; else `system-screen-icon`.
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | both panels with titles |
| 1.64 | — | — | `fade` row "dedicated support teams" |
| 3.88 | — | — | `fade` row "real-time monitoring" |
| 5.70 | — | — | `pulse` right title |
| 6.62 | — | — | `slide` row 1 "तेज़ transactions" |
| 8.16 | — | — | `slide` row 2 "digital payment integration" |

## s182
Continues: s181
Section label: PART 8 · IT 2.0 AND APT
Idea: Rest of the gains; same aim as 2012. Transition `cut`, then sub-shot.
Shot A (`#gains`, 0): s181 layout. Shot B (`#aim`, 3.78): two postmark-round side by side (scale 1, at x 260 and 1060, y 300) "2012" and "2025" (Inter Bold 60) joined by an "=" ; under them full-width white card y 700–960: "मकसद वही: जुड़ी हुई technology से postal काम और public service बेहतर" (Hindi 44, two lines).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | `slide` row 3 "real-time tracking" |
| 1.36 | — | — | `slide` row 4 "बेहतर user experience" |
| 3.78 | wide | — | shot B: postmark "2025" shown |
| 5.48 | — | — | `stamp` postmark "2012"; `draw` "=" |
| 7.40 | — | — | `fade` card line 1 |
| 8.96 | — | — | `fade` line 2; 11.48 `highlight` "बेहतर" |

