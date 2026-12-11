# Fix animated scene s208

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s208" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s208), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s207.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s208.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The flow (time chip → two bundles → HSA pill → five checks) reads, and the five check rows match the script notes (documents पूरे · totals मिलते · Sorting Assistants ने जाँचे · irregularities सामने लाईं · abstracts पर signature). But:
- the first 2.5 s show only a tiny grey chip on an empty page;
- only one arrow is drawn (from Parcel; Registration has none), and at 6.7 the arrows show as stray dots;
- the card fills in all five checks at 8.6, although s209–s210 build them one by one with ticks as they are said.

1. Card at 8.64: `reveal` the checks card with the heading "HSA की पाँच जाँचें" and five empty numbered lines (1–5) only, as the storyboard says. Leave the check texts to s209/s210 so they arrive on their words and don't appear twice.
2. Arrows at 6.64: `draw` two arrows, one from each bundle (Registration at x 500, Parcel at x 900) to the HSA pill at x 1350, so both sets of work-papers visibly go to the HSA; remove the stray dot marks.
3. Opening: make the clock chip "दिन बंद से पहले" the anchor: 44 px (now ~30 px), at the top band (y ≈ 300), so the first second isn't an almost blank page. It stays there while the bundles pop.
4. Bundles: scale 0.6 → 0.75, and the labels "Registration" / "Parcel" to 44 px, keeping the band at y 180–420.

The scene lasts 11.28 s: every time in it is between 0 and 11.28.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s208.html`: one `<section class="vs-scene" id="s208" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
