# Fix animated scene s177

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s177" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s177), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s176.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s177.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The TD/MIS comparison reads well and lands on its words: Taxable at 4.7 s, the TD passbook on "5-year" (9.9 s), the slate strike on "नहीं" (12.1 s). The problem is framing. Both cards sit in the band y ≈ 310–750, and everything below y 750 stays empty canvas for the whole 13.6 s. The passbook labels ("MIS · SB-5", "TD · SB-5A") are too small to read on a phone.

1. Make both cards taller to fill the body. Card rects go from y 300 to y 1000 (TD card x 160–920, MIS card x 1000–1760; widths unchanged). Centre the contents vertically inside them, so the bottom ~300 px of canvas isn't empty.
2. Raise both passbooks from scale 1.1 to 1.6, placed in the left part of each card (TD x 200–580, MIS x 1040–1420, y ≈ 420–930). Set the cover labels "TD · SB-5A" and "MIS · SB-5" to at least 44 px.
3. Scale the right-hand text stack in each card by 1.3: "ब्याज" to 64 px, the "Taxable / कर योग्य" pill and the "Deduction / कटौती" chips to English 56 px and Hindi 44 px, and "5-year TD / 5 साल का TD" to 64/44 px. Keep the stack vertically centred against the bigger passbook.
4. Move the MIS "Deduction / कटौती" fade from 7.58 s to 10.9 s (just before "deduction" at ≈11.3 s; the voice is still on "MIS deposit पर" at 7.6 s). Keep the TD green chip at 11.22 s and the slate strike and cross at 12.06 s.

The scene lasts 13.66 s: every time in it is between 0 and 13.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s177.html`: one `<section class="vs-scene" id="s177" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
