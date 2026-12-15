# Fix animated scene s387

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s387" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s387), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s386.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s387.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The three-way ≠ row says the idea clearly, and the "10 ज़रूरी फ़र्क" stamp is a strong, on-brand beat. But the three cards sit in a thin band at the top (about y 380–690), leaving the lower 40% of the frame empty for 6.7 s. They are small for a phone: the "कार्ड की वैधता" subline is about 30 px. Two of them also pop before their words.

Fixes:
1. Centre and enlarge shot-three. Scale the three cards and both ≠ signs about 1.3× as one group and centre it vertically in the space below the header (y 360–860), with even margins x 120–1800. Main labels should be at least 48 px and the "कार्ड की वैधता" subline at least 36 px.
2. Timing: move `pop #status` and `draw #neq1` from 1.40 to 2.0 ("खाते" is said at about 2.0), and move `pop #facility` and `draw #neq2` from 3.36 to 3.8 ("channel" at about 3.7). Nothing should appear before the voice reaches it.
3. Give "खाते की स्थिति" and "channel की सुविधा" the same layout as the first card (a bold line in ink plus nothing else, or matching sizes), so all three cards read as equal partners. At the moment, card 1 has a red two-line label and cards 2 and 3 have a one-line black label at a different size.
4. In shot-ten, set "गलत जवाब से बचाएँ" (`#subline`) to at least 44 px. It is now about 36 px and sits far below the stamp; place it 40 px under the stamp.

The scene lasts 10.69 s: every time in it is between 0 and 10.69.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s387.html`: one `<section class="vs-scene" id="s387" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
