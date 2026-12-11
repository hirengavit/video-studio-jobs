# Fix animated scene s220

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s220" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s220), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s219.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s220.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The hold on the trap, the cut to #next at 2.98 (the "jump") and the three crew cards landing on their names (Mail Agent, Head Mail Guard 9.28, Mail Guard 11.08) are right. Problems:

1. The line the voice reads at 0–2.2 s, "दोनों जाँच होती हैं, अलग-अलग", is the tiny grey (about 28 px) sub-line of the remember bar, and the `highlight` at 2.23 lands on a word you can't read on a phone. Fade it in at 0.0 as a full ink (#2b2622) line, 48 px bold, centred in the bar (bar about 150 px tall), and `highlight` "अलग-अलग" at 2.23, held to the cut.
2. #next from 2.98 to 6.72 shows only the heading and a small Record Officer pill on an empty canvas. Pop the `work-paper-bundle` at 4.0 ("duty period के लिए भी") instead of 6.72, and `draw` the arrow at 6.72 on "work-papers".
3. Scale up the left side so it fills the frame: Record Officer pill about 460×110 with 48 px text, bundle scale 0.7 → 1.0 (centre x 800, y 480), arrow about 120 px long.

The scene lasts 13.14 s: every time in it is between 0 and 13.14.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s220.html`: one `<section class="vs-scene" id="s220" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
