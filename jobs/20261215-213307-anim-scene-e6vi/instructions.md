# Fix animated scene s106

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s106" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s106), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s105.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s106.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The scene opens on an empty white card. For about 3 s (0–3.0) the left card holds nothing, and for 1.2–3.0 s only the pill, while the voice says "NEFT का मालिक और चलाने वाला, Reserve Bank of India" (0–3.7 s). Draw the bank icon at 0.0 (draw 0.6) and type "Reserve Bank of India" from 0.6, so the anchor is there in the first second. Keep the pill "मालिक और चलाने वाला" at 1.22.
2. The right half shows only the "NEFT" heading for the first 4.9 s. Draw the cream track sooner, at 4.2 (right after "Reserve Bank of India" ends), so that the right side starts building before "आधे-आधे घंटे" (5.8 s).
3. The batch boxes pop at 7.42, but "आधे-आधे घंटे के batches" is said at 5.8–8.1 s. Move the boxes and clocks to 5.9 (stagger 0.3) and the caption fade to 7.0, then drop the envelope tokens at 8.1 on "batches में process".
4. The envelope tokens (~60 px) are too small to read as envelopes on a phone. Scale them up to about 90 px wide, two per box, centred in each 260×200 box.

The scene lasts 10.33 s: every time in it is between 0 and 10.33.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s106.html`: one `<section class="vs-scene" id="s106" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
