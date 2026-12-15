# Fix animated scene s263

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s263" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s263), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s262.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s263.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Two problems. At the seam, s262's two-line bar and its "1 October 2025 से" pill vanish at 0.0 and come back as a different one-line bar. Then at ~7.4 the table and bar leave, and the frame is empty until the DIGI-DAK card stamps at 8.75. That's about 1.3 s of blank screen while the voice says "आख़िर में DIGI-DAK".

1. Seam: start with s262's last frame exactly: the same bar, the same two lines and the same date postmark/pill. Only `fade` in the new "Speed Post documents और parcels · addressee को ही delivery" line at 1.36 (grow the bar if needed). Don't rewrite the bar at 0.0.
2. The bar's top overlaps the table's bottom edge (its first line sits against the Grievance row). Keep the bar fully below the table, with a ≥16 px gap.
3. Close the blank gap: `stamp` the DIGI-DAK card at ~7.6 (on "DIGI-DAK"), right after the `out` of the table and bar at 7.27, and `pop` the newsletter sheet at ~8.2. Nothing should be empty for more than ~0.3 s.
4. Make the caption "Technology Division · Postal Directorate" ≥44 px (it reads ~36 px). Keep "IT Transformation Newsletter" at 50 px, and centre both under the sheet within the safe area.

The scene lasts 15.43 s: every time in it is between 0 and 15.43.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s263.html`: one `<section class="vs-scene" id="s263" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
