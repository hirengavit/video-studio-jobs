# Fix animated scene s288

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s288" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s288), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s287.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s288.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s287 matches (the same table, with row 1 outlined).

1. Wrong number on screen: the count-up on row 1's keep cell shows "15 महीने" at 0.2 s before it settles on 18. That puts a figure that isn't in the script on screen. Show "18 महीने" directly (pop or fade in at 0.0 s, 64 px, correct green), with no count.
2. Row 2 layout: the three register names are uneven. "Arrangement Register" sits alone, then "Attendance Register" appears, then "· Daily Report" hangs after a wide gap, with the form-register icon jammed between the text and the KEEP column. Lay them out as the storyboard says: two lines at 46 px. Line 1 is "Arrangement Register · Attendance Register" and line 2 is "Daily Report", centred vertically in row 2. Drop the icon, or move it to the left of the text at 60 px.
3. Readability: row 2's text is noticeably smaller than row 1's (about 36 px against 46 px). Match row 1's size so the table reads as one table.
4. Keep the build on the words (Arrangement ~1.5 s, Attendance ~3.2 s, Daily Report ~5.3 s), each appearing in its final position so nothing shifts during the reading hold.

The scene lasts 5.73 s: every time in it is between 0 and 5.73.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s288.html`: one `<section class="vs-scene" id="s288" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
