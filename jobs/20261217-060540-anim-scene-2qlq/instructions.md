# Fix animated scene s200

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s200" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s200), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s199.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s200.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s199's end. "ऊपर दाएँ कोने में" is on screen at 0.0 with the voice, then come the circle and the tick. "Postage छूट" lands at 1.7 s on "Postage की छूट", and "≠ हर बार air surcharge छूट" lands at 3.4 s, with the underline on "हर बार" as it's said. Card 7 cuts in at 6.9 s on "और आख़िरी बात". The problem is the red circle around SERVICE DES POSTES. It spills past the envelope's left edge and rings the whole top band, so it doesn't show a corner. This must also follow s199's envelope fix so the seam holds.

1. Match s199's fix: `plain-envelope` at scale 1.25 (x 200–1000, y 330–805), with "SERVICE DES POSTES" right-aligned in the top-right corner, 30 px inset. Redraw the circle as an ellipse around that text only (about 440×90 px, centred on the text), fully inside the envelope.
2. Put "address वाली तरफ़" at x 1060, y 440 and "ऊपर दाएँ कोने में" at x 1060, y 540 (100 px apart), with its tick after it. Move line 2 "Postage छूट ≠ हर बार air surcharge छूट" to y 900, under the enlarged envelope, keeping the 52 px size.
3. Colour the "≠" and "हर बार air surcharge छूट" slate (#4b4f58), keeping the underline on "हर बार". The storyboard's colour rule marks air surcharge not being exempt in slate.

The scene lasts 9.83 s: every time in it is between 0 and 9.83.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s200.html`: one `<section class="vs-scene" id="s200" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
