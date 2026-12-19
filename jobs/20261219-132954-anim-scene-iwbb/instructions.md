# Fix animated scene s009

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s009" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s009), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s008.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s009.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s008 is clean (cards 1–11 match, card 12 turns from the blank envelope to red) and the three words land on their spoken words. The problem is card 12's lettering. It is three small lines (about 28 px on a 1080 frame), while the other cards have a bold English title line and a Hindi line under it. "Sender की ज़िम्मेदारी" is below the kit's 32 px minimum for Hindi and won't read on a phone.

1. Card 12: letter it like cards 9–11. Line 1 is the bold English title "Detention · Confiscation" in Inter bold, the same size as "Valuables" / "Antiquities ·" (about 40–44 px; if it doesn't fit, wrap it to two bold lines "Detention ·" / "Confiscation"). Line 2 is "Sender की ज़िम्मेदारी" in Noto Sans Devanagari, at least 34 px, line height 1.3. No letter-spacing.
2. Keep the timing (`fade` "Detention" at 0.00, "Confiscation" at 2.00, "Sender की ज़िम्मेदारी" at 3.30), but have each line fade in at its final size and position so nothing reflows when the next one arrives.
3. Leave the 1.04 push-in at 4.50 aimed at the grid centre (`{on: '#grid', zoom: 1.04}`), and check that the outer cards (1, 4, 9, 12) stay fully in frame at the end of the zoom.

The scene lasts 5.17 s: every time in it is between 0 and 5.17.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s009.html`: one `<section class="vs-scene" id="s009" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
