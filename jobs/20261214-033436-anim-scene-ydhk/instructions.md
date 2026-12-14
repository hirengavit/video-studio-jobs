# Fix animated scene s018

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s018" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s018), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s017.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s018.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The error book is big and clear, and the cut to the route at 7.47 lands well. But there is an empty placeholder and some text is too small.

1. The "Cash office head" `role-badge` shows an empty white name strip, with the name printed below it. Write "Cash office head" (Inter bold 40) inside the #name strip and "नकदी कार्यालय प्रमुख" (38 px) under it, then drop the separate caption, so no blank white box is left on screen.
2. The book's spine label (the tall white panel) stays blank for the whole scene. Write "Error Book" vertically on it in Inter bold 40, or hide the empty spine panel.
3. "अलग error book" sits far to the right of the book in pale grey, at about 36 px. Move it directly under the book (centre x of the book, y ≈ 900) in ink #2b2622 at 44 px. Raise the small "रोज़ जाँचकर initial" pill beside the badge to 44 px as well.
4. The camera never moves to "medium on book" at 2.62 as planned. Add a slow push-in `{on: '#book', zoom: 1.15}` over 1.2 s from 2.62, keeping the badge in frame.
5. In #route, the office signs "HO" and "SO-A" are about 24 px and "SO · regular नहीं" about 34 px. Write the signs at 44 px bold and the caption at 44 px. Bring the caption in with SO-A at 8.95: the voice says "regular cash office नहीं" at 11.2–13.1, so 11.2 at the latest, not 13.5.

The scene lasts 13.73 s: every time in it is between 0 and 13.73.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s018.html`: one `<section class="vs-scene" id="s018" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
