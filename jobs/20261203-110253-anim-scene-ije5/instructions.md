# Fix animated scene s137

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s137" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s137), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s136.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s137.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Seam with s136 is exact and the beats land on their words (L1 2.2, arrow 3.86, L2 5.58, L3 9.06). One problem a viewer will see: the ₹ coin and arrow start inside the text column, wedged between pills.

1. The ₹ coin at the start of the arrow (about x 1130, y 576) touches the bottom-right corner of the L2 pill (x 160–1190, y 412–540) and the top of the L3 pill (y 608–732) from 7.2 s on. Start the arrow to the right of the pills, in the gap before the house: put the coin at x 1255, y 640 (the door's height) and end the arrow on the door at about x 1470, y 640. The storyboard's "from x 1000" can't work beside a column that runs to x 1240.
2. "के नियम" (0.00) is squeezed into the bottom-right corner of the red result box, beside the Hindi gist. Write it outside the box, after it on the right (x ≈ 1640, y ≈ 860 of the s136 layout, 38 px ink), so it reads as one phrase: "…money order के नियम".
3. Optional, to use the frame better: the content stops at y ≈ 735 and leaves y 760–1000 empty. Move L1/L2/L3 to y 300 / 520 / 740 and scale the payee-house-icon to about 1.15 (keep it on the right), so the screen fills evenly. s138 inherits this layout, so make the same change there.

The scene lasts 12.02 s: every time in it is between 0 and 12.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s137.html`: one `<section class="vs-scene" id="s137" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
