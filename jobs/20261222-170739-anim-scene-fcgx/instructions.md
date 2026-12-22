# Fix animated scene s087

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s087" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s087), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s086.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s087.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Row 3 is right and on time. "From a foreign destination" with its band arrives at 4.5 s, "Sender" at about 6.2 s, and "That administration's policy" at about 8.5 s. "per its instructions and policy", with "policy" underlined, lands at about 10.8 s. All three rows now match the screen-notes table.

The problem is the slate note chip "एक ही शहर / district: काफ़ी नहीं". It carries the whole first sentence (0–4.5 s), but it is about 20 px Hindi in a 32 px-tall strip. It is squeezed against the bottom border of row 2's fee cell, with its cross jammed at the chip's right end. On a phone it cannot be read, and it breaks the kit's 32 px Hindi floor.

Fixes:
1. Make the chip text 34 px Hindi in the slate colour #4b4f58. Make the chip 60 px tall, on an #f3ead6 fill with a 2 px slate border.
2. Place it inside row 2's fee cell, under "else ₹6 per item": 24 px below that line and at least 12 px clear of the row-2/row-3 border. If the cell is too short, give row 2 a slightly taller pitch (about 140 px) and shift row 3 down to match. Make the same change at the end of s086 too, or grow the row here as the chip fades in.
3. Draw the slate cross 48 px tall, 16 px to the right of the chip and not on its edge. Draw it at 3.0 s, on "काफ़ी नहीं" (the voice reaches it about 3.0–4.5 s).
4. Fade the chip in at 1.2 s, on "district", not at 0.58 s, so it lands with the words it shows.

The scene lasts 11.64 s: every time in it is between 0 and 11.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s087.html`: one `<section class="vs-scene" id="s087" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
