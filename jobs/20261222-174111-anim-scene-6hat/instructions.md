# Fix animated scene s209

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s209" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s209), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s208.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s209.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The chips land on their words and the "Compensation = समय पर complaint + booking का सबूत" band builds cleanly on 4.64 / 6.46 / 8.20. Problems a viewer will see:

1. The chip text "loss · damage · चोरी · और शिकायत" is about 30 px, and each chip is less than 100 px wide inside a card 760 px wide. That is too small on a phone. Make the chips 48 px tall with 40 px text (Hindi in Noto Sans Devanagari). Lay them out in a 2×2 grid in the right card, below "service की कमी", at y ≈ 560–720. They should fill the card width (x 1060–1740) rather than one thin row.
2. The bottom band (y 860–960) covers the bottom edges of both cards (they run to y 940). Shorten both cards to end at y 830, so the band sits in clear space with a 30 px gap, as the kit asks: no overlap.
3. The "Compensation =" band text is about 44 px. Raise it to 52 px and keep "समय पर complaint" and "+ booking का सबूत" at the same size. Scale the receipt-slip to about 0.6 so it reads as a receipt and not as a grey sliver at the band's left edge. Give it 24 px of padding from the band edge.

The scene lasts 9.44 s: every time in it is between 0 and 9.44.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s209.html`: one `<section class="vs-scene" id="s209" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
