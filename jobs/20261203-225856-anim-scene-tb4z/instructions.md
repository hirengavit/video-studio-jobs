# Fix animated scene s180

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s180" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s180), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s179.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s180.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s179 matches, "→ फिर article आगे" arrives on "फिर article आगे", and the row 3 term builds as the voice says it. The new row's meaning, though, is unreadable on a phone and partly late:

1. Pill line 2, "ack + Postmaster signature वाला remark → sender", is ≈ 20 px grey text. That is far under the kit's 32 px, and it is the scene's main point. Set it in ink at 36 px, on two lines if needed ("ack + Postmaster signature वाला remark" / "→ sender"), inside a white pill (x 980–1700, y 820–960) like the other rows. Do not shrink it to fit; grow the row height (row 3 y 780–970).
2. "delivery होती है" comes late. The voice says it at 5.7–7.3, but it appears after 6.0 and is only visible by 8.9. Fade it at 5.70, and start line 2's words at 7.30, following "और वो acknowledgement" (7.3 s) through "sender" (13.5 s). Draw tick 3 at 13.6, then hold 2 s.
3. Row 2's pill is crowded. "पहले Postman के हाथ में → फिर article आगे" is ≈ 24 px in one pill. Keep the 38 px text and let the pill grow to x 900–1640. Put "→ फिर article आगे" in the green colour, so the added step reads.
4. Row 3's left card "Receipt ✓ · ack पर मना" is a large white box with ≈ 28 px text, and its bottom nearly touches the envelope's bottom edge (≈ 10 px). Set the term at bold 40 px, and end the box at y 960, so there is a 20 px margin inside the envelope.
5. Ticks: move ticks 2 and 3 to x 1700 (right of the pills), matching s174–s178. They sit outside the card at the left.

The scene lasts 14.70 s: every time in it is between 0 and 14.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s180.html`: one `<section class="vs-scene" id="s180" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
