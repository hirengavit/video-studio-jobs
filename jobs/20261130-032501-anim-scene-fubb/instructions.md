# Fix animated scene s341

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s341" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s341), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s340.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s341.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

A strong opener for Part 15. The red perforated "2025 · SB Orders" stamp is there on frame one, and the 19 chips pop in register order on "एक register में" (~2.0 s). The order 01–06 / 07 08 2A 09 07A 10 / 11–17 is correct (6 + 6 + 7 = 19). "19 / orders और addenda" lands on "19 orders", 2A and 07A are amber as addenda, and the header strip "SB Order · विषय · जारी · लागू" reveals on "आख़िरी column". Everything reads on a phone. Two timing issues remain. The amber note "जहाँ अलग हो" appears at ~9.9 s, before the voice reaches it (~10.6 s); the kit says nothing shows before it is said. After it, the screen sits still for ~5 s (9.2–14.1 s) while the voice still says "लागू होने की तारीख".

Fixes:
1. Move the fade of the amber note "जहाँ अलग हो" from 9.92 s to 10.7 s, on the words "जहाँ अलग हो".
2. At 12.1 s, on "लागू होने की तारीख", give the "लागू" cell a single gentle pulse (scale 1.06, 0.5 s) so the last hold has a beat on its words. Keep the highlight that started at 8.9 s.

The scene lasts 14.14 s: every time in it is between 0 and 14.14.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s341.html`: one `<section class="vs-scene" id="s341" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
