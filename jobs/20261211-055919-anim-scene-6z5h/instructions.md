# Fix animated scene s312

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s312" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s312), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s311.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s312.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The signatures write on both lines (Caveat) during "पूरे signature करते हैं", the sack-bag "असली stock" arrives on its words, and the cut to the reports ladder comes with "Bag-balance reports". The 3.7 s hold on the ladder is fine because s313 builds the arrows. There are problems with the "book = real stock" beat and with continuity. When the sack-bag fades in, the whole right column (Blue airmail tag, No. 001, "1 book") vanishes in the same moment. The bag then sits jammed against the register's right edge. The "=" is only a few pixels tall, half hidden on the book's edge, and the green tick is tiny, so the matching idea is almost invisible. On #reports, the ladder is a new plain drawing labelled only "UBO / DBO / CBO / Central", not the ladder built since s301 (full names, red pills, Hindi lines).

Fixes:
1. At 2.40 s fade out the right column (Blue airmail tag, No. 001, "1 book") over 0.3 s. Then at 2.84 s bring the sack-bag in at x 1520–1780, y 380–760 with "असली stock" under it at 40 px, leaving a gap of at least 100 px from the register.
2. At 4.70 s draw the "=" in that gap as two 6 px ink bars about 90 px wide (centre about x 1480, y 560). Put the green tick (#2e7d4f, about 80 px, 6 px stroke) above the "=", not tucked under the bag.
3. On #reports, label the tiers as in s301–s306: "Unit Bag Office", "District Bag Office", "Circle Bag Office", "Central Bag Office" at 40 px, with the red UBO/DBO/CBO/Central pills at each tier's right end. Keep the ladder in x 160–1260 so the right column stays free for s313's frequencies.

The scene lasts 10.51 s: every time in it is between 0 and 10.51.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s312.html`: one `<section class="vs-scene" id="s312" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
