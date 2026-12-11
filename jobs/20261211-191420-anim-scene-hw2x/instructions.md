# Fix animated scene s173

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s173" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s173), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s172.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s173.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
#schemes is good. All seven chips are there and correct (POSA · PPF · SSA · NSS-87 · NSS-92 · MIS · SCSS), matching the screen notes, all on by 2.2 s and readable. The jump at 4.95 s is the planned cut to #scope. Problems in the table:
1. The Maker scope cell "HO और उसके अधीनस्थ offices" is revealed at 7.56 and highlighted at 8.74. The voice only says "Maker, अपने HO और उसके अधीनस्थ offices" at 9.2–11.4 (at 7.1 it is still "table में"). Move the band onto row 1 at 9.2, and `reveal` the scope cell at 9.9 ("HO") so it finishes by 11.4.
2. The table's text is small for a phone in big, mostly empty cells. The role sublines "SBCO Supervisor, संबंधित HO" are about 38 px and grey, and the scope text about 44 px. Set the body cells to 52 px ink, the role sublines to 44 px #6f6a63, and the "Maker"/"Checker" labels to 64 px. Vertically centre each cell's text in its row. s174 must use the same sizes.
3. The schemes grid sits in the top two-thirds with an empty band below. Scale the chip grid by about 1.15 (one scale number) and centre it in the space under the heading (y ≈ 300–860).

The scene lasts 13.16 s: every time in it is between 0 and 13.16.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s173.html`: one `<section class="vs-scene" id="s173" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
