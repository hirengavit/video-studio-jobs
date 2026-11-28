# Fix animated scene s215

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s215" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s215), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s214.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s215.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is good. Row 2 "holder का signature या अँगूठे का निशान" builds on its words, the signature slip and the thumb-mark oval land on "signature" and "अँगूठे का निशान", and the tick comes at ~3.7 s. The #docs cut lands on "Closure documents". The chips scheme / खाता / maturity या premature की शर्त pop and tick on their words, and the empty 4th slot is filled at the start of s216 (voice continues "और payment का तरीका"). What needs fixing is carried in from s214: the squashed Authorised officer card, with its Hindi on the card's edge, and the check card that is twice as tall as its two rows.

1. Match s214's fixed #checks layout exactly at 0.00 s: stamp-term-card at scale 0.75 (570x285) with "Authorised officer" / "अधिकृत अधिकारी" clear of the edges, and a check card sized for two rows (x 780–1790, about 360 tall), in the same positions s214 ends with.
2. Put the signature slip (scale 0.8) and the thumb-mark oval directly under the stamp card, with the slip's top 30 px below the card and level with check row 2. Then the evidence reads beside the row it belongs to rather than floating in empty space.
3. Row 2 "holder का signature या अँगूठे का निशान" wraps, and its second line crowds the row's bottom edge. Make row 2 170 px tall (or the text 46 px) so both lines keep at least 16 px from the edge.

The scene lasts 10.21 s: every time in it is between 0 and 10.21.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s215.html`: one `<section class="vs-scene" id="s215" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
