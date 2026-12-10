# Fix animated scene s267

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s267" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s267), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s266.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s267.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats land on their words: Requisition copies at about 0.6 s, Daily reports at about 2.7 s, "10th · preceding month" on "पिछले महीने का" (5.0–6.9 s), and "तीन बातें" and row 1 on time. But the compacted top row is too small to read on a phone, and the return card sits empty for most of the scene.
1. Top row (Superintendent / 10 / Head of the Circle / chip): its Hindi lines ("अधीक्षक", "सर्कल प्रमुख", "10th · तारीख") render at about 20 px, under the kit's 32 px Hindi minimum. Scale the row to about 0.8 (not 0.6), using y 150–420, or drop the Hindi sub-lines and the "10th · तारीख" caption from the compact copies. Keep the "10th · preceding month" chip at 32 px or more for its Hindi line.
2. The return card shell (red header bar and rows 1–3) is visible empty from about 2.7 s until "तीन बातें" at 8.14 s. Show the card with its header "Return" (not a blank bar) when the arrows draw in at 2.68 s, swap it to "तीन बातें" at 8.14 s, and draw the numbered row markers only at 8.14 s.
3. Make the mini-sheet labels "Requisition copies" / "Daily reports" at least 44 px (they are about 36 px now). Grow each mini-sheet panel to about 300 px wide so the label fits on one line.
4. The cut from s266's large row to the compact row is a sudden jump. Start the scene with the row at s266's size and position, then move and scale it into the compact top row over 0.5 s (0.0–0.5 s, ease out) before the first mini sheet at 0.56 s.

The scene lasts 13.12 s: every time in it is between 0 and 13.12.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s267.html`: one `<section class="vs-scene" id="s267" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
