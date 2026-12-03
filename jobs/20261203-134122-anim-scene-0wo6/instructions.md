# Fix animated scene s130

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s130" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s130), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s129.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s130.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Rows 2 and 3 are already fully filled from 0.0 s (Receipt book / R.P. 53 / "intimations, notices और लेने वाले का signature", and Delivery slip / "delivery slip system" / "उन articles के लिए Postman's book का काम") while the voice is still on row 1. Start them empty: set opacity 0 on every row 2 and row 3 cell (icons, terms, Hindi, form numbers, col 3 text) so only the table frame, the header and three empty row bands show. The storyboard brings them in during s131 and s132.
2. Seam break: s130 ends with rows 2–3 full, but s131 opens with them empty and a different col 3 wording ("delivered intimations और notices"). Fix 1 makes the last frame of s130 match the first frame of s131 (row 1 complete, rows 2–3 empty). Don't keep a second wording of row 2 in this file.
3. At 0.2–2.1 s row 1 is empty while the lower rows are full, so the eye goes to the wrong row. Once fix 1 is in, keep the row 1 icon `pop` and the "Postman's book / डाकिए की पुस्तक" `fade` at 2.14 s as planned.
4. Readability: draw the row 1 term "Postman's book" at 52 px and "डाकिए की पुस्तक" at 36 px, as the storyboard says (it renders at about 40/28 px now), and scale the `postmans-book` icon from 0.14 to about 0.18.

The scene lasts 13.14 s: every time in it is between 0 and 13.14.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s130.html`: one `<section class="vs-scene" id="s130" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
