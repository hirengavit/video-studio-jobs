# Fix animated scene s116

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s116" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s116), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s115.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s116.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table, screen 2, has all 5 rows (ACG-8, ACG-22, ACG-22(a), Pa-3, SB-27) and they are correct. The pair is the right idea, but some details need fixing.
1. Table #t2: give the Name column the same treatment as s115: divider at about x 520, every Name at Inter 48 px (now "Sub Office Daily Account", "Branch Office Daily Account" and "Savings Bank slip" are shrunk to about 34 px), and hide the empty sixth row.
2. #pair: don't show the ACG-4 card as an empty red header with only the book icon from 3.58 to 6.86. Keep the right card hidden and `pop` it, with "ACG-4" already in its header, at 6.86 when "ACG-4" is said.
3. #pair: the English name and the Hindi fill only the top third of each white body, and the bottom 40 % is empty. Make "Treasurer's Cash Book" / "Head Office Cash Book" Inter 56 px bold and the Hindi beneath 44 px. Place them centred in the body, about 80 px below the red band. That leaves room for s117's two rows below them.
4. The "EXAM TRAP" tag: the kit allows only postal terms in English, so label it "Exam में trap" in Noto Sans Devanagari, at least 36 px, on its red pill. Move it so it sits at least 16 px clear of the cards' top edge and doesn't overlap it; centre it above the gap between the cards at y ≈ 150, or place it under both cards.

The scene lasts 10.84 s: every time in it is between 0 and 10.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s116.html`: one `<section class="vs-scene" id="s116" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
