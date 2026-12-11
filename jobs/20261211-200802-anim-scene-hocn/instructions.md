# Fix animated scene s318

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s318" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s318), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s317.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s318.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The '#kp4' flow is a good new form, and MS-13 and MS-14 pop on their words. The CPT-3 half is the problem: "CPT-3" is lettered into the top-right corner of the MS-94 card, so it reads as part of MS-94. It has no Hindi line, no tick and no row of its own. The calendar leaf "1" sits on the envelope's right edge, apart from the row it belongs to.

1. Give CPT-3 its own white row below the MS-94 chips (x 260–1660, y≈560–700), with a mini register spine at the left and "CPT-3" in bold #9e1b1b at 48 px. Remove the "CPT-3" text from the MS-94 card. Ink it at 0.0, as the storyboard says.
2. Put the `calendar-leaf` "1" (scale about 0.45) and the "2 copies" chip inside the CPT-3 row, to the right of the name. The leaf pops at 2.42 with a short line "हर महीने" next to it at 34 px, and the chip pops at 4.2. Nothing touches the envelope border.
3. Tick the CPT-3 row in green at 4.6, after "दो copies में", so the recap row ticks as it is said.
4. On '#kp4', MS-13 sits alone in a nearly empty envelope from 7.8 to 10. Show the three flow step boxes as faint grey outlines from the cut at 5.55, and fill each one on its word (MS-13 at 7.83, MS-14 at 10.07), so the envelope isn't mostly empty and the step boxes don't jump in.

The scene lasts 11.21 s: every time in it is between 0 and 11.21.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s318.html`: one `<section class="vs-scene" id="s318" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
