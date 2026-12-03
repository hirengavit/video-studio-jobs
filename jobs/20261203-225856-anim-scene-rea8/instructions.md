# Fix animated scene s177

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s177" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s177), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s176.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s177.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s176 is clean (same envelope, seal 4, rows 1–2 hold), the ticks land on their words and the 1.6 s end hold is right. A few problems a viewer would notice:

1. Row 3 pill "24 घंटे से ज़्यादा नहीं": a tiny pale grey circle (looks like a shrunken clock-icon) sits at the pill's left end (x ≈ 1240, on row 3 at y ≈ 785). On a phone it reads as a smudge. Either remove it, or put clock-icon at scale 0.25 (≈ 60 px) in full colour (red rim, ink hands) to the LEFT of the pill, outside it, popping with the pill at 1.70.
2. Row 4 comes late. The voice says "Delivery से" at 4.7 s, but "Delivery से पहले" types at ≈ 6.1. Move the row 4 type to 4.70 and the "पूरी वसूली" pill fade to 6.70 ("पूरी वसूली" is spoken 6.7–8.3), then draw tick 4 at 7.6 and hold to the cut. Leave tick 3 at 5.12, but move it to 4.20 if it would land on the row 4 type.
3. Text is under the kit's minimum. The pill text ("enquiries नाकाम होने के बाद", "24 घंटे से ज़्यादा नहीं", "पूरी वसूली") is ≈ 28–34 px, and the Hindi lines under the terms ("इनकार की गई वस्तु", "जमा", "डाकिया") are ≈ 24 px. Raise the pill text to 38 px and the Hindi lines to 32 px (line height 1.3), and widen the pills to fit the text instead of shrinking it. The row pitch of 140 px has room for this.
4. The envelope's faint lower diagonal fold lines run through the row labels ("Postman", "Delivery से पहले") and the right-hand pills. Lower their opacity to ≈ 0.25, or stop them below row 4 (y > 980), so no line crosses text.

The scene lasts 9.09 s: every time in it is between 0 and 9.09.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s177.html`: one `<section class="vs-scene" id="s177" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
