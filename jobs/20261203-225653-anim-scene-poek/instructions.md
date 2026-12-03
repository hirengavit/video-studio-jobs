# Fix animated scene s176

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s176" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s176), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s175.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s176.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing is good. Row 1 and its pill "तुरंत वापस" come in by 1.1 s, tick 1 at 1.76 s, "Deposit · 7 दिन" at 3.14 s on "7 दिन का deposit", its pill at 4.8 s, and tick 2 at 7.36 s. But the storyboard says "same envelope as s174", and the kit says recap cards look the same every time. This envelope is a different design: a sand body with a red outline, a red V-line flap, the title "मुख्य बातें", no "RECAP · दोहराव" label and white pills. s174–s175 have a white card with a sand flap, the label, "याद रखने वाली बातें" and yellow pills. Viewers see two recap looks one scene apart.

1. Redraw the envelope like s174's. White card x 160–1760, y 180–980 with a soft border. Sand (#f3ead6) V flap with its tip at (960, 400). Grey label "RECAP · दोहराव" and the red title "याद रखने वाली बातें" (56 px) on the flap. Drop the red outline, the red flap lines and the decorative diagonal lines on the lower half. Keep seal "4" at the tip in s174's seal style.
2. Pills "तुरंत वापस" and "enquiries नाकाम होने के बाद": highlight-soft fill (#fde9a6), ink text in 36 px bold, the same shape as s174's pills. Use the same pill x range (right column, ending before the ticks at x 1680).
3. The Hindi lines "इनकार की गई वस्तु" and "जमा" are about 22 px in grey. Set them to 34 px (line-height 1.3), the same as the s174 fix.
4. Put the rows on s174's grid, with thin dividers between rows (row 1 y 440–570, row 2 580–710), so that s177's rows 3–4 continue the same layout.

The scene lasts 9.24 s: every time in it is between 0 and 9.24.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s176.html`: one `<section class="vs-scene" id="s176" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
