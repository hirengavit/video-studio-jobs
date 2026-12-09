# Fix animated scene s081

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s081" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s081), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s080.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s081.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s080 is clean, the rows arrive on their words (Mail Guards at 0, RMS support officials at ~1.5, Group D at ~4.3, the dashed "?" row at ~6), and the stills are fine because each one holds a row while the voice talks about it. The problems are sizes a phone viewer will notice:

1. Rows 3–5 are thinner and set smaller than rows 1–2. Mail Guards and RMS support officials are about 80 px tall with ~48 px text, while Record Officers and Sorting Assistants are ~120 px with ~56 px text. Give every row the same 110 px height and 56 px Inter semibold, at the storyboard's y 330 / 450 / 570 / 690 / 810. The list card (y 200–960) has room for this.
2. The "Group D / rule में Group D" pill on row 4 is tiny (two lines of about 32 px squeezed into one row). Make it one line, "Group D" in 48 px bold on the yellow pill (#fde9a6, text #8a5d00), and put "rule में Group D" in 44 px supporting grey (#6f6a63) under the row label, or drop the duplicate words: the pill already says Group D.
3. Shrink the metal-token ticks on rows 3–4 so they match rows 1–2 (the same scale at x 1600). Right now they are smaller, which makes those rows look like a second tier.
4. Make the "?" in the dashed row 5 64 px amber (#f2b705 outline, #8a5d00 text) and use `pulse` with scale 1.15 at 7.20 so the "exam में छूट जाता है" beat can be seen. The current pulse barely registers on the motion strip.

The scene lasts 9.06 s: every time in it is between 0 and 9.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s081.html`: one `<section class="vs-scene" id="s081" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
