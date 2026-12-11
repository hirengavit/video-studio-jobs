# Fix animated scene s209

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s209" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s209), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s208.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s209.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table of five starting events is the right anchor, and the still stretches are the intended reading holds. But the rows come in out of order, and the Hindi meanings are too small to read on a phone.

1. Row order: at about 1.6 s ("पाँच, screen पर"), rows 3–5 ("Case बंद होना", "बदला जाना (replacement year)", "काम पूरा होना") appear while rows 1 and 2 stay empty until 3.28 s and 7.74 s. So the viewer reads events 3–5 first, with two blank rows above them. Reveal all five event names together at 1.6 s with a 0.1 s stagger (top to bottom), then move the band and `fade` each meaning on its own word (row 1 meaning at 5.06 s, row 2 meaning at 10.50 s). Or keep rows 3–5 hidden until s210 and s211 reach them. Don't show the lower rows first.
2. Meaning column readability: "register की आख़िरी entry से" and "book से आख़िरी बार जारी होने से" are about 26–28 px on two cramped lines in a 600 px column. That is below the kit's 32 px minimum for Hindi. Narrow #col-record to about 720 px and widen the meaning column to about 940 px. Set the meanings to 36 px 'Noto Sans Devanagari', one line each, vertically centred in their 110 px rows.
3. Event column: rows 3–5 use a smaller, lighter Hindi label than rows 1–2 ("Last entry" is about 44 px bold). Use one size for all five event names (40 px, weight 700), so the list reads as one set.
4. The header's right cell stays empty, so the table looks unfinished. Either merge the header into one cell, or put "किससे गिनें" (36 px, white) over the meaning column.

The scene lasts 13.58 s: every time in it is between 0 and 13.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s209.html`: one `<section class="vs-scene" id="s209" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
