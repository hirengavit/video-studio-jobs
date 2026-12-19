# Fix animated scene s191

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s191" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s191), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s190.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s191.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s190 matches, and B's "+ postage" lands at the start. But chip C, which carries this scene's point ("20 kg पर formula ठीक 130 SDR देता है"), is crammed into the top-right corner of the worked card. "40 + 4.5 × 20" and "= 130 SDR" render at about 20 px, which no one can read on a phone. The cut to #partial at 7.52 and the heading parts on "चोरी" and "damage" are fine. The stills are reading holds.

1. Make chip C a full panel: x 1240–1790, y 330–620, envelope #f3ead6. Put "C" with "20 kg" at 40 px at the top. Put "40 + 4.5 × 20" in Georgia at 48 px at y +110, and "= 130 SDR" as a green pill (text 48 px, height about 68) at y +200. The underline at 4.32 goes under that pill, 3 px ink, rounded.
2. If chip C overlaps the "62.5 SDR" pill at that size, move the 62.5 pill left to x about 860 under the sum lines, or make the sum column narrower. Nothing overlaps, and 62.5 stays readable.
3. #partial heading: keep the gaps between "थोड़ा नुकसान", "· चोरी" and "· damage" even (one 28 px gap each). Right now the first gap is wider than the second.

The scene lasts 10.88 s: every time in it is between 0 and 10.88.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s191.html`: one `<section class="vs-scene" id="s191" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
