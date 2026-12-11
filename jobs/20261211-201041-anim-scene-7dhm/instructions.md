# Fix animated scene s323

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s323" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s323), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s322.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s323.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is exact: all of s322 is on screen at 0 s. The beats land on the voice: the bar at 0.7 s ("अवधि पूरी होने"), "बाकी जाँच" at 2.0 s (voice 1.4–3.0), "खास इजाज़त" at 3.24 s (voice 3.0–4.5) and the green pill at ~5.0 s ("record को बचाए"). The stills are reading holds. The problem is placement: the new items overlap the boxes and read as if they belong to them.

1. The sand bar "अवधि पूरी होने पर भी…" sits across the lower edges of the "office" and "अवधि" boxes, so the containers overlap. The chips "बाकी जाँच" and "खास इजाज़त" sit on the bottom borders of the "Record" and "गिनती की घटना" boxes, so they read as notes about Record and about the counting event. Move all three out of the boxes into the clear centre column between the two register groups:
   - bar centred at x 960, y ≈ 700, shortened to about 520 px so it stays clear of the books;
   - the two chips side by side under it at y ≈ 790 (x ≈ 840 and x ≈ 1080);
   - the green pill below them at y ≈ 900.
2. The text in the bar, the chips and the green pill "record बचा रहता है" is about 34–38 px. Raise all of it to 44 px and grow the chip and pill shapes to fit.
3. The green pill brushes the bottom of the ACG-4 book. After fix 1, give it at least 40 px of clearance from both books.
4. Carry over the larger register books and postmarks from the s322 fix so the seam stays exact, and fit the bar, chips and pill in the gap between the two book groups, never over the boxes.

The scene lasts 7.28 s: every time in it is between 0 and 7.28.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s323.html`: one `<section class="vs-scene" id="s323" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
