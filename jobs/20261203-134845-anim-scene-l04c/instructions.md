# Fix animated scene s154

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s154" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s154), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s153.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s154.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam from s153 and the bar build are right: "20 min" is inside #seg-end, the bracket and "कुल 80 min · duty hours के अंदर" land on "duty hours के अंदर", and "अंदर" gets the highlight. The marker that arrives at 8.1 s is the problem: the arrow is drawn at x 1477 directly under the caption "सारे articles का data", and its label sits off to the left. It reads as if the caption points to the 20-min segment.
1. Move the system-screen icon and its caption up and make them smaller (scale 0.82 → 0.72, caption baseline at y ≤ 540) in both s153 and s154, so they stay the same across the seam. This frees the band from y 550 to 630 above #seg-end.
2. Centre the marker label "beat से वापसी पर शुरू" on x 1477 at y 560–600 (right-align it to x 1760 if it would run off the frame). Draw the down-arrow from y 608 to y 670, so the label sits right above the arrow and the arrow lands on the left edge of #seg-end with nothing crossing it.
3. Raise the marker label from 36 px to 40 px, and "beat से लौटकर" / "delivery से पहले" inside the segments from about 30 px to 36 px. The segments are 176 px tall, so they have room.

The scene lasts 11.47 s: every time in it is between 0 and 11.47.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s154.html`: one `<section class="vs-scene" id="s154" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
