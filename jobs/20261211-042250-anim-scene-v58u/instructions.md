# Fix animated scene s044

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s044" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s044), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s043.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s044.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s043 is exact. The two P-card lines arrive on "जो ऐसे mail bag के अंदर" (1.01 s) and "cash bag" (3.06 s), and they complete the key fact the screen notes ask for. The cut to the sorting list on "अब sorting list" (4.72 s) is right.
The sorting-list layout is too small for a phone. The sheet is narrow (about 500 px wide), and its row text "offices → mail bags" is about 36 px English bold. The Hindi under the term, "छँटाई सूची", is about 32–36 px grey, where the storyboard asks for 44. Meanwhile the left half below the key term is empty. s045 writes three more rows onto this same sheet, so fix the size here and carry it into s045.

1. Enlarge the `registered-list-sheet` (keep one scale number) to about scale 2.1, so it spans roughly x 900–1560 and y 170–1000. Keep its band lettering "Sorting list" at 44 px or more.
2. Write the sheet rows at 44 px (English bold Inter), with Hindi at 40 px. Give each row about 130 px of height, so that four rows plus icons fit in later scenes.
3. Set the key-term Hindi "छँटाई सूची" to 44 px (storyboard value) at 1.3 line height under "Sorting list" (88 px). Centre the key-term pair vertically against the sheet (around y 520) instead of near the top.

The scene lasts 10.46 s: every time in it is between 0 and 10.46.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s044.html`: one `<section class="vs-scene" id="s044" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
