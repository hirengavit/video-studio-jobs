# Fix animated scene s053

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s053" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s053), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s052.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `compare-table` (Compare table): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: compare-table: two or three columns (re-space the centres), three to five rows, which row gets the outline, the source line; interest rates must name the quarter and the source.

## What to change

The current file is `inputs/current/s053.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #living sub-shot works: the scroll, then "चलता रहने वाला दस्तावेज़", then the three protocol sheets, then the "बदलाव" chip, each on its words. The cut to #table at 6.95 is on time. The problem is that the table shows all four rows filled in at about 9.5 s (the motion spike, and the frame at 10.1 s). The voice only says "चार Acts, screen की table में" here and reads the rows in s054–s056. This breaks the kit's "Do not show anything before the voice reaches it" and the table rule "rows not yet said are absent". It also forces s054–s056 to start with a finished table. The row text is also too small (see s054).

1. #table: show only the white table card, the red header row ("Act · काम · किस पर binding") and the "4 Acts" chip until the scene ends. Remove the row 1–4 content and its reveal at about 9.5 s. The rows below the header stay empty white, with no row text, no bands and no cell text.
2. Size the table card for the rows that s054–s056 will build: card x 100–1820, y 180–1000; header row 96 px at y 180–276; four row slots of 181 px each below it (row tops at y 276 / 457 / 638 / 819); columns x 100–700 / 700–1360 / 1360–1820. Draw only faint row rules, so the empty card doesn't look broken while it waits about 2 s for row 1.
3. Put "Additional Protocols" in bold English with its Hindi translation "अतिरिक्त प्रोटोकॉल" beneath, 34 px, supporting colour #6f6a63, above the "बदलाव" chip. Move the chip down 50 px so nothing touches. This follows the kit's rule that terms appear in English first with the translation beneath.

The scene lasts 10.13 s: every time in it is between 0 and 10.13.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s053.html`: one `<section class="vs-scene" id="s053" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
