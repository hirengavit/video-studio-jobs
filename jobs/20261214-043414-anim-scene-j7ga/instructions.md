# Fix animated scene s074

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s074" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s074), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s073.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s074.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s073 is clean, the right heading turns to ink on "Treasury बंद", and the padlock over the bags lands on "ताले में". The two option chips that carry the rule are far too small to read on a phone, though.
1. The two option chips at the bottom right ("Postmaster + 1 official" and "Memo of Distribution of Work: 2 officials") show text of only about 20–28 px. Make both chips bigger and stack them in the right card (each about 560 wide × 120 tall, text 44 px, two lines each: "Postmaster + 1 official" / "Memo of Distribution of Work" with "2 officials" on line two), with "या" (44 px) between them. Move the bags + padlock up and scale them to about 0.85 to make room. Don't drop either chip.
2. The tick line "✓ Postmaster गिनकर जाँचता" sits on the bottom edges of the DTR sheet and the left card's border. Move it fully inside the left card, below the DTR (or shift the receipt and DTR up about 40 px), with at least 20 px of clear space all round, text 44 px.
3. "joint custody" is the term of the screen. Make it 52 px with the Hindi meaning beneath it at 40 px ("संयुक्त अभिरक्षा"), as the kit's term rule asks, and keep it centred under the padlock.

The scene lasts 14.64 s: every time in it is between 0 and 14.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s074.html`: one `<section class="vs-scene" id="s074" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
