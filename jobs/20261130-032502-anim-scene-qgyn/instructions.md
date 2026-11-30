# Fix animated scene s342

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s342" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s342), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s341.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s342.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The register card is well built. It's full width, rows 01–03 reveal on "1, paperless KYC" (~2.5 s), "2, MSSC निकासी" (~4.9 s) and "3," (~7.6 s), and the band moves with the voice. All block-1 data matches the screen notes: 01 issued 1 Jan, pan India 6 Jan; 02 issued 17 Mar, from 7 Mar; 03 issued 28 Mar, last date 31 Mar. Number and year show together. Two things a viewer would notice. The header's first cell squeezes "SB Order" and "बचत बैंक आदेश" into the 110 px red strip, so the Hindi line is small (≈ 28–30 px) and sits on the strip's bottom edge. The card is also entirely empty for the first 2.5 s while the voice says "पहले, 1 से 6 तक".

Fixes:
1. Header cell 1 (x 150–470): set "SB Order" at 40 px, Inter bold, baseline y 198, and "बचत बैंक आदेश" at 34 px, pale yellow, baseline y 244. That keeps ≥ 12 px clear of the strip's bottom edge (y 260) and meets the kit's 32 px minimum. If it still crowds, make the header 130 px tall (y 150–280) and move the rows down 20 px. Use the same values in s343–s348.
2. At 1.0 s, on "1 से 6 तक", pulse the lit tab "01–06" (scale 1.08, 0.4 s) so the screen answers the voice before row 01 arrives.
3. Dates ("1 जनवरी", "17 मार्च", "28 मार्च") look ≈ 36 px. Set them to the storyboard's 44 px, and set "(पूरे भारत में)" to at least 34 px grey.

The scene lasts 10.28 s: every time in it is between 0 and 10.28.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s342.html`: one `<section class="vs-scene" id="s342" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
