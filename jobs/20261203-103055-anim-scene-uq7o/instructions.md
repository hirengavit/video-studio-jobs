# Fix animated scene s070

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s070" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s070), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s069.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s070.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s069 is right, and all three items from the screen notes are there, complete: "Serial number · जारी करने वाला office · खरीद की तारीख". The problems are the empty half-screen and one tiny line:

1. "क्रम संख्या" under "Serial number" in row #m1 is about 24 px. That is under the kit's 32 px minimum for Hindi, and the storyboard asks for 36. Set it to 36 px, in grey #6f6a63, with about 1.3× line spacing below the term. Make each row tall enough (about 140 px) that it doesn't touch the row's edge.
2. From the cut at 2.24 s until 6.89 s, the screen shows only "Counterfoil न हो" and its sub, and the area below (y 360–790) is empty for about 4.6 s. When "तीन बातें" is said (fade the sub at about 4.0 s, as planned), also pop the three empty row frames with their red number circles 1, 2, 3 in turn (0.15 s apart). Keep the row texts on their own words, as planned.
3. #m2 "जारी करने वाला office" is set to pop at 7.87 s, but the voice says "जारी करने वाला" at about 8.3–9.2 s. Move the pop to about 8.3 s so it doesn't appear before its words.
4. The pill "साथ में: Counterfoil" (#with, 0.68 s) is on screen for only about 1.5 s before the cut, and no sheet frame shows it. Pop it at 0.3 s and highlight "Counterfoil" with the yellow band, so the one requirement reads before the cut at 2.24 s.

The scene lasts 11.69 s: every time in it is between 0 and 11.69.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s070.html`: one `<section class="vs-scene" id="s070" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
