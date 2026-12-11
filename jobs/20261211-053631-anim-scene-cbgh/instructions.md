# Fix animated scene s232

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s232" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s232), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s231.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s232.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s231 is exact, and the stock/loss row and वसूली row type in on their words. The receipt slips rise as "Token receipts" is said. The problems: the वसूली row crosses the book's spine, the white row boxes spill past the page edge, and the "serial number" label comes late.
1. The row "वसूली: बनाने की लागत + दूसरे खर्च" spans both pages across the centre fold, and the "stock या loss — remark" white box runs past the right page's edge. Keep both rows on the token's page (the same page as the holders after the s231 fix), each inside the page margins. Wrap वसूली to two lines if needed ("वसूली:" / "बनाने की लागत + दूसरे खर्च") at 32 px, and give no row a white background box wider than the page.
2. The arrow from the receipts to the register and the label "serial number क्रम में" appear after 10.2 s, but "serial number के क्रम में" is said at 8.8–10.2 s. Start the arrow `draw` at 8.8 s and the label `fade` at 9.0 s.
3. The label "serial number क्रम में" (under the book) and "Token receipts" (under the slips) are about 22–24 px grey. Make both 34 px. Place "serial number क्रम में" next to the arrow, between the slips and the book (about x900,y960), not under the book's far end.
4. Raise the receipt slips' numbers from about 28 px to 40 px bold, and keep the three slips and the "1 token = 1 page" chip at least 24 px apart after the chip's `move` [0,-120].

The scene lasts 12.72 s: every time in it is between 0 and 12.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s232.html`: one `<section class="vs-scene" id="s232" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
