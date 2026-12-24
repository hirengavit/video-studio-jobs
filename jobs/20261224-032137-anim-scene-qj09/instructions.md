# Fix animated scene s059

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s059" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s059), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s058.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s059.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s058 works: the two stamp cards shrink into a top row, and the white Georgia document card with its source is exactly what the kit asks for. The three highlight bands land on "पहचानना" (~1.4 s), "verify" (~3.7 s) and "documents" (~7.7 s). The problems are size and the late gist.

Fixes:
1. The "सार (gist)" line fades in at about 8.2 s, only about a second before the cut to s060, so nobody can read it. Build it in three parts, each on its spoken word with its own band: "ग्राहक को पहचानना" with the first highlight (1.42 s), "जानकारी जाँचना" with the second (3.66 s), "documents लेना" with the third (7.70 s). Keep the "सार (gist):" label from 1.42 s.
2. The definition text uses only the left half of the card, and the lower half of the card is empty until the gist arrives. Raise the Georgia text from about 46 px to about 58 px with a 1.35 line height so it fills the card's width, about x 220–1700. Move the source line and the gist down to match, keeping the card at y 340–980.
3. Set the gist at 40 px Noto Sans Devanagari in ink, with at least a 24 px gap below the source rule, so it doesn't crowd the source line.

The scene lasts 9.22 s: every time in it is between 0 and 9.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s059.html`: one `<section class="vs-scene" id="s059" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
