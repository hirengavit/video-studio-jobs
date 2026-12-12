# Fix animated scene s009

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s009" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s009), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s008.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s009.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table is already complete at 0.0 s: all three rows and every in-charge cell are filled, including row 3, which the voice only reaches in s011–s012. Nothing builds on its words, so the scene is frozen for 11 s while the voice reads cells that have been on screen the whole time. (The full table comes over from s008's last frame, so s008 needs the same fix for the seam to agree.)

1. Starting state at 0.0: header row, row 1 "Transit section / पारवहन अनुभाग" and "चलता office, रेल या steamer रास्ता" only. Row 1's in-charge cell, all of row 2 and all of row 3 start empty (opacity 0); keep the empty row stripes so the table frame stays the same.
2. 0.20: `highlight` "चलता" (only if s008 doesn't already end with it). 3.20: `fade` row 1 in-charge "Mail Guard या Mail Agent" (dur 0.4), on "in-charge, Mail Guard या Mail Agent" (narration 1.1–5.4).
3. 5.40: `fade` row 2 term "Transit Mail Office". 7.42: `pop` the red "TMO" pill beside it (that's on the word "TMO"), then `fade` "पारवहन डाक कार्यालय" at 7.90.
4. 9.44: `type` row 2 col 2 "टिकी unit" only. ", मुख्य रूप से बंद थैले" and the row 2 in-charge belong to s010; leave them out here.
5. Make sure the scene's last frame is exactly the state s010 opens on (row 1 full; row 2 term, pill, Hindi and "टिकी unit"; row 3 empty).

The scene lasts 10.86 s: every time in it is between 0 and 10.86.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s009.html`: one `<section class="vs-scene" id="s009" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
