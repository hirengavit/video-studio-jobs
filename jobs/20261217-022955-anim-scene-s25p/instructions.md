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

1. The "Primary memory" label and "दो मुख्य प्रकार" sit in a thin white bar laid right over the red header row, covering the top of the RAM / ROM header words, and both are tiny (about 20 px). Move the label group above the table (y ≈ 135, between the frame header and the table top, or shift the table down 60 px to make room), with "Primary memory" Inter Bold 44 px in heading red and "दो मुख्य प्रकार" in Noto Sans Devanagari 36 px, supporting grey, beside it. Nothing may touch the RAM/ROM header text.
2. The bracket at 5.88 shows as a short grey dash between the headers, not a bracket over both columns. Draw it as a 3 px heading-red ink-line bracket spanning the full RAM + ROM header width (RAM column left edge to ROM column right edge), 20 px above the table top, ticks pointing down, under the new label.
3. The ROM "Non-volatile" `pulse` at 0.00 does not show; from 0.25 s to 4.7 s nothing moves while the voice explains non-volatile. Make it visible: `highlight` the ROM "Non-volatile" cell with the soft band #fde9a6 and set its text to deep amber #8a5d00 bold, starting at 0.3 s (on "Non-volatile"), held until the zoom-out.
4. Start the zoom-out on "RAM और" (≈ 3.7 s) instead of 4.61, so the table is back at zoom 1 before "primary memory" (5.3 s) and the bracket lands on that word (≈ 5.4 s) rather than 5.88.

The scene lasts 9.69 s: every time in it is between 0 and 9.69.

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
