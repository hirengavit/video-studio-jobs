# Fix animated scene s201

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s201" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s201), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s200.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s201.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The "BO bag" label sits on the inner leather bag, half over its body, while the nest's outer tag (#outer-tag, the white tag top-right of the outer bag) stays blank. Write "BO bag" inside #outer-tag (Inter bold 44 px, in the nest's group) and remove the floating label from the inner bag. It is the outer bag that is the BO bag.
2. The leather bag's "वज़न" label from s200 goes blank once the bag is inside the nest (#label on the inner bag is empty). Write "वज़न" on the inner bag's label so the weighed cash bag reads as the same bag.
3. The tie-cord at 6.06 can barely be seen (a thin X on the neck). Draw the cord on the outer neck as a 5 px ink line with a small knot, and pulse #outer-tag 0.3 s later. Do this on "बंद करता है" (≈6.0–6.4 s).
4. The Assistant pulse at 3.84 doesn't show on the sheet. Highlight the Sub Account Assistant badge (soft #fde9a6 band behind the name strip, 0.6 s) on "Assistant उसे" (≈3.2–4.9 s), so we can see who closes the bag.
5. Make the "Special carrier से →" chip larger (text 40 px, 520 px wide) at x 140–660. At its current size it reads as a footnote.

The scene lasts 9.94 s: every time in it is between 0 and 9.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s201.html`: one `<section class="vs-scene" id="s201" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
