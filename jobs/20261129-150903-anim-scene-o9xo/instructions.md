# Fix animated scene s129

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s129" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s129), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s128.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s129.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The card carries over cleanly from s128 (cut, same card, same place), and "→ ₹6,167" with its yellow highlight lands on "₹6,167" at 6.7 s. But the voice reads "लगभग ₹6,166.67" from 0.0 s while the line only fades in at 2.40 s. The corpus bar also arrives about 2 s before the word "corpus". On a phone the result lines and the corpus label are small inside a big, mostly empty card.

1. Show "≈ ₹6,166.67" at 0.10 s (`fade` 0.3 s) instead of 2.40 s, so it is on screen while the voice reads it. Keep "→ ₹6,167" `pop` + `highlight` at 6.74 s.
2. Move the corpus bar `grow` and its label "corpus ₹10 lakh" from 9.02 s to 11.0 s, so they land on "इससे corpus" (≈11.3 s). Move "corpus कम नहीं" + the green tick from 11.40 s to 12.3 s ("कम नहीं होता").
3. Make the result lines bigger so they fill the card: "≈ ₹6,166.67" at Georgia 68, "→ ₹6,167" at 72 bold inside the highlight band. Spread the lines over y 420 / 580 / 720 as the storyboard plans, so the lower half of the card is not empty.
4. Make the corpus row bigger. The label "corpus ₹10 lakh" and "corpus कम नहीं" go to at least 40 px (they read at about 32–36 px now). Make the bar 24 px tall and centre the row at y ≈ 860, with even margins to the card's edges.

The scene lasts 13.52 s: every time in it is between 0 and 13.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s129.html`: one `<section class="vs-scene" id="s129" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
