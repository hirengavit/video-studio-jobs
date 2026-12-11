# Fix animated scene s042

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s042" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s042), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s041.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s042.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s041 matches, and the timing follows the voice. The problem is where the trace sits. The ₹ slip and its label sit inside the MS-11 card body, and the dashed arrow starts in MS-11 and runs into MS-12. A viewer reads that as "MS-11 leads to MS-12", not "a transaction is traced through MS-12 to an official". The "trace" label (~30 px) and the "official" badge are too small for a phone.
1. Move the slip (`invoice-sheet` scale 0.4 + label "लेन-देन / गड़बड़ी") out of the MS-11 card to a row under the cards: slip at x 140–240, y 880–1010, label beside it at 40 px. This needs the cards shortened to end at y≈820, as in the s041 fix. Then draw the dashed arrow from the slip, right along y≈945, and up into the bottom edge of the MS-12 card at x≈1300 (draw 0.8 s from 3.85 s).
2. Put the "official" ID badge inside the MS-12 card body, under "duty असल में किसने की", at scale ~1.6 (about 220×90 px) with a 40 px label. Join it with a short solid arrow from the arrow's entry point, so the trace reads slip → MS-12 → official. Pop it at 6.25 s.
3. Raise the "trace" arrow label from ~30 px to 40 px and set it just above the horizontal run of the arrow, outside both cards.
4. Keep the MS-12 pulse at 5.37 s (it's right). Fade the MS-11 card to the supporting tone (opacity 0.55) at 3.85 s so the eye follows the trace into MS-12.

The scene lasts 8.79 s: every time in it is between 0 and 8.79.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s042.html`: one `<section class="vs-scene" id="s042" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
