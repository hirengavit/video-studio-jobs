# Fix animated scene s206

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s206" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s206), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s205.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s206.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Row 5 "SO से आया पैसा" (1.86) is squeezed into a thin strip, about 60 px tall with about 36 px text, between row 4 and the wax row. It reads as a mistake. At 1.86 take row 3 (the wax row, already ticked) `out`. Slide row 5 into its slot at full row height (about 150 px), with the term at 46–48 px and the pill "असल मिलने की तारीख़" at 44 px.
2. Row 6 "Account bags + BO bags" (8.32): the text starts on the card's left border, and "bags" runs into the barcode chip below it. Give the text 40 px left padding inside the card. Make the row 170 px tall, with the term on the left and the barcode strip + "red L-series" pill on the right half of the same row, vertically centred, 24 px apart. Nothing overlaps.
3. Row 4 pill "बिना खोले → Head Postmaster": the pill touches "वज़न न मिले" on its left, and its tick touches its right end. Move the pill 32 px right of the term, keep 28 px inner padding, and put the tick 24 px clear of the pill.
4. After rows 3–4 leave at 8.32, `move` row 5 up to the first slot so row 6 sits directly under it. Right now a big empty band is left between them.
5. Make the "red L-series" pill text 40 px (now about 32 px); it is the fact being said at 9.6–12.0.

The scene lasts 13.56 s: every time in it is between 0 and 13.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s206.html`: one `<section class="vs-scene" id="s206" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
