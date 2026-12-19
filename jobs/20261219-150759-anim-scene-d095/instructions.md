# Fix animated scene s264

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s264" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s264), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s263.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s264.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The voice says "पूरी table screen पर है, सात rows" and the table is there from 0 s. All 7 rows are present and correct against the screen notes (Ordinary, Unavoidable, Emergency, Report, Confirmation, Initial, Extension) plus the "Executed by" footer. The highlights move on their words (Emergency by about 4.7 s, Report about 9 s, Confirmation about 11.4 s). But the table is not readable on a phone. Body text is about 24–26 px (Hindi below the kit's 32 px minimum and the storyboard's 40 px), the column labels "Step / कौन / कब" are about 12 px, and the footer is about 20 px:
1. Raise the row text: Step column Inter bold 40 px; the content column 40 px (Hindi in Noto Sans Devanagari, line height 1.3). Row heights: 92 px for single-line rows, 140 px for Confirmation (two lines), keeping the table inside y 140–900 (header band 70 px + labels 40 px + 6×92 + 140 = 802 px). Narrow the Step column to about 340 px so the content column gets about 1300 px.
2. Header band "Rule 16 · Post Office Rules 2024" at 48 px white bold. Column labels "Step" / "कौन / कब" at 30 px grey #6f6a63 (Hindi 32 px).
3. Footer "Executed by: officer in charge, Post Office / Mail Office, या ऊपर का officer" at 34 px in a strip at y 915–995.
4. Put the highlight band behind the whole row (both columns, as now) and also set that row's text to the deep amber #8a5d00 bold, so the highlighted row stands out when the text is larger. Keep the times (Emergency 3.4 s, Report 7.2 s, Confirmation 10.2 s, on "Emergency", "3 working days", "7 working days").

The scene lasts 11.42 s: every time in it is between 0 and 11.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s264.html`: one `<section class="vs-scene" id="s264" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
