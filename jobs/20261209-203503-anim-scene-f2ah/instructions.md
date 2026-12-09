# Fix animated scene s080

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s080" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s080), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s079.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s080.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The cards carry over from s079 and the "Railway Guard / ticket examiner" banner comes on its words. The #who list builds "Record Officers" and "Sorting Assistants" on their names, and the 6.92 s jump is the planned cut to #who. The banner has problems. It sits on top of both cards' bottom edges, its text is small (about 36 px, Hindi near 30 px), there's a stray gap before "/ ticket examiner", and the highlighted "दिखाना ज़रूरी" is pale text on a yellow band, which is hard to read. Also, the left card's yellow highlight from s079's end disappears at the cut.
1. Keep the cards clear of the banner without changing the cards, which must match s079's end. Move the banner below them, to y 955–1045, x 300–1620, so nothing overlaps.
2. Banner text: one line at 44 px in white, "Railway Guard / ticket examiner माँगे → token दिखाना ज़रूरी", with normal spacing (put "ticket examiner" right after "Railway Guard /", not after a gap). Place the metal-token icon (44 px) before "दिखाना ज़रूरी", not on top of the text.
3. At 5.40 s, `highlight` "दिखाना ज़रूरी" the kit's way: a soft #fde9a6 band behind it, with the words turning deep amber #8a5d00, so they read clearly on the red banner.
4. At 0.00 s, keep the left card's highlight band exactly as s079 ended it (then `fade` it to nothing at 1.0 s if you like), so it doesn't vanish on the cut.

The scene lasts 11.17 s: every time in it is between 0 and 11.17.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s080.html`: one `<section class="vs-scene" id="s080" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
