# Fix animated scene s108

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s108" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s108), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s107.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s108.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Notes: the beats are on time: the scheme stamps at 1.9 and 3.7 on "PMSBY और PMJJBY", the cut to #dup at 7.0 on "गलती से", the debit chips at 8.5 on "premium कट जाए", and the benefit chip and strike at 10.2 and 11.3 on "दोगुना नहीं होता". The jump at 7.16 is the planned cut. The trouble is that the key items are too small or too faint to read.
1. Scheme stamp cards beside the person: at scale 0.35 their "PMSBY"/"PMJJBY" and Hindi lines can't be read on a phone. Raise them to scale 0.6 and place them at x 560 and x 1360 (centre), y 460–640, clear of the person and the links; then draw the green tick at 5.18 between them under the person, large (stroke 6, about 90 px).
2. #dup "Benefit दोगुना" chip: it is light grey text on light grey and only half visible by the scene's end (and full strength in s109, so it jumps at the seam). Make it slate #4b4f58 text 44 px on #f3ead6 with a 3 px #4b4f58 border, at full opacity by 10.6 s, and draw the strike at 11.26 at 4 px so the words under it stay readable.
3. #dup layout: everything sits in the top half (y 200–620) and the bottom 40 % is empty. Scale the group up about 1.25× and centre it vertically (passbooks x 120–760, card x 980–1800, about y 260–860), with the Benefit chip under the card.
4. "PMJJBY premium" debit chips: raise the text from about 26 px to 36 px (PMJJBY bold red, "premium" ink) and widen the chips to fit.

The scene lasts 12.64 s: every time in it is between 0 and 12.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s108.html`: one `<section class="vs-scene" id="s108" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
