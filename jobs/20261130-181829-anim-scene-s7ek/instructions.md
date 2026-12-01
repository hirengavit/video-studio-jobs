# Fix animated scene s171

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s171" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s171), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s170.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s171.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s170 is clean. The row 3 sand panel arrives on "civilian" (~3 s), and the yellow strip arrives on "ये service category" (~8.7 s). Every item from the screen notes is on screen: Officers SHAPE-1 · JCOs, NCOs, Other Ranks AYE या समकक्ष · Defence civilians आम medical नियम. Two of them are too small to read on a phone.

Fixes:
1. #v2b "या समकक्ष": it renders tiny and light grey under "AYE". Raise it to 40 px in supporting #6f6a63, weight 600, right-aligned at x 1760, about 52 px below #v2, so it reads as part of the value "AYE या समकक्ष".
2. #o3-rule "आम medical जाँच के नियम": raise it from 38 to 42 px and move it 6 px down so it doesn't crowd "Defence civilians" (44 px). Raise the row 3 stethoscope from 0.3 to 0.4.
3. #note strip text "service category छूट ≠ आम non-medical scheme": raise it from 38 to 42 px. The strip is 80 px tall, so it still fits.
4. The underline at 12.56: the mark under "≠" is only a few pixels wide and nearly invisible. Underline the words "≠ आम non-medical scheme" instead (`underline`, stroke 4 px, heading red), or `circle` the "≠" at 12.56.

The scene lasts 14.00 s: every time in it is between 0 and 14.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s171.html`: one `<section class="vs-scene" id="s171" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
