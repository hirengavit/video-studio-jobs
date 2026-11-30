# Fix animated scene s138

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s138" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s138), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s137.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `compare-table` (Compare table): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: compare-table: two or three columns (re-space the centres), three to five rows, which row gets the outline, the source line; interest rates must name the quarter and the source.

## What to change

The current file is `inputs/current/s138.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to the new table screen is clean ("Continues: no"). The PLI header highlight at 0.78 s, "₹3 लाख" at ~4.2 s (voice "maximum ₹3 लाख" 3.7 s) and "जो कम हो" at ~10 s (voice 9.6 s) are all on their words. The stills (0.98–4.17 s, 4.41–10.54 s) are reading holds. But the scene's key phrase, "या मुख्य policy, जो कम हो", is about 22–24 px and squeezed into the bottom of the Maximum cell, below the kit's 32 px floor for Hindi. Meanwhile the left half below the source (y 700–1000) stays empty for the whole scene.

Fixes:
1. Make the Maximum row taller: y 370–580 instead of 370–520. Inside the PLI cell put "₹3 लाख" at 56 px (y ≈ 430), then "या मुख्य policy" at 36 px (y ≈ 495) and "जो कम हो" at 36 px (y ≈ 545) on separate lines. Drop the stray leading comma, so the line reads "जो कम हो", not ", जो कम हो".
2. Shift the Minimum row to y 580–680. Put the source on one 32 px grey line at y 715 ("Post Office Life Insurance Rules, 2011 (as administrative instructions)"), or keep two lines at y 705/745. This keeps y 770+ free for s140's example card (move that card to y 780–960 and the s142 note to y 990).
3. At 9.78 s the highlight band behind "जो कम हो" must sit fully inside the cell with about 8 px padding. It must not overlap the row border, which happens now because the line is cramped against it.
4. The right facts panel ("ज़रूरी शर्तें") lines are about 28–30 px in a serif-looking Devanagari. Set them to 36 px in 'Noto Sans Devanagari' (the kit font) so they match the s137 panel.

The scene lasts 10.59 s: every time in it is between 0 and 10.59.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s138.html`: one `<section class="vs-scene" id="s138" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
