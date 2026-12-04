# Fix animated scene s044

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s044" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s044), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s043.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-office-front` (and `photo:india-post-office-front-cutout`, its subject cut out): the front of an Indian post office building with its India Post signboard, whole building in view, street side, no identifiable faces (Asansol Head Post Office) (shown in the scene before; use it where this scene continues that frame), 1920×1152. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s044.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. #messenger shot: the icons render far smaller than the storyboard asks. The post office is about 150 px tall and the house about 180 px, against 300 × 300 planned, which leaves the middle of the screen empty and the picture hard to read on a phone. Scale icon-village-post-office so it fills x 120–420, y 480–780. Scale payee-house-icon so it fills x 1480–1800, y 500–800. Lengthen the dashed beat line so it still runs from x 440 and stops short of the house, around x 1250.
2. The messenger person-icon (pop at 10.49) has no label, so a viewer can't tell which figure is the messenger. Add a 44 px ink label "messenger" centred under the icon at y ≈ 790, inside the icon's group, and fade it in at 10.6.
3. Scale the messenger person-icon so it is about two-thirds of the house's height (scale ≈ 1.0 instead of 0.7), standing on the same baseline as the house (y ≈ 800). That way it doesn't look like a child beside a full-size house.
4. Bring the title "खास मामला: messenger" in with the post office at 2.75, not at 4.37, so it lands on "एक खास मामला, messenger" (2.8–4.8) and the screen has a heading from the start of the shot.

The scene lasts 11.63 s: every time in it is between 0 and 11.63.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s044.html`: one `<section class="vs-scene" id="s044" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
