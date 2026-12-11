# Fix animated scene s050

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s050" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s050), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s049.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s050.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam and timing work: the "SO" tag comes in at 0.0 on "SO में", then "≤ 2 PA", "सिर्फ Treasurer वाली पाबंदी" and row 5 "MS-12" / "असल duty" each land on their words. The problem is the yellow exemption tag. It is squeezed into the right end of row 4 as three tiny lines (about 26–28 px, under the kit's 32 px minimum for Hindi) and is not readable on a phone. It is also this scene's main new point.
1. Make the exemption tag bigger: widen it to about 360 px (x ≈ 1430–1790) and let it span the heights of rows 4 and 5 (about 190 px tall), at the right end where row 5 has no text. Keep it a soft yellow (#fde9a6) sticky-note with a 1–2° tilt.
2. Set its text at 34–36 px on three lines: "छूट: SO ≤ 2 PA" (amber #8a5d00, bold), "सिर्फ Treasurer", "वाली पाबंदी". Use a line height of 1.3 and give it at least 16 px padding from the tag's edges.
3. Draw the underline under "सिर्फ" at 3.70 s as the storyboard plans (one ink underline, amber, draw 0.4 s). Right now it doesn't show.
4. Keep the tag's text inside the tag's group so the container appears first (0.0) and the words follow (1.10 / 3.70 s) as they do now.

The scene lasts 10.60 s: every time in it is between 0 and 10.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s050.html`: one `<section class="vs-scene" id="s050" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
