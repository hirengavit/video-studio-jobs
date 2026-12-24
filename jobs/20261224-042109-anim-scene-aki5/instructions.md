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

Timing and content are right. All four rows of the AML table in the screen notes are now complete and correct (5 years; 5 years after closure; 5 years from closure; 5 years after discharge). Each value lands on its "5 साल", and "after discharge" lands on "discharge" (11.6 s). The still stretch from 9.1 s to 15.5 s is the planned hold on the full table (the last row plus 2 s). The problem is size: the start-point lines, which are the point of the next two scenes, are too small to read on a phone.

Fixes:
1. Value sub-lines in #r2-val, #r3-val and #r4-val ("after closure", "from closure", "after discharge"): raise them from about 28 px to 40 px bold amber (#8a5d00). Keep "5 years" at 48 px above them.
2. Hindi "खाता बंद होने के बाद" under #r2-val: raise it from about 22 px to at least 34 px. If the row gets too tall, put it beside "after closure" as "after closure · खाता बंद होने के बाद" at 34 px and start the value column at x 1240.
3. Row 2's three name lines (Ledger cards… / Account-opening forms… / Specimen Signature Books): set them to 40 px with 1.15 line height, and make row 2 taller instead of shrinking the text. Row 3 is a single line, so it can give up the space.

The scene lasts 15.55 s: every time in it is between 0 and 15.55.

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
