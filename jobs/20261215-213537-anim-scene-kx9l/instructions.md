# Fix animated scene s115

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s115" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s115), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s114.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s115.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The two cards, the title and IPOS0000DOP all work and land on their words: the title and cards at about 4.3 s, the left header at 7.6 s, the code at about 9.6–10.5 s. The problem is the opening. For 0–4.3 s, while the voice says "19 May 2022 के IPPB notice में", the screen shows only a tiny postmark in the top-right corner, about 160 px across. Its lettering "IPPB NOTICE / 19 MAY 2022" spills past the ring and is cut off, at about 25 px. The date the voice is reading can't be read, and the frame is otherwise empty.

1. Make the notice the anchor for 0–4.3 s. Place `order-postmark` big at the centre (scale 1.3, at about 960, 560) and stamp it at 0.0. Its two lines "IPPB NOTICE" / "19 MAY 2022" go in Inter Bold 34 px (≈44 px on screen at 1.3), centred inside the inner ring (r 110) so no letter crosses the ring. At 4.34, as the title and cards arrive, move it to its top-right place (1620, 250, scale 0.7) over 0.6 s.
2. Make the postmark lettering fit at every scale. Shorten the letter spacing, or set both lines to fit about 180 px wide in viewBox units, so "IPPB NOTICE" and "19 MAY 2022" both sit wholly inside the ring at its final top-right size, without touching the cancel lines.
3. Add a readable date line beside the title, so the source stays legible after the postmark shrinks. Put "IPPB notice · 19 May 2022" in 40 px supporting colour, right of "दो अलग IFSC" at y 230 (x about 560), and fade it in at 4.6 s.

The scene lasts 14.24 s: every time in it is between 0 and 14.24.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s115.html`: one `<section class="vs-scene" id="s115" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
