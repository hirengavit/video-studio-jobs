# Fix animated scene s252

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s252" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s252), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s251.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s252.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam with s251 is exact. The chips land on "authentication" (about 0.9 s) and "Mobile" (about 4.3 s). Row 2 fades in on "Form 97", the highlights follow "declaration" and "statement", and the 31 Oct / 30 Apr pills land on their dates. The timing is good. The problem is size: the two new grey chips are squeezed into the single chip strip at about 26px.
1. The chips "बिना authentication: सिर्फ उसी BO" and "mobile नहीं → DREAM नहीं" render at about 26px, too small on a phone and under the kit's 32px for Hindi. Give the chip strip a second line. Joint and minor-type stay on line 1 (y 525–575); the two new chips go on line 2 (y 580–640) at 34px. Move rows 2–4 down 40px each (row 2 650–770, row 3 780–890, row 4 900–1000), since those rows have spare height.
2. Once row 2 arrives (7.76 s), fade the row-1 pills and the four chips to the supporting grey at 60% opacity. Per the kit, earlier points fade on a busy screen, and this screen now holds more than five items.
3. Carry over the s251 fixes: "एक खाता · एक दिन" at 34px, and the wider minor-type chip with the cross clear of the text.

The scene lasts 15.50 s: every time in it is between 0 and 15.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s252.html`: one `<section class="vs-scene" id="s252" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
