# Fix animated scene s207

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s207" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s207), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s206.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s207.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is good: label 2 "छोड़ने से पहले" fades in and is highlighted on "दूसरी, छोड़ने से पहले". The six TMO tasks in three groups are complete and correct when checked against the screen notes (3 groups × 2 = 6, every word present). Two problems a viewer will see:
- After the cut at 3.24 s the screen is only the header "TMO छोड़ने से पहले · 6 काम" on empty cream for about 3.7 s (the 5.2 s frame is almost blank) while the voice says "छह काम, screen पर". The columns arrive only at 6.9 s.
- The item text in the columns is small (about 38–40 px). Each column's lower 40% is empty under its two items, so the six items read like fine print on a phone.

Fixes:
1. Bring the three columns with their pills and items in at 4.3 s, on "छह काम" (stagger 0.15), instead of 6.9 s, so the header never stands alone on an empty screen.
2. Raise the item text from 42 px to 50 px (Hindi line height about 1.35). Place item 1 at y ≈ 400 and item 2 at y ≈ 560 in each column, so the items fill the upper part of the columns. Keep column 1's items above y 780 so s208's term card at y 840–980 still fits.
3. Make the group `pulse` on "सामान" (8.9 s) and "सुरक्षा" (10.42 s) visible: pulse each pill to scale 1.08 and back over 0.4 s, and give the spoken group's two items a soft `highlight` (#fde9a6) band that holds until the next group is named. As it renders now, the pulses barely register (the motion strip is near flat after 7.5 s).

The scene lasts 12.96 s: every time in it is between 0 and 12.96.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s207.html`: one `<section class="vs-scene" id="s207" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
