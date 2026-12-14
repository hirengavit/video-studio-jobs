# Fix animated scene s194

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s194" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s194), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s193.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s194.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats match the voice: Fourth stamp at 0.3 s, "कौन सी service" at 4.6 s, "रकम की सीमा" at 7.6 s, EXAM TRAP at 9.9 s. The hold from 0.7 to 9.6 s is fine, because the labels fade in during it. But the bottom strip is too small to read on a phone:

1. Postmark "Fourth Amendment 2025" at (1040, 890): its second line is about 20 px and runs past the ring, so it can't be read. Use the same bigger circle as the Third postmark (r ≈ 120) and three lines ("Fourth" / "Amendment" / "2025") at 28–30 px, all inside the inner ring.
2. Labels "कौन सी service" and "रकम की सीमा" are about 28 px Hindi, and they sit on the cards' bottom border. Set them to at least 34 px and move them down so they sit 16 px clear of the card edge (y ≈ 800), each centred over its own postmark.
3. Chip "eligible" still overlaps the Third postmark ring (carried from s193). Move it as in s193 (right of the Speed Post line, ≈ x 1640, y 760). Re-aim the green arrow from the Fourth postmark to its new place.
4. "EXAM TRAP" tag (9.56 s): it's small (≈ 36 px wide letters) and sits on the cards' top edge, under the header line. Make it 44 px text in a bigger yellow-triangle tag centred at (960, 150), clear of the card tops, and keep the zoom 1.05 aimed at the right card as planned.

The scene lasts 11.64 s: every time in it is between 0 and 11.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s194.html`: one `<section class="vs-scene" id="s194" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
