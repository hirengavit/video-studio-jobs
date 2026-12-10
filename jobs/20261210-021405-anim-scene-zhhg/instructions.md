# Fix animated scene s081

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s081" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s081), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s080.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s081.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s080 is clean (same #ins layout, cut). Timing matches the voice: the chip lands at "insured parcel branch" (2.3 s), the full title at "Lower Selection Grade" (~3–4.7 s), "= LSG Supervisor" at "LSG" (~6–7 s), and the parcels and "गिनती सही" at "गिनती सही" (9.6–10.8 s). The stills in the check notes are reading holds on spoken beats, which is intended. The problem is the right column. By 11.5 s it holds seven stacked items (heading, two lines, HSA chip, branch chip, LSG title, LSG pill, three parcels, tick), which is more than the kit's five. Most of the text is about 26–36 px, too small for a phone, while the canvas below y 870 sits empty.

Fixes:
1. Make the new text readable: "या insured parcel branch का in-charge" chip at 40 px (Hindi ≥ 36 px); "Lower Selection Grade Supervisor" at 48 px bold, as the storyboard asks (44 px+); "= LSG Supervisor" pill at 40 px; "गिनती सही" chip at 38 px.
2. Make room instead of shrinking. At 2.28 s, fade "खुद मौजूद रहना ज़रूरी" and "हर आए insured bag खुलते समय" to the supporting grey #6f6a63 (opacity 0.55). Move the HSA chip and the new block up to start at y ≈ 420, so the LSG block owns y 480–900 with 24 px gaps.
3. Put the three parcels (scale 0.35 → 0.55) on one baseline at y ≈ 860, under the LSG pill, with the green "गिनती सही" chip to their right on the same baseline. Land them with `place` (stagger 0.2) instead of a pop.
4. Keep "= LSG Supervisor" left-aligned under "Lower Selection Grade Supervisor" (at the column's left edge), not pushed to the right, so the term pair reads as one unit.

The scene lasts 11.58 s: every time in it is between 0 and 11.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s081.html`: one `<section class="vs-scene" id="s081" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
