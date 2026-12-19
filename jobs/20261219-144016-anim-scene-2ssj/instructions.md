# Fix animated scene s170

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s170" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s170), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s169.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s170.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The ticks land on the right words (row 2 by 1.5 s, row 3 by about 3.2 s, row 4 on "8वें दिन से" at about 6.2 s). The stills in the check notes are the intended reading holds. The problem is that s170 does not continue s169's envelope (the storyboard says "envelope from s169 holds"). It is a redrawn card, so the cut visibly jumps.

1. Rebuild the envelope from s169's exact values. The flap title must read "दोहराव" only (drop the added "RECAP ·"). Keep the seal "4" and the title at the same y as in s169. Keep the row y positions and the left x of the rows as in s169 (rows currently sit about 20 px lower and further left). Use the same round grey check circles, not square boxes. The first frame must equal s169's last frame.
2. Row 1 at 0.00 must look as it ended in s169: ink text, the green tick, and only "₹30" on the yellow band. Don't turn the whole row-1 pill yellow at the cut.
3. Don't fill a whole pill yellow as each row is ticked. Mark a ticked row as s169 did: row text to ink and the tick in green #2e7d4f. Keep the yellow band to the key phrase only, swept on its word: "delivery से पहले" at 1.0 s, "10 दिन" at 2.6 s, "8वें दिन" at 5.4 s. A yellow band on every pill uses the highlight colour as decoration.
4. Drop the pale row-wide fill on the active rows (seen from 0.2 s) so the envelope stays as it was in s169.

The scene lasts 7.50 s: every time in it is between 0 and 7.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s170.html`: one `<section class="vs-scene" id="s170" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
