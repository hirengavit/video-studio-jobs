# Fix animated scene s269

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s269" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s269), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s268.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s269.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

All six items in the narration are shown and named (count 6: check-slips, covers, seals, cords, labels, bags), each popping on its word. Problems: the Hindi under each item and the custody words are far below the kit's 32 px Hindi minimum, and the padlock locks a box whose lid is still wide open.

1. The Hindi sub-labels under the item chips ("जाँच पर्चियाँ", "बंडलों के कवर", "मुहरें", "डोरियाँ", "लेबल", "थैले") are about 22 px. Make them 34 px #6f6a63 with line height 1.3, raise the English labels to 40 px bold, and grow each chip to about 230×200 so the two lines don't touch the chip edge (the grid still fits in x100–860).
2. Physics: at about 9.9 s, before the padlock `pop` at 10.24, close the tin-case #lid (rotate/move back to closed over 0.5 s, ease out). Then the padlock pops onto the front clasp, so the lock is on a shut box.
3. The plate text "Record Officer" is about 24 px. Make it 40 px bold, and widen the plate (or raise the tin-case scale to 1.7) so it fits, since it is the answer the voice gives ("Record Officer की personal custody").
4. The caption "व्यक्तिगत अभिरक्षा" (about 28 px grey, centred under the item grid) belongs to the box. Make it the key-term pair under the tin-case (x1380, y≈930): "personal custody" in bold Inter 48 px with "व्यक्तिगत अभिरक्षा" at 36 px #6f6a63 beneath, `fade` on "personal custody" (≈9.6 s).

The scene lasts 11.76 s: every time in it is between 0 and 11.76.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s269.html`: one `<section class="vs-scene" id="s269" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
