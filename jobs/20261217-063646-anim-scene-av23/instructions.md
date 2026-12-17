# Fix animated scene s264

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s264" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s264), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s263.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s264.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s263 is exact. "SOL ID" lands at the start, "एक service outlet" by about 1.2 s, and the CIF highlight on "एक customer के record" (about 4.1–4.7 s). The three account cards with their link lines arrive with "कई accounts" (about 5.5–7 s), and the red pill "CIF ≠ Account ≠ SOL ID" lands on "इसलिए ये तीनों" (about 9.2 s). The timing is good. The meaning lines leave before the pill takes their place, so nothing overlaps.
1. Same readability fix as s263, since the two scenes share the terminal: "SOL ID" and "CIF" in Inter Bold 44 px and "Account number" in two lines of 34 px inside their plates. "SOL ID" currently touches the right edge of its plate, so keep at least 12 px of padding. The Hindi lines ("एक service outlet" etc.) go to 36 px ink on 300×56 pills at y ≈ 950. Use exactly the values s263 uses so the cut stays seamless.
2. Join the link to CIF itself: the trunk line under the three account cards now stops at the monitor's bottom edge and looks as if it runs into the stand, not to the CIF tag. Draw it on down (the same 3 px line, in #8a5d00 or ink) to the top of the highlighted CIF plate, and draw it on from CIF upwards at 5.52 s before the cards pop (cards stagger 0.2 s from 5.9 s), so it reads as one customer record leading to many accounts.
3. Make the pill "CIF ≠ Account ≠ SOL ID" bigger, Inter Bold 44 px (it is about 36 px now), sized to its text and centred at (960, 955), and hold it to the end.

The scene lasts 11.58 s: every time in it is between 0 and 11.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s264.html`: one `<section class="vs-scene" id="s264" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
