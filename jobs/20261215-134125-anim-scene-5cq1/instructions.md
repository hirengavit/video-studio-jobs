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

## What to change

The current file is `inputs/current/s284.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The note "ATM card की शर्तों में" is about 36 px, wrapped onto two cramped lines, and crammed into the POSB card's top-left corner, covering the card edge. Set it on one line in 'Noto Sans Devanagari' at 40 px or more, as a grey (#6f6a63) tag. Place it inside the POSB card under the kicker "POSB का अलग support number", or to its right at y about 610, with at least 16 px of padding from the card edges. Fade it at 0.54 s as planned.
2. The slate cross and "आम helpline नहीं" pill is about 36 px and squeezed into the 20 px gap between the two cards, touching both borders. Give it its own space: move the POSB card down by about 40 px and set the pill text at 40 px with a 36 px slate (#4b4f58) cross. Centre the pill between the two numbers (x about 960) so the cross plainly sits between them. Draw it at 2.76 s.
3. The advice line "असली सवाल: उस सेवा का आज दिखाया number" is about 40 px bold and sits on the POSB card's bottom border. Grow the POSB card's height by about 70 px and set the line at 44 px, with 20 px clear below it, so its matras don't touch the edge.
4. With items 1–3 the stack gets taller. If it no longer fits between y 180 and 1000, shrink the helpline card's height (the number can stay at its size) rather than shrinking the Hindi.

The scene lasts 9.57 s: every time in it is between 0 and 9.57.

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
