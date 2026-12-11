# Fix animated scene s070

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s070" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s070), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s069.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s070.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The jump at 2.22 s is the planned cut to the compare pair. The main problem is that the voice says "जो नाम में मिलती हैं" (4.6 s) while both cards are still empty, so the similar names aren't on screen when the point is made.
1. Bring both card headers in on "दो order books" at 2.7 s (left then right, 0.3 s apart): "Postmaster's Order Book" and "Post Office Order Book" with their Hindi beneath. Show the grey line "नाम में मिलती हैं" at 4.6 s, and sweep a soft #fde9a6 band behind "Order Book" in both headers at 5.0 s. No card then sits empty for 3.4 s.
2. Card header translations "डाकपाल आदेश पुस्तिका · MS-1" and "डाकघर आदेश पुस्तिका" are about 22 px. Make them 34 px Noto Sans Devanagari. Move "MS-1" to its own small #7d1414 pill (white 32 px) at the header's right so the Hindi line isn't crowded.
3. Shot #a: "Form" is a tiny grey word floating at top centre, away from the book. Write "MS-2" on the error book's spine/cover label at 64 px or more, and put "Form" at 40 px directly above it, so "Form MS-2" reads as one label on the book.
4. The cards end around y 860 and their bodies have large empty bottoms. Make the cards about 760 px wide × 640 px tall (y 300–940), and set the body lines "Postmaster की जाँच" / "arrangements" / "orders" at 44 px with 1.3 line height.
5. Move the grey line "नाम में मिलती हैं" from the header strip (between the section label and the RECORDS pill, about 30 px) to just above the cards (y 250) at 38 px.

The scene lasts 11.89 s: every time in it is between 0 and 11.89.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s070.html`: one `<section class="vs-scene" id="s070" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
