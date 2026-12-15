# Fix animated scene s016

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s016" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s016), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s015.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s016.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The wipe into the approval card suits the change of topic. Card, header, row lines and source line are there from the first frame. Rows arrive in step with the voice: "Union Cabinet" ~0.8 s, "19 January 2022" on "तारीख़" (2.5–3.2 s), the outlay row on "Outlay" (5.9 s). The source line is correct. Problems:

1. A screen-notes item is missing. The notes give the outlay row as "₹5,785 crore (पूरी अवधि के लिए)", but only "₹5,785 crore" is shown. Add "पूरी अवधि के लिए" beneath the value (Noto Sans Devanagari 40 px, #6f6a63), fading in 0.3 s after the value pops at 7.76 s, like "केंद्रीय मंत्रिमंडल" under "Union Cabinet".
2. The Hindi sub-lines ("मंज़ूरी देने वाला", "तारीख़", "मंज़ूर रकम", "केंद्रीय मंत्रिमंडल") are about 26–28 px, under the kit's 32 px minimum and the storyboard's 40 px. Set every Hindi sub-line to 38–40 px with 1.3 line height. To fit, use a ~70 px header band and 135 px rows (70 + 5 × 135 = 745, inside y 170–940). Keep English labels at 44 px.
3. The values ("19 January 2022", "₹5,785 crore") are about 48 px, but the storyboard asks for Inter 60. Raise them to 60 px and centre them vertically in their rows.

The scene lasts 9.40 s: every time in it is between 0 and 9.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s016.html`: one `<section class="vs-scene" id="s016" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
