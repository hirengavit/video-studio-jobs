# Fix animated scene s233

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s233" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s233), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s232.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s233.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The rows build on their words. The CN 07 term arrives at 0.0, its pill at 2.78 on "₹10" and its tick at 5.44. The damage row comes on "Damage की complaint" and its tick by 9.82. The seam with s232 is clean, and the stills in the check notes are meant as reading holds. The problem is size: on a phone the recap rows are hard to read, and the Hindi lines are under the kit's 32 px minimum.
1. The Hindi translation lines under the terms ("नया बीमा शुल्क", "नुकसान की शिकायत") render at about 22 px. Raise them to 32 px in 'Noto Sans Devanagari', fill #6f6a63, with line-height 1.3 and at least 8 px gap under the term. Use the same values in s232 and s234 so the card doesn't jump at the cuts.
2. The pill text ("₹10 Bhutan-Nepal · ₹20 बाकी", "item मिलने से 24 घंटे") is about 28 px. Set it to 34 px (Hindi parts in 'Noto Sans Devanagari') and make the pills about 64 px tall to fit. Keep 24 px between each pill and its tick circle.
3. The row terms ("CN 07 advice of delivery", "Damage complaint") are about 40 px. Make them 46 px Inter bold. The four rows have about 115 px each between y 520 and 980, which fits a 46 px term plus a 32 px Hindi line. Keep the term column at x 340–860 and the pill column at x 880–1500.
4. The green ticks are about 36 px. Draw them at 48 px, stroke 4, so the "ticks green as said" beat reads on a phone.

The scene lasts 10.23 s: every time in it is between 0 and 10.23.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s233.html`: one `<section class="vs-scene" id="s233" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
