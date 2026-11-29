# Fix animated scene s183

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s183" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s183), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s182.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s183.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The content and timing are right:
- "ब्याज हर साल compound" lands by 1.18.
- "मिलता है maturity पर" comes on "मिलता है" and ticks.
- Maturity / परिपक्वता and "दोनों में" follow.
- "Form-2" stamps at 7.20, with its tick after.

But the board is s181's off-model version. The cut into s184, which uses the correct board, flips the heading, the grid and the tick positions.

1. Redraw the board as in s179:
   - Heading `याद रखने वाली बातें`, red, 52 px, at x 380, y 240 (not "Key Points").
   - Pills `NSC` at x 1180–1330 and `KVP ×2` at x 1350–1540.
   - Cards at TL x 380–924, y 280–620; TR x 996–1540, y 280–620; BL x 380–924, y 660–1000; BR x 996–1540, y 660–1000, with a 40 px gap between rows. The bottom cards now touch the top ones.
2. BL card: set "ब्याज हर साल compound" as the Hindi main line, Inter 700 48 px, then "मिलता है maturity पर" at 40 px.
3. BR card, in this order:
   - "Maturity" at 48 px.
   - "परिपक्वता" on its own line beneath, at 40 px. It is now about 24 px, beside the word.
   - "दोनों में" at 40 px.
   - "Form-2" as an Inter 700 80 px stamp.
4. Tags and ticks:
   - Tags: cream Inter 34 px text, not white mini-pills.
   - Ticks: move each disc to the card's top-right (r 30, #2e7d4f, white 4 px ring). Keep the tick times at 3.79 and 7.50.

The scene lasts 8.56 s: every time in it is between 0 and 8.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s183.html`: one `<section class="vs-scene" id="s183" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
