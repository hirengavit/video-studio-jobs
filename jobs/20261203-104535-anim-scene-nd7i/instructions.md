# Fix animated scene s089

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s089" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s089), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s088.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s089.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Physics and seam are fine: s088's last frame (#k1 ticked) matches the first frame, and row 2 builds on its words ("24 / 36 months" at 0.0, the 24 and 36 detail lines while 24 and 36 are said, "फिर forfeited" + tick at 8.1–8.3 on "forfeited"). The "frozen" check note is wrong: things do change, but they are so small the motion check missed them, which is the real problem.

1. Row 2's added detail lines ("24 तक: बिना second commission" / "36 तक: second commission सहित") render at about 22–24 px, below the kit's 32 px Hindi minimum and unreadable on a phone. Set them to 32 px 'Noto Sans Devanagari' with 1.3 line height (two lines ≈ 84 px; the 128 px row holds them).
2. To make room without shrinking anything, widen the envelope to the full usable width, x 140–1780 (flap and title stay centred), and lay every row out in three fixed columns: term + Hindi x 200–760, detail/pill column x 800–1640, tick at x 1700. Put row 2's detail lines at x 800 and move the "फिर forfeited" pill to the right end of that column (x ≈ 1420–1640) so they never touch.
3. Raise the pill text to the planned 34 px (it reads about 28 px now) and keep the pills' height to fit it.
4. Apply the same layout to #k1 so the card doesn't change between s088 and s089 (the same layout carries into s090–s091).

The scene lasts 9.54 s: every time in it is between 0 and 9.54.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s089.html`: one `<section class="vs-scene" id="s089" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
