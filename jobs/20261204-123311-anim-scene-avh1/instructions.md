# Fix animated scene s057

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s057" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s057), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s056.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s057.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Seam with s056 is clean (same form, pen, chips, circled date). The signer-line swap lands on "पिता का नाम" (1.8 s). The scene's planned move is missing, though. The storyboard zooms to 1.4 on #receipt-sign at 3.68 s, but the frames at 4.2 s and 6.4 s show only a drift of about 1.03, so "A, son of Z" is written small inside a form that fills only two thirds of the screen. The new pill is also small and sits on the form's bottom border.

Fixes:
1. Camera at 3.68: `{on:'#receipt-sign', zoom: 1.4}` over about 0.9 s (ease in-out), so the receipt column fills the frame before the write at 6.56. Hold the zoom until 8.38, then return to wide over 0.8 s. Check that the receipt column's left edge and the ink pen stay inside the frame at 1.4.
2. "A, son of Z": Caveat 64 px (it renders at about 48 px now), ink #2b2622, baseline sitting on the #receipt-sign line, not floating above it. Keep the write at 6.56, dur 1.3.
3. "authority वाला व्यक्ति" pill (8.74): move it fully below the form (top edge at least 16 px under the form's bottom border, centred under #ack-sign), set the text to 44 px Noto Sans Devanagari with padding 12/24, and put text and pill in one group.
4. Signer line "eMO में पिता का नाम हो तो": raise it to 44 px (it renders at about 40 px) and keep it left-aligned at (330,270) so it clears the form's top edge by at least 12 px.

The scene lasts 10.34 s: every time in it is between 0 and 10.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s057.html`: one `<section class="vs-scene" id="s057" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
