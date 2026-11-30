# Fix animated scene s277

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s277" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s277), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s276.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s277.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The order card carries over cleanly from s276. "Sanction सीमाएँ · मंज़ूरी" and "बिना nomination या legal evidence वाले claims" land on their words, and the table appears at 7.30 for "Table screen पर है, तीन rows", with three rows to match the voice. The long stills (2.24–7.23, 9.97–16.2) are read holds on an informational slide, which is intended. Two fixes are needed. One is timing. The other is the table geometry, which must change here so that rows 2 and 3 in s278–s280 have room without a jump at the seams.

1. Re-lay the table: card x 120–1800, y 230–860, red header 60 tall (y 230–290), three rows 190 tall (tops at y 290 / 480 / 670, instead of 170). Use the same geometry in s278, s279 and s280, which keeps the footer at y 880–1000.
2. Move "+ LSG SO" from 12.56 to 13.5 s. The voice says "LSG SO" at 13.5, and the kit rule is that nothing shows before it is said.
3. Move "Postmasters · पोस्टमास्टर" to about 16.0 and keep the Hindi at least 34 px, so it lands on "Postmasters" near the end of the 13.5–18.0 phrase rather than after it.

The scene lasts 18.00 s: every time in it is between 0 and 18.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s277.html`: one `<section class="vs-scene" id="s277" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
