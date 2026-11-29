# Fix animated scene s014

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s014" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s014), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s013.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s014.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. For the first 8.4 s, four small chips sit in a thin row at the top and about three quarters of the screen is blank while the voice lists them (3.2–8.3 s is fully still). Build the chips big and centred instead: group them at y ~480–620, scale 1.5, each popping on its word (0.0 / 0.78 / 1.74 / 2.80), with "इन्हीं schemes से तय" (Hindi 44) centred under them at 5.06. At 8.0 s, `move` the whole group (0.6 s, ease) to the planned row y 175–285 with the label at x 110–390, just before the 8 cells fade in at 8.42.
2. Cell 8's Hindi reads "अंतरण, नामांकन मृत्यु" with a missing comma. Make it "अंतरण, नामांकन, मृत्यु" (matching "Transfer, nomination, death").
3. The Hindi lines under the cell terms (समय से पहले बंद, दोगुना, गिरवी, अंतरण…) render below the kit's 32 px minimum. Set them to 34 px (storyboard value) and the English cell terms to 44 bold. The cells have room: they are 150+ px tall and mostly empty.

Counted against the notes: 8 cells (1 कितना जमा, 2 कौन खोले, 3 NSC ब्याज, 4 KVP doubling, 5 NSC premature closure, 6 KVP premature closure, 7 Pledge, 8 Transfer, nomination, death) under 4 group headers (खाता, बढ़त, बीच में पैसा, आख़िर में). All present and correct. The cells arrive on "8 हिस्से screen पर" and the headers on "चार groups".

The scene lasts 11.56 s: every time in it is between 0 and 11.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s014.html`: one `<section class="vs-scene" id="s014" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
