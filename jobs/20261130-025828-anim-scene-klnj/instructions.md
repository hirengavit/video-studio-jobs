# Fix animated scene s263

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s263" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s263), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s262.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s263.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The timing is right: the heading comes at 0 s, CEPT at 2.0 s with "वो खास ढील बंद" at 2.5 s (spoken at 2–5.5 s), "फिर दोबारा गणना" at 5.5 s, CBS-CPC at 7.5 s, the date line at 8.4 s and HACINT at 12 s (spoken at about 12–14 s). The long holds suit a five-step list that is built across s263–s265. The cut from s262 is right for a new step.
1. The Hindi lines under each step ("वो खास ढील बंद", "पिछले साल की 31 March की तारीख से") are about 26–28 px, under the kit's 32 px Hindi minimum and hard to read on a phone. Set them to 36 px with a 1.3 line height, and the English terms (CEPT, CBS-CPC) to 52 px bold. The 135 px rows have room for both.
2. The words chip "फिर दोबारा गणना" is a pale pill with about 30 px text on the far right of row 1. Make it 40 px text in a pill about 72 px tall, and keep it at x ≈ 1250–1700 so it reads as the next step's lead-in.
3. The heading "काम पूरा होने के बाद" (about 44 px, y 180) nearly touches row 1 at y 230. Set it to 52 px at y 170 and start the rows at y 250, keeping the 150 px row pitch (rows at 250, 400, 550, 700, 850, all inside 1000).

The scene lasts 15.70 s: every time in it is between 0 and 15.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s263.html`: one `<section class="vs-scene" id="s263" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
