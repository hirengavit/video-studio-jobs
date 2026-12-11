# Fix animated scene s277

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s277" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s277), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s276.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s277.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s276 is identical. The beats are on the voice: the chip at 1.00 on "कोई बात न हो", the numbers at 5.26 on "number देकर", the pill at 8.92 on "आम Circle circulars", and "3 साल" at 10.04. The idea of the empty month box reads well. Problems:

1. The "3 साल" postmark at the bottom right is small (~160 px) and runs past the content area (to y ≈ 1030). Lift the bottom row: end the doc card at y ≈ 820 (shrink the empty space above the strip, not the strip), and put the file label, the "आम Circle circulars" pill and the postmark on one line centred at y ≈ 900. Make the postmark 200 px across (scale up the period-postmark piece evenly) with "3 साल" at 44 px bold #9e1b1b, so it ends at y ≤ 1000.
2. Numbers "1, 2, 3…" on the icons are about 20 px and can't be read. Make the first three dots 56 px circles with white Inter 36 px bold numbers inside. Fade them at 5.26 as now.
3. Chip "बात नहीं → circular नहीं": slate means wrong/rejected in this kit, and this is a plain fact. Use warm grey #6f6a63 for the fill (white text), with the text at 36 px Noto Sans Devanagari. It now touches the source line and the panel edge, so leave a 12 px gap: centre it over box 7 at y ≈ (panel top − 40).
4. "number देकर file" label: Hindi at 40 px (from ~36), with the folder icon scaled up evenly to match.

The scene lasts 12.64 s: every time in it is between 0 and 12.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s277.html`: one `<section class="vs-scene" id="s277" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
