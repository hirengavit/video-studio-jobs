# Fix animated scene s071

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s071" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s071), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s070.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s071.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The first half is right: CIS slides into the second slot on its words, and "Core Insurance Solution" lights up. After the cut to the table at 4.66 s, the table shows too much too early:

- **It is full before the voice gets there.** McCamish, IBM FileNet and all three "काम" lines appear at once. That includes "PLI and RPLI work" and "Electronic documents…", which s072 and s073 are meant to write on their words.
- **Finacle's cell is the only gap.** It stays empty until 8 s.
- **s072 contradicts this frame.** It opens with McCamish and two of the "काम" lines removed and rewritten in other words, so the table visibly goes backwards at the cut.

1. **Show only what the voice has reached at the cut.** At 4.66 s, show the table card, the red header row and column 1 only (CBS / CIS / ECMS with their grey full names). Remove McCamish, IBM FileNet and every column-3 text from this scene.
2. **Bring in the applications on "screen पर".** At 6.0 s ("तीन applications, screen पर"), type the three application names in column 2 together (Finacle, McCamish, IBM FileNet; Inter 52 bold). Alternatively, type Finacle at 8.04 s as planned and the other two at 6.0 s. Don't leave a lone empty cell.
3. **Light row 1 on CBS.** Turn on the row 1 band (#fde9a6) at 7.8 s on "CBS के लिए Finacle", not before.
4. **Match the end frame to s072's first frame.** It should be the table with column 1, column 2 and row 1 lit, and column 3 empty.

The scene lasts 9.08 s: every time in it is between 0 and 9.08.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s071.html`: one `<section class="vs-scene" id="s071" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
