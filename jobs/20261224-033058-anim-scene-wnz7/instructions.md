# Fix animated scene s093

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s093" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s093), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s092.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s093.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The narration says the table is on screen. All five responses from the screen notes are there and correct, with verdicts matching the notes (accept / do not accept / do not accept / not for an individual NSS account / higher-TDS treatment). The tick lands on "PAN स्वीकार" and the cross on "मिलता", both on time. But the type is small for a full table on a phone, and the active row barely stands out from the grey rows: going from grey to ink is a weak change at this size.

Fixes:
1. The Hindi verdict lines ("स्वीकार", "स्वीकार नहीं", "individual खाते में नहीं", "ज़्यादा TDS वाला नियम") are about 28 px, below the kit's 32 px minimum. Raise them to 34 px, and raise the English row and verdict text from about 38 px to 42 px. Use the empty strip under row 5 (about y 930–1000) by making each row 140 tall from y 250, so the table fills the card.
2. Show the active row clearly. When a row turns to ink (#r1 at 3.48 s, #r2 at 7.38 s), sweep a soft #fde9a6 band behind that row's response cell (highlight, 0.4 s), and remove it when the next row starts. Only one row is highlighted at a time.
3. Make the tick and cross icons #v1 and #v2 bigger, 44 → 56 px, so their pops read as the verdict beat.
4. Row 5's Hindi line should match the voice in s095 ("ऊँचे TDS वाला treatment") rather than "ज़्यादा TDS वाला नियम". Change the text here so it stays the same in s094–s096.

The scene lasts 12.34 s: every time in it is between 0 and 12.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s093.html`: one `<section class="vs-scene" id="s093" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
