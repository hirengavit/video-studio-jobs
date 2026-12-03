# Fix animated scene s203

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s203" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s203), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s202.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `mail-flow` (Mail flow): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: mail-flow: 3 to 5 stops with their icons, English and Hindi labels; which stop is highlighted; the bottom note or drop it..

## What to change

The current file is `inputs/current/s203.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s202 matches (IFS screen, "UPU का software", globe, UPU pill). In the 5.0 s frame only #arrow-in is on the globe (from the upper left into the India pin). #arrow-out, planned at 3.62 for "remittances both ways", never shows, so the line "international remittances चलाता है" shows money going one way only. In the #flow shot, the faint empty discs for stops 1 and 2 sit for 6 s with nothing in them and look unfinished.

Fixes:
1. Make #arrow-out actually draw on the globe at 3.62 (0.6 s draw, red #9e1b1b, 3 px ink, the same stroke as #arrow-in), from the India pin out to the right edge. Check that it is not hidden under the globe body, and that its stroke and opacity are set on the path, not left at 0. Both arrows must be visible by 4.3 s, before the cut at 6.07.
2. #flow (6.07–end): hide the stop 1 and stop 2 discs (opacity 0) until s204 pops them, or draw them in the plain envelope colour #f3ead6 with a 3 px #ead9a8 outline so they read as planned places, not as rendering ghosts. Update s204's start state to match.
3. Stop 3's sign "India Post" is too small to read on a phone. Write the label "India Post" (Inter bold 44) under stop 3 at y 720–780 at 8.57 with the pop. s204 writes "eMO network" there, so put that one row lower or swap it in at 8.68.

The scene lasts 12.29 s: every time in it is between 0 and 12.29.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s203.html`: one `<section class="vs-scene" id="s203" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
