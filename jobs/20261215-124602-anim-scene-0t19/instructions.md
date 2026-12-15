# Fix animated scene s073

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s073" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s073), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s072.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s073.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Timing is right: requirements (0.0), cost estimates (~1.3), procurement documents (~2.8), step 2 on "Bids की जाँच" (~6.2) and step 3 on "Technology Division" (8.8) all land on their words. The still stretches are reading holds and are fine. The problem is size and the seam into s074.

1. Readability: the rows are far too small for a phone inside a card that is mostly empty. Make each step row about 110 px tall (row 1 at y 400, row 2 at y 530, row 3 at y 660, leaving room for row 4 at y 790). Set the step labels ("1 · PMC") to 48 px bold. Set the chip text to at least 44 px; "procurement documents" is about 28 px now, so give that chip its own width rather than shrinking its text. If the three chips won't fit on one line at 44 px, wrap them onto a second line under the arrow and make row 1 taller.
2. Seam: s074 starts with a different layout. Rows 1–3 move up and get tighter, and row 3 changes height. Use the final row positions and heights from the start of s073 (the same y values s074 uses for rows 1–4), so that s074 can begin exactly where s073 ends with no jump.
3. Size the card to the rows: the white card runs to y ~1000 while only one or two rows show for the first 6 s. Either start the card at the height of rows 1–2 and grow it as rows arrive (slide its bottom edge at 6.18 and 8.78), or keep it and use the larger rows from fix 1 so it isn't half empty.
4. Step 2 text "bids की जाँच" should be the same size as the other row text (≥44 px, Noto Sans Devanagari, line height 1.3).

The scene lasts 10.22 s: every time in it is between 0 and 10.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s073.html`: one `<section class="vs-scene" id="s073" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
