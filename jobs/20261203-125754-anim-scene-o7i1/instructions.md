# Fix animated scene s014

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s014" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s014), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s013.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s014.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #escort shot carries s013 exactly. But the #table shot (from 1.98 s) is not the s011 table. s011 has a red header row with white headers, "जाँच" as the third header, the rupee bundle with ↔ arrows and "ले जाना/लाना", and centred lines ending "town Sub Offices तक". Here the header row is sand with dark text, the third header reads "जाँच (फुर्सत में)", the bundle and arrows are gone, and the lines became "₹ → Treasury / ₹ → Sub-treasury / … Town Sub Offices", left-aligned. A viewer sees a different table, not the same one filling in. The storyboard asks for "s011 table at the same place". The delivery underline and "absent Postman की जगह" land on their words, which is fine.

1. #table shot: rebuild it from s011's table, with the same card box (x 120–1800, y 170–960), the red (#9e1b1b) header row y 170–290 and white 44 px headers "Cash और सुरक्षा" / "Delivery" / "जाँच". Turn only column 1's content to grey #6f6a63, and mark the active header (Delivery) with the yellow #f2b705 underline, as s011 did for header 1.
2. Column 1 content: the same as s011 (rupee bundle with → "ले जाना" and ← "लाना", then "Treasury", "sub-treasury", "bank", "town Sub Offices तक", centred), all grey. Add "Postmaster के आदेश पर escort" at 40 px, y 850, on at most two lines.
3. Keep the faint magnifier placeholder in column 3, and the envelope placeholder in column 2 until "absent Postman की जगह" fades in at 5.98 (fade the placeholder out at 5.9). Set the entry at 44 px bold, y 380, centred in column 2.
4. #escort shot: make sure "अपने आप" (slate #4b4f58, 48 px, x 336, y 700) is visible by 0.3 s and struck by 0.5 s, on "अपने आप नहीं", before the cut at 1.98. No sampled frame shows it.

The scene lasts 10.88 s: every time in it is between 0 and 10.88.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s014.html`: one `<section class="vs-scene" id="s014" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
