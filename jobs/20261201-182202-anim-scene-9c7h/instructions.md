# Fix animated scene s076

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s076" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s076), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s075.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s076.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

"31 May तक" joins chip 2 with its highlight right on the words, which is good. The problems start with the mandate idea. Chip 3 appears ABOVE the consent chip, wedged against the bottom of the quarter strip, so the reading order runs bottom, top, then bottom again. The ink arrow from s074 disappears at 3.9 s with no reason. The point of the scene ("हर साल premium भरने की ज़रूरत खत्म नहीं होती") arrives as a faint grey footnote.

1. Move chip 3 "Auto-debit mandate = आगे के debits की इजाज़त" below chip 2 so the lower panel reads top to bottom in spoken order. To make room, set the three chips 96 px tall with 16 px gaps: consent y 590–686, chip 2 y 702–798, chip 3 y 814–910. Bring chip 3 in with `fade` at 5.1 s (on "चालू auto-debit mandate"). Give it the same sand fill as the other chips instead of white.
2. Keep the ink arrow under the strip for the whole scene. Don't remove it when chip 3 arrives; it is part of the s074 layout and should hold to the cut.
3. Make the last line the payoff: "हर साल premium फिर भी भरना" at y 950, ink #2b2622, 44 px bold, `fade` at 10.0 s (on "हर साल premium भरने"), not supporting grey.
4. Move the `underline` to "आगे के debits की इजाज़त" at 6.6 s ("इजाज़त भर है"). Keep it the screen's only annotation: drop the highlight on "31 May तक" by then, or keep the highlight and skip the underline.

The scene lasts 12.37 s: every time in it is between 0 and 12.37.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s076.html`: one `<section class="vs-scene" id="s076" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
