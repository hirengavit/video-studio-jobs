# Fix animated scene s129

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s129" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s129), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s128.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s129.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s128 breaks. s128 ends on the "याद रखें" envelope recap card: big terms with their full names/Hindi beneath, and row 5 "2 Mbps · Circle Heads · Help Desk" with "सर्किल प्रमुख · सहायता डेस्क" beneath it, "2 Mbps" and "Circle Heads" already highlighted. s129 cuts to a different card: a plain envelope with one-line rows, no heading, no Hindi, and the earlier highlights gone. The scene "Continues: s128" with a cut, so the viewer sees the whole card jump.

Fixes:
1. Rebuild s129's first frame as s128's last frame: the same recap-card, with the same "याद रखें" heading flap, row layout, sizes and positions. Rows 1–4 are ticked green, and each row keeps its full-name/Hindi lines ("Multiprotocol Label Switching", "Virtual Private Network over Broadband", "Router HP · Switch Juniper · Modem Team Link", "Technically Not Feasible", "Network Management System", "1 Mbps = 1,000 kbps"). Reuse s128's card markup or state instead of drawing a new envelope.
2. Row 5 starts as it ends in s128: "2 Mbps · Circle Heads · Help Desk" on one line with "सर्किल प्रमुख · सहायता डेस्क" beneath, and "2 Mbps" and "Circle Heads" already in the soft yellow band. At 0.42 s, `highlight` "Help Desk" in that same line. Today it floats in a separate slot after "Circle Heads ·".
3. At 1.36 s, turn row 5's empty ring into the green tick, in the same circle-tick style as rows 1–4 in s128. Hold to the cut.

The scene lasts 2.18 s: every time in it is between 0 and 2.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s129.html`: one `<section class="vs-scene" id="s129" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
