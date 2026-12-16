# Fix animated scene s113

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s113" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s113), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s112.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s113.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s112 is clean (same stamp, same plot), and the caption swap on "Land parcel" at 0.0 and the "तय" highlight both land on their words. Three things a viewer will notice:

1. The mini code stamp at the plot's top-right corner (from 3.64) reads "39J49LL8T4": no hyphens, about 20 px tall, so it can't be read on a phone and it isn't the series' sample code. Letter it "39J-49L-L8T4" in Inter bold at least 44 px, and make the mini stamp about 300×90 (it can overlap the map card's corner), so it matches the `digipin-code-stamp` look used in every other scene.
2. The caption card is crammed. "ज़मीन का एक तय टुकड़ा" sits on the same line as "Land parcel" / "भूखंड", squeezed against the right edge and nearly touching the term's baseline. Put it on its own line below the term pair (48 px, line height 1.3, at least 16 px gap) and grow the caption card down to hold it. The left stamp card has room to grow to the same height.
3. The "DIGIPIN: location" label (from 6.32) is about 30 px and sits on the map card's bottom edge. Raise it to 44 px bold, put it on a white pill inside the map area right under the lit cell, and tie it to the cell with a short ink line, so it clearly names the cell rather than the plot.
4. The lit cell next to the stamp is only about 60 px. Scale it to about 100 px (the grid's cell size) so the "small place" reads next to the big plot.

The scene lasts 8.52 s: every time in it is between 0 and 8.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s113.html`: one `<section class="vs-scene" id="s113" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
