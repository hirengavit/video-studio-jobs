# Fix animated scene s216

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s216" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s216), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s215.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s216.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The highlight returns to Urgent on "Urgent" (~2), "भारत में मिलने से 2 calendar days" lands with "मिलने से 2 calendar days" (4.0–7.3), and "30 calendar days" writes on "30 calendar days" (7.3–9.6). The push-in and return give the scene its one camera move. Problems: small type, a postmark crowding the series pill, and red used as value text.

1. The subline "भारत में मिलने से" under "2 calendar days" is about 22 px, and the kit requires 32 px or more for Hindi. Set it to 32 px, fill #6f6a63, with its baseline 38 px under the value. The Target row (y 500–620) has room. Also match s213's header and row-label sizes (Hindi 32 px).
2. The source postmark ("India Post · IFS Money Order") is about 120 px with ~16 px lettering, and at the push-in's end (~6.7 s) it rides up against the bottom of the fixed REMITTANCES pill. Move it to x 1560–1760, y 175–265, level with the title, at a scale that gives its text at least 24 px. Aim the push-in at the row with camera [[4.72, {on: '#row-target', zoom: 1.06}], [7.9, {zoom: 1}]], so the title and postmark don't drift into the frame's header.
3. "2 calendar days" and "30 calendar days" are written in postal red #9e1b1b, but red is the kit's colour for headings and cards, and every other cell is ink. Write them in ink #2b2622, bold 40 px. The yellow column band already marks them.
4. Carry over the corrected Urgent Beneficiary and Normal Beneficiary cells from s214 and s215 unchanged, so the table holds still across the seam.

The scene lasts 11.18 s: every time in it is between 0 and 11.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s216.html`: one `<section class="vs-scene" id="s216" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
