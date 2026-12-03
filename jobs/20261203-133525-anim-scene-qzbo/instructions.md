# Fix animated scene s118

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s118" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s118), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s117.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s118.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is right. The left card (the set hour) carries the idea from s117, the "24 घंटे" stamp card lands on "24 घंटे" (2.22), the grey line arrives on "अपने पास नहीं रखता", both cards pulse on "दोनों", and "ऊपरी सीमा" lands on its words. The bottom half stays empty on purpose (it is kept for s119's bar). Two problems a viewer will notice:
- The `highlight` on "24 घंटे" at 8.05 draws a dull orange-brown block behind white text on the red stamp card. It looks muddy, doesn't match the kit's highlight (soft #fde9a6 band with deep-amber words, meant for light surfaces), and stays on through all of s119.
- The left card's text is smaller than the plan: "Postmaster का तय घंटा" is about 40 px against the planned 52, and "वापसी इसी घंटे पर" is about 32 px grey against the planned 40. That is weak on a phone, and the card's right half sits empty.

Fixes:
1. Replace the `highlight` band on "24 घंटे" (8.05) with an `underline` in India Post yellow #f2b705, 6 px, round caps, drawn under "24 घंटे" inside the stamp card's group (about y 470 in card space, 0.6 s draw). Keep the text white. Remove the orange band entirely.
2. Left card: set "Postmaster का तय घंटा" to 52 px bold ink and "वापसी इसी घंटे पर" to 40 px #6f6a63, with about 1.3× line height. Give the text block the space from x 330 to 880 and centre the pair vertically in the card (y 190–540) beside the clock (r 80, centred around x 220).
3. Set "ऊपरी सीमा" under "24 घंटे" to the planned 48 px pale yellow #fde9a6, with at least 16 px clear of the new underline.
4. Grey line (y 640): keep it at 44 px but in ink #2b2622 instead of grey. It is the rule being stated, not a supporting label.

The scene lasts 11.37 s: every time in it is between 0 and 11.37.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s118.html`: one `<section class="vs-scene" id="s118" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
