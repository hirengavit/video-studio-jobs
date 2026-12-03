# Fix animated scene s125

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s125" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s125), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s124.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s125.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s124 is clean. "Director General / महानिदेशक" writes at the start, "→ product शुरू, बदलें, बंद;" writes at about 3.4 s and "collaboration" at 9.2 s. Each lands on its spoken word, and the row matches the screen notes ("Director General → product शुरू, बदलें, बंद; collaboration"). The problem is row 2's power cell, which is set much smaller than row 1. The line "Post Office Rules के तहत" is about 24 px, the main line is about 36 px, and "collaboration" squeezes in as a third line. That breaks the kit's rule that Hindi is never under 32 px, and the text won't read on a phone. The long still stretch (3.45–10.59 s) is fine as a reading hold once the text is readable.

Fixes:
1. Row 2 power cell: set "→ product शुरू, बदलें, बंद;" to 42 px, the same as row 1's "agreement चालू या बंद" ('Noto Sans Devanagari', ink #2b2622), with its baseline at about y 640 (the lower half of row 520–700).
2. Write "collaboration" at 9.18 s on the same line, right after "बंद;" (42 px) rather than as a third line. It fits within x 760–1760.
3. "Post Office Rules के तहत": raise it from about 24 px to 34 px in the supporting grey #6f6a63 and place it in the upper half of the cell (baseline about y 575), 12 px or more clear of the main line. Keep it writing on "Post Office Rules" (about 2.2 s).
4. Keep the term column as it is ("Director General" 48 px, "महानिदेशक" 34 px). Check that no line touches the row's top or bottom edge after the resize.

The scene lasts 10.64 s: every time in it is between 0 and 10.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s125.html`: one `<section class="vs-scene" id="s125" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
