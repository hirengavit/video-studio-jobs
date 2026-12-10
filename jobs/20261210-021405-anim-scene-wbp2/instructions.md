# Fix animated scene s086

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s086" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s086), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s085.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s086.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s085 is clean. The yellow bar is swapped in place for "supervision की ज़िम्मेदारी खत्म नहीं" on the words (~3 s), and the cut to #test at ~5.4 s matches "HSA या LSG Supervisor". The stills are reading holds. Problems:
- The "काम सौंपा" tag on the Sorting tile is about 18–20 px, far too small, and it sits on the tile's top edge.
- The #test shot is small and left-heavy: the pills sit at x 130–590, the sheet is narrow and empty, and the caption card's text is 30–32 px. The bottom third and the right side are empty.
- The underline under "नहीं" that the storyboard plans at 4.1 s isn't visible.

Fixes:
1. Make "काम सौंपा" a yellow #fde9a6 pill with 34 px text, fully above the Sorting tile (its bottom edge 12 px above the tile's top) so it doesn't overlap the tile border. Fade it in on "सौंप" (~1.0 s).
2. Draw the ink underline under "नहीं" in the yellow bar at 4.1 s (3 px #2b2622, rounded ends, a 0.4 s draw).
3. #test layout: pills at x 160–620, with "HSA" (48 px) at y 380 and "या LSG Supervisor" (40 px) at y 500; the sheet at scale 1.4 as planned (x 700–1150, y 260–850); the caption card at x 1230–1780, y 420–700, with "समय-समय पर जाँच:" at 38 px in red and "sorting list का ज्ञान" at 40 px in ink.
4. Bring in "समय-समय पर जाँच:" at 9.9 s (on "समय-समय") and "sorting list का ज्ञान" at 11.4 s, so the screen follows the voice.

The scene lasts 13.70 s: every time in it is between 0 and 13.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s086.html`: one `<section class="vs-scene" id="s086" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
