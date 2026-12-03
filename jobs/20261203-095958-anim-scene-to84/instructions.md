# Fix animated scene s024

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s024" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s024), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s023.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s024.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut to the "तीन examples" screen is right. The ₹10 ipo-card, the "₹10 +" first case, the tile with the "Stamps: ₹8" tag on "₹8 के stamps", "= ₹18" on "कुल ₹18" and the green tick with a green border on "ये चलेगा" match the voice and the screen notes ("₹10 + ₹8 = ₹18 ✓"). The two empty rows are placeholders for s025–s026. Problems:

1. The grey note "बशर्ते 4 stamps तक" renders at about 24 px, below the kit's 32 px Hindi minimum, so it can't be read on a phone. Set it to 36 px (as the storyboard plans), grey #6f6a63, with a line height of 1.3, at y 410–450 inside row 1, below the amounts.
2. The equation is spaced unevenly ("₹10 +   ₹8     = ₹18"), because its three pieces are placed at fixed x positions. Lay "₹10 +", "₹8" and "= ₹18" out with one 20 px gap each, measured from their real widths, so it reads as one sum.
3. In each 200 px row, the amounts sit on its top edge (y ≈ 300) and leave the lower half empty. Centre the amount line at about y 350 and the note at about y 430, so row 1 looks filled rather than top-heavy.
4. The ₹8 stamp tile on the card is about 45 px, with no readable value, so the card doesn't show the stamp it is about. Scale the ipo-card to 0.9 (x 120–768) and the tile to 0.8, and write "₹8" (Inter bold 28) in the tile's #value as it is placed at 2.00 s.

The scene lasts 11.10 s: every time in it is between 0 and 11.10.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s024.html`: one `<section class="vs-scene" id="s024" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
