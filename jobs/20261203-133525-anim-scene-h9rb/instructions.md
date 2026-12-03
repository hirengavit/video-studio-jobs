# Fix animated scene s119

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s119" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s119), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s118.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s119.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The bar builds on its words. The track and "लौटना" come at 1.16, marker A with "तय घंटा" on "घंटा" (3.70), the green tick and "वापसी यहीं" on "वापसी उसी घंटे पर", and marker B with "24 घंटे" on "24 घंटे की सीमा". The dashed arrow and the struck "टालना" with a slate cross land on "टालने की छूट नहीं देती". The long still is reading holds between beats, which is fine. The labels are the problem: "टालना" (the point of the scene's last beat) is tiny, about 24 px, and is also struck through, so on a phone it reads as a smudge. "24 घंटे" at the right end and "लौटना" at the left are about 32 px grey and easy to miss. The muddy orange highlight block from s118 is still on "24 घंटे".

Fixes:
1. "टालना": set it to 44 px slate #4b4f58, centred above the dashed arrow's midpoint (x 1230, y 870), and keep the `strike` (slate, 4 px) and slate cross. Move the cross to x 1440, y 870, so it sits clear of the word and the arrowhead.
2. Marker B label "24 घंटे": 44 px bold ink, above the tick at x 1700, y 750, matching "तय घंटा" above A. "लौटना" under the left end: 40 px #6f6a63.
3. "वापसी यहीं": raise it to 44 px green #2e7d4f, so the right answer outweighs the rejected "टालना".
4. Carry s118's fix: the "24 घंटे" stamp card shows the yellow #f2b705 underline, not the orange highlight band, from 0.0, so the seam matches.

The scene lasts 12.81 s: every time in it is between 0 and 12.81.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s119.html`: one `<section class="vs-scene" id="s119" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
