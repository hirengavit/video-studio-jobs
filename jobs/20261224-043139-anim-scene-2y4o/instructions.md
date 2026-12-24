# Fix animated scene s292

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s292" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s292), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s291.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s292.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from s291 is clean and the "10" is marked in both names. But the comparison "Form 10 = nomination, SB-10(b) = transfer" shows no movement (still from 2.48 s to 6.94 s), and the Internet Banking shot is a small, mostly empty monitor for about 5 s.

1. The pulses on #f10 (2.14) and #fsb (4.48) don't show: the motion strip is flat, and SB-10(b) keeps its band from s291 the whole time. At 0.0, take the band off #fsb. At 2.14, sweep a `highlight` (color #fde9a6, opacity 1) across the whole #f10 row, meaning included. At 4.48, move it to the #fsb row and set #f10 back to normal. Then each row lights on its own word.
2. Shot #net, monitor: at scale 1.6 it fills only about a third of the width in an empty canvas. Raise it to scale 2.2 centred at x 960, y 640. Keep the postmark "4 May 2026 से" at x 1500, y 300, and check that it no longer overlaps the monitor's top-right corner.
3. "eligible customers के लिए" sits right against the monitor's base and is about 36 px grey. Move it 40 px lower (clear of the stand), set it to 44 px, and fade it in on "eligible" (10.3) if it isn't already timed there.
4. The screen stays blank from 7.04 to 12.3. Write "Internet Banking" at 10.82 inside the screen's top line, or else bring "Nominee जोड़ें" in at 12.1 with `fade` dur 0.3, so it is readable before the cut. Don't leave the only screen text arriving 0.8 s before the scene ends.

The scene lasts 13.18 s: every time in it is between 0 and 13.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s292.html`: one `<section class="vs-scene" id="s292" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
