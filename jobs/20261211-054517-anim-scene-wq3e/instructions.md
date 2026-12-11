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

Row 2 is highlighted on the cut, and the single big daily bundle arrives on "रोज़ के bundles". The still stretch from 1.95 to 5.36 s is fine as a hold while the voice explains. The problem is the point of the scene, the set's name stamp and the date stamp on the label. The stamps land on a tag that is only about 60 px wide, so "SET NAME" and the round date stamp are unreadable on a phone. The 1.15 push-in barely changes that.

1. Make the stamps readable. Either scale the bundle's tag group up (draw a larger label of about 300×170 px on the bundle front, at x 1460, y 640) or raise the camera push at 5.32 s to `{on: '#tag', zoom: 1.6}`. Check that the bundle's edges stay inside the stage at the end of the zoom.
2. Stamp text: the rectangular "SET NAME" stamp at least 40 px, in red ink, and the round date stamp about 120 px across with a readable date line (for example "DATE"; don't invent a real date). Keep the `stamp` timings (6.94 s and 8.08 s), which match "name stamp" and "date stamp".
3. Return to wide from 9.06 s as planned, so the seam into s259 (wide) still matches.

The scene lasts 9.06 s: every time in it is between 0 and 9.06.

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
