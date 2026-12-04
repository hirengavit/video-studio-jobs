# Fix animated scene s197

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s197" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s197), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s196.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s197.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam matches s196. The green pill "नए Superintendent को" lands on "नए", the right envelope lands on "वही", and the highlight of "निजी" is on time. Like s196, both columns are tiny in the top half (envelopes about 140 px, lettering under 30 px on the phone), so the OIGS-vs-private comparison doesn't read at a glance. After the cut to #deceased, the heading and postmark sit alone in the top 30% for 6 s (the gap is reserved for s198, but it reads as empty).
Fixes:
1. Match s196's enlarged left column (envelope ×2.4 at (480,360), building ×1.3 at (480,800)). Mirror it on the right: `envelope-icon` ×2.4 centred at (1440,360) with the same white address label, arrow y 520–640, and the card "व्यक्ति के पीछे" at x 1140–1740, y 680–880 at 60 px bold.
2. Make "निजी · नाम" 52 px bold at y 200 to match the left heading, and keep the yellow highlight of "निजी" on the word "निजी" at 3.80 s.
3. Move the green pill "नए Superintendent को" to y 960, 48 px, centred under the larger building at x 480.
4. In #deceased, scale the heading block up and centre it vertically until s198 (heading 80 px at y 440, Hindi line 52 px at y 520, postmark ×1.6 at (1600,460)). Then in s198, move it to its current spot (y 230) as the card slides in, or start s198 with it already at the top and add a `place` of a faded envelope icon at (960,760) for the empty stretch.

The scene lasts 14.20 s: every time in it is between 0 and 14.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s197.html`: one `<section class="vs-scene" id="s197" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
