# Fix animated scene s187

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s187" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s187), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s186.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s187.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The Finacle band and both menu chips land on their words, and "re-KYC" highlights at about 7.3 s. The problem is the cut. s186 ends with the CIF columns reaching about y 960, and the first frame of s187 shows the board already squeezed (columns end about y 820, rows move up and the text shrinks). So the whole table visibly jumps at the seam, which breaks "Continues: carry the card exactly" and the kit's "don't change the layout during a hold".

1. Start s187 with the board exactly as s186 left it (columns to y 960, same row positions and text size). From 0.0 to 0.6 s, tween the three columns' height (or move and scale the board group as one, a single scale number) up to y 820, with inOut easing. Draw #mon + "Finacle" at 0.6 s, which is still before "Finacle" ends at about 1.9 s. Better still, set the board to end at y 820 already in s183 so s183 to s187 all share one layout.
2. Raise the chip sub-lines ("eKYC CIF बनाना · re-KYC से conversion", "eKYC CIF में बदलाव") from 34 px to 40 px. The band has empty room to the right, so widen #m2 to x 1820 rather than wrapping. At 34 px they barely read on a phone.
3. Bring #m1's Hindi line in at 2.6 s instead of 3.9 s, so the sand ECCRC chip doesn't sit half-empty for 2 s.

The scene lasts 13.78 s: every time in it is between 0 and 13.78.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s187.html`: one `<section class="vs-scene" id="s187" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
