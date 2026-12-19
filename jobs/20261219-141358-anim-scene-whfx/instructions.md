# Fix animated scene s082

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s082" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s082), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s081.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s082.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats are timed well: the "=" link and "मेल खाए" pill land on "मेल खाए", "सिर्फ 1" pops at about 4.4 s on "सिर्फ 1", and "English" and "या destination की भाषा" come on their words. The still holds are intended. There are two problems. The "English" chip (row y 880) overlaps the bottom-right corner of the parcel face, whose bottom edge is at about y 864. And at the start the parcel jumps from its s081 size and position to x 640, scale 1.0, a visible pop at a cut within the same shot.
1. Chip row: move it out from under the parcel. Put "English" and "या destination की भाषा" under the Non-delivery block in the right column, starting at x 1180 with y 960 (or stacked at y 880 / 960 with x ≥ 1180), so nothing touches the parcel face.
2. At 0.00, start the parcel face at its s081 position (x 960, y 600, scale 1.3) and `move` it to x 640, scale 1.0 over 0.6 s (ease in-out). Let the `cn-label` fade or slide in from the right from 0.3 s, and draw the "=" link after the move ends (about 0.7 s).
3. Scale `cn-label` up to about 1.3 (about 550 px wide) at x 1450, y 440, so "CN 23" reads on a phone. Shift "Non-delivery instruction" and the "सिर्फ 1" badge down to keep the same gaps.

The scene lasts 11.02 s: every time in it is between 0 and 11.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s082.html`: one `<section class="vs-scene" id="s082" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
