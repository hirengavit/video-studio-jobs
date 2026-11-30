# Fix animated scene s067

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s067" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s067), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s066.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s067.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea reads (from 1 May 2024, Finacle sends the PAN with the full name and DOB), and the fields type on their words. But everything sits in the top half: y ~650–1000 stays empty for the whole 10 s. The "1 MAY 2024 से" postmark is so small that its text renders at ~24–28 px, which puts the Hindi "से" under the kit's 32 px minimum. At scale 0.55 the card's Hindi keyword is also only ~24 px.

1. Enlarge the `round-postmark` to full size (r 110) with its centre at (300, 780). Set "1 MAY" / "2024 से" inside it in Inter Bold 44 px, with the Hindi "से" at 36 px or more. Put "लागू बदलाव" at 60 px, x 450, y 795. This fills the empty lower left and makes the date readable on a phone.
2. Grow the `finacle-screen` from scale 0.8 to 1.0 (x 900–1800, y 220–780) so the right side fills the content area. Set "PAN" in Inter Bold 52 px and "पूरा नाम" and "जन्म तिथि" at 48 px, all left-aligned at the same x inside the field rows. Right now "PAN" is centred while the Hindi fields are left-aligned.
3. Move the order card to scale 0.6 (x 120–960, y 200–540). If the engine allows, re-letter "ऑनलाइन PAN सत्यापन" at 56 px inside the card so it renders at 32 px or more at that scale.
4. Keep the existing timings, which match the voice: postmark 0.74, "लागू बदलाव" 2.58, screen 4.58, fields 5.36 / 7.30 / 8.70.

The scene lasts 9.92 s: every time in it is between 0 and 9.92.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s067.html`: one `<section class="vs-scene" id="s067" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
