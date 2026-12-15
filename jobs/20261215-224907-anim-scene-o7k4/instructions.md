# Fix animated scene s353

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s353" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s353), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s352.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s353.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The order matches the voice: SBCO, then the screen, then "HO SOL ID" (3.8 s), "पिछले दिन की" (5.3 s) and the report name typed from about 5.5 s, finishing as "GL Wise" is said. The still stretch the check found (1.73–9.11 s) is mostly the typing and is fine. The real problem is size: the screen and its fields sit in the top half of the frame, the bottom ~45% is empty, and the field text is only about 32–36 px, which is too small on a phone.

1. Make `#screen` bigger and centre it: scale about 1.15 instead of 0.9, so it spans roughly x 560–1600, y 240–900. Keep `#sbco` on the left, centred on the same height as the screen (y ~470–730), so the whole layout fills the frame.
2. Set the text in `#menu`, `#field-day` and `#report-name` to at least 48 px (Inter Bold for `#report-name`, as the storyboard asks), and make the field rows taller to fit.
3. When the typing ends (~9.1 s), highlight `#report-name` "GL IT 2.0 Report GL Wise" with a soft yellow #fde9a6 band, so the report's name is the thing the viewer remembers before the cut.

The scene lasts 9.16 s: every time in it is between 0 and 9.16.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s353.html`: one `<section class="vs-scene" id="s353" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
