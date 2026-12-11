# Fix animated scene s230

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s230" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s230), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s229.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s230.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam with s229 is exact, and the arrow and extract sheet arrive on "extract देता है". The text that fills the register is the problem. "memorandum of distribution of work के पद" is written on the blank left page, not under the "पद" column head. "set के officials के नाम" is squeezed into the narrow "नाम" column one word per line (set के / officials / के / नाम) at about 26 px, which can't be read on a phone. The extract, the thing the HSA actually gets, stays blank, so the screen doesn't show what the voice says it contains.
1. Write the two items as rows on the extract sheet, not crammed into the register columns. Scale the `invoice-sheet` up to 1.6 at about x1480,y700 so it is roughly 420 px wide. At 4.2 s (on "memorandum") `fade` the line "पद: memorandum of distribution of work" (34 px, two lines, inside the sheet with 24 px padding). At 7.1 s (on "set के officials") `fade` the line "नाम: set के officials" under it.
2. If the items must stay in the register, put each under its own column head, both on the right page. Put "पद" text under the पद head and "नाम" text under the नाम head, at 32 px minimum with at least 4 words per line. Widen the columns by drawing the heads across both pages: पद across the left page, नाम across the right. Never wrap one word per line.
3. Move `highlight` "नाम" to 8.5 s (when "नाम" is spoken), and keep the highlight band behind the whole word inside its container.
4. Fade "Record Officer → हर set का HSA" at 1.67 s, before the extract sheet slides into that area, so the two never share the spot, even for a frame. This also keeps the pill from vanishing abruptly.

The scene lasts 9.64 s: every time in it is between 0 and 9.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s230.html`: one `<section class="vs-scene" id="s230" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
