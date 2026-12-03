# Fix animated scene s084

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s084" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s084), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s083.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s084.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The first beat works: the green tick and "गवाह addressee को पहचाने भी" come at ~0.4 s, with "पहचाने भी" highlighted. The problem is the #table shot at 3.32 s. The storyboard asks for "the s082 table exactly", but the scene draws a different table, with new wording and styling, only about 15 s after the viewer saw the original.

1. Rebuild shot #table as the s080–s082 table, in the same position and style: white card x 120–1800, y 170–990; red header row y 170–270 with "अनजान addressee: तीन cases" (white 52 px) and the "screen की table" grey tag. Remove the extra red heading "अनजान पाने वाले की पहचान" above the table and the column headers "वस्तु / दावेदार · पहचान की शर्त".
2. Use the cell text and sizes from s081–s082. Col 1: English bold 46 px with the grey Hindi gloss beneath at 36 px ("बिना बीमे की registered डाक / registered parcel", "बीमाकृत वस्तु", "इलेक्ट्रॉनिक मनीऑर्डर"). Col 2, Hindi 44 px: "सम्मानित local गवाह के सामने / गवाह का नाम receipt पर", "गवाह addressee को पहचानता भी हो" (keep the soft highlight on "पहचानता भी"), "Postman का जाना-पहचाना, भरोसेमंद व्यक्ति पहचान करे". Right now the cells are ~36 px regular, too small on a phone, and the wording differs from what was just shown.
3. Keep #row-band (#fde9a6, 1660×220) on #r3 (y 750–980) from the shot's first frame, as at the end of s082.
4. Write the 3rd line in #r3 col 2 in bold ink (#2b2622), not green. Green means only correct or allowed, and this line is a step. Keep `words` at 4.72 s and the `underline` on "कैसे" at 8.32 s.

The scene lasts 9.42 s: every time in it is between 0 and 9.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s084.html`: one `<section class="vs-scene" id="s084" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
