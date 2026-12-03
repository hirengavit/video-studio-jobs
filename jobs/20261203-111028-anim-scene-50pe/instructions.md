# Fix animated scene s165

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s165" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s165), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s164.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s165.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s164 matches: the heading and globe are held. The green arrow-in and "सिर्फ Inward personal remittance" land on their words. Two faults remain:
- The outward half of the idea has no picture. The storyboard's slate #arrow-out at 7.34 is never drawn; the frames at 8.7 s and 10.7 s show only the green arrow-in. So "भारत से बाहर पैसा नहीं भेजा जा सकता" has no arrow leaving India to cross out.
- The green card is too small. Its Hindi "भारत में आने वाला निजी पैसा" wraps into two cramped ~26 px lines jammed against the English and the card's bottom edge.

1. At 7.34, draw #arrow-out (India pin out to the right edge) in slate #4b4f58 over 0.8 s. At 9.10, together with the strike on the slate card, add a slate cross at the arrow's midpoint (~60 px, 4 px stroke).
2. Enlarge the green card to x 1260–1820, y 260–600. Inside it: "सिर्फ" at 36 px on a highlight-soft band, "Inward personal remittance" at 44 px Inter bold #2e7d4f (two lines allowed), and "भारत में आने वाला निजी पैसा" at 36 px on one line beneath. Keep at least 24 px of padding to the card's edges.
3. Move the slate card to x 1260–1820, y 660–860, with "भारत से बाहर भेजना" at 40 px. Keep the strike at 9.10, with the slate cross to the right of the text inside the card.
4. Shift the globe to x 600–1200 (same scale) so the arrow-in's start and the arrow-out's end both stay inside the frame and the layout doesn't hug the left half. This matches the s164 fix 3 position.

The scene lasts 10.79 s: every time in it is between 0 and 10.79.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s165.html`: one `<section class="vs-scene" id="s165" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
