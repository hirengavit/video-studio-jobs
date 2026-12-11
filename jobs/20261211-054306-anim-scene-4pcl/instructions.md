# Fix animated scene s256

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s256" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s256), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s255.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s256.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The wipe into Part 10 is the right transition, and the list card has all three filing rows from the screen notes, complete and correct, landing on "screen पर" with row 1 highlighted on "Transit". There are four problems. The right panel's heading "Transit section · महीने के अंत में" is on screen from 0.2 s, before the voice reaches it (3.9–5.5 s). The list's sub-lines are about 24 px. The five daily bundles are tiny (about 140 px wide) in one strip across a large empty panel. And the panel itself sits empty for 6 s.

1. Hide the right panel's heading at the start: `fade` "Transit section" in at 3.9 s with the row 1 highlight, and "महीने के अंत में" at 5.5 s, its spoken words.
2. Raise the list card's sub-lines (2 monthly bundles…, रोज़ के bundles…, अलग monthly bundles) to 34 px, with row titles at 44 px. If the rows no longer fit, widen the card to x100–940 rather than shrinking the text.
3. Make the five `work-paper-bundle` pieces bigger: scale 0.7, arranged as a stack of 3 + 2 resting on a drawn shelf line around y760, centred in the panel (x1000–1780), instead of a small floating row at y480. Keep the `pop` stagger 0.15 at 6.32 s, and keep the label "रोज़ के bundles · सभी sets" at 40 px above them.

The scene lasts 8.70 s: every time in it is between 0 and 8.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s256.html`: one `<section class="vs-scene" id="s256" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
