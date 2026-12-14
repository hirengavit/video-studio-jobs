# Fix animated scene s147

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s147" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s147), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s146.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `key-term` (Key term): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: key-term: the term, its translation and abbreviation; the meaning line; the chips; replace the chain with an example or a rule line; drop the exam pill.

## What to change

The current file is `inputs/current/s147.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The automatic check found, after the director's fixes:
- error at 0.25 s: no frame came back
- error at 0.5 s: no frame came back
- error at 0.74 s: no frame came back
- error at 0.99 s: no frame came back
- error at 1.24 s: no frame came back
- error at 1.48 s: no frame came back
- error at 1.73 s: no frame came back
- error at 1.98 s: no frame came back
- error at 2.22 s: no frame came back
- error at 2.47 s: no frame came back
- error at 2.72 s: no frame came back
- error at 2.96 s: no frame came back
- error at 3.21 s: no frame came back
- error at 3.45 s: no frame came back
- error at 3.7 s: no frame came back
- error at 3.95 s: no frame came back
- error at 4.19 s: no frame came back
- error at 4.44 s: no frame came back
- error at 4.69 s: no frame came back
- error at 4.93 s: no frame came back
- error at 5.18 s: no frame came back
- error at 5.43 s: no frame came back
- error at 5.67 s: no frame came back
- error at 5.92 s: no frame came back
- error at 6.17 s: no frame came back
- error at 6.41 s: no frame came back
- error at 6.66 s: no frame came back
- error at 6.91 s: no frame came back
- error at 7.15 s: no frame came back
- error at 7.4 s: no frame came back
- error at 7.65 s: no frame came back
- error at 7.89 s: no frame came back
- error at 8.14 s: no frame came back
- error at 8.39 s: no frame came back
- error at 8.63 s: no frame came back
- error at 8.88 s: no frame came back
- error at 9.13 s: no frame came back
- error at 9.37 s: no frame came back
- error at 9.62 s: no frame came back
- error at 9.87 s: no frame came back
- error at 10.11 s: no frame came back
- error at 10.36 s: no frame came back
- error at 10.6 s: no frame came back
- error at 10.85 s: no frame came back
- error at 11.1 s: no frame came back
- error at 11.34 s: no frame came back
- error at 11.59 s: no frame came back
- error at 11.84 s: no frame came back
- error at 12.08 s: no frame came back
- error at 12.33 s: no frame came back
- error at 12.58 s: no frame came back
- error at 12.82 s: no frame came back
- error at 13.07 s: no frame came back

The scene lasts 13.12 s: every time in it is between 0 and 13.12.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s147.html`: one `<section class="vs-scene" id="s147" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
