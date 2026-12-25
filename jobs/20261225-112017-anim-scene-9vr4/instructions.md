# Fix animated scene s116

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s116" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s116), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s115.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s116.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The notes panel (from about 3.5 s to the end) slides over the who card and cuts through "Chief Postmaster / Senior Postmaster", leaving half a line of text showing above its edge. Put row 3, row 4, their grey notes and their divider lines in one group and take it `out` at 3.1 (dur 0.35), before the panel's `slide` at 3.56. Keep the panel at y 700–960, so the card shows rows 1 and 2 whole with the panel cleanly below.
2. Several lines have fallen back to a Times-like serif, so the text visibly changes at the cut from s115: "₹25,000 से ऊपर", the "A" in "ग्रुप A के पोस्टमास्टर", "अपने HO / GPO के claims", "Divisional Head के बराबर" and "power:" in the notes panel. Give every text with Hindi in it `font-family="'Noto Sans Devanagari', Inter, sans-serif"`, and copy the font, size and weight of the carried-over lines from s115 so the first frame matches its last.
3. The second red bullet stands alone with no text from about 4 s until its line arrives at 7.48. Hide that dot until then: `fade` it at 7.48 together with "वसूली पहले ज़रूरी नहीं".
4. The strike over "Officiating Deputy / Assistant Postmaster" runs past the end of the words, and the text is darker than in s115. Draw the line only to the end of the text and use s115's dimmed colour or opacity, static from 0.00.
5. Match the postmark to the s113 fix: "5 June" and "2023" on two centred lines at 44 px bold #9e1b1b, about 48 px apart, with no small box outline, in the same ring position.

The scene lasts 12.22 s: every time in it is between 0 and 12.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s116.html`: one `<section class="vs-scene" id="s116" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
