# Fix animated scene s028

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s028" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s028), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s027.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s028.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

#mem: the cutaway sits small in the left half while the right half is nearly empty. The "CPU" and "RAM" labels overlap the monitor and cabinet edges. The slate cross floats alone in empty space on the right instead of sitting on the dotted RAM→CPU arrow the storyboard asks for. The dotted arrow is tiny inside the cabinet.
#hw: the three "term cards" come out as thin flat red bars (about 170 px tall) high on the screen, with the bottom half empty. "physical हिस्से" is small (about 36 px) and in yellow on red, but the kit keeps yellow for highlights only. These cards carry on through s029 and s030, so the fix has to be the same in all three scenes.

1. #hw: draw the three cards as proper `term-stamp-card`s with one uniform scale (no squash): x 100 / 700 / 1300, each 520 wide, y 260–640. English term Inter Bold 96 px white, centred at y 400. Hindi meaning Devanagari 48 px in cream #fbf7ee at y 480, wrapping inside the card with 1.3 line height. Keep x 100–1820 the same in s029/s030.
2. #mem: scale the cutaway up to 1.25, centred at about x 700, so it fills the left two thirds. Put the "CPU" and "RAM" labels (Inter Bold 56) outside the drawing, with short ink leader lines to #cpu-lit and #ram-lit; no text over the drawing's outlines.
3. #mem: put the slate cross on the dotted RAM→CPU arrow's midpoint (and enlarge the arrow to a 5 px dash). Strike the label at 2.46 and show the cross at the same moment. Move the label "पूरी memory processor में" to 52 px slate, right of the cabinet at y ~500 next to the arrow, so the label, the arrow and the cross read as one wrong idea.

The scene lasts 8.66 s: every time in it is between 0 and 8.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s028.html`: one `<section class="vs-scene" id="s028" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
