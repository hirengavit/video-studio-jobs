# Fix animated scene s096

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s096" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s096), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s095.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Not found:** insured-box-sealed (A small wooden or card box tied with string and closed with red wax seals, sent as insured or valuable mail). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s096.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The wipe to the drawn wooden box works: it rests on its ground line, with wax seals on the joints. The heading lands on "box जैसा insured letter". The chips लकड़ी / metal / plastic pop on their words (2.5–6.1), and "8 mm" and "दीवार, कम से कम" come with "कम से कम 8 mm मोटी" (8.8–11.0). The lid and base arrows draw on "ऊपर और नीचे" (11.0–12.7). But the yellow bracket runs the full height of the box's front-right edge, so it reads as "the box is 8 mm tall", not "the wall is 8 mm thick". The planned push to medium at 9.02 also doesn't show (the box is the same size at 8.0, 10.7 and 13.2), and s097 opens "held 1.12".
1. Redraw the wall bracket so it measures thickness, not height. Put a short horizontal yellow bracket (#f2b705, 3–4 px, ticks about 14 px) across the wall's edge at the top-front rim of the open box or a lid corner, spanning only the board's thickness (about 20–28 px on screen). Run the leader line from it to the "8 mm" key fact. Remove the full-height vertical bracket.
2. Make the camera move at 9.02 actually happen: {on: '#box', zoom: 1.12} over about 1.2 s inOut. Keep it for the rest of the scene, so it matches s097's "held 1.12" first frame. Check that the "8 mm" card and the "दीवार, कम से कम" line stay inside the frame at 1.12 (shift them left about 60 px if needed).
3. Raise "दीवार, कम से कम" from about 36 px to 40–44 px and centre it under the "8 mm" card, so the pair reads as one key fact.

The scene lasts 13.26 s: every time in it is between 0 and 13.26.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s096.html`: one `<section class="vs-scene" id="s096" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
