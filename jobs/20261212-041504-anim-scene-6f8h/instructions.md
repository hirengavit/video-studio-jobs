# Fix animated scene s145

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s145" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s145), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s144.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s145.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats land on their words (सिर्फ ले जाना 0.2, Platform खिड़की 2.24, बंद 6.9, Exchange 8.7, Mail office पहले देता 10.5, ticks after each). Two things a viewer would notice: the five rows are now too cramped for a phone, and the card jumps at the cut from s144.

1. Readability: the second lines inside the pills ("लिखित इजाज़त" under Divisional Superintendent, "Mail office पहले देता" under "Section पहले लेता") and the red "सिर्फ ले जाना" under Stove / lamp render at about 26–28 px. Make every Hindi line at least 34 px. Make the pills two lines tall (about 96 px with line-height 1.3) for rows 3 and 5, and widen the pill column so "Divisional Superintendent" fits in one line at 36 px.
2. Make room for that by spacing the five rows evenly at 140 px as the storyboard asks: shrink the flap title band (title y ≈ 230, seal "4" at y ≈ 290) and start row 1 at y ≈ 340, so row 5 ends near y 960 inside the card (220–1700, 180–990) with at least 30 px of padding. Exchange must not touch the card's bottom edge.
3. Seam: at 0.0 the rows snap to new positions, and s144's "specific written · लिखित इजाज़त" line under the row-3 pill turns into a squeezed second line inside the pill. Start the scene with s144's last layout exactly, and `move` the rows to the five-row spacing over 0.4 s (ease) starting at 0.0, before "सिर्फ ले जाना" fades in at 0.3. Keep "लिखित इजाज़त" as the highlighted line under the pill, as it was.
4. Put "सिर्फ ले जाना" in the pill column, next to the Divisional Superintendent pill as the storyboard says ("row 3 pill gains"), not as a red line under the term. Red is the card and heading colour, not a note colour; use ink or amber #8a5d00 for the added words.

The scene lasts 12.06 s: every time in it is between 0 and 12.06.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s145.html`: one `<section class="vs-scene" id="s145" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
