# Fix animated scene s139

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s139" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s139), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s138.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s139.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The scene uses the same changed version of the card as s138, so the recap over three scenes doesn't match its opening (s137): no Hindi translations, square checkboxes, the "RECAP · दोहराव" flap and pills without their fill. The timing is right: row 4 lights up at 3.5 s, as "assessment memo" is said (3.5 s), and row 5 at 5.2 s for "Detention" (about 5 s). Its tick lands at 10 s, just after "कानूनी कार्रवाई". The long hold after 5.5 s while the voice explains detention and confiscation is intended.

1. Use s137's card exactly: flap "दोहराव" over "Parts 5 and 6" with seal "5", rows 120 px from y 360, envelope x 200–1720, y 160–980, with rows 1–3 already ticked at 0 s in s137's round green tick style.
2. Put back the Hindi line under each term, 36 px or more, supporting grey: "बाहर जाने वाली डाक का विनिमय कार्यालय", "शुल्क वापसी", "निर्यात प्रोत्साहन योजनाएँ", "मूल्यांकन ज्ञापन", "रोक ≠ ज़ब्ती".
3. Draw the row 4 tick (4.4 s) and row 5 tick (9.98 s) as green tick circles, not square checkboxes, and put back the #fde9a6 fill on the right-hand pills.

The scene lasts 11.02 s: every time in it is between 0 and 11.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s139.html`: one `<section class="vs-scene" id="s139" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
