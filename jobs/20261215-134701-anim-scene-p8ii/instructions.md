# Fix animated scene s309

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s309" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s309), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s308.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s309.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Seam and continuity: s308 ends with the red pillar letter box (`letter-box-pillar`) beside "Nanyatha · letter box clearance", but at 0.2 s s309 swaps it for a different red rectangular box with a barcode, and the PMA and 80-minute rows vanish. Keep the same `letter-box-pillar` piece at the same place and scale, and open its #door (move by [-60,0]) to reveal the barcode with the yellow ring, as the storyboard says.
2. Don't delete rows 1–2 at the cut. Keep the PMA row and the 80-minute bar, colour them in the supporting colour at 2.30 s, then slide them up and out to make room as "Dak Karmayogi" arrives, so the layout doesn't jump on the first frame.
3. At 0.2–2.3 s the card is mostly empty, with a small box at top left. Make the letter box and barcode the big element (box ~260 px tall) with "barcode दरवाज़े के अंदर" at ≥ 40 px beside it, and shrink it into its row when the new rows arrive at 2.30 s.
4. The new rows' right-hand text ("e-learning", "→ ESS", "मतलब काम से तय") is small. Set it at ≥ 36 px in ink, and add ≥ 16 px between the rows so the three rows fill the card's lower half evenly.

The scene lasts 10.80 s: every time in it is between 0 and 10.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s309.html`: one `<section class="vs-scene" id="s309" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
