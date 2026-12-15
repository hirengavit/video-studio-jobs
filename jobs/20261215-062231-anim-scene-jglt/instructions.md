# Fix animated scene s136

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s136" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s136), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s135.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s136.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The planned push toward card 3 (zoom 1.25 on #card-3) barely happens: it is about 1.03, so "steps → real work" plays out in a small corner. The new lines replace each other in the same spot. "काम के दौरान practical मदद" disappears, then "जब नया system चलाना शुरू हो" is replaced by the "steps जानना" chip. The green chip "असली काम में सही करना" is about 28 px and runs to the card's edges. The return to zoom 1 snaps in the last frames.

Fixes:
1. At 0.40 s, set `{on: '#card-3', zoom: 1.25}` over about 1.2 s, eased. Check that card 3 (x 1260–1780, y 300–960) stays fully in frame; if not, aim at its centre (1520, 630).
2. Don't replace text; stack it. Keep "काम के दौरान practical मदद", add "जब नया system चलाना शुरू हो" under it (0.40 s), then the "steps जानना" chip (5.20 s), then the arrow and green chip (6.78 s). Grow card 3's height or move its icon and term up rather than cutting lines.
3. Set both chips in Hindi at 40 px with even padding. Make the green chip span card 3's inner width with at least 24 px margin from the card edge.
4. Start the return to zoom 1 at 8.9 s and run it over about 0.9 s (eased), so it finishes before the cut.

The scene lasts 9.95 s: every time in it is between 0 and 9.95.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s136.html`: one `<section class="vs-scene" id="s136" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
