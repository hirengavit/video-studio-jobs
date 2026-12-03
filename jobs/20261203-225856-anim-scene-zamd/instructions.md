# Fix animated scene s179

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s179" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s179), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s178.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s179.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The three-chip row is a good variation, and "Signed receipt" with its pill arrive on time. Problems:

1. The envelope doesn't match the other recaps. The flap is white with thin grey V lines and a red band, while s174–s178 and s181 use the sand flap with red V lines from the corners to the seal. Use the same envelope build as s178 (sand flap, red V, seal at the tip, title above the seal) so every recap envelope looks the same (kit: recap cards look the same every time).
2. Chip 1's meaning comes late. The voice says "prepaid rate का दोगुना" from 0.0 to 1.6 s, but the line fades in at ≈ 2.7. Fade it at 0.60. Pop chip 2 with "कम paid / कमी का दोगुना" at 1.70 (spoken 1.6–5.0), and chip 3 "कम से कम / ₹1" at 5.00.
3. The chip text is too small for a phone. The Hindi lines ("prepaid rate का दोगुना", "कमी का दोगुना") are ≈ 26 px. Make them 34 px, make the bold top lines 44 px, and grow each chip to ≈ 460 × 170 so the text never touches the chip edge.
4. Row 2 pill "पहले Postman के हाथ में" has grey, ≈ 26 px text on a grey-sand fill, so the contrast is low. Use ink #2b2622 at 38 px on the white pill style used in s178.
5. Move tick 1 to the right of the chip row (x 1700, centred on y 515) to match where the recap ticks go. It currently sits outside the card edge at left.

The scene lasts 10.90 s: every time in it is between 0 and 10.90.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s179.html`: one `<section class="vs-scene" id="s179" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
