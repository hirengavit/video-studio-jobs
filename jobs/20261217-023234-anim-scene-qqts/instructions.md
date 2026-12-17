# Fix animated scene s107

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s107" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s107), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s106.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `compare-table` (Compare table): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: compare-table: two or three columns (re-space the centres), three to five rows, which row gets the outline, the source line; interest rates must name the quarter and the source.

## What to change

The current file is `inputs/current/s107.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table is meant to build one row per spoken line (storyboard "rows not yet said are absent"; kit: "Do not show anything before the voice reaches it"). Instead, at about 1.8 s every cell of all three rows pops in at once: row 1's "सभी postal charges" and "छूट", row 2 in full with "छूट नहीं", and row 3 with its air-parcel exception. That happens while the voice has only said "तीन हालात". Every answer is given away before it is taught, and s108–s112 have nothing left to reveal.

Fixes:
1. Remove all row content that isn't said in this scene from the initial state: row 1 col 2 "सभी postal charges" and col 3 "छूट" (they come in s108 at 0.72 and 2.64), all of row 2, and all of row 3 (disc 3, "Postal service parcels", "postage", the air-parcel text). Keep only the table card, the red header row, and the source line beneath.
2. At 1.78, `draw` only the row dividers (empty rows). At 2.52, `pop` disc 1 and the soft-yellow row 1 band. At 3.30, `words` the grey "postal service की letter post". At 5.62, `words` "Designated operators या उनके offices". Nothing else enters.
3. Widen col 3 so the later Hindi fits at 36 px or more (kit: Hindi never under 32 px; the row 3 exception line now renders about 28 px). Use col 1 x 100–900, col 2 x 900–1240, col 3 x 1240–1820, and keep these same x values in s108–s112.

The scene lasts 8.84 s: every time in it is between 0 and 8.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s107.html`: one `<section class="vs-scene" id="s107" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
