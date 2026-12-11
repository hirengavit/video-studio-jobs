# Fix animated scene s322

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s322" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s322), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s321.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s322.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is continuous: the empty boxes carry over. The box words pop on their spoken words (Record 0.0, office 0.76, अवधि 1.56, गिनती की घटना 2.76). ACG-2 slides in on "ACG-2" (4.7 s), "10 साल" stamps at 6.6 s, ACG-4 enters at 8.3 s and "3 साल" stamps at 10.0 s, all in sync. The stills are holds between beats and are fine. The problem is that the two examples, which are the point of the scene, are too small to read on a phone.

1. Register books: the ACG-2 and ACG-4 `register-book`s are about 200×300 px, and their spine and cover labels ("ACG-2", "ACG-4") are about 30 px, which can't be read on a phone. Scale both books to 1.5 (one scale number) and centre each in its half: ACG-2 base at x ≈ 560, ACG-4 base at x ≈ 1360, with the feet resting at y ≈ 1000. Letter the cover labels at 48 px bold.
2. Postmarks: once each stamp settles, "10 साल" and "3 साल" are about 180 px across, with the text crowding the inner ring. Scale each `period-postmark` to 0.9 (about 235 px) and set the field text to 44 px so it sits inside #field. Place each beside its own book's foot (ACG-2's at x ≈ 820, ACG-4's at x ≈ 1620), resting on the same baseline.
3. Box 4: "गिनती की घटना" is set smaller than the other box words so it fits on one line. Break it onto two lines ("गिनती की" / "घटना") at the same size as "Record", "office" and "अवधि".
4. Spacing: the lower half now has a wide empty strip to the right of each book. After fix 1, space the two book + postmark pairs evenly, with roughly equal margins left, centre and right.

The scene lasts 11.26 s: every time in it is between 0 and 11.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s322.html`: one `<section class="vs-scene" id="s322" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
