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
## s176
Continues: no
Section label: PART 8 · IT 2.0 AND APT
Idea: APT is the IT 2.0 postal application. Transition `wipe` (from right). Framing wide.
Layout: key term. stamp-frame-red x 120–1020, y 280–780: "APT" (Inter 120 white) at 470, "Advanced Postal Technology" (Inter 48 white) at 600; Hindi "उन्नत डाक प्रौद्योगिकी" (#fde9a6, 44) at 680. Right x 1080–1800: Photo: post-office-counter-computer as a cut-out (1120–1780, y 240–640, tilt −1.5°, caption "Post office counter"); drawn fallback `computer-screen-panel` scale 0.7. Pill under it y 720–820: "IT 2.0 का postal application" (Hindi 44, red border).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | stamp-frame-red shown (empty window), photo already on page |
| 1.76 | — | — | `pop` "APT" |
| 3.44 | — | — | `words` "Advanced Postal Technology" |
| 4.00 | — | — | `fade` Hindi line |
| 6.62 | — | — | `slide` pill from down |
| 8.02 | — | — | `highlight` "postal application" in pill |

## s177
Continues: no
Section label: PART 8 · IT 2.0 AND APT
Idea: Nationwide rollout date and reach. Transition `cut`. Framing wide → slow push to postmark.
Layout: postmark-round scale 1.6 centred (760, 560) (ring centre ~ 590,560): "Nationwide rollout" (Inter 40), "4 August 2025" (Inter Bold 60), "1.64 lakh+ POs" (Inter 44) inside/under the ring; right x 1240–1800: three stacked sand chips "शहर" / "गाँव" / "दूरदराज़" (Hindi 44) — shaded until said (last two land in s178).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | wide | — | postmark ring drawn, "Nationwide rollout" in it |
| 1.96 | — | — | `stamp` "4 August 2025" |
| 5.06 | — | — | `pop` "1.64 lakh+ POs" chip under ring |
| 5.06 | 1.04 toward postmark over 4 s | — | — |
| 8.70 | — | — | `slide` chip "शहर" from right |

## s178
Continues: s177
Section label: PART 8 · IT 2.0 AND APT
Idea: Reach finishes, then Gujarat Circle came first. Transition `cut` (sub-shot at 2.74).
Shot A (`#reach`, 0): s177 layout; chips "गाँव", "दूरदराज़" land. Shot B (`#gujarat`, 2.74): white card x 160–1760, y 220–960, red band title "Gujarat Circle" (Inter 64 white) + "गुजरात सर्कल" (44, #fde9a6); two rows: "Phase 1" — "from 8 July 2025"; "All POs" / "सभी post offices" — "from 22 July 2025" (row 2 date waits for s179).
| time | camera | character pose / face | actions |
|---|---|---|---|
| 0.00 | as s177 end | — | `slide` chip "गाँव" |
| 0.78 | — | — | `slide` chip "दूरदराज़" |
| 2.74 | wide | — | shot B: card with Gujarat band |
| 4.38 | — | — | `underline` "पहले" note beside band: "पहले आया" (Hindi 44) fades in |
| 5.28 | — | — | `fade` row 1 label "Phase 1" |
| 6.42 | — | — | `type` "from 8 July 2025" |
| 9.26 | — | — | `fade` row 2 label "All POs / सभी post offices" |

