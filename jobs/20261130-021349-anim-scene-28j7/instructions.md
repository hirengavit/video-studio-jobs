# Fix animated scene s142

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s142" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s142), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s141.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s142.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The new steps screen opens cleanly with "कदम (आगे)" and builds rows 4 to 6 on their words: "Closure value date" at 0 s, row 5 on "रकम जाँचिए" (6.9 s), and "Closure reason" at 10.6 s. Row 4 is overcrowded, though. "बंद field", "नहीं बदलते" and the two-line grey note "System असली तारीख पर / ब्याज खुद गिनता" are packed into a 180 px row. The note is about 30 px, below the kit's 32 px minimum for Hindi, and its second line sits on the row's bottom border. This line is the reason the field isn't changed, and on a phone it can't be read.

Fixes:
1. Row 4: increase the height from y 260–440 to y 260–500, and move the grey note "System असली तारीख पर ब्याज खुद गिनता" onto one line of its own across the row at y 465 (x 200–1400), 40 px, line-height 1.3. Keep at least 14 px clear of the row border.
2. Keep the lock icon with "बंद field" and "नहीं बदलते" on the top line of row 4, next to "Closure value date". Set them in 44 px with a 40 px gap between them, so they read as one phrase.
3. Push rows 5 and 6 down by 60 px to match (row 5 y 520–680, row 6 y 700–860). Then shift row 7 in s143 to y 880–1030, so the rows stay above y 1040 and match in both scenes.

The scene lasts 11.00 s: every time in it is between 0 and 11.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s142.html`: one `<section class="vs-scene" id="s142" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
