# Fix animated scene s149

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s149" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s149), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s148.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s149.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats match the words: "Set में 2 या ज़्यादा" on "Set में दो या ज़्यादा", the tiles on "Registration Sorting Assistants", the bottom pill on "बहुत ज़रूरी हो", the letter on "Head of the Circle", and "Senior" with the arrow on "senior assistant … उसके साथियों". The 0–4.2 s stretch with only the heading is fine, because the heading is what the voice says.

The problem is size. The left cluster and its labels are tiny, and the middle of the frame is empty.

1. The tile labels "Registration SA" render at about 18–20 px. Set them to bold 36 px as planned, on two lines ("Registration" / "SA"). Grow each tile to 220×280 (scale about 1.25) and space the three tiles across x 140–900 with 40 px gaps, so the cluster fills the left half instead of a 600 px corner.
2. The Hindi "सर्कल प्रमुख" on the letter is about 24 px. Set it to 34 px, and the "Head of the Circle" strip text to 40 px (white bold) as planned. If it doesn't fit, raise the letter's scale to 1.35 (x 1110–1680).
3. The "Senior" pill is about 26 px text. Set it to 32 px and centre it under tile 1 at its new size.
4. The ink arrow from the letter to the tiles starts at about x 1250 and ends at x 1170, so it runs across empty space. After the tiles are enlarged, aim it from the letter's left edge (about x 1120) to tile 3's right edge (about x 910), at the tiles' mid-height.

The scene lasts 13.46 s: every time in it is between 0 and 13.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s149.html`: one `<section class="vs-scene" id="s149" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
