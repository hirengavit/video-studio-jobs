# Fix animated scene s160

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s160" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s160), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s159.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s160.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The question heading is up from the first frame, "CEPT" types on the monitor at 2.3, "CBS-Reports Team" lands at about 3.8 and the #what card slides in at about 8.0, before "लेनदेन का प्रकार" is said. The right half of the frame is empty for 8 s while the voice talks about who makes the report, but that's by plan. Two readability problems:

1. Caption "पूरे India की central report": it renders at about 32–34 px in light grey on the envelope panel, so it's hard to read on a phone, and it's the key fact (one central report for all of India). Set it to 40 px in ink #2b2622 at weight 600, or 40 px in #6f6a63 at least, with 20 px gap below "CBS-Reports Team".
2. #what rows: "लेनदेन का प्रकार और रकम" and "customer का नाम और पता" are about 36 px. Set them to 42 px with row lines spaced 90 px apart (5 rows fit in y260–720 inside a card that runs to y860), so the three rows still to come in s161 fit at the same size.
3. #who: the monitor (scale about 1.0) leaves the panel's lower third empty under the captions. Use scale 1.3, as the storyboard asked for 1.2, centred at (440, 470), and move the captions down to y700 and y760.

The scene lasts 12.42 s: every time in it is between 0 and 12.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s160.html`: one `<section class="vs-scene" id="s160" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
