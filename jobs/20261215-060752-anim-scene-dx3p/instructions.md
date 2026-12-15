# Fix animated scene s085

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s085" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s085), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s084.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s085.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Physics/motion: after the 6.72 `move`, the packets stop right on top of the node circles (they overlap nodes 1 and 2 at 8.9 s), so they look stuck and tangled with the path. Change the end positions so each packet rests on the line between nodes (for example `move` by [620,0] for the front pair and [520,0] for the back pair, stagger 0.2), and keep a gap of at least 30 px between packets.
2. Readability: the packets render at only about 90×50 px, and the "L" on each red tag is about 12 px, which can't be read on a phone. Use `data-packet-icon` scale 1.3 (about 234×156) and set the #label text to Inter Bold 36 white, so the label idea is visible.
3. "labels" floats in empty space at the upper right, away from the tags it names. Put it just above the packets' red tags (about 70 px above the line, over the second packet) with a short 3 px ink leader line to one tag, and keep its `fade` at 5.06 with the tag pops.
4. The whole scene sits in a thin band around y 470–540 and leaves most of the screen empty. Scale the bar, path and nodes group by 1.5 about the screen centre so the path runs at about y 560, and move "packets / छोटे हिस्से" (Inter 56 / Noto 40) under the packets accordingly.
5. The packets `pop` at 1.0, while "छोटे हिस्सों में बँटता है" is said from 1.6. Move the bar `out` and the packet pops to 1.50 so the split lands on its words.

The scene lasts 9.46 s: every time in it is between 0 and 9.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s085.html`: one `<section class="vs-scene" id="s085" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
