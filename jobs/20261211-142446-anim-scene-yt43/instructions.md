# Fix animated scene s104

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s104" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s104), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s103.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s104.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s103 matches, and "→ monthly bundle" is highlighted around 2.7 on "एक monthly bundle". The cut to the access card at about 8.0 lands on "File होने के बाद", and "Record Office से बाहर नहीं" comes on its words at about 11.5. That part works. The table beat is wrong, though. From 3.4 to 7.4 the voice says "Mail abstracts, अलग monthly bundles में file होते हैं", but column 3 is never highlighted. Instead, a yellow band lands on "अपने selection-grade" in column 2 (frame 5.2), and that's a phrase the voice never says. The viewer's eye goes to the wrong column. The strike-through-looking underline through "+ date stamp)" from s103 is also still there.

1. At 3.80 (on "Mail abstracts"), sweep a #fde9a6 band behind column 3's "अलग monthly bundles, नाम + महीना" and fade column 2's "→ monthly bundle" band off at the same moment.
2. Remove the yellow highlight on "अपने selection-grade". Bring the selection-grade note in at 2.68 as a plain grey #6f6a63 block (as the storyboard has it), without a highlight, because it's a screen-only note.
3. Remove the leftover underlines under "set का name stamp" and "date stamp)" so no line crosses text (keep the s103 change).
4. Keep the s102 layout (column widths, 36 px body text) so the table matches s102–s103 exactly up to the cut to `#access` at 8.0.

The scene lasts 12.93 s: every time in it is between 0 and 12.93.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s104.html`: one `<section class="vs-scene" id="s104" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
