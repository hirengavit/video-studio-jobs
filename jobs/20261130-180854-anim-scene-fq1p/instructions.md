# Fix animated scene s141

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s141" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s141), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s140.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s141.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s140, and the idea reads well. "→ बच्चा max ₹2 लाख" lands green at ~2.7 s (voice "₹2 लाख, क्योंकि" 1.1–4.1 s). Row B "मुख्य PLI policy" and "₹5 लाख" come by ~10.6 s (voice 9.9 s), and "→ बच्चा max ₹3 लाख" at ~13 s on "₹3 लाख" (13.1 s). The "frozen" note only reflects the small size of the row reveals. Two problems remain. The table keeps the inherited 22–24 px "या मुख्य policy / जो कम हो" lines. And the 4.79 s pulse on the PLI "₹3 लाख" cell, which is the link the example depends on ("क्योंकि ये ₹3 लाख से कम है"), can't be seen.

Fixes:
1. Apply the taller-row table from s138 (Maximum y 370–580, 36 px sub-lines without the leading comma, Minimum y 580–680, source y 715). Put the example card at y 780–960 with row A at y 840 and row B at y 910.
2. At 4.79 s make the PLI max cell's link visible: sweep a soft highlight band (#fde9a6) behind "₹3 लाख" in the table, and hold it until 6.5 s. Use a highlight, not a pulse only.
3. Keep every example-row word at 44 px. Leave at least a 40 px gap between the red amount and the green arrow text so "₹5 लाख" and "→ बच्चा max ₹3 लाख" read as two parts.

The scene lasts 13.09 s: every time in it is between 0 and 13.09.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s141.html`: one `<section class="vs-scene" id="s141" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
