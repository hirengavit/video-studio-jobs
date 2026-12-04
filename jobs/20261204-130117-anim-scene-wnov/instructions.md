# Fix animated scene s131

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s131" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s131), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s130.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s131.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Column 2 follows the voice well. #head2 turns red on "Payee". "eMO Acknowledgements / पावती" pops at ≈1.6 s, and the scribble is written on "sign" (≈3 s). The grey note "duplicate list के साथ लगा form" fades in on "form", and "Receipt · pay order और list की" pops on "receipt". The column 1 items going grey is a good focus move. Against the screen notes (Payee sign करता है — acknowledgements, pay order और list की receipt), the final column is complete and correct.

Problems: at the seam, column 2 shows a different item set (carried over from s130), which empties at 0.2 s and is rebuilt. Column 3's items ("Coupons, VP MO intimation, Duplicate list") sit in full ink the whole scene, though they are only spoken in s133.

Fixes:
1. Don't draw any column 3 items (#c3-coupons, #c3-intimation, #c3-dup) in this scene. Column 3 should show only its grey head band and empty panel until s133 pops them.
2. Start column 2 empty, matching the fixed s130 (only the head band). Pop #c2-acks at 1.62 s as now, so nothing disappears at the seam.
3. The grey note "duplicate list के साथ लगा form" is the smallest text on the card (36, grey #6f6a63 on sand). Raise it to 40 and darken it to #4b4f58 so it reads on a phone.

The scene lasts 9.98 s: every time in it is between 0 and 9.98.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s131.html`: one `<section class="vs-scene" id="s131" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
