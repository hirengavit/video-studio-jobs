# Fix animated scene s134

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s134" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s134), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s133.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s134.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s133 is clean, columns 1 and 2 turn grey as column 3 starts, the property papers pop on their spoken words, and the bottom band with the highlight on "स्रोत साबित करे" works. Against the screen notes, all 8 source-of-funds papers are present and correct (statement, ITR of any of the last 3 FYs, sale deed, gift deed, will, letter of administration, succession certificate, any other document proving the source). But column 3 is not readable on a phone:

1. In column 3 (#k3), set every list item to 44 px Inter (the storyboard asks for 44 px). "Letter of administration" and "Succession certificate" render at about 30 px now, and "Sale deed", "Gift deed" and "Will" at about 36 px. Space the five items about 70 px apart, starting about 70 px below the title, so they fill the column down to y ≈ 820 instead of crowding the top third. The column's width (600 px) fits "Letter of administration" at 44 px; if it doesn't, wrap that one item to two lines rather than shrinking it.
2. Make the #k3 title "Property / विरासत के papers" match the other column titles: the same size (about 40 px), on one line, or on two lines with "के papers" no smaller than the first line. Right now the second line is shrunk to about 28 px, under the kit's 32 px floor for Hindi.
3. The small red dashes before the items don't read as the planned tick icons. Draw each one as a 3 px ink check mark about 28 px tall, in #2b2622 or green #2e7d4f, vertically centred on its item's text.
4. Whatever sizes you use here, s135 holds this same list, so the layout must stay identical across the cut (see s135).

The scene lasts 13.48 s: every time in it is between 0 and 13.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s134.html`: one `<section class="vs-scene" id="s134" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
