# Fix animated scene s172

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s172" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s172), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s171.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s172.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The build follows the voice: the passbook pops (2.1), then the phone with ₹ and the yellow "linked" tag, then the Post Office Savings Account panel (5.4) and the Bank account panel (7.6), with both titles underlined. These are the only two routes, in the right order.

Problems:
(a) For the first 2 s the only thing on screen is the small round postmark top-left, and its text "1 April 2022 से" is about 36 px. That date is the scene's key fact and is spoken first, but it is too small to read on a phone, and the first second is nearly a blank canvas.
(b) The connector from the phone is in two pieces: a short curved arrow ↗ beside the phone, then a separate bracket to the two panels. At 4.0 s it points at nothing, and at 7.7 s stray arrow-tip dots sit by the phone before the bottom panel arrives.

Fixes:
1. Postmark: scale it to 1.5 (about x 120–540, y 160–400) and set "1 April 2022 से" to at least 56 px, bold, in heading red. Stamp it at 0.00 s as planned, so the date is big and readable in the first second.
2. Make the connector one shape: one ink path from the phone's right edge (x ≈ 980, y ≈ 560) to a bracket at x ≈ 1080 that splits to the top panel (y 360) and the bottom panel (y 760). Draw the top branch at 4.86 s with the top panel and the bottom branch at 7.60 s with the bottom panel. Remove the separate small curved arrow ↗.
3. Don't show any arrow tip before the panel it points at has started to slide in (no stray dots at 7.7 s).

The scene lasts 9.70 s: every time in it is between 0 and 9.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s172.html`: one `<section class="vs-scene" id="s172" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
