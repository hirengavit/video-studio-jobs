# Fix animated scene s183

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s183" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s183), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s182.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:indian-rupee-banknotes` (and `photo:indian-rupee-banknotes-cutout`, its subject cut out): a few Indian rupee banknotes laid flat or fanned, clearly readable as Indian currency, no other objects (₹2000 Indian Rupee Banknote), 1920×763. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s183.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The automatic check found, after the director's fixes:
- error at 0.25 s: no frame came back
- error at 0.49 s: no frame came back
- error at 0.74 s: no frame came back
- error at 0.98 s: no frame came back
- error at 1.23 s: no frame came back
- error at 1.47 s: no frame came back
- error at 1.71 s: no frame came back
- error at 1.96 s: no frame came back
- error at 2.2 s: no frame came back
- error at 2.45 s: no frame came back
- error at 2.69 s: no frame came back
- error at 2.93 s: no frame came back
- error at 3.18 s: no frame came back
- error at 3.42 s: no frame came back
- error at 3.66 s: no frame came back
- error at 3.91 s: no frame came back
- error at 4.15 s: no frame came back
- error at 4.4 s: no frame came back
- error at 4.64 s: no frame came back
- error at 4.88 s: no frame came back
- error at 5.13 s: no frame came back
- error at 5.37 s: no frame came back
- error at 5.62 s: no frame came back
- error at 5.86 s: no frame came back
- error at 6.1 s: no frame came back
- error at 6.35 s: no frame came back
- error at 6.59 s: no frame came back
- error at 6.84 s: no frame came back
- error at 7.08 s: no frame came back
- error at 7.32 s: no frame came back
- error at 7.57 s: no frame came back
- error at 7.81 s: no frame came back
- error at 8.05 s: no frame came back
- error at 8.3 s: no frame came back
- error at 8.54 s: no frame came back
- error at 8.79 s: no frame came back
- error at 9.03 s: no frame came back
- error at 9.27 s: no frame came back
- error at 9.52 s: no frame came back
- error at 9.76 s: no frame came back
- error at 10.01 s: no frame came back
- error at 10.25 s: no frame came back

The scene lasts 10.30 s: every time in it is between 0 and 10.30.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s183.html`: one `<section class="vs-scene" id="s183" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
