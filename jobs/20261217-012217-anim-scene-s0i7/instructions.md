# Fix animated scene s016

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s016" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s016), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s015.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s016.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s015's last frame, and the beats land on their words. Meaning line 1 leaves and three ₹ slips pop at about 1.1 s ("हर लेनदेन की रकम", spoken about 1.4–2.9 s). Line 2 leaves at about 4 s, the report sheet pops at about 5.9 s ("office की total receipts की report"), "process" is highlighted at about 9.3 s and card 2 pulses at about 10.9 s. The "still" stretches in the automatic check are reading holds, which is intended.

Problems: the example pictures are tiny for a phone. The slips are about 130 px each, the report sheet about 320×160, and its "total receipts" label is only about 25 px, unreadable on a phone. They sit in a strip around y 700–850 with the bottom of the frame empty.

These fixes assume the s015 fixes (same card positions) so that the seam still matches.

Fixes:
1. Scale the three ₹ slips about 1.6× (about 200 px tall each, 24 px gaps), centred under the Data card with their tops at y 640. Keep the stagger of 0.2.
2. Redraw the report sheet at about 520×300, centred under the Information card, top y 620. Write "total receipts" on it in Inter Bold 48 ink on the yellow band, with three ink rule lines and a total line under it, all inside the sheet's group.
3. Move both captions ("हर लेनदेन की रकम", "office की total receipts की report") to y 960 in Devanagari 44 ink, so they clear the bigger pictures with even margins.
4. Keep the 9.33 `highlight` on "process" and the 10.88 `pulse` on card 2 exactly as they are.

The scene lasts 12.48 s: every time in it is between 0 and 12.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s016.html`: one `<section class="vs-scene" id="s016" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
