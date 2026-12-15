# Fix animated scene s368

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s368" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s368), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s367.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s368.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The map line and the HO SOL ID highlight land on their words, and Add, Modify and Inquire pop in on theirs. But at 8.42 s the grey process panel is placed on top of the tree. It covers the SO/SO/BO icons and the bottom of the yellow outline, and it hides the caption "entry: HO + नीचे के offices": overlapping containers, which the craft rules ban. Inside the Maker card, the chips (about 32 px), "user → HO SOL ID" (about 40 px) and the DEL line (about 28 px, Hindi) are all below the 44 px minimum and the kit's 32 px Hindi floor. Recolouring the tree fills the houses with solid #6f6a63, so they become heavy dark blocks instead of fading into the background.

1. Before `#process-panel` fades in at 8.42 s, make room for it. At about 8.1 s, scale `#tree` to about 0.55 and move it to the top of the right half (x 1000–1700, y 250–560), then fade out `#caption`. Place `#process-panel` at x 860–1780, y 600–960 so it touches nothing.
2. `#tree` at 0 s: instead of colouring the fills #6f6a63, use opacity 0.4 (or recolour only the strokes to #6f6a63 and keep the fills cream), so the tree recedes and does not darken.
3. Re-lay the Maker card: "Maker" and its Hindi line at the top (y ≈ 320–400), `#map-line` at 48 px (y ≈ 480), the chips `#add` `#modify` `#inquire` in a 2+1 grid with 44 px text (chips about 240×80, y ≈ 560–760), and `#del-line` at 36 px over two lines at y ≈ 800–870. Widen the card to x 120–760 if needed.
4. `#process-panel` text: 36 px or more, in ink #2b2622 for the first line and supporting grey for the rest, with Hindi line height 1.3. The three lines must fit inside the panel without touching its edge.

The scene lasts 9.18 s: every time in it is between 0 and 9.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s368.html`: one `<section class="vs-scene" id="s368" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
