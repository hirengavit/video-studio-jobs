# Fix animated scene s180

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s180" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s180), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s179.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s180.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

This scene continues s179, but it opens on a different card: a red-bordered panel with a square "5" badge, a Hindi sub-label "बैंडविड्थ", a smaller row 1 and divider lines. s179 ended on the cream envelope with the round stamp "5" and a left-aligned "Bandwidth" title, so the card visibly jumps at the cut. The content and timing are right: "1 Mbps = 1,000 kbps" builds word by word and is ticked, then "Class D, E offices" and "primary 256 kbps" (highlighted) appear and are ticked at ~10.3.

Fixes:
1. Build the scene on the same envelope as s179's #bw shot: same size and position, round stamp "5" centred on the flap, "Bandwidth" title left on the flap in the heading colour, and no "बैंडविड्थ" sub-label. Row 1 "Bandwidth = हर second data की क्षमता" keeps the same bold size, position and tick it had at the end of s179, so frame 0 is identical to s179's last frame.
2. Place rows 2 and 3 below row 1 on that envelope with the same row pitch and type size (bold, about 52 px). Keep the "256 kbps" highlight band and the timings (row 2 at 0.0 with `words`, tick at 3.0; row 3 at 4.6; "primary 256 kbps" at 8.16; tick at 10.26).

The scene lasts 10.84 s: every time in it is between 0 and 10.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s180.html`: one `<section class="vs-scene" id="s180" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
