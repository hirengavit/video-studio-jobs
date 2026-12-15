# Fix animated scene s018

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s018" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s018), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s017.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s018.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The point lands: the outlay is highlighted, "(पूरी अवधि के लिए)" and the "8 years" underline tie it to the whole period, and the wrong reading is struck in slate. But the "हर साल की रकम" chip is laid over the end of "₹5,785 crore" (7.5 s and 9.2 s frames: "crore" is cut off under the chip). That is the exact number the scene is about.
1. Move the "हर साल की रकम" chip clear of the value: put its left edge at x ≥ 1480, centred at about (1620, 470), keeping at least 24 px between it and the "crore" highlight and staying inside the card's right edge (x ≤ 1780). If it doesn't fit, place it one line lower at (1600, 520), beside the "(पूरी अवधि के लिए)" note.
2. Set the chip text to Noto Sans Devanagari 40 px (it reads at about 30 px now). Keep the slate strike-through and slate cross at 8.48 s.
3. Set "(पूरी अवधि के लिए)" to 40 px, ink or #8a5d00 instead of light grey, so the key qualifier reads on a phone.
4. Make the planned push visible: camera zoom {on: row 3, zoom: 1.15} over 1.2 s from 0.00 (no zoom shows in the frames). Then hold, so the still stretch from 0.25 s is the camera settling instead of a frozen card.

The scene lasts 9.24 s: every time in it is between 0 and 9.24.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s018.html`: one `<section class="vs-scene" id="s018" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
