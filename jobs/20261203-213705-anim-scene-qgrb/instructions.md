# Fix animated scene s023

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s023" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s023), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s022.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s023.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s022 holds. "sender के लिए" starts at 0.0 on its words, and the highlight on "सबूत" (4.12) lands on "सबूत". The note "दूसरे कागज़ पर मना →" (7.92) lands on "दूसरे कागज़". The check-note stills are reading holds and are intended. The main beat of the scene, the link between the cards, doesn't read:

1. The link line (5.52) and the "जुड़ा काम" chip (6.58) are squeezed into the 120 px gap between the cards. The line is a tiny dash, and the chip (about 120×48 px, text about 24 px) overlaps the left card's edge and touches "Acknowledgement / POD". Draw the link under the cards instead: an ink bracket from x 510, y 870 down to y 885, across to x 1410, and up to y 870 (3 px, round caps), drawn with `draw` at 5.52. Put the chip centred at x 960, y 885: #f3ead6 fill, ink text 38 px "जुड़ा काम", about 260×64. Move the note band to y 930–1000 to make room.
2. If the bracket doesn't fit, keep the chip at the old VS-disc spot (x 960, y 580), but make it a 240×72 pill with a white fill and a 2 px ink outline, text 36 px, sitting above both card edges, and drop the separate line.
3. The note band (x 300–1200) shows its 36 px text left-aligned, with half the band empty. Shrink the band to its text plus 40 px padding, or raise the text to 42 px.

The scene lasts 10.94 s: every time in it is between 0 and 10.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s023.html`: one `<section class="vs-scene" id="s023" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
