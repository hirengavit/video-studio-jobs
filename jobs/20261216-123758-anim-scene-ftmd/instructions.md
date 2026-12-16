# Fix animated scene s056

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s056" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s056), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s055.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** apartment-building-india (a multi-storey residential apartment building in an Indian city, whole front with its floors clearly visible, daytime). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s056.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Continues s055 exactly. "Floor 2" lands at 0 s and "Floor 3" at about 1 s on "दूसरी और तीसरी मंज़िल", both arrows draw to the one stamp at about 3.7 s, and the caption lands on "अलग नहीं होते". The photo is missing, and per the storyboard nothing replaces it, so that is accepted.

1. The tags "Floor 2" and "Floor 3" are the key labels, but they render at about 34 px in small pills. The storyboard says English terms are 56 px or more. Redraw them at 56 px bold Inter, #9e1b1b on #f3ead6, pill about 230×80, still anchored at #floor-2 and #floor-3 with their short leader lines. Shift the stamp to x ≥ 1200 if the pills need the room.
2. The caption "एक जगह, एक DIGIPIN; पता अलग" (7.62 s) is about 40 px and is squeezed against the corner of the stamp→cell connector at the bottom right. Make it 52 px, centre it across x 1000–1800 at y 950, and route the connector's horizontal leg higher (y ≈ 900) so the line and the caption never touch.
3. The "Floor 2" arrow crosses the existing stamp→cell connector on its way up. Route it to end at the stamp's bottom-left corner on a curve that stays above the connector, so the two red lines don't cross.
4. Remove the small grey "एक जगह · एक DIGIPIN" label above the stamp (about 34 px). It repeats the caption and shows it before the voice says it.

The scene lasts 8.94 s: every time in it is between 0 and 8.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s056.html`: one `<section class="vs-scene" id="s056" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
