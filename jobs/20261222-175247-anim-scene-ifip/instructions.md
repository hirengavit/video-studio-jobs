# Fix animated scene s249

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s249" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s249), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s248.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s249.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table carries over cleanly from s248, and the row 2 band lands with "International parcel" at 1.7 s. But nothing moves from 2.0 s to 10.2 s while the voice reads the three numbers of row 2, which is the densest and smallest cell in the table.

1. Put each part of row 2 on its words. At 2.0 s, `highlight` with `words: '40 SDR प्रति item'` (dur 0.45). At 6.9 s, `highlight` with `words: '4.5 SDR प्रति kg'`. Move the "declared value" underline from about 10.2 s to 9.1 s, where the voice says it (it lands more than a second late now).
2. Make row 2's Limit cell readable. Its two lines are about 26–28 px, smaller than every other cell. Set both lines to at least 32 px (Hindi line height 1.3) and grow the row to fit; there is room, because the 6th body row is empty in this scene. Use the same sizes in s250–s252 so the cuts don't jump.
3. Row 1's band stays full yellow next to row 2's, so two rows look "current". At 1.74 s, fade row 1's band to the soft tint (#fde9a6, about 50 % opacity) or remove it, so that only row 2 is bright, as the storyboard asks.
4. Fix the uneven gaps inside row 2 ("item +  4.5 SDR  प्रति kg"). The text runs that are pulsed separately should sit with normal word spacing.

The scene lasts 10.26 s: every time in it is between 0 and 10.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s249.html`: one `<section class="vs-scene" id="s249" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
