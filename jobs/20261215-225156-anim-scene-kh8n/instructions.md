# Fix animated scene s365

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s365" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s365), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s364.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s365.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s364 is good: the Checker value is written on its word and highlighted. At 4.07 s, though, the cards shrink to about 0.55 while they move up. "HO का SBCO Supervisor" and "Circle CPC Supervisor" drop to about 30 px, and "मेकर/चेकर" to about 18 px. That is below the 44 px minimum and the kit's 32 px floor for Hindi, and the kit also says not to shrink Hindi to make something fit. The grey process lines are an English sentence ("Sanction: official email → … Original by post"), but the kit says everything except postal terms is written in Hindi.

1. `#cards` at 4.07 s: scale to no less than 0.8 (not ≈0.55) and move them up so they sit at y ≈ 150–560, keeping both cards' x spread (about x 220–860 and 1060–1700). The values must stay at 44 px or more and "मेकर/चेकर" at 32 px or more.
2. Fit the bottom band below the cards: `#sanction-title` at y ≈ 610, the `#hpm` → `#dh` boxes at y ≈ 660–800, and `#process-grey` at y ≈ 860–960. Shift each part down only as much as the bigger cards need, and don't shrink any text.
3. Rewrite `#process-grey` in Hindi, keeping the postal terms in English: "मंज़ूरी की copy: official email से SBCO और Circle CPC को" / "मूल copy डाक से". Use 36 px in supporting grey #6f6a63.

The scene lasts 12.17 s: every time in it is between 0 and 12.17.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s365.html`: one `<section class="vs-scene" id="s365" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
