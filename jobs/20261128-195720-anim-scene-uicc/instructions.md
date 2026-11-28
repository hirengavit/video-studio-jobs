# Fix animated scene s251

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s251" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s251), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s250.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s251.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Notes: the 0.5 s fade from the deck to the counter suits a change of place. The empty window with no person, TD on the left and MIS on the right resting on the counter top, the slow push-in and the closing line fading in on "भरोसा" all match the board. The still stretches the check noticed (0–2.0 s while the fade settles and the push-in starts, 5.6–7.1 s for the final calm hold) are intended. What isn't right: the two passbooks are tiny next to the wide set, so their labels "TD · SB-5A" and "MIS · SB-5" are about 12 px on screen and can't be read on a phone. Also, the wide counter face stays an empty band until 5.6 s.

Fixes:
1. Make both passbooks bigger. Change `td-passbook-white` and `passbook` from scale 0.55 to 0.8, still placed with their base on counter-left and counter-right (bottoms on the counter top line, not floating). Keep TD on the left and MIS on the right.
2. Make the passbook labels readable. Write only "TD" and "MIS" on the label panels in Inter bold at a size that fills the panel (about 44 px at scale 0.8). Drop the "· SB-5A" and "· SB-5" text there, because it can't be read at this size.
3. Bring the closing line "साफ़ फ़र्क, पक्का भरोसा" in earlier and a little bigger. Start its fade at 3.8 s (on "वहाँ ग्राहक का भरोसा") instead of 4.54 s, with fade 0.8, size 68 instead of 60, still centred at y 930 on the counter face. That fills the empty counter band sooner and still leaves about 3 s of calm hold to the end.
4. Keep the push-in to zoom 1.05 aimed `{on: '#window'}`, and check that both passbooks stay inside the frame at the zoom's end once they are scale 0.8.

The scene lasts 7.16 s: every time in it is between 0 and 7.16.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s251.html`: one `<section class="vs-scene" id="s251" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
