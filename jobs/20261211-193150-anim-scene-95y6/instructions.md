# Fix animated scene s228

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s228" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s228), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s227.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s228.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from the Cash Branch table to the new "Sub Accounts · दस records" screen works. The three postmarks stamp on their words (5.9, 7.2, 7.6), and the cut to the 1/2 table with the band and "18 महीने" pill on ACG-22 lands on the voice. The 1/2 table holds all six rows from the screen notes, correct and readable.

1. For 0.25–5.9 s the screen shows only a small title at the top over a big empty cream canvas while the voice says "अब Sub Accounts के दस records… इन्हें तीन अवधियों में". Start the title large and centred (y ≈ 440, about 84 px, subtitle 44 px). At 3.4 s ("तीन अवधियों में"), `fade` in the three empty postmark rings at y ≈ 620, then `move` the title up to y ≈ 230. Keep each ring's words "18 महीने", "2 साल", "3 साल" stamping on its own spoken word as now.
2. Make the three postmarks bigger (about 260 px across, text 56 px) so they fill the lower half of the screen with even gaps. They are the scene's main idea and now sit small in empty space.
3. On the 1/2 table, row 1's period cell is empty while rows 2–6 already show their period as plain red text. Give row 1 the same plain "18 महीने" text from 8.56 s and `swap` it for the pill at 10.9 s, so the column reads the same way in every row.

The scene lasts 12.80 s: every time in it is between 0 and 12.80.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s228.html`: one `<section class="vs-scene" id="s228" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
