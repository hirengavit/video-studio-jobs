# Fix animated scene s054

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s054" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s054), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s053.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s054.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The case builds in order: "Unpaid foreign item", then the T-stamp term with "origin office की T-stamp" as the screen notes require, then "नहीं" across the dashed circle, the "साफ़ गलती" chip, and the Foreign Post Office line. The envelope is fairly small on the left and leaves empty canvas around it. The planned push-in on the envelope from 2.6 s to 4.5 s doesn't happen, and some Hindi lines are below the kit's 32px minimum.

1. Make the Hindi line under "Unpaid foreign item" ("बिना चुकाए डाक वाला विदेशी item") at least 34px (it is about 28px now), and "origin office की T-stamp" 36px. Make the right-column box taller to fit instead of shrinking the text.
2. Add the planned camera move: `{on: '#envelope', zoom: 1.1}` from 2.6 s to 4.5 s, then back to zoom 1 at 7.24 s for the Foreign Post Office line. Check that the right column's T-stamp term stays in frame at 1.1.
3. Make the envelope (`speed-post-article`) scale 2.0 instead of 1.6, centred at 620,580, so it fills the left half (about x 240–1000). Scale the dashed circle and the "नहीं" stamp with it, in slate #4b4f58.
4. Put the "साफ़ गलती" chip inside the Foreign Post Office line's box (top right of the box) instead of alone below the column, so it reads as part of that line.

The scene lasts 10.24 s: every time in it is between 0 and 10.24.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s054.html`: one `<section class="vs-scene" id="s054" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
