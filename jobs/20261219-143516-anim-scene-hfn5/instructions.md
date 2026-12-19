# Fix animated scene s159

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s159" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s159), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s158.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s159.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The second strip and "8वें दिन से charge" carry the idea. But the seam with s158 jumps, and the middle gets crowded.
1. Seam: start in exactly s158's last frame (the centred heading with its Hindi, the green "7 दिन free" pill above the strip, the tile positions, the labels in their highlightSoft pills). Then move strip 1 up as one group at 2.12 s, as the storyboard plans. Now the heading turns left-aligned, the pill loses its fill and the labels lose their pills at the cut.
2. At 3.7 s "या arrival intimation" (y ≈ 600) almost touches the "Poste Restante air parcel" heading (y ≈ 650). Move strip 1's group up to y 260 and start strip 2's heading at y 700 or lower, keeping 40 px or more between them. Or join strip 1's two start labels in one line, "पहली बार पेश / arrival intimation".
3. Raise the "8वें दिन से charge" chip text from about 28 px to 44 px, growing the chip to fit, and the start labels of both strips to 44 px.
4. Keep "7 दिन free" in its green pill and slide it with strip 1's group. Now it jumps from above the strip to beside the heading at the 3.7 s move.

The scene lasts 9.20 s: every time in it is between 0 and 9.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s159.html`: one `<section class="vs-scene" id="s159" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
