# Fix animated scene s060

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s060" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s060), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s059.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s060.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Steps 4–5 finish on their words ("signature" at 0.8, card 5 at 1.7, "तारीख" at 5.04), and the cut to the handover drawing at 6.1 is fine. The hand-over reads physically: the Postman's khaki sleeve comes from the left (office side, as in the continuity notes) and the payee's hand holds the signed paper. Two things confuse it. The label "→ Postman" points right, away from the Postman, although the signed paper travels right to left toward him. And the ₹ marker above the paper is already shown at full ink, before "पैसा" in s061. The 6.5 s frame is also nearly empty (only the door) while the voice already says "पहले signed कागज़".

Fixes:
1. Change the label to "Postman ←" (or flip the arrow to point left) and place it just under the Postman's hand at about (420,700), 48 px, so the arrow follows the paper's direction toward him. Keep the pop at 8.94.
2. Keep the rupee marker (#halo-rupee pin and ₹ circle) hidden or at 30 % opacity in this scene; s061 brings it in on "पैसा" (0.52). Showing it now puts money in the "signed paper first" beat.
3. Speed up the handover draw at 6.10 to about 0.8 s (now about 2 s) so both hands and the paper are there by 7.0, before "पहले signed कागज़" (6.1–8.4).
4. "छोटे में:" at (120,220): raise it to 52 px heading red, and make the "1 · पहले" pill text 44 px. Both render at about 36 px now.

The scene lasts 10.52 s: every time in it is between 0 and 10.52.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s060.html`: one `<section class="vs-scene" id="s060" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
