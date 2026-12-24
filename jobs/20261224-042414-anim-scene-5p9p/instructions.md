# Fix animated scene s270

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s270" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s270), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s269.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s270.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

All seven rows from the screen notes are present and correct (counted: 1 + 3 + 3, with the right periods). But after the cut at 5.26 the large card holds only its heading for about 3.5 s. The row text is small: names about 32–36 px, and "after all its passbooks go to SBCO" about 24 px, so they won't read on a phone. The SB branch column holds one row and leaves the lower-left third of the card empty.

1. Re-balance the columns so the text can grow: SB branch x 140–560, Passbooks x 590–1180, SBCO x 1210–1780. Set the row names to 40 px (3 lines allowed), the values to 44 px bold, and the "after all its passbooks go to SBCO" note to 32 px. Rows can use the full card height, y 160–980.
2. Shorten the empty-card wait: fade in the three column headers at 6.0 on "Office records", and the 7 rows (stagger 0.08) at 7.3 on "सात lines". Don't wait until 8.82.
3. In `#consent`, fade each row's slot in with its row text ("Physical form → हमेशा" at 0.54, "Digital copy → 7 साल" at 2.60) instead of showing the slots empty from the start (see s269 fix 2).
4. Keep this new layout fixed for s271–s273, which are "as s270".

The scene lasts 9.78 s: every time in it is between 0 and 9.78.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s270.html`: one `<section class="vs-scene" id="s270" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
