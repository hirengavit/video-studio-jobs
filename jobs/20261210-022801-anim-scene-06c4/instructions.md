# Fix animated scene s136

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s136" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s136), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s135.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s136.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The entries are written on their words (0.0 and 1.22), the "खास सावधानी" pill (3.08) follows "खास सावधानी", and the arrow (5.60) and daily report (6.96) land on "HSA की daily report". The beats are right, but the daily report is crammed into the corner of the right panel. It hangs past the panel's bottom edge (y ~1000 vs the panel's 940), and its label "Daily report · HSA" is ~24 px and runs past the panel's right edge.

Fixes:
1. Daily report: with s135's notebook moved left (centre x ~1260), place the `invoice-sheet` at scale 0.7 inside the right panel at x ~1560–1770, y ~560–900, so it stays inside the panel (ends y 940). Put its title "Daily report" at 40 px bold and "HSA" at 36 px on two lines above it (y ~500–545). Right-align both inside x 1780 so nothing crosses the panel edge.
2. The Caveat entries "mis-sent" and "mis-directed" on the notebook pages are ~20 px and unreadable on a phone. Write them at 44 px Caveat in ink, one per page, at the pages' first ruled lines (with the notebook at scale 1.3 from s135 they fit).
3. Move the "खास सावधानी" pill so it doesn't crowd the report: set it at 36 px Noto Sans Devanagari on a soft-yellow pill under the panel heading (x ~1040–1300, y ~480), above the notebook.
4. Put "आधार" (7.98) at 36 px on a soft-yellow tag just below the sheet's header, inside the sheet. Keep the arrow from the notebook's right edge to the sheet's left edge with a short curve, ending at least 10 px before the sheet.

The scene lasts 9.74 s: every time in it is between 0 and 9.74.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s136.html`: one `<section class="vs-scene" id="s136" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
