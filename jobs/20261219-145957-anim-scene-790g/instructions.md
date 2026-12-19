# Fix animated scene s240

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s240" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s240), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s239.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s240.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

This is a new screen after a cut, with the authorisation card ticked and the three checklist rows popping on their words (3.4, 4.6, 6.2). The scene's point is that the authorisation doesn't satisfy these conditions "अपने आप". That point rests on a tiny "-×>" squeezed into the 110 px gap, plus a small "अपने आप नहीं" under the card. A phone viewer will miss it. The term pairs also put the Hindi beside the English after a "·", where the kit wants it beneath.

1. Make the arrow the visible link: draw a 3 px ink arrow from the card's right edge (x 700) to the row column (x 800), about 200 px long, by moving the card to x 100–620. On "पूरी नहीं करती" (7.86), put a 56 px slate #4b4f58 cross on the arrow.
2. Set "अपने आप नहीं" at 44 px in slate under the arrow (centre x 710, y 470), not as a 30 px line under the card.
3. Lay out each row as a term pair: "Postal packing" / "पैकिंग", "Acceptance" / "स्वीकृति", "Destination conditions" / "destination की शर्तें". Put the English bold at 40 px and the Hindi beneath it at 32 px or more. Grow the rows to about 150 px tall at y 230 / 450 / 670.
4. Enlarge the authorisation card to about 520×260 px (text 48 px), with "drug-control प्राधिकार" beneath it at 32 px. Make the green tick 40 px, drawn at 1.52.

The scene lasts 8.80 s: every time in it is between 0 and 8.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s240.html`: one `<section class="vs-scene" id="s240" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
