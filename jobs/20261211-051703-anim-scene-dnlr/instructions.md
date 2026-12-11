# Fix animated scene s163

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s163" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s163), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s162.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s163.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Row 5 ("Returned empty bags / Bags → dispatch side") is not a row. It is squeezed into a small box on the right of row 4, overlapping row 4's space. Its text is tiny (about 24–28 px), under the kit's 32 px minimum for Hindi. The English term "Returned empty bags" from the storyboard has been replaced by the Hindi "लौटाए खाली bags". The "dispatch side" highlight is already on in the first frame, though the voice says it at about 3.7 s. The automatic check also found nothing moving at all (frozen), so the fade-in and highlight that were planned don't play.

Fixes:
1. Put row 5 as its own full-width row below row 4 (with the 112 px spacing from s161/s162: y 868–972), laid out like the other rows: English title "Returned empty bags" bold at 44 px, Hindi "लौटाए खाली bags · Bags → dispatch side" beneath at 32 px or more, and a tick circle on the left.
2. Fade row 5 in at 0.0–0.4 s (as planned), so something moves while the voice starts "Record Office को लौटाए खाली bags".
3. Start the "dispatch side" pill without a highlight, and `highlight` it at 3.7 s, on "dispatch side".
4. Draw row 5's green tick at 4.6 s, then hold everything still to the end (1 s or more after the tick).

The scene lasts 5.64 s: every time in it is between 0 and 5.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s163.html`: one `<section class="vs-scene" id="s163" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
