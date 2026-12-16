# Fix animated scene s052

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s052" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s052), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s051.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s052.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to a new layout is right (new idea), and the lit cell, the stamp 39J-49L-L8T4 and the dotted pin line are consistent with the recurring picture. The tags pop on their words.

1. The name bars' `swap` at 11.72 s is invisible: the new grey bars look the same as the old ones (compare the 10.0 s and 12.5 s frames), so "the name changes" never shows. Make each new bar the "changed" colour: a #fde9a6 band with a #8a5d00 bar of a clearly different length (old 70% width → new 45%). Keep `swap` with stagger 0.1 so the change is plain while the voice says "बदल जाए".
2. The grey strip "ज़मीन का इस्तेमाल, buildings: निर्भर नहीं" (3.8 s) renders at about 34–36 px on a narrow strip. Raise it to 46 px (Noto Sans Devanagari, ink #2b2622 on #f3ead6). It carries the whole sentence from 3.8 to 7.5 s, so it must read.
3. For 8 s the right column holds only the heading, above about 500 px of empty space. Move that strip into the right column: x 1160–1800, y 300–400, two lines at 46 px. Then start the four name tags at y 440, so the column fills on its first fact and the map side stays clean. Keep all four tags and their times.

The scene lasts 12.52 s: every time in it is between 0 and 12.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s052.html`: one `<section class="vs-scene" id="s052" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
