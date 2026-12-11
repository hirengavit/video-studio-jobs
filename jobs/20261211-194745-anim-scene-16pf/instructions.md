# Fix animated scene s275

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s275" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s275), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s274.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s275.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is good all the way through: underline on "prosecutions" at 2.98, the "बंद होने के बाद" chip at 4.88, "1 साल" at 6.16, the band to the ID-cards row at 7.50 (on "identification cards"), the validity chip at 11.42, and "18 महीने" at 13.44. All three rows end complete and correct against the screen notes (3 closed cases with their periods). It needs the same readability fixes as s273/s274, so the three scenes cut together.

1. Amber chips "बंद होने के बाद" (row 2) and "validity खत्म होने के बाद" (row 3): the text is about 24 px, under 32 px. Use 34 px Noto Sans Devanagari in 400×96 chips, two lines where needed ("validity खत्म होने" / "के बाद"), the same as row 1.
2. The "1 साल" and "18 महीने" pills: 36 px bold white, about 150×64 (180 wide for "18 महीने"), placed after the chip inside x ≤ 1780.
3. The struck slate chip "reject होते ही नष्ट" carried from s274: put it where the s274 fix moves it, centred in empty row 5 of the record column (x ≈ 660, y ≈ 795, 40 px #4b4f58 on white), not at the frame's bottom edge (y ≈ 1000–1060). It must match s274 exactly at the cut.
4. Row 2 highlight at 0.00 on "छेड़छाड़, गुम": same treatment as the s274 fix (color '#f2b705', opacity 0.55, words turn #8a5d00) so it shows on top of the yellow band.

The scene lasts 15.19 s: every time in it is between 0 and 15.19.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s275.html`: one `<section class="vs-scene" id="s275" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
