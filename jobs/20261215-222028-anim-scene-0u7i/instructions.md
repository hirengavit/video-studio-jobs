# Fix animated scene s261

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s261" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s261), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s260.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s261.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The card is complete and the "voucher नहीं" pill lands well, but the source the kit puts first for a limit ("limits only with their source and the date") is hard to read on a phone:
1. Source line (card bottom, ~y 900): it shows only "28 Apr 2026", in grey at about 36 px. Write the full line from the storyboard/screen-notes, "SB Order 03/2026 · 28 Apr 2026", at 44 px in #6f6a63. Reveal "28 Apr 2026" at 3.16 s, and add "SB Order 03/2026 · " on "SB Order 3" (~7.7 s), or show the whole line at 3.16 s.
2. order-postmark at (1600, 800), scale 0.6: its "SB ORDER / 03/2026" is about 20 px, unreadable on a phone, and the stamp pokes past the card's right edge, beside "28 Apr 2026". Raise it to scale 0.9–1.0 (text ≥ 30 px), move it fully inside the card, e.g. centre (1560, 740) in the empty right half of row 2, and keep it clear of the source line and the "₹20,000 तक" / "voucher नहीं" group.
3. Stamp timing: land the postmark at ~7.8 s on "SB Order 3" (it shows late, at ~9.6 s), with the 1.05 push aimed at row 2 (`{on: '#row2', zoom: 1.05}`). Check that the stamp and the card's right edge stay in frame at the zoom's end.

The scene lasts 9.68 s: every time in it is between 0 and 9.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s261.html`: one `<section class="vs-scene" id="s261" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
