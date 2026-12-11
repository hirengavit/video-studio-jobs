# Fix animated scene s043

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s043" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s043), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s042.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s043.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The fade in suits the change to the example, and the A → B arrow and the MS-1 book with "Temporary order" match the voice. Two problems. The tile's content is small: the A/B badges, "PA · absent", "दूसरा PA" (~36 px) and the "काम" slot (~30 px) sit in the top half of a tall, mostly empty tile. Badge A is already grey at 0.2 s, before "absent" is said. The layout also leaves no room for s044's lower cards, which then cover this board (see s044).
1. Shorten the Branch tile to x 120–900, y 180–680. Scale the badge row ×1.3 and centre it vertically in the tile. Raise "PA · absent" and "दूसरा PA" to 40 px and the "काम" slot label to 40 px.
2. Start badge A in the same ink/cream as B. Dim it to grey (#4b4f58 outline, 0.5 opacity fill) at 1.90 s, after the "PA · absent" tag pops at 1.30 s on "absent". Today it is dim from the first frame.
3. Re-place the right side so it also ends by y≈680: `register-book` "MS-1" at scale 0.75 (x 1040–1320, y 200–665) with the white "Temporary order" slip on its cover. Put the caption "Postmaster's Order Book" (52 px, red, underlined at 8.36 s) + "पोस्टमास्टर की आदेश पुस्तिका" (36 px) to the right of the book, at x 1380–1800, y 380–480.
4. Keep the stroke-draw of the book at 5.42 s, but shorten it to 0.5 s so the bare outline at 5.7 s doesn't read as a broken frame.

The scene lasts 9.46 s: every time in it is between 0 and 9.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s043.html`: one `<section class="vs-scene" id="s043" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
