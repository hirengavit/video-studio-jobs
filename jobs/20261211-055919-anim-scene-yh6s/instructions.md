# Fix animated scene s306

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s306" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s306), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s305.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s306.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is good: "bag offices का inspection" pops at about 2.4 s on "inspection", "balances का verification" at about 4.4 s on its word, Central Bag Office types at 6.12 s on its words, and D Section is highlighted on its word. The problem is what remains on screen. At 7.78 s the grey CBO card is replaced by the "Postal Directorate" card, but the two rows "bag offices का inspection" and "balances का verification" stay below it in full colour. It now reads as if the Postal Directorate / D Section does the inspection and verification, which is the wrong fact. s307 inherits this layout.

Fixes:
1. Make the two chip rows part of the CBO card group. At 5.88 s turn them to supporting grey together with the card (same 0.4 s tween).
2. At 7.78 s, don't remove only the CBO card. Move the whole CBO group (card + both rows) down and shrink it (scale 0.75, into y 560–800, all grey) below the Postal Directorate card, or fade the card and both rows out together. Nothing CBO-specific may sit directly under the Directorate card in full colour.
3. Give the top tier the same treatment as the other three: a red "Central" pill at the tier's right end, popping at 6.9 s with the Hindi line.

The scene lasts 10.80 s: every time in it is between 0 and 10.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s306.html`: one `<section class="vs-scene" id="s306" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
