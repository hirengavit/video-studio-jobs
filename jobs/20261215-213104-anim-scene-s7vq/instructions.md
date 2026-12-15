# Fix animated scene s102

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s102" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s102), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s101.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s102.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam from s101 matches. Rows 4 and 5 build and tick on their words ("Chennai" is added at ~3.5 s, the Visa pill at 6 s), and the postmark lands on "पहला postal ATM". There are two problems. The Hindi and pill text are too small, as in s100–s101. The "FIRST ATM" postmark is small and sits half over the envelope's right edge and flap line, with its lettering running out through the ring.
1. Postmark: scale it from 0.8 to 1.1 and move it clear of the envelope edge and the flap's diagonal line (centre about x 1560, y 330, so the ring sits inside x 1395–1725). Write "FIRST ATM" at 30 px Inter Bold red, centred, so it fits inside the inner ring (r 110 × 1.1) with a margin; nothing may cross the ring.
2. Row Hindi lines (all five, e.g. "सीपीसी · सीपीआरसी", "ईएमवी"): raise them from ~24 px to 34 px, line-height 1.3, the same as s100.
3. Pill text (all five pills): set it to 38 px bold #8a5d00, pill height 62. In "Circle · Chennai", place "Chennai" right after the dot (gap 14 px) so the pill doesn't read as two words with a hole between them.
4. The envelope's bottom is ~36 px from the frame's bottom edge, and the "ईएमवी" line almost touches its border. Tighten the row pitch from 110 to 104 px, or start row 1 18 px higher, so the last Hindi line keeps 24 px clear of the envelope edge.

The scene lasts 10.32 s: every time in it is between 0 and 10.32.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s102.html`: one `<section class="vs-scene" id="s102" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
