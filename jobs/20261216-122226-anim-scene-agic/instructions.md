# Fix animated scene s002

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s002" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s002), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s001.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-office-front` (and `photo:india-post-office-front-cutout`, its subject cut out): the front of an Indian post office building with its India Post signboard, whole building in view, street side, no identifiable faces (Asansol Head Post Office), 1920×1152. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s002.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The "≈ 4 m" labels on the lit cell are about 20–24 px and the planned camera move never happens (8.0 s and 10.0 s frames are still at the s001 framing), so "4 m × 4 m", the point of the line, can't be read on a phone. Add the storyboard camera move `{on: '#lit-cell', zoom: 1.5}` from 5.40 to 7.00 (ease, then hold to the cut), and set both labels to 44 px bold ink with a small cream backing so they don't sit on the grid lines.
2. Keep the label timing on the words: first "≈ 4 m" `draw` at 6.52 (on "4 meter" at 5.9–7.4), second at 7.70 (after "गुणा 4 meter"), then `pulse` #lit-cell at 8.84. Check that at zoom 1.5 the lit cell, both labels and the dimension ticks stay inside the frame with an even margin.
3. If the s001 map card is cut down to fit the map (s001 fix 1), stand the Department of Posts cut-out on the canvas just under and overlapping the bottom-right corner of the map card (tilt 1.5°, 420 wide, caption 44 px under it), not on an empty white card area.
4. The "10 characters" chip sits on the stamp's bottom perforation and nearly touches the grey "digital addressing" line below it. Move the chip up 12 px so it is centred on the stamp's lower edge, and leave at least 10 px clear above the grey line.

The scene lasts 10.44 s: every time in it is between 0 and 10.44.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s002.html`: one `<section class="vs-scene" id="s002" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
