# Fix animated scene s316

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s316" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s316), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s315.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s316.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The rows turn to ink on their words, and the stamp timing is right: "3 साल" at about 2.7, "हमेशा" at about 5.2, and the "Circle Head की खास इजाज़त" chip at 7.6. The postmarks, though, are about 100 px with their words at about 18 px, so the key facts can't be read on a phone.

1. Enlarge both postmarks ("3 साल" on row 1, "हमेशा" on row 2) to about 150 px across, with the words at 36–40 px bold. Keep the stamps inside the rows: move each tick about 60 px left, and raise the row height from about 80 to 110 px if needed. Match s315's fix and s320's postmark.
2. Row 2 gets no green tick when "हमेशा" is stamped; the tick goes onto the sand chip instead. Pop a green tick on row 2 at 5.4, and keep the chip's own tick at 7.8, so every recap row ticks as it is said (kit rule).
3. Make the special-permission chip clearly belong to row 2: move it directly under the Post Office Order Book row (about 16 px gap) and draw a short ink connector (draw, 0.3 s) from row 2 to the chip. Its text is about 34 px; raise it to 36 px.

The scene lasts 10.34 s: every time in it is between 0 and 10.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s316.html`: one `<section class="vs-scene" id="s316" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
