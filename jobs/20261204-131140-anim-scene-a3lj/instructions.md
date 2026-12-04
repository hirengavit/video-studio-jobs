# Fix animated scene s166

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s166" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s166), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s165.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s166.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table is complete against the screen notes: 3 rows (मना करे → remitter, commission के बिना; न ले पाए + application → 7 दिन, पेश करने से; पते पर न मिले → 7 दिन, भेजने से) plus the footer "फिर पहला working day" and the Reg. 151(5) source. It is on screen when the voice says "table screen पर" at 2.7 s, which is correct.

1. The cell text is about 36–40 px on a 1680 px card, with about 60 px of empty space below the table. Raise all table cell text to 46 px (Hindi line height 1.3) and the column heads to 44 px. Grow the rows to 150 px high (rows at y 390, 550, 710) so that the table fills the card.
2. Row 2's left cell reads "न ले पाए + application", but s167 writes "अभी न ले पाए + application". Use "अभी न ले पाए / + application" (two lines) here too, so that the text doesn't change when s167 starts.
3. The footer "फिर पहला working day" is about 32 px grey and touches the source line under it. Set it to 44 px at y 905, and keep the Georgia source at 36 px at y 975.
4. The card holds only its footer from 0.25 to 1.58 s while the voice already says "अब payment न होने के तीन हालात" from 0.0 s. Fade the title in at 0.00 s together with the card.

The scene lasts 12.24 s: every time in it is between 0 and 12.24.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s166.html`: one `<section class="vs-scene" id="s166" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
