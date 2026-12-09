# Fix animated scene s161

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s161" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s161), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s160.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s161.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats land on their words (calendar on "1 तारीख", Record Officer → HSA, "1 महीने की stationery", register + receipt), and the stills (6.4–9.6 s) are holds while the voice speaks. The seam from s160 is clean. The problem is size: the right panel's content is drawn small inside a tall panel, and the labels won't read on a phone.
1. Make the calendar's "1" legible: scale `due-date-calendar` from 0.8 to 1.1 and set the "1" in the day-1 cell to 44 px bold red. Draw #ring-1 at 6 px stroke in highlight #f2b705 so the date reads as "1 तारीख", which it doesn't now.
2. Raise the chip text "Record Officer" and "HSA" to 44 px, growing the chips to fit, and put the row at y 600. The arrow should stay between the chips, with a gap of at least 24 px on each side.
3. "Stationery register" label and "receipt" text: 44 px (they're about 26 px now), with the label in ink #2b2622 and "receipt" in correct #2e7d4f. Scale `record-book` from 0.55 to 0.8 and move it to x 1560, y 820, so the book, label and tick fill the empty lower part of the panel with even margins.
4. Keep "1 महीने की stationery" at 52 px or more (it's the scene's point) and leave at least 40 px between it and the chips above.

The scene lasts 12.80 s: every time in it is between 0 and 12.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s161.html`: one `<section class="vs-scene" id="s161" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
