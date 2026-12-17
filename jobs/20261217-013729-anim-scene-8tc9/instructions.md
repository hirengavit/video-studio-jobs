# Fix animated scene s032

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s032" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s032), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s031.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s032.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table is right: the header says "Input devices · 1–6 of 11" and all 6 rows match the screen notes word for word, each with an icon. Keyboard or keypad — अक्षर, numbers, commands · Mouse or touchpad — pointer चलाना, चुनना · Scanner — document या photo की image · Barcode scanner — barcode की जानकारी · Microphone — आवाज़ · Webcam or digital camera — तस्वीर और video. Rows are about 100 px with Hindi at about 40 px, readable on a phone, and the whole table is up within about 2 s of "पूरी table". The "jump" at 6.39 s is the planned cut to #tbl.
The rule half is weak. "अंदर?" and "बाहर?" float in light grey under the green pill, far from the cabinet, so they don't point at inside or outside the cabinet. Their strike is a hairline that is hard to see.

1. #rule: put "अंदर?" on the cutaway's open cabinet interior (about x 640, y 560) and "बाहर?" beside the keyboard/monitor (about x 300, y 860). Both in slate #4b4f58, Devanagari 56 px, each on a small white tag, so they point at inside vs outside the cabinet.
2. #rule: at 4.98 `strike` both with a 5 px slate line and add a slate cross beside each, so the rejection reads at phone size. Keep the green pill "काम से पहचानिए" as the one right answer.
3. #tbl: bring row 1 in with the card at 6.9 s ("Input devices") and the other five on 7.55 stagger 0.1, so the card doesn't sit empty under its header for 1.3 s.

The scene lasts 9.39 s: every time in it is between 0 and 9.39.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s032.html`: one `<section class="vs-scene" id="s032" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
