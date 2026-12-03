# Fix animated scene s214

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s214" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s214), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s213.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s214.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s213, and the pieces of the Beneficiary cell come on their words: the ID card ~2, "details, ID" ~3.3, "और address proof" ~5.6, "लेकर office" ~7.7. ("Frozen" is a false alarm from the check; the writes are small.) The cell's text is broken up and too small, and the screen notes' line "details, ID और address proof लेकर office" doesn't read as one phrase.

1. Lay the Urgent Beneficiary cell out as two left-aligned lines that flow: line 1 "details, ID और" and line 2 "address proof लेकर office", starting at x 590 with baselines about y 800 and y 846. Today "और" floats about 40 px right of "ID" and "लेकर office" is pushed to the far right of line 2. Write each piece as its own <text>, placed flush after the previous one (x = previous end + one space), so the words still arrive on their spoken times (2.96, 6.18, 7.66).
2. Raise the cell text from about 30 px to 36 px (Hindi "और" and "लेकर" at 36 px too, which meets the kit's 32 px minimum). If it doesn't fit beside the ID card, make the row taller (y 740–900) and shrink the table title margin, not the text.
3. The ID-card icon at scale 0.22 (about 25 px) is an unreadable smudge. Use scale 0.35 (about 50 px), vertically centred on the two lines, at x 540.
4. Match s213's corrected header and row-label sizes (Hindi at 32 px), so the table doesn't jump at the seam.

The scene lasts 8.70 s: every time in it is between 0 and 8.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s214.html`: one `<section class="vs-scene" id="s214" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
