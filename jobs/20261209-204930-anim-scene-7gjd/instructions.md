# Fix animated scene s123

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s123" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s123), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s122.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s123.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Continuity at the seam: s122 ends with the plate reading "RMS · SET 3", but s123 opens with a blank plate and then types the letters again. Start s123 with #plate-designation "RMS" and #plate-set "SET 3" already showing. Replace the two `type` actions with `highlight` (soft yellow #fde9a6, text #8a5d00): #plate-designation at 3.28 on "section का designation" and #plate-set at 5.00 on "set का number".
2. The zoom (1.25 on #portfolio, about 2.1–6.7 s) cuts the left column in half. At 4.7 s the frame shows broken words ("का सामान", "क portfolio") on the left edge and icons clipped at the bottom. `fade` the title block, the Rule 22 postmark, the rule line and the three icons to opacity 0 over 0.3 s at 1.8 (they are already grey). `fade` them back in at 6.5, while the camera returns to 1. Or aim the zoom at a group of the case plus the ताला/चाबी chips, at zoom 1.15, so that no text sits on the frame edge.
3. The check found a sudden jump at 2.72 s, at the start of the zoom. Ease the camera move into the zoom over at least 0.8 s (2.1 → 2.9) instead of snapping to it.
4. The handbag reads as a flat cream blob. Draw it as a slate (#4b4f58) 3 px ink outline with a light fill, so it reads as a different thing from the red set portfolio, as the storyboard asks ("slate ink handbag").

The scene lasts 11.65 s: every time in it is between 0 and 11.65.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s123.html`: one `<section class="vs-scene" id="s123" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
