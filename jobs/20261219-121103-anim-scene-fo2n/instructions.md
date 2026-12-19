# Fix animated scene s005

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s005" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s005), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s004.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s005.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Seam break at 0.0 s: s004 ends with ink terms "Registration / रजिस्ट्री" and the meaning "जवाबदेह handling" on the right, the AD row with its return-arrow envelope icon, and a white row layout. s005's #base instead opens with red headings "Registration · पंजीकरण" and a different meaning, "भेजने और delivery का रिकॉर्ड", in a re-laid-out card. Rebuild #base as an exact copy of s004's last frame: same row positions (y 300/500/700, 180 tall), the term in English 64px ink with the Hindi beneath ("रजिस्ट्री", "बीमा"), the meanings on the right ("जवाबदेह handling", "पैसे के नुकसान से सुरक्षा", "sender को delivery की ख़बर"), and the #row3-arrow icon.
2. #box4 (customs duty) still shows at 0.2 s and does not clearly leave before the bar arrives. `out` #box4 at 0.2 over 0.3 s, and only then `slide` #comp-bar from 'down' at 0.68 s into x 140–1780, y 860–960, with "Compensation · मुआवज़ा" white 56px on it.
3. Map tile labels are about 24–28px and sit in the top-left corner of mostly empty 180-tall tiles, so they won't read on a phone, and Hindi is under the kit's 32px. In row A (540-wide tiles) set the labels to 44px. Make the number disc 56px, put it at the tile's left and centre the label vertically beside it.
4. Use the same label size, disc size and vertical centring for the empty row B and row C tiles, so that s006 and s007 can fill them at a readable size (row B 36px on two lines, row C 40px).

The scene lasts 12.01 s: every time in it is between 0 and 12.01.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s005.html`: one `<section class="vs-scene" id="s005" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
