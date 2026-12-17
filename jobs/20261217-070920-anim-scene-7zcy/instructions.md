# Fix animated scene s363

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s363" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s363), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s362.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s363.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The fade from the takeaways card works. The counter, screen and cursor are there from frame 1, the click at 0.92 fades in "CBS · Finacle · POS", the arrow and underline land on "पूरा नाम", and the frame holds to the end. Two problems a viewer would notice. First, the top Hindi line arrives late: the voice says "हर click के पीछे" at 0.0–1.1, but the line only starts at 2.02. Second, the term-stamp-card that pops at 4.40 sits right on top of the monitor, hiding its top-right corner and part of the screen frame. The result looks like a mistake rather than a planned layout.
1. Stop the term-stamp-card covering the monitor: move the cbs-counter-terminal left to centre (720,640), and put the term-stamp-card at scale 0.6 at (1460,560), to the right of the monitor and clear of it. Check that no part of the card overlaps the monitor or the screen text at the end of the 1.06 push (aim the push at a point between the two, about {on: centre (1000,560), zoom 1.06}).
2. Bring the top line "हर click के पीछे यही शब्द" in with the voice: start its word fade at 0.30 with the words staggered to finish by about 3.0 ("यही शब्द" on "इन्हीं शब्दों", 1.1–3.0), instead of starting at 2.02.
3. Write "शब्द का काम → पूरा नाम" inside the card's cream window as the term-stamp-card intends (ink Devanagari 52 px, arrow in postal red). Right now the words sit straight on a solid red block and the cream window isn't visible. If the window is hidden in the piece, show it (opacity 1) and keep the text in the card's group.
4. Bring the empty top of the frame into use: raise the counter group so the monitor's top sits about 60 px below the Hindi line (y 280). The first frame then reads as one composed picture instead of a small counter low in the frame.

The scene lasts 9.79 s: every time in it is between 0 and 9.79.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s363.html`: one `<section class="vs-scene" id="s363" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
