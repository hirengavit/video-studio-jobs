# Fix animated scene s258

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s258" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s258), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s257.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s258.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The worked example lands on its words: "उदाहरण" tag at 0 s, pin + "Migration" at 0.8 s, "10 May 2020" typed from 1.9 s, arrow to the boundary at 5.2 s, swap to "1 APRIL 2021" at 7.4 s and pulse at 8.3 s (the voice says "1 April 2021" at about 6.7–8 s). The seam with s257 is clean. The "frozen" flag is wrong, because the frames change. The reading holds are fine.
1. "1 APRIL 2021" in the postmark is too small to read on a phone (the year is about 24 px), and it is the answer of the example. Match s257's fix: postmark r 120, "1 APRIL" Inter Bold 44 and "2021" Inter Bold 40 on a second line, still swapped at 7.4 s.
2. "10 May 2020" sits outside the timeline card, squeezed between the card's bottom edge and the Supervisor chip (it touches the card border). Put it inside block 1, under the pin at x 300 (for example y 560, Inter Bold 52), or drop the Supervisor chip to y 800–960 and give the date a clear 40 px gap above and below.
3. The ink arrow from pin to boundary runs along the block's bottom edge, where it reads as an underline. Start it at the pin (x 300) and end it on the boundary tick at x 950, at the labels' mid-height, so it plainly reads "from migration → to 1 April".

The scene lasts 9.90 s: every time in it is between 0 and 9.90.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s258.html`: one `<section class="vs-scene" id="s258" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
