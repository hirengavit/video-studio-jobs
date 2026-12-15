# Fix animated scene s019

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s019" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s019), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s018.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s019.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #outside beat works: the slate strike plus a cross on each card, and "8 में नहीं" on "ये नहीं गिने जाते" (1.2–2.6 s). The #built beat fails, though. The lit-band fades at 4.92 (DCF, NI), 7.78 (FSI, RSI) and 9.08 (CSI + pulse) make no visible change. Every tile already shows the same pale yellow fill from 4.2 s to the end, and the check notes record no motion from 3.96 to 9.14 s. So "central infrastructure" and "applications, CSI समेत" are never pointed out, which is the whole point of the scene.

Fixes:
1. At 3.56 (cut to #built), start every tile unlit: white/canvas fill, warm grey #6f6a63 text, and all #tile-*-lit bands at opacity 0. The yellow should appear only when the fades fire. Check that the targeted ids (#tile-dcf-lit, #tile-ni-lit, #tile-fsi-lit, #tile-rsi-lit, #tile-csi-lit) exist in `segment-tiles-8` and sit above the tile fill.
2. With each lit fade, `color` that tile's text to ink #2b2622 (dur 0.3). Move the DCF/NI fade to about 5.0 (voice "central infrastructure" 4.9–7.4), the FSI/RSI fade to 7.6 ("applications"), and the CSI fade to 9.6 ("CSI समेत" ~9.5–10.0).
3. Hold RH, MOH and CM grey until the end, so the viewer sees that 5 of the 8 were built by the original project.
4. Make the CSI `pulse` amount 0.14 at 9.8 so it lands on the word "CSI", not before it.

The scene lasts 10.68 s: every time in it is between 0 and 10.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s019.html`: one `<section class="vs-scene" id="s019" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
