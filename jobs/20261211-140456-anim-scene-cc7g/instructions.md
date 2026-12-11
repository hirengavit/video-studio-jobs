# Fix animated scene s056

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s056" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s056), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s055.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:letters-pigeonhole-rack`: Letters waiting in a pigeon-hole sorting rack at a post office, the slots and envelopes clearly visible, no identifiable faces (BR Mk1 POS W80300 - sorting racks) (shown in the scene before; use it where this scene continues that frame), 1366×910. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s056.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The stamp card "नया Sorting Assistant" is a strong anchor on frame one. The heading lands on "तो काम से पहले" (3.9 s), and "duties" (about 7.1 s) and "guidance book के B orders" (about 8.8 s) arrive on their words. But the pills "temporary" and "permanent" are tiny (about 26–28 px text in 32 px pills), though the voice stresses them. Both panels also sit in the upper part of the frame, leaving the lower third empty.

1. Pills "temporary" and "permanent": make the text 36 px Inter bold, #9e1b1b on white, with pills about 200×60. Stack them below the card's title with 16 px between them, and grow the stamp card to fit. Keep the timings 2.0 s and 3.0 s (the voice says "temporary" at about 2.0 s and "permanent" at about 3.0 s).
2. Enlarge the left stamp card to x 120–620, y 190–900, and start the right list column at x 700, so it runs from 700 to 1800 and the left card plus the list fill the content area with even margins.
3. Item rows: make "duties" and "guidance book के B orders" 44 px. Scale the record-book icon on item 2 to about 80 px tall, resting on the row's baseline at the row's right end (not cut by the row edge). Leave the space below for item 3 in s057.
4. The heading "काम से पहले HSA समझाता है:" is still faint at 3.9 s. Shorten its fade to 0.3 s so it is fully readable by 4.2 s.

The scene lasts 9.34 s: every time in it is between 0 and 9.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s056.html`: one `<section class="vs-scene" id="s056" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
