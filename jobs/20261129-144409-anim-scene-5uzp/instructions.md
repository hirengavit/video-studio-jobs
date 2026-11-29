# Fix animated scene s058

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s058" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s058), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s057.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s058.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s057 matches (chip card unchanged), and the strip fades in at 0.0. The chips pop on "1 साल पूरा" (~3 s) and "maturity अभी न आई" (~5.3 s), and the yellow window on boxes 5–8 lands on the word. The problem is that the strip has no time labels at all. Its only labels are "withdrawal ✓" and, at the end, "6 महीने", so a viewer can't tell that the boxes are quarters, that the green pin sits at 1 year, or where maturity is.
1. In the blank label row above the strip, add "1 साल" (40, ink, Noto Sans Devanagari 600) centred over #mark-1y, and fade it in at 2.82 together with the green pin.
2. Over #mark-2y in the same row, add "maturity · 2 साल" (40, ink) and fade it in at 5.28 with the boxes 5–8 tint, so "maturity से पहले" has a visible end point.
3. Move the "6 महीने" label at 10.53 into the same top label row over #mark-6m (it now crowds "withdrawal ✓" on the lower row), keeping its slate pin. That matches the other time labels, and s059's cross and "हक़ नहीं" then sit under it on the lower row.

The scene lasts 12.39 s: every time in it is between 0 and 12.39.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s058.html`: one `<section class="vs-scene" id="s058" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
