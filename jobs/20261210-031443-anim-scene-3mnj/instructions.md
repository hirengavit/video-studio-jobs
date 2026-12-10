# Fix animated scene s290

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s290" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s290), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s289.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `compare-table` (Compare table): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: compare-table: two or three columns (re-space the centres), three to five rows, which row gets the outline, the source line; interest rates must name the quarter and the source.

## What to change

The current file is `inputs/current/s290.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is broken. s289 ends on the "RECORD · रिकॉर्ड | KEEP · कब तक" table (no title, big row text, Order Book row outlined with an empty keep cell). s290 cuts to a differently styled table: a new title "Records कितने समय तक रखें?", a "तालिका 1/2" tag, a different header, much smaller row text, and "3 साल" already filled in. It reads as a jump, not "same table, next moment".

1. Shot A (0–1.22 s): rebuild card 1 with s289's exact geometry and styling: header "RECORD · रिकॉर्ड / KEEP · कब तक", the same row heights and text sizes (≥44 px), and the row 2 amber line. Row 3 keeps the yellow outline. Start row 3's keep cell empty, then count/pop "3 साल" in green at 0.1 s on the word "3 साल".
2. Shot B: give card 2 the same header and row styling as card 1, so it reads as the second page of the same table. Either drop the new title and "तालिका 2/2" tag or add them to s288–s289 as well, so the series stays consistent. Record-column text stays ≥44 px.
3. Card 2's merged keep cell only covers rows 4–5. Stretch it to the full height of rows 4–6 (the storyboard's tall cell, y ≈ 400–980), centring its text, so all three records visibly share it.
4. The keep cell sits alone for 1.2–8.7 s with an empty record column. Bring row 4 "Order Book (Record Office)" in at 6.8 s, on "Record Office की Order" (it lands late, at about 8.5 s now), and keep row 5 on "nominal" (≈10.0 s).

The scene lasts 11.00 s: every time in it is between 0 and 11.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s290.html`: one `<section class="vs-scene" id="s290" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
