# Fix animated scene s127

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s127" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s127), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s126.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s127.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s126 is clean. The highlight band on row 3, "office पर money order रोकना", sweeps in at about 0.6–2 s on "किसी office पर service रोकना". The row 1 band comes on "international agreement बंद करना", and the bracket with "दो अलग काम" comes on "दो अलग काम हैं". The idea reads clearly. The check called the scene frozen, but the bands and the bracket are low-motion reveals, so that note is a false alarm. The problems are carry-over and size. Rows 2–3 still have the undersized grey lines (fix them as in s125/s126), and the note "दो अलग काम" is rotated 90° in a 40 px margin at about 28 px, so a phone viewer can't read the scene's key line.

Fixes:
1. Rows 2 and 3: use the same sizes and positions as the fixed s125/s126. Main power lines at 42 px, grey lines at 34 px (Post Office Rules के तहत; खास हालात में, written order से; एक post office या offices के group में), and "collaboration" on the main line of row 2.
2. Bracket note "दो अलग काम": make it 40 px, 'Noto Sans Devanagari', in the highlight-text amber #8a5d00, written horizontally instead of rotated. To make room, move the table from x 120–1800 to x 240–1800 (shift its group by +120 px and shorten the power column, which still fits at 42 px). Draw the bracket at x 220–236 from row 1's mid-height (y 410) to row 3's mid-height (y 810), and put the note in a small pill at x 100–230 centred at about y 610, between the two rows it joins. The bracket still draws at 5.96 s.
3. If the shift is not possible, keep the note rotated but at 40 px minimum, and widen the margin to x 100–170 by moving the table's left edge to x 180.

The scene lasts 9.66 s: every time in it is between 0 and 9.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s127.html`: one `<section class="vs-scene" id="s127" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
