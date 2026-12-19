# Fix animated scene s013

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s013" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s013), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s012.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s013.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

From 0 to 4.7 s the only thing on the screen is a small chip row ("Export · Customs · Import", about 36 px) at the very top, and the frame below it is empty cream while the voice says "customs, export पर भी है और import पर भी". The first beat reads as a near-blank screen. Later, the Regulation 32 card is small and plain next to the Regulation 31 card the viewer just saw.

1. Show the chip row big and central for the first beat: scale it to about 2.2× (chip text about 80 px, Inter bold) and centre it at 960,520. Keep the green ticks drawing at 1.16 and 2.90. At 4.67, `move` the row up to its planned slot at y 220, back at scale 1.0, over 0.5 s, before the sheet `fade` starts at about 4.9. The sheet starts after the chips have settled.
2. Notification sheet: letter the "Regulation 32" band at the same size and face as s011's "Regulation 31" (Georgia, about 56 px; it reads about 30 px now). Under the gist, add the source "Post Office Regulations 2024" in grey (#6f6a63, 36 px), fading in about 0.5 s after the band, the way s011 does it.
3. Make the gist larger: "Post Office" (Inter bold, 64 px) and "वसूल सकता है" (Noto Sans Devanagari, 52 px), with "सार (gist)" above them as the label, in grey, at least 32 px.
4. Coins: scale both `fee-coin`s to 1.3 and centre the pair in the right panel (about 1250,560 and 1560,560) on the counter line. Raise the labels "customs duty" / "दूसरी fees" to 44 px so the right half isn't a small cluster in empty space.

The scene lasts 10.93 s: every time in it is between 0 and 10.93.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s013.html`: one `<section class="vs-scene" id="s013" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
