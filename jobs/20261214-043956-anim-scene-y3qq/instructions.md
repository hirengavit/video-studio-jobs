# Fix animated scene s084

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s084" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s084), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s083.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s084.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The "Gujarat" chip never appears. At 0.2 s the frame shows only the s083 layout, and by 2.5 s the shot has already cut, so "जैसे Gujarat की" (0–1.9 s) has nothing on screen. Add the chip "Gujarat" with a grey "?" at the right of the sand strip (about x 1500, y 880, 48 px) and `pop` it at 0.32; give it a slate `strike` or `pulse` at 1.0 so it reads as "not set by LBT".
2. Seam: s083 ends with the red underline under "उदाहरण", but s084's first frame has lost it. Keep the underline on for shot A (0–1.67).
3. The direction diagram is small and pushed into the upper middle (HO/SO icons about 220 px, bag about 0.8), with wide empty sides. Scale the HO and SO icons up about 1.4x and the bag to 1.1. Centre the arrow between the two offices and set the bag on it, so the diagram fills y 200–1000.
4. The planned push `{on:'#bag', zoom:1.3}` at 6.45 doesn't happen (6.7 s, 9.0 s and 11.2 s all look the same). Add it, eased over about 1.2 s, keeping the white label inside the frame.
5. The white label floats beside the bag, separate from the small tag. Put it in the tag's group, hanging from the tag's string, so it reads as the label on the bag. "HO का नाम" should be at least 48 px bold once the push-in lands.

The scene lasts 11.29 s: every time in it is between 0 and 11.29.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s084.html`: one `<section class="vs-scene" id="s084" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
