# Fix animated scene s155

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s155" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s155), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s154.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s155.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The screen note asks for "Excess refund timeline 10 Aug → 30 Sep (green) with 15 Oct greyed". It is all there and in the right order, and the green band grows to the end of September on "30 September". But the dates that carry the example are only the tiny numerals in the calendar cells ("10", "30", "15", about 25 px). On a phone they can't be read until "10 Aug / 30 Sep" fade in at 10.18, after the voice has already said them.

1. When each date is spoken, put a big date pill under its page. At 2.6, make the "जमा" tag "जमा · 10 Aug" (yellow #fde9a6 pill, 52 px, #8a5d00). At 4.5–5.94, make the refund tag "refund · 15 Oct" (slate #4b4f58 text on a light grey pill, 52 px). At 8.0, put "30 Sep" under the September page (green #2e7d4f, 52 px). Then drop the duplicate end labels at 10.18, or keep only the pair under the track.
2. Scale the three calendar pages from 0.85 to 1.0 (420×440) at x 160 / 750 / 1340, y 300–740. This brings the cell numerals to at least 32 px. Keep the track at y 860.
3. On the same beat as each pill, draw a 4 px ring round the marked cell: #f2b705 for 10 Aug, #2e7d4f for 30 Sep, #4b4f58 for 15 Oct. The eye then finds the cell at once.

The scene lasts 11.22 s: every time in it is between 0 and 11.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s155.html`: one `<section class="vs-scene" id="s155" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
