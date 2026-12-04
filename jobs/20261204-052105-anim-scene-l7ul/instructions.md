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

The seam with s214 matches, and the four tiles pop on "Refused / Unclaimed / Left / Not known" on time. With s216's "Deceased" they complete the screen-notes list. But from 0 to 9.6 s (on top of the last 4 s of s214), about 80% of the screen is empty canvas. In that time the only new content is two small grey 40 px lines at the top left: a small card in a big empty canvas that a viewer will notice.

1. Let the source lines carry the first 9.6 s. Move #src1 "तय: administrative instructions" to its own row at x 140, y 420, at 52 px, with "administrative instructions" bold ink. Move #src2 "Regulation में list नहीं" to x 140, y 490, at 52 px. Keep their word times (0.8 s and 3.94 s).
2. Move the tile grid down to make room: row 1 at y 560–730 and row 2 at y 770–940, with the same x positions and tile size (300×170). Move s216's #t5 to x 470, y 770 to match.
3. On "screen पर" (≈8.4 s), fade in the five empty tile outlines (white, 3 px ink, no text) at the grid positions. Each word then pops into its tile on its spoken word (9.62, 11.26, 12.58, 13.62, and Deceased in s216). The list then has a visible frame before the words arrive.

The scene lasts 15.18 s: every time in it is between 0 and 15.18.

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
