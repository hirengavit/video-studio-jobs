# Fix animated scene s042

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s042" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s042), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s041.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s042.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to the new card at about 1.9 s is right, and all four items the screen notes list are present and correct: Postal Manual Volumes II, III, IV, V, VII · Book of Standard Printed Forms · Fundamental and Supplementary Rules (compilation) · General Provident Fund Rules. The "5 volumes" pill lands on "पाँच volumes" (10.9). Two problems: the card sits empty for a long time, and the rows fill only the left half of a card that is 1600 px wide.

1. From about 2 s to 7.4 s, the white card shows only its heading: 5.5 s of an empty card while the voice says "Record Offices और Sub-Record Offices को, कुछ और books मिलती हैं". Bring the four rows in on "कुछ और books" (5.8 s) with a 0.3 s stagger, so they are all on screen before "list screen पर" (7.4). Better still, bring row 1 in at about 2.2 s with the heading and rows 2–4 at 5.8 s.
2. Widen the rows to fill the card. Make the row boxes x 200–1320 (now about 200–1220), with the text at Inter 44 bold for the book names and 32 for "(compilation)". Keep the "5 volumes" pill at x 1380–1700 beside row 1, so the card doesn't hold a big empty right half.
3. The voice says "और नियमों और forms की कुछ books" (12.7 s) and nothing moves. Give rows 2–4 together a soft highlightSoft row tint at about 12.7 s (one beat, no pops), so the screen answers the words.

The scene lasts 14.40 s: every time in it is between 0 and 14.40.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s042.html`: one `<section class="vs-scene" id="s042" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
