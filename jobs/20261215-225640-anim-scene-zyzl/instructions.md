# Fix animated scene s377

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s377" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s377), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s376.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s377.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Seam to s378 breaks: at 3.77 `#table` fades in with all four rows already filled (numbers, charge pills), then s378 opens with rows 2–4 partly blanked and row 1's number gone. Follow the storyboard's row-by-row build: at 3.77 fade only the `#table` frame + red header ("Helpline | Number | charge") with four empty 170 px rows; keep every `#rN-num`, `#r1-free`, `#r3-charge`, `#r4-free` and the row 2–4 labels hidden, so the last frame shows only header + row 1 label, which is what s378 should open on.
2. Move the `#r1-label` reveal from 6.11 to 7.0 (the voice says "India Post का आम customer care" at 7.0), and drop the yellow highlight band on it (not planned, and it vanishes at the cut into s378).
3. `#neq-icon` reads as a "Z", not "≠": draw two horizontal 4 px ink strokes (28 px long, 12 px apart) with one diagonal slash through them, 48 px tall, at the chip's left; draw on 1.86 as now.
4. Text is too small for a phone: chip `#no-swap` text to 48 px bold (chip 84 px tall), header labels 36 px, Hindi sub-lines ("आम customer care") from ~24 px to 34 px with 1.3 line height, label English 40 px bold, numbers 60 px, charge pill text 30 px.
5. 0.5–3.7 s the screen below the chip is empty while the voice talks about the numbers: fade the empty table frame in at 1.9 ("बदले नहीं जा सकते") instead of 3.77; rows still fill on their words.

The scene lasts 8.93 s: every time in it is between 0 and 8.93.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s377.html`: one `<section class="vs-scene" id="s377" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
