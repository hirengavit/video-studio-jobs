# Fix animated scene s262

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s262" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s262), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s261.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** government-files-red-tape (Bundles of old office files or papers tied with red tape or string, stacked on shelves in an Indian government record room). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s262.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The red-tape band and the "section/office · महीना" tag land on their words, and the cut to "Access पर रोक" on "अब access पर रोक" is well timed. The drawn fallback (bundles on a shelf) is fine. The arrow is drawn, then struck with a slate cross and "बाहर नहीं" on its word, which is clear.

1. The tag "section/office · महीना" (at about 3.5 s) is placed on top of the form and covers its "Bags" row and the column headings, so text overlaps text. Move the tag to hang from the red-tape band below the form's bottom edge (about y 760), or put it in the form's top-right corner over empty space. It must not cover any form lettering.
2. Physics: the shelf line runs through the middle of the bottom row of bundles, so they look as if they hang on a wire. Move the shelf line down to the bundles' base (about 22 px lower, at the bottom edge of the lower bundles). Then they rest on it.
3. Raise "बाहर नहीं" to 44 px and move it and the struck arrow 40 px closer to the bundle panel, so the exit reads as leaving the Record Office.

The scene lasts 12.92 s: every time in it is between 0 and 12.92.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s262.html`: one `<section class="vs-scene" id="s262" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
