# Fix animated scene s003

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s003" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s003), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s002.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:nsc-certificate-paper` (and `photo:nsc-certificate-paper-cutout`, its subject cut out): A National Savings Certificate (India Post) paper certificate, the whole certificate visible and readable as an NSC, no holder's personal details legible (India 1953 50R Post Office National Savings Certificate front and back) (shown in the scene before; use it where this scene continues that frame), 1388×1446. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s003.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The flow (money in → time → fixed amount out) is right and lands on its words. But it sits as small items in a band y ≈ 260–650, with a large empty gap above the sand strip. The single coin is ~150 px and the three-coin stack is barely bigger than the single coin, so on a phone the "more money out" doesn't read. The kit's first rule is one idea shown big, filling the space under the header.
1. Scale up the flow and centre it vertically in y 200–800: `icon-rupee-coin` (left) to ×1.4 (≈280 px), centred y ≈ 500; the right coin stack to ×1.2 per coin, fanned wider (≈80 px offset between coins) so it reads clearly bigger than the single coin.
2. Move "Depositor" / "जमाकर्ता" down to y ≈ 250/320 and enlarge it to 88 / 52. Move "पैसा जमा" and "scheme में तय रकम" to y ≈ 700 at 56 px so the labels sit under the bigger icons with ~40 px clearance.
3. Lengthen the arrow to x 600–1300 at y ≈ 500 (stroke 5), its label "investment mature होने पर" at 52 px, y ≈ 450. Keep `draw` at 2.80 and `words` at 3.36.
4. Keep the sand strip at y 840–970 and the label at 52. With the bigger flow above it there is no dead band between them (gap ≈ 100 px).

The scene lasts 9.37 s: every time in it is between 0 and 9.37.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s003.html`: one `<section class="vs-scene" id="s003" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
