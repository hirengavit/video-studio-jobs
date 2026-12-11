# Fix animated scene s198

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s198" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s198), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s197.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s198.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Continuity from s197 is right (same trap screen). But the new lines are crammed into the existing sand bar at small sizes: "SBCO registers की अपनी अवधि" sits above and touching "सिर्फ इन case papers के", and "ये order ≠ … इजाज़त" runs along the bar's bottom edge. Both are about 40 px. The "हमेशा" postmark is tiny, and the strike on "नष्ट" barely shows while the slate cross sits far right, detached from the word. This scene carries a new rule, so it has to read.
1. Make room: `move` the whole trap stack up at 0.0 s (wrong cards to y ≈ 150–270, green pill to y ≈ 320–390, sand bar to y ≈ 420–490), then put the two new lines in their own sand card below (x 300–1620, y 560–960) instead of inside the old bar.
2. Line 1 "SBCO registers की अपनी अवधि": 52 px, `fade` at 0.0 s in the new card's top half. Stamp a `period-postmark` "हमेशा" at about 180 px across with "हमेशा" ≥ 44 px, directly right of the line at 3.8 s (on "कुछ हमेशा रखे जाते हैं").
3. Line 2 "ये order ≠ दूसरा register नष्ट करने की इजाज़त": 52 px, `fade` at 5.28 s in the card's lower half.
4. At 7.92 s, `strike` "नष्ट" with a 6 px slate line, and place the slate cross (~60 px) directly over or just right of the word "नष्ट", not at the card's far edge.

The scene lasts 10.61 s: every time in it is between 0 and 10.61.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s198.html`: one `<section class="vs-scene" id="s198" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
