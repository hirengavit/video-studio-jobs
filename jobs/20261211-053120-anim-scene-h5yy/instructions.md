# Fix animated scene s209

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s209" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s209), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s208.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s209.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Seam: s208 ends with all five checks already written on the card, but s209's first frame blanks lines 2–3 (only numbers 4, 5 left), so text visibly disappears on the cut. Start s209 with all five line texts present exactly as s208 left them, lines 2–5 in the supporting colour #6f6a63; on each spoken word turn the line to ink #2b2622 (`color`, 0.3 s) and `draw` its green tick: line 1 + tick at 0.0/1.4, line 2 at 2.2 (`highlight` "totals" at 4.0 when "totals" is said, tick 5.3), line 3 at 5.6 (tick 9.4). Drop the per-line `fade`-ins.
2. Remove the double space between "2 totals" and "मिलते" (the highlight band leaves a visible gap); the line should read "2 totals मिलते" with normal spacing.
3. Framing: the card fills only the top ~60 % of the area below the header and leaves ~260 px of empty canvas under it. Raise the zoom to {on: '#checks', zoom 1.2} (check the card's edges stay in frame) or open the line spacing to ~100 px so the card fills down to y ≈ 960 with even margins.
4. The 4 and 5 numbers sitting under two blank rows look like missing content; with fix 1 they carry their grey text, so no empty numbered rows remain.

The scene lasts 9.98 s: every time in it is between 0 and 9.98.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s209.html`: one `<section class="vs-scene" id="s209" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
