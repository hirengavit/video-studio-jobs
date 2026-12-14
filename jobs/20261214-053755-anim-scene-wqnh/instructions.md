# Fix animated scene s194

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s194" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s194), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s193.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s194.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The bottom acknowledgement block is crammed into y ≈ 800–1000 and collides with the card's source line. The SO icon, the arrow and "भेजने वाले SO को" sit on top of "Postal Manual Vol. VI…", the list sheet and SO icon are about 30 px tall, and "अगली registered list" is jammed against the "पावती" heading. On a phone the main point of this scene (who gets the acknowledgement) doesn't read.

1. Make room. At 0.00 move the three greyed rows up and shrink them as one group (move by [0, -60], scale 0.85 from the card top), and take the source line out of the block's area: move it below the card to y 1030, or fade it out at 0.00 and back in at the end. That frees y ≈ 640–1000 for the acknowledgement.
2. Lay out the acknowledgement as the storyboard says, at a readable size. "पावती" heading at y 680, 52 px, heading colour. Left half (x 200–900): `registered-list-sheet` at least 220 px tall, with an arrow drawn to an SO icon at least 120 px tall, and the label "भेजने वाले SO को" at least 40 px under the icon. Right half (x 1000–1700): `computer-screen-panel` 360 wide.
3. Type "अगली registered list" on the sheet itself (inside the sheet's group, 40 px, 2 lines if needed) at 2.82, not beside the heading. Nothing may touch the "पावती" heading.
4. Put "cash workflow" (40 px) on or directly under the screen panel at 5.00, and the green "पावती ✓" pill (44 px) under it at 7.84, so the two halves mirror each other.

The scene lasts 8.94 s: every time in it is between 0 and 8.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s194.html`: one `<section class="vs-scene" id="s194" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
