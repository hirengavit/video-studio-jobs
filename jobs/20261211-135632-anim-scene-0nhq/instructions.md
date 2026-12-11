# Fix animated scene s030

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s030" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s030), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s029.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s030.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The scene's idea is "all of a set's B orders in one place". But the three B sheets are on screen for only about a second (pop ~4.6, into the book ~5.5), and no sampled frame shows them. For the first 4.5 s the book sits small at the far left with two-thirds of the frame empty. After the sheets go in, "एक जगह" floats on its own in the middle.
1. Hold the three `icon-order-sheet` "B" sheets on screen: `pop` with stagger 0.15 at 4.7 (on "सारे B orders"), keep them still until 5.9, then `move` by [-700, 0] with spring soft so they reach the book by ~6.5. Then `pulse` the book at 6.5 and pop "एक जगह" at 6.6 (on "एक जगह लिखे").
2. Fill the empty opening with a slow pull-back: camera [[0, {on: '#book', zoom: 1.2}], [4.3, {zoom: 1}]]. The book is bigger while it is the only subject, and the frame is wide by the time the sheets arrive. Check that the book's edges stay in frame at zoom 1.2.
3. Put "एक जगह" next to the book (pill left edge ~x 640, y ~500), not alone in the middle at x ~800–1440, so it clearly labels the book the sheets went into.

The scene lasts 11.04 s: every time in it is between 0 and 11.04.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s030.html`: one `<section class="vs-scene" id="s030" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
