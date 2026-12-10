# Fix animated scene s233

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s233" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s233), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s232.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s233.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam with s232 is clean (same #stationery layout, cut). Timing is right: "हर set की मात्रा तय" lights on the sheet at 1.28 as it is said, the Mail office panel rises on "Mail office में" (2.7), HSA pops on "HSA", and the stills (1.48–2.71, 3.45–7.4) are reading holds for words that are still being spoken, so they're intended. The problem is the text size. The panel lines are around 26–28 px, below the kit's 32 px minimum for Hindi, and the panel's lower half stays empty white.

Fixes:
1. Mail office panel (x 760–1260, y 420–960): set "दिन का काम शुरू होने पर" to 36 px (line-height 1.3) in ink #2b2622, not grey, so it reads on a phone; set the "HSA" pill text to 40 px bold and the "सिर्फ उस दिन की ज़रूरत" band text to 36 px. Spread the three lines down the panel (y ≈ 560, 650, 740), leaving room at y ≈ 830 for s234's padlock line.
2. "हर set की मात्रा तय" band on the rate-list sheet: raise it to 36 px (two lines, line-height 1.3), and widen the band to the sheet's full inner width so the matras don't touch its edge.
3. Keep the same positions in s234 so the cut stays seamless (s234 has the matching fix).

The scene lasts 8.68 s: every time in it is between 0 and 8.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s233.html`: one `<section class="vs-scene" id="s233" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
