# Fix animated scene s245

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s245" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s245), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s244.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:mobile-payment-app` (and `photo:mobile-payment-app-cutout`, its subject cut out): A smartphone in a hand or on a table showing a mobile payment or banking app screen (UPI-style payment), the phone screen clearly visible, no personal details (Banca móvil) (shown in the scene before; use it where this scene continues that frame), 1920×1280. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s245.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to #limits lands on "रकम और charge" (2.4), and "QAR 10" lands on its word (7.4). The PIB source postmark is in place. Three problems: the green "सही" verdict on the fact card isn't visible before the cut, the "कम से कम" note is tiny, and two empty rows sit on screen for a long time.

1. #consent at 0.78: stamp the green postmark "सही" (r about 70, #2e7d4f, 36 px text) on the fact card's top-right corner, at about x 1600 y 580. None of the frames before the 2.01 cut show it, so check that it is drawn and is above the fact card.
2. #limits row 1: the grey "कम से कम" renders about 24 px. Set it to 34 px Noto Sans Devanagari under "QAR 10", with 8 px between them. Grow row 1 to about 120 px tall so the note doesn't touch the row's bottom edge. Rows 2 and 3 shift down; the card still ends by y 780.
3. #limits stamp card: rows 2 and 3 sit empty for about 5 s. Draw them at 35 % opacity at 2.01 and bring each one to full opacity when its value is written (s246 and s247), so the card doesn't look unfinished while it waits.

The scene lasts 10.93 s: every time in it is between 0 and 10.93.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s245.html`: one `<section class="vs-scene" id="s245" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
