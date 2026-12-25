# Fix animated scene s171

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s171" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s171), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s170.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s171.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The labels "TD", "NSC", "KVP" sit too high: the letters cross the top edge of the certificates' gold band. Lower each label about 10–12 px so it is centred in the band, and if the letters are still taller than the band, draw a slightly taller band of the same colour (about 76 px high) behind each label, inside the certificate's group.
2. The first 3.7 s show only a heading on an empty canvas. Have the three certificates on screen from 0.00 with blank bands (no entrance), then bring in each label on its word: `pop` "TD" at 3.68, "NSC" at 4.42, "KVP" at 5.22. Keep the ticks at 7.32.
3. The bottom band ends up muddled: with "अपने-आप" struck out it reads "हर savings product पर नहीं", plus a cross. Write only the wrong idea, "हर savings product पर pledge", then at 10.64 `strike` the whole line in slate #4b4f58 and draw the slate cross. Drop "अपने-आप नहीं".
4. The certificates are small for the space (about 360 px wide with wide gaps). Scale them up about 1.25 around their centres (x 420 / 960 / 1500), moving the ticks down so they stay clear of the certificates and of the bottom band.

The scene lasts 12.19 s: every time in it is between 0 and 12.19.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s171.html`: one `<section class="vs-scene" id="s171" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
