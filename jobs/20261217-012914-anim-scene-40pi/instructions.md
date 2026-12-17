# Fix animated scene s022

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s022" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s022), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s021.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s022.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s021 is fine. The CPU outline with "CPU" is up at the start, the line about running instructions arrives at 0.8, the slots draw on at 5.8 (on "तीन हिस्से"), "ALU" stamps at 7.4 and "Arithmetic Logic Unit" types on "Arithmetic Logic Unit" (about 7.8–9.6). The still from 0.25 to 6 s is a hold on the line while it is spoken, so it is intended. Problems: the grey line "instructions चलाता, तालमेल रखता" is drawn across the chip's top pins, so pin strokes cut through the words. "Arithmetic Logic Unit" runs edge to edge in the slot, touching both borders. And the Hindi "गणित और तर्क इकाई" is small, light grey.

Fixes:
1. Move "instructions चलाता, तालमेल रखता" off the pins and into the CPU header row inside the outline: right-aligned at about x 1620, y 372 (the same baseline as "CPU"), 48 px, ink #2b2622. Keep its fade at 0.82.
2. Break "Arithmetic Logic Unit" into two centred lines ("Arithmetic Logic" / "Unit") at 44 px, so it stays at least 20 px inside the slot's borders. Type the first line at 9.16 and the second right after.
3. Make the Hindi "गणित और तर्क इकाई" 36 px in supporting #6f6a63 at full opacity (Noto Sans Devanagari), with 1.3× line spacing below the English.
4. Make the three slots taller, extending to about y 790, and the CPU outline's bottom edge to about y 980 (keep the pins outside it). This leaves room for the example chips that s023/s024 add under each slot. Use the same geometry in s023 and s024.

The scene lasts 11.26 s: every time in it is between 0 and 11.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s022.html`: one `<section class="vs-scene" id="s022" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
