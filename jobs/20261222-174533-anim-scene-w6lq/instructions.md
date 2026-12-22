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
1. On #purpose, the two cards and "मकसद अलग" sit in the top half, leaving the bottom third empty. Enlarge and centre the group: cards x 200–860 and 1060–1720, y 300–700 (header band 110 px, body text 52 px). Put "≠" at (960, 500) at 96 px, and "मकसद अलग" at y 840 at 60 px with its `underline` under it.
2. Each card's label is split oddly between header and body ("Complaint" / "की अंतिम तारीख", "Records" / "रखने की अवधि"). Write the full label in each body: "Complaint की अंतिम तारीख" and "Records रखने की अवधि", 48 px, on two lines if needed. Make the headers short Hindi words such as "शिकायत" and "रिकॉर्ड", or drop the header text.
3. The right card's header is filled with the highlight soft yellow (#fde9a6). That is decoration, against the kit's colour roles. Give both headers the postal red #9e1b1b with white text, so the "≠" carries the contrast.
4. The #purpose screen has no heading. Add the heading-coloured line "दोनों अलग चीज़ें" at y 210 (52 px, #9e1b1b) when the left card appears, so the screen doesn't feel cut off after the records card.
5. Use the corrected row geometry from s226/s227 for the first 2.44 s, so the seam with s227 matches.

The scene lasts 9.41 s: every time in it is between 0 and 9.41.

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
