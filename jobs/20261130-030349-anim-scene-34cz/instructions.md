# Fix animated scene s278

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s278" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s278), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s277.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s278.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

₹50,000 pops on its word at 0.0, row 2 enters with "HSG non-Gazetted SO", and ₹1 lakh lands exactly on "₹1 lakh" (7.9). The amounts match the screen notes (36/2020: ₹50,000 · ₹1 lakh). The problem is row 2, which crams three lines into a 170 px row. "गैर-राजपत्रित SO / HO" is about 26 px, under the kit's 32 px Hindi minimum and unreadable on a phone. "Postmasters, या बराबर के अधिकारी" sits on the row's bottom line, and the lines touch each other.

1. Use the table geometry from s277: y 230–860, header 60, rows 190 tall (tops 290 / 480 / 670). Row 2's three lines then fit at a 52 px pitch with about 20 px padding top and bottom.
2. Set "गैर-राजपत्रित SO / HO" to 34 px (grey #6f6a63, Noto Sans Devanagari) directly beneath "HSG non-Gazetted SO / HO" (bold 44), with 1.3× line height.
3. Set "Postmasters, या बराबर के अधिकारी" to 38 px on line 3, with its baseline at least 20 px above the row 2 / row 3 divider. Centre "₹1 lakh" vertically in the new 190 px row.

The scene lasts 9.20 s: every time in it is between 0 and 9.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s278.html`: one `<section class="vs-scene" id="s278" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
