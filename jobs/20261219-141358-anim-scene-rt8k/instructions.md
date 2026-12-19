# Fix animated scene s084

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s084" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s084), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s083.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s084.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The rows arrive on their words: "Net weight" at 0 s, "Value · ₹ Indian currency" at about 1.3 s, "Insurance / VP / COD रकम · ₹" on "Insurance" (about 3.6 s) and "जहाँ लागू हो" at about 6.5 s. The cut to the parcel and the CN 23 falling onto it on "parcel पर चिपकाया" read clearly, and the seam from s083 is clean. There are three problems. The list text is small: row 4 has been shrunk to about 30 px and "जहाँ लागू हो" is about 24 px. In `#stuck`, the cn-label hangs in mid-air over the parcel's top edge, with nothing holding it, for about 2.3 s (9.34–11.68). And the label is small on the parcel face.
1. Rows 2–4: use the same sizes as s083 (English 46 px, Hindi 40 px, rows about 150 px). Let row 4 wrap to two lines ("Insurance / VP / COD रकम" over "₹ Indian currency") instead of shrinking. Show "जहाँ लागू हो" as the supporting-colour note at 40 px under the card (y 990), or inside row 4 at 40 px.
2. `#stuck`: don't leave the cn-label hanging at 9.34. Bring it in from the top at 11.2 and `fall` it onto the zone at 11.68 (bounce 0.1), so it is moving the whole time it is in the air. Or rest it beside the parcel (x 1640, y 620, on the canvas floor line) and `place` it onto the zone at 11.68.
3. `#stuck`: scale the landed cn-label to about 1.0 (420 px) so "CN 23" reads at phone size, and keep it inside the top-left zone with even margins. Then match its size in s085.

The scene lasts 13.94 s: every time in it is between 0 and 13.94.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s084.html`: one `<section class="vs-scene" id="s084" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
