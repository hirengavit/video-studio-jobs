# Fix animated scene s031

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s031" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s031), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s030.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:rms-mail-van-railway` (and `photo:rms-mail-van-railway-cutout`, its subject cut out): an Indian Railway Mail Service (RMS) mail van / postal railway coach on a train, side view, the coach clearly visible (Mail Service Coach), 1184×888. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s031.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The book carries over well for the first shot (0–1.9 s), and the "set के दो अर्थ" heading lands on its words. The problem is the right card. It pops at ~1.9 s as a blank white box, alone on screen for 2.5 s (the left card only arrives ~4.4 s), and stays completely empty until the scene ends. The storyboard's `icon-sorting-case` for it is missing. The rail-coach photo also has no caption or credit, unlike the photo in s032.
1. Draw `icon-sorting-case` inside the right card (centre ~x 1400, y 470, scale ~0.9) so the card is never a blank box.
2. Pop the right card, with its icon, at ~4.6, just after the left card at 4.42. The two meanings then arrive together on "Section का set…" and the right card no longer sits alone for 2.5 s. Keep the heading "set के दो अर्थ" alone from 1.9 to 4.4.
3. Add a small grey caption and credit under the rail-coach cut-out, in the same style as s032 (~22 px, #6f6a63), taken from the photo's library entry.
4. Make the photo bigger, closer to the planned x 140–900, y 330–640 (it is about 420 px wide now), so it fills the left card above "Section का set".

The scene lasts 9.56 s: every time in it is between 0 and 9.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s031.html`: one `<section class="vs-scene" id="s031" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
