# Fix animated scene s048

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s048" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s048), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s047.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s048.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

It's a cut to a new beat, and the "GSPR Form 12" stamp card lands on "GSPR". The jump at 3.48 is that stamp, which is intended. The Form 12 sheet and the literate person come on "literate", the arrow on "authorise", and "अधिकार की सीमा" on "अधिकार". The first 3.4 s show only the small heading "शारीरिक कमज़ोरी" on an otherwise empty canvas, which makes a weak start. On the right, the literate person is a tiny icon crammed into the top-right corner, with "साक्षर" at about 24 px and the "केवल उदाहरण" caption at about 28 px, which a phone can't read.

1. Literate person: scale the `person-icons` #adult up about 2× and place it at about x 1450–1800, y 380–700, beside the form. Set "Literate" to 44 px Inter bold and "साक्षर" to 36 px beneath it. Move the "अधिकार की सीमा" chip under it at 40 px Hindi (chip about 340×90 px).
2. Re-aim the arrow so it runs from the stamp card's right edge (about x 770, y 560) to the person, not along the top edge of the Form 12 sheet. Draw it on "authorise" (8.31 s) as now.
3. The opening hold, 0–3.4 s: make the heading "शारीरिक कमज़ोरी" 72 px at its final top-centre position from frame 0, so the first frame has a bold anchor instead of a small line on an empty screen. Nothing else arrives before "GSPR".
4. Make the "केवल उदाहरण" caption under the form 32 px so it can be read.

The scene lasts 11.74 s: every time in it is between 0 and 11.74.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s048.html`: one `<section class="vs-scene" id="s048" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
