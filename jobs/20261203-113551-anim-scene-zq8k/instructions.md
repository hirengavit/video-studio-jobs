# Fix animated scene s235

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s235" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s235), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s234.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s235.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s234 is clean, and "· MTSS चालू" is in the pill from the first frame, on its words. But each later row lands well after its word. MTCN is said at about 2.5–3.5 s and its row shows up only at 4.0 s. MoneyGram is said at about 6.1 s and its row shows up at about 7.5 s, along with its pill, which stacks two reveals on one beat. The row 3 tick only lands at about 12.0 s, the very end of the scene. Viewers hear each term before they see it.
1. Write row 2 "MTCN" at 2.74 s and fade "एमटीसीएन" at 3.24 s, as the storyboard says. It now starts at about 4.0 s.
2. Pop the row 2 pill "Money Transfer Control Number" at 4.02 s and tick row 2 at 5.10 s. Keep them as two separate beats, not one batch.
3. Write row 3 "MoneyGram" at 6.06 s and fade "मनीग्राम" at 6.56 s. It now arrives at about 7.5 s.
4. Pop the pill "IPPB–Ria से अलग partner" on its own at 7.58 s, a full second after the MoneyGram row, not in the same frame.
5. Tick row 3 at 10.76 s (on "अलग partner") so it gets a beat of hold before the cut, not at about 12.0 s.

The scene lasts 12.04 s: every time in it is between 0 and 12.04.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s235.html`: one `<section class="vs-scene" id="s235" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
