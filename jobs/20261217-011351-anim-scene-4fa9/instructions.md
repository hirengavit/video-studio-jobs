# Fix animated scene s008

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s008" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s008), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s007.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s008.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

At 7.06 the Group 2 header lights on time ("दूसरा group"). Everything else goes wrong:
- The scene opens with row 2 still yellow rather than row 3, so it disagrees with the storyboard and with the s007 fix.
- From 0.01, rows 2 and 4 are both yellow at once.
- The row 5 highlight (2.71, "Part 5" ≈3.5) never appears.
- The row 6 highlight (9.69, "Part 6" ≈10.4) never appears.
- From 7.4 s, the Group 1 and Group 2 headers are both highlighted.

The viewer can't tell which part is being named.

Fixes:
1. Open on the fixed s007 last frame: rows 1–2 grey #6f6a63, row 3 highlighted, Group 1 header highlighted.
2. At 0.01, highlight row 4 ("Memory and storage") and on the same beat settle row 3 (remove its band, text #6f6a63). At 3.3 (moved from 2.71, to sit on "Part 5" ≈3.5), make the row 5 ("Bits, bytes, conversions") highlight actually render: put the #fde9a6 band on row 5's group above its sand background, with the text #8a5d00. Settle row 4 on the same beat.
3. At 7.06, when the Group 2 header lights, take the highlight off the Group 1 header: back to the plain red header with white text. Settle row 5 too, so Group 1 is fully "done".
4. At 10.2 (moved from 9.69, to sit on "Part 6" ≈10.4), make the row 6 ("Network and bandwidth") highlight render the same way, and hold it to the end.

The scene lasts 12.42 s: every time in it is between 0 and 12.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s008.html`: one `<section class="vs-scene" id="s008" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
