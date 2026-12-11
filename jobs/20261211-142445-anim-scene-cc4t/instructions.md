# Fix animated scene s102

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s102" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s102), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s101.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s102.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The wipe into Part 10 and the empty "Filing" card are right, and the three red headers arrive at about 2–3 s on "तीनों रास्ते screen पर". But at about 3 s the whole table body fills at once: all of column 2 (11 lines, including the selection-grade note), column 3, "2 monthly bundles" and the "out-trips · in-trips / label" lines. The voice only reaches "महीने के अंत में" at about 5.8 and "2 monthly bundles" at about 7.2. Mail office and mail abstracts aren't spoken until s103 and s104. That's why the check shows a dead still stretch from 2.94 to 9.07, and the viewer gets a wall of small text before any of it is spoken. Column 2 is also crammed: 11 lines at about 32 px in a narrow column, while column 3 sits almost empty.

1. In s102, show only the headers and column 1's first two items. "महीने के अंत में" comes in at 4.44 (with its highlight band sweeping on "महीने के अंत" at about 5.8), and the "2 monthly bundles" pill at 6.84. Column 1's "label: section का नाम + महीना" and all of column 2's and column 3's text stay hidden. s103 and s104 reveal them on their storyboard times.
2. Drop column 1's text line "out-trips · in-trips". In s103 the out-trips and in-trips bundle icons with captions say the same thing, so it doubles up.
3. Rebalance the column widths for what each column holds. Make column 1 x 80–620, column 2 x 620–1420 and column 3 x 1420–1840. Update the header cells and the dividers to match, keeping the card at x 80–1840.
4. Set the body text in all columns to Noto Sans Devanagari 36 px, line height 1.3. In column 2, split the text into a main block ("रोज़ का bundle (set का name stamp + date stamp) → monthly bundle (mail office का नाम + महीना)") and a separate grey #6f6a63 note block below it, 32 px, with an 18 px gap ("अपने selection-grade supervisor वाली branch …"). s103 and s104 must use the same positions.

The scene lasts 9.12 s: every time in it is between 0 and 9.12.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s102.html`: one `<section class="vs-scene" id="s102" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
