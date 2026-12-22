# Fix animated scene s082

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s082" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s082), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s081.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s082.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The row 4 pill ("अधिकतम 1 महीना") pops at 0 s with the voice ("विदेश से आई poste restante डाक"). The tick draws at 4.64 s on "1 महीना" and the seal pulses. The seam with s081 is exact. The "frozen" note only means the changes are small (a pill and a tick); that is fine for a short closing beat.

Same problem as s081: the recap text is below the kit's floor on a phone. The two-line Hindi translation "डाकघर से स्वयं प्राप्त करने वाली डाक" is about 20 px and wraps into a cramped second line under the row line. The pill text is about 24 px.

Fixes (the same change as in s080/s081, so all three recap scenes match):
1. Row 4 label: "Poste restante (विदेश)" to 46 px bold. Put "डाकघर से स्वयं प्राप्त करने वाली डाक" beneath at 34 px, on one line if it fits within the 560 px label column, or else on two lines with line-height 1.3 that stay clear of the row line.
2. Pill "अधिकतम 1 महीना": text to 36 px, pill height 64 px.
3. Rows 1–4 use the same enlarged sizes and the even 125 px pitch given for s081, so nothing moves at the cut.
4. Tick circle r 26; make the seal pulse at 4.64 s a single scale 1 → 1.12 → 1 over 0.5 s, so it reads as the closing beat.

The scene lasts 5.66 s: every time in it is between 0 and 5.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s082.html`: one `<section class="vs-scene" id="s082" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
