# Fix animated scene s392

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s392" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s392), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s391.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s392.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

This is a continuity break at the seam. s391 ends with a wide envelope (about x 135–1785) with yellow fact pills. At 0 s, s392 cuts to a narrower envelope with a thicker outline and a deeper flap, and the content of rows 1–3 changes:
- The pills are gone, and they now read "Core Banking Solution", "Application" and "office · customer" in small grey.
- "Finacle · McCamish" lost "McCamish", and the "POSB · PLI/RPLI" fact is gone.
- The Hindi sublines are gone.

The "counter हिसाब → Transaction SOL" pill also sits on the envelope's bottom border and crosses it.

Fixes:
1. Start from s391's last frame exactly: the same envelope geometry (scale 1.05, x 135–1785, y 190–1050), flap, seal and outline weight, and rows 1–4 with their own text, pills and ticks ("Finacle · McCamish" / "POSB · PLI/RPLI", "offices एक system से", "office · customer", the Hindi sublines).
2. Make room for row 5 without a jump at the cut. After `draw #tick-4` (0.8 s), `move` rows 1–4 up together over 0.5 s to a tighter pitch: row baselines at about y 470, 590, 700 and 800 (row 2's Hindi subline stays beneath it). Then fade rows 1–3 to #6f6a63 (pills keep their yellow), as the kit says for a busy screen.
3. Place `#r5` "Account SOL ≠ Transaction SOL" at y about 910 (fade at 1.9 s on "Account SOL"). Put `#r5-pill` "counter हिसाब → Transaction SOL" on the right in the same column and style as the other pills, not under the row. Its pop stays at 6.46 s. Every element should stay at least 40 px inside the envelope's bottom edge (y 1050).
4. Teller pill: remove the gap so it reads "12 = 8 SOL ID + 4" with single spaces, and type the "4" into the place of the "…" on "4 अंक" (0.0–0.8 s).
5. Draw `#tick-5` at x of the other ticks, level with row 5, at 9.46 s.

The scene lasts 10.38 s: every time in it is between 0 and 10.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s392.html`: one `<section class="vs-scene" id="s392" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
