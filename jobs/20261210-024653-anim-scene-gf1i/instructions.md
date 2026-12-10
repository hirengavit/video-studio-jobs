# Fix animated scene s199

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s199" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s199), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s198.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s199.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The three receivers build on their names: Mail Agent, then Head Mail Guard at 1.14, then Mail Guard at 2.44. The papers arrive on "अगले trip या working period के papers", the branching arrows draw on "Record Officer देता है" (6.1), and "ज़रूरी entries" arrives after 8.4. The idea reads. The problems:
1. The tag "अगला trip / working period" is ~26 px, and its right end runs into the branch arrowhead going to Mail Guard (8.2 s). Put the tag under the papers at 44 px bold, centred on them (x ~700, y 760), clear of the branch lines that start at x ~1000.
2. The Hindi lines inside the three red pills ("मेल एजेंट", "प्रधान मेल गार्ड", "मेल गार्ड") are ~20 px and can't be read. Make the pills 600×130, with the English at 52 px and the Hindi at 38 px in white beneath.
3. Everything sits in y 260–700, and the lower third holds only a small pill. Make the "ज़रूरी entries" pill 520×100 at x 120–640, y 860–960, with 52 px text, and give s200 the same layout.
4. Continuity: s198 drew Record Officer as a red card with white text, but here it is a white card with red text. Use the s198 red card (same size, x 120–600) so the same official looks the same in consecutive scenes.

The scene lasts 10.18 s: every time in it is between 0 and 10.18.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s199.html`: one `<section class="vs-scene" id="s199" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
