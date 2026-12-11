# Fix animated scene s099

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s099" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s099), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s098.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s099.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
A good new picture: the MS-83 stamp on top and the Set vs Speed Post Centre compare cards, with Supervisor and "Manager, Speed Post" fading on their words (shown by 4.7 s and 8.9 s). The fresh layout after a cut is fine (Continues: no). The problem is size: the Hindi lines under every term (प्रधान छँटाई सहायक, अभिलेख अधिकारी, अधीक्षक, पर्यवेक्षक, प्रबंधक, स्पीड पोस्ट) and the header Hindi (कार्य दल, स्पीड पोस्ट केंद्र) are about 20–24 px. The kit says never under 32 px. The English terms (~40 px) are also small for cards this big.
1. Raise every Hindi sub-line in both cards and both header bands to at least 32 px (line height 1.3), in ink or supporting grey #6f6a63 at full opacity.
2. Raise the English role names to about 48 px. Space the Set card's three rows over the card's full height (y 520–940) instead of bunching them in its top half.
3. In the right card, place "Supervisor" at the same y as "Head Sorting Assistant" and "Manager, Speed Post" at the same y as "Record Officer", so the two routes line up row by row.
4. Make the "यही form" pill bigger (text ≥ 36 px). It pops on "यही form" at 1.8 s and is the scene's point.

The scene lasts 11.22 s: every time in it is between 0 and 11.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s099.html`: one `<section class="vs-scene" id="s099" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
