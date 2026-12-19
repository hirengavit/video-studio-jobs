# Fix animated scene s176

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s176" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s176), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s175.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s176.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats land on the voice: the postmark "स्वीकार नहीं" stamps on the parcel by 3.7 s ("स्वीकार नहीं होता" at 2.2 s). The strip "देश के अंदर की postal रोक" arrives at about 4.2 s, and the arrow and "international डाक पर भी" follow with the highlight by 9.1 s. The problem is that s176 is supposed to continue s175 ("s175 holds"), but the whole layout moves at the cut.

1. Keep s175's layout at 0.00: the title at the same y, the parcel at x 200–620 / y 420–760 at the same scale, and the three reason rows at y 380 / 560 / 740. Everything currently jumps about 50 px up and the parcel shrinks. If room is needed for the strip at y 880–980, the rows already end at 880, so nothing needs to move.
2. Keep each reason row's slate cross icon from s175. Don't swap them for red bars at the cut: red is the brand colour, not the signal for wrong, and the change reads as a glitch.
3. Make the postmark's centre word readable. Set "स्वीकार नहीं" to at least 44 px bold slate #4b4f58, and widen the centre band of the round-postmark (scale the postmark to r 120) so the word fits without shrinking. It is now about 30 px inside the ring.
4. Start the strip at 4.6 s on "देश", not at 4.22 s, so it doesn't appear before the voice reaches it.

The scene lasts 9.14 s: every time in it is between 0 and 9.14.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s176.html`: one `<section class="vs-scene" id="s176" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
