# Fix animated scene s082

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s082" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s082), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s081.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s082.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Step 3's grey sub line "नाम, जन्म तिथि, gender, पता, PIN, photo, care-of" (screen notes: name, DOB, gender, address, PIN, photo, care-of — 7 items) isn't on screen at 11.6 s and is planned at 12.10 s, only ~1.1 s before the cut to `#cif2` at 13.26 s. That's too short to read seven items. `fade` it in at 10.2 s, right after the step 3 `reveal` (9.56 s), so it holds about 3 s before the cut.
2. The ECMRC chip's Hindi "बदलाव · customer मौजूद" is squeezed into a thin strip at roughly 24–28 px, below the kit's 32 px Hindi floor and unreadable on a phone. Make the chip taller (about 150 px) with "ECMRC" Inter Bold 52 px on top and "बदलाव · customer मौजूद" 40 px under it. Or keep the chip as "ECMRC" only and put the Hindi as a 40 px line to its left, under the search line.
3. The two chips overrun step 2's row: ECCRC touches the row's top edge and ECMRC its bottom. Fit them inside the row (y 545–735) with about 15 px margins and a 12 px gap. Shrink the code to 48 px, but not the Hindi.
4. Keep "बदलाव" and "customer मौजूद" unhighlighted until 4.0 s and 7.06 s. At 3.2 s the yellow band under the ECMRC text is already lit.
5. The `fingerprint-scanner` in step 3 is a tiny icon (scale 0.45). Raise it to scale 0.7 and centre it vertically in the row so it reads as the biometric step.

The scene lasts 14.58 s: every time in it is between 0 and 14.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s082.html`: one `<section class="vs-scene" id="s082" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
