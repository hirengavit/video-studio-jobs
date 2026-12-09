# Fix animated scene s013

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s013" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s013), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s012.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s013.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The scene's key fact, "in-charge: Record Officer" (7.97 s), is a thin strip wedged between the term card and the list card, with text around 30 px and the Hindi "अभिलेख अधिकारी" even smaller. Make it a proper red pill about 900×100 under the term card: "Record Officer" in Inter bold 52 white, and "अभिलेख अधिकारी" in pale yellow 40 beside or beneath it. To make room, move the list card down about 70 px (to y 690–1000). Keep it `pop` at 7.97 s with the Hindi `fade` at 8.5 s.
2. The forms, bags and stationery icons (2.72–4.83 s) are about 60 px, with labels about 28 px, which a phone can't read. Scale each icon to about 130 px tall. Put the labels at 40 px, spread the icons evenly across x 160–800 at y 880–990, and raise the building plus "एक ही जगह टिका" by about 60 px so they don't crowd it.
3. The list rows "जाँचना" and "रखना" are about 36 px in thin bands. Raise the row text to 44 px, keeping rows at least 80 px apart (the list card has room once it's moved).
4. The long still from 1.75 to 7.98 s is mostly the small icons popping, which hardly reads as change. After fix 2 the pops will be visible. Also add a soft-yellow `highlight` band on each icon as its word is said (forms 2.72, bags 3.62, stationery 4.83 s).

The scene lasts 10.43 s: every time in it is between 0 and 10.43.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s013.html`: one `<section class="vs-scene" id="s013" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
