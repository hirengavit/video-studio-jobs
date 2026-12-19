# Fix animated scene s196

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s196" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s196), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s195.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s196.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The rows shot is a good continuation: "envelope या wrapper, वापसी के लिए prepaid" finishes the green box, with "prepaid" highlighted. But the "पैसे / खुले पत्र" chip, the key warning for "ये छूट, पैसे या खुले पत्र रखने की इजाज़त नहीं", is tiny (about 30 px). It sits on the bottom border of the Insured letters row, which has nothing to do with it. Its slate strike comes at 7.86 s and the cut at 8.38 s, so the strike is barely seen. The small-packet shot reads clearly, but the "Small packet" label touches the box drawing.

1. Move the "पैसे / खुले पत्र" chip out of row 1 and into the green exception box, right side (about x 1400–1760, y 880–960). Make the text ≥48 px on a slate chip, and pop it in on "पैसे" (about 4.6 s) instead of 3.54 s.
2. Bring the slate `strike` on that chip forward to about 6.4 s (on "इजाज़त नहीं") so it holds about 2 s before the cut at 8.38 s.
3. In `#smallpacket`, move the "Small packet / छोटा पैकेट" label about 40 px right of the box drawing, so its first letter doesn't touch the box's right corner.
4. Optional for balance: shift the India disc, arrow, box and label group to be centred in the card (the right third of the card is empty).

The scene lasts 14.93 s: every time in it is between 0 and 14.93.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s196.html`: one `<section class="vs-scene" id="s196" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
