# Fix animated scene s095

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s095" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s095), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s094.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s095.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The #route3 rebuild breaks continuity with s089–s092: headers read "1 / 2 / 3" instead of "रास्ता 1 / 2 / 3", the title "Minor · तीन रास्ते" is gone, the person icons are gone, and cards 1–2 show new paraphrased lines ("वही minor की ओर से sign", "custodian दोनों पर sign") instead of the lines and green result pills the viewer just read. Rebuild #route3 as the s092 layout: title 56 px at x 140, y 230; white cards #k1 x 120–660, #k2 x 690–1230, #k3 x 1260–1800, y 280–990; "रास्ता N" headers 48 px (1 and 2 grey, 3 red); #k1/#k2 with their s092 lines and pills, text greyed to #6f6a63; icons #p1 #p2 kept.
2. Card 3 needs its older-child person icon (#p3, 160 px tall, top of #k3) popping on "तीसरा रास्ता" (≈5.2 s); now at 6.2 s only a tiny half-scaled "Minor / नाबालिग" stub shows. Replace that heading with #p3 as in cards 1 and 2.
3. #k3a should read "Minor लेन-देन समझता है" (44 px, x 1290, y 640–700, two lines) and write on "Minor इतना बड़ा" (≈7.7 s), with the highlight on 'समझता' at 9.8 s.
4. The returning eMO (#back) ends on top of the post-office icon and the gist band (2.2–4.2 s frames). Move it by [300, -40] so it stops at the post-office door, then fade it out with scale 0.6 at 3.3 s, and pulse #po at 3.6 s — nothing may cover the gist text.

The scene lasts 10.27 s: every time in it is between 0 and 10.27.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s095.html`: one `<section class="vs-scene" id="s095" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
