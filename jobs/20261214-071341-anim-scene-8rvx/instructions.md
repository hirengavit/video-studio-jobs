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

The seam and timing are fine. The scene fades from the s305 recap card to the CLOSE screen, with the heading "हर रुपये का रास्ता" and the bag nest already on screen at 0.2 s. मंज़ूरी lands by 2.5 s, बंद थैला and गिनती by 4.7 s, and ताला by 6.9 s. The bottom line comes at 8.5 s and "भरोसे से" is highlighted near 10 s, then held. The automatic check's still stretches (0.25–1.7, 5.5–8.4, 8.9–11.4) are the slow push and the closing hold, which are intended for a lecture close.

Fixes:
1. At 7.02 the storyboard asks to underline the four words with one line. It renders as a short yellow line under ताला only (x ≈ 1240–1430, y ≈ 530), so it reads as if ताला alone is singled out. Draw one line that covers all four words instead: a vertical bar along the left of the column from the मंज़ूरी row to the ताला row (x ≈ 1170, y ≈ 250 → 600, 6 px, kit yellow). Use the same `draw` at 7.02, about 0.6 s.
2. The ticks don't match. मंज़ूरी's icon is itself a big circled tick, with no tick to its right. बंद थैला, गिनती and ताला each get a tiny green tick about 250 px to the right of the word, roughly 30 px tall: too small for a phone and detached from the word. Put every row's tick right after its word (about a 40 px gap), sized about 56 px like the s305 ticks, and give मंज़ूरी its own tick there too. Make मंज़ूरी's icon a plain ink approval icon (a stamp or tick-mark), not the green circled tick.
3. The bag nest shows blank white tags (on the outer bag's shoulder, and a window on the inner bag) and no seal dots. The storyboard wants the seal colours as flat dots: red on the outer bag, black on the inner cash bag. Add a red dot (about 28 px, kit red) on the outer bag's seal/tag and a black dot on the inner bag's seal, so the recurring picture matches the earlier scenes.
4. Composition: the bag and word column sit in the left two-thirds of the card, leaving a wide empty band on the right (x ≈ 1500–1780) and an empty strip under the bag until 8.5 s. Make the word column bigger so it fills x 1180–1760 as the storyboard lays out: words about 64 px, icons about 64 px, rows about 120 px apart.

The scene lasts 11.44 s: every time in it is between 0 and 11.44.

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
