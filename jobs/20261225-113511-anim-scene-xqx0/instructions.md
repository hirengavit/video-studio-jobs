# Fix animated scene s188

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s188" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s188), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s187.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s188.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. **The heading changes font on the cut.** "Passbook की entries" is Inter bold at the end of s187 and becomes a narrower Times-like serif here, so it visibly jumps. Copy s187's title exactly: same `font-family` (`Inter, 'Noto Sans Devanagari', sans-serif`), size, weight, x and y.
2. **The key warning is small and crammed.** "बिना authentication → office ज़िम्मेदार नहीं" sits right under "5 Depositor particulars" and reads as part of that entry. Move it into the free band at the bottom of the card, at x 200 with baselines near y 895 and 950, at 44 px bold in slate #4b4f58, with `font-family="'Noto Sans Devanagari', Inter, sans-serif"`. Keep a clear gap of at least 40 px below entry 5.
3. **The camera push drives the title into the fixed header.** At 6.7 s the heading is almost touching "PART 10 · PASSBOOKS". Drop the push and hold `zoom: 1` for the whole scene; that also removes the drift while the viewer is reading, and the return move at the end.
4. **The seal and pen are cramped in the corner.** The postmark's wavy lines run to the card's right edge and the sheet sits almost on its bottom edge. Shift both about 50 px left and 15 px up, keeping them clear of entry 9 and of the note.

The scene lasts 8.63 s: every time in it is between 0 and 8.63.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s188.html`: one `<section class="vs-scene" id="s188" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
