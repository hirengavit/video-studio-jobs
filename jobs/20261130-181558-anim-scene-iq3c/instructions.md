# Fix animated scene s168

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s168" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s168), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s167.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s168.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s167 matches, and the stethoscope, "दोनों" underline, sum-assured line and struck "अकेले व्यक्ति वाली छूट" each land on their words. The content is too small for the space it has, though. The 36–38 px lines and the 0.45 stethoscope fill barely half of a 520-wide column body (y 430–960) and will be hard to read on a phone, the struck line most of all. (The automatic check called this scene "frozen": it does change, but the changes are so small the motion check missed them, which shows how little of the frame they cover.)

1. Raise #y1 "पति + पत्नी: दोनों की medical जाँच" from 38 to 44 px (still two lines, line height 1.3), and #y2 and #y3 from 36 to 42 px. Use the column's full width (x 150–630, centred at 390).
2. Scale #st1 from 0.45 to 0.6, centred at (390, 510), so the icon carries the column.
3. Spread the body to use the column: #y1 at y 640–700, #y2 at y 800, #y3 at y 900, keeping about 40 px clear of the column's bottom edge (960).
4. #y3 + #yx: put the slate cross just right of the struck text, at x ≈ 590, vertically centred on the line, and keep the strike stroke at 3 px so the struck words stay legible.

The scene lasts 11.20 s: every time in it is between 0 and 11.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s168.html`: one `<section class="vs-scene" id="s168" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
