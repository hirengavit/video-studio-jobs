# Fix animated scene s055

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s055" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s055), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s054.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s055.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The wipe opens Part 4 correctly. The chips "पहचान ✓" and "authority ✓" land on their words, and the three-part eMO form is the recurring picture, drawn cleanly. Receipt and Acknowledgement label their bands on their words, the coupon band stays blank, and the signature scribbles land on "sign करता है". Three things need fixing:
- The signer line "Payee या written authority वाला व्यक्ति" sits only about 30 px above the form's top edge and right under the chips, so the header area looks jammed.
- The Hindi band labels "रसीद" and "पावती" render at about 20 px against 36 px in the storyboard.
- The form sits left of centre: about 330 px of margin on the left and about 250 on the right, with the pen icon later taking the left.

Fixes:
1. Band labels: Hindi "रसीद" / "पावती" at 36 px Noto Sans Devanagari under the 48 px English label. For the 400 px acknowledgement band, step "Acknowledgement" down to 40 px so it doesn't touch the band edges, and keep 12 px padding.
2. Move the signer line up to y 250, or the form down to y 320 with scale 1.0 (1200×640, ending y 960), so there is at least 40 px of air between the line's descenders and the form's top edge.
3. Title "कागज़ों की बारी": move it from y 225 to y 200, aligned with the chips row (chips y 180–240). The header then becomes one row: chips on the left, title on the right.

The scene lasts 10.94 s: every time in it is between 0 and 10.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s055.html`: one `<section class="vs-scene" id="s055" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
