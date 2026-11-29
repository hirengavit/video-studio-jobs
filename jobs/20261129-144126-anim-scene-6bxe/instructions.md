# Fix animated scene s055

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s055" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s055), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s054.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s055.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s054. Row 2 "resident 60+ :" comes at 0.84 s on "60 साल या उससे ज़्यादा", "₹1,00,000" pops and highlights at 6.46 s with "₹1,00,000" (4.2–6.8), and the postmark stamps at about 7.5 s on "1 April 2026" (6.8–9.4). The timing is right. "Frozen" in the check notes comes from small, short moves and isn't a problem in itself. The TDS card from the screen notes is complete so far (₹50,000; resident 60+ ₹1,00,000; 1 April 2026 से).
Fixes:
1. The postmark renders far smaller than planned: about 160 px across, with "1 April / 2026 से" at roughly 22 px, which can't be read on a phone and is below the 32 px floor. Set round-postmark to scale 0.6 as the storyboard says (≈264×216), or larger at 0.75. Set its two lines to "1 April 2026" (Inter 700, 36) and "से" (Noto Sans Devanagari 36), and centre it at (330, 420).
2. The postmark's wavy cancel lines run into the TDS card's left edge (x ~610). Keep the whole postmark left of x 590, e.g. ring centre x 300 with the wavy lines ending by x 560, or mirror the cancel lines to the left side.
3. Row 2 "resident 60+ : ₹1,00,000" sits against the strip's bottom border. Move it to y ~900 (strip y 700–980) so it has about 40 px clear below, with the same 52 px size as row 1.

The scene lasts 11.56 s: every time in it is between 0 and 11.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s055.html`: one `<section class="vs-scene" id="s055" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
