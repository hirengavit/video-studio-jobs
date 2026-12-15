# Fix animated scene s286

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s286" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s286), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s285.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s286.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. "CRM · Customer Relationship Management" is about 28 px, much too small for a phone. Set it on two lines: "CRM" in Inter bold 56 px (#9e1b1b), then "Customer Relationship Management" in Inter 600 at 44 px (#2b2622), inside the left card. Grow the card's height so these lines and the two below fit with 20 px of padding.
2. The planned push-in to the left card (on '#left', zoom 1.12) never happens: every frame stays wide. Add it as a slow camera move from 0.0 to 2.0 s and hold it to the end, checking that the left card's edges stay in frame at 1.12.
3. Seam break: s285 ends with "SAP · CRM platform पर" on the left card, but s286's first frame drops that line and the card jumps taller. Keep the "SAP · CRM platform पर" line (and its band) in place from the first frame, and add the new lines below it.
4. "शिकायत का data अपने-आप भरता था" sits on the card's bottom border and nearly fills the card's width. Give it 44 px, 20 px of padding from the bottom edge and 24 px from each side, with the card grown to fit (see item 1). Fade it at 6.1 s.
5. The arrow and "IPCC" chip are small (the chip text is about 32 px). Raise the chip text to 44 px and lengthen the arrow to about 120 px, drawn at 3.8 s.

The scene lasts 9.20 s: every time in it is between 0 and 9.20.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s286.html`: one `<section class="vs-scene" id="s286" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
