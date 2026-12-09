# Fix animated scene s049

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s049" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s049), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s048.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-postcard` (and `photo:india-post-postcard-cutout`, its subject cut out): A plain Indian inland postcard (India Post postcard), the whole card visible, address side, no readable private address (India Competition Postcard Frontside) (shown in the scene before; use it where this scene continues that frame), 1190×896. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s049.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The trap card and the hand drawing both read well, and "मनाही" lands on its word. Three problems: the seam drops the yellow band, the strike/cross on the wrong option is never seen (the cut comes about 1.1–1.45 s in, while "तो वो गलत" is still being said), and the hand sits still for 6.5 s while the voice says "RMS section को, आम तौर पर…".

1. Seam: at 0.00 keep the soft-yellow highlight band behind "detention stamp की छाप" on the green card exactly as s048 ended it (it vanishes at the cut now). Carry the green card's state over unchanged.
2. Make the rejection visible: `strike` the option line in slate #4b4f58 at 0.30 (dur 0.4) and draw the slate cross beside it at 0.70. Hold it, then cut to `#hand` at 1.80 on "एक और अपवाद" instead of ~1.45, so the struck option stays on screen ≥1 s.
3. Fill the still stretch 2.24–8.71 on the voice: bring the slate pill in two beats with `words`. Write "RMS section:" at 5.70 (on "RMS section"), then "आम तौर पर मनाही" at 7.20 and finish on "मनाही" (~9.6). Don't pop the whole pill at 8.65.
4. Keep the hand-and-envelope group id stable (e.g. `#hand-art`) so s050 can move this same drawing. Don't redraw it (see s050).

The scene lasts 9.51 s: every time in it is between 0 and 9.51.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s049.html`: one `<section class="vs-scene" id="s049" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
