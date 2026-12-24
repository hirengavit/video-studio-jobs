# Fix animated scene s060

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s060" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s060), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s059.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:nsc-certificate-paper` (and `photo:nsc-certificate-paper-cutout`, its subject cut out): A National Savings Certificate (India Post) paper certificate, the whole certificate visible and readable as an NSC, no holder's personal details legible (India 1953 50R Post Office National Savings Certificate front and back), 1388×1446. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s060.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The heading is there from the first frame, and the four tiles pop on their words: खाता ~1.5 s, savings certificate ~3 s, POSB ~5.1 s, and the yellow-bordered person tile ~8.5 s. The tiles fill the width with even margins and the labels read well. The still stretches between pops are reading holds, as intended.

Fixes:
1. Tile 2, the certificate photo: the cut-out shows as a thin, blurred, unreadable strip above a drawn certificate icon, with a tiny credit ("…1953 · GoI / Commons · Public domain", about 12 px) that no one can read on a phone. Either show the photo properly as a paper cut-out (white border, soft shadow, 1–2° tilt, about h 260 as the storyboard says) with the credit at 22 px or more below it, or remove the photo strip and credit and keep only the drawn certificate icon, enlarged to match the passbook icon in tile 1. Don't show both.
2. Make the tile-2 icon the same size and position as the icons in tiles 1, 3 and 4, so the four tiles line up (icon centred about 120 px below the tile top, labels on one baseline).

The scene lasts 11.68 s: every time in it is between 0 and 11.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s060.html`: one `<section class="vs-scene" id="s060" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
