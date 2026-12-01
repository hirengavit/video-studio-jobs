# Fix animated scene s172

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s172" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s172), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s171.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s172.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade into Part 11 is right, and the beats match the voice: #t2 on "शुरुआती सालों में मृत्यु" (1.8 s), the pill on "पूरी रकम नहीं" (~4.5 s), and the postmark on "proposal के स्वीकार होने" (~8.4 s). But the scene's key point, that counting starts from acceptance, sits in a postmark whose text is ~30–34 px Devanagari squeezed into a 300 px circle, so it can't be read on a phone. The rest crowds the top half of the card and leaves the bottom half empty.

Fixes:
1. #from postmark: enlarge it to 420 px across, centred at (1460, 760) (x 1250–1670, y 550–970). Set "Proposal acceptance" to Inter bold 38 and "गिनती: स्वीकृति की तारीख से" to 44 px white on two lines ("गिनती:" / "स्वीकृति की तारीख से"). Keep the `stamp` at 8.36 and the `underline` of "तारीख" at 9.48.
2. #cal: scale it from 1.6 to 2.4 and centre it vertically in the left column (about x 200–720, y 330–900), so the left half isn't a small icon in an empty corner.
3. Move the right column down and make it bigger so it fills the card: #t1 to y 330 (keep 48/38 px), #t2 to y 450 at 58 px, #pill to x 680–1260, y 510–620 at 52 px.
4. #cal-date band: the highlight at 6.6 s reads as a blank yellow box. Either `draw` a 3 px ink tick inside the band at 7.0 s so it reads as the date of acceptance, or move the highlight to 8.36 s so it lands with the postmark.

The scene lasts 10.90 s: every time in it is between 0 and 10.90.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s172.html`: one `<section class="vs-scene" id="s172" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
