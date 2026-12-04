# Fix animated scene s186

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s186" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s186), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s185.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `recap-card` (Recap envelope): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: recap-card: title and seal number; 3 or 4 rows (English term, Hindi term, fact pill); pills can hold a date, a number or a short Hindi phrase.

## What to change

The current file is `inputs/current/s186.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The storyboard calls for "row 4 of C", but the chips "7 दिन · currency · 3 साल" are squeezed into the gap between row 1's "एक money order की सीमा" and row 2's "VP money order". The "तीन अलग नियम" pill sits directly under "aggregate नियम", and tick 4 lands against row 1. On a phone this looks like part of the ₹10,000 row, and the chip labels are cramped and touch the rows above and below.

1. Give the three clocks their own row 4. At 0.00, while row 1 turns grey, move rows 2 and 3 up (term, pill, Hindi sub-line, tick and divider as one group, 0.5 s, inOut): row 2 to y ≈ 700 and row 3 to y ≈ 840. That frees a row 4 at y ≈ 970, above the source line at y ≈ 1050. If the move doesn't fit the cut, set the tighter spacing in s185 instead so that s186 opens on it.
2. Put the chips on row 4 in the left column: "7 दिन", "currency" and "3 साल", all at the same 48 px (now only "currency" is large and the other two are about 32 px), each in its own amber chip with a 24 px gap, x 220–900, popping on their words at 0.56, 1.24 and 3.04.
3. Move the "तीन अलग नियम" pill into row 4's pill column (x 1080–1600, y ≈ 970), with its text at ≥ 44 px and the same pill size as rows 1–3, and pop it at about 4.6 s, on "तीन अलग नियम" (voice 4.8 s) rather than 3.92.
4. Draw tick 4 at x 1680 on row 4 (y ≈ 970) at 5.30, not beside row 1.
5. Keep the 3% push-in centred on the envelope (on: '#envC', zoom 1.03) so the new row 4 and the source line stay inside the frame at the end of the push.

The scene lasts 6.41 s: every time in it is between 0 and 6.41.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s186.html`: one `<section class="vs-scene" id="s186" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
