# Fix animated scene s150

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s150" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s150), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s149.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s150.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The "no new limit" point is too small to read, and the two order cards look unfinished.

1. The grey chip "नई numerical सीमा: नहीं" (about 28–30 px, tucked under the right corner of card 4 at y about 1000) is below the kit's 32 px Hindi floor and cramped against the frame edge. Make it a full-width chip under the four cards: x 120–1800, y 910–990, text 44 px Noto Sans Devanagari in supporting grey, with "नहीं" bold in ink. Fade it in at 2.8 s and draw the underline under "नहीं" at 3.8 s, as the storyboard plans. The underline isn't visible on the sheet now.
2. Fill the empty postmark rings on both order cards with their dates, which are in the material: "17 Mar 2025" for SB ORDER 02/2025 and "12 Jun 2025" for SB ORDER 2A/2025 (Inter Bold 30, red, two lines like s148). Stamp them with the cards' pop at 5.17 s / 5.57 s. The recurring order card always shows its date, and an empty ring looks broken.
3. Remove the grey placeholder bars on the sb-order-card keyword line (left at about x 160–330, y 470), or write the keyword there. A blank grey bar looks like a loading skeleton. Simplest: hide the piece's keyword-line group.
4. Use the space: the order card piece sits small at the top of each white outer card, and the order number is only about 44 px. Raise the piece from 0.5 to scale 0.53 and centre it in each outer card (x 140–880 and x 1040–1780, top at y 260). Then set the task lines "1. Finacle में निकासी" and "2. भुगतान में ECS" at 60 px, at y 760.

The scene lasts 9.11 s: every time in it is between 0 and 9.11.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s150.html`: one `<section class="vs-scene" id="s150" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
