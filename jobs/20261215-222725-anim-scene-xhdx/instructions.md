# Fix animated scene s283

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s283" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s283), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s282.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s283.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea reads: the UIDAI photo slides into the CIF screen and gets an "upload" tick, then the specimen signature box is highlighted, the signature writes, and "scan ज़रूरी" pops on "ज़रूरी". The timing matches the voice, and the holds are intended. The trouble is size: the monitor fills only about half the frame, and everything inside it is small text on a phone.

1. Scale the finacle-screen up from 1.2 to about 1.6, still centred at (960, 600), so the monitor spans about x 380–1540. Check that the stand stays above y 1040.
2. Raise the in-screen labels "specimen signature", "upload" (with its tick), "UIDAI" and "CIF" to at least 44 px. They now read at about 30–36 px.
3. "scan ज़रूरी" is the point of the scene, but it is a tiny pill under the signature box. Make the pill about twice as large (text 52 px, bold, highlight fill) and pop it at 8.36 s just below the signature box, inside the screen.
4. For the first 2.3 s the screen is empty apart from the chip bar. Bring in the photo frame's empty outline (a dashed frame) at 0 s, so that at 2.32 s the photo slides into a slot the viewer can already see.

The scene lasts 9.36 s: every time in it is between 0 and 9.36.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s283.html`: one `<section class="vs-scene" id="s283" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
