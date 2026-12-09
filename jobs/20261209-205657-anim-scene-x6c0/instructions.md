# Fix animated scene s148

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s148" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s148), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s147.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s148.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The voice names the sixth task from 0.0 s ("झाड़न का कूड़ा", "labels", "टूटी seals"), but row 6's words only appear at 4.80 s. Until then the screen shows an empty yellow slot and three very small icons pressed against the card's right edge. The push to 1.2 on #row-6 barely shows (the frames at 5.7 s and 7.7 s are almost the same as at 4.0 s).

1. Write row 6 on its words instead of all at 4.80 s: `reveal` "कूड़ा," at 0.0, "labels," at 2.1, "टूटी seals" at 3.9, and "— HSA खुद देखे" at 7.1 (on "HSA खुद देखता है"). 46 px ink, inside #row-6 at y 910.
2. Make the three icons readable on a phone: scale #ico-dust, #ico-label and #ico-broken-seal to about 64 px each and place them inside the row slot, right-aligned (x 1380 / 1460 / 1540, y 910). Keep them at least 40 px from the card edge (x 1760), and pop each with its word as now (0.0 / 2.32 / 3.48).
3. Make the push read: `{on:'#row-6', zoom:1.2}` over 4.8–5.8 s, holding to 8.0 s and then back to 1 by 9.4 s. Check at the zoom's end that row 6 and its icons stay inside the frame. If it can't reach 1.2 without cutting the card off, drop to 1.15 rather than a push nobody sees.
4. The soft-yellow `highlight` at 7.12 s doesn't show because the slot already has a yellow edge. Fill #row-6 with #fde9a6 at 7.12, and keep the `underline` under "खुद" at 8.0 s as the one annotation.

The scene lasts 9.84 s: every time in it is between 0 and 9.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s148.html`: one `<section class="vs-scene" id="s148" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
