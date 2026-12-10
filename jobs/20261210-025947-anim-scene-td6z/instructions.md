# Fix animated scene s235

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s235" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s235), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s234.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s235.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s234 is clean, and the cut to #spare at 4.30 on "Trip की ज़रूरत" is well placed. "बचा stock" (6.4) and the spare bag with its arrow (7.6) land on their words, and the stills are reading holds, so they're intended. Two problems:
- At about 1.06 the Section sets panel's content (Record Officer, "हर महीने की 1 तारीख", "एक महीने की stationery") is wiped and replaced by the register. The last line was on screen for only about 1.6 s, under the kit's 3 s minimum, and the change happens mid-thought.
- The #spare layout uses only the left two-thirds of the frame.

Fixes:
1. Keep the Section panel's content until 2.4 s (the voice says "stationery register में" from 0.0 to 2.8). Then fade it out over 0.3 s and pop the register at 2.5, so "एक महीने की stationery" holds about 3 s. Alternatively, keep the three lines faded to supporting grey #6f6a63 and put the register (scale 0.35) below them.
2. "HSA · receipt" tag at 3.1: set it to 36 px on the register's own group so it moves with it; set the "Stationery register" heading to 36 px bold.
3. #spare: scale the heap card to about 520×420 at x 160–680 and the spare bag to 1.25 at x 960–1360, so the pair fills the width; s236 adds the right-hand column (see its fix). Keep "बचा stock" / "spare bag" pills at 40 px.
4. Make the "Trip की ज़रूरत के बाद" heading match the "Stationery · लेखन-सामग्री" heading style in the same Part (no extra yellow bar before it), or keep the bar consistently on both.

The scene lasts 9.40 s: every time in it is between 0 and 9.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s235.html`: one `<section class="vs-scene" id="s235" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
