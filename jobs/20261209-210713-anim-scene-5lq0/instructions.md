# Fix animated scene s189

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s189" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s189), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s188.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s189.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The new rows are put in the wrong place. "हर trip / सिर्फ 1 trip का सामान" and "Stationery indent" with its two postmarks are squeezed into the envelope flap at the top (y ≈ 330–400, on either side of the seal), above rows 1–3. That breaks the top-to-bottom list order, crowds the flap and title, and leaves the 10 FEB / 10 AUG postmarks too small to read on a phone.

1. Move rows 1–3 up to make room. At 0.00–0.8 s, `move` rows 1–3 (term, gloss, pill, icon, tick and divider as one group each) up so they sit at y ≈ 450, 550 and 650 (100 px pitch, below the seal). Then place row 4 "हर trip" at y ≈ 750 and row 5 "Stationery indent" at y ≈ 860, in the same columns as rows 1–3: tick at x ≈ 290, term at x ≈ 370, pill or postmarks starting at x ≈ 1000.
2. Put row 4's pill "सिर्फ 1 trip का सामान" in the pill column at x ≈ 1000 (not under the term at the far left), at 32 px or more. Keep the `pop` at 2.32 and the "1 trip" `highlight`.
3. Enlarge the two `round-postmark`s from scale 0.3 to 0.45 (≈135 px) so "10 FEB" and "10 AUG" read on a phone. Place them side by side at x ≈ 1080 and x ≈ 1250 on row 5's line, and keep the `stamp`s at 5.64 and 7.14 ("10 February", "10 August").
4. At 1.08, when row 4 arrives, `color` rows 1–3 terms and pills to #6f6a63 (keep the ticks green), so the two new rows stand out.
5. Put both new ticks in the shared tick column (x ≈ 290): row 4's at 3.32 and row 5's at 8.08. Right now one floats at the far left and one at the far right.

The scene lasts 8.62 s: every time in it is between 0 and 8.62.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s189.html`: one `<section class="vs-scene" id="s189" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
