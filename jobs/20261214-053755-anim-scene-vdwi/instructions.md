# Fix animated scene s197

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s197" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s197), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s196.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s197.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Continuity breaks at the seam. s197 is marked "Continues: s196" with a cut, but on the first frame the whole layout jumps. A beige panel appears behind the row. The heading moves. "वही नियम" moves from under the heading to between the sender and the carrier. The chips drop from above the carrier to below it. The icons shrink. The sender → carrier arrow disappears. "carrier की receipt" turns from bold ink into small grey text. Viewers will see the screen rearrange itself with no reason.

1. Start s197 in exactly s196's final layout: no panel behind the row; heading at the same y; "वही नियम" pill centred under the heading; "खुला cash" / "थैला" chips above the carrier; icons at s196's size and x; both arrows; and the receipt card at the same position with "carrier की receipt" bold ink at s196's size. Change only what this scene adds.
2. Write "वज़न: शब्दों + अंकों में" (40 px, handwritten style) as a second line inside the receipt card's group at 0.34. The card must already be sized for two lines.
3. Draw the carrier → receiver arrow highlight at 3.64 as before, then label the receiver "SO · SPM" (swap "SO" → "SO · SPM" at 4.5 on "SPM").
4. Put the three check icons (eye, small `weighing-scale`, `cash-notes-icon`) under the receiving SO, as the storyboard says (x ≈ 1300–1760, y 760–960), not in the middle. Make each icon about 110 px with its label at 36 px: "जाँच" at 5.42, "तौल" at 6.48, "memo से गिनती" at 7.26.

The scene lasts 8.50 s: every time in it is between 0 and 8.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s197.html`: one `<section class="vs-scene" id="s197" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
