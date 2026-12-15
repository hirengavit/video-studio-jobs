# Fix animated scene s226

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s226" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s226), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s225.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s226.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The envelope's flap takes the top ~45% of the card, so all five rows get squeezed into the bottom half. Later rows (s228–s230) end up cramped against the bottom edge and the pills shrink below phone size. This scene sets the layout, so fix it here and then copy it to s227–s230.
1. Make the flap shallow: flap tip (the red seal) at y ≈ 330 instead of ≈ 468, with the flap title "RECAP · दोहराव" at y ≈ 250, size 44. Keep the envelope at x 210–1710, y 200–1020.
2. Set fixed row baselines from y 400 with a 120 px pitch: row 1 y 400, row 2 y 520, row 3 y 640 (its second pill line "day-end > ₹2,00,000 → POSA" at y 710), row 4 y 820, row 5 y 940. Every row must sit inside the envelope with ≥ 60 px to its bottom edge. Draw the five guide lines at these baselines, not the current four.
3. Terms: 44 px bold at x 300. Every pill: 40 px bold text, 60 px tall, starting at x 760 with a 20 px gap. Never shrink a pill's text to fit, and don't size one pill smaller (GETCIF DDMMYYYY is currently about half size in s227); give a long pill its own line instead.
4. Ticks at x 1620, 44 px, on each row's baseline.

The scene lasts 11.10 s: every time in it is between 0 and 11.10.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s226.html`: one `<section class="vs-scene" id="s226" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
