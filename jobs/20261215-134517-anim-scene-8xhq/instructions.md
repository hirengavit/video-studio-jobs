# Fix animated scene s302

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s302" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s302), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s301.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s302.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The point of this scene is the list of four committees with the trap name struck out, and it can't be read. The chips in the bottom band are about 18 px and the struck "Project Implementation Committee" is illegible even at full size. The four names land on their words, but the viewer can't read them. The "sanction / review" chips and "संचालन समिति" also vanish at the cut.

1. Make the bottom band taller: move it to y ~700–960 and make the committee chips' text 44 px (Inter 700, correct-green fill). Put Steering Committee · TAGs · PEC · PMCs on one row spanning the card width, at even spacing.
2. Put the slate "Project Implementation Committee" chip on its own line under the green row, at 40 px or larger, with the `strike` drawn across it after it pops (10.0). Don't squeeze it into the end of the green row.
3. Compress the rows above to make room. Drop the Chair and Convener pills to one line at 36–40 px, or fade them to the supporting colour, but don't delete them.
4. Use the seven-chip summary column from s297–s299 (x 100–520, y 170–980, all seven labelled chips, chip 3 yellow) in place of the bare 1–5 strip, with the same right card and heading as the fixed s300 and s301.
5. At the seam, keep the s301 Steering row (with "संचालन समिति" and the sanction and review chips) until "PMC" pops, then `move` it into its compact form over 0.4 s.

The scene lasts 10.82 s: every time in it is between 0 and 10.82.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s302.html`: one `<section class="vs-scene" id="s302" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
