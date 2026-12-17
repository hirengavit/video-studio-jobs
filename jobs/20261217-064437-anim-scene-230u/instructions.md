# Fix animated scene s284

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s284" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s284), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s283.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** thermal-receipt-printer (a small thermal receipt printer with a printed paper slip coming out, whole device visible, no readable private details); fingerprint-scanner-device (a USB optical fingerprint scanner (biometric reader) on a desk or plain background, the glass sensor window clearly visible); smart-card-chip-reader (a smart card with a gold contact chip inserted in a chip card reader, chip and reader clearly visible). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s284.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. "SMPS ≠ UPS" stamp (0.22 s): the tilted pink pill lands on top of the UPS card's struck "असीमित बिजली ×" line, so the two texts overlap. Its pale pink fill with white text is also low contrast. Place it centred between and below the cards (x 960, y 960, rotate −3°), as a solid kit red (#9e1b1b) pill with 64 px white text.
2. Seam at 0.0 s: the yellow highlight on "कुछ समय" in the UPS card, still showing at the end of s283, is gone in the first frame. Carry it over so the cards match s283's last frame.
3. #periph shot: the three frames and the handheld sit in a band y 420–560, small, with an empty lower third. Scale the handheld to 1.3 and the three frames to 1.25 (≈550×410), centred at y 600, and make the labels 44 px. Let "Smart-card chip reader" break to two lines at the same 44 px as the others, not a smaller size.

The scene lasts 8.99 s: every time in it is between 0 and 8.99.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s284.html`: one `<section class="vs-scene" id="s284" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
