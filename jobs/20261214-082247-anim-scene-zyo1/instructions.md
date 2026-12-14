# Fix animated scene s169

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s169" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s169), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s168.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `cause-chain` (Chain of stages): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: cause-chain: 3 to 4 stages; swap the icons (envelope, sorting rack, van, house) for any flat ink icon; the bottom note in English plus Hindi; which card is the outcome.

## What to change

The current file is `inputs/current/s169.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The automatic check found, after the director's fixes:
- misuse at 6.23 s: pop: option "dur" isn't used (it takes: spring, from)
- error at 0.25 s: no frame came back
- error at 0.5 s: no frame came back
- error at 0.75 s: no frame came back
- error at 1 s: no frame came back
- error at 1.25 s: no frame came back
- error at 1.5 s: no frame came back
- error at 1.74 s: no frame came back
- error at 1.99 s: no frame came back
- error at 2.24 s: no frame came back
- error at 2.49 s: no frame came back
- error at 2.74 s: no frame came back
- error at 2.99 s: no frame came back
- error at 3.24 s: no frame came back
- error at 3.49 s: no frame came back
- error at 3.74 s: no frame came back
- error at 3.99 s: no frame came back
- error at 4.24 s: no frame came back
- error at 4.49 s: no frame came back
- error at 4.73 s: no frame came back
- error at 4.98 s: no frame came back
- error at 5.23 s: no frame came back
- error at 5.48 s: no frame came back
- error at 5.73 s: no frame came back
- error at 5.98 s: no frame came back
- error at 6.23 s: no frame came back
- error at 6.48 s: no frame came back
- error at 6.73 s: no frame came back
- error at 6.98 s: no frame came back
- error at 7.23 s: no frame came back
- error at 7.48 s: no frame came back
- error at 7.72 s: no frame came back
- error at 7.97 s: no frame came back
- error at 8.22 s: no frame came back
- error at 8.47 s: no frame came back
- error at 8.72 s: no frame came back
- error at 8.97 s: no frame came back
- error at 9.22 s: no frame came back
- error at 9.47 s: no frame came back
- error at 9.72 s: no frame came back
- error at 9.97 s: no frame came back
- error at 10.22 s: no frame came back
- error at 10.47 s: no frame came back
- error at 10.71 s: no frame came back
- error at 10.96 s: no frame came back
- error at 11.21 s: no frame came back
- error at 11.46 s: no frame came back
- error at 11.71 s: no frame came back
- error at 11.96 s: no frame came back
- error at 12.21 s: no frame came back

The scene lasts 12.26 s: every time in it is between 0 and 12.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s169.html`: one `<section class="vs-scene" id="s169" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
