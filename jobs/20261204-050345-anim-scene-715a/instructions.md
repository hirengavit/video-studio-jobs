# Fix animated scene s196

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s196" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s196), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s195.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s196.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The table part is right: row 3 "→ Designation" lands on "पद", so all three Reg. 49 rows and results are on screen as the notes give them. After the cut to #example (2.46 s), everything sits in a small cluster in the top-left corner (envelope about 140 px wide, building about 120 px) and roughly 75% of the frame is empty, so it would not read on a phone. The lettering on the envelope runs over the flap lines.
Fixes:
1. Scale up the #example left column so it fills x 140–900, y 200–1000: `envelope-icon` ×2.4 (not ×1.2) centred at (480,360); `post-office-building` ×1.3 centred at (480,800); the arrow between them runs from y 520 to y 640.
2. Move the address lettering off the flap diagonals by putting it in a small white address label drawn inside the envelope's lower half (about 300×120, at the envelope's lower centre), with "(नाम)" at 44 px and "Superintendent" at 52 px bold. Keep `service-stamp` ×0.8 on the stamp square.
3. Make the heading "OIGS · पद" 52 px bold at y 200, above the envelope (it is now 40 px grey and reads as a caption).
4. Move the grey note "Superintendent: transfer" beside the envelope at x 760, y 360, 44 px, so it sits next to the thing it is about rather than floating in empty space. Keep x ≤ 940 so the right column stays free for s197.

The scene lasts 12.42 s: every time in it is between 0 and 12.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s196.html`: one `<section class="vs-scene" id="s196" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
